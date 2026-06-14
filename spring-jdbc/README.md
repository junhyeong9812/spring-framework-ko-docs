# spring-jdbc — JDBC 데이터 액세스의 토대

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

`spring-jdbc`는 원시 JDBC API의 반복 코드(자원 획득/해제, 예외 처리, 결과 추출)를 **템플릿 + 콜백** 구조로 걷어내고, 벤더별 `SQLException`을 **일관된 예외 계층**으로 번역해 주는 데이터 액세스 모듈이다.

## 이 모듈이 푸는 문제

순수 JDBC로 SELECT 하나를 실행하려면 `Connection`을 열고, `PreparedStatement`를 만들고, 파라미터를 채우고, `ResultSet`을 돌리고, 예외를 잡고, `finally`에서 세 가지 자원을 역순으로 닫아야 한다. 이 골격은 SQL만 다를 뿐 **항상 똑같다**. 게다가 JDBC의 `SQLException`은 체크 예외인 데다 오류 종류(문법 오류/중복 키/락 경합)를 벤더별 코드로만 구분하므로, 애플리케이션이 이식성 있게 분기하기 어렵다.

`spring-jdbc`는 다음을 제공해 이 문제를 해결한다.

- **자원 생명주기 자동화**: `Connection`/`Statement`/`ResultSet`의 획득과 해제를 템플릿이 책임진다. 애플리케이션은 SQL과 결과 매핑만 콜백으로 넘긴다.
- **트랜잭션 연동**: `DataSourceUtils`를 통해 현재 스레드에 바인딩된 트랜잭션 커넥션을 자동으로 재사용한다.
- **예외 번역**: 체크 예외 `SQLException`을 비체크 예외인 `org.springframework.dao.DataAccessException` 계층으로 변환한다. 벤더 중립적인 의미(`DuplicateKeyException`, `BadSqlGrammarException` 등)로 매핑한다.
- **다양한 추상화 고도**: 저수준 `JdbcTemplate`부터, 이름 기반 파라미터 `NamedParameterJdbcTemplate`, 유창한 파사드 `JdbcClient`, 메타데이터 기반 `SimpleJdbcInsert`/`SimpleJdbcCall`, 객체지향 스타일 `jdbc.object`까지 선택할 수 있다.

## 의존 관계

- **의존하는 모듈**: `spring-core`(유틸리티, 리소스), `spring-beans`(`InitializingBean`), `spring-tx`(트랜잭션 동기화, `DataSourceTransactionManager`의 부모 `AbstractPlatformTransactionManager`). 예외 계층(`DataAccessException`)은 `spring-tx`의 `org.springframework.dao` 패키지에 있다.
- **의존받는 모듈**: `spring-orm`(JPA/Hibernate가 동일한 `DataSourceUtils`/예외 번역 인프라를 공유), `spring-test`(임베디드 DB, SQL 스크립트 실행), 그리고 Spring Boot의 JDBC 자동 구성.

## 하위 챕터 목차

1. [01-개요와-아키텍처.md](01-개요와-아키텍처.md) — 모듈 전체 지도, 추상화 고도, `JdbcAccessor` 공통 토대, 예외 번역 철학.
2. [02-jdbc-core-템플릿과-콜백.md](02-jdbc-core-템플릿과-콜백.md) — `JdbcTemplate`의 템플릿 메서드 골격과 5종 콜백 인터페이스(`PreparedStatementCreator`/`Setter`/`ResultSetExtractor`/`RowCallbackHandler`/`RowMapper`).
3. [03-named-parameter-와-sql-파싱.md](03-named-parameter-와-sql-파싱.md) — `NamedParameterJdbcTemplate`, `SqlParameterSource`, `NamedParameterUtils`의 `:name` → `?` 변환과 `ParsedSql` 캐싱.
4. [04-jdbcclient-와-simple-연산.md](04-jdbcclient-와-simple-연산.md) — 유창한 파사드 `JdbcClient`, 메타데이터 기반 `SimpleJdbcInsert`/`SimpleJdbcCall`, 그리고 `jdbc.object` 패키지.
5. [05-datasource-와-트랜잭션-연동.md](05-datasource-와-트랜잭션-연동.md) — `DataSourceUtils`, `DataSourceTransactionManager`, `ConnectionHolder`, 그리고 라우팅/프록시/단순 `DataSource` 구현들.
6. [06-예외-변환-translation.md](06-예외-변환-translation.md) — `SQLExceptionTranslator` 계층, 에러 코드/SQL 상태/JDBC 서브클래스 기반 3중 번역 전략.
7. [07-support-와-부가-인프라.md](07-support-와-부가-인프라.md) — `KeyHolder`, `JdbcUtils`, 시퀀스 인크리멘터, LOB, `SqlRowSet`, 임베디드 DB와 SQL 스크립트 초기화.

