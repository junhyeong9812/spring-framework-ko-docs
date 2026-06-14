# spring-tx — 트랜잭션 추상화

> Spring Framework 7.1.0-SNAPSHOT 기준 해설. 소스: `spring-tx/src/main/java`

## 한 줄 정의

`spring-tx`는 **JDBC·JPA·JTA 등 서로 다른 트랜잭션 API를 단 하나의 추상화(`PlatformTransactionManager` / `ReactiveTransactionManager`)로 통일하고, 그 위에 선언적(`@Transactional`)·프로그래밍적(`TransactionTemplate`) 경계 설정을 얹는 모듈**이다.

## 이 모듈이 푸는 문제

애플리케이션 코드는 "여기서부터 저기까지 한 트랜잭션으로 묶어라"라는 의도만 표현하고 싶다. 그런데 실제 트랜잭션 제어 API는 자원마다 제각각이다 — JDBC는 `Connection.commit()`, JPA는 `EntityManager.getTransaction()`, JTA는 `UserTransaction`. 게다가 "이미 진행 중인 트랜잭션이 있으면 합류하고 없으면 새로 시작" 같은 전파(propagation) 규칙, 예외 발생 시 롤백 판단, 커밋 직전/직후 콜백 같은 공통 관심사가 매번 반복된다.

`spring-tx`는 이 문제를 네 층으로 분리해 해결한다.

1. **추상화 모델** — 트랜잭션을 `TransactionDefinition`(요청 사양)·`TransactionStatus`(진행 상태)·`PlatformTransactionManager`(전략)로 표현한다. 애플리케이션은 자원 종류를 몰라도 된다.
2. **워크플로 엔진** — `AbstractPlatformTransactionManager`가 전파 동작, 중첩/중단/재개, 동기화 콜백, 롤백 마킹 같은 공통 흐름을 전부 구현하고, 자원별 begin/commit/rollback만 하위 클래스 템플릿 메서드로 남긴다.
3. **선언적 경계 설정** — AOP 인터셉터(`TransactionInterceptor`)가 `@Transactional` 메서드를 가로채 트랜잭션을 자동으로 열고 닫는다.
4. **부가 인프라** — 트랜잭션 단계 연동 이벤트(`@TransactionalEventListener`), 리액티브 트랜잭션, 그리고 벤더 예외를 Spring `DataAccessException` 계층으로 옮기는 변환기.

## 의존 관계

```
        ┌────────────────────────────────────────────┐
        │                spring-tx                    │
        │  transaction / dao / jca                    │
        └───────────────┬────────────────────────────┘
                        │ 의존(컴파일)
     ┌──────────────┬───┴───────┬───────────────┐
     ▼              ▼           ▼               ▼
 spring-core   spring-beans  spring-aop   spring-context
 (NestedRTE,   (BeanFactory  (Pointcut,   (@Configuration,
  Ordered)      Aware 등)     Advisor)     EventListener)

  선택적(optional): reactor-core(리액티브), io.vavr(Try), jakarta.transaction(JTA), jakarta.resource(JCA)
```

- **의존하는 모듈**: `spring-core`(예외 기반 클래스 `NestedRuntimeException`, `Ordered`, `ReactiveAdapterRegistry`), `spring-beans`(`BeanFactoryAware`, `FactoryBean`), `spring-aop`(`Pointcut`/`Advisor`/`MethodInterceptor` — 선언적 트랜잭션의 토대), `spring-context`(`@Configuration`, `@Import`, `ApplicationListener` — 애너테이션 구동과 이벤트).
- **이 모듈에 의존하는 모듈**: `spring-jdbc`(`DataSourceTransactionManager`), `spring-orm`(`JpaTransactionManager`, `HibernateTransactionManager`), `spring-r2dbc`(리액티브), Spring Boot의 트랜잭션 자동 구성 등. 즉 모든 "구체적 트랜잭션 매니저"는 여기서 정의한 추상화를 구현한다.

> 참고: `DataSourceTransactionManager`, `JpaTransactionManager` 등 자주 쓰는 구현체는 이 모듈에 **없다**. 이 모듈은 추상화와 골격(JTA 구현 제외)만 제공하고, 자원별 구현은 `spring-jdbc`/`spring-orm`에 있다. 본 챕터는 추상화와 흐름에 집중한다.

## 하위 챕터 목차

| 장 | 제목 | 무엇을 다루나 |
|----|------|--------------|
| 01 | [트랜잭션 추상화 핵심 모델](01-핵심-추상화-모델.md) | `PlatformTransactionManager`·`TransactionDefinition`·`TransactionStatus`와 전파/격리 상수, 예외 계층 |
| 02 | [전파와 동기화 엔진: AbstractPlatformTransactionManager](02-전파와-동기화-엔진.md) | getTransaction/commit/rollback 워크플로, 7가지 전파, suspend/resume, `TransactionSynchronizationManager` |
| 03 | [선언적 트랜잭션: AOP 인터셉터 계층](03-선언적-트랜잭션-인터셉터.md) | `TransactionInterceptor`·`TransactionAspectSupport`, 속성 소스, 롤백 규칙, Pointcut/Advisor |
| 04 | [애너테이션 구동 구성](04-애너테이션-구동-구성.md) | `@Transactional`·`@EnableTransactionManagement`, 셀렉터·`@Configuration`·XML 네임스페이스 부트스트랩 |
| 05 | [프로그래밍적·리액티브 트랜잭션](05-프로그래밍적-리액티브-트랜잭션.md) | `TransactionTemplate`, `ReactiveTransactionManager`, `TransactionalOperator`, `TransactionContext` |
| 06 | [트랜잭션 이벤트·DAO 예외 변환·JTA](06-이벤트-예외변환-jta.md) | `@TransactionalEventListener`, `PersistenceExceptionTranslator`, `DataAccessException` 계층, JTA 연동 |

