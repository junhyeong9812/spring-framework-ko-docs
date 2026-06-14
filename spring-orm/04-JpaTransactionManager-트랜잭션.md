# 04. JpaTransactionManager와 트랜잭션

## 무엇을 / 왜

`@Transactional`이 JPA 메서드에 붙으면, 누군가 `EntityTransaction.begin()/commit()/rollback()`을 대신 호출하고, 같은 트랜잭션 안의 모든 JPA 호출이 동일한 `EntityManager`를 쓰도록 보장해야 한다. 또한 같은 트랜잭션에서 순수 JDBC 코드(`JdbcTemplate`)를 섞어 써도 같은 Connection을 공유해야 한다. 이 일을 하는 것이 `JpaTransactionManager`다.

이 챕터는 `JpaTransactionManager`가 `spring-tx`의 `AbstractPlatformTransactionManager` 골격에 어떻게 JPA 의미론을 채워 넣는지, 그리고 `JpaDialect`가 표준 JPA의 한계를 어떻게 메우는지 다룬다.

## 핵심 타입

```
 spring-tx                            spring-orm
 ┌────────────────────────────┐
 │ AbstractPlatformTransaction│
 │ Manager                    │  doGetTransaction / isExistingTransaction
 │ (템플릿: getTransaction,   │  doBegin / doCommit / doRollback
 │  commit, rollback 골격)    │  doSuspend / doResume / doCleanup...
 └─────────────┬──────────────┘  ← 추상 훅을 하위가 구현
               │ extends
 ┌─────────────▼───────────────────────────────────────┐
 │ JpaTransactionManager                                │
 │  implements ResourceTransactionManager, BeanFactory- │
 │             Aware, InitializingBean                  │
 │  - entityManagerFactory, dataSource, jpaDialect      │
 │  - 내부 클래스 JpaTransactionObject                  │
 │      extends JdbcTransactionObjectSupport            │
 │      (EntityManagerHolder + ConnectionHolder 보유)   │
 └──────────────┬───────────────────────────────────────┘
                │ 위임
        ┌───────▼────────┐         ┌──────────────────────┐
        │ JpaDialect     │────────▶│ DefaultJpaDialect     │
        │ (SPI 인터페이스)│ 기본구현 │ 표준 JPA만 사용        │
        │ beginTransaction│         │ (격리수준 미지원,      │
        │ getJdbcConnection│        │  flush mode만 제어)   │
        │ prepare/cleanup │         └──────────────────────┘
        └─────────────────┘                  ▲ extends
                                    ┌──────────────────────┐
                                    │ HibernateJpaDialect   │ (05장)
                                    │ JDBC Connection 노출, │
                                    │ 격리수준/savepoint 지원│
                                    └──────────────────────┘
```

`JpaTransactionManager`는 `ResourceTransactionManager`를 구현하므로 `getResourceFactory()`가 EMF를 반환한다 — 트랜잭션 동기화 시스템이 "이 매니저가 다루는 자원"을 EMF로 식별한다.

## 동작 흐름 1 — 트랜잭션 시작 (doBegin)

`doBegin()`(소스 386행)이 가장 밀도 높은 메서드다.

```
 doBegin(txObject, definition)
   │
   ├─ 0. 사전 점검: 외부에서 JDBC Connection이 미리 묶여 있으면 예외
   │       (DataSourceTransactionManager와 충돌 방지)
   │
   ├─ 1. EntityManager 확보
   │     기존 holder 없거나 이미 동기화됨 → 새 EM 생성
   │       createEntityManagerForTransaction()
   │         emf가 EntityManagerFactoryInfo면 createNativeEntityManager(props)
   │         entityManagerInitializer 콜백 적용
   │       → new EntityManagerHolder(em), newHolder=true
   │
   ├─ 2. JpaDialect.beginTransaction(em, jpaTxDefinition)
   │       (타임아웃/격리수준/read-only 적용, EntityTransaction.begin)
   │       반환 transactionData를 txObject에 저장
   │       (SavepointManager 구현이면 savepoint 능력 등록)
   │
   ├─ 3. 타임아웃 등록 (holder.setTimeoutInSeconds)
   │
   ├─ 4. DataSource 설정돼 있으면 JDBC Connection 노출
   │       conHandle = jpaDialect.getJdbcConnection(em, readOnly)
   │       → ConnectionHolder로 감싸 bindResource(dataSource, conHolder)
   │       (이제 같은 트랜잭션의 JdbcTemplate이 같은 Connection 사용)
   │
   └─ 5. newHolder면 bindResource(emf, holder)
         holder.setSynchronizedWithTransaction(true)

   예외 시 → closeEntityManagerAfterFailedBegin() 로 롤백+close
```

