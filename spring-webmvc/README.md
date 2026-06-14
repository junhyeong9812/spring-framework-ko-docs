# spring-webmvc — Servlet 기반 MVC 프레임워크

> 버전: Spring Framework 7.1.0-SNAPSHOT
> 소스: `spring-webmvc/src/main/java/org/springframework/web/servlet`

## 한 줄 정의

`spring-webmvc`는 **Servlet API 위에서 동작하는 동기식 MVC 프레임워크**다. 단 하나의 `DispatcherServlet`(프론트 컨트롤러)이 모든 HTTP 요청을 받아, "어떤 핸들러로 보낼지(HandlerMapping) → 어떻게 실행할지(HandlerAdapter) → 결과를 어떻게 응답으로 바꿀지(View/메시지 컨버터)"를 조립 가능한 전략 객체들에게 위임한다.

## 이 모듈이 푸는 문제

HTTP 요청 하나를 처리하려면 다음 일들이 모두 필요하다.

- URL/메서드/헤더를 보고 **어느 컨트롤러 메서드를 부를지** 결정한다.
- 요청에서 값을 뽑아 **메서드 인자로 바인딩**한다 (`@RequestParam`, `@PathVariable`, `@RequestBody` ...).
- 메서드 **반환값을 응답으로 변환**한다 (뷰 렌더링 또는 JSON 직렬화).
- 도중에 터진 **예외를 응답으로 변환**한다.
- 인터셉터, 멀티파트, 로케일, CORS, 비동기 같은 **횡단 관심사**를 끼워 넣는다.

이걸 매번 서블릿마다 직접 짜는 대신, `spring-webmvc`는 이 전 과정을 **하나의 디스패치 루프 + 교체 가능한 전략(SPI) 묶음**으로 표준화한다. 사용자는 `@Controller` 메서드(애너테이션 방식)나 `RouterFunction`(함수형 방식)만 작성하면 된다.

## 의존 관계

```
        ┌──────────────────────────────────────────────┐
        │              spring-webmvc                     │
        │  DispatcherServlet / HandlerMapping / Adapter  │
        │  View / ViewResolver / ExceptionResolver       │
        └───────────────────┬───────────────────────────┘
                            │ 의존
   ┌───────────────┬────────┼─────────────┬──────────────┐
   ▼               ▼        ▼             ▼              ▼
spring-web    spring-context  spring-beans  spring-core   spring-aop
(HttpMessage  (Application    (BeanFactory) (ResolvableT.)(프록시 처리)
 Converter,    Context,
 HandlerMethod 이벤트)
 ArgumentRes.,
 multipart,
 cors)
```

- **spring-web** : 가장 중요한 토대. `HttpMessageConverter`, `HandlerMethod`, `HandlerMethodArgumentResolver`/`...ReturnValueHandler` 의 공통 추상, `MultipartResolver`, `cors`, 비동기(`WebAsyncManager`)가 모두 여기에 있다. webmvc는 이 부품들을 Servlet 환경에 맞게 조립할 뿐이다.
- **spring-context** : `DispatcherServlet`이 띄우는 `WebApplicationContext`, 이벤트 발행, `@EnableWebMvc` 같은 자바 설정.
- **spring-beans / spring-core** : 빈 조회, `ResolvableType`, `Ordered` 정렬 등.
- **의존받는 쪽** : Spring Boot 의 `spring-boot-starter-web`이 이 모듈을 자동 구성한다. 동일한 컨트롤러 프로그래밍 모델의 리액티브 버전은 별도 모듈 `spring-webflux`다(런타임 공유 없음).

## 하위 챕터 목차

1. [01-디스패처서블릿-요청-처리-흐름.md](01-디스패처서블릿-요청-처리-흐름.md) — 프론트 컨트롤러의 초기화와 `doDispatch` 루프. 모든 것의 중심.
2. [02-핸들러매핑.md](02-핸들러매핑.md) — 요청을 핸들러로 연결한다. `RequestMappingHandlerMapping`, 매핑 레지스트리, 인터셉터, CORS.
3. [03-핸들러어댑터와-애너테이션-컨트롤러.md](03-핸들러어댑터와-애너테이션-컨트롤러.md) — `@Controller` 메서드 실행. 인자 리졸버 / 반환값 핸들러 / 메시지 컨버터.
4. [04-뷰와-뷰리졸버.md](04-뷰와-뷰리졸버.md) — 모델을 응답으로 렌더링한다. `ViewResolver`, `View`, 콘텐츠 협상.
5. [05-예외-처리.md](05-예외-처리.md) — 핸들러에서 터진 예외를 응답으로. `HandlerExceptionResolver`, `@ExceptionHandler`, `@ControllerAdvice`.
6. [06-함수형-엔드포인트.md](06-함수형-엔드포인트.md) — 애너테이션 없는 람다식 라우팅. `RouterFunction`, `RequestPredicates`, `ServerResponse`.
7. [07-MVC-설정.md](07-MVC-설정.md) — `@EnableWebMvc`, `WebMvcConfigurer`, `WebMvcConfigurationSupport` 가 위 전략들을 한 번에 묶어주는 방식.

