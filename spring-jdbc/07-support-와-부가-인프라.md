# 07 — support와 부가 인프라

## 무엇을 / 왜

앞 챕터들이 "SQL을 실행하고 결과를 매핑하고 예외를 번역한다"는 본류를 다뤘다면, 이 챕터는 실무에서 자주 필요하지만 본류는 아닌 보조 기능들을 모은다. 생성 키 회수(`KeyHolder`), 분리형 결과 집합(`SqlRowSet`), 시퀀스 대용 증가기(`incrementer`), 대용량 객체(`lob`), 테스트용 임베디드 DB(`embedded`)와 SQL 스크립트 초기화(`init`)다. 각자 독립적이지만 모두 `JdbcTemplate`/`DataSource` 위에서 동작한다.

## 핵심 타입 한눈에

```
support
 ├─ KeyHolder / GeneratedKeyHolder    INSERT가 만든 자동 생성 키 회수
 ├─ JdbcUtils                          저수준 정적 유틸 (자원 닫기, 타입 추출, 메타데이터)
 ├─ DatabaseStartupValidator           DB 준비될 때까지 부팅 대기
 │
 ├─ incrementer/  DataFieldMaxValueIncrementer  ── 벤더별 시퀀스/식별자 증가기
 ├─ lob/          LobHandler / LobCreator        ── BLOB/CLOB 읽기·쓰기
 └─ rowset/       SqlRowSet                       ── 분리형(disconnected) 결과 집합

datasource
 ├─ embedded/  EmbeddedDatabaseBuilder            ── H2/HSQL/Derby 인메모리 DB
 └─ init/      ScriptUtils / ResourceDatabasePopulator ── schema.sql/data.sql 실행
```

## KeyHolder — 생성 키 회수

DB가 자동 증가 PK를 만들어 주는 경우, INSERT 후 그 값을 알아야 할 때가 많다. `KeyHolder`는 `JdbcTemplate.update(psc, keyHolder)`가 `ps.getGeneratedKeys()`로 회수한 키를 담는 그릇이다([02장](02-jdbc-core-템플릿과-콜백.md) 참고).

```java
KeyHolder keyHolder = new GeneratedKeyHolder();
jdbcTemplate.update(con -> {
    PreparedStatement ps = con.prepareStatement(sql, new String[] {"id"});
    ps.setString(1, name);
    return ps;
}, keyHolder);
Number id = keyHolder.getKey();   // 단일 숫자 키
```

키는 일반적으로 `List<Map<String,Object>>`(행마다 Map)로 보관된다. 대부분은 단일 숫자 키이므로 `getKey()`(`Number` 반환)나 타입 지정 `getKeyAs(Class)`로 꺼낸다. 키가 여러 개거나 여러 행이면 `getKey()`는 `InvalidDataAccessApiUsageException`을 던지고, 이때는 `getKeyList()`로 직접 순회한다.

## SqlRowSet — 분리형 결과 집합

`JdbcTemplate.queryForRowSet(...)`이 반환하는 타입. `java.sql.ResultSet`의 **거울 인터페이스**지만 결정적 차이가 있다.

```
SqlRowSet (Serializable)
  - ResultSet 과 거의 동일한 getXxx(컬럼) API
  - 단, SQLException 을 던지지 않는다 → InvalidResultSetAccessException(비체크)
  - 커넥션과 분리(disconnected)되어 있어 커넥션 닫힌 뒤에도 순회 가능
```

내부 구현 `ResultSetWrappingSqlRowSet`은 JDBC `ResultSet`을 래핑하되, 체크 예외를 비체크 `InvalidResultSetAccessException`으로 바꾼다. 결과를 메서드 밖으로 들고 나가야 하거나, `try/catch` 없이 다루고 싶을 때 유용하다.

## incrementer — 이식성 있는 키 생성

`DataFieldMaxValueIncrementer`는 "시퀀스 번호 생성기처럼 동작하는" 추상화다. DB가 시퀀스를 지원하지 않거나, 시퀀스 문법이 벤더마다 달라 이식성이 필요할 때 쓴다.

```java
public interface DataFieldMaxValueIncrementer {
    int    nextIntValue();
    long   nextLongValue();
    String nextStringValue();
}
```

구현은 두 갈래다. (1) **네이티브 시퀀스 사용**: `OracleSequenceMaxValueIncrementer`, `PostgresSequenceMaxValueIncrementer`, `H2SequenceMaxValueIncrementer` 등은 DB 시퀀스에서 다음 값을 뽑는다. (2) **전용 테이블 사용**: `MySQLMaxValueIncrementer` 처럼 시퀀스가 없는 DB는 단일 컬럼 테이블의 최대값을 갱신해 흉내 낸다. 추상 베이스(`AbstractSequenceMaxValueIncrementer`, `AbstractColumnMaxValueIncrementer`)가 캐시 단위 증가 같은 공통 로직을 담는다.