4단계가 **"JPA 트랜잭션을 JDBC 트랜잭션으로 노출"**하는 부분이다. `JpaDialect.getJdbcConnection()`이 EM 내부의 실제 JDBC Connection을 꺼내 `ConnectionHolder`로 감싸 DataSource 키로 바인딩한다. 그러면 같은 트랜잭션 안에서 `DataSourceUtils.getConnection(dataSource)`를 호출하는 순수 JDBC 코드가 JPA와 동일한 Connection·트랜잭션을 공유한다. 단 이 기능은 벤더 `JpaDialect`(예: `HibernateJpaDialect`)가 있어야 동작한다 — `DefaultJpaDialect.getJdbcConnection()`은 `null`을 반환한다.

`afterPropertiesSet()`(소스 333행)에서 EMF가 `EntityManagerFactoryInfo`면 DataSource와 JpaDialect를 **자동 감지**하므로, 보통 `setDataSource`/`setJpaDialect`를 명시할 필요가 없다.

## 동작 흐름 2 — 커밋과 롤백

```
 doCommit(status)                          doRollback(status)
   │                                          │
   ├─ EntityTransaction tx = em.getTransaction()
   ├─ tx.commit()                            ├─ if tx.isActive(): tx.rollback()
   │                                          │
   ├─ RollbackException catch:               ├─ PersistenceException catch:
   │    cause를 JpaDialect로 변환             │    JpaDialect로 변환 시도
   │    → DataAccessException 또는           │    → 안 되면 TransactionSystemException
   │       TransactionSystemException         │
   └─ 그 외 RuntimeException(주로 flush 실패): └─ finally:
        translateIfNecessary로 변환                pre-bound holder면 em.clear()
                                                    (대기 중 insert/update/delete 제거)
```

`doCommit`의 핵심은 **commit이 곧 flush**라는 점이다. 영속성 컨텍스트의 변경이 이 시점에 DB로 내려가므로, 여기서 발생하는 대부분의 예외는 "flush 실패"이며 `DataAccessUtils.translateIfNecessary(ex, jpaDialect)`로 Spring 예외로 바뀐다(소스 564행).

`shouldCommitOnGlobalRollbackOnly()`가 `true`(소스 539행)인 이유: JPA는 rollback-only로 표시된 트랜잭션에서 `commit()`을 호출하면 스스로 롤백을 수행하므로, Spring이 굳이 commit을 막을 필요가 없다.

`doRollback`의 finally에서 **pre-bound holder만 `clear()`**하는 것도 중요하다. OSIV처럼 트랜잭션 밖에서 미리 바인딩된 EM은 롤백 후에도 계속 살아 있으므로, 대기 중인 변경을 비워 일관성을 유지해야 한다. 새로 만든 holder는 어차피 닫히므로 clear 불필요.

## 동작 흐름 3 — 중첩/중단 (Savepoint, Suspend/Resume)

```
 [Nested - REQUIRES 안의 NESTED]
   nestedTransactionAllowed=true 이고
   JpaDialect가 SavepointManager 반환했을 때만 가능
   → JpaTransactionObject.createSavepoint() → JDBC Savepoint 생성
   ※ 주의: savepoint는 JDBC Connection에만 적용. JPA 영속성 컨텍스트는
     중첩 의미론을 갖지 않음 (캐시된 엔티티는 롤백되지 않음)

 [Suspend - REQUIRES_NEW 등]
   doSuspend: EMF/DataSource에서 Holder들을 unbindResource
              → SuspendedResourcesHolder로 보관
   doResume:  보관된 Holder들을 다시 bindResource
```

`doSuspend`/`doResume`(소스 510~533행)은 현재 트랜잭션의 EM·Connection 홀더를 스레드에서 떼어 보관했다가, 새 트랜잭션이 끝나면 복원한다. 이로써 `REQUIRES_NEW`가 독립된 EM/트랜잭션으로 동작한다.

## 동작 흐름 4 — 정리 (doCleanupAfterCompletion)

