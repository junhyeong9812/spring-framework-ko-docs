# Spring Framework 한글 해설서

> **Spring Framework 7.1.0-SNAPSHOT 소스 코드를 "책처럼 읽으며" 내부 구조와 동작 원리를 이해하기 위한 한글 해설서.**

이 문서는 Spring Framework의 22개 모듈을 하나씩 분석해, 각 모듈이 **무엇을 풀고(why)**, **어떤 핵심 타입으로 구성되며(what)**, **호출되면 내부에서 무슨 일이 일어나는가(how)** 를 코드 레벨에서 풀어쓴 책이다. 모든 구조도·흐름도는 ASCII 아트로 그려 GitHub/에디터에서 바로 읽을 수 있다.

---

## 이 책을 읽는 법

- **대상 독자**: Spring을 써봤지만 내부가 궁금한 중급 개발자. "이 어노테이션이 붙으면 실제로 무슨 일이 벌어지나?"가 궁금한 사람.
- **고도(추상화 수준)**: 아키텍처 + 핵심 흐름 중심. 모든 메서드를 나열하는 API 레퍼런스가 아니라, **모듈의 책임 → 핵심 타입 → 대표 동작 시나리오의 흐름**을 따라간다.
- **구성**: 각 모듈은 디렉토리 하나다. 그 안의 `README.md`(모듈 표지)부터 읽고, 번호가 붙은 하위 챕터(`01-…`, `02-…`)를 순서대로 읽으면 된다.
- **표기 규약**: 집필 규약은 [STYLE-GUIDE.md](./STYLE-GUIDE.md) 참고. 클래스/메서드 이름은 영어 원문(`BeanFactory`, `getBean()`), 설명은 한글이다.

---

## 전체 아키텍처 개요

Spring Framework는 아래로 갈수록 추상적인 토대, 위로 갈수록 구체적인 응용으로 쌓인 **계층형 모듈** 구조다. 화살표(`──▶`)는 "의존한다(uses)"를 뜻한다.

```
   ┌───────────────────────────────────────────────────────────────────┐
   │  테스트 / 빌드·런타임 도구  (모든 계층을 가로지름)                   │
   │  spring-test   spring-core-test   spring-instrument                 │
   │  spring-context-indexer                                             │
   └───────────────────────────────────────────────────────────────────┘

   ┌───────────────────────────────────────────────────────────────────┐
   │                  웹 / 메시징 / 통합 계층                            │
   │                                                                     │
   │  spring-webmvc ─┐      spring-webflux ─┐    spring-messaging        │
   │  (Servlet MVC)  │      (Reactive Web)  │    spring-jms              │
   │                 ▼                      ▼    spring-websocket        │
   │             spring-web ◀───────────────┘    spring-oxm             │
   │     (HTTP 공통: 메시지·변환·클라이언트)      spring-context-support │
   └─────────────────────────────┬───────────────────────────────────────┘
                                 │ 의존
   ┌─────────────────────────────▼───────────────────────────────────────┐
   │               데이터 액세스 / 트랜잭션 계층                          │
   │   spring-jdbc   spring-orm   spring-r2dbc  ──▶  spring-tx            │
   │   (JDBC)        (JPA/ORM)    (Reactive)         (트랜잭션 추상화)     │
   └─────────────────────────────┬───────────────────────────────────────┘
                                 │ 의존
   ┌─────────────────────────────▼───────────────────────────────────────┐
   │                    AOP / 표현식 계층                                 │
   │   spring-aop      spring-aspects(AspectJ 위빙)   spring-expression   │
   │   (프록시 AOP)                                    (SpEL)             │
   └─────────────────────────────┬───────────────────────────────────────┘
                                 │ 의존
   ┌─────────────────────────────▼───────────────────────────────────────┐
   │                  핵심 / IoC 컨테이너 계층                            │
   │   spring-context  ──▶  spring-beans  ──▶  spring-core                │
   │   (ApplicationContext)  (BeanFactory/DI)  (자원·타입변환·메타데이터)  │
   └───────────────────────────────────────────────────────────────────────┘
```

