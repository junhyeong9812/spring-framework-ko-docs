# 03 — namedparam: 이름 기반 파라미터와 SQL 파싱

## 무엇을 / 왜

위치 기반 `?` 파라미터는 파라미터가 많아지면 순서를 세느라 실수하기 쉽고, 중간에 컬럼을 추가하면 인덱스가 밀린다. `org.springframework.jdbc.core.namedparam` 패키지는 `?` 대신 `:name` 형태의 **이름 기반 파라미터**를 쓰게 해준다. 이 챕터는 `NamedParameterJdbcTemplate`이 어떻게 `:name`을 `?`로 변환하고 값 배열을 만들어 저수준 `JdbcTemplate`에 넘기는지, 그리고 IN 절을 어떻게 자동 확장하는지를 다룬다.

핵심은 **JDBC 드라이버는 `:name`을 모른다**는 사실이다. 따라서 이름 기반 파라미터는 순수하게 Spring 계층에서 실행 직전에 `?`로 치환되고, 이름→값 매핑은 위치 배열로 평탄화된다.

## 핵심 타입

```
┌──────────────────────────── NamedParameterJdbcTemplate ───────────────────────┐
│  JdbcOperations classicJdbcTemplate   ← 감싸고 있는 저수준 템플릿              │
│  ConcurrentLruCache<String,ParsedSql> parsedSqlCache  ← SQL 파싱 결과 캐시(256)│
│                                                                               │
│  query(sql, paramSource, rowMapper)                                           │
│     └─ getPreparedStatementCreator(sql, paramSource)                          │
│            → getJdbcOperations().query(psc, rowMapper)   ← 위임               │
└───────────────────────────────────────────────────────────────────────────────┘
        │ 사용                              │ 사용
        ▼                                   ▼
┌──────────────────────┐        ┌──────────────────────────────┐
│ SqlParameterSource    │        │ NamedParameterUtils (정적)    │
│  hasValue(name)       │        │  parseSqlStatement → ParsedSql│
│  getValue(name)       │        │  substituteNamedParameters    │
│  getSqlType(name)     │        │  buildValueArray              │
└──────────────────────┘        └──────────────────────────────┘
   ▲          ▲          ▲
   │          │          │
 MapSql..  BeanProperty.. SimpleProperty..   (값 공급원의 다양한 구현)
```

### SqlParameterSource — 값 공급 추상화

이름으로 값을 조회하는 전략 인터페이스다. 핵심 메서드는 `hasValue(name)`, `getValue(name)`, `getSqlType(name)`. 주요 구현:

- **`MapSqlParameterSource`**: `Map<String,Object>` 기반. `addValue("id", 3)` 체이닝 가능.
- **`BeanPropertySqlParameterSource`**: JavaBean 프로퍼티를 파라미터로. `:firstName` → `getFirstName()`.
- **`SimplePropertySqlParameterSource`**: 레코드 컴포넌트/필드까지 포괄(`JdbcClient`가 `paramSource(객체)`에서 사용).
- **`EmptySqlParameterSource`**: 파라미터 없는 경우의 싱글턴.

### ParsedSql — 파싱 결과

`:name`의 위치와 이름 목록, 파라미터 개수를 담은 불변 표현. 파싱은 비용이 있으므로 원본 SQL 문자열을 키로 `ConcurrentLruCache`(기본 256개)에 캐싱한다. `setCacheLimit(0)`이면 캐싱하지 않고 매번 파싱한다.

## 동작 흐름: 이름 기반 쿼리 한 번

`namedTemplate.query("SELECT * FROM t WHERE id = :id AND status IN (:states)", source, rowMapper)`가 호출되면:

```
1. getParsedSql(sql)
      └─ 캐시 조회 → 없으면 NamedParameterUtils.parseSqlStatement(sql)
         → ParsedSql { names=[id, states], indexes=[...] }

2. getPreparedStatementCreatorFactory(parsedSql, paramSource)
      └─ substituteNamedParameters(parsedSql, paramSource)
         → "SELECT * FROM t WHERE id = ? AND status IN (?, ?, ?)"
            ▲ :id → ?,  :states(컬렉션) → 원소 수만큼 ?, ?, ? 로 확장

3. buildValueArray(parsedSql, paramSource, null)
      └─ names 순서대로 source.getValue(name) 평탄화
         → [3, "A", "B", "C"]   (IN 절 컬렉션은 원소들로 펼침)

4. pscf.newPreparedStatementCreator(values)  →  PreparedStatementCreator

5. classicJdbcTemplate.query(psc, rowMapper)   ← 저수준 템플릿으로 위임
```

