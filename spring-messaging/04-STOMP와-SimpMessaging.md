# 04. STOMP와 SimpMessaging 브로커

## 1. 무엇을 / 왜

`simp`는 **Simple (text-oriented) Messaging Protocol**, 사실상 STOMP를 가리킨다. 이 패키지군은 앞선 추상화(채널·메서드 핸들러·변환)를 조립해 **WebSocket 위에서 발행-구독(pub/sub) 메시징**을 구현한다. 브라우저가 STOMP 프레임으로 `SUBSCRIBE /topic/prices`를 보내면, 서버가 그 구독을 기억했다가 누군가 `/topic/prices`로 발행할 때 구독자 전원에게 `MESSAGE` 프레임을 되쏘는 — 그 전체 흐름이 여기 있다.

spring-websocket이 WebSocket 연결을 STOMP 프레임으로 디코딩해 이 인프라의 **채널**에 흘려 넣고, 여기서 라우팅·브로커링·사용자별 전송이 일어난다. 즉 spring-messaging은 STOMP의 "두뇌"를, spring-websocket은 "입출력"을 맡는다.

서브패키지:

- `simp` — 공통 모델(`SimpMessageType`, `SimpMessageHeaderAccessor`, `SimpMessagingTemplate`).
- `simp/broker` — 인메모리 브로커와 구독 레지스트리.
- `simp/stomp` — STOMP 프로토콜 인코딩/디코딩, 외부 브로커 릴레이, STOMP 클라이언트.
- `simp/config` — 채널·핸들러를 모두 와이어링하는 자바 설정 베이스.
- `simp/user` — 사용자별 목적지(`/user/...`) 해석.
- `simp/annotation` — `@SubscribeMapping`, `@SendToUser`와 STOMP용 어노테이션 핸들러.

---

## 2. 핵심 타입과 전체 아키텍처

STOMP 처리의 중심에는 **세 개의 채널**이 있고, 그 사이에 핸들러들이 구독자로 매달린다.

```
                          (브라우저 ↔ WebSocket, spring-websocket 담당)
                                      │  STOMP 프레임 ↔ Message
   ┌──────────────────────────────────┼──────────────────────────────────┐
   │                                   ▼                                   │
   │   ┌─────────────────────┐   clientInboundChannel   ┌──────────────┐  │
   │   │ 클라이언트가 보낸 메시지 │ ───────────────────────▶ │ 구독자들:     │  │
   │   └─────────────────────┘                          │ • SimpAnnotationMethodMessageHandler (@MessageMapping)
   │                                                     │ • UserDestinationMessageHandler
   │                                                     │ • SimpleBroker / StompBrokerRelay
   │                                                     └──────┬───────┘  │
   │                                                            │          │
   │   애플리케이션 @MessageMapping 반환값(@SendTo) ──┐          │ 브로커가  │
   │                                                 ▼          │ 구독자에게 │
   │                                         brokerChannel      │ 전달      │
   │                                                 │          ▼          │
   │                                                 └──▶ Broker ─▶ clientOutboundChannel ─▶ (브라우저)
   └────────────────────────────────────────────────────────────────────┘
```

세 채널 모두 챕터 01의 `ExecutorSubscribableChannel`이다. `simp/config/AbstractMessageBrokerConfiguration`이 이들을 빈으로 만들고, 각 핸들러를 적절한 채널에 `subscribe`시킨다.

### SimpMessageType과 헤더 접근자

```
SimpMessageType  : CONNECT / SUBSCRIBE / UNSUBSCRIBE / MESSAGE / DISCONNECT / HEARTBEAT ...
                   — 프로토콜 중립적인 "메시지 종류" 열거형

MessageHeaderAccessor (챕터 01)
   └─ NativeMessageHeaderAccessor   : 외부(STOMP) 원본 헤더를 NATIVE_HEADERS 에 분리 보관
        └─ SimpMessageHeaderAccessor : simpDestination, simpSessionId, simpMessageType,
        │                              simpSubscriptionId, simpUser ... 공통 처리 헤더
        └─ StompHeaderAccessor        : STOMP 명령(CONNECT/SEND/MESSAGE)·STOMP 원본 헤더 매핑
```

