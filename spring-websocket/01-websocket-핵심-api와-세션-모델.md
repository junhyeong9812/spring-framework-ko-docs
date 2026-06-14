# 01. WebSocket 핵심 API와 세션 모델

## 무엇을 / 왜

WebSocket은 한 번 연결되면 양쪽이 자유롭게 메시지를 주고받는 양방향 채널이다. 하지만 그 채널을 실제로 구동하는 주체는 서버마다 다르다(Tomcat, Jetty, Undertow, Jakarta WebSocket 표준 등). 애플리케이션 코드가 이런 차이에 직접 묶이면 이식성이 사라진다.

`spring-websocket`의 루트 패키지(`org.springframework.web.socket`)는 이 차이를 **두 개의 인터페이스**로 가린다. 메시지/생명주기를 받는 콜백 `WebSocketHandler`와, 메시지를 보내고 연결을 닫는 핸들 `WebSocketSession`이다. 애플리케이션은 이 둘만 알면 되고, 서버별 구현은 `adapter` 패키지가 책임진다. 이 챕터는 이 핵심 추상화와, 그 위에 얹히는 데코레이터들을 다룬다.

## 핵심 타입

```
        ┌──────────────────────────────────────────────┐
        │              WebSocketHandler                │  (애플리케이션이 구현)
        │  afterConnectionEstablished(session)         │
        │  handleMessage(session, message)             │
        │  handleTransportError(session, throwable)    │
        │  afterConnectionClosed(session, status)      │
        │  supportsPartialMessages()                   │
        └──────────────────────────────────────────────┘
                 ▲ 편의 추상 구현                ▲ 데코레이터 베이스
   ┌─────────────┴───────────┐      ┌───────────┴───────────────────┐
   │ AbstractWebSocketHandler│      │ WebSocketHandlerDecorator      │
   │  ├ TextWebSocketHandler │      │  ├ ExceptionWebSocketHandler.. │
   │  └ BinaryWebSocketHand. │      │  ├ LoggingWebSocketHandler..   │
   └─────────────────────────┘      │  └ (사용자 정의)               │
                                    └────────────────────────────────┘

        ┌──────────────────────────────────────────────┐
        │              WebSocketSession                │  (런타임이 제공)
        │  getId() / getUri() / getPrincipal()         │
        │  getAttributes() / getAcceptedProtocol()     │
        │  sendMessage(message) / isOpen() / close()   │
        └──────────────────────────────────────────────┘
                 ▲                              ▲ 데코레이터
   ┌─────────────┴────────────┐    ┌────────────┴───────────────────┐
   │ AbstractWebSocketSession │    │ WebSocketSessionDecorator      │
   │  (adapter.standard,      │    │  └ ConcurrentWebSocketSession  │
   │   adapter.jetty)         │    │     Decorator                  │
   └──────────────────────────┘    └────────────────────────────────┘
```

### WebSocketHandler — 연결의 생명주기 콜백

`WebSocketHandler`는 한 WebSocket 연결에서 일어나는 모든 사건을 받는 진입점이다. 네 개의 콜백이 연결의 일생을 그린다.

- `afterConnectionEstablished` — 핸드셰이크가 성공해 연결이 열리고 사용 준비가 끝난 직후.
- `handleMessage` — 클라이언트로부터 메시지가 도착할 때마다.
- `handleTransportError` — 전송 계층 오류가 났을 때.
- `afterConnectionClosed` — 어느 쪽이든 연결을 닫았거나 오류로 종료됐을 때.

클래스 주석이 명시하는 중요한 계약이 하나 있다. 콜백에서 던진 예외를 직접 처리하지 않으면 기본적으로 **로그를 남기고 `CloseStatus.SERVER_ERROR(1011)`로 세션을 닫는다.** 이 정책 자체가 `ExceptionWebSocketHandlerDecorator`라는 데코레이터로 구현돼 있어, 다른 데코레이터로 감싸 교체할 수 있다(아래 참조).

`supportsPartialMessages()`는 큰 메시지를 여러 번에 나눠 받을지를 정한다. `true`이고 서버가 부분 메시지를 지원하면 한 논리 메시지가 여러 번의 `handleMessage` 호출로 쪼개져 들어오며, `WebSocketMessage.isLast()`로 마지막 조각인지 판별한다.

