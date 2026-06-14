# 06. WebSocket과 WebFlux 설정

## 무엇을 / 왜

앞선 장들이 "요청-응답 한 번"의 처리였다면, 이 장은 두 가지 다른 축을 다룬다.

1. **WebSocket** — 양방향·전이중 스트림. HTTP 요청/응답 모델을 벗어나, 연결 동안 메시지가 양쪽으로 흐른다. WebFlux는 이를 *수신 `Flux` + 송신 `Flux`의 합성*으로 모델링한다.
2. **`@EnableWebFlux` 설정** — 1~5장에서 본 모든 빈(`DispatcherHandler`, 각종 `HandlerMapping`/`Adapter`/`ResultHandler`, 코덱, 뷰 리졸버)을 *누가 어떻게 등록하는가*. 이것이 없으면 디스패치 골격은 비어 있다.

이 둘을 한 장에 묶는 이유는, 둘 다 "WebFlux 인프라를 조립하고 연결하는" 마무리 단계이기 때문이다.

## 핵심 타입: WebSocket

```
 [서버 측]
 WebSocketHandler            ← 애플리케이션이 구현
   Mono<Void> handle(WebSocketSession)
        ▲
        │ 매핑
 SimpleUrlHandlerMapping     ← URL → WebSocketHandler (1장의 HandlerMapping)
        │ 어댑트
 WebSocketHandlerAdapter     ← HandlerAdapter, 업그레이드 트리거
        │ 위임
 WebSocketService (HandshakeWebSocketService)
        │ 업그레이드 전략
 RequestUpgradeStrategy      ← Reactor Netty / Tomcat / Jetty / Undertow 별 구현
        │
        ▼
 WebSocketSession            ← 네이티브 세션 ↔ 추상화 (adapter/ 패키지)
   Flux<WebSocketMessage> receive()
   Mono<Void> send(Publisher<WebSocketMessage>)

 [클라이언트 측]
 WebSocketClient             ← ReactorNetty/Standard/Jetty/Tomcat 구현
   Mono<Void> execute(URI, WebSocketHandler)
```

`WebSocketHandler`는 단 하나의 메서드 `handle(session)`만 가진다. 핵심 사상은 **`session.receive()`(수신 `Flux`)와 `session.send(...)`(송신)를 하나의 흐름으로 합성**하고, 그 흐름의 완료를 나타내는 `Mono<Void>`를 반환하는 것이다. 연결이 열려 있는지 확인할 필요가 없다 — Reactive Streams의 완료/취소 신호가 연결 종료를 표현한다.

```java
public Mono<Void> handle(WebSocketSession session) {
    Flux<WebSocketMessage> output = session.receive()       // 수신
            .map(msg -> transform(msg.getPayloadAsText()))
            .map(session::textMessage);
    return session.send(output);                            // 송신으로 합성
}
```

수신과 송신이 독립 스트림이면 `input.and(output)`으로 합친다. 송신 스트림에는 취소 신호가, 수신 스트림에는 완료/에러 신호가 전파된다.

## 핵심 타입: 설정 (`@EnableWebFlux`)

```
 @EnableWebFlux  (@Import)
        │
        ▼
 DelegatingWebFluxConfiguration  (extends WebFluxConfigurationSupport)
        │  · 컨테이너의 모든 WebFluxConfigurer 빈을 주입받아
        │    WebFluxConfigurerComposite 로 합쳐서 콜백을 전달
        ▼
 WebFluxConfigurationSupport     ← @Bean 메서드들의 본체
   @Bean DispatcherHandler
   @Bean RequestMappingHandlerMapping   (order 0)
   @Bean RouterFunctionMapping          (order -1, 먼저 평가)
   @Bean resourceHandlerMapping         (정적 리소스)
   @Bean RequestMappingHandlerAdapter
   @Bean HandlerFunctionAdapter / SimpleHandlerAdapter / WebSocketHandlerAdapter
   @Bean ResponseEntityResultHandler (0) / ResponseBodyResultHandler (100)
   @Bean ServerResponseResultHandler / ViewResolutionResultHandler
   @Bean ServerCodecConfigurer / RequestedContentTypeResolver …
```

`WebFluxConfigurationSupport`가 1~5장에서 등장한 모든 전략 빈을 `@Bean`으로 선언한다. 즉 **1장의 "빈으로 자동 수집되는 3대 계약"의 기본 세트가 바로 여기서 채워진다.** `@EnableWebFlux`는 이 클래스를 `@Import`하는 한 줄짜리 애너테이션일 뿐이다.

커스터마이징은 빈을 직접 재정의하는 대신 **`WebFluxConfigurer`** 인터페이스를 구현한다. 모두 디폴트 메서드라 필요한 콜백만 골라 오버라이드한다.

| 콜백 | 무엇을 바꾸나 |
|------|---------------|
| `configureHttpMessageCodecs` | 코덱(Jackson 등) 커스터마이즈 |
| `addCorsMappings` | CORS 규칙 |
| `addFormatters` | 타입 변환/포매터 |
| `configureArgumentResolvers` | 커스텀 `HandlerMethodArgumentResolver`(03장) |
| `configureViewResolvers` | 뷰 리졸버 등록 |
| `addResourceHandlers` | 정적 리소스 핸들러 |
| `configureBlockingExecution` | 블로킹 컨트롤러용 Executor(02장) |
| `configureApiVersioning` | API 버전 전략(accept 패키지) |
| `getWebSocketService` | WebSocket 업그레이드 서비스 교체 |

