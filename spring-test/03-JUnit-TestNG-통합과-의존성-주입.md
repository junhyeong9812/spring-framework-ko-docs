# 03 — JUnit·TestNG 통합과 의존성 주입

## 무엇을 / 왜

1장에서 본 `TestContextManager`는 테스트 프레임워크를 모른다. 따라서 각 프레임워크(JUnit Jupiter, JUnit 4, TestNG)는 자기 콜백 시점에 `TestContextManager`의 7개 hook을 불러 주는 **어댑터**를 둬야 한다. 이 장은 세 어댑터의 구조와, 그 위에서 가장 자주 쓰이는 기능 — 테스트 인스턴스에 빈을 **주입**하는 `DependencyInjectionTestExecutionListener`와 생성자 주입(`@TestConstructor`) — 을 다룬다.

소스: `spring-test/src/main/java/org/springframework/test/context/junit/jupiter/`, `.../junit4/`, `.../testng/`, `.../support/DependencyInjectionTestExecutionListener.java`

## 핵심 타입

```
                       TestContextManager  (1장)
                              ▲  ▲  ▲
        ┌─────────────────────┘  │  └──────────────────────┐
        │ Jupiter                │ JUnit 4                  │ TestNG
        │                        │                          │
┌───────────────┐   ┌──────────────────────────┐   ┌──────────────────────────┐
│ SpringExtension│   │ SpringRunner (Runner)     │   │ AbstractTestNGSpring...   │
│ (Extension)    │   │   = SpringJUnit4ClassRunner│   │  ContextTests (상속형)     │
│ @ExtendWith    │   │ 또는                       │   │  @BeforeClass/@BeforeMethod│
│ @SpringJUnit-  │   │ SpringClassRule           │   │  에서 직접 호출            │
│  Config        │   │  + SpringMethodRule (Rule) │   │                           │
└───────────────┘   └──────────────────────────┘   └──────────────────────────┘
```

| 어댑터 | 연동 방식 | 비고 |
|--------|-----------|------|
| `SpringExtension` | JUnit Jupiter `Extension` API | 권장. `@SpringJUnitConfig`/`@SpringJUnitWebConfig`가 메타 애너테이션으로 포함. 파라미터 주입 지원. |
| `SpringRunner`(=`SpringJUnit4ClassRunner`) | JUnit 4 `Runner` | `@RunWith(SpringRunner.class)`. Runner를 다른 것과 못 쓸 때를 위해 Rule 방식도 제공. |
| `SpringClassRule`+`SpringMethodRule` | JUnit 4 `Rule` | Runner 슬롯을 다른 라이브러리가 차지할 때 사용. |
| `AbstractTestNGSpringContextTests` | TestNG 상속 | 베이스 클래스가 콜백 메서드에서 `TestContextManager`를 부른다. |

## 동작 흐름 1 — SpringExtension의 콜백 매핑

`SpringExtension`은 JUnit Jupiter의 여러 Extension 인터페이스를 한꺼번에 구현하고, 각 콜백을 `TestContextManager`로 1:1 위임한다.

```
JUnit Jupiter 콜백              SpringExtension          TestContextManager
─────────────────────────────────────────────────────────────────────────
BeforeAllCallback         →   beforeAll()          →   beforeTestClass()
TestInstancePostProcessor →   postProcessTest      →   prepareTestInstance()   ★주입
                              Instance()
BeforeEachCallback        →   beforeEach()         →   beforeTestMethod()
BeforeTestExecutionCallback → beforeTestExecution()→   beforeTestExecution()
   ┌──────── 테스트 메서드 본문 ────────┐
AfterTestExecutionCallback → afterTestExecution() →   afterTestExecution()
AfterEachCallback         →   afterEach()          →   afterTestMethod()
AfterAllCallback          →   afterAll()           →   afterTestClass()
ParameterResolver         →   resolveParameter()   →   (ApplicationContext 에서 빈 해석)
```