- **토대**: `spring-core`는 다른 모든 모듈이 의존하는 바닥이다. 자원 추상화, 타입 변환, 어노테이션 메타데이터, 재패키징된 ASM/CGLIB가 여기 있다.
- **IoC**: `spring-beans`가 DI 컨테이너의 심장(BeanFactory), `spring-context`가 그 위에 ApplicationContext·이벤트·어노테이션 설정을 얹는다.
- **AOP/SpEL**: `spring-aop`/`spring-expression`은 컨테이너 위에서 횡단 관심사와 동적 표현식을 담당한다.
- **데이터·웹·메시징**: 이 토대 위에서 각자의 도메인(트랜잭션, JDBC/ORM, 서블릿/리액티브 웹, 메시징)을 구현한다.

---

## 추천 학습 순서

처음 읽는다면 아래 순서를 권한다. 토대 → IoC → 응용 순으로 의존 방향을 거슬러 올라간다.

1. **토대 다지기** — [spring-core](./spring-core/README.md) (자원·타입변환·메타데이터). 이후 모든 챕터의 어휘가 여기서 나온다.
2. **컨테이너의 심장** — [spring-beans](./spring-beans/README.md) → [spring-context](./spring-context/README.md). DI와 빈 생명주기, `refresh()` 부팅 시퀀스. Spring의 정체성.
3. **횡단 관심사** — [spring-aop](./spring-aop/README.md) → [spring-expression](./spring-expression/README.md). `@Transactional`/`@Cacheable`이 동작하는 원리의 바탕.
4. **트랜잭션과 데이터** — [spring-tx](./spring-tx/README.md) → [spring-jdbc](./spring-jdbc/README.md) → 필요 시 [spring-orm](./spring-orm/README.md) / [spring-r2dbc](./spring-r2dbc/README.md).
5. **웹** — [spring-web](./spring-web/README.md)(공통 기반) → [spring-webmvc](./spring-webmvc/README.md)(서블릿) 또는 [spring-webflux](./spring-webflux/README.md)(리액티브).
6. **메시징·통합** — [spring-messaging](./spring-messaging/README.md), [spring-jms](./spring-jms/README.md), [spring-websocket](./spring-websocket/README.md) 등 필요한 것만.
7. **테스트** — [spring-test](./spring-test/README.md). 위 모든 것을 어떻게 검증하는지.

---

## 모듈 목차

### 1. 핵심 / IoC 컨테이너

- **[spring-core](./spring-core/README.md)** — 프레임워크의 토대. 자원·타입변환·메타데이터·재패키징 라이브러리.
  - [01. Resource — 자원 추상화](./spring-core/01-resource-자원-추상화.md)
  - [02. Conversion — 타입 변환 시스템](./spring-core/02-타입-변환-conversion.md)
  - [03. Environment 와 PropertySource](./spring-core/03-environment-와-propertysource.md)
  - [04. 타입 리플렉션과 제네릭 (ResolvableType 등)](./spring-core/04-타입-리플렉션과-제네릭.md)
  - [05. 어노테이션 메타데이터와 ASM](./spring-core/05-어노테이션-메타데이터와-asm.md)
  - [06. 바이트코드 재패키징 — ASM · CGLIB · Objenesis](./spring-core/06-바이트코드-재패키징-cglib-asm-objenesis.md)
  - [07. 유틸리티와 부가 인프라](./spring-core/07-유틸리티와-부가-인프라.md)
- **[spring-beans](./spring-beans/README.md)** — IoC 컨테이너의 심장. BeanFactory와 DI, 빈 생명주기.
  - [01. 빈팩토리 계층과 핵심 추상화](./spring-beans/01-빈팩토리-계층과-핵심-추상화.md)
  - [02. 빈 생성 수명주기](./spring-beans/02-빈-생성-수명주기.md)
  - [03. 싱글톤 레지스트리와 순환참조](./spring-beans/03-싱글톤-레지스트리와-순환참조.md)
  - [04. 의존성 주입과 오토와이어링](./spring-beans/04-의존성-주입과-오토와이어링.md)
  - [05. 프로퍼티 바인딩과 타입 변환](./spring-beans/05-프로퍼티-바인딩과-타입변환.md)
  - [06. 설정 로딩과 팩토리 후처리](./spring-beans/06-설정-로딩과-팩토리-후처리.md)
  - [07. AOT 빈 등록과 코드 생성](./spring-beans/07-AOT-빈등록과-코드생성.md)
