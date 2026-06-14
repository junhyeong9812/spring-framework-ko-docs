# 06. 트랜잭션 이벤트 · DAO 예외 변환 · JTA

> 소스: `.../transaction/event/`, `.../dao/` 및 `.../dao/(annotation|support)/`, `.../transaction/jta/`
> 핵심: `@TransactionalEventListener`/`TransactionPhase`, `DataAccessException` 계층, `PersistenceExceptionTranslator`, `JtaTransactionManager`

## 무엇을 / 왜

앞선 다섯 장이 "트랜잭션을 어떻게 여닫는가"였다면, 이 장은 그 **주변 인프라** 셋을 묶는다.

1. **트랜잭션 단계 이벤트** — "결제가 커밋된 *후에만* 알림 메일을 보내라" 같은 요구. 일반 `@EventListener`는 발행 즉시 실행되므로 커밋 보장이 없다. `@TransactionalEventListener`가 커밋/롤백 단계에 이벤트 처리를 연동한다.
2. **DAO 예외 변환** — JDBC `SQLException`, JPA `PersistenceException`은 벤더·기술마다 다르다. Spring은 이를 **기술 중립적인 `DataAccessException` 계층**으로 옮겨, "JDBC를 쓰는지 모른 채 낙관적 락 실패를 처리"할 수 있게 한다.
3. **JTA 연동** — 분산 트랜잭션(여러 자원에 걸친). `JtaTransactionManager`가 2장 골격 위에 JTA 백엔드를 얹는다.

## 1. 트랜잭션 단계 이벤트

### 핵심 타입

```
   @TransactionalEventListener(phase = AFTER_COMMIT)   ← @EventListener 메타애너테이션
            │ (TransactionalEventListenerFactory 가 어댑터 생성)
            ▼
   TransactionalApplicationListenerMethodAdapter  (= ApplicationListener)
            │ onApplicationEvent(event)
            ▼
   TransactionalApplicationListenerSynchronization.register(...)
            │   현재 트랜잭션 동기화에 콜백 등록
            ├─ 명령형: PlatformSynchronization  → TransactionSynchronization
            └─ 리액티브: ReactiveSynchronization → reactive TransactionSynchronization
                         ▼
            TransactionPhase 에 맞춰 beforeCommit/afterCompletion 에서 리스너 호출
```

### TransactionPhase — 4단계

`event/TransactionPhase.java`:

- `BEFORE_COMMIT` — 커밋 직전(`TransactionSynchronization.beforeCommit`).
- `AFTER_COMMIT`(기본) — 커밋 성공 후. 단 `afterCommit()`이 아니라 `afterCompletion(STATUS_COMMITTED)` 시퀀스에서 실행된다.
- `AFTER_ROLLBACK` — 롤백 후.
- `AFTER_COMPLETION` — 커밋/롤백 무관 완료 후.

### 동작 흐름

`@TransactionalEventListener`는 `@EventListener`를 메타애너테이션으로 가져, 일반 이벤트 리스너처럼 등록되되 어댑터가 다르다. `TransactionalApplicationListenerMethodAdapter.onApplicationEvent()`는 리스너를 **즉시 실행하지 않고**, 현재 트랜잭션 동기화에 콜백으로 등록만 한다.

```java
public void onApplicationEvent(ApplicationEvent event) {
    if (TransactionalApplicationListenerSynchronization.register(event, this, this.callbacks)) {
        // 트랜잭션 동기화에 등록됨 → 나중에 단계에 맞춰 실행
    }
    // 등록 실패(활성 트랜잭션 없음) → fallbackExecution 설정에 따라 무시 또는 즉시 실행
}
```

`register()`가 명령형/리액티브를 모두 다룬다.

```java
public static boolean register(E event, listener, callbacks) {
    if (TransactionSynchronizationManager.isSynchronizationActive() &&
        TransactionSynchronizationManager.isActualTransactionActive()) {
        TransactionSynchronizationManager.registerSynchronization(
                new PlatformSynchronization<>(event, listener, callbacks));   // 명령형
        return true;
    }
    else if (event.getSource() instanceof TransactionContext txContext) {       // 리액티브
        var rtsm = new reactive.TransactionSynchronizationManager(txContext);
        if (rtsm.isSynchronizationActive() && rtsm.isActualTransactionActive()) {
            rtsm.registerSynchronization(new ReactiveSynchronization<>(...));
            return true;
        }
    }
    return false;   // 활성 트랜잭션 없음
}
```

등록된 `PlatformSynchronization`은 2장의 `TransactionSynchronization`을 구현해, 콜백 시점에 자기 `TransactionPhase`와 완료 상태를 비교해 일치할 때만 리스너를 실행한다.

```java
public void afterCompletion(int status) {
    TransactionPhase phase = getTransactionPhase();
    if (phase == AFTER_COMMIT && status == STATUS_COMMITTED) processEventWithCallbacks();
    else if (phase == AFTER_ROLLBACK && status == STATUS_ROLLED_BACK) processEventWithCallbacks();
    else if (phase == AFTER_COMPLETION) processEventWithCallbacks();
}
```