즉 `NamedParameterJdbcTemplate`은 **실행 엔진이 아니라 번역기**다. 무거운 일은 모두 `NamedParameterUtils`(파싱/치환)와 `PreparedStatementCreatorFactory`(PSC 생성)가 하고, 실제 JDBC 실행은 감싸고 있는 `JdbcTemplate`에 넘긴다.

## 핵심 메서드

### parseSqlStatement — 안전한 토크나이저

```java
private static final String[] START_SKIP = {"'", "\"", "--", "/*", "`"};
private static final String[] STOP_SKIP  = {"'", "\"", "\n", "*/", "`"};
```

파싱은 단순 문자열 치환이 아니다. 문자열 리터럴(`'...'`), 식별자 인용(`` `...` ``), 한 줄/여러 줄 주석 안에 있는 `:something`은 파라미터가 **아니므로** `skipCommentsAndQuotes`로 건너뛴다. 이렇게 해야 `'time::stamp'` 같은 리터럴이나 PostgreSQL의 `::` 캐스트를 파라미터로 오인하지 않는다. `:` 뒤 이름의 경계는 `PARAMETER_SEPARATORS`(`"':&,;()|=+-*%/\<>^` 등) 문자로 판정한다.

### substituteNamedParameters — IN 절 확장

치환의 백미는 컬렉션 처리다. 값이 `Iterable`이면 원소 수만큼 `?`를 만들고 `, `로 잇는다 (`NamedParameterUtils.substituteNamedParameters`).

```java
if (value instanceof Iterable<?> iterable) {
    for (Object entryItem : iterable) {
        if (k > 0) actualSql.append(", ");
        if (entryItem instanceof Object[] expressionList) {
            actualSql.append('(');   // (name, age) IN ((?, ?), (?, ?)) 형태의 표현식 리스트
            ...
        }
        else {
            actualSql.append('?');
        }
    }
}
```

덕분에 `WHERE status IN (:states)`에 3원소 리스트를 주면 자동으로 `IN (?, ?, ?)`이 된다. 주석은 표현식 리스트(`(name, age) IN (('John',35),('Ann',50))`)도 지원하지만, 리스트는 비어 있으면 안 되고 100개 이하를 권장한다고 명시한다(벤더 의존적).

### buildValueArray — 이름 순서대로 평탄화

`ParsedSql`의 이름 등장 순서대로 `SqlParameterSource`에서 값을 꺼내 `Object[]`로 만든다. IN 절 컬렉션은 원소들로 펼쳐지므로, 치환된 `?` 개수와 값 배열 길이가 정확히 일치한다.

## 설계 포인트 / 확장점

- **데코레이터 + 위임**: `NamedParameterJdbcTemplate`은 `JdbcOperations`를 감싸기만 한다. 생성자에 기존 `JdbcTemplate`을 주면 그 설정(fetchSize 등)을 그대로 재사용한다. `getJdbcTemplate()`으로 내부 템플릿에 직접 접근 가능.
- **파싱 캐시**: 같은 SQL 문자열을 반복 실행하는 일반적 패턴에서 파싱 비용을 한 번만 치른다.
- **타입 정보 동반**: `SqlParameterSource.getSqlType(name)`으로 값뿐 아니라 JDBC 타입까지 지정할 수 있어, `NULL` 바인딩이나 특수 타입에서 드라이버 모호성을 없앤다.
- **배치 지원**: `batchUpdate(sql, SqlParameterSource[])`는 첫 원소로 한 번만 파싱/PSC 구성을 하고, 각 원소마다 `buildValueArray`로 값만 갈아 끼운다.

## 정리

`NamedParameterJdbcTemplate`은 JDBC가 이해하지 못하는 `:name` 문법을 실행 직전에 `?`로 번역하는 어댑터다. `NamedParameterUtils`가 주석/리터럴을 피해 안전하게 파싱하고, IN 절 컬렉션을 자동으로 펼치며, 이름 순서대로 값 배열을 만든다. 무거운 JDBC 실행은 감싸고 있는 `JdbcTemplate`이 그대로 수행한다. 다음 챕터는 이 두 템플릿을 통합해 유창한 API로 감싼 `JdbcClient`와, 메타데이터로 SQL을 자동 생성하는 도구들을 본다.