## lob — 대용량 객체

`LobHandler`/`LobCreator`는 BLOB(바이너리)/CLOB(문자) 대용량 데이터를 드라이버 차이를 흡수하며 읽고 쓰게 한다. `LobCreator`는 INSERT 시 LOB 값을 `PreparedStatement`에 세팅하고, 작업 후 임시 LOB 자원을 해제한다(`JdbcTemplate`의 `ParameterDisposer` 메커니즘과 연동). `core.support`의 `SqlLobValue`/`AbstractLobCreatingPreparedStatementCallback`이 이를 콜백으로 감싼다.

## embedded — 임베디드 데이터베이스

테스트나 데모에서 외부 DB 없이 인메모리 DB를 띄우는 도구다. `EmbeddedDatabaseBuilder`가 유창한 API를 제공한다.

```java
EmbeddedDatabase db = new EmbeddedDatabaseBuilder()
        .generateUniqueName(true)
        .setType(H2)                  // H2 / HSQL / DERBY
        .addScript("schema.sql")
        .addScripts("user_data.sql")
        .build();                     // EmbeddedDatabase는 DataSource다
db.shutdown();
```

`build()`는 내부적으로 `EmbeddedDatabaseFactory`로 DB를 생성하고, `ResourceDatabasePopulator`로 스크립트를 실행한다. `EmbeddedDatabaseType`별로 `EmbeddedDatabaseConfigurer` 구현(`H2EmbeddedDatabaseConfigurer` 등)이 드라이버/URL 차이를 흡수한다.

## init — SQL 스크립트 초기화

임베디드가 아닌 일반 DataSource에도 `schema.sql`/`data.sql`을 적용하는 기반이다. 핵심 추상화는 함수형 인터페이스 `DatabasePopulator`다.

```java
@FunctionalInterface
public interface DatabasePopulator {
    void populate(Connection connection) throws SQLException, ScriptException;
}
```

```
DataSourceInitializer (빈 생명주기에 연결)
   └─ ResourceDatabasePopulator (DatabasePopulator 구현)
        └─ ScriptUtils.executeSqlScript(con, resource)
             - 구분자(;) 기준으로 문장 분리
             - 주석/블록 처리, 실패 무시 옵션(ignoreFailedDrops)
```

`ScriptUtils`는 SQL 스크립트 파싱과 실행의 실무 디테일(문장 구분자, 줄/블록 주석, 인코딩, 일부 실패 허용)을 모두 담은 정적 유틸이다. 모든 `SQLException`은 `ScriptException` 계열(비체크)로 감싸진다. `<jdbc:initialize-database>`/`<jdbc:embedded-database>` XML 네임스페이스(`config` 패키지의 `JdbcNamespaceHandler`)가 이를 선언적으로 노출한다.

## 설계 포인트 / 확장점

- **일관된 예외 정책**: `SqlRowSet`은 `InvalidResultSetAccessException`, 스크립트는 `ScriptException`처럼, 부가 기능들도 체크 예외를 비체크로 바꿔 모듈 전체의 "비체크 예외" 일관성을 지킨다.
- **벤더 추상화 반복**: `incrementer`, `embedded`, (앞 장의) `metadata`는 모두 "벤더별 구현 + 공통 추상 베이스 + 타입 enum/팩터리" 패턴을 반복한다. DB가 바뀌어도 애플리케이션 코드는 동일하다.
- **빌더/팩터리**: `EmbeddedDatabaseBuilder`, `SQLErrorCodesFactory`처럼 복잡한 구성과 벤더 선택을 빌더/팩터리 뒤로 숨긴다.
- **AOT 힌트**: `EmbeddedDatabaseFactoryRuntimeHints`, `JdbcUtilsRuntimeHints`는 GraalVM 네이티브 이미지에서 리플렉션 대상을 등록하는 7.x의 런타임 힌트다.

## 정리

`support`와 그 주변 패키지는 본류(템플릿/번역/트랜잭션)를 둘러싼 실무 편의 기능의 모음이다. `KeyHolder`로 생성 키를 회수하고, `SqlRowSet`으로 결과를 분리해 들고 다니며, `incrementer`로 이식성 있는 키를 만들고, `lob`으로 대용량 데이터를 다루고, `embedded`/`init`으로 테스트 DB와 초기 스크립트를 자동화한다. 모두 벤더 차이를 흡수하고 체크 예외를 비체크로 바꾼다는, 모듈 전체를 관통하는 두 원칙을 그대로 따른다. 이로써 `spring-jdbc`의 전체 지도를 마친다.
