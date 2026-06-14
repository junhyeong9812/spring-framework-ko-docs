# spring-web — HTTP 공통 기반

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

`spring-web`은 서블릿 MVC(`spring-webmvc`)와 리액티브 WebFlux(`spring-webflux`)가 **함께 딛고 서는 HTTP 공통 기반**이다. HTTP 메시지를 표현하는 타입, 자바 객체 ↔ HTTP 바디를 변환하는 `HttpMessageConverter`/codec, HTTP 클라이언트(`RestClient`/`RestTemplate`), 멀티파트, CORS, 서블릿 필터, 콘텐츠 협상, 선언적 HTTP 인터페이스 클라이언트를 모두 이 모듈에 담는다.

## 이 모듈이 푸는 문제

웹 프레임워크를 만들 때 반복적으로 부딪히는 문제들이 있다.

- **HTTP를 어떻게 타입으로 표현할 것인가** — 헤더, 메서드, 상태 코드, 미디어 타입, 바디를 자바 타입으로 모델링해야 한다. (`HttpHeaders`, `HttpMethod`, `MediaType`, `HttpStatusCode`, `HttpEntity`)
- **객체와 바이트 스트림 사이를 누가 변환하는가** — `User` 객체를 JSON으로, 폼 데이터를 `MultiValueMap`으로 바꾸는 일을 한 곳에 모아야 서버와 클라이언트가 같은 규칙을 공유한다. (`HttpMessageConverter`)
- **서블릿과 리액티브, 두 세계를 어떻게 같은 추상화로 묶는가** — 명령형 `InputStream` 기반과 리액티브 `Flux<DataBuffer>` 기반은 다르지만, 그 위의 메시지/헤더/협상 로직은 공유되어야 한다.
- **HTTP 클라이언트를 어떻게 일관되게 제공하는가** — JDK `HttpClient`, Apache HttpComponents, Jetty, Reactor Netty 등 라이브러리가 달라도 동일한 API로 호출하고, 인터셉터/변환을 끼울 수 있어야 한다.

`spring-web`은 이 문제들을 인터페이스 + 전략(Strategy) + 어댑터 패턴으로 풀어, 상위 두 웹 모듈이 같은 어휘를 쓰도록 만든다.

## 의존 관계

```
   ┌───────────────┐      ┌───────────────┐
   │ spring-webmvc │      │ spring-webflux│   ← spring-web을 사용하는 상위 모듈
   └───────┬───────┘      └───────┬───────┘
           └──────────┬───────────┘
                      ▼
              ┌───────────────┐
              │  spring-web    │   ← 이 모듈
              └───────┬───────┘
                      │ 의존
        ┌─────────────┼──────────────┐
        ▼             ▼              ▼
  spring-core   spring-beans   spring-context
  (DataBuffer,  (BeanFactory)  (ApplicationContext,
   MimeType,                    환경/이벤트)
   ResolvableType)
        ▲
        │ 선택적: spring-oxm(XML), Jackson/Gson(JSON),
        │ Reactor Netty/Jetty/HttpComponents(클라이언트),
        │ Servlet API(서블릿 측), micrometer(관측)
```

- **의존하는 모듈**: `spring-core`(`DataBuffer`, `MimeType`, `ResolvableType`, `ConversionService`), `spring-beans`, `spring-context`.
- **의존받는 모듈**: `spring-webmvc`, `spring-webflux`, `spring-messaging`(STOMP/WebSocket 일부), `spring-test`.
- **선택 의존**: Servlet API, Jackson/Gson/JSON-B, Reactor, Netty/Jetty/Apache HttpComponents, micrometer-observation 등은 classpath에 있을 때만 활성화된다(런타임 감지).

## 내부 목차

