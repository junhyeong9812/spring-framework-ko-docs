# 05 — Bean Override와 애플리케이션 이벤트

## 무엇을 / 왜

통합 테스트에서 자주 필요한 두 가지가 있다.

1. **특정 빈만 가짜로 갈아끼우기.** 컨텍스트 전체는 진짜로 띄우되, 외부 API 클라이언트나 메일 발송 빈만 Mockito mock으로 바꾸고 싶다. 예전에는 `@MockBean`(Spring Boot)이 했지만, 이제 Spring Framework 코어에 **Bean Override** SPI(6.2+)가 들어와 `@MockitoBean`/`@MockitoSpyBean`/`@TestBean`을 제공한다.
2. **발행된 이벤트 검증.** 서비스가 `ApplicationEvent`를 제대로 publish했는지 확인하고 싶다. `@RecordApplicationEvents` + `ApplicationEvents`가 테스트 메서드 동안 발행된 이벤트를 모아 준다.

둘 다 `TestExecutionListener`로 구현되어 STCF 생명주기에 자연스럽게 끼어든다. 이 장은 그 내부를 본다.

소스: `spring-test/src/main/java/org/springframework/test/context/bean/override/`, `.../event/`

## 핵심 타입 — Bean Override

```
 @MockitoBean / @MockitoSpyBean / @TestBean  (모두 @BeanOverride 메타 애너테이션)
        │ 부트스트랩 시 스캔
        ▼
┌────────────────────────────────┐   생성   ┌──────────────────────────────┐
│ BeanOverrideContextCustomizer  │─────────▶│ BeanOverrideHandler (필드당 1) │
│ Factory  → BeanOverride        │          │  - beanType / beanName        │
│ ContextCustomizer              │          │  - strategy (REPLACE/         │
│   (캐시 키에 반영됨, 2장)       │          │     REPLACE_OR_CREATE/WRAP)   │
└──────────────┬─────────────────┘          │  - createOverrideInstance()   │
               │ 컨텍스트에 등록             └──────────────────────────────┘
               ▼
┌────────────────────────────────────────────┐
│ BeanOverrideBeanFactoryPostProcessor         │  빈 정의를 조작
│  - REPLACE: 기존 빈 정의를 override 인스턴스로 │
│  - WRAP: WrapEarlyBeanPostProcessor 로 감쌈   │
│  - BeanOverrideRegistry 에 매핑 등록          │
└──────────────────────┬───────────────────────┘
                       │ prepareTestInstance 시점
                       ▼
┌────────────────────────────────────────────┐
│ BeanOverrideTestExecutionListener (order 1950)│  테스트 필드에 주입
│  injectFields() → registry 에서 인스턴스 꺼내 │
│  @MockitoBean 필드에 set                       │
└────────────────────────────────────────────┘
```

| 타입 | 역할 |
|------|------|
| `@BeanOverride` | 모든 Bean Override 애너테이션의 메타 애너테이션. 어떤 `BeanOverrideProcessor`가 핸들러를 만들지 가리킨다. |
| `BeanOverrideHandler` | 필드/파라미터 하나에 대응. 어떤 빈을(타입/이름) 어떤 전략으로 바꿀지와 *override 인스턴스 생성*을 담당. **캐시 키의 일부**라 `equals`/`hashCode` 필수. |
| `BeanOverrideStrategy` | `REPLACE`(반드시 존재), `REPLACE_OR_CREATE`(없으면 생성), `WRAP`(기존 인스턴스를 감쌈 — spy). |
| `BeanOverrideBeanFactoryPostProcessor` | 컨텍스트 refresh 시 빈 정의를 실제로 갈아끼우거나 wrap한다. |
| `BeanOverrideRegistry` | override 인스턴스를 보관해 주입 시점에 꺼낼 수 있게 하는 컨텍스트 내 빈. |

## 동작 흐름 1 — 컨텍스트 생성부터 필드 주입까지

Bean Override는 **두 시점**에 작동한다. 컨텍스트가 만들어질 때(빈 교체)와 테스트 인스턴스가 준비될 때(필드 주입).