`DelegatingWebFluxConfiguration`은 컨테이너의 모든 `WebFluxConfigurer` 빈을 모아 `WebFluxConfigurerComposite`로 합치고, 각 `@Bean` 생성 시 이 컴포지트의 콜백을 호출한다. 그래서 여러 설정 클래스가 각자 `WebFluxConfigurer`를 구현해도 모두 반영된다.

## 동작 흐름: WebSocket 핸드셰이크

```
 클라이언트:  GET /ws  (Upgrade: websocket)
   │
   ▼  DispatcherHandler (1장)
 SimpleUrlHandlerMapping.getHandler → WebSocketHandler
   │
   ▼  HandlerAdapter 선택
 WebSocketHandlerAdapter.handle(exchange, handler)
   │
   ▼  WebSocketService.handleRequest(exchange, handler)
 HandshakeWebSocketService
   │  · Upgrade 헤더/서브프로토콜 검증
   │  · RequestUpgradeStrategy.upgrade(...)  ← 컨테이너별 핸드셰이크
   ▼
 프로토콜 전환 (HTTP → WebSocket)
   │  네이티브 세션 생성 → WebSocketSession 으로 어댑트
   ▼
 WebSocketHandler.handle(session)
   │  session.receive() ⇄ session.send(...)  양방향 스트림
   ▼
 연결 종료 시 Mono<Void> 완료
```

## 핵심 메서드

- **`WebSocketHandler.handle(session)`** — 유일한 진입점. 반환하는 `Mono<Void>`가 *연결 전체의 생명주기*를 나타낸다. 이것이 완료/에러되면 세션이 닫힌다.
- **`WebSocketSession.receive()` / `send()`** — 수신은 `Flux<WebSocketMessage>`, 송신은 `Mono<Void> send(Publisher<WebSocketMessage>)`. 메시지는 `DataBuffer` 기반이라 풀링된 버퍼를 적절히 해제해야 한다(`WebSocketMessage`의 retain/release 의미).
- **`WebFluxConfigurationSupport.requestMappingHandlerMapping(...)` / `routerFunctionMapping(...)`** — 두 매핑을 빈으로 만들되, `RouterFunctionMapping`의 order를 **-1**로 줘 애너테이션 매핑(order 0)보다 먼저 평가시킨다. 함수형 라우트가 우선권을 갖는 이유다.
- **`WebFluxConfigurationSupport.webHandler()`** — `DispatcherHandler`를 `"webHandler"` 이름으로 등록한다. 1장에서 본, 컨테이너 어댑터가 이 이름으로 디스패처를 찾는 규약과 연결된다.

## 설계 포인트 / 확장점

- **WebSocket = 두 스트림의 합성**: 명령형 콜백(onMessage/onClose) 대신 `receive()`/`send()` 두 `Flux`를 Reactor 연산자로 엮는다. 백프레셔가 메시지 수준까지 적용되고, 연결 상태 체크가 신호로 대체된다.
- **컨테이너 추상화**: `RequestUpgradeStrategy`가 Reactor Netty/Tomcat/Jetty/Undertow의 핸드셰이크 차이를 흡수한다. `socket/adapter/`의 어댑터들이 네이티브 세션을 `WebSocketSession`으로 통일한다.
- **`@EnableWebFlux`는 얇은 부트스트랩**: 실제 설정은 `WebFluxConfigurationSupport`에 있고, 애너테이션은 `@Import` 한 줄이다. 더 세밀한 제어가 필요하면 `@EnableWebFlux`를 떼고 이 클래스를 직접 상속한다(고급 모드).
- **Configurer 컴포지트 패턴**: `WebFluxConfigurer` 디폴트 메서드 + `WebFluxConfigurerComposite`로 "여러 설정 클래스가 협력해 한 인프라를 구성"한다. 빈 재정의보다 안전하고 조합 가능한 확장 방식이다.
- **인접 인프라**: `accept/`(콘텐츠 협상·API 버저닝)와 `resource/`(정적 리소스 해싱·캐싱)는 모두 이 설정을 통해 디스패치 골격에 연결된다. `ResourceWebHandler`는 또 하나의 핸들러 종류로서 `SimpleUrlHandlerMapping`에 매핑된다.

## 정리

WebSocket은 요청-응답을 넘어선 양방향 스트림을, `WebSocketHandler.handle(session)`이 반환하는 단일 `Mono<Void>`로 모델링한다. 수신/송신 `Flux`를 합성하는 함수형 사고가 그대로 적용된다. 한편 `@EnableWebFlux`는 `WebFluxConfigurationSupport`를 임포트해 1~5장의 모든 전략 빈을 채워 넣는 부트스트랩이며, `WebFluxConfigurer`로 코덱·CORS·리졸버·뷰 등을 조합적으로 커스터마이즈한다. 이로써 비어 있던 디스패치 골격이 실제로 동작하는 WebFlux 애플리케이션이 된다.