## 전체 패키지 구조 ASCII 맵

```
org.springframework.jdbc
│
├── (root)                        예외 클래스: BadSqlGrammarException,
│                                 CannotGetJdbcConnectionException,
│                                 UncategorizedSQLException, SQLWarningException ...
│
├── core                          ◀── 핵심: 템플릿 + 콜백
│   │   JdbcTemplate / JdbcOperations      중앙 위임자
│   │   RowMapper, ResultSetExtractor,
│   │   RowCallbackHandler                 결과 추출 콜백
│   │   PreparedStatementCreator/Setter,
│   │   CallableStatementCreator           Statement 생성/바인딩 콜백
│   │   SqlParameter, StatementCreatorUtils 타입/파라미터 처리
│   │
│   ├── namedparam                이름 기반 파라미터 (:name)
│   │       NamedParameterJdbcTemplate, SqlParameterSource,
│   │       MapSqlParameterSource, BeanPropertySqlParameterSource,
│   │       NamedParameterUtils, ParsedSql
│   │
│   ├── simple                    고수준 파사드
│   │       JdbcClient / DefaultJdbcClient  유창한 API (6.1+)
│   │       SimpleJdbcInsert, SimpleJdbcCall 메타데이터 기반
│   │
│   ├── metadata                  테이블/프로시저 메타데이터 제공자
│   │       (벤더별 CallMetaDataProvider, TableMetaDataProvider)
│   │
│   └── support                   LOB 생성 콜백, DAO 베이스
│
├── datasource                    Connection/DataSource 추상화
│   │   DataSourceUtils                     트랜잭션 인식 커넥션 획득/해제
│   │   DataSourceTransactionManager        단일 DataSource 트랜잭션 매니저
│   │   ConnectionHolder, JdbcTransactionObjectSupport
│   │   DriverManagerDataSource, SingleConnectionDataSource (테스트용)
│   │   TransactionAwareDataSourceProxy, LazyConnectionDataSourceProxy
│   │
│   ├── embedded                  임베디드 DB (H2/HSQL/Derby)
│   │       EmbeddedDatabaseBuilder, EmbeddedDatabaseFactory
│   │
│   ├── init                      SQL 스크립트 실행
│   │       ScriptUtils, ResourceDatabasePopulator, DataSourceInitializer
│   │
│   └── lookup                    동적 DataSource 라우팅
│           AbstractRoutingDataSource, JndiDataSourceLookup
│
├── object                        객체지향 SQL 추상화 (재사용 가능한 쿼리 객체)
│       RdbmsOperation, SqlQuery, MappingSqlQuery, SqlUpdate, StoredProcedure
│
├── support                       부가 인프라
│   │   SQLExceptionTranslator 계층            예외 번역
│   │   JdbcAccessor                           템플릿 공통 베이스
│   │   JdbcTransactionManager                 번역 기능 추가 TM
│   │   KeyHolder / GeneratedKeyHolder         생성 키 보관
│   │   JdbcUtils                              저수준 유틸
│   │
│   ├── incrementer               시퀀스/식별자 증가기 (벤더별)
│   ├── lob                       BLOB/CLOB 핸들러
│   └── rowset                    SqlRowSet (분리형 결과 집합)
│
└── config                        XML 네임스페이스 핸들러 (<jdbc:*>)
```