직접 구현하기보다는 보통 `TextWebSocketHandler`(텍스트만 관심), `BinaryWebSocketHandler`(바이너리만 관심)를 상속한다. 둘 다 `AbstractWebSocketHandler`의 서브클래스로, 들어온 메시지 타입에 따라 `handleTextMessage` / `handleBinaryMessage` / `handlePongMessage`로 분기해 준다.

### WebSocketSession — 연결로 향하는 핸들

`WebSocketSession`은 `Closeable`을 확장한 "지금 이 연결" 그 자체다. `getId()`, `getUri()`, `getPrincipal()`(인증 사용자), `getAttributes()`(핸드셰이크 단계에서 채워 넣을 수 있는 속성 맵), `getAcceptedProtocol()`(협상된 서브프로토콜) 등 메타데이터를 노출하고, 핵심 동작으로 `sendMessage(WebSocketMessage)`와 `close()`를 제공한다.

주석이 못 박는 함정 하나: **표준 WebSocket 세션(JSR-356)은 동시 전송을 허용하지 않는다.** 여러 스레드가 같은 세션에 동시에 `sendMessage`를 호출하면 깨진다. 그래서 동시 전송이 필요하면 `ConcurrentWebSocketSessionDecorator`로 감싸 직렬화해야 한다(STOMP 경로에서는 자동으로 감싼다 — 04장).

### 메시지 타입 계층

```
WebSocketMessage<T>                      // getPayload(), getPayloadLength(), isLast()
   └ AbstractWebSocketMessage<T>
        ├ TextMessage      (payload = String)
        ├ BinaryMessage    (payload = ByteBuffer)
        ├ PingMessage      (payload = ByteBuffer)
        └ PongMessage      (payload = ByteBuffer)
```

`WebSocketMessage<T>`는 페이로드와 그 길이, 그리고 부분 메시지 여부(`isLast()`)를 담는 단순 값 객체다. `CloseStatus`는 RFC 6455 종료 코드(1000 NORMAL, 1011 SERVER_ERROR 등)를 표현하며, `WebSocketExtension`은 협상된 확장을, `WebSocketHttpHeaders`는 `Sec-WebSocket-*` 헤더 접근을 도와준다.

### SubProtocolCapable — 핸들러가 서브프로토콜을 안다고 알리기

`SubProtocolCapable`은 `getSubProtocols()` 하나뿐인 마커성 인터페이스다. `WebSocketHandler`가 이를 구현하면 핸드셰이크 시 서버가 별도 설정 없이도 지원 서브프로토콜을 알아내 협상에 쓴다(02장 `selectProtocol`). STOMP를 처리하는 `SubProtocolWebSocketHandler`가 바로 이걸 구현한다.

## 데코레이터 — 횡단 관심사를 끼워 넣기

루트 핸들러를 직접 건드리지 않고 로깅·예외처리·동시성 제어 같은 관심사를 두르는 데 데코레이터 패턴이 광범위하게 쓰인다.

### WebSocketHandlerDecorator

```
ExceptionWebSocketHandlerDecorator
        └ LoggingWebSocketHandlerDecorator
                └ (실제 사용자 핸들러)
```

`WebSocketHandlerDecorator`는 다른 `WebSocketHandler`를 감싸 그대로 위임하는 베이스다. 두 가지 유틸이 핵심이다.

- `getLastHandler()` — 중첩된 데코레이터를 모두 벗겨 맨 안쪽 실제 핸들러를 돌려준다.
- `static unwrap(handler)` — 위 동작을 정적으로 노출. 핸드셰이크 단계에서 "이 핸들러가 `SubProtocolCapable`인가?"를 검사할 때 데코레이터를 벗기고 본체를 확인하는 데 쓰인다(02장 `determineHandlerSupportedProtocols`).

구체 데코레이터:

- **`ExceptionWebSocketHandlerDecorator`** — 위임 중 발생한 예외를 잡아 세션을 안전하게 닫는다. `WebSocketHandler` 주석이 말한 "기본 예외 정책"의 실체.
- **`LoggingWebSocketHandlerDecorator`** — 연결/메시지/종료를 디버그 로깅.

`WebSocketHttpRequestHandler`는 이 둘을 자동으로 두른다(02장):