`SimpMessageHeaderAccessor`가 프로토콜 무관한 공통 헤더(목적지·세션·구독 ID·사용자)를 제공하고, `StompHeaderAccessor`가 그것을 실제 STOMP 명령/헤더와 양방향 매핑한다. 덕분에 브로커·어노테이션 핸들러는 STOMP를 몰라도 `SimpMessageHeaderAccessor`만 보고 동작한다.

### StompCommand ↔ SimpMessageType

`simp/stomp/StompCommand`는 각 STOMP 명령을 `SimpMessageType`에 매핑하고, 목적지/구독 ID/본문 필요 여부를 메타데이터로 들고 있다.

```java
// StompCommand.java
SEND(SimpMessageType.MESSAGE, true, false, true),     // 목적지O, 구독ID X, 본문O
SUBSCRIBE(SimpMessageType.SUBSCRIBE, true, true, false),
MESSAGE(SimpMessageType.MESSAGE, true, true, true);   // 서버→클라
```

`StompDecoder`/`StompEncoder`가 바이트 ↔ `Message` 변환을 담당한다. `StompDecoder`는 한 버퍼에서 0개·1개·여러 개의 완전한 STOMP 프레임을 읽고, 잘린 프레임이 남으면 버퍼를 되감아 호출자가 다음 입력까지 버퍼링하게 한다(`BufferingStompDecoder`가 그 버퍼링을 래핑).

---

## 3. 동작 흐름

### 3.1 구독과 발행 (SimpleBrokerMessageHandler)

`simp/broker/SimpleBrokerMessageHandler`는 인메모리 브로커다. `brokerChannel`과 `clientInboundChannel`의 구독자로 등록되어 들어오는 메시지를 타입별로 분기한다.

```java
// SimpleBrokerMessageHandler.java — handleMessageInternal()
SimpMessageType messageType = SimpMessageHeaderAccessor.getMessageType(headers);
if (SimpMessageType.MESSAGE.equals(messageType)) {
    sendMessageToSubscribers(destination, message);       // 발행 → 구독자 전파
}
else if (SimpMessageType.CONNECT.equals(messageType)) {
    // 세션 등록 + CONNECT_ACK 를 clientOutboundChannel 로 회신
}
else if (SimpMessageType.SUBSCRIBE.equals(messageType)) {
    this.subscriptionRegistry.registerSubscription(message);
}
else if (SimpMessageType.UNSUBSCRIBE.equals(messageType)) {
    this.subscriptionRegistry.unregisterSubscription(message);
}
else if (SimpMessageType.DISCONNECT.equals(messageType)) {
    handleDisconnect(sessionId, user, message);           // 세션·구독 정리 + DISCONNECT_ACK
}
```

발행 시 구독자 전파:

```java
// sendMessageToSubscribers()
MultiValueMap<String,String> subscriptions = subscriptionRegistry.findSubscriptions(message);
subscriptions.forEach((sessionId, subscriptionIds) -> {
    for (String subscriptionId : subscriptionIds) {
        // 세션·구독 ID 를 헤더에 박은 새 MESSAGE 를 만들어
        // 그 세션의 clientOutboundChannel 로 전송
        info.getClientOutboundChannel().send(reply);
    }
});
```

```
SEND /topic/prices ──▶ clientInboundChannel ──▶ SimpleBroker
                                                    │ findSubscriptions("/topic/prices")
                                                    │   → {sessionA:[sub1], sessionB:[sub3]}
                                                    ▼
                       각 세션의 clientOutboundChannel ──▶ MESSAGE 프레임 ──▶ 각 브라우저
```

