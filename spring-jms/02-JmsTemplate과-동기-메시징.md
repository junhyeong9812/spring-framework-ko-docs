# 02. JmsTemplate과 동기 메시징

## 무엇을 / 왜

메시지를 "지금 보내고", 또는 "지금 한 건 받아오는" 동기 작업은 JDBC의 `JdbcTemplate`과 똑같은 고민을 안고 있다 — 자원 획득·정리, 예외 변환, 트랜잭션 동기화를 매번 손으로 짜야 한다. `JmsTemplate`은 이 패턴을 **콜백 기반 템플릿**으로 흡수한다. 호출자는 "Session으로 무엇을 할지"만 콜백으로 넘기고, 나머지(Connection/Session 생성, 트랜잭션 참여, 커밋, 닫기)는 템플릿이 책임진다.

이 장은 `JmsTemplate`이 구현하는 연산 계약(`JmsOperations`), 콜백 타입들, 그리고 send/receive/sendAndReceive가 실제로 어떻게 흐르는지를 따라간다.

## 핵심 타입

### 계약과 구현

```
JmsOperations (인터페이스)            ◀ 테스트 시 목킹 가능한 연산 계약
   │  execute(SessionCallback/ProducerCallback)
   │  send / convertAndSend           목적지로 전송
   │  receive / receiveAndConvert     동기 수신
   │  sendAndReceive                  요청-응답 (임시 큐 또는 지정 응답 큐)
   │  browse / browseSelected         큐 미리보기
   ▼
JmsTemplate (구현)  extends JmsDestinationAccessor implements JmsOperations
```

`JmsOperations`를 인터페이스로 둔 이유는 javadoc이 명시하듯 **테스트 용이성** — 호출 코드가 `JmsTemplate` 구상 클래스가 아니라 인터페이스에 의존하면 목/스텁으로 갈아끼우기 쉽다.

### 콜백 타입 (core 패키지)

템플릿이 자원을 열어 콜백에 "빌려주는(lending)" 구조다. 각 콜백은 받는 자원이 다르다.

```
SessionCallback<T>     doInJms(Session)                  ← 가장 일반적, Session 하나
ProducerCallback<T>    doInJms(Session, MessageProducer) ← 복잡한 전송
BrowserCallback<T>     doInJms(Session, QueueBrowser)    ← 큐 탐색
MessageCreator         createMessage(Session) : Message  ← 보낼 메시지 직접 생성
MessagePostProcessor   postProcessMessage(Message)       ← 변환 후 메시지 가공
```

`MessageCreator`/`MessagePostProcessor`는 자원이 아니라 "메시지 만들기/다듬기" 훅이라는 점에서 결이 다르다.

### 상태와 기본값

`JmsTemplate`이 들고 있는 주요 설정과 기본값:
- `messageConverter` = `SimpleMessageConverter` — `convertAndSend`/`receiveAndConvert`에서 객체↔메시지 변환 (ch.06).
- `defaultDestination` — 목적지 인자 없는 오버로드가 쓰는 기본 목적지. `Destination` 객체 또는 이름 문자열을 담는다.
- `receiveTimeout` = `RECEIVE_TIMEOUT_INDEFINITE_WAIT(0)` — 수신 시 무한 대기.
- `explicitQosEnabled`(false), `deliveryMode`, `priority`, `timeToLive` — QoS. `explicitQosEnabled`가 true일 때만 이 값들이 전송에 적용된다.
- `observationRegistry` — micrometer가 클래스패스에 있으면 Session을 계측 프록시로 감싼다.

## 동작 흐름

### 1) `execute` — 모든 작업의 심장

거의 모든 메서드가 결국 `execute(SessionCallback, startConnection)`로 수렴한다. 핵심은 **트랜잭션에 동참하는 Session을 먼저 찾고, 없으면 새로 만들고, 끝나면 정리**하는 것이다.

```
execute(action, startConnection)
   │
   ├─▶ ConnectionFactoryUtils.doGetTransactionalSession(cf, resourceFactory, startConnection)
   │       └─ 현재 스레드에 트랜잭션 동기화된 Session이 묶여 있으면 그것을 반환
   │
   ├─ (반환값 null = 트랜잭션 밖) ──▶ conToClose = createConnection()
   │                                  sessionToClose = createSession(con)
   │                                  startConnection이면 con.start()
   │
   ├─ (micrometer 있으면) Session을 관측 프록시로 감쌈
   │
   ├─▶ return action.doInJms(sessionToUse)      ← 콜백 실행
   │
   ├─ catch (JMSException) → convertJmsAccessException   ← 비검사 예외로
   └─ finally → JmsUtils.closeSession(sessionToClose)
                ConnectionFactoryUtils.releaseConnection(conToClose, ...)
```

여기서 `transactionalResourceFactory`(내부 `JmsTemplateResourceFactory`)가 다리 역할을 한다. `ConnectionFactoryUtils`가 트랜잭션 동기화된 Session을 찾거나 새로 만들 때, 이 팩토리의 `createConnection`/`createSession`/`getSession`을 콜백해 템플릿의 protected 메서드로 위임한다. 즉 **트랜잭션 통합 로직(connection 패키지)과 자원 생성 정책(템플릿)이 분리**되어 있다.

`isSynchedLocalTransactionAllowed()`가 `isSessionTransacted()`를 반환하므로, `sessionTransacted=true`이면 트랜잭션 밖에서도 짧은 로컬 JMS 트랜잭션을 만들어 전송 직후 커밋한다.

### 2) send — `doSend`까지