## 전체 패키지 구조 ASCII 맵

```
org.springframework.web.servlet
│
├─ (루트) ─────────────── 핵심 SPI 인터페이스 + 프론트 컨트롤러
│    DispatcherServlet, FrameworkServlet, HttpServletBean
│    HandlerMapping, HandlerAdapter, HandlerExceptionResolver
│    HandlerInterceptor, HandlerExecutionChain
│    View, ViewResolver, ModelAndView, SmartView
│    LocaleResolver, FlashMap, RequestToViewNameTranslator
│
├─ handler ─────────────── HandlerMapping 공통 기반
│    AbstractHandlerMapping, AbstractHandlerMethodMapping
│    AbstractUrlHandlerMapping, BeanNameUrlHandlerMapping
│    MappedInterceptor, HandlerExceptionResolverComposite
│
├─ mvc ─────────────────── 구식(Controller 인터페이스) + 어댑터
│    Controller, AbstractController, SimpleControllerHandlerAdapter
│    HttpRequestHandlerAdapter, ParameterizableViewController
│    └─ method ──────────── @RequestMapping 의 핵심
│       │  RequestMappingInfo, RequestMappingInfoHandlerMapping
│       │  AbstractHandlerMethodAdapter
│       ├─ condition ────── 매핑 조건(경로/메서드/헤더/미디어타입/버전)
│       │     PathPatternsRequestCondition, ProducesRequestCondition ...
│       └─ annotation ───── 애너테이션 컨트롤러 엔진 (가장 큰 패키지)
│             RequestMappingHandlerMapping, RequestMappingHandlerAdapter
│             ServletInvocableHandlerMethod
│             ExceptionHandlerExceptionResolver
│             *MethodArgumentResolver / *ReturnValueHandler 다수
│             ResponseBodyEmitter, SseEmitter, StreamingResponseBody
│    └─ annotation, support ─ ResponseStatusExceptionResolver,
│                            DefaultHandlerExceptionResolver, RedirectAttributes
│
├─ view ────────────────── View / ViewResolver 구현
│    AbstractView, InternalResourceView(JSP), RedirectView
│    UrlBasedViewResolver, ContentNegotiatingViewResolver
│    AbstractJacksonView, FragmentsRendering
│    └─ json, xml, feed, document, freemarker, groovy, script (템플릿별)
│
├─ function ────────────── 함수형 엔드포인트
│    RouterFunction(s), RequestPredicate(s), HandlerFunction
│    ServerRequest, ServerResponse, EntityResponse, RenderingResponse
│    └─ support ────────── RouterFunctionMapping, HandlerFunctionAdapter
│
├─ config.annotation ───── 자바 설정 DSL
│    EnableWebMvc, WebMvcConfigurer, WebMvcConfigurationSupport
│    DelegatingWebMvcConfiguration, *Registry / *Registration
│
├─ resource ────────────── 정적 리소스 핸들링/버전 전략
│    ResourceHttpRequestHandler, ResourceResolver, VersionStrategy
│
├─ support ─────────────── 부가 지원
│    RequestContext, RequestContextUtils, FlashMapManager 구현
│    Abstract(Annotation)DispatcherServletInitializer (web.xml 대체)
│
├─ i18n ────────────────── LocaleResolver 구현(Accept/Cookie/Session)
├─ mvc.support ─────────── DefaultHandlerExceptionResolver 등
└─ tags ────────────────── JSP 태그 라이브러리(form 포함)
```

> 읽는 순서 제안: 01(전체 골격) → 02·03(요청→핸들러→실행) → 04·05(응답·예외) → 06(대안 모델) → 07(이 모든 걸 묶는 설정). 각 챕터는 독립적으로도 읽히지만 01을 먼저 보면 나머지의 "호출 지점"이 분명해진다.
