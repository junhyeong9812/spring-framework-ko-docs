# 04 — 트랜잭션과 SQL 테스트

## 무엇을 / 왜

DB를 건드리는 통합 테스트의 골칫거리는 **격리**다. 테스트 A가 행을 insert하면 테스트 B가 그것을 본다. 직접 정리(cleanup)를 짜는 건 지루하고 빠뜨리기 쉽다. STCF의 해법은 "테스트를 트랜잭션으로 감싸고 끝나면 **롤백**한다"이다. 각 테스트는 깨끗한 상태에서 시작해 자기 변경을 DB에 남기지 않는다.

여기에 더해, 테스트 전후로 스키마/픽스처 SQL을 자동 실행하는 `@Sql`, 트랜잭션을 코드로 제어하는 `TestTransaction`, 트랜잭션 밖에서 set-up/tear-down을 돌리는 `@BeforeTransaction`/`@AfterTransaction`이 한 묶음으로 제공된다. 이 장은 그 메커니즘을 본다.

소스: `spring-test/src/main/java/org/springframework/test/context/transaction/`, `.../jdbc/`

## 핵심 타입

```
   @Transactional (테스트 클래스/메서드)        @Sql (클래스/메서드)
        │                                          │
        ▼                                          ▼
┌──────────────────────────────────┐   ┌──────────────────────────────────┐
│ TransactionalTestExecutionListener│   │ SqlScriptsTestExecutionListener   │
│  order = 4000                     │   │  order = 5000 (트랜잭션보다 안쪽)  │
│  beforeTestMethod → 트랜잭션 시작  │   │  스크립트를 트랜잭션 안/밖에서 실행 │
│  afterTestMethod  → 롤백/커밋      │   └──────────────────────────────────┘
└──────────────┬───────────────────┘
               │ 보관
               ▼
┌──────────────────────────────┐     ┌──────────────────────────────┐
│ TransactionContext            │     │ TransactionContextHolder      │
│  - PlatformTransactionManager │◀────│  ThreadLocal<TransactionCtx>  │
│  - TransactionStatus          │     └──────────────────────────────┘
│  - rollback 여부              │            ▲
└──────────────────────────────┘            │ 조회
                                     ┌──────────────────────────────┐
                                     │ TestTransaction (정적 API)    │
                                     │  flagForCommit/Rollback/end/  │
                                     │  start                        │
                                     └──────────────────────────────┘
```

| 타입 | 역할 |
|------|------|
| `TransactionalTestExecutionListener` | `@Transactional` 테스트를 트랜잭션으로 감싸고 기본 롤백한다. order 4000으로 SQL 리스너(5000)를 *감싼다*. |
| `TransactionContext` | 한 테스트의 트랜잭션 상태(매니저, `TransactionStatus`, 롤백 플래그)를 캡슐화. |
| `TransactionContextHolder` | 현재 스레드의 `TransactionContext`를 담는 `ThreadLocal`. `TestTransaction`이 이걸 통해 트랜잭션을 조작. |
| `TestTransaction` | 테스트 안에서 트랜잭션을 *코드로* commit/rollback/start/end 하는 정적 API. |
| `SqlScriptsTestExecutionListener` | `@Sql` 스크립트를 적절한 단계/트랜잭션에서 실행한다. |

## 동작 흐름 1 — 트랜잭션 시작과 롤백

`@Transactional`이 (클래스 또는 메서드에) 있으면 `TransactionalTestExecutionListener`가 생명주기에 끼어든다.