```
[부트스트랩 / 컨텍스트 생성 시점]
 BeanOverrideContextCustomizerFactory
    → 테스트 클래스에서 @BeanOverride 필드 스캔 → BeanOverrideHandler 목록
    → BeanOverrideContextCustomizer 생성 (핸들러를 들고 있음)
       │ 이 customizer 는 MergedContextConfiguration 키에 포함됨
       │ → mock 구성이 다르면 다른 컨텍스트로 캐싱됨 (2장)
       ▼ 컨텍스트 refresh 직전
 BeanOverrideBeanFactoryPostProcessor.postProcessBeanFactory(bf)
    for each handler:
       ├─ REPLACE / REPLACE_OR_CREATE:
       │     기존 빈 정의 제거 → override 인스턴스를 싱글톤으로 등록
       │     (프로토타입/스코프 빈도 싱글톤으로 강등)
       └─ WRAP:
             WrapEarlyBeanPostProcessor 등록 → 빈 생성 시 spy 로 감쌈
       BeanOverrideRegistry 에 (beanName → handler/instance) 기록

[prepareTestInstance 시점 — order 1950, DI(2000) 보다 먼저]
 BeanOverrideTestExecutionListener.injectFields(testContext)
    → BeanOverrideUtils.findHandlersForFields(testInstance.getClass())
    → context.getBean(BeanOverrideRegistry) 에서 인스턴스 꺼냄
    → 각 @MockitoBean 필드에 reflection 으로 set
```

핵심은 **order 1950**. Bean Override가 `DependencyInjectionTestExecutionListener`(2000)보다 *먼저* 실행되어, 이후 `@Autowired` 주입이 이미 교체된 빈을 받게 한다. 또 mock 구성이 컨텍스트 캐시 키에 반영되므로, 같은 mock 설정의 테스트끼리는 컨텍스트를 공유하고 다른 설정은 별도 컨텍스트를 얻는다.

## 동작 흐름 2 — 세 가지 전략의 의미

```
@MockitoBean   → strategy = REPLACE_OR_CREATE
                 Mockito.mock(type) 으로 만든 가짜로 빈을 교체/생성
                 → 모든 메서드가 기본 stub (null/0/empty 반환)

@MockitoSpyBean→ strategy = WRAP
                 진짜 빈을 Mockito.spy() 로 감쌈
                 → stub 안 한 메서드는 실제 로직 실행, 호출 검증 가능

@TestBean      → convention 기반. 테스트 클래스의 정적 팩토리 메서드가
                 반환한 인스턴스로 빈을 교체 (Mockito 불필요)
                 예: 필드 myService 옆에 static MyService myService() {...}
```

`@MockitoBean`/`@MockitoSpyBean`은 `mockito` 하위 패키지의 핸들러(`MockitoBeanOverrideHandler`, `MockitoSpyBeanOverrideHandler`)가, `@TestBean`은 `convention` 하위 패키지의 `TestBeanOverrideHandler`가 처리한다. mock의 자동 리셋은 별도 리스너 `MockitoResetTestExecutionListener`(`MockReset` 정책에 따라 메서드 전/후 reset)가 담당한다.

## 동작 흐름 3 — 애플리케이션 이벤트 기록

```
@RecordApplicationEvents
class MyTest {
    @Test void t(ApplicationEvents events) {       // 파라미터 주입 (권장)
        service.doSomething();
        long n = events.stream(OrderCreatedEvent.class).count();
    }
}
```

흐름:

```
ApplicationEventsTestExecutionListener (기본 등록)
   beforeTestMethod →
     ApplicationEventsHolder 에 DefaultApplicationEvents 를 ThreadLocal 로 set
     (컨텍스트의 ApplicationEventsApplicationListener 가 발행 이벤트를 여기에 적재)
   afterTestMethod  → ThreadLocal 정리

테스트 메서드 동안 발행된 모든 ApplicationEvent →
   ApplicationEventsApplicationListener 가 가로채 현재 스레드의 ApplicationEvents 에 누적

주입:
   SpringExtension.supportsParameter 가 ApplicationEvents 타입을 인지 →
   resolveParameter 가 ApplicationEventsHolder 에서 현재 인스턴스 반환
```