**`DefaultSubscriptionRegistry`** (`simp/broker/DefaultSubscriptionRegistry`)가 구독을 인메모리에 보관하고 `PathMatcher`(기본 `AntPathMatcher`)로 목적지를 매칭한다. 구독 메시지에 SpEL `selector` 헤더를 달아 추가 필터링도 가능하다(6.1부터 기본 비활성, `selectorHeaderName` 설정 시 활성). 매칭 결과는 캐시되어 반복 발행 시 빠르다.

### 3.2 외부 브로커로 릴레이 (StompBrokerRelayMessageHandler)

인메모리 브로커 대신 RabbitMQ·ActiveMQ 같은 진짜 STOMP 브로커를 쓸 때는 `simp/stomp/StompBrokerRelayMessageHandler`로 교체한다. 동작은 다르지만 **같은 채널 인터페이스**라 애플리케이션 코드는 무변경이다.

- 클라이언트 세션마다 브로커로의 **TCP 연결**을 열고(`tcp` 패키지, 챕터 05), 클라이언트 메시지를 그 연결로 그대로 전달한다.
- 브로커가 보낸 메시지는 세션 ID를 붙여 `clientOutboundChannel`로 되돌린다.
- 추가로 서버 발(發) 메시지를 위한 공유 **"system" 연결**(`SYSTEM_SESSION_ID = "_system_"`)을 항상 열어 둔다 — 클라이언트 세션 없이 애플리케이션이 직접 발행하는 메시지용.
- `AbstractBrokerMessageHandler`가 `brokerAvailable` 상태를 추적하며 가용/불가용 전환 시 `BrokerAvailabilityEvent`를 발행한다.

### 3.3 어노테이션 라우팅 (SimpAnnotationMethodMessageHandler)

`simp/annotation/support/SimpAnnotationMethodMessageHandler`는 챕터 03의 `AbstractMethodMessageHandler<SimpMessageMappingInfo>`를 STOMP에 특화한 것이다. `clientInboundChannel`의 구독자로 등록되어, 클라이언트 메시지를 `@MessageMapping`/`@SubscribeMapping` 메서드로 라우팅한다.

- `getDestination`은 `simpDestination` 헤더에서 목적지를 꺼낸다.
- 매핑은 `SimpMessageMappingInfo`(목적지 패턴 조건 + `SimpMessageTypeMessageCondition`)로, `@MessageMapping`은 SEND를, `@SubscribeMapping`은 SUBSCRIBE를 구분 처리.
- 반환값은 `SendToMethodReturnValueHandler`가 `@SendTo`/`@SendToUser` 목적지로 메시지를 만들어 `brokerChannel`(또는 `brokerMessagingTemplate`)에 보낸다 → 다시 브로커가 구독자에게 전파.

```
clientInboundChannel ─▶ SimpAnnotationMethodMessageHandler
                            │  @MessageMapping("/app/greet") 메서드 호출
                            │  반환값 Greeting
                            ▼  @SendTo("/topic/greetings")
                        brokerChannel ─▶ Broker ─▶ 구독자들
```

### 3.4 사용자별 목적지 (simp/user)

특정 사용자에게만 보내려면 `/user/{username}/queue/...` 형태를 쓴다. `UserDestinationMessageHandler`가 `clientInboundChannel`·`brokerChannel`의 구독자로서 이런 메시지를 가로채, `UserDestinationResolver`(`DefaultUserDestinationResolver`)로 **현재 그 사용자의 활성 세션들**에 맞는 실제 목적지로 번역한 뒤 `brokerChannel`에 다시 보낸다. `SimpUserRegistry`가 누가 어떤 세션·구독을 갖는지 추적하고, 다중 서버 환경에선 `MultiServerUserRegistry`가 서버 간 사용자 정보를 브로드캐스트로 동기화한다.

---

## 4. 핵심 메서드 / 설정 진입점