```
beforeTestMethod(testContext)
   │ 기존 트랜잭션이 남아있으면 예외 (중첩 금지)
   ├─ attributeSource.getTransactionAttribute(method, class)
   │     → @Transactional 없으면 tm = null → 트랜잭션 없이 진행
   │     → propagation 이 NOT_SUPPORTED/NEVER 면 return (트랜잭션 안 엶)
   ├─ tm = getTransactionManager(testContext, qualifier)
   │     → PlatformTransactionManager 빈을 찾음 (여러 개면 qualifier 로)
   ├─ txContext = new TransactionContext(tc, tm, attr, isRollback(tc))
   ├─ runBeforeTransactionMethods()   ← @BeforeTransaction (트랜잭션 밖)
   ├─ txContext.startTransaction()    ← 실제 begin
   └─ TransactionContextHolder.set(txContext)
        │
   [테스트 메서드가 DB 작업 수행]
        │
afterTestMethod(testContext)
   ├─ txContext = TransactionContextHolder.removeCurrentTransactionContext()
   ├─ 트랜잭션이 아직 살아있으면 txContext.endTransaction()
   │       → 롤백 플래그면 rollback(), 아니면 commit()
   └─ finally: runAfterTransactionMethods()  ← @AfterTransaction (트랜잭션 밖)
```

**기본은 롤백**이다. `@Commit`(또는 `@Rollback(false)`)을 메서드/클래스에 붙이면 커밋으로 바뀐다. `isRollback(testContext)`가 `@Rollback`/`@Commit`을 해석해 `TransactionContext`의 롤백 플래그를 정한다.

`@BeforeTransaction`/`@AfterTransaction` 메서드는 **트랜잭션 경계 밖**에서 돈다. 트랜잭션 시작 전에 임베디드 DB를 초기화하거나, 롤백 후 실제로 데이터가 사라졌는지 *별도 트랜잭션에서* 확인하는 용도다. `@AfterTransaction`은 트랜잭션 종료가 실패해도 `finally`에서 보장 실행된다.

## 동작 흐름 2 — 트랜잭션 관리자 탐색과 위임 속성

여러 `PlatformTransactionManager`가 있을 수 있으므로 탐색 알고리즘이 중요하다. `TestContextTransactionUtils.retrieveTransactionManager`가 다음 순서로 찾는다.

```
1) @Transactional 의 qualifier/transactionManager 가 지정됐으면 그 이름의 빈
2) TransactionManagementConfigurer 가 구현돼 있으면 그것이 지정한 매니저
3) 타입으로 단일 PlatformTransactionManager 빈
4) 이름 "transactionManager" 인 빈
```

또 `createDelegatingTransactionAttribute`로 트랜잭션 속성을 감싸 트랜잭션 이름을 "테스트 클래스.메서드"로 표시한다 — 로그/모니터링에서 어떤 테스트의 트랜잭션인지 보이게 하기 위함이다.

## 동작 흐름 3 — `@Sql` 스크립트 실행

`SqlScriptsTestExecutionListener`(order 5000)는 트랜잭션 리스너 *안쪽*에 있으므로, 기본적으로 테스트와 **같은 트랜잭션 안에서** 스크립트를 실행한다(따라서 스크립트 변경도 롤백된다).

```
@Sql(scripts = "schema.sql", executionPhase = BEFORE_TEST_METHOD)   ← 기본
@Sql(scripts = "cleanup.sql", executionPhase = AFTER_TEST_METHOD)

beforeTestMethod → BEFORE_TEST_METHOD 단계 스크립트 실행
afterTestMethod  → AFTER_TEST_METHOD  단계 스크립트 실행

@SqlConfig 로 세부 제어:
   transactionMode = INFERRED(기본)/ISOLATED  ← ISOLATED 면 별도 트랜잭션에서 실행
   dataSource / transactionManager 빈 이름
   errorMode, encoding, separator, commentPrefix ...
```

`@SqlMergeMode`로 클래스 레벨 `@Sql`과 메서드 레벨 `@Sql`을 병합(`MERGE`)할지 덮어쓸지(`OVERRIDE`, 기본) 정한다. 실제 스크립트 실행은 `spring-jdbc`의 `ResourceDatabasePopulator`에 위임한다. `@Sql`은 클래스에 여러 번 붙일 수 있고(`@SqlGroup`), 메서드뿐 아니라 `BEFORE_TEST_CLASS`/`AFTER_TEST_CLASS` 단계도 지원한다.

## 동작 흐름 4 — 프로그래밍 방식 제어 (`TestTransaction`)

선언적 롤백만으로 부족할 때 — 예를 들어 "데이터를 커밋한 뒤 새 트랜잭션에서 조회되는지" 검증 — `TestTransaction`을 쓴다.

