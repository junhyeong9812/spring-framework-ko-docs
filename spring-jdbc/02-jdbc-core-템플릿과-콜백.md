# 02 — jdbc.core: 템플릿과 콜백

## 무엇을 / 왜

`org.springframework.jdbc.core.JdbcTemplate`은 모듈의 심장이다. 주석에서 스스로를 "JDBC core 패키지의 중앙 위임자(central delegate)"라고 부른다. 이 챕터는 `JdbcTemplate`의 `execute` 템플릿 메서드가 어떻게 자원 생명주기를 고정된 골격으로 처리하는지, 그리고 그 골격의 빈칸을 채우는 다섯 종류의 콜백 인터페이스가 각각 어떤 책임을 지는지 설명한다.

순수 JDBC의 문제는 "SQL은 매번 다른데 그 주변 골격은 항상 같다"는 것이다. 템플릿 메서드 패턴은 이 **불변 골격을 한 곳에 모으고, 가변 부분을 콜백으로 주입**받는다. 애플리케이션은 SQL과 결과 매핑만 알면 되고, 커넥션/스테이트먼트/리절트셋의 열고 닫음, 예외 잡기, 예외 번역은 신경 쓰지 않는다.

## 핵심 타입: 콜백 인터페이스 5종

`JdbcTemplate`이 받는 콜백은 두 묶음으로 나뉜다. "Statement를 어떻게 만들고 파라미터를 어떻게 바인딩하는가"(입력 측)와 "ResultSet에서 무엇을 뽑는가"(출력 측)이다.

```
입력 측 (Statement 생성/바인딩)            출력 측 (ResultSet 소비)
┌─────────────────────────────┐          ┌──────────────────────────────┐
│ PreparedStatementCreator     │          │ ResultSetExtractor<T>         │
│   createPreparedStatement(   │          │   T extractData(ResultSet)    │
│        Connection): PS       │          │   ← 전체 ResultSet → 결과 1개  │
│                              │          │                               │
│ PreparedStatementSetter      │          │ RowCallbackHandler            │
│   setValues(PS): void        │          │   processRow(ResultSet): void │
│   ← ? 자리에 값 채움          │          │   ← 행마다 부수효과 (상태 누적)│
│                              │          │                               │
│ CallableStatementCreator     │          │ RowMapper<T>                  │
│   ← 저장 프로시저용           │          │   T mapRow(ResultSet, rowNum) │
└─────────────────────────────┘          │   ← 행 1개 → 객체 1개 (무상태) │
                                          └──────────────────────────────┘
```

세 가지 출력 콜백의 차이가 실무에서 중요하다.

- **`RowMapper<T>`**: 한 행을 한 객체로 매핑. 무상태이고 재사용 가능. 가장 흔한 선택. `next()`를 호출하지 않고 현재 행만 매핑한다.
- **`RowCallbackHandler`**: 반환값이 없다. 행을 하나씩 받아 **부수효과**(파일에 쓰기, 합계 누적)를 낸다. 보통 상태를 가지므로 재사용 불가.
- **`ResultSetExtractor<T>`**: `ResultSet` **전체**를 받아 결과 객체 하나를 만든다. 1:N 조인 결과를 부모-자식 그래프로 조립할 때처럼, 여러 행을 묶어야 할 때 쓴다.

내부적으로 `RowMapper`와 `RowCallbackHandler`는 모두 `ResultSetExtractor`로 감싸져 실행된다. 즉 `ResultSetExtractor`가 가장 일반적인 형태이고 나머지는 그 특수화다. 예를 들어 `query(sql, RowMapper)`는 `RowMapperResultSetExtractor`로 래핑된다 (`JdbcTemplate.query`).

```java
public <T> List<T> query(String sql, RowMapper<T> rowMapper) {
    return result(query(sql, new RowMapperResultSetExtractor<>(rowMapper, 0, this.maxRows)));
}
```

## 동작 흐름: execute 템플릿 메서드

`JdbcTemplate`의 모든 작업은 결국 세 개의 비공개 `execute` 오버로드 중 하나로 수렴한다. `Statement`용, `PreparedStatement`용, `CallableStatement`용이다. 셋의 골격은 동일하다. PreparedStatement 버전(`execute(PreparedStatementCreator, PreparedStatementCallback, boolean)`)을 따라가 보자.

```
query(sql, args, rowMapper)
        │  RowMapper → RowMapperResultSetExtractor 로 래핑
        ▼
query(PreparedStatementCreator, PreparedStatementSetter, ResultSetExtractor)
        │
        ▼
execute(psc, PreparedStatementCallback, closeResources=true)
   ┌────────────────────────────────────────────────────────────┐
   │ 1. con = DataSourceUtils.getConnection(dataSource)          │ ← 트랜잭션 인식
   │ 2. ps  = psc.createPreparedStatement(con)                   │ ← 입력 콜백
   │ 3. applyStatementSettings(ps)                               │ ← fetchSize/maxRows/timeout
   │ 4. result = action.doInPreparedStatement(ps)               │ ← 핵심 작업
   │       └─ pss.setValues(ps)  → rs = ps.executeQuery()       │
   │          → rse.extractData(rs)  → finally: closeResultSet  │
   │ 5. handleWarnings(ps)                                       │ ← SQLWarning 처리
   │ 6. return result                                            │
   ├──────────────────── catch (SQLException) ──────────────────┤
   │    조기 자원 해제 → translateException(...) 로 DataAccessEx │
   ├──────────────────── finally (closeResources) ──────────────┤
   │    ParameterDisposer 정리 → closeStatement → releaseConn   │
   └────────────────────────────────────────────────────────────┘
```

이 골격이 보장하는 것:

1. **커넥션은 `DataSourceUtils.getConnection`으로** 얻는다. 직접 `dataSource.getConnection()`을 호출하지 않는다. 이로써 진행 중인 Spring 트랜잭션의 스레드 바인딩 커넥션을 자동으로 재사용한다 ([05장](05-datasource-와-트랜잭션-연동.md)).
2. **예외가 나면 조기 해제 후 번역**한다. `catch` 블록에서 커넥션을 먼저 풀고(`con = null`), 그다음 `translateException`을 호출한다. 주석에 따르면 번역기가 아직 초기화되지 않아 메타데이터를 얻으려 커넥션을 또 요청할 때 커넥션 풀 데드락이 나는 것을 막기 위함이다.
3. **`finally`에서 항상 자원을 닫는다**. `closeResources` 플래그가 `false`인 경우는 스트리밍(`queryForStream`)처럼 결과 스트림이 닫힐 때까지 자원을 살려둬야 할 때뿐이며, 이때는 스트림의 `onClose`에서 정리한다.

`ConnectionCallback`을 받는 `execute`는 약간 다르게, `createConnectionProxy`로 **close 억제 프록시**를 씌운다. 콜백 안에서 사용자가 실수로 `con.close()`를 호출해도 실제로 닫히지 않게 하고, 자원 해제는 템플릿이 책임진다.

## 핵심 메서드

### applyStatementSettings — 스테이트먼트 튜닝

```java
protected void applyStatementSettings(Statement stmt) throws SQLException {
    if (getFetchSize() != -1) stmt.setFetchSize(getFetchSize());
    if (getMaxRows() != -1)   stmt.setMaxRows(getMaxRows());
    DataSourceUtils.applyTimeout(stmt, getDataSource(), getQueryTimeout());
}
```

매 스테이트먼트에 `fetchSize`(드라이버가 한 번에 가져올 행 수), `maxRows`(최대 행 수)를 적용한다. 쿼리 타임아웃은 `DataSourceUtils.applyTimeout`을 거치는데, 트랜잭션 수준 타임아웃이 설정돼 있으면 **남은 트랜잭션 시간으로 덮어쓴다**. 즉 개별 쿼리 타임아웃보다 트랜잭션 타임아웃이 우선한다.

### translateException — 번역의 진입점

```java
protected DataAccessException translateException(String task, String sql, SQLException ex) {
    DataAccessException dae = getExceptionTranslator().translate(task, sql, ex);
    return (dae != null ? dae : new UncategorizedSQLException(task, sql, ex));
}
```

번역기가 분류에 실패해 `null`을 반환하면 `UncategorizedSQLException`이라는 **최종 안전망**으로 감싼다. 따라서 `JdbcTemplate`에서 나오는 예외는 절대 체크 예외가 아니다.

### handleWarnings — 경고 정책

`ignoreWarnings`(기본 `true`)이면 `SQLWarning`을 디버그 로그로 흘리고, `false`이면 `SQLWarningException`을 던진다. 본 작업 중 예외가 발생한 상황에서는 `handleWarnings(stmt, ex)` 변형이 호출되어, 경고를 1차 예외의 `nextException`으로 **체이닝**해 정보 손실을 막는다.

### 배치와 생성 키

`batchUpdate`는 드라이버가 배치를 지원하는지(`JdbcUtils.supportsBatchUpdates`) 검사해 지원하면 `addBatch`/`executeBatch`를, 아니면 한 건씩 `executeUpdate`를 돌리는 폴백을 갖는다. `update(psc, KeyHolder)`는 실행 후 `ps.getGeneratedKeys()`의 `ResultSet`을 `ColumnMapRowMapper`로 추출해 `KeyHolder`에 채운다(`storeGeneratedKeys`). `KeyHolder`는 [07장](07-support-와-부가-인프라.md)에서 다룬다.

## 설계 포인트 / 확장점

- **템플릿 메서드 + 콜백(전략)**: 골격은 `final`처럼 고정하고 가변부만 람다/익명클래스로 주입. `JdbcOperations` 인터페이스로 추출되어 있어 테스트에서 목으로 대체하기 쉽다.
- **`SqlProvider`**: 콜백이 이 인터페이스를 구현하면 템플릿이 `getSql()`을 호출해 로깅과 예외 메시지에 SQL을 포함시킨다. 익명 콜백들이 대부분 이를 구현한다.
- **`ParameterDisposer`**: `SqlLobValue` 같은 파라미터가 임시 자원(LOB)을 잡고 있을 수 있어, 실행 후 `cleanupParameters()`로 해제한다. 템플릿이 `finally`에서 호출한다.
- **`StatementCreatorUtils`**: `?` 자리에 값을 세팅할 때 Java 타입 → JDBC `Types` 매핑을 담당하는 정적 유틸. `null` 처리, 벤더별 특이사항을 흡수한다.
- **상속보다 설정**: 주석은 "콜백과 번역기로 파라미터화되므로 서브클래싱할 필요가 없다"고 명시한다.

## 정리

`JdbcTemplate`은 "커넥션 획득 → 스테이트먼트 생성 → 설정 적용 → 작업 → 경고 처리 → 예외 번역 → 자원 해제"라는 불변 골격을 한 번만 작성해 두고, 그 안의 빈칸을 다섯 종류 콜백으로 채우게 한다. 입력 측(`...Creator`/`Setter`)과 출력 측(`RowMapper`/`RowCallbackHandler`/`ResultSetExtractor`)의 역할을 구분해 이해하면, 수십 개의 `query`/`update` 오버로드가 모두 이 하나의 `execute` 골격으로 환원된다는 것이 보인다. 다음 챕터는 이 위에 "이름 기반 파라미터"를 얹는다.