```java
// WebSocketHttpRequestHandler.decorate()
protected WebSocketHandler decorate(WebSocketHandler handler) {
    return new ExceptionWebSocketHandlerDecorator(new LoggingWebSocketHandlerDecorator(handler));
}
```

### WebSocketSessionDecorator와 ConcurrentWebSocketSessionDecorator

`WebSocketSessionDecorator`는 세션을 감싸는 베이스이며, 마찬가지로 `unwrap`을 제공한다. 가장 중요한 구현은 `ConcurrentWebSocketSessionDecorator`다. 이 데코레이터는 전송을 큐로 직렬화해 동시 전송 문제를 해결하면서, 동시에 **전송 시간 제한**(send-time limit)과 **버퍼 크기 제한**(buffer-size limit)을 감시한다. 한도를 넘으면 `SessionLimitExceededException`을 던져, 느리거나 응답 없는 클라이언트가 서버 메모리를 잠식하는 것을 막는다.

### PerConnectionWebSocketHandler — 연결마다 새 핸들러

기본적으로 하나의 `WebSocketHandler` 빈이 모든 연결을 공유한다. 따라서 핸들러에 연결별 상태를 필드로 두면 안 된다. `PerConnectionWebSocketHandler`는 이 제약을 뒤집는다. 연결이 열릴 때마다 빈 팩토리(`BeanCreatingHandlerProvider`)로 프로토타입 스코프 핸들러 인스턴스를 새로 만들어 그 연결에 전담시킨다. 덕분에 핸들러가 연결별 가변 상태를 가져도 안전하다.

## 동작 흐름 — 한 메시지가 핸들러에 닿기까지

```
[클라이언트] --frame--> [서버 런타임(Tomcat/Jetty)]
                              │  네이티브 콜백
                              ▼
                   [adapter.* WebSocketSession]   ← 네이티브 세션을 감쌈
                              │  handleMessage(session, msg)
                              ▼
            [ExceptionWebSocketHandlerDecorator]   ← 예외 안전망
                              │
                              ▼
            [LoggingWebSocketHandlerDecorator]      ← 로깅
                              │
                              ▼
                 [사용자 WebSocketHandler]           ← 비즈니스 로직
                              │  session.sendMessage(reply)
                              ▼
            [ConcurrentWebSocketSessionDecorator]   ← 전송 직렬화/한도 검사 (STOMP 등)
                              │
                              ▼
                   [네이티브 세션.sendText/Binary]
```

1. 서버 런타임이 프레임을 받으면 `adapter` 패키지가 네이티브 세션 콜백을 Spring의 `WebSocketSession`/`WebSocketMessage`로 번역한다.
2. 번역된 호출은 데코레이터 체인(예외 → 로깅 → ...)을 통과해 사용자 핸들러의 `handleMessage`에 도달한다.
3. 핸들러가 응답을 보내면 `session.sendMessage()`가 (필요 시 동시성 데코레이터를 거쳐) 네이티브 세션의 전송 메서드로 내려간다.

## 설계 포인트 / 확장점

- **두 인터페이스로 런타임 격리**: 애플리케이션은 `WebSocketHandler` + `WebSocketSession`만 의존. 서버 교체가 코드에 영향을 주지 않는다.
- **데코레이터로 관심사 합성**: 예외·로깅·동시성·로깅은 모두 감싸기로 추가/제거. `unwrap`/`getLastHandler`가 본체 식별을 보장해 데코레이터가 몇 겹이든 협상 로직이 깨지지 않는다.
- **상태 모델 선택**: 공유 핸들러(기본) vs 연결별 핸들러(`PerConnectionWebSocketHandler`)를 상황에 맞춰 고른다.

## 정리

루트 패키지는 WebSocket을 "콜백 받는 `WebSocketHandler`"와 "보내고 닫는 `WebSocketSession`" 두 추상으로 압축하고, 서버별 차이는 `adapter`가 흡수한다. 그 위에 예외 안전망·로깅·동시 전송 직렬화·연결별 상태를 데코레이터로 합성해 끼운다. 이 단순하고 합성 가능한 모델이 위로는 SockJS와 STOMP, 옆으로는 클라이언트까지 그대로 재사용된다.
