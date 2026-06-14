# 05 — datasource: 커넥션과 트랜잭션 연동

## 무엇을 / 왜

모든 템플릿은 결국 `Connection`이 있어야 SQL을 실행한다. 그런데 `dataSource.getConnection()`을 직접 호출하면 진행 중인 트랜잭션이 보이지 않아 매번 새 커넥션을 잡고, 트랜잭션 경계와 무관하게 커밋/롤백이 어긋난다. `org.springframework.jdbc.datasource` 패키지는 **"현재 스레드에 트랜잭션 커넥션이 바인딩돼 있으면 그것을 재사용한다"**는 규칙을 한 곳(`DataSourceUtils`)에 모으고, 그 커넥션을 스레드에 바인딩하는 트랜잭션 매니저(`DataSourceTransactionManager`)를 제공한다.

이 챕터의 핵심 통찰: `JdbcTemplate`이 `dataSource.getConnection()` 대신 `DataSourceUtils.getConnection(dataSource)`을 쓰기 때문에, 선언적 트랜잭션(`@Transactional`)이 자동으로 동작한다. 둘은 같은 스레드 바인딩 자원을 공유한다.

## 핵심 타입

```
┌─────────────────────────── DataSourceUtils (정적 헬퍼) ──────────────────────────┐
│  getConnection(ds)      현재 트랜잭션 커넥션 재사용, 없으면 새로 fetch + 바인딩    │
│  releaseConnection(con) 트랜잭션 소유가 아니면 실제 close, 맞으면 그대로 둠        │
│  applyTimeout(stmt,...) 트랜잭션 남은 시간을 쿼리 타임아웃으로 적용               │
│  isConnectionTransactional(con, ds)                                              │
└──────────────────────────────────────────────────────────────────────────────────┘
            ▲ 사용                                  │ 협력
            │                                        ▼
   JdbcTemplate 등 데이터 액세스          TransactionSynchronizationManager (spring-tx)
                                          스레드↔ConnectionHolder 바인딩 보관소

┌──────────────── DataSourceTransactionManager (AbstractPlatformTransactionManager) ─┐
│  doBegin   : 커넥션 fetch → autoCommit off → ConnectionHolder를 스레드에 바인딩    │
│  doCommit  : 바인딩된 커넥션에 commit()                                            │
│  doRollback: 바인딩된 커넥션에 rollback()                                          │
│  doCleanupAfterCompletion: 언바인딩 → autoCommit 복원 → releaseConnection         │
│  setNestedTransactionAllowed(true) ← Savepoint 기반 중첩 트랜잭션                 │
└────────────────────────────────────────────────────────────────────────────────────┘
```

### DataSource 구현 지도

`datasource` 패키지는 운영용 풀(HikariCP 등)이 아니라, 테스트/특수 목적의 `DataSource` 구현과 데코레이터들을 제공한다.

```
DataSource (javax.sql)
 ├─ AbstractDataSource ─┬─ AbstractDriverBasedDataSource ─┬─ DriverManagerDataSource   (매번 새 커넥션, 풀 없음)
 │                      │                                 └─ SimpleDriverDataSource
 │                      ├─ SingleConnectionDataSource     (단일 커넥션 재사용, 테스트용)
 │                      └─ AbstractRoutingDataSource      (런타임 키로 대상 DS 선택)
 │
 └─ DelegatingDataSource ─┬─ TransactionAwareDataSourceProxy  (레거시 코드가 getConnection()만 써도 TX 참여)
                          ├─ LazyConnectionDataSourceProxy    (첫 Statement 전엔 실제 커넥션 안 잡음)
                          ├─ UserCredentialsDataSourceAdapter
                          └─ IsolationLevelDataSourceAdapter
```

## 동작 흐름: 트랜잭션 안에서의 커넥션 공유

`@Transactional` 메서드가 `jdbcTemplate.query(...)`를 두 번 호출하는 시나리오를 보자.

```
[트랜잭션 시작] DataSourceTransactionManager.doBegin
   └─ con = ds.getConnection();  con.setAutoCommit(false)
      TransactionSynchronizationManager.bindResource(ds, new ConnectionHolder(con))
                                            │
        ┌───────────────────────────────────┘  스레드에 con 바인딩됨
        ▼
[1번 쿼리] jdbcTemplate.query → DataSourceUtils.getConnection(ds)
   └─ doGetConnection: TransactionSynchronizationManager.getResource(ds)
        → ConnectionHolder 존재! → holder.requested(); return 기존 con  ◀── 재사용
   └─ ... 실행 ... → DataSourceUtils.releaseConnection(con, ds)
        → isConnectionTransactional? 예 → 실제 close 안 함 (참조 카운트만 감소)

[2번 쿼리] 동일하게 같은 con 재사용

[트랜잭션 종료] doCommit → con.commit()
[정리] doCleanupAfterCompletion → unbindResource → autoCommit 복원 → con 실제 close
```

`DataSourceUtils.doGetConnection`의 분기가 이 모든 것의 핵심이다.

