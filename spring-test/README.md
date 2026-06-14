# spring-test — Spring 애플리케이션을 위한 통합 테스트 인프라

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

`spring-test`는 **Spring 기반 애플리케이션을 단위/통합 테스트하기 위한 모든 지원 도구**를 모아 놓은 모듈이다. 핵심은 테스트마다 `ApplicationContext`를 로드·캐싱·주입해 주는 **Spring TestContext Framework(STCF)** 이며, 그 위에 MockMvc·WebTestClient 같은 서버사이드 웹 테스트, 트랜잭션 롤백, Bean Override, 수많은 Mock 객체가 얹혀 있다.

## 이 모듈이 푸는 문제

순수 단위 테스트는 빠르지만, "스프링이 빈을 제대로 엮어 주는가", "트랜잭션·트랜잭션 롤백이 동작하는가", "컨트롤러가 올바른 응답을 만드는가" 같은 **통합 수준의 행위**는 검증하지 못한다. 이를 직접 테스트하려면 다음 문제를 모두 풀어야 한다.

- **컨텍스트 부트스트랩**: 테스트 클래스마다 어떤 설정으로 `ApplicationContext`를 띄울지 결정하고 생성해야 한다.
- **성능**: 컨텍스트 생성은 비싸다(임베디드 DB, JPA `EntityManagerFactory` 등). 같은 설정이면 재사용해야 한다.
- **격리**: 테스트가 DB나 싱글톤 상태를 더럽히면 다음 테스트에 영향을 준다. 트랜잭션 롤백·컨텍스트 폐기로 격리해야 한다.
- **프레임워크 독립성**: JUnit 4, JUnit Jupiter, TestNG 어디서든 같은 동작을 제공해야 한다.
- **웹 계층 테스트**: 서블릿 컨테이너 없이 컨트롤러를 호출하고 응답을 검증할 수 있어야 한다.
- **대역(Mock) 제공**: `HttpServletRequest`, `Environment`, `ClientHttpResponse` 등 인프라 객체의 가짜 구현이 필요하다.

`spring-test`는 이 모든 것을 **확장 가능한 SPI + 애너테이션 + 리스너 체인**으로 풀어낸다.

## 의존 관계

```
            ┌──────────────────────────────────────────────┐
            │                 spring-test                   │
            └──────────────────────────────────────────────┘
                 │ 사용(테스트 대상이자 협력자)
   ┌─────────────┼───────────────┬──────────────┬───────────────┐
   ▼             ▼               ▼              ▼               ▼
spring-context spring-tx     spring-web     spring-webmvc   spring-webflux
 (ApplicationContext, (트랜잭션 관리자,  (HTTP 추상,     (DispatcherServlet, (WebFlux,
  이벤트, 빈 정의)     PlatformTM)     RestClient)     MockMvc 대상)    WebTestClient 대상)
   │
   ▼
spring-core / spring-beans  (SpringFactoriesLoader, ResolvableType, BeanFactory)
```

- **의존하는 모듈**: `spring-core`, `spring-beans`, `spring-context`, `spring-tx`, `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-jdbc`(SQL 스크립트), `spring-aop`. 단 대부분은 *optional* 이라 테스트 대상이 사용할 때만 활성화된다.
- **이 모듈을 의존하는 쪽**: 거의 모든 Spring 기반 애플리케이션의 **테스트 소스셋**, 그리고 Spring Boot의 `spring-boot-test` (STCF·Bean Override·MockMvc를 그대로 확장한다).

## 내부 목차 (읽는 순서)

