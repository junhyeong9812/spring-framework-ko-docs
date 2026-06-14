# 03. SockJS 폴백 프로토콜

## 무엇을 / 왜

WebSocket이 항상 통하지는 않는다. 구형 브라우저, 일부 기업 프록시, WebSocket을 끊는 로드밸런서 환경에서는 업그레이드가 실패한다. **SockJS**는 이 문제를 해결하는 클라이언트/서버 프로토콜이다. 가능하면 진짜 WebSocket을 쓰고, 안 되면 HTTP 기반 전송(XHR streaming, XHR polling, EventSource, HtmlFile)으로 자동 폴백하면서, 애플리케이션에게는 한결같이 "WebSocket 같은" `WebSocketSession`을 제공한다.

`spring-websocket`의 `sockjs` 패키지는 SockJS 프로토콜의 **서버 측**을 구현한다. 핵심 통찰은 이것이다 — 다양한 HTTP 요청들(`/info`, `/iframe.html`, `/{server}/{session}/{transport}`)을 받아 세션을 만들고 유지하지만, 그 위로는 결국 사용자의 평범한 `WebSocketHandler`를 호출한다. 즉 SockJS는 02장의 핸드셰이크 경로를 대체하는 또 하나의 "프런트엔드"다.

## 핵심 타입

```
   SockJS HTTP 요청 (/app/info, /app/123/abc/xhr_streaming, ...)
        │
        ▼
   ┌──────────────────────────────┐
   │        SockJsService          │  handleRequest(req, res, sockJsPath, wsHandler)
   └───────────────┬──────────────┘
                   ▲ 구현
   ┌───────────────┴──────────────┐
   │   AbstractSockJsService       │  URL 라우팅: /info, /iframe, /websocket, 세션 URL
   │   (정적 URL 처리 + Origin/CORS)│
   └───────────────┬──────────────┘
                   ▲ 구현
   ┌───────────────┴──────────────┐
   │ TransportHandlingSockJsService│  세션 생성/조회 + TransportHandler 디스패치
   │   (SockJsServiceConfig 구현)   │  세션 정리 스케줄러
   └───────────────┬──────────────┘
                   │ holds Map<TransportType, TransportHandler>
                   ▼
   ┌──────────────────────────────────────────────────────────┐
   │                     TransportHandler                      │
   │  WebSocketTransportHandler   (WEBSOCKET, HandshakeHandler) │
   │  XhrPollingTransportHandler  (XHR)                         │
   │  XhrStreamingTransportHandler(XHR_STREAMING)               │
   │  XhrReceivingTransportHandler(XHR_SEND)                    │
   │  EventSourceTransportHandler (EVENT_SOURCE)                │
   │  HtmlFileTransportHandler    (HTML_FILE)                   │
   └───────────────┬──────────────────────────────────────────┘
                   │ createSession / handleRequest
                   ▼
   ┌──────────────────────────────────────────────┐
   │              SockJsSession                    │  (WebSocketSession도 구현)
   │  AbstractSockJsSession                         │
   │   ├ WebSocketServerSockJsSession (WEBSOCKET)   │
   │   ├ PollingSockJsSession         (HTTP polling)│
   │   └ StreamingSockJsSession       (HTTP stream) │
   └──────────────────────────────────────────────┘
   `DefaultSockJsService` = TransportHandlingSockJsService + 기본 핸들러 6종
```

### SockJsService — SockJS 요청의 진입점

`SockJsService`는 메서드 하나다.

```java
void handleRequest(ServerHttpRequest request, ServerHttpResponse response,
        @Nullable String sockJsPath, WebSocketHandler handler) throws SockJsException;
```

`sockJsPath`는 SockJS 서비스 프리픽스 이후의 경로다. 예를 들어 엔드포인트가 `/app`이고 요청이 `/app/123/abc/xhr_streaming`이면 `sockJsPath`는 `/123/abc/xhr_streaming`이 된다. 예외 의미가 섬세하다 — 클라이언트로 메시지를 보내다 실패하면 세션을 자동으로 닫고 `SockJsTransportFailureException`을, 클라이언트에서 메시지를 읽다 실패하면 세션을 닫지 **않고** `SockJsMessageDeliveryException`을 던진다.