`TestContextManager` 인스턴스는 테스트 클래스를 키로 JUnit `ExtensionContext.Store`에 캐싱된다(`getTestContextManager`). 이로써 클래스 하나당 하나의 매니저가 모든 메서드에 공유된다.

`SpringExtension`은 **파라미터 주입**도 담당한다(`ParameterResolver`). 생성자/메서드 파라미터가 다음 중 하나면 컨텍스트에서 해석한다.
- `@TestConstructor`/`@Autowired` 규칙에 따라 오토와이어 대상인 생성자 파라미터
- 타입이 `ApplicationContext`(또는 하위 타입)
- `@MockitoBean` 등 `@BeanOverride` 합성 애너테이션이 붙은 파라미터(5장)
- 타입이 `ApplicationEvents`(5장)

단, `supportsParameter`는 일부러 컨텍스트를 **로드하지 않는다**. 너무 이르거나 불필요하게 컨텍스트를 띄우지 않기 위해, 실제 `resolveParameter`에서야 `getApplicationContext()`로 로드한다.

### 7.0 변화 — test-method 스코프 ExtensionContext

7.0부터 `SpringExtension`은 기본적으로 **test-method 스코프 `ExtensionContext`** 를 사용한다(`getTestInstantiationExtensionContextScope` → `TEST_METHOD`). `@Nested` 계층에서 현재 테스트 메서드가 속한 클래스의 컨텍스트로 일관되게 주입하기 위함이다. 서드파티 리스너 호환 문제가 있으면 `@SpringExtensionConfig(useTestClassScopedExtensionContext = true)` 또는 `spring.test.extension.context.scope=test_class` 프로퍼티로 이전 동작(test-class 스코프)으로 되돌릴 수 있다.

## 동작 흐름 2 — 의존성 주입 (`DependencyInjectionTestExecutionListener`)

주입의 실제 동작은 어댑터가 아니라 이 리스너가 한다(order = 2000). `prepareTestInstance` 시점에 호출된다.

```
prepareTestInstance(testContext)
   │ AOT 모드면 injectDependenciesInAotMode(), 아니면:
   ▼
injectDependencies(testContext)
   │ ApplicationContext.getAutowireCapableBeanFactory()
   ├─ bf.autowireBeanProperties(testInstance, AUTOWIRE_NO, false)
   │      → @Autowired / @Value 필드·세터 채움 (의존성 체크 없음)
   ├─ bf.initializeBean(testInstance, name)
   │      → BeanPostProcessor·*Aware 콜백 적용
   └─ testContext.removeAttribute(REINJECT_DEPENDENCIES_ATTRIBUTE)
```

즉 테스트 인스턴스는 *빈으로 등록되지는 않지만* `AutowireCapableBeanFactory`를 통해 마치 빈처럼 주입·초기화된다. `beforeTestMethod`에서는 `REINJECT_DEPENDENCIES_ATTRIBUTE`가 `TRUE`일 때만 재주입한다 — 예를 들어 다른 리스너가 메서드 사이에 빈을 갈아끼웠다면 이 플래그로 재주입을 요청할 수 있다.

**왜 필드 `@Autowired` 외에 파라미터 주입까지 있나?** 필드 주입은 모든 어댑터에서 동작하지만, 생성자/메서드 파라미터 주입은 Jupiter의 `ParameterResolver`에 의존한다. 그래서 생성자 주입을 쓰려면 Jupiter + `SpringExtension` 조합이 필요하고, `@TestConstructor(autowireMode = ALL)` 또는 `spring.test.constructor.autowire.mode=all`로 "생성자 파라미터를 전부 오토와이어" 모드를 켤 수 있다.

## 동작 흐름 3 — JUnit 4의 두 가지 연결 방식

```
방식 A) Runner
  @RunWith(SpringRunner.class)        ← 클래스의 Runner 슬롯 사용
  class MyTest { ... }
     SpringJUnit4ClassRunner 가 run() 안에서 TestContextManager 의 7 hook 을 호출

방식 B) Rule (Runner 를 다른 것이 차지할 때)
  @ClassRule  public static SpringClassRule  scr = new SpringClassRule();
  @Rule       public        SpringMethodRule smr = new SpringMethodRule();
     SpringClassRule  → beforeTestClass()/afterTestClass()
     SpringMethodRule → prepareTestInstance()/beforeTestMethod()/afterTestMethod()
```