리액티브 버전은 같은 분기를 `Mono.fromRunnable`로 감싼다. 즉 **리액티브 이벤트도 트랜잭션 단계에 연동**되는데, 이때 트랜잭션 컨텍스트가 이벤트 객체의 `source`로 전달돼야 한다(5장의 `TransactionContext`). 그 도우미가 `reactive/TransactionalEventPublisher`다.

> 주의: `AFTER_COMMIT`/`AFTER_ROLLBACK`/`AFTER_COMPLETION` 단계에서 데이터 접근을 하면, 트랜잭션은 이미 끝났지만 자원이 아직 살아 있어 "커밋되지 않는" 작업이 된다. 새 트랜잭션이 필요하면 `PROPAGATION_REQUIRES_NEW`를 써야 한다(애너테이션·`TransactionSynchronization` JavaDoc이 거듭 경고).

## 2. DAO 예외 변환

### DataAccessException 계층

`dao` 패키지는 트랜잭션 추상화와 짝을 이루는 **데이터 접근 예외 추상화**다. 루트 `DataAccessException`은 `NestedRuntimeException`(spring-core)을 상속한 추상 런타임 예외다.

```
DataAccessException (추상, RuntimeException)
 ├── NonTransientDataAccessException        ── 재시도해도 실패 (원인 제거 전까지)
 │    ├── DataIntegrityViolationException        제약 위반
 │    │    └── DuplicateKeyException
 │    ├── DataRetrievalFailureException
 │    │    └── (IncorrectResultSize/EmptyResultDataAccess)Exception
 │    ├── PermissionDeniedDataAccessException
 │    └── InvalidDataAccessApiUsageException / ...ResourceUsageException
 ├── TransientDataAccessException           ── 재시도하면 성공할 수도
 │    ├── ConcurrencyFailureException
 │    │    ├── OptimisticLockingFailureException
 │    │    ├── PessimisticLockingFailureException
 │    │    │    ├── CannotAcquireLockException
 │    │    │    └── DeadlockLoserDataAccessException
 │    │    └── CannotSerializeTransactionException
 │    └── QueryTimeoutException
 └── RecoverableDataAccessException         ── 복구 동작 후 재시도 가능
```

분류 축이 명확하다 — **Transient**(일시적, 재시도 가능)인지 **NonTransient**(영구적)인지, 그리고 의미별(무결성·동시성·조회). 애플리케이션은 `DuplicateKeyException`을 잡되, 그 밑에 JDBC가 있는지 JPA가 있는지 모른다.

### PersistenceExceptionTranslator — 변환 전략

벤더 예외를 위 계층으로 옮기는 전략 인터페이스. 함수형이다.

```java
@FunctionalInterface
public interface PersistenceExceptionTranslator {
    @Nullable DataAccessException translateExceptionIfPossible(RuntimeException ex);
}
```

**못 알아보는 예외는 `null`을 반환**하는 게 계약이다(다른 프레임워크 예외나 사용자 코드 예외를 건드리지 않기 위해). Spring의 자원 팩토리들 — JPA `LocalContainerEntityManagerFactoryBean`, Hibernate `SessionFactory` 등 — 이 인터페이스를 기본 구현한다. 여러 변환기를 묶는 `ChainedPersistenceExceptionTranslator`는 첫 번째로 성공한 변환을 채택한다.

### 자동 적용: @Repository + 후처리기

변환을 자동으로 끼우는 장치가 `PersistenceExceptionTranslationPostProcessor`다. **`@Repository`가 붙은 빈**을 찾아 `PersistenceExceptionTranslationAdvisor`를 프록시로 덧씌운다.

```
@Repository 빈
   │ PersistenceExceptionTranslationPostProcessor 가 프록시 생성
   ▼
PersistenceExceptionTranslationAdvisor
   └ Advice: PersistenceExceptionTranslationInterceptor
```

인터셉터의 핵심:

```java
public Object invoke(MethodInvocation mi) throws Throwable {
    try {
        return mi.proceed();
    } catch (RuntimeException ex) {
        // 메서드 throws 절에 선언된 예외면 그대로 던짐(번역 안 함, alwaysTranslate=false 기본)
        if (!this.alwaysTranslate && ReflectionUtils.declaresException(mi.getMethod(), ex.getClass())) {
            throw ex;
        }
        PersistenceExceptionTranslator translator = ...;   // BeanFactory에서 자동 탐지(체이닝)
        throw DataAccessUtils.translateIfNecessary(ex, translator);
    }
}
```

즉 `@Repository` 메서드가 던진 벤더 `RuntimeException`을 가로채 `DataAccessException`으로 바꿔 던진다. 번역 결과가 `null`(못 알아봄)이면 원래 예외를 그대로 둔다. `dao/support`의 `DaoSupport`/`DataAccessUtils`는 DAO 작성을 돕는 보조 클래스다.

