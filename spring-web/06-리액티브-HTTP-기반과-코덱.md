# 06. 리액티브 HTTP 기반과 코덱

## 무엇을 / 왜

지금까지(1~5장)는 주로 명령형/블로킹 세계였다. 요청 바디는 `InputStream`, 응답은 `OutputStream`, 변환기는 동기 `read`/`write`. 하지만 `spring-webflux`는 **논블로킹**이다. 바디는 `Flux<DataBuffer>`(흘러오는 바이트 청크), 모든 동작은 `Mono`/`Flux`로 표현된다. 같은 HTTP 개념을 이 리액티브 모델 위에서 다시 정의해야 한다.

`spring-web`은 이 리액티브 토대를 **WebFlux와 분리해** 이 모듈에 담는다. 그래야 서버 엔진(Reactor Netty/Jetty/서블릿 3.1 비동기)과 클라이언트(`WebClient`)가 공통 추상을 공유한다. 이 장은 ① 리액티브 HTTP 메시지(`http.server.reactive`/`http.client.reactive`), ② 그 위의 `ServerWebExchange`/`WebFilter`(`web.server`), ③ `Encoder`/`Decoder` 기반 codec(`http.codec`)을 다룬다.

## 핵심 타입

```
리액티브 HTTP 메시지 (http.server.reactive)
  HttpHandler          handle(ServerHttpRequest, ServerHttpResponse) : Mono<Void>
  ServerHttpRequest    extends HttpRequest, ReactiveHttpInputMessage
                        getBody() : Flux<DataBuffer>
  ServerHttpResponse   extends ReactiveHttpOutputMessage
                        writeWith(Publisher<DataBuffer>) : Mono<Void>

리액티브 클라이언트 (http.client.reactive)
  ClientHttpConnector  connect(method, uri, requestCallback) : Mono<ClientHttpResponse>
        └ Reactor / Jetty / JDK / HttpComponents 커넥터

웹 핸들링 추상 (web.server)
  WebHandler   handle(ServerWebExchange) : Mono<Void>
  WebFilter    filter(exchange, chain)   : Mono<Void>   (체인)
  WebExceptionHandler / ServerWebExchange / WebSession
        └ HttpWebHandlerAdapter : WebHandler → HttpHandler 로 변환
        └ WebHttpHandlerBuilder : 필터·예외핸들러 조립

코덱 (http.codec)
  Encoder<T> / Decoder<T>  (spring-core, 순수 바이트 ↔ 객체)
        │ 감싸기(adapt)
        ▼
  HttpMessageWriter<T>  write(Publisher<T>, …, ReactiveHttpOutputMessage) : Mono<Void>
  HttpMessageReader<T>  read(...) : Flux<T> / readMono(...) : Mono<T>
        └ EncoderHttpMessageWriter / DecoderHttpMessageReader (어댑터)
  CodecConfigurer (Client/Server) : 코덱 묶음 구성
```

### HttpHandler / ServerHttpRequest — 리액티브 메시지

리액티브 측의 최하단 계약은 `HttpHandler`다(소스: `http/server/reactive/HttpHandler.java`).

```java
public interface HttpHandler {
    Mono<Void> handle(ServerHttpRequest request, ServerHttpResponse response);
}
```

명령형의 "메서드가 끝나면 처리 완료"와 달리, 리액티브는 **`Mono<Void>`가 완료 신호를 비동기로 전달**한다. `HttpHandler`는 애플리케이션 전체를 하나의 함수로 표현하며, Reactor Netty/Undertow/서블릿 3.1 비동기 등 다양한 런타임에 어댑터로 꽂힌다.

`ServerHttpRequest`는 `HttpRequest`(01장)와 `ReactiveHttpInputMessage`를 함께 상속한다(소스: `http/server/reactive/ServerHttpRequest.java`). 결정적 차이는 바디다 — `getBody()`가 `Flux<DataBuffer>`를 반환해 바이트가 **흘러오는** 모델이다. `getPath()`는 `RequestPath`(`http.server`)를 주는데, 컨텍스트 경로와 애플리케이션 내부 경로를 나눠 `web.util.pattern.PathPattern` 매칭에 바로 넘길 수 있다. `getQueryParams()`/`getCookies()`도 파싱된 읽기 전용 맵으로 제공된다.

`ServerHttpResponse`(`ReactiveHttpOutputMessage`)는 `writeWith(Publisher<DataBuffer>)`로 바디를 흘려보낸다. 별도의 `ZeroCopyHttpOutputMessage`는 파일을 커널 레벨에서 직접 전송(sendfile)하는 최적화 경로다.

### ClientHttpConnector — 리액티브 클라이언트 어댑터

03장의 `ClientHttpRequestFactory`에 대응하는 리액티브 버전이다.

```java
public interface ClientHttpConnector {
    Mono<ClientHttpResponse> connect(HttpMethod method, URI uri,
            Function<? super ClientHttpRequest, Mono<Void>> requestCallback);
}
```