1. [01-TestContext-프레임워크-개요.md](01-TestContext-프레임워크-개요.md) — STCF의 심장. 부트스트랩, `TestContextManager`, `TestExecutionListener` 체인과 7단계 생명주기.
2. [02-컨텍스트-로딩과-캐싱.md](02-컨텍스트-로딩과-캐싱.md) — `SmartContextLoader`, `MergedContextConfiguration`, `ContextCache`, `@DirtiesContext`, 일시정지(pause) 메커니즘.
3. [03-JUnit-TestNG-통합과-의존성-주입.md](03-JUnit-TestNG-통합과-의존성-주입.md) — `SpringExtension`(Jupiter), JUnit 4 Rule/Runner, TestNG, 생성자/필드 주입, `@TestConstructor`.
4. [04-트랜잭션과-SQL-테스트.md](04-트랜잭션과-SQL-테스트.md) — `TransactionalTestExecutionListener`, 자동 롤백, `TestTransaction`, `@Sql`/`SqlScriptsTestExecutionListener`.
5. [05-BeanOverride와-애플리케이션-이벤트.md](05-BeanOverride와-애플리케이션-이벤트.md) — `@MockitoBean`/`@TestBean`/`@MockitoSpyBean`, Bean Override SPI, `ApplicationEvents` 기록.
6. [06-MockMvc와-WebTestClient.md](06-MockMvc와-WebTestClient.md) — 서버사이드 MVC 테스트(`MockMvc`), 반응형/논블로킹 클라이언트(`WebTestClient`, `RestTestClient`), `MockRestServiceServer`.
7. [07-Mock-객체와-테스트-유틸리티.md](07-Mock-객체와-테스트-유틸리티.md) — 서블릿/환경/HTTP Mock, `ReflectionTestUtils`, JSON/XPath 단언, AOT 테스트 처리.

## 전체 패키지 구조 ASCII 맵

```
org.springframework
├── mock                                   ── 인프라 객체의 가짜 구현 (7장)
│   ├── env                                   MockEnvironment, MockPropertySource
│   ├── http(.client/.server)(.reactive)      Mock HTTP 메시지 / ClientHttpRequest·Response
│   └── web(.reactive.function.server/.server) 서블릿 Mock 군 (MockHttpServletRequest 등)
│
└── test
    ├── annotation        ── @Commit, @Rollback, @DirtiesContext, @Repeat, @Timed
    │
    ├── context           ══ Spring TestContext Framework 핵심 (1~5장) ══
    │   ├── (루트)            TestContextManager, TestContext, TestExecutionListener,
    │   │                     TestContextBootstrapper, @ContextConfiguration, @ActiveProfiles ...
    │   ├── support          DefaultTestContext, AbstractTestContextBootstrapper,
    │   │                     DependencyInjectionTestExecutionListener, ContextLoader 구현체
    │   ├── cache            ContextCache, DefaultContextCache, CacheAwareContextLoaderDelegate
    │   ├── junit.jupiter    SpringExtension, @SpringJUnitConfig (3장)
    │   ├── junit4(.rules/.statements)  SpringRunner, SpringClassRule, SpringMethodRule (3장)
    │   ├── testng          AbstractTestNGSpringContextTests (3장)
    │   ├── transaction     TransactionalTestExecutionListener, TestTransaction (4장)
    │   ├── jdbc            @Sql, SqlScriptsTestExecutionListener (4장)
    │   ├── bean.override   @MockitoBean, @TestBean, BeanOverrideHandler (5장)
    │   │   ├── mockito        Mockito 연동 핸들러
    │   │   └── convention     @TestBean 규약 기반 핸들러
    │   ├── event           ApplicationEvents, EventPublishingTestExecutionListener (5장)
    │   ├── web(.socket)    @WebAppConfiguration, ServletTestExecutionListener
    │   ├── observation     MicrometerObservationRegistryTestExecutionListener
    │   └── aot             TestContextAotGenerator, AotTestContextInitializers (7장)
    │
    ├── web                ══ 서버사이드 웹 테스트 (6장) ══
    │   ├── servlet(.setup/.request/.result/.htmlunit)  MockMvc 와 빌더/빌더/단언
    │   │   ├── client       MockMvcWebTestClient, RestTestClient
    │   │   └── assertj      MockMvcTester (AssertJ 스타일)
    │   ├── reactive.server  WebTestClient, ExchangeResult, StatusAssertions
    │   └── client(.match/.response)  MockRestServiceServer (클라이언트측 REST 테스트)
    │
    ├── json               ── JsonContent, JsonComparator (JSON 단언)
    ├── jdbc               ── JdbcTestUtils (테이블 행 수 세기 등)
    ├── util               ── ReflectionTestUtils, AopTestUtils, AssertionErrors (7장)
    ├── http               ── HttpMessageContentConverter (테스트용 변환)
    └── validation         ── MethodValidationResult 단언 지원
```