- **[spring-context](./spring-context/README.md)** — ApplicationContext. 어노테이션 설정·이벤트·스케줄링·캐시·검증.
  - [01. ApplicationContext와 refresh() 부팅 시퀀스](./spring-context/01-applicationcontext-와-refresh.md)
  - [02. 어노테이션 설정과 Configuration 클래스 처리](./spring-context/02-어노테이션-설정.md)
  - [03. 이벤트 발행과 리스너](./spring-context/03-이벤트.md)
  - [04. 라이프사이클·스케줄링·비동기](./spring-context/04-라이프사이클-스케줄링.md)
  - [05. 캐시 추상화](./spring-context/05-캐시.md)
  - [06. 검증·국제화·포매팅](./spring-context/06-검증-i18n-포매팅.md)

### 2. AOP · 표현식

- **[spring-aop](./spring-aop/README.md)** — 프록시 기반 AOP. Advice/Pointcut/Advisor, JDK/CGLIB 프록시.
  - [01. 핵심 개념 — Advice · Pointcut · Advisor](./spring-aop/01-핵심-개념-Advice-Pointcut-Advisor.md)
  - [02. 프록시 생성 — JDK 동적 프록시 vs CGLIB](./spring-aop/02-프록시-생성-JDK-CGLIB.md)
  - [03. 인터셉터 체인과 호출 흐름](./spring-aop/03-인터셉터-체인과-호출-흐름.md)
  - [04. 자동 프록시 생성기 (Auto-Proxy Creator)](./spring-aop/04-자동-프록시-생성기.md)
  - [05. @AspectJ 지원](./spring-aop/05-AspectJ-지원.md)
  - [06. TargetSource와 어댑터 레지스트리](./spring-aop/06-TargetSource와-어댑터.md)
- **[spring-aspects](./spring-aspects/README.md)** — AspectJ 컴파일타임/로드타임 위빙 애스펙트.
  - [01. AspectJ 위빙 개요 — 왜 프록시 대신 위빙인가](./spring-aspects/01-aspectj-위빙-개요.md)
  - [02. @Configurable — DI 꽂기](./spring-aspects/02-configurable-도메인객체-주입.md)
  - [03. 트랜잭션 애스펙트](./spring-aspects/03-트랜잭션-애스펙트.md)
  - [04. 캐시 애스펙트](./spring-aspects/04-캐시-애스펙트.md)
  - [05. Async 애스펙트](./spring-aspects/05-async-애스펙트.md)
- **[spring-expression](./spring-expression/README.md)** — SpEL. 런타임 표현식 파싱·평가·컴파일.
  - [01. 핵심 개념과 아키텍처](./spring-expression/01-핵심-개념과-아키텍처.md)
  - [02. 파싱과 AST](./spring-expression/02-파싱과-AST.md)
  - [03. 평가 실행 흐름](./spring-expression/03-평가-실행-흐름.md)
  - [04. 평가 컨텍스트와 확장점](./spring-expression/04-평가-컨텍스트와-확장점.md)
  - [05. 컴파일러와 바이트코드](./spring-expression/05-컴파일러와-바이트코드.md)
  - [06. 템플릿 표현식과 common 패키지](./spring-expression/06-템플릿-표현식과-common.md)

### 3. 데이터 액세스 · 트랜잭션

- **[spring-tx](./spring-tx/README.md)** — 트랜잭션 추상화. PlatformTransactionManager, `@Transactional`, 전파.
  - [01. 트랜잭션 추상화 핵심 모델](./spring-tx/01-핵심-추상화-모델.md)
  - [02. 전파와 동기화 엔진](./spring-tx/02-전파와-동기화-엔진.md)
  - [03. 선언적 트랜잭션: AOP 인터셉터 계층](./spring-tx/03-선언적-트랜잭션-인터셉터.md)
  - [04. 애너테이션 구동 구성](./spring-tx/04-애너테이션-구동-구성.md)
  - [05. 프로그래밍적·리액티브 트랜잭션](./spring-tx/05-프로그래밍적-리액티브-트랜잭션.md)
  - [06. 트랜잭션 이벤트 · DAO 예외 변환 · JTA](./spring-tx/06-이벤트-예외변환-jta.md)
- **[spring-jdbc](./spring-jdbc/README.md)** — JDBC 데이터 액세스. JdbcTemplate, JdbcClient, 예외 변환.
  - [01. 개요와 아키텍처](./spring-jdbc/01-개요와-아키텍처.md)
  - [02. jdbc.core: 템플릿과 콜백](./spring-jdbc/02-jdbc-core-템플릿과-콜백.md)
  - [03. namedparam: 이름 기반 파라미터와 SQL 파싱](./spring-jdbc/03-named-parameter-와-sql-파싱.md)
  - [04. JdbcClient와 메타데이터 기반 연산](./spring-jdbc/04-jdbcclient-와-simple-연산.md)
  - [05. datasource: 커넥션과 트랜잭션 연동](./spring-jdbc/05-datasource-와-트랜잭션-연동.md)
  - [06. 예외 변환(translation)](./spring-jdbc/06-예외-변환-translation.md)
  - [07. support와 부가 인프라](./spring-jdbc/07-support-와-부가-인프라.md)
