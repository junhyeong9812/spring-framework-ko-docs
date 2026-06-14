# 02. DatabaseClient 실행 파이프라인

## 무엇을 / 왜

`DatabaseClient`는 이 모듈의 얼굴이다. 사용자는 거의 항상 이 인터페이스만 본다. 목표는 한 줄로 요약된다: **"SQL 문자열 + 바인딩 + 결과 매핑"을 플루언트하게 조립하고, 구독하는 순간 커넥션을 빌려 실행한 뒤 정확히 반납한다.**

핵심 설계 원칙은 **지연 실행(deferred execution)**이다. `client.sql(...).bind(...).map(...)`까지는 아무 일도 일어나지 않는다. 반환된 `Mono`/`Flux`를 누군가 구독(subscribe)할 때 비로소 커넥션 획득 → SQL 확정 → `Statement` 생성·바인딩 → 실행 → 결과 매핑 → 커넥션 반납이 일어난다. 리액티브 계약상 당연하지만, 이 모듈은 SQL 문자열 생성조차 구독 시점까지 미룬다.

## 핵심 타입

```
                       DatabaseClient (interface)
                       ├─ sql(String) / sql(Supplier<String>)
                       └─ getConnectionFactory()
                              │ 구현
                              ▼
   ConnectionAccessor ◀── DefaultDatabaseClient (package-private)
   ├ inConnection(Function<Connection,Mono<T>>)   커넥션 1개 빌려 콜백 실행 후 반납
   └ inConnectionMany(Function<Connection,Flux<T>>)
                              │ sql() 호출 시 생성
                              ▼
              GenericExecuteSpec (= DefaultGenericExecuteSpec)
              ├ bind(idx/name, value) / bindNull / bindValues / bindProperties
              ├ filter(StatementFilterFunction)
              └ map(...) / mapValue / mapProperties / fetch() / flatMap()  ← 실행 단계 진입
                              │ 위 매핑 메서드가 반환
                              ▼
                       FetchSpec<T>  (= RowsFetchSpec + UpdatedRowsFetchSpec)
                       ├ one()    정확히 0/1건 (2건이면 IncorrectResultSize…)
                       ├ first()  첫 건 또는 empty
                       ├ all()    Flux<T> 전체
                       └ rowsUpdated()  Mono<Long> 변경 행 수
```

세 단계(`DatabaseClient` → `GenericExecuteSpec` → `FetchSpec`)는 각각 **"무엇을 실행할지 / 어떻게 바인딩할지 / 어떻게 받을지"**를 책임진다. 빌더가 아니라 **불변(immutable) 단계 객체**라는 점이 중요하다 — `bind()`는 자기를 수정하지 않고 새 `DefaultGenericExecuteSpec`을 만들어 돌려준다.

### 불변 스펙: bind마다 새 객체

`DefaultGenericExecuteSpec`은 `byIndex`(인덱스→Parameter), `byName`(이름→Parameter), `sqlSupplier`, `filterFunction` 네 필드를 가진 불변 객체다.

```java
// DefaultDatabaseClient.DefaultGenericExecuteSpec.bind(int, Object)
Map<Integer, Parameter> byIndex = new LinkedHashMap<>(this.byIndex);
byIndex.put(index, resolveParameter(value));
return new DefaultGenericExecuteSpec(byIndex, this.byName, this.sqlSupplier, this.filterFunction);
```

매 `bind`마다 맵을 복사해 새 스펙을 만든다. 덕분에 같은 베이스 스펙에서 분기해 여러 바인딩 조합을 안전하게 만들 수 있고, 스펙 객체를 재사용·공유해도 부작용이 없다. `resolveParameter`는 값을 `io.r2dbc.spi.Parameter`로 정규화한다(이미 SPI Parameter면 그대로, Spring의 deprecated `Parameter`면 변환, 스칼라면 `Parameters.in(value)`).

## 동작 흐름: 조회 한 건의 일생

`client.sql("select ... where id = :id").bind("id", 42).map(row -> ...).one()`을 구독했을 때:

