# spring-webflux — 리액티브 웹 프레임워크

> Spring Framework 7.1.0-SNAPSHOT 기준. 소스: `spring-webflux/src/main/java`

## 한 줄 정의

`spring-webflux`는 **논블로킹·리액티브 스트림(Reactor `Mono`/`Flux`) 위에서 동작하는 웹 프레임워크**다. Servlet 컨테이너에 묶이지 않은 `ServerWebExchange` 추상화 위에서 애너테이션 컨트롤러와 함수형 엔드포인트를 모두 지원하고, 동일한 리액티브 모델로 동작하는 클라이언트(`WebClient`)와 WebSocket까지 제공한다.

## 이 모듈이 푸는 문제

전통적인 Spring MVC(`spring-webmvc`)는 요청 한 건마다 스레드를 점유하는 블로킹 모델이다. 동시 연결이 많고 I/O 대기가 긴 환경에서는 스레드 풀이 병목이 된다. WebFlux는 이 문제를 다음으로 해결한다.

- **논블로킹 디스패치**: 요청 처리 전 과정이 `Mono<Void>` 한 줄로 합성된다. 핸들러 결과를 기다리는 동안 스레드를 점유하지 않는다.
- **컨테이너 중립**: `ServerWebExchange`/`ServerHttpRequest` 추상화로 Reactor Netty, Undertow, Servlet 3.1+ 컨테이너 위에서 동일하게 동작한다. (HTTP 추상화 자체는 `spring-web`에 있다.)
- **두 가지 프로그래밍 모델**: 익숙한 `@Controller`/`@RequestMapping` 방식과, `RouterFunction`+`HandlerFunction` 으로 라우팅을 코드로 조립하는 함수형 방식을 같은 디스패처 위에서 제공한다.
- **End-to-end 리액티브**: 컨트롤러가 `Mono`/`Flux`를 반환하고, `WebClient`로 외부 호출도 논블로킹으로 이어 붙여 백프레셔를 전 구간에 전파한다.

## 의존 관계

```
        spring-core ──┐  (ReactiveAdapterRegistry, ResolvableType)
       spring-beans ──┤
     spring-context ──┤
        spring-web ───┴──▶  spring-webflux
   (ServerWebExchange,            │
    HttpMessage*,                 ├──▶ 사용처: spring-boot(webflux starter),
    codec, cors,                  │         애플리케이션 컨트롤러/라우터
    HandlerMethod 공통)           └──▶ reactor-core (Mono/Flux) 필수 의존
```

- **의존하는 모듈**: `spring-web`(HTTP 메시지/코덱/`ServerWebExchange`/CORS/`HandlerMethod` 등 공통 웹 인프라), `spring-core`(`ReactiveAdapterRegistry`), `spring-context`, `spring-beans`, 그리고 Reactor.
- **의존받는 쪽**: 애플리케이션과 Spring Boot의 WebFlux 스타터. 같은 추상화를 공유하는 형제 모듈이 `spring-webmvc`(블로킹/Servlet)다.

## 내부 목차

| 장 | 제목 | 다루는 것 |
|----|------|-----------|
| 01 | [디스패치 아키텍처와 3대 계약](01-디스패치-아키텍처.md) | `DispatcherHandler`, `HandlerMapping`/`HandlerAdapter`/`HandlerResultHandler`, `HandlerResult` |
| 02 | [애너테이션 컨트롤러 처리](02-애너테이션-컨트롤러.md) | `RequestMappingHandlerMapping`/`Adapter`, `ControllerMethodResolver`, `InvocableHandlerMethod` |
| 03 | [ArgumentResolver와 ResultHandler](03-리졸버와-결과처리.md) | 인자 해석, `@ResponseBody`/`ResponseEntity`/뷰 결과 처리 |
| 04 | [함수형 엔드포인트 라우팅](04-함수형-엔드포인트.md) | `RouterFunction`, `HandlerFunction`, `RequestPredicates`, `ServerRequest`/`ServerResponse` |
| 05 | [WebClient 리액티브 HTTP 클라이언트](05-webclient.md) | `WebClient`, `ExchangeFunction`, `ExchangeFilterFunction` |
| 06 | [WebSocket과 WebFlux 설정](06-websocket과-설정.md) | `WebSocketHandler`, `@EnableWebFlux`, 뷰/리소스 인프라 |

