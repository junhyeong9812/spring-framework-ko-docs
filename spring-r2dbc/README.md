# spring-r2dbc — 리액티브 관계형 데이터 접근

> Spring Framework 7.1.0-SNAPSHOT 기준 해설

## 한 줄 정의

`spring-r2dbc`는 **R2DBC SPI(Reactive Relational Database Connectivity) 위에 Spring 스타일의 추상화를 입힌 모듈**이다. 논블로킹 `DatabaseClient`, 리액티브 트랜잭션 관리, 커넥션 자원 관리, SQL 바인딩 추상화, 예외 변환을 제공한다.

## 이 모듈이 푸는 문제

R2DBC의 순수 SPI(`io.r2dbc.spi.ConnectionFactory`, `Connection`, `Statement`)는 저수준이다. 직접 쓰면 다음 문제가 반복된다.

- **자원 관리**: `Connection`을 직접 열고 닫아야 하고, 리액티브 스트림 위에서 close 시점을 정확히 맞추기 어렵다.
- **트랜잭션 전파**: 같은 트랜잭션 안의 여러 쿼리가 같은 `Connection`을 써야 하는데, 블로킹 세계의 `ThreadLocal`을 쓸 수 없다(리액티브는 스레드를 넘나든다).
- **드라이버 종속 예외**: 드라이버마다 다른 `R2dbcException`을 애플리케이션이 직접 분류해야 한다.
- **바인드 마커 방언 차이**: PostgreSQL은 `$1`, MySQL은 `?`, SQL Server는 `@p` 처럼 플레이스홀더 문법이 다르다.
- **명명 파라미터 부재**: R2DBC SPI에는 `:name` 같은 명명 파라미터 개념이 없다.

`spring-r2dbc`는 이 문제들을 각각 `ConnectionFactoryUtils`(자원·트랜잭션), `R2dbcTransactionManager`(리액티브 트랜잭션), `ConnectionFactoryUtils.convertR2dbcException`(예외 변환), `BindMarkers` 추상화(방언), `NamedParameterExpander`(명명 파라미터)로 해결한다. 그리고 이 모두를 `DatabaseClient` 하나의 플루언트 API로 묶어 노출한다.

전체적으로 `spring-jdbc`의 리액티브 대응물이다. `JdbcTemplate`↔`DatabaseClient`, `DataSourceUtils`↔`ConnectionFactoryUtils`, `DataSourceTransactionManager`↔`R2dbcTransactionManager` 처럼 설계 의도가 1:1로 대응되며, 다만 모든 반환 타입이 `Mono`/`Flux`이고 트랜잭션 컨텍스트가 스레드가 아니라 **Reactor 구독 컨텍스트(subscriber context)**에 묶인다는 점이 결정적으로 다르다.

## 의존 관계

```
        ┌──────────────────────────────────────────────┐
        │              spring-r2dbc                      │
        └──────────────────────────────────────────────┘
            │ 사용                         │ 사용
            ▼                             ▼
   io.r2dbc:r2dbc-spi          ┌──────────────────────────┐
   (ConnectionFactory,         │ spring-tx                 │
    Connection, Statement,     │  - reactive 트랜잭션 추상  │
    Result, Row)               │    (AbstractReactive       │
   reactor-core                │     TransactionManager)    │
   (Mono, Flux)                └──────────────────────────┘
            │                             │
            ▼                             ▼
   spring-core (Assert, 등)      spring-beans (InitializingBean)
            │
            ▼
   org.springframework.dao
   (DataAccessException 계층)
```

- **의존하는 모듈**: `spring-tx`(리액티브 트랜잭션 골격 `AbstractReactiveTransactionManager`, `TransactionSynchronizationManager`), `spring-beans`/`spring-core`(빈 생명주기·유틸), `org.springframework.dao`(공통 예외 계층). 외부로는 `r2dbc-spi`와 `reactor-core`.
- **의존받는 모듈**: 주로 Spring Data R2DBC, 그리고 R2DBC 기반 애플리케이션 코드. Spring Framework 코어 모듈은 이 모듈에 의존하지 않는다(선택적 데이터 접근 모듈).

## 내부 목차