```
 구독(subscribe)
   │
   ▼
 DefaultFetchSpec.one()
   └ all().singleOrEmpty()         2건이면 IncorrectResultSizeDataAccessException
        │
        ▼
   all() → connectionAccessor.inConnectionMany(connFn)
        │
        ▼
 DefaultDatabaseClient.inConnectionMany(action)
   │ 1) ConnectionFactoryUtils.getConnection(cf)  ← 컨텍스트 인식 (04장)
   │ 2) close-억제 프록시로 감싸기 (CloseSuppressingInvocationHandler)
   │ 3) Flux.usingWhen(커넥션, action, close, ...)  ← 자원 수명 관리
   ▼
 action = ResultFunction 기반 콜백
   │ a) sqlSupplier.get()      ← 여기서 비로소 SQL 문자열 확정
   │ b) statementFunction.apply(conn, sql)  ← Statement 생성 + 바인딩
   │ c) filterFunction.filter(statement, executeFunction)  ← 실행
   │ d) Flux<Result> → resultAdapter(map 함수) 적용
   ▼
 결과 Flux<T>  →  usingWhen이 종료 시 커넥션 close (프록시가 실제 반납 위임)
```

`inConnectionMany`의 골격은 `Flux.usingWhen`이다. 리소스(커넥션)를 만들고, 사용 함수를 적용하고, 완료/에러/취소 어느 경로로 끝나든 close 콜백을 호출한다. 이게 "정확히 한 번 반납"을 리액티브하게 보장하는 장치다.

### close 억제 프록시 — 왜 필요한가

`inConnection`/`inConnectionMany`는 사용자 콜백에 **진짜 커넥션이 아니라 close를 가로채는 프록시**를 넘긴다.

```java
// CloseSuppressingInvocationHandler.invoke
case "close" -> Mono.error(new UnsupportedOperationException("Close is not supported!"));
case "unwrap" -> this.target;
```

사용자나 내부 매핑 코드가 실수로 `connection.close()`를 호출해도 막는다. 실제 반납은 `usingWhen`의 종료 콜백 → `closeConnection` → `ConnectionFactoryUtils`가 **트랜잭션 참여 여부를 보고** 결정한다. 트랜잭션 안이면 닫지 않고(트랜잭션이 끝날 때 닫음), 밖이면 닫는다. 즉 커넥션 수명 결정권을 단일 지점(`ConnectionFactoryUtils`)에 집중시키기 위한 장치다.

### SQL 지연 생성: ResultFunction

`ResultFunction`은 `ConnectionFunction<Flux<Result>>`로, SQL 생성을 적용 시점까지 미루고 한 번 생성한 SQL을 메모이즈한다.

```java
// ResultFunction.apply
String sql = this.sqlSupplier.get();          // 적용 순간 확정
this.resolvedSql = sql;                        // 이후 getSql()이 같은 값 반환
Statement statement = this.statementFunction.apply(connection, sql);
return Flux.from(this.filterFunction.filter(statement, this.executeFunction))
        .cast(Result.class).checkpoint("SQL \"" + sql + "\" [DatabaseClient]");
```

`getSql()`은 적용 전에는 `null`을 반환한다. 이 메모이즈된 SQL은 에러가 났을 때 예외 메시지에 SQL을 넣거나(`SqlProvider`), `one()`이 결과가 2건일 때 "Query [sql] returned non unique result" 메시지를 만드는 데 쓰인다. `checkpoint`는 Reactor 디버깅 시 스택트레이스에 SQL을 남긴다.

### Statement 생성과 바인딩 (statementFunction)

`getResultFunction` 안의 `statementFunction`이 실제 `Statement` 조립을 담당한다. 세 가지 경로가 있다.

```
 sqlSupplier가 PreparedOperation?  ── 예 ─▶ createStatement(sql) + preparedOperation.bindTo(StatementWrapper)
        │ 아니오
        ▼
 namedParameterExpander != null?  ── 예 ─▶ 명명 파라미터 확장 (03장)
        │                                   → 확장된 SQL로 Statement 생성
        │                                   → operation.bindTo + 나머지 by-name/by-index 바인딩
        │ 아니오 (명명파라미터 비활성)
        ▼
 createStatement(sql) + bindByIndex + bindByName  (네이티브 마커 직접 바인딩)
```

`StatementWrapper`는 `BindTarget` 구현으로, 바인딩 추상화(03장)와 실제 `io.r2dbc.spi.Statement`를 잇는 어댑터다. `bind`/`bindNull`을 그대로 SPI Statement로 위임한다.