### AbstractSockJsService — URL 라우팅과 정적 처리

`AbstractSockJsService`는 `handleRequest`를 `final`로 구현해 SockJS URL을 분류하고, 정적 요소는 직접 처리하며, 세션 관련 요청만 추상 메서드로 내려보낸다.

```java
handleRequest():
  if sockJsPath 비었거나 "/"   → "Welcome to SockJS!" (그린 페이지)
  else if "/info"             → infoHandler  (서버 정보: WebSocket 지원 여부, 엔트로피 등)
  else if "/iframe*.html"     → iframeHandler (htmlfile/eventsource용 iframe, Origin 제한 시 비활성)
  else if "/websocket"        → handleRawWebSocketRequest(...)   [추상]
  else  // "/{server}/{session}/{transport}"
        파싱 → 3 세그먼트 검증 → validateRequest/validatePath
        → handleTransportRequest(req, res, wsHandler, sessionId, transport)  [추상]
```

`/info`는 SockJS 클라이언트가 가장 먼저 호출해 "이 서버가 WebSocket을 지원하나, 쿠키가 필요한가" 등을 알아내는 엔드포인트다. `/iframe.html`은 일부 전송이 동일 출처 정책을 우회하려고 로드하는 iframe이며, Origin 검사가 켜지면 보안상 비활성화된다. 이 클래스는 또한 `CorsConfigurationSource`를 구현해 SockJS 전송 종류에 맞는 CORS 헤더를 자동 생성한다. URL 검증(`validateRequest`/`validatePath`)은 서버/세션 ID에 `.`이 들어가거나 경로에 파일 확장자/경로 파라미터가 붙는 RFD 류 공격을 차단한다.

### TransportType — 전송 종류의 메타데이터

`TransportType` enum이 각 전송의 성질을 데이터로 담는다.

```java
WEBSOCKET("websocket", GET, "origin"),
XHR("xhr", POST, "cors","jsessionid","no_cache"),
XHR_SEND("xhr_send", POST, ...),
XHR_STREAMING("xhr_streaming", POST, ...),
EVENT_SOURCE("eventsource", GET, "origin","jsessionid","no_cache"),
HTML_FILE("htmlfile", GET, "cors","jsessionid","no_cache");
```

각 값은 URL에 쓰이는 문자열, 허용 HTTP 메서드, 그리고 힌트 플래그(`supportsCors()`, `sendsSessionCookie()`, `sendsNoCacheInstruction()`, `supportsOrigin()`)를 제공한다. 디스패치/CORS/캐시 결정이 if-else 더미가 아니라 enum 메타데이터 조회로 깔끔하게 처리되는 이유다.

### TransportHandler — 전송별 요청 처리

`TransportHandler`는 한 전송 종류의 세션 URL 요청을 담당한다.

```java
void initialize(SockJsServiceConfig serviceConfig);
TransportType getTransportType();
boolean checkSessionType(SockJsSession session);
void handleRequest(ServerHttpRequest req, ServerHttpResponse res,
        WebSocketHandler handler, SockJsSession session);
```

구현체들은 두 부류로 나뉜다. **수신(receiving)** 핸들러(`XhrReceivingTransportHandler` 등 `AbstractHttpReceivingTransportHandler` 계열)는 클라이언트→서버 메시지를 받고, **송신(sending)** 핸들러(`XhrStreamingTransportHandler`, `EventSourceTransportHandler`, `HtmlFileTransportHandler` 등 `AbstractHttpSendingTransportHandler` 계열)는 서버→클라이언트 스트림을 연다. `WebSocketTransportHandler`는 특별하다 — 이것은 `HandshakeHandler`이자 `SockJsSessionFactory`이기도 해서, SockJS 안에서도 진짜 WebSocket 전송을 02장의 핸드셰이크 메커니즘으로 처리한다. 일부 핸들러는 `initialize`로 받은 `SockJsServiceConfig`(heartbeat 주기, 메시지 코덱, 스트림 바이트 한도 등)를 참조한다.