| 챕터 | 제목 | 내용 |
| --- | --- | --- |
| 01 | [아키텍처 개관](01-아키텍처-개관.md) | 모듈 책임, 패키지 지도, 리액티브 데이터 접근 모델, spring-jdbc와의 대응 |
| 02 | [DatabaseClient 실행 파이프라인](02-DatabaseClient-실행파이프라인.md) | `DatabaseClient` → `GenericExecuteSpec` → `FetchSpec`로 이어지는 쿼리 실행 흐름 |
| 03 | [바인딩과 명명 파라미터](03-바인딩과-명명파라미터.md) | `BindMarkers` 방언 추상화, 방언 자동 해석, `NamedParameterExpander` |
| 04 | [커넥션과 리액티브 트랜잭션](04-커넥션과-리액티브-트랜잭션.md) | `ConnectionFactoryUtils`, `R2dbcTransactionManager`, 컨텍스트 바인딩, 예외 변환 |
| 05 | [커넥션 팩토리 인프라](05-커넥션팩토리-인프라.md) | 위임/단일/트랜잭션 인식 프록시, 라우팅·룩업, DB 초기화 스크립트 |

## 전체 패키지 구조 ASCII 맵

```
org.springframework.r2dbc
│
├── (root)                        예외 계층 (DataAccessException 변환 대상)
│   ├── UncategorizedR2dbcException   분류 불가 R2dbcException 래퍼
│   └── BadSqlGrammarException        SQL 문법 오류
│
├── core                          ▶ 02장: DatabaseClient 실행 파이프라인
│   ├── DatabaseClient            진입점 인터페이스 (플루언트 API)
│   ├── DefaultDatabaseClient     기본 구현 (커넥션 획득·프록시·실행)
│   ├── DefaultDatabaseClientBuilder  빌더 (방언 해석, 명명파라미터 on/off)
│   ├── GenericExecuteSpec(내부)  SQL+바인딩 누적 → 실행 단계 진입
│   ├── FetchSpec / RowsFetchSpec / UpdatedRowsFetchSpec  결과 페치 계약
│   ├── ResultFunction            SQL 지연 생성 + Statement 실행 함수
│   ├── ConnectionFunction / ConnectionAccessor  커넥션 콜백 추상
│   ├── ExecuteFunction / StatementFilterFunction  Statement 실행 훅
│   ├── NamedParameterExpander / NamedParameterUtils / ParsedSql  명명 파라미터
│   ├── PreparedOperation / QueryOperation / Parameter  바인딩 모델
│   ├── BeanPropertyRowMapper / DataClassRowMapper / ColumnMapRowMapper  매퍼
│   │
│   └── binding                   ▶ 03장: 바인드 마커 추상화
│       ├── BindMarkersFactory    방언별 마커 팩토리 (indexed/named/anonymous)
│       ├── BindMarkers / BindMarker  단일 바인딩 패스 상태 + 플레이스홀더
│       ├── BindMarkersFactoryResolver  ConnectionFactory → 방언 자동 해석 (SPI)
│       ├── BindTarget            Statement에 바인딩하는 타깃 추상
│       └── Bindings / MutableBindings  바인딩 모음
│
└── connection                    ▶ 04장: 커넥션 & 트랜잭션
    ├── ConnectionFactoryUtils    커넥션 획득/반납 + 컨텍스트 바인딩 + 예외 변환
    ├── R2dbcTransactionManager   리액티브 트랜잭션 매니저 (begin/commit/rollback)
    ├── ConnectionHolder          트랜잭션에 묶인 Connection 보관자
    ├── DelegatingConnectionFactory  위임 베이스
    ├── SingleConnectionFactory   단일 커넥션 재사용 (테스트/파이프라이닝)
    ├── TransactionAwareConnectionFactoryProxy  스프링 비인식 코드용 프록시
    │
    ├── init                      ▶ 05장: DB 초기화
    │   ├── ConnectionFactoryInitializer  빈 시작/종료 시 스크립트 실행
    │   ├── DatabasePopulator      populate 전략 인터페이스
    │   ├── ResourceDatabasePopulator  .sql 리소스 실행
    │   └── ScriptUtils            스크립트 파싱·분할
    │
    └── lookup                    ▶ 05장: 동적 라우팅
        ├── AbstractRoutingConnectionFactory  룩업 키 기반 동적 라우팅
        ├── ConnectionFactoryLookup   이름 → ConnectionFactory 해석
        ├── MapConnectionFactoryLookup / BeanFactoryConnectionFactoryLookup
        └── SingleConnectionFactoryLookup
```
