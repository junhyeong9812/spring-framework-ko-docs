# spring-jms — Spring의 JMS 통합

> 한 줄 정의: **JMS(Jakarta Messaging) API를 Spring 프로그래밍 모델로 감싸, 동기 메시징(`JmsTemplate`)과 비동기 메시지 수신(리스너 컨테이너, `@JmsListener`)을 일관된 추상화로 제공하는 모듈.**

## 이 모듈이 푸는 문제

순수 Jakarta Messaging API로 메시지를 보내거나 받으려면 매번 `Connection` 생성 → `Session` 생성 → `MessageProducer`/`MessageConsumer` 생성 → 전송/수신 → `finally`에서 자원 닫기라는 장황한 보일러플레이트를 반복해야 한다. 게다가 모든 JMS 호출은 검사 예외(checked) `JMSException`을 던지고, 트랜잭션·확인(acknowledge) 모드·풀링은 직접 챙겨야 한다. spring-jms는 이 반복을 세 갈래로 해소한다.

- **동기 접근의 보일러플레이트 제거**: `JmsTemplate`이 자원 수명주기·예외 변환·트랜잭션 동기화를 대신 처리하고, 호출자는 콜백이나 한 줄짜리 `convertAndSend`/`receiveAndConvert`만 작성한다.
- **비동기 수신의 인프라화**: 리스너 컨테이너가 별도 스레드에서 메시지를 끊임없이 수신해 등록된 리스너에게 전달하고, 연결 장애 시 자동 복구하며, 동시 소비자 수를 동적으로 조절한다.
- **선언적 리스너**: `@JmsListener` 한 줄로 POJO 메서드를 메시지 엔드포인트로 만들고, `spring-messaging`의 인자 변환(`@Payload`, `@Header`)과 반환값-응답(reply) 메커니즘을 끌어온다.

여기에 검사 예외 `JMSException`을 비검사 `JmsException` 계층으로 변환해, 호출 코드가 예외 처리를 강제당하지 않게 한다.

## 의존 관계

```
        spring-core ──┐
       spring-beans ──┤
     spring-context ──┼──▶  spring-jms  ──▶  Jakarta Messaging API (jakarta.jms)
         spring-tx ───┤                      (+ 선택: spring-messaging, spring-oxm,
  spring-messaging ───┘                          micrometer-jakarta9 관측)
```

- **spring-core / spring-beans / spring-context**: 빈 생명주기, `Lifecycle`/`SmartLifecycle`, `TaskExecutor`, `BackOff` 등 인프라.
- **spring-tx**: `PlatformTransactionManager`, `TransactionSynchronizationManager`. `JmsTransactionManager`와 리스너 컨테이너의 외부 트랜잭션 연동에 사용.
- **spring-messaging (선택)**: `@JmsListener`의 인자 바인딩, `JmsMessagingTemplate`/`JmsClient`의 `Message<?>` 추상화.
- **micrometer-jakarta9 (선택)**: 클래스패스에 있으면 JMS 전송/처리 관측(Observation)을 자동 계측.

## 내부 목차 (읽는 순서)

1. [01-아키텍처와-패키지-구조.md](01-아키텍처와-패키지-구조.md) — 모듈 전체 지도, 패키지 책임, 예외 변환 계층, 공통 기반 클래스.
2. [02-JmsTemplate과-동기-메시징.md](02-JmsTemplate과-동기-메시징.md) — `JmsAccessor` → `JmsTemplate`의 콜백 구조와 send/receive/sendAndReceive 흐름.
3. [03-연결과-트랜잭션.md](03-연결과-트랜잭션.md) — `connection` 패키지: 공유/캐싱 ConnectionFactory, `JmsTransactionManager`, 자원 홀더.
4. [04-리스너-컨테이너.md](04-리스너-컨테이너.md) — `listener` 패키지: 컨테이너 계층, Simple vs Default, 폴링 루프, 동시성·확인·복구.
5. [05-애노테이션-기반-리스너.md](05-애노테이션-기반-리스너.md) — `@JmsListener`/`@EnableJms`, BeanPostProcessor, 엔드포인트·레지스트리·팩토리, 메서드 어댑터.
6. [06-메시지-변환과-지원.md](06-메시지-변환과-지원.md) — `support` 패키지: 메시지 컨버터, 목적지 리졸버, 헤더 매핑, `JmsClient`/`JmsMessagingTemplate`.