`ApplicationEvents`는 컨텍스트에 *테스트 메서드 생명주기로 스코프된* resolvable dependency로 등록된다. 그래서 생성자 주입은 불가능하고(메서드 경계 밖에서는 존재하지 않음), `@Test`/`@BeforeEach`/`@AfterEach` 파라미터나 필드 `@Autowired`로만 받는다. `stream()`/`stream(Class)`로 발행 이벤트를 조회하고 `clear()`로 초기화한다.

## 핵심 메서드

- **`BeanOverrideTestExecutionListener.injectFields`**: `testInstance.getClass()`를 "테스트 클래스"로 삼는다(7.0의 `@Nested` + test-method 스코프 대응, 3장 참조). `BeanOverrideRegistry` 빈이 컨텍스트에 없으면 `@ContextHierarchy` 이름 불일치 등을 알려 주는 친절한 예외를 던진다.
- **`BeanOverrideHandler.createOverrideInstance(...)`**: 전략별 하위 클래스가 실제 mock/spy/팩토리 인스턴스를 만든다. 이 메서드의 결과가 `BeanOverrideRegistry`에 저장되어 주입에 쓰인다.
- **`BeanOverrideBeanFactoryPostProcessor`**: 빈 *정의* 수준에서 교체하므로, 프로토타입·`FactoryBean`·스코프 빈도 일관되게 단일 override 인스턴스(싱글톤)로 다뤄진다. `FactoryBean`을 WRAP할 때는 `FactoryBean` 자신이 아니라 그것이 만든 객체를 감싼다.
- **`ApplicationEventsApplicationListener`**: 컨텍스트의 일반 `ApplicationListener`로 등록되어 모든 이벤트를 받고, `ApplicationEventsHolder`의 현재 스레드 인스턴스에 적재한다. 병렬+`PER_CLASS` 조합에서는 이벤트가 섞일 수 있어 `SpringExtension`이 사전 검증으로 막는다(3장의 `validateRecordApplicationEventsConfig`).

## 설계 포인트 / 확장점

- **확장 가능한 Bean Override SPI**: `@BeanOverride` 메타 애너테이션 + `BeanOverrideProcessor` + `BeanOverrideHandler`로 누구나 새 override 종류를 만들 수 있다. Mockito·`@TestBean`은 이 SPI의 *기본 구현*일 뿐이다.
- **캐시 친화성**: override 구성이 `ContextCustomizer`로 캐시 키에 들어가, "같은 mock이면 컨텍스트 재사용, 다르면 분리"가 자동으로 성립한다.
- **두 단계 분리**: 빈 정의 교체(컨텍스트 단계)와 필드 주입(테스트 단계)을 분리해, 컨텍스트는 캐싱하면서도 테스트 인스턴스마다 올바른 mock 참조를 주입한다.
- **이벤트 스코핑**: `ApplicationEvents`를 메서드 스코프로 묶어, 한 테스트의 이벤트가 다른 테스트로 새지 않게 한다.

## 정리

Bean Override는 "컨텍스트는 진짜로 띄우되 특정 빈만 가짜로"를 푸는 6.2+ SPI다. `@MockitoBean`(교체), `@MockitoSpyBean`(감쌈), `@TestBean`(팩토리 교체)이 기본 구현이며, 빈 정의를 바꾸는 컨텍스트 단계와 필드를 주입하는 `BeanOverrideTestExecutionListener`(order 1950, DI보다 먼저) 두 단계로 동작한다. mock 구성은 컨텍스트 캐시 키에 반영되어 재사용성을 해치지 않는다. `@RecordApplicationEvents`는 `ApplicationEventsApplicationListener`로 발행 이벤트를 메서드 스코프로 수집해 `ApplicationEvents`로 검증하게 한다. 다음 장에서는 웹 계층 — 컨트롤러를 서블릿 컨테이너 없이 호출하는 MockMvc/WebTestClient — 를 본다.