## 전체 패키지 구조 ASCII 맵

```
org.springframework
├── transaction                         ── 추상화 핵심 (1장)
│   ├── TransactionManager              마커 슈퍼인터페이스
│   ├── PlatformTransactionManager      명령형 전략 (getTransaction/commit/rollback)
│   ├── ReactiveTransactionManager      리액티브 전략 (Mono 반환)
│   ├── ConfigurableTransactionManager  실행 리스너 설정 가능 매니저
│   ├── TransactionDefinition           트랜잭션 요청 사양(전파/격리/타임아웃/readOnly)
│   ├── TransactionExecution            상태 공통 베이스
│   ├── TransactionStatus               명령형 진행 상태 (+ SavepointManager)
│   ├── ReactiveTransaction             리액티브 진행 상태
│   ├── SavepointManager                세이브포인트 API
│   ├── TransactionExecutionListener    begin/commit/rollback 관찰 훅
│   └── *Exception                      TransactionException 계층 + 구체 예외들
│
│   ├── support                         ── 워크플로 엔진 (2장) + 프로그래밍적 (5장)
│   │   ├── AbstractPlatformTransactionManager  전파/동기화/중첩 전체 구현 골격
│   │   ├── DefaultTransactionStatus / AbstractTransactionStatus
│   │   ├── TransactionSynchronizationManager    스레드 바운드 자원·동기화 레지스트리
│   │   ├── TransactionSynchronization           커밋 전후 콜백 인터페이스
│   │   ├── DefaultTransactionDefinition          가변 정의 구현
│   │   ├── TransactionTemplate / TransactionOperations / TransactionCallback
│   │   ├── ResourceHolderSupport / ResourceHolderSynchronization  자원 홀더
│   │   └── SimpleTransactionScope                트랜잭션 스코프 빈
│   │
│   ├── interceptor                     ── 선언적 트랜잭션 (3장)
│   │   ├── TransactionAspectSupport             경계 설정 핵심 로직(명령형/리액티브)
│   │   ├── TransactionInterceptor              AOP Alliance MethodInterceptor
│   │   ├── TransactionAttribute                정의 + rollbackOn() 규칙
│   │   ├── DefaultTransactionAttribute / RuleBasedTransactionAttribute
│   │   ├── RollbackRuleAttribute / NoRollbackRuleAttribute
│   │   ├── *TransactionAttributeSource          메서드→속성 매핑(애너/이름/맵 기반)
│   │   ├── AbstractFallbackTransactionAttributeSource  메서드>클래스 폴백 + 캐시
│   │   ├── TransactionAttributeSourcePointcut / ...Advisor
│   │   └── TransactionProxyFactoryBean          단일 빈 프록시 팩토리
│   │
│   ├── annotation                      ── 애너테이션 구동 (4장)
│   │   ├── Transactional / Propagation / Isolation / RollbackOn
│   │   ├── EnableTransactionManagement
│   │   ├── TransactionManagementConfigurationSelector
│   │   ├── ProxyTransactionManagementConfiguration / Abstract...
│   │   ├── AnnotationTransactionAttributeSource
│   │   ├── SpringTransactionAnnotationParser / Jta... / Ejb3...
│   │   └── TransactionManagementConfigurer / TransactionBeanRegistrationAotProcessor
│   │
│   ├── config                          ── XML 네임스페이스 부트스트랩 (4장)
│   │   ├── TxNamespaceHandler / AnnotationDrivenBeanDefinitionParser
│   │   ├── TxAdviceBeanDefinitionParser / JtaTransactionManagerFactoryBean
│   │   └── TransactionManagementConfigUtils
│   │
│   ├── reactive                        ── 리액티브 트랜잭션 (5장)
│   │   ├── AbstractReactiveTransactionManager / GenericReactiveTransaction
│   │   ├── TransactionalOperator / TransactionalOperatorImpl
│   │   ├── TransactionContext / TransactionContextManager / ...Holder
│   │   └── TransactionSynchronizationManager(reactive)
│   │
│   ├── event                           ── 트랜잭션 단계 이벤트 (6장)
│   │   ├── TransactionalEventListener / TransactionPhase
│   │   ├── TransactionalApplicationListener(+Adapter/MethodAdapter)
│   │   └── TransactionalApplicationListenerSynchronization
│   │
│   └── jta                             ── JTA 연동 (6장)
│       ├── JtaTransactionManager / WebLogicJtaTransactionManager
│       ├── SpringJtaSynchronizationAdapter / JtaAfterCompletionSynchronization
│       └── TransactionFactory / SimpleTransactionFactory
│
├── dao                                 ── DAO 예외 추상화 (6장)
│   ├── DataAccessException             벤더 중립 예외 계층 루트
│   ├── (Transient/NonTransient/Recoverable)DataAccessException
│   ├── DuplicateKeyException / OptimisticLockingFailureException / ...
│   ├── annotation: PersistenceExceptionTranslationPostProcessor / ...Advisor
│   └── support: PersistenceExceptionTranslator / ...Interceptor / DataAccessUtils
│
└── jca                                 ── JCA 메시지 엔드포인트 (본 해설서 범위 밖, 참고만)
    ├── endpoint: AbstractMessageEndpointFactory / GenericMessageEndpointManager
    └── support: ResourceAdapterFactoryBean / LocalConnectionFactoryBean
```

각 장은 위 패키지 묶음을 하나씩 따라가며 "왜 존재하고, 호출되면 무슨 일이 일어나는가"를 설명한다. 1·2장이 토대이며, 3·4장이 일상에서 가장 많이 만나는 `@Transactional`의 내부, 5·6장이 응용 영역이다.