## 전체 패키지 구조

```
org.springframework.jms
├── (root)                      JmsException 계층 — 비검사 예외로 변환된 JMS 오류
│   ├── JmsException             모든 Spring JMS 예외의 추상 루트
│   ├── UncategorizedJmsException, InvalidDestinationException, ...
│
├── core                        ◀ 동기 메시징의 핵심 (ch.02)
│   ├── JmsOperations            JmsTemplate이 구현하는 연산 인터페이스
│   ├── JmsTemplate              send/receive/browse/sendAndReceive 구현
│   ├── JmsClient / JmsMessagingTemplate   spring-messaging 기반 고수준 클라이언트
│   ├── SessionCallback, ProducerCallback, MessageCreator, ...  콜백 타입
│   └── support/JmsGatewaySupport          게이트웨이 베이스
│
├── connection                  ◀ 연결·트랜잭션 (ch.03)
│   ├── SingleConnectionFactory  단일 공유 Connection 어댑터
│   ├── CachingConnectionFactory Session/Producer/Consumer 캐싱
│   ├── JmsTransactionManager    로컬 JMS 트랜잭션 매니저
│   ├── ConnectionFactoryUtils   트랜잭션 동기화된 Session 획득
│   ├── JmsResourceHolder, TransactionAwareConnectionFactoryProxy, ...
│
├── listener                    ◀ 비동기 수신 컨테이너 (ch.04)
│   ├── AbstractJmsListeningContainer       생명주기·공유 Connection
│   ├── AbstractMessageListenerContainer    리스너 실행·확인·롤백
│   ├── AbstractPollingMessageListenerContainer  폴링+트랜잭션
│   ├── SimpleMessageListenerContainer      setMessageListener 방식
│   ├── DefaultMessageListenerContainer     receive() 루프+동적 스케일
│   ├── SessionAwareMessageListener, MessageListenerContainer (SPI)
│   ├── adapter/                  POJO 메서드 어댑터 (ch.05)
│   │   ├── AbstractAdaptableMessageListener, MessagingMessageListenerAdapter
│   │   ├── MessageListenerAdapter, JmsResponse
│   └── endpoint/                 JCA 기반 메시지 엔드포인트
│       ├── JmsMessageEndpointManager, JmsActivationSpecConfig, ...
│
├── annotation                  ◀ 선언적 리스너 (ch.05)
│   ├── JmsListener, JmsListeners, EnableJms
│   ├── JmsListenerAnnotationBeanPostProcessor   @JmsListener 스캔
│   ├── JmsBootstrapConfiguration, JmsListenerConfigurer
│
├── config                      ◀ 엔드포인트·컨테이너 조립 (ch.05)
│   ├── JmsListenerContainerFactory + Default/Simple/Jca 구현
│   ├── JmsListenerEndpoint + Method/Simple 구현
│   ├── JmsListenerEndpointRegistry      컨테이너 생성·생명주기
│   ├── JmsListenerEndpointRegistrar     엔드포인트 등록 수집
│   └── JmsNamespaceHandler, *Parser     <jms:*> XML 네임스페이스
│
└── support                     ◀ 변환·해석 (ch.06)
    ├── JmsAccessor, JmsUtils, JmsHeaders, QosSettings
    ├── JmsHeaderMapper / SimpleJmsHeaderMapper
    ├── converter/               MessageConverter 계층
    │   ├── SimpleMessageConverter, MessagingMessageConverter
    │   ├── MappingJackson2/JacksonJson/Marshalling MessageConverter
    └── destination/             DestinationResolver 계층
        ├── DynamicDestinationResolver, JndiDestinationResolver, BeanFactory...
        └── JmsDestinationAccessor
```

각 장은 "왜 이 타입이 존재하고, 호출되면 무슨 일이 일어나는가"를 소스(7.1.0-SNAPSHOT) 기준으로 따라간다.