```java
ConnectionHolder conHolder = (ConnectionHolder) TransactionSynchronizationManager.getResource(dataSource);
if (conHolder != null && (conHolder.hasConnection() || conHolder.isSynchronizedWithTransaction())) {
    conHolder.requested();
    if (!conHolder.hasConnection()) {
        conHolder.setConnection(fetchConnection(dataSource));
    }
    return conHolder.getConnection();   // ← 트랜잭션 커넥션 재사용
}
// 바인딩된 홀더가 없으면 새로 fetch
Connection con = fetchConnection(dataSource);
if (TransactionSynchronizationManager.isSynchronizationActive()) {
    // 동기화가 활성이면(JTA 등) 새 커넥션도 홀더로 묶어 바인딩
    ...
}
return con;
```

즉 트랜잭션이 없으면 `DataSourceUtils.getConnection`은 단순히 `ds.getConnection()`처럼 동작한다(이식성). 트랜잭션이 있으면 바인딩된 커넥션을 돌려준다. 데이터 액세스 코드는 트랜잭션 유무를 몰라도 된다.

## 핵심 메서드 / 클래스

### DataSourceTransactionManager.setDataSource — 프록시 언래핑

```java
public void setDataSource(DataSource dataSource) {
    if (dataSource instanceof TransactionAwareDataSourceProxy tadsp) {
        this.dataSource = tadsp.getTargetDataSource();   // 프록시는 벗겨 실제 대상으로
    }
    else {
        this.dataSource = dataSource;
    }
}
```

트랜잭션 매니저는 **실제 대상 `DataSource`** 위에서 트랜잭션을 관리해야 한다. 실수로 `TransactionAwareDataSourceProxy`를 넘기면 자동으로 벗겨낸다. 반대로 데이터 액세스 코드는 프록시를 써도 된다.

### ConnectionHolder — 참조 카운팅

스레드에 바인딩되는 자원으로, 커넥션 하나와 그것을 몇 번 요청했는지(`requested()`/`released()`)를 센다. 같은 트랜잭션 안에서 여러 `DataSourceUtils.getConnection`/`releaseConnection` 쌍이 중첩돼도 실제 커넥션은 한 번만 닫히게 한다.

### 데코레이터 DataSource들

- **`LazyConnectionDataSourceProxy`**: 트랜잭션이 시작돼도 실제 커넥션을 즉시 잡지 않고, 첫 `Statement` 실행 시점까지 미룬다. 읽기 없는 "빈 트랜잭션"의 커넥션 점유를 없애 풀 효율을 높인다.
- **`TransactionAwareDataSourceProxy`**: Spring을 모르는 레거시 코드가 표준 `dataSource.getConnection()`만 호출해도, 내부에서 `DataSourceUtils`를 거쳐 트랜잭션에 참여하게 만든다.
- **`AbstractRoutingDataSource`**: `determineCurrentLookupKey()`(보통 스레드 바인딩 컨텍스트)로 여러 대상 `DataSource` 중 하나를 골라 `getConnection`을 라우팅한다. 멀티테넌시/읽기-쓰기 분리에 쓴다.

### JdbcTransactionManager vs DataSourceTransactionManager

`support.JdbcTransactionManager`는 5.3에서 추가된 `DataSourceTransactionManager`의 서브클래스로, **커밋/롤백 중 발생하는 `SQLException`도 예외 번역기로 번역**한다. `JdbcTemplate`과 의미 체계를 맞추려면 이쪽을 쓰는 게 자연스럽다.

## 설계 포인트 / 확장점

- **자원 바인딩의 단일 출처**: 스레드↔커넥션 매핑은 `spring-tx`의 `TransactionSynchronizationManager`에 있고, `DataSourceUtils`는 그 위의 JDBC 전용 어댑터다. ORM 모듈도 같은 메커니즘을 공유한다.
- **이식성**: 트랜잭션이 없으면 `DataSourceUtils`는 표준 lookup처럼 동작하므로, 같은 DAO 코드가 트랜잭션 유무와 무관하게 동작한다.
- **Savepoint 중첩**: `setNestedTransactionAllowed(true)`가 기본이라, 드라이버가 지원하면 `PROPAGATION_NESTED`를 JDBC `Savepoint`로 구현한다.
- **확장점**: `AbstractRoutingDataSource.determineCurrentLookupKey()`, `DataSourceTransactionManager.prepareTransactionalConnection()`(예: `SET TRANSACTION READ ONLY` 강제) 등이 오버라이드 훅이다.

## 정리

`DataSourceUtils`는 "트랜잭션 커넥션이 있으면 재사용, 없으면 새로 획득"이라는 규칙을 캡슐화해, 데이터 액세스 코드가 트랜잭션을 의식하지 않고도 올바르게 동작하게 만든다. `DataSourceTransactionManager`는 커넥션을 스레드에 바인딩하고 autoCommit을 끄며 커밋/롤백을 수행한다. 그리고 라우팅/지연/트랜잭션 인식 프록시들이 운영 요구(멀티테넌시, 풀 효율, 레거시 호환)를 흡수한다. 다음 챕터는 이 실행 과정에서 터지는 `SQLException`을 어떻게 의미 있는 예외로 번역하는지 본다.