`requestCallback`으로 요청을 준비(헤더/바디 쓰기)하면, 커넥터가 비동기로 응답 `Mono`를 돌려준다. `ReactorClientHttpConnector`(Netty), `JettyClientHttpConnector`, `JdkClientHttpConnector`, `HttpComponentsClientHttpConnector` 구현이 있고, `spring-webflux`의 `WebClient`가 이 위에 올라간다.

### ServerWebExchange / WebFilter — 한 요청의 컨텍스트

`HttpHandler`는 너무 저수준이다. 그 위에 요청·응답·세션·속성을 한 묶음으로 들고 다니는 컨텍스트가 `ServerWebExchange`다(소스: `web/server/ServerWebExchange.java`).

```java
public interface ServerWebExchange {
    ServerHttpRequest getRequest();
    ServerHttpResponse getResponse();
    Mono<WebSession> getSession();
    <T extends Principal> Mono<T> getPrincipal();
    Map<String, Object> getAttributes();
    // mutate() 로 변형 사본 생성
}
```

요청 하나의 **모든 상태**가 여기 모인다. `mutate()`로 요청/응답을 감싼 변형 exchange를 만들 수 있어, 필터가 다운스트림에 수정본을 넘긴다. 명령형의 `HttpServletRequest`+`HttpServletResponse`+`HttpSession`을 한 객체로 통합한 셈이다.

`WebHandler`(`handle(exchange)`)와 `WebFilter`(`filter(exchange, chain)`)가 그 위의 처리 계약이다.

```java
public interface WebFilter {
    Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain);
}
```

04장의 서블릿 `OncePerRequestFilter`에 대응하지만, 리액티브답게 `chain.filter(exchange)`가 `Mono<Void>`를 반환하고 그걸 조합/변환해 다음 단계로 넘긴다. `WebExceptionHandler`가 예외를 응답으로 변환한다.

이 조각들은 `web.server.adapter`가 엮는다. **`HttpWebHandlerAdapter`**가 `WebHandler`를 저수준 `HttpHandler`로 변환하고, **`WebHttpHandlerBuilder`**가 필터 체인·예외 핸들러·세션 매니저를 조립한다.

```
   ServerHttpRequest/Response (런타임이 제공)
        │  HttpHandler.handle
        ▼
   HttpWebHandlerAdapter  ── exchange 생성 ──►
        │
        ▼
   [WebFilter] → [WebFilter] → … → WebHandler
        │  예외 시
        ▼
   WebExceptionHandler → 응답
```

### Encoder/Decoder 기반 코덱 — 리액티브 변환

명령형의 `HttpMessageConverter`(02장)에 대응하는 리액티브 변환은 `http.codec`에 있다. 다만 구조가 한 겹 더 깊다.

- `Encoder<T>`/`Decoder<T>` — `spring-core`의 순수 변환기. "객체 `T` ↔ `Flux<DataBuffer>`"만 알고 HTTP는 모른다.
- `HttpMessageWriter<T>`/`HttpMessageReader<T>` — 위 Encoder/Decoder를 HTTP 문맥(헤더, 미디어타입 협상, 힌트)으로 감싼 것. `read`는 `Flux<T>`/`Mono<T>`, `write`는 `Mono<Void>`를 반환한다(소스: `http/codec/HttpMessageReader.java`, `HttpMessageWriter.java`).

```java
public interface HttpMessageWriter<T> {
    boolean canWrite(ResolvableType elementType, @Nullable MediaType mediaType);
    Mono<Void> write(Publisher<? extends T> inputStream, ResolvableType elementType,
            @Nullable MediaType mediaType, ReactiveHttpOutputMessage message,
            Map<String, Object> hints);
}
```

연결 고리는 어댑터다. `EncoderHttpMessageWriter`가 `Encoder`를 `HttpMessageWriter`로, `DecoderHttpMessageReader`가 `Decoder`를 `HttpMessageReader`로 감싼다(소스: `DecoderHttpMessageReader` 라인 52, `this.decoder = decoder`). 즉 **순수 변환 로직(Encoder/Decoder)은 HTTP와 무관하게 재사용**되고, HTTP 특화(헤더/협상)는 어댑터가 얇게 덧입힌다. Jackson(`AbstractJacksonEncoder`/`Decoder`), 폼(`FormHttpMessageReader/Writer`), 리소스, Server-Sent Events(`ServerSentEventHttpMessageWriter`), Kotlin Serialization 등이 이렇게 구성된다.

코덱 묶음은 `CodecConfigurer`가 구성한다. `ClientCodecConfigurer`/`ServerCodecConfigurer`로 클라이언트/서버용 기본 코덱 세트를 다르게 제공하며(02장 `HttpMessageConverters`의 리액티브 대응), `LoggingCodecSupport`로 바디 로깅 정책을 공유한다.

