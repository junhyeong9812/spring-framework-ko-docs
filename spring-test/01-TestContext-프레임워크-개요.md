# 01 — TestContext 프레임워크 개요

## 무엇을 / 왜

JUnit, TestNG 같은 테스트 프레임워크는 "테스트 메서드를 실행"하는 일만 안다. Spring 통합 테스트가 추가로 필요로 하는 것은 다음과 같다.

- 이 테스트 클래스에 맞는 `ApplicationContext`를 **언제, 어떤 설정으로** 만들 것인가
- 만든 컨텍스트에서 빈을 꺼내 테스트 인스턴스에 **주입**할 것인가
- 테스트 전후로 **트랜잭션 시작/롤백**, **SQL 스크립트 실행**, **이벤트 기록**을 끼워 넣을 것인가

Spring TestContext Framework(이하 STCF)는 이 모든 "끼워넣기"를 **테스트 프레임워크와 무관하게(framework-agnostic)** 한 곳에 모은다. JUnit Jupiter든 JUnit 4든 TestNG든, 각 프레임워크의 어댑터(3장)가 STCF의 단 하나의 진입점 `TestContextManager`만 호출하면 된다. 이 장은 그 심장부 — 부트스트랩, `TestContext`, `TestExecutionListener` 체인, 그리고 7단계 생명주기 — 를 다룬다.

소스: `spring-test/src/main/java/org/springframework/test/context/`

## 핵심 타입

```
                  ┌───────────────────────────────────────────┐
   테스트 프레임워크 │  SpringExtension / SpringRunner / TestNG    │  (3장: 어댑터)
     어댑터        └─────────────────────┬─────────────────────┘
                                         │ 모든 생명주기 콜백을 위임
                                         ▼
                  ┌───────────────────────────────────────────┐
                  │            TestContextManager               │  STCF 단일 진입점
                  │  - TestContext 하나를 관리                   │
                  │  - TestExecutionListener 체인에 이벤트 발행   │
                  └───────┬───────────────────────────┬─────────┘
                          │ 보유                        │ 보유
                          ▼                            ▼
              ┌────────────────────┐      ┌──────────────────────────────┐
              │    TestContext     │      │  List<TestExecutionListener>  │
              │ (테스트 1건의 상태) │      │  (DI·트랜잭션·SQL·이벤트…)      │
              │  - 테스트 클래스    │      └──────────────────────────────┘
              │  - 테스트 인스턴스  │
              │  - 테스트 메서드    │           ┌──────────────────────────┐
              │  - 발생 예외        │  로드 위임 │  CacheAwareContextLoader  │
              │  - ApplicationCtx ──┼──────────▶│  Delegate → ContextCache  │  (2장)
              └────────────────────┘           └──────────────────────────┘
```

| 타입 | 역할 |
|------|------|
| `TestContextBootstrapper` | 테스트 클래스를 보고 `TestContext`와 `TestExecutionListener` 목록을 **조립**한다. `@BootstrapWith`로 교체 가능. |
| `TestContextManager` | 조립된 결과를 들고, 7개 생명주기 시점에 리스너 체인에 이벤트를 발행하는 **오케스트레이터**. |
| `TestContext` | 테스트 1건의 *현재 상태*(클래스/인스턴스/메서드/예외)와 `ApplicationContext` 접근을 캡슐화한 객체. `AttributeAccessor`라 리스너끼리 데이터를 공유할 수 있다. |
| `TestExecutionListener` | 생명주기 시점에 반응하는 **확장 지점**. DI·트랜잭션·SQL·이벤트 발행 등이 전부 이 인터페이스 구현체다. |

## 동작 흐름 1 — 부트스트랩 (테스트 클래스당 한 번)

`TestContextManager(Class)` 생성자가 호출되면 STCF 전체가 조립된다.