방식 B는 `Parameterized`처럼 자체 Runner가 필요한 경우에 쓴다. 단 `beforeTestExecution`/`afterTestExecution`(5.0 도입)은 Rule 방식에서는 지원되지 않는다 — `TestExecutionListener` Javadoc에도 명시된 한계다.

TestNG는 Runner/Extension 개념이 없으므로 `AbstractTestNGSpringContextTests`를 **상속**해 쓴다. 이 베이스 클래스의 `@BeforeClass`/`@BeforeMethod`/`@AfterMethod` 메서드가 내부 `TestContextManager`의 hook을 직접 호출한다. 트랜잭션 버전(`AbstractTransactionalTestNGSpringContextTests`)도 같은 패턴이다.

## 핵심 메서드

- **`SpringExtension.getTestContextManager(ExtensionContext)`**: 루트 `Store`에서 테스트 클래스를 키로 `TestContextManager`를 `computeIfAbsent`로 가져온다. 클래스당 단일 매니저를 보장하는 지점.
- **`SpringExtension.resolveParameter(...)`**: `ParameterResolutionDelegate.resolveDependency`로 컨텍스트의 `AutowireCapableBeanFactory`에서 파라미터를 해석한다. `@BeanOverride`에 명시적 이름이 있으면 단순 `getBean(name)`으로 빠르게 처리한다.
- **`DependencyInjectionTestExecutionListener.injectDependencies(...)`**: `autowireBeanProperties` + `initializeBean` 조합으로 테스트 인스턴스를 *비등록 빈*처럼 주입·초기화한다.
- **`SpringExtension.validateAutowiredConfig(...)`**: `@BeforeEach`/`@Test` 등 *메서드 자체*에 `@Autowired`를 붙이는 흔한 실수를 검출해 명확한 예외를 던진다(파라미터에 붙여야 한다는 안내).

## 설계 포인트 / 확장점

- **어댑터-코어 분리**: 세 어댑터는 모두 "콜백 → `TestContextManager` hook" 위임만 한다. 통합 테스트 로직(컨텍스트 로딩·주입·트랜잭션)은 전부 코어와 리스너에 있어 프레임워크 간 동작이 동일하다.
- **합성 애너테이션**: `@SpringJUnitConfig`는 `@ExtendWith(SpringExtension.class)` + `@ContextConfiguration`을 메타 결합한 한 줄 단축이다. `@SpringJUnitWebConfig`는 여기에 `@WebAppConfiguration`을 더한다.
- **조건부 실행**: `@EnabledIf`/`@DisabledIf`(`AbstractExpressionEvaluatingCondition` 기반)는 SpEL/프로퍼티 식으로 테스트 활성/비활성을 결정하는 Jupiter 조건 확장이다.
- **재주입 훅**: `REINJECT_DEPENDENCIES_ATTRIBUTE`는 다른 리스너가 메서드 경계에서 의존성 재주입을 트리거할 수 있게 하는 협력 지점이다.

## 정리

세 어댑터(`SpringExtension`, `SpringRunner`/Rule, TestNG 베이스 클래스)는 각자의 콜백을 `TestContextManager`의 7 hook으로 위임하는 얇은 층이다. 실제 주입은 `DependencyInjectionTestExecutionListener`가 `AutowireCapableBeanFactory`로 테스트 인스턴스를 *비등록 빈*처럼 채워 수행하며, Jupiter에서는 추가로 `ParameterResolver`가 생성자/메서드 파라미터 주입과 `ApplicationContext`/`ApplicationEvents`/Bean Override 주입을 담당한다. 7.0의 test-method 스코프 변화는 `@Nested` 계층에서 주입 일관성을 높인다. 다음 장에서는 주입된 빈으로 동작하는 트랜잭션·SQL 테스트를 본다.