- **`AbstractMessageBrokerConfiguration`** (`simp/config`): 전체 와이어링의 중심. `@Bean`으로 세 채널(`clientInboundChannel`/`clientOutboundChannel`/`brokerChannel`)과 그 `Executor`, `SimpAnnotationMethodMessageHandler`, 브로커(`simpleBrokerMessageHandler` 또는 `stompBrokerRelayMessageHandler`), `UserDestinationMessageHandler`, `brokerMessagingTemplate`, `brokerMessageConverter`(JSON 등 포함 `CompositeMessageConverter`)를 생성한다. spring-websocket의 `@EnableWebSocketMessageBroker`가 이 클래스를 상속해 채널에 WebSocket 입출력을 연결한다.
- **`MessageBrokerRegistry`** (`simp/config`): 위 설정에서 사용자가 `configureMessageBroker(registry)`로 커스터마이즈하는 DSL. `enableSimpleBroker("/topic")` vs `enableStompBrokerRelay(...)`, 애플리케이션 목적지 프리픽스(`/app`), 사용자 프리픽스(`/user`)를 여기서 정한다 — 이 한 번의 선택이 인메모리 브로커냐 외부 릴레이냐를 가른다.
- **`SimpMessagingTemplate`** (`simp`): 챕터 02의 `AbstractMessageSendingTemplate`을 `brokerChannel` 대상으로 구현. `convertAndSend("/topic/x", payload)`, `convertAndSendToUser(user, dest, payload)`로 서버가 임의 시점에 발행할 수 있게 한다.
- **`SimpleBrokerMessageHandler.handleMessageInternal`**: 메시지 타입으로 분기해 구독 등록·발행·연결 관리를 수행하는 인메모리 브로커의 본체(위 3.1).

---

## 5. 설계 포인트 / 확장점

- **채널을 경계로 한 컴포넌트 분리**: 모든 컴포넌트가 세 `SubscribableChannel`에 느슨하게 매달려 있다. 브로커를 `SimpleBroker`↔`StompBrokerRelay`로 바꿔도, 어노테이션 핸들러·사용자 목적지 핸들러는 그대로다. `Executor` 기반 채널이라 컴포넌트 간 스레드 경계도 채널이 흡수한다.
- **헤더 접근자 계층화**: `NativeMessageHeaderAccessor`로 STOMP 원본 헤더와 Spring 처리 헤더를 분리하고, `SimpMessageHeaderAccessor`로 프로토콜 중립 뷰를 제공. 브로커 코드가 STOMP에 종속되지 않는 비결.
- **메서드 핸들러 엔진 재사용**: `SimpAnnotationMethodMessageHandler`는 챕터 03 엔진에 "목적지 추출 + STOMP 매핑 조건"만 끼운 얇은 특화다.
- **확장점**: `configureMessageBroker`(브로커 종류·프리픽스), `configureClientInboundChannel`(인터셉터로 인증/로깅), 커스텀 `SubscriptionRegistry`, `SimpUserRegistry` 교체, `MessageHeaderInitializer`로 생성되는 모든 메시지 헤더 초기화.

---

## 6. 정리

`simp`는 앞선 모든 추상화를 조립해 STOMP-over-WebSocket 발행-구독 메시징을 완성한다. 세 개의 `ExecutorSubscribableChannel`을 버스로 삼아, 어노테이션 핸들러가 `@MessageMapping`을 라우팅하고, 브로커(`SimpleBroker` 또는 외부 릴레이)가 구독을 기억해 발행을 전파하며, 사용자 목적지 핸들러가 `/user/...`를 활성 세션으로 번역한다. `StompCommand`↔`SimpMessageType` 매핑과 계층화된 헤더 접근자가 프로토콜 세부를 격리하고, `AbstractMessageBrokerConfiguration`이 이 모든 빈을 한자리에 와이어링한다. spring-websocket은 이 두뇌에 WebSocket 입출력만 연결하면 된다.