### 리액티브 멀티파트 — http.codec.multipart

멀티파트도 리액티브로 다시 정의된다. 명령형 `MultipartFile`(05장) 대신, `Part`(`FilePart`/`FormFieldPart`)를 `Flux`로 흘려보낸다. `DefaultPartHttpMessageReader`가 바운더리를 파싱하고, 백프레셔를 존중하며 파트를 방출한다. 더 저수준으로는 `PartEvent` 스트림(`PartEventHttpMessageReader`)으로 파트를 이벤트 단위로 처리해 대용량 업로드를 메모리에 모으지 않을 수 있다.

## 동작 흐름 — 리액티브 JSON 요청 한 건

WebFlux 핸들러가 JSON 바디를 `Mono<User>`로 받는 경로:

```
요청 바디: Flux<DataBuffer> (네트워크에서 청크로 도착)
        │  런타임(Netty 등) → HttpHandler.handle(req, resp)
        ▼
HttpWebHandlerAdapter : ServerWebExchange 생성
        │
        ▼  WebFilter 체인 통과 (각자 Mono 조합)
        ▼  핸들러 인자 해석 (spring-webflux)
HttpMessageReader.readMono(User.class, request, hints)
        │  canRead(User, application/json)?
        ▼  DecoderHttpMessageReader → JacksonDecoder
   Flux<DataBuffer> ──논블로킹 역직렬화──► Mono<User>
        │
        ▼  핸들러 실행 → Mono<응답객체>
HttpMessageWriter.write(...) → ServerHttpResponse.writeWith(Flux<DataBuffer>)
        │
        ▼  Mono<Void> 완료 = 응답 전송 완료
```

명령형(02장)과 의미는 같지만 모든 경계가 `Mono`/`Flux`이고, 바디가 한 번에 다 모이길 기다리지 않고 **청크 단위로 흐른다**는 점이 다르다.

## 핵심 메서드

- `HttpHandler.handle(req, resp): Mono<Void>` — 리액티브 애플리케이션의 단일 진입 함수. 완료를 `Mono`로 신호.
- `ServerHttpRequest.getBody(): Flux<DataBuffer>` — 흘러오는 요청 바디. 백프레셔 대상.
- `ClientHttpConnector.connect(...)` — 리액티브 클라이언트의 라이브러리 어댑터 경계.
- `ServerWebExchange.mutate()` — 요청/응답을 감싼 변형본 생성. 필터가 다운스트림에 수정본 전달.
- `HttpWebHandlerAdapter` + `WebHttpHandlerBuilder.build()` — `WebHandler`+필터를 `HttpHandler`로 조립.
- `EncoderHttpMessageWriter`/`DecoderHttpMessageReader` — 순수 Encoder/Decoder를 HTTP 코덱으로 감싸는 어댑터.

## 설계 포인트 / 확장점

- **WebFlux와의 분리**: 리액티브 HTTP 토대를 `spring-web`에 둬, 서버 런타임과 `WebClient`가 같은 추상(`HttpHandler`/`ClientHttpConnector`/codec)을 공유한다.
- **2단 변환(Encoder→Writer)**: HTTP를 모르는 순수 변환기(`Encoder`/`Decoder`)와 HTTP 문맥 어댑터(`HttpMessageWriter`/`Reader`)를 분리해, 핵심 직렬화 로직을 메시징 등 다른 영역과도 재사용한다.
- **명령형과의 대칭**: `HttpHandler↔Servlet`, `ServerWebExchange↔HttpServletRequest+Response`, `WebFilter↔OncePerRequestFilter`, codec↔converter 로 대응이 명확해 한쪽 지식이 다른 쪽으로 전이된다.
- **백프레셔 친화**: 바디를 `Flux<DataBuffer>`/`PartEvent`로 다뤄 대용량을 메모리에 모으지 않는다.
- **확장점**: 커스텀 `WebFilter`, `Encoder`/`Decoder` + 어댑터 등록, `CodecConfigurer` 커스터마이즈, `ClientHttpConnector` 교체가 표준 경로다.

## 정리

이 장은 1~5장의 명령형 HTTP 개념을 리액티브 모델 위에 다시 세운 토대를 다뤘다. `HttpHandler`/`ServerHttpRequest`가 바디를 `Flux<DataBuffer>`로 다루는 리액티브 메시지를 정의하고, `ServerWebExchange`/`WebFilter`가 한 요청의 컨텍스트와 논블로킹 필터 체인을 제공하며, `web.server.adapter`가 이를 런타임에 꽂히는 `HttpHandler`로 조립한다. 변환은 순수 `Encoder`/`Decoder`를 `HttpMessageWriter`/`Reader` 어댑터로 감싼 2단 구조로, 02장 converter의 리액티브 대응이다. 명령형↔리액티브의 대칭이 일관돼, `spring-webflux`와 `WebClient`가 이 공통 토대 위에 올라선다.