```java
// 테스트 메서드 안 (이미 트랜잭션이 열려 있음)
jdbc.update("insert ...");
TestTransaction.flagForCommit();   // 이번 트랜잭션은 커밋
TestTransaction.end();             // 트랜잭션 종료(커밋 실행)

TestTransaction.start();           // 새 트랜잭션 시작
assertRowExists(...);              // 커밋된 데이터가 보임
// 메서드 끝 → 이 트랜잭션은 기본 롤백
```

`TestTransaction`의 정적 메서드는 `TransactionContextHolder`에서 현재 `TransactionContext`를 꺼내 `startTransaction`/`endTransaction`을 직접 호출한다. 즉 선언적 리스너와 같은 상태를 공유한다.

## 핵심 메서드

- **`TransactionalTestExecutionListener.beforeTestMethod`**: 트랜잭션 속성을 해석하고, `NOT_SUPPORTED`/`NEVER` propagation은 트랜잭션 없이 통과시킨다. 그 외에는 `@BeforeTransaction` 실행 → `startTransaction` → `ThreadLocal` 저장 순서를 지킨다. 기존 트랜잭션이 남아 있으면 즉시 예외(중첩 방지).
- **`attributeSource`(익명 `AnnotationTransactionAttributeSource`)**: `@Transactional`을 상속 계층뿐 아니라 *바깥 클래스(enclosing class) 계층*에서도 찾는다. `@Nested` 테스트가 바깥 클래스의 `@Transactional`을 물려받게 하는 장치.
- **`runBeforeTransactionMethods` / `runAfterTransactionMethods`**: 전자는 fail-fast(하나 실패 시 트랜잭션 미시작), 후자는 모든 메서드에 기회를 주고 첫 예외를 마지막에 던진다 — 1장에서 본 before/after 비대칭 정책과 동일한 철학.
- **`SqlScriptsTestExecutionListener`의 단계 처리**: `executionPhase`에 따라 `beforeTestMethod`/`afterTestMethod`에서 스크립트를 실행하고, `@SqlConfig.transactionMode`로 테스트 트랜잭션에 참여할지(`INFERRED`) 격리할지(`ISOLATED`) 결정한다.

## 설계 포인트 / 확장점

- **리스너 순서가 곧 트랜잭션 경계**: 트랜잭션(4000) → SQL(5000) 순서 덕에 SQL은 트랜잭션 안에서 돌고 같이 롤백된다. 커스텀 리스너를 이 사이/바깥에 끼워 트랜잭션 안/밖 동작을 선택할 수 있다.
- **`TestTransaction`으로 탈출구**: 선언적 롤백은 편하지만, 다중 트랜잭션 시나리오는 프로그래밍 방식이 필요하다. 둘은 같은 `TransactionContextHolder`를 공유해 자연스럽게 섞인다.
- **상속 베이스 클래스**: `AbstractTransactionalJUnit4SpringContextTests`/`AbstractTransactionalTestNGSpringContextTests`는 트랜잭션 + `JdbcTemplate` 헬퍼(`countRowsInTable` 등)를 미리 묶어 둔 편의 클래스다.
- **트랜잭션 관리자 다중성 대응**: qualifier·`TransactionManagementConfigurer`·타입·이름의 4단계 탐색으로 복수 매니저 환경을 처리한다.

## 정리

트랜잭션 테스트의 핵심은 "before에서 열고, after에서 기본 롤백한다"는 단순한 규칙이다. `TransactionalTestExecutionListener`가 이를 구현하고, `TransactionContext`/`TransactionContextHolder`가 상태를 들고, `TestTransaction`이 코드 제어 탈출구를 연다. `@Sql`은 트랜잭션보다 안쪽 리스너로 동작해 스크립트까지 함께 롤백되며, `@SqlConfig`/`@SqlMergeMode`로 격리·병합을 조정한다. `@BeforeTransaction`/`@AfterTransaction`은 트랜잭션 경계 *밖* 작업을 위한 훅이다. 다음 장에서는 컨텍스트의 빈 자체를 테스트용으로 갈아끼우는 Bean Override와 이벤트 기록을 본다.