## 전체 패키지 구조 ASCII 맵

```
org.springframework.web.reactive
│
├── DispatcherHandler            ← 리액티브 프런트 컨트롤러 (WebHandler)
├── HandlerMapping               ┐
├── HandlerAdapter               ├ 3대 디스패치 계약 (01장)
├── HandlerResultHandler         ┘
├── HandlerResult                ← 핸들러 실행 결과 + 예외 핸들러
├── BindingContext               ← DataBinder/Model 컨테이너
│
├── handler/                     ← URL 기반 매핑 공통 기반
│   ├── AbstractHandlerMapping   (CORS·PathPattern·ApiVersion 공통)
│   ├── AbstractUrlHandlerMapping / SimpleUrlHandlerMapping
│   └── WebFluxResponseStatusExceptionHandler
│
├── result/                      ← 핸들러 호출/결과 처리 (02·03장)
│   ├── HandlerResultHandlerSupport  (content negotiation 공통)
│   ├── SimpleHandlerAdapter         (WebHandler 직접 어댑팅)
│   ├── method/
│   │   ├── HandlerMethodArgumentResolver(+Composite/Sync)
│   │   ├── InvocableHandlerMethod / SyncInvocableHandlerMethod
│   │   ├── AbstractHandlerMethodMapping / RequestMappingInfoHandlerMapping
│   │   └── RequestMappingInfo (+condition/ 매칭 조건들)
│   ├── method/annotation/
│   │   ├── RequestMappingHandlerMapping / RequestMappingHandlerAdapter
│   │   ├── ControllerMethodResolver / ModelInitializer
│   │   ├── *MethodArgumentResolver  (@RequestParam/@PathVariable/@RequestBody…)
│   │   └── ResponseBodyResultHandler / ResponseEntityResultHandler
│   └── view/
│       ├── View / ViewResolver / ViewResolutionResultHandler
│       ├── AbstractView / RedirectView / HttpMessageWriterView
│       ├── Rendering / FragmentsRendering
│       └── freemarker/, script/        (템플릿 엔진 연동)
│
├── function/                    ← 함수형 모델 (04·05장)
│   ├── server/                  (서버 측 라우팅)
│   │   ├── RouterFunction / RouterFunctions / RouterFunctionBuilder
│   │   ├── HandlerFunction / HandlerFilterFunction
│   │   ├── RequestPredicate(s)
│   │   ├── ServerRequest / ServerResponse (+EntityResponse/RenderingResponse)
│   │   └── support/  RouterFunctionMapping / HandlerFunctionAdapter
│   │                 ServerResponseResultHandler
│   └── client/                  (WebClient)
│       ├── WebClient / DefaultWebClient(Builder)
│       ├── ExchangeFunction / ExchangeFunctions / ExchangeStrategies
│       ├── ExchangeFilterFunction(s)
│       └── ClientRequest / ClientResponse
│
├── socket/                      ← 리액티브 WebSocket (06장)
│   ├── WebSocketHandler / WebSocketSession / WebSocketMessage
│   ├── server/  WebSocketService / RequestUpgradeStrategy
│   ├── client/  WebSocketClient (ReactorNetty/Standard/Jetty/Tomcat)
│   └── adapter/ 네이티브 세션 ↔ WebSocketSession 어댑터
│
├── config/                      ← @EnableWebFlux DSL (06장)
│   ├── EnableWebFlux / WebFluxConfigurationSupport
│   ├── WebFluxConfigurer(Composite) / DelegatingWebFluxConfiguration
│   └── CorsRegistry / ViewResolverRegistry / ResourceHandlerRegistry …
│
├── accept/                      ← 콘텐츠 협상 + API 버저닝
│   ├── RequestedContentTypeResolver (Header/Parameter/Fixed)
│   └── ApiVersionStrategy / ApiVersionResolver …
│
└── resource/                    ← 정적 리소스 서빙·해싱·캐싱
    ├── ResourceWebHandler / ResourceResolverChain
    └── VersionResourceResolver / CachingResourceResolver …
```

각 장은 위 패키지 중 아키텍처적으로 중요한 타입만 골라 "왜 존재하고 호출되면 무슨 일이 일어나는지"를 따라간다.