## 3. JTA 연동

### JtaTransactionManager

`jta/JtaTransactionManager.java`는 2장 `AbstractPlatformTransactionManager`를 상속한 **이 모듈 유일의 완성형 PlatformTransactionManager 구현**(나머지는 spring-jdbc/orm에 있음)이다. 자바 표준 JTA(`jakarta.transaction.UserTransaction`/`TransactionManager`)에 위임한다.

```
AbstractPlatformTransactionManager (2장 골격)
        ▲
JtaTransactionManager
   doBegin   → UserTransaction.begin()
   doCommit  → UserTransaction.commit()
   doRollback→ UserTransaction.rollback()
   doSuspend/doResume → TransactionManager.suspend()/resume()  (확장 핸들 필요)
```

용도와 특징:

- **분산 트랜잭션** — 여러 자원(여러 DataSource, JMS 등)에 걸친 2PC. 단일 자원이면 `DataSourceTransactionManager`로 충분하다.
- **표준 전파(REQUIRED/SUPPORTS/MANDATORY/NEVER)** 는 `UserTransaction`만으로 동작 — Jakarta EE 표준 JNDI 이름(`java:comp/UserTransaction`)으로 자동 탐지.
- **중단 전파(REQUIRES_NEW/NOT_SUPPORTED)** 는 JTA `TransactionManager` 핸들이 추가로 필요 — `autodetectTransactionManager`(기본 on)가 일반적 위치를 자동 탐지.
- **per-transaction 격리 수준은 미지원**(순수 JTA의 한계). 벤더별 확장을 위해 `doJtaBegin`을 오버라이드한다. `WebLogicJtaTransactionManager`가 그 예.
- **기존 JTA 트랜잭션 합류** 시 Spring 동기화를 `TransactionSynchronizationRegistry`나 JTA `TransactionManager`에 등록한다(`SpringJtaSynchronizationAdapter`, `JtaAfterCompletionSynchronization`).

`TransactionFactory`/`SimpleTransactionFactory`는 JTA 트랜잭션을 프로그래밍적으로 만드는 보조 추상화이고, `ManagedTransactionAdapter`/`UserTransactionAdapter`는 JTA 인터페이스 간 어댑터다.

## 핵심 메서드 정리

- **`TransactionalApplicationListenerMethodAdapter.onApplicationEvent()`** — 즉시 실행 대신 트랜잭션 동기화에 콜백 등록.
- **`TransactionalApplicationListenerSynchronization.register()`** — 명령형/리액티브 트랜잭션을 감지해 적절한 동기화 등록(없으면 false).
- **`PersistenceExceptionTranslator.translateExceptionIfPossible()`** — 벤더 예외 → `DataAccessException`, 모르면 `null`.
- **`PersistenceExceptionTranslationInterceptor.invoke()`** — `@Repository` 메서드 예외를 가로채 번역.
- **`JtaTransactionManager`의 `doBegin/doCommit/doRollback`** — JTA `UserTransaction`에 위임.

## 설계 포인트 / 확장점

- **이벤트 ↔ 동기화 재사용** — 트랜잭션 단계 이벤트는 새 메커니즘이 아니라 2장 `TransactionSynchronization` 콜백 위에 얹은 얇은 어댑터다. 명령형/리액티브 모두 같은 단계 의미를 공유.
- **예외 추상화의 가치** — `DataAccessException` 계층은 "기술 누수 차단". DAO가 벤더 예외를 던져도 서비스 계층은 Spring 예외만 본다. `@Repository` + 후처리기로 무설정에 가깝게 활성화.
- **전략 일관성** — `PersistenceExceptionTranslator`도 전략 패턴. 체이닝으로 여러 기술을 조합.
- **JTA는 골격의 한 구현일 뿐** — `JtaTransactionManager`가 2장 템플릿 메서드만 채우는 것을 보면, 추상화의 위력이 드러난다. 애플리케이션 코드는 단일 DataSource든 분산 JTA든 `@Transactional` 한 줄로 동일하게 동작한다.

## 정리

이 장의 셋은 트랜잭션 코어를 둘러싼 인프라다. 트랜잭션 단계 이벤트는 2장 동기화 콜백을 재사용해 "커밋 후 실행"을 보장하고, DAO 예외 변환은 벤더 예외를 기술 중립 `DataAccessException` 계층으로 옮겨 `@Repository`에 자동 적용하며, `JtaTransactionManager`는 2장 골격에 JTA 백엔드를 끼워 분산 트랜잭션을 같은 추상화로 노출한다. 여섯 장을 관통하는 한 문장: **Spring은 자원·기술의 차이를 추상화 뒤로 감추고, 애플리케이션에는 정의·전략·상태와 `@Transactional`이라는 공통 언어만 남긴다.**