- **[spring-orm](./spring-orm/README.md)** — JPA/Hibernate 통합. EntityManager 관리, JpaTransactionManager.
  - [01. 아키텍처 개관](./spring-orm/01-아키텍처-개관.md)
  - [02. EntityManagerFactory 부트스트랩](./spring-orm/02-EntityManagerFactory-부트스트랩.md)
  - [03. EntityManager 관리와 프록시](./spring-orm/03-EntityManager-관리와-프록시.md)
  - [04. JpaTransactionManager와 트랜잭션](./spring-orm/04-JpaTransactionManager-트랜잭션.md)
  - [05. Vendor와 Hibernate 통합](./spring-orm/05-Vendor와-Hibernate-통합.md)
  - [06. OSIV와 예외 변환](./spring-orm/06-OSIV와-예외변환.md)
- **[spring-r2dbc](./spring-r2dbc/README.md)** — 리액티브 관계형 데이터 접근. DatabaseClient, 리액티브 트랜잭션.
  - [01. 아키텍처 개관](./spring-r2dbc/01-아키텍처-개관.md)
  - [02. DatabaseClient 실행 파이프라인](./spring-r2dbc/02-DatabaseClient-실행파이프라인.md)
  - [03. 바인딩과 명명 파라미터](./spring-r2dbc/03-바인딩과-명명파라미터.md)
  - [04. 커넥션과 리액티브 트랜잭션](./spring-r2dbc/04-커넥션과-리액티브-트랜잭션.md)
  - [05. 커넥션 팩토리 인프라](./spring-r2dbc/05-커넥션팩토리-인프라.md)

### 4. 웹

- **[spring-web](./spring-web/README.md)** — HTTP 공통 기반. 메시지 변환, 클라이언트, CORS, 멀티파트, 리액티브 코덱.
  - [01. HTTP 메시지 기반 타입](./spring-web/01-HTTP-메시지-기반-타입.md)
  - [02. 메시지 변환 — HttpMessageConverter](./spring-web/02-메시지-변환-HttpMessageConverter.md)
  - [03. HTTP 클라이언트 — RestClient와 RestTemplate](./spring-web/03-HTTP-클라이언트-RestClient와-RestTemplate.md)
  - [04. 콘텐츠 협상 · CORS · 필터](./spring-web/04-콘텐츠-협상-CORS-필터.md)
  - [05. 멀티파트와 요청 바인딩](./spring-web/05-멀티파트와-요청-바인딩.md)
  - [06. 리액티브 HTTP 기반과 코덱](./spring-web/06-리액티브-HTTP-기반과-코덱.md)
  - [07. 선언적 HTTP 인터페이스 클라이언트](./spring-web/07-선언적-HTTP-인터페이스-클라이언트.md)
- **[spring-webmvc](./spring-webmvc/README.md)** — Servlet 기반 MVC. DispatcherServlet, 핸들러 매핑/어댑터, 뷰.
  - [01. DispatcherServlet — 프론트 컨트롤러와 요청 처리 흐름](./spring-webmvc/01-디스패처서블릿-요청-처리-흐름.md)
  - [02. HandlerMapping — 요청을 핸들러로 연결하기](./spring-webmvc/02-핸들러매핑.md)
  - [03. HandlerAdapter — 애너테이션 컨트롤러 실행 엔진](./spring-webmvc/03-핸들러어댑터와-애너테이션-컨트롤러.md)
  - [04. View / ViewResolver — 모델을 응답으로 렌더링하기](./spring-webmvc/04-뷰와-뷰리졸버.md)
  - [05. 예외 처리 — HandlerExceptionResolver](./spring-webmvc/05-예외-처리.md)
  - [06. 함수형 엔드포인트 — RouterFunction](./spring-webmvc/06-함수형-엔드포인트.md)
  - [07. MVC 설정 — @EnableWebMvc, WebMvcConfigurer](./spring-webmvc/07-MVC-설정.md)