```
 doCleanupAfterCompletion(txObject)
   ├─ newHolder면 unbindResourceIfPossible(emf)
   ├─ holder.clear()
   ├─ DataSource Connection 노출했으면
   │     unbindResource(dataSource)
   │     jpaDialect.releaseJdbcConnection(conHandle, em)
   ├─ jpaDialect.cleanupTransaction(transactionData)
   │     (flush mode 등 begin 때 바꾼 것 원복)
   └─ newHolder면 holder.closeAll()  ← EM close
      pre-bound면 close 안 함 (OSIV가 나중에 닫음)
```

## JpaDialect — 표준 JPA의 한계를 메우는 SPI

`JpaDialect`(인터페이스, 소스 51행)는 "표준 JPA 3.0이 제공하지 않는 것"을 캡슐화한다.

| 메서드 | 메우는 한계 |
|--------|-------------|
| `beginTransaction(em, def)` | 표준 `EntityTransaction.begin()`엔 격리수준/타임아웃 인자가 없다 |
| `getJdbcConnection(em, ro)` | JPA엔 내부 JDBC Connection을 꺼내는 표준 API가 없다 |
| `releaseJdbcConnection()` | 꺼낸 Connection 반납 |
| `prepareTransaction()` | JTA/조인 트랜잭션에서 read-only/이름 적용 |
| `cleanupTransaction()` | begin 때 바꾼 flush mode 등 원복 |
| `translateExceptionIfPossible()` | 벤더 예외 → DataAccessException (PersistenceExceptionTranslator 상속) |

`DefaultJpaDialect`(소스 49행)는 표준 JPA만 쓰는 보수적 기본값이다. `beginTransaction()`은 타임아웃만 적용하고, **격리수준이 default가 아니면 `InvalidIsolationLevelException`을 던진다**(소스 86행) — 표준 JPA로는 per-transaction 격리수준을 지정할 수 없기 때문이다. read-only 시엔 flush mode를 조정하고(JPA 4.0이면 `FlushModeType.EXPLICIT`, 소스 41행), `getJdbcConnection()`은 `null`을 반환한다. 격리수준·JDBC 노출이 필요하면 `HibernateJpaDialect`를 써야 한다(05장).

## 핵심 메서드 정리

| 메서드 | 하는 일 |
|--------|---------|
| `doGetTransaction()` | `JpaTransactionObject` 생성, 스레드의 기존 EM/Connection 홀더 탐색 |
| `doBegin()` | EM 생성 → dialect.beginTransaction → JDBC 노출 → 스레드 바인딩 |
| `doCommit()` / `doRollback()` | EntityTransaction commit/rollback + 예외 변환 |
| `createEntityManagerForTransaction()` | 트랜잭션용 EM 생성 (확장점) |
| `getResourceFactory()` | EMF 반환 (자원 식별자) |

## 설계 포인트 / 확장점

- **템플릿 메서드 패턴**: 트랜잭션 전파/롤백 규칙/동기화는 `AbstractPlatformTransactionManager`가, JPA 고유 동작만 `do*` 훅으로 채운다. 그래서 `@Transactional`의 propagation/isolation/rollbackFor 의미론이 모든 매니저에서 일관된다.
- **`JdbcTransactionObjectSupport` 상속**: `JpaTransactionObject`가 JDBC용 베이스를 상속해 ConnectionHolder·savepoint 기능을 공짜로 얻는다. JPA+JDBC 혼용의 기반.
- **전략 주입**: `setJpaDialect()`, `setEntityManagerInitializer()`(트랜잭션마다 EM 커스터마이즈), `setPersistenceUnitName()`(EMF를 이름으로 늦게 해결)로 확장.

## 정리

`JpaTransactionManager`는 spring-tx 골격의 `do*` 훅을 JPA `EntityTransaction` 제어로 채운 구현이다. 핵심 가치는 (1) `@Transactional`로 EM 트랜잭션을 선언적으로 제어하고, (2) `JpaDialect.getJdbcConnection()`을 통해 같은 트랜잭션에서 JPA와 순수 JDBC를 한 Connection으로 묶는 것이다. 표준 JPA가 못 하는 격리수준·JDBC 노출·savepoint는 `JpaDialect` SPI로 위임되며, 벤더 구현(Hibernate)이 이를 채운다.