```
new TestContextManager(SomeTest.class)
        │
        ▼
BootstrapUtils.resolveTestContextBootstrapper(SomeTest.class)
        │  @BootstrapWith 가 있으면 그 타입, 없으면
        │  웹 테스트면 WebTestContextBootstrapper, 아니면 DefaultTestContextBootstrapper
        ▼
TestContextBootstrapper
        ├─ buildTestContext()
        │     └─ buildMergedContextConfiguration()  ← @ContextConfiguration/@ActiveProfiles/
        │           @TestPropertySource/@ContextHierarchy 를 병합 (2장)
        │     └─ new DefaultTestContext(testClass, mergedConfig, cacheDelegate)
        │
        └─ getTestExecutionListeners()
              └─ @TestExecutionListeners 또는 spring.factories 의 기본 리스너들을
                 @Order 로 정렬하여 반환
```

`AbstractTestContextBootstrapper.buildTestContext()` (소스 `context/support/AbstractTestContextBootstrapper.java`)가 이 두 가지를 만들어 낸다. 기본 리스너 목록은 `TestExecutionListener` 인터페이스의 Javadoc에 순서대로 박혀 있으며, `spring.factories`에 등록되어 `SpringFactoriesLoader`로 자동 발견된다.

기본 리스너 체인(등록 순서 = before 콜백 순서):

```
ServletTestExecutionListener            (웹 요청/응답 컨텍스트 설정)
DirtiesContextBeforeModesTestExecutionListener
ApplicationEventsTestExecutionListener  (이벤트 기록 시작)
BeanOverrideTestExecutionListener       (@MockitoBean 등 주입)
DependencyInjectionTestExecutionListener(★ 의존성 주입)
MicrometerObservationRegistryTestExecutionListener
DirtiesContextTestExecutionListener     (컨텍스트 폐기)
CommonCachesTestExecutionListener
TransactionalTestExecutionListener      (★ 트랜잭션 시작/롤백)
SqlScriptsTestExecutionListener         (★ @Sql 실행)
EventPublishingTestExecutionListener
MockitoResetTestExecutionListener
```

## 동작 흐름 2 — 7단계 생명주기 (테스트 메서드 실행)

`TestContextManager`는 7개의 hook 메서드를 제공한다. 테스트 프레임워크 어댑터는 자신의 콜백 시점마다 이 메서드를 호출하기만 하면 된다.

```
[테스트 클래스 시작]
  beforeTestClass()           ─ 리스너 체인 정방향
        │
  [for each 테스트 메서드]
        │
   prepareTestInstance()      ─ 정방향 (★ 여기서 DI 발생, @MockitoBean 주입)
        │
   beforeTestMethod()         ─ 정방향 (★ 트랜잭션 시작, @Sql BEFORE_METHOD)
        │      @BeforeEach 등 프레임워크 콜백
        │
   beforeTestExecution()      ─ 정방향 (타이밍/로깅)
        │
   ┌─────────────────────────┐
   │   ▶▶ 실제 테스트 메서드 ◀◀ │
   └─────────────────────────┘
        │
   afterTestExecution()       ─ 역방향 (wrapper 의미)
        │      @AfterEach 등 프레임워크 콜백
        │
   afterTestMethod()          ─ 역방향 (★ 트랜잭션 롤백, @Sql AFTER_METHOD)
        │
  [메서드 반복 끝]
        │
  afterTestClass()            ─ 역방향 + 컨텍스트를 '사용 안 함'으로 표시
```

**왜 before는 정방향, after는 역방향인가?** 리스너는 서로 *감싸는(wrapping)* 관계를 가져야 하기 때문이다. 예를 들어 `TransactionalTestExecutionListener`(먼저 등록)가 `SqlScriptsTestExecutionListener`(나중 등록)를 감싼다. before에서 트랜잭션이 먼저 열리고, SQL은 그 트랜잭션 *안에서* 실행되며, after에서는 SQL 관련 정리가 먼저 끝난 뒤 트랜잭션이 롤백된다. `TestContextManager`는 `getReversedTestExecutionListeners()`로 after 콜백에서 순서를 뒤집어 이 보장을 구현한다.