- **[spring-webflux](./spring-webflux/README.md)** — 리액티브 웹. WebHandler, 함수형 라우팅, WebClient.
  - [01. 디스패치 아키텍처와 3대 계약](./spring-webflux/01-디스패치-아키텍처.md)
  - [02. 애너테이션 컨트롤러 처리](./spring-webflux/02-애너테이션-컨트롤러.md)
  - [03. ArgumentResolver와 ResultHandler](./spring-webflux/03-리졸버와-결과처리.md)
  - [04. 함수형 엔드포인트 라우팅](./spring-webflux/04-함수형-엔드포인트.md)
  - [05. WebClient — 리액티브 HTTP 클라이언트](./spring-webflux/05-webclient.md)
  - [06. WebSocket과 WebFlux 설정](./spring-webflux/06-websocket과-설정.md)

### 5. 메시징 · 통합

- **[spring-messaging](./spring-messaging/README.md)** — 메시징 추상화. Message/Channel/Handler, STOMP, RSocket.
  - [01. 메시지 기본 추상화 — Message · Channel · Handler](./spring-messaging/01-메시지-기본-추상화.md)
  - [02. 페이로드 변환과 메시징 템플릿](./spring-messaging/02-변환과-템플릿.md)
  - [03. 메서드 핸들러 — @MessageMapping 처리 엔진](./spring-messaging/03-메서드-핸들러.md)
  - [04. STOMP와 SimpMessaging 브로커](./spring-messaging/04-STOMP와-SimpMessaging.md)
  - [05. RSocket 통합과 TCP 전송](./spring-messaging/05-RSocket와-TCP.md)
- **[spring-jms](./spring-jms/README.md)** — JMS 통합. JmsTemplate, 리스너 컨테이너, `@JmsListener`.
  - [01. 아키텍처와 패키지 구조](./spring-jms/01-아키텍처와-패키지-구조.md)
  - [02. JmsTemplate과 동기 메시징](./spring-jms/02-JmsTemplate과-동기-메시징.md)
  - [03. 연결과 트랜잭션](./spring-jms/03-연결과-트랜잭션.md)
  - [04. 리스너 컨테이너](./spring-jms/04-리스너-컨테이너.md)
  - [05. 애노테이션 기반 리스너](./spring-jms/05-애노테이션-기반-리스너.md)
  - [06. 메시지 변환과 지원](./spring-jms/06-메시지-변환과-지원.md)
- **[spring-websocket](./spring-websocket/README.md)** — WebSocket, SockJS, STOMP over WebSocket.
  - [01. WebSocket 핵심 API와 세션 모델](./spring-websocket/01-websocket-핵심-api와-세션-모델.md)
  - [02. 서버 핸드셰이크와 업그레이드](./spring-websocket/02-서버-핸드셰이크와-업그레이드.md)
  - [03. SockJS 폴백 프로토콜](./spring-websocket/03-sockjs-폴백-프로토콜.md)
  - [04. STOMP over WebSocket](./spring-websocket/04-stomp-over-websocket.md)
  - [05. 설정 DSL과 부트스트랩](./spring-websocket/05-설정-DSL과-부트스트랩.md)
  - [06. 클라이언트](./spring-websocket/06-클라이언트.md)
- **[spring-oxm](./spring-oxm/README.md)** — 객체와 XML 사이의 변환 추상화 (Marshaller/Unmarshaller).
  - [01. 핵심 추상화 — Marshaller·Unmarshaller와 예외 계층](./spring-oxm/01-핵심-추상화.md)
  - [02. AbstractMarshaller — Source/Result 디스패치](./spring-oxm/02-추상-기반-클래스.md)
  - [03. Jaxb2Marshaller — JAXB 통합과 보안](./spring-oxm/03-jaxb2-marshaller.md)
  - [04. XStreamMarshaller와 XML 네임스페이스 설정](./spring-oxm/04-xstream과-설정.md)
- **[spring-context-support](./spring-context-support/README.md)** — 부가 통합. 캐시(Caffeine/JCache), 메일, Quartz, FreeMarker.
  - [01. 캐시 어댑터: Caffeine · JCache · 트랜잭션 인지 캐시](./spring-context-support/01-캐시-어댑터-caffeine-jcache-트랜잭션.md)
  - [02. JSR-107 캐시 애너테이션 인터셉션](./spring-context-support/02-jsr107-캐시-애너테이션-인터셉션.md)
  - [03. 메일 추상화와 Jakarta Mail 통합](./spring-context-support/03-메일-추상화와-javamail.md)
  - [04. Quartz 스케줄링 통합](./spring-context-support/04-quartz-스케줄링-통합.md)
  - [05. FreeMarker 템플릿 구성](./spring-context-support/05-freemarker-템플릿-구성.md)