### TransportHandlingSockJsService — 세션 관리와 디스패치

`TransportHandlingSockJsService`는 `AbstractSockJsService`의 추상 메서드를 채우는 실질 구현이며, `SockJsServiceConfig`도 구현한다. 생성자에서 `TransportHandler`들을 받아 각각 `initialize(this)`로 초기화하고 `EnumMap<TransportType, TransportHandler>`에 등록한다. 또 Jackson이 클래스패스에 있으면 SockJS 메시지 코덱을 자동 선택한다(`JacksonJsonSockJsMessageCodec` 우선, 없으면 구 Jackson `Jackson2SockJsMessageCodec`).

`handleTransportRequest`가 세션 라이프사이클의 심장이다.

```java
handleTransportRequest(req, res, handler, sessionId, transport):
  transportType = TransportType.fromValue(transport)         // 모르면 404
  transportHandler = handlers.get(transportType)             // 없으면 404
  HTTP 메서드 검증 (OPTIONS면 CORS preflight 처리)
  session = sessions.get(sessionId)
  if session == null:
     transportHandler가 SockJsSessionFactory면:
        chain.applyBeforeHandshake(...)                      // 인터셉터
        session = createSockJsSession(...)  → 새 세션, 정리 태스크 스케줄
     else: 404 (메시지가 왔는데 세션이 없음 — 만료됐을 수 있음)
  else:
     Principal/원격주소 일치 검사 (다르면 404 — 세션 하이재킹 방지)
     transportHandler.checkSessionType(session)              // 전송 타입 일치 검사
  no-cache/CORS 헤더 추가
  transportHandler.handleRequest(req, res, handler, session) // 실제 전송 처리
```

새 세션은 `createSockJsSession`에서 `SockJsSessionFactory.createSession(...)`으로 만들어 `ConcurrentHashMap`에 보관한다. 첫 세션이 생기면 `scheduleSessionTask`가 `TaskScheduler`에 주기 작업을 걸어, `disconnectDelay`(기본 5초)보다 오래 활동이 없는 세션을 자동으로 닫고 제거한다 — HTTP 폴링은 연결이 끊겨도 서버가 즉시 알 수 없으므로 이 청소 작업이 누수를 막는다.

`DefaultSockJsService`는 이 클래스를 상속해 6종 기본 `TransportHandler`(WebSocket/XHR/XHR-send/XHR-streaming/EventSource/HtmlFile)를 미리 등록한 편의 구현이다. 설정 DSL의 `.withSockJS()`가 만드는 것이 바로 이것이다(05장).

### SockJsSession — WebSocketSession을 에뮬레이션

`SockJsSession` 구현들은 `WebSocketSession`도 함께 구현한다. 그래서 SockJS를 통해 들어와도 사용자 핸들러는 똑같은 `WebSocketSession`을 본다. `AbstractSockJsSession`이 heartbeat, 메시지 큐, 종료 처리 공통 로직을 담고, 셋으로 갈린다.

- **`WebSocketServerSockJsSession`** — 실제 WebSocket 전송. 네이티브 세션을 감싼다.
- **`PollingSockJsSession`** — XHR polling. 매 폴 요청마다 큐에 쌓인 메시지를 한 번 비우고 응답을 닫는다.
- **`StreamingSockJsSession`** — XHR streaming/EventSource/HtmlFile. 하나의 긴 응답에 프레임을 연속 기록한다.

04장에서 보겠지만 STOMP의 통계는 이 세션 타입(`PollingSockJsSession`/`StreamingSockJsSession`)을 `instanceof`로 구분해 HTTP-polling/HTTP-streaming 세션 수를 따로 센다.