```
send(destination, messageCreator)
   └─▶ execute(session -> { doSend(session, destination, messageCreator); return null; }, false)
          │
          ▼ doSend(session, destination, creator)
             producer = createProducer(session, destination)   // id/timestamp 비활성 옵션 적용
             message  = creator.createMessage(session)
             doSend(producer, message)
                ├─ deliveryDelay >= 0 이면 producer.setDeliveryDelay(...)
                ├─ explicitQosEnabled 이면 producer.send(msg, deliveryMode, priority, timeToLive)
                └─ 아니면 producer.send(msg)
             // 로컬 트랜잭션 Session이면 JmsUtils.commitIfNecessary(session)
             finally → closeMessageProducer(producer)
```

`convertAndSend(destination, object)`는 `send(destination, session -> getMessageConverter().toMessage(object, session))`로 한 줄 위임한다 — 컨버터가 만든 메시지를 그대로 `send`에 태우는 것이다. `MessagePostProcessor` 오버로드는 변환된 메시지를 후처리한 뒤 반환한다.

전송 후 커밋 판단의 핵심은 `isSessionLocallyTransacted(session)`이다. Session이 transacted이고 **외부 트랜잭션 코디네이터(JTA 등)에 묶이지 않은** 로컬 트랜잭션일 때만 직접 커밋한다. JTA 환경에서는 커밋을 외부에 맡겨야 하므로 이 분기가 중요하다.

### 3) receive — 확인(acknowledge)까지

```
receiveSelected(destination, selector)
   └─▶ execute(session -> doReceive(session, destination, selector), startConnection=true)
          │  (수신은 Connection.start()가 필요하므로 true)
          ▼ doReceive → createConsumer(session, dest, selector) → doReceive(session, consumer)
             timeout = getReceiveTimeout()  (트랜잭션 타임아웃 있으면 더 짧은 쪽)
             message = receiveFromConsumer(consumer, timeout)
             ├─ session.getTransacted() && 로컬 트랜잭션 → commitIfNecessary
             └─ isClientAcknowledge(session) && message != null → message.acknowledge()
             finally → closeMessageConsumer(consumer)
```

수신은 전송과 달리 `startConnection=true`로 `execute`를 부른다 — 메시지를 받으려면 Connection이 started 상태여야 하기 때문이다. `receiveAndConvert`는 `doConvertFromMessage`로 컨버터를 태워 페이로드를 꺼낸다.

### 4) sendAndReceive — 요청-응답

```
sendAndReceive(destination, messageCreator)
   └─▶ executeLocal(session -> doSendAndReceive(session, destination, creator), true)
          │  (executeLocal: 항상 비-트랜잭션 새 Session 생성, 기존 트랜잭션에 동참하지 않음)
          ▼ doSendAndReceive
             responseQueue = session.createTemporaryQueue()   // 임시 큐 생성
             requestMessage.setJMSReplyTo(responseQueue)
             producer.send(requestMessage)
             consumer = session.createConsumer(responseQueue)  // 임시 큐에서 응답 대기
             return receiveFromConsumer(consumer, receiveTimeout)
             finally → responseQueue.delete()
```

요청-응답은 의도적으로 `executeLocal`을 쓴다. 요청 전송과 응답 수신이 같은 Session에서 일어나야 하고, 외부 트랜잭션에 섞이면 안 되기 때문이다. 7.0.4부터 추가된 `sendAndReceive(dest, responseQueue, creator)` 오버로드는 임시 큐 대신 **지정 응답 큐 + `JMSCorrelationID` 선택자**로 상관관계를 맞춘다.

## 핵심 메서드

- **`execute(SessionCallback, boolean)`**: 자원·트랜잭션·예외·관측을 모두 책임지는 단일 진입점. 다른 모든 연산이 여기로 귀결된다.
- **`doSend(MessageProducer, Message)`**: QoS 적용 여부(`explicitQosEnabled`)에 따라 `send`의 4-인자/1-인자 버전을 가른다. 관리자가 정한 기본 QoS를 덮어쓸지의 분기점.
- **`isSessionLocallyTransacted(Session)`**: 로컬 JMS 트랜잭션 vs 외부 코디네이터 트랜잭션 구분. 직접 커밋할지 외부에 맡길지를 결정.
- **`createConsumer(...)`**: pub-sub 도메인일 때만 `noLocal` 플래그를 넘긴다(일부 큐 구현은 noLocal에 예외를 던지기 때문).

## 설계 포인트 / 확장점

- **콜백 + 템플릿 메서드**: "자원을 빌려주고 콜백을 실행하고 반드시 정리"가 모든 메서드의 뼈대다. `create*`/`doSend`/`doReceive`가 전부 protected라 하위 클래스가 동작을 가로챌 수 있다.
- **복사 생성자 `JmsTemplate(JmsAccessor)`** (7.0): 기존 템플릿/접근자의 설정을 그대로 복제해 변형 템플릿을 만든다. `JmsClient`가 QoS별 변형 핸들을 만들 때 활용된다.
- **고수준 대안들**: `JmsMessagingTemplate`(spring-messaging의 `Message<?>`로 작업)과 `JmsClient`(fluent 핸들, QoS를 빌더로 설정)는 모두 내부적으로 `JmsTemplate`/`JmsOperations`에 위임한다(ch.06). 즉 `JmsTemplate`은 동기 메시징의 **공통 엔진**이다.

## 정리

`JmsTemplate`은 "Session으로 무엇을 할지"만 콜백으로 받고, Connection/Session의 생성·트랜잭션 참여·커밋·정리·예외 변환을 전부 떠안는 동기 메시징 엔진이다. 모든 send/receive/browse/sendAndReceive가 `execute`로 수렴하며, 트랜잭션 동참 여부는 `ConnectionFactoryUtils`와 `isSessionLocallyTransacted`로 판가름 난다. 다음 장에서 그 `ConnectionFactoryUtils`와 연결·트랜잭션 인프라를 직접 들여다본다.