### 6. 테스트

- **[spring-test](./spring-test/README.md)** — 통합 테스트 인프라. TestContext 프레임워크, MockMvc, WebTestClient.
  - [01. TestContext 프레임워크 개요](./spring-test/01-TestContext-프레임워크-개요.md)
  - [02. 컨텍스트 로딩과 캐싱](./spring-test/02-컨텍스트-로딩과-캐싱.md)
  - [03. JUnit·TestNG 통합과 의존성 주입](./spring-test/03-JUnit-TestNG-통합과-의존성-주입.md)
  - [04. 트랜잭션과 SQL 테스트](./spring-test/04-트랜잭션과-SQL-테스트.md)
  - [05. Bean Override와 애플리케이션 이벤트](./spring-test/05-BeanOverride와-애플리케이션-이벤트.md)
  - [06. MockMvc와 WebTestClient](./spring-test/06-MockMvc와-WebTestClient.md)
  - [07. Mock 객체와 테스트 유틸리티](./spring-test/07-Mock-객체와-테스트-유틸리티.md)
- **[spring-core-test](./spring-core-test/README.md)** — AOT/코어 테스트 지원 도구 (TestCompiler, RuntimeHints Agent).
  - [01. 모듈 지형도: 네 패키지, 두 개의 축](./spring-core-test/01-모듈-지형도.md)
  - [02. TestCompiler: 메모리 안에서 자바를 컴파일하다](./spring-core-test/02-TestCompiler-동적-컴파일.md)
  - [03. @CompileWithForkedClassLoader: 클래스패스를 격리하다](./spring-core-test/03-포크된-클래스로더-격리.md)
  - [04. AOT 생성 결과를 컴파일러로 잇는 브리지](./spring-core-test/04-AOT-생성-테스트-브리지.md)
  - [05. RuntimeHints Agent: 바이트코드로 리플렉션을 추적하다](./spring-core-test/05-RuntimeHints-Agent.md)

### 7. 빌드 · 런타임 도구

- **[spring-instrument](./spring-instrument/README.md)** — JVM 계측 진입점. 자바 에이전트, 로드타임 위빙 연결.
  - [01. 자바 에이전트와 InstrumentationSavingAgent](./spring-instrument/01-자바-에이전트와-계측.md)
  - [02. LoadTimeWeaver와의 연결](./spring-instrument/02-로드타임-위빙-연결.md)
- **[spring-context-indexer](./spring-context-indexer/README.md)** — 컴파일타임 컴포넌트 인덱서 (`@Indexed` 메타데이터 생성).
  - [01. 애너테이션 프로세서 구조](./spring-context-indexer/01-애너테이션-프로세서-구조.md)
  - [02. 스테레오타입 수집](./spring-context-indexer/02-스테레오타입-수집.md)
  - [03. 메타데이터 모델과 저장, 증분 빌드](./spring-context-indexer/03-메타데이터-저장과-증분빌드.md)

---

## 표기 규약

집필 규약(고도, 문체, ASCII 다이어그램 규칙, 챕터 골격)은 [STYLE-GUIDE.md](./STYLE-GUIDE.md)에 정리되어 있다.

> 총 22개 모듈 · 약 125개 챕터. Spring Framework 7.1.0-SNAPSHOT 소스 기준으로 작성되었다.

---

## 출처 및 라이선스

- 이 해설서는 [Spring Framework](https://github.com/spring-projects/spring-framework) **7.1.0-SNAPSHOT** 소스 코드를 분석해 작성한 **학습용 2차 저작물(한글 해설)** 이다.
- 원본 Spring Framework는 **Apache License 2.0** 하에 배포되며, 저작권은 원저작자(VMware/Broadcom 및 기여자들)에게 있다.
- 본 문서(텍스트·다이어그램)는 **[Creative Commons BY 4.0](https://creativecommons.org/licenses/by/4.0/)** 으로 제공된다. 인용된 코드 조각의 저작권·라이선스는 원본 Apache-2.0을 따른다. 자세한 내용은 [LICENSE](./LICENSE) 참고.
- 본 저장소는 **비공식 학습 자료**이며 Spring 프로젝트/Broadcom과 제휴·보증 관계가 없다.