## 동작 흐름 — SockJS로 시작하는 한 세션

```
[브라우저 SockJS 클라이언트]
   │  (1) GET /app/info
   ▼
AbstractSockJsService.handleRequest → infoHandler
   │  "websocket: true, cookie_needed: true, ..." 응답
   │
   │  (2) WebSocket 시도 실패 → xhr_streaming 폴백 결정
   │      POST /app/{server}/{session}/xhr_streaming
   ▼
TransportHandlingSockJsService.handleTransportRequest
   │  session 없음 → XhrStreamingTransportHandler가 SockJsSessionFactory
   │  → createSockJsSession → StreamingSockJsSession 생성 (정리 태스크 스케줄)
   │  → handleRequest: 긴 응답 열고 "open" 프레임 'o' 전송
   ▼
StreamingSockJsSession.afterConnectionEstablished 경유
   → 사용자 WebSocketHandler.afterConnectionEstablished(session)
   │
   │  (3) 클라이언트→서버 메시지:  POST /app/{server}/{session}/xhr_send  (별도 요청)
   ▼
XhrReceivingTransportHandler.handleRequest
   → 메시지 디코딩 → session 통해 WebSocketHandler.handleMessage(...)
   │
   │  (4) 서버→클라이언트:  session.sendMessage(...) → 열린 스트림에 'a[...]' 프레임 기록
   │
   │  (5) 25초마다 heartbeat 'h' 프레임 / 활동 없으면 정리 태스크가 close
```

폴백한 뒤에도 사용자 핸들러 입장에서는 `afterConnectionEstablished → handleMessage → sendMessage → afterConnectionClosed` 흐름이 진짜 WebSocket과 동일하다는 것이 SockJS의 핵심 가치다.

## 핵심 메서드 정리

- `AbstractSockJsService.handleRequest` — SockJS URL을 `/info`·`/iframe`·`/websocket`·세션 URL로 분류하고 정적 요소를 직접 처리.
- `TransportHandlingSockJsService.handleTransportRequest` — 세션 생성/조회, Principal·원격주소·전송타입 일치 검증, 전송 핸들러 디스패치.
- `createSockJsSession` / `scheduleSessionTask` — 세션 생성과, 유휴 세션을 자동 종료하는 주기 청소 작업.
- `TransportType`의 힌트 메서드 — CORS·캐시·Origin·쿠키 정책을 enum 메타데이터로 일관 결정.

## 설계 포인트 / 확장점

- **프로토콜 프런트엔드 교체**: SockJS는 02장 핸드셰이크와 나란히 선 "또 다른 진입점"일 뿐, 종착지인 `WebSocketHandler`는 공유한다. 한 핸들러를 WebSocket 전용/ SockJS 폴백 양쪽에 그대로 쓸 수 있다.
- **전송별 SPI(`TransportHandler`)**: 새 전송을 추가하거나 특정 전송을 비활성화하는 것이 핸들러 맵 조작으로 끝난다.
- **세션 누수 방지**: HTTP 전송의 본질적 한계(끊김 미감지)를 주기 청소 태스크와 `disconnectDelay`로 보완.
- **보안 기본값**: 기본은 동일 출처만 허용, Origin 제한 시 iframe 기반 전송 자동 비활성, URL 검증으로 RFD/하이재킹 차단.

## 정리

SockJS 서버 구현은 다양한 HTTP 요청을 받아 세션을 만들고 유지하는 "에뮬레이션 레이어"다. `AbstractSockJsService`가 URL을 분류하고, `TransportHandlingSockJsService`가 세션을 관리하며 `TransportType`에 따라 적절한 `TransportHandler`로 디스패치하고, 각 `SockJsSession`이 `WebSocketSession`을 흉내 낸다. 그 결과 WebSocket이 막힌 환경에서도 사용자 핸들러는 변함없는 콜백 흐름을 본다. 기본 묶음인 `DefaultSockJsService`가 이 모두를 조립해 제공한다.