## 결과를 받는 다섯 가지 방법

`GenericExecuteSpec`의 매핑 메서드는 "행을 어떤 타입으로 바꿀지"를 정하고 실행 단계(`FetchSpec`)로 넘어간다.

| 메서드 | 매핑 방식 | 반환 |
| --- | --- | --- |
| `map(Function<Readable,R>)` | 행을 직접 함수로 변환 | `RowsFetchSpec<R>` |
| `map(BiFunction<Row,RowMetadata,R>)` | 메타데이터까지 활용 | `RowsFetchSpec<R>` |
| `mapValue(Class<R>)` | 첫 컬럼을 해당 타입으로 | `RowsFetchSpec<R>` |
| `mapProperties(Class<R>)` | `DataClassRowMapper`로 빈/레코드 매핑 | `RowsFetchSpec<R>` |
| `fetch()` | `ColumnMapRowMapper`로 `Map<String,Object>` | `FetchSpec<Map<String,Object>>` |
| `flatMap(Function<Result,Publisher<R>>)` | `Result` 통째로 가공 | `Flux<R>` |

`fetch()`만 `FetchSpec`(= `RowsFetchSpec` + `UpdatedRowsFetchSpec`)을 돌려줘 `rowsUpdated()`도 쓸 수 있다. `then()`은 `fetch().rowsUpdated().then()`으로, 결과를 버리고 완료 신호만 받는다(주로 INSERT/UPDATE/DDL).

`one()`은 `all().singleOrEmpty()`에 `IndexOutOfBoundsException`을 `IncorrectResultSizeDataAccessException`으로 바꾸는 `onErrorMap`을 건다. `first()`는 `all().next()`다.

## 빌더와 방언 해석

`DatabaseClient.create(cf)`는 사실 `builder().connectionFactory(cf).build()`다. `DefaultDatabaseClientBuilder.build()`가 결정하는 두 가지가 동작을 좌우한다.

```java
// DefaultDatabaseClientBuilder.build()
if (bindMarkers == null) {
    if (this.namedParameters) {
        bindMarkers = BindMarkersFactoryResolver.resolve(this.connectionFactory); // 방언 자동 해석
    } else {
        bindMarkers = BindMarkersFactory.anonymous("?");
    }
}
```

- **bindMarkers**: 지정 안 하면 `ConnectionFactory` 메타데이터로 방언을 자동 해석한다(03장). 명명 파라미터를 끄면 익명 `?` 마커를 쓴다.
- **namedParameters**(기본 `true`): 켜져 있으면 `DefaultDatabaseClient`가 `NamedParameterExpander`를 생성해 `:name` 문법을 지원한다.
- **executeFunction**(기본 `Statement::execute`): `Statement` 실행 방식 자체를 교체하는 훅. 드물게 드라이버별 실행 옵션을 끼울 때 쓴다.

## 설계 포인트 / 확장점

- **불변 단계 객체**: 각 스텝이 새 객체를 반환해 스레드 안전·재사용 가능. 빌더 패턴의 가변 변형이 아니라 함수형 파이프라인에 가깝다.
- **StatementFilterFunction**: `filter()`로 실행 직전 `Statement`를 가로채 `fetchSize` 등을 조정하는 확장점. 필터는 체인으로 `andThen` 연결된다.
- **자원 관리의 단일화**: 커넥션 close 결정을 `ConnectionFactoryUtils` 한 곳에 모으고, 콜백에는 close-억제 프록시만 노출. 트랜잭션 참여를 클라이언트가 신경 쓸 필요가 없게 만든다.
- **SqlProvider**: `ResultFunction`이 `SqlProvider`를 구현해 에러 시 SQL을 메시지에 끼울 수 있게 한다.

## 정리

`DatabaseClient`는 "SQL을 무엇으로/어떻게/어떤 타입으로"의 세 단계를 불변 스펙으로 조립하고, 구독 시점에 `Flux.usingWhen`으로 커넥션을 빌려 한 번만 안전하게 반납하는 지연 파이프라인이다. SQL 문자열조차 적용 순간까지 미루며(`ResultFunction`), close-억제 프록시로 커넥션 수명 결정을 `ConnectionFactoryUtils`에 집중시킨다. 실제 바인딩과 트랜잭션 연동은 각각 03·04장으로 이어진다.