## 핵심 메서드

- **`TestContextManager.prepareTestInstance(Object)`** (`TestContextManager.java`): 테스트 인스턴스가 막 생성된 직후 호출된다. `testContext.updateState(testInstance, null, null)`로 상태를 갱신한 뒤, 리스너 체인의 `prepareTestInstance`를 정방향으로 부른다. `DependencyInjectionTestExecutionListener`가 여기서 `@Autowired` 필드/세터를 채운다. 리스너가 예외를 던지면 *남은 리스너는 호출되지 않고* 즉시 전파된다(준비 단계는 fail-fast).

- **`afterTestMethod(Object, Method, Throwable)`**: after 단계는 fail-fast가 아니다. 리스너 하나가 예외를 던져도 나머지는 계속 실행되고, 첫 예외에 후속 예외를 `addSuppressed`로 매달아 마지막에 다시 던진다. 정리(tear-down)가 일부 실패해도 모든 리스너가 정리 기회를 갖도록 하기 위함이다.

- **`afterTestClass()`**: 모든 after 리스너가 끝난 뒤 `testContext.markApplicationContextUnused()`를 호출한다(7.0+). 이는 컨텍스트 캐시에 "이 테스트 클래스는 더 이상 이 컨텍스트를 안 쓴다"고 알려, 다른 테스트가 같은 컨텍스트를 안 쓰면 **일시정지(pause)** 할 수 있게 한다(2장).

- **`copyTestContext(TestContext)`**: `TestContextManager`는 `TestContext`를 `ThreadLocal`에 담는다. 첫 접근 시 *복사 생성자*로 원본을 복제한다. 병렬 테스트 실행 시 스레드마다 독립된 `TestContext` 상태(현재 메서드/예외)를 갖되, 불변 설정(`MergedContextConfiguration`)은 공유하기 위한 설계다. 그래서 `DefaultTestContext`는 복사 생성자를 제공한다.

## 설계 포인트 / 확장점

- **SPI 3종 세트**: `TestContextBootstrapper`(조립 방식), `SmartContextLoader`(컨텍스트 로딩, 2장), `TestExecutionListener`(생명주기 훅). 세 가지 모두 교체·추가 가능하며, Spring Boot의 테스트 지원은 정확히 이 지점들을 확장해 만들어졌다.
- **두 가지 등록 방식**: 리스너를 특정 테스트에만 붙이려면 `@TestExecutionListeners`, 전체 적용은 `META-INF/spring.factories`. 후자가 Spring 기본 리스너 12종이 자동으로 끼는 경로다.
- **`@Order` 기반 순서**: 리스너 순서가 곧 wrapping 의미이므로, 커스텀 리스너는 `Ordered`나 `@Order`로 트랜잭션 리스너 전/후 어디에 들어갈지 명시할 수 있다.
- **건너뛴 예외(skipped exception)**: `org.opentest4j.TestAbortedException`, JUnit 4의 `AssumptionViolatedException`, TestNG의 `SkipException`은 "실패"가 아닌 "건너뜀"으로 분류되어 WARN 대신 INFO로 로깅된다.

## 정리

STCF는 "테스트마다 무엇을 끼워 넣을지"를 `TestContextManager`라는 단일 오케스트레이터와 `TestExecutionListener` 체인으로 추상화한다. 부트스트랩 단계에서 `TestContextBootstrapper`가 `TestContext`(상태)와 리스너 목록(행동)을 조립하고, 실행 단계에서는 7개 생명주기 시점마다 — before는 정방향, after는 역방향으로 — 리스너에 이벤트를 발행한다. 이 framework-agnostic한 코어 덕분에 JUnit 4·Jupiter·TestNG가 동일한 통합 테스트 기능을 공유한다. 다음 장에서는 이 흐름의 가장 무거운 부분, 즉 `ApplicationContext`를 어떻게 로드하고 캐싱하는지를 본다.