1. [01-HTTP-메시지-기반-타입.md](01-HTTP-메시지-기반-타입.md) — `http` 패키지의 핵심 타입들. 헤더·메서드·상태·미디어타입·엔티티·`ProblemDetail`까지, HTTP를 자바 타입으로 모델링한 어휘.
2. [02-메시지-변환-HttpMessageConverter.md](02-메시지-변환-HttpMessageConverter.md) — 객체 ↔ HTTP 바디 변환 전략. `HttpMessageConverter` 계층과 JSON/XML/폼 구현, 7.0의 `HttpMessageConverters` 레지스트리.
3. [03-HTTP-클라이언트-RestClient와-RestTemplate.md](03-HTTP-클라이언트-RestClient와-RestTemplate.md) — `ClientHttpRequestFactory` 추상화와 그 위의 `RestClient`(fluent)·`RestTemplate`(전통) 동작 흐름.
4. [04-콘텐츠-협상-CORS-필터.md](04-콘텐츠-협상-CORS-필터.md) — `ContentNegotiation`(Accept 협상)·API 버저닝, `cors` 패키지, `filter` 패키지(서블릿 필터 기반 인프라).
5. [05-멀티파트와-요청-바인딩.md](05-멀티파트와-요청-바인딩.md) — 파일 업로드(`MultipartResolver`/`MultipartFile`), `WebDataBinder`/`ServletRequestDataBinder`, `web.bind.annotation`의 매핑 애너테이션, `NativeWebRequest`.
6. [06-리액티브-HTTP-기반과-코덱.md](06-리액티브-HTTP-기반과-코덱.md) — 논블로킹 측 토대. `HttpHandler`/`ServerHttpRequest`, `ServerWebExchange`/`WebFilter`, `Encoder`/`Decoder` 기반 codec과 리액티브 멀티파트.
7. [07-선언적-HTTP-인터페이스-클라이언트.md](07-선언적-HTTP-인터페이스-클라이언트.md) — `@HttpExchange` 인터페이스에서 `HttpServiceProxyFactory`로 클라이언트 프록시를 만드는 메커니즘.

## 전체 패키지 구조 ASCII 맵

```
org.springframework
├── http                         ── HTTP 메시지 모델 (서버/클라이언트 공통)  [01장]
│   ├── (root)  HttpHeaders, HttpMethod, MediaType, HttpStatus(Code),
│   │            HttpEntity, RequestEntity, ResponseEntity, ProblemDetail,
│   │            HttpInputMessage/HttpOutputMessage, ContentDisposition, ETag …
│   ├── converter                ── 객체 ↔ 바디 변환 (명령형/블로킹)         [02장]
│   │   ├── json / xml / cbor / yaml / smile / protobuf / feed
│   │   └── support
│   ├── client                   ── 클라이언트 요청 팩토리/요청·응답 추상화   [03장]
│   │   ├── reactive             ── 리액티브 ClientHttpConnector             [06장]
│   │   ├── observation / support
│   ├── server                   ── 서블릿 ServerHttpRequest/Response 어댑터  [06장]
│   │   ├── reactive             ── 리액티브 HttpHandler/ServerHttpRequest    [06장]
│   │   └── observation
│   ├── codec                    ── Encoder/Decoder 기반 리액티브 변환        [06장]
│   │   ├── json / xml / cbor / smile / protobuf / multipart / support
│   └── support                  ── 헤더 어댑터(Netty/Jetty/HttpComponents)
│
└── web
    ├── (root)  HttpRequestHandler, ErrorResponse, *Exception,
    │            WebApplicationInitializer, SpringServletContainerInitializer
    ├── accept                   ── 콘텐츠 협상 + API 버저닝                 [04장]
    ├── client                   ── RestClient, RestTemplate, 에러 핸들러     [03장]
    │   └── support              ── RestClientAdapter / RestTemplateAdapter   [07장]
    ├── cors                     ── CORS 설정/처리 (서블릿)                   [04장]
    │   └── reactive             ── CORS (리액티브)                          [04/06장]
    ├── filter                   ── 서블릿 Filter 인프라                      [04장]
    │   └── reactive             ── WebFilter 구현                           [06장]
    ├── multipart                ── 파일 업로드 추상화                       [05장]
    │   └── support              ── Standard/MultipartResolver 구현
    ├── bind                     ── WebDataBinder, @RequestParam 등 매핑      [05장]
    │   ├── annotation           ── @RequestMapping/@GetMapping/@RequestBody …
    │   └── support
    ├── method                   ── HandlerMethod, 인자/반환 처리 공통        [05장]
    │   ├── annotation
    │   └── support
    ├── context                  ── WebApplicationContext, 부트스트랩 리스너
    │   ├── request              ── WebRequest/NativeWebRequest, 비동기, 스코프 [05장]
    │   └── support
    ├── server                   ── 리액티브 WebHandler/WebFilter/Exchange    [06장]
    │   ├── adapter / handler / session / i18n
    ├── service                  ── 선언적 HTTP 인터페이스 클라이언트          [07장]
    │   ├── annotation (@HttpExchange) / invoker / registry
    ├── util                     ── UriComponentsBuilder, PathPattern, 인코딩
    │   └── pattern              ── PathPattern 파서/매칭
    └── jsf                      ── (레거시) JSF 통합
```

> 각 장은 위 맵의 한 영역씩을 "왜 존재하고 호출되면 무슨 일이 일어나는가" 관점으로 해부한다. 서블릿(명령형)과 리액티브가 한 모듈에 공존하므로, 1~5장은 주로 명령형 흐름, 6장은 리액티브 토대를 다룬다.
