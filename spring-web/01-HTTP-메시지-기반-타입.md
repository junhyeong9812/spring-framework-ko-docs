# 01. HTTP 메시지 기반 타입

## 무엇을 / 왜

웹 프레임워크가 HTTP를 다루려면 먼저 **HTTP를 자바 타입으로 모델링**해야 한다. "헤더란 무엇인가", "POST는 어떻게 표현하나", "`application/json`을 어떻게 비교하나", "200과 404를 어떻게 분기하나" — 이 어휘를 한 곳에 정의해야 서버(`spring-webmvc`/`spring-webflux`)와 클라이언트(`RestClient`)가 같은 말을 쓴다.

`org.springframework.http` 패키지가 바로 그 어휘 사전이다. 이 패키지는 서블릿/리액티브, 서버/클라이언트 어디에도 종속되지 않는 **순수 HTTP 도메인 타입**만 담는다. 이 장은 그 핵심 타입들의 설계 의도를 짚는다.

## 핵심 타입

```
                        ┌──────────────┐
                        │  HttpMessage  │  getHeaders() : HttpHeaders
                        └──────┬───────┘
              ┌────────────────┴─────────────────┐
              ▼                                   ▼
   ┌───────────────────┐               ┌────────────────────┐
   │ HttpInputMessage   │               │ HttpOutputMessage   │
   │  getBody():InputStream             │  getBody():OutputStream
   └───────────────────┘               └────────────────────┘
   (서버=요청 읽기 / 클라이언트=응답 읽기)  (서버=응답 쓰기 / 클라이언트=요청 쓰기)

   ┌───────────────────┐
   │ HttpRequest        │ extends HttpMessage : getMethod(), getURI()
   └───────────────────┘

   값 타입(value type) 묶음
   ┌──────────────┬──────────────┬──────────────┬──────────────┐
   │ HttpHeaders   │ HttpMethod    │ MediaType     │ HttpStatusCode│
   │ (헤더 컬렉션)  │ (메서드)       │ (MimeType+q)  │ (상태 코드)    │
   └──────────────┴──────────────┴──────────────┴──────────────┘

   바디를 묶은 컨테이너
   ┌──────────────────────────────────────────────────────────┐
   │ HttpEntity<T>  ──►  RequestEntity<T>   (메서드+URL 추가)     │
   │   (헤더+바디)   ──►  ResponseEntity<T>  (상태 코드 추가)      │
   └──────────────────────────────────────────────────────────┘
```

### HttpMessage 삼형제 — 메시지의 골격

`HttpMessage`는 "헤더를 가진 무언가"라는 최소 계약이다. 여기서 두 갈래로 갈린다.

- `HttpInputMessage` — `InputStream getBody()`. **읽을 수 있는** 메시지. 서버에선 들어온 요청, 클라이언트에선 받은 응답.
- `HttpOutputMessage` — `OutputStream getBody()`. **쓸 수 있는** 메시지. 서버에선 내보낼 응답, 클라이언트에선 보낼 요청.

이 두 인터페이스는 02장의 `HttpMessageConverter.read(...)`/`write(...)` 시그니처에 그대로 등장한다. 변환기는 "어떤 채널인지"는 몰라도 "읽을 수 있는 메시지 / 쓸 수 있는 메시지"라는 추상만 알면 동작한다. 이것이 서버·클라이언트 코드 재사용의 핵심 이음매다.

### HttpHeaders — 7.0에서 달라진 헤더 컨테이너

`HttpHeaders`는 대소문자 무시 다중값 헤더 맵이다. 다만 **7.0부터 더 이상 `MultiValueMap`을 직접 구현하지 않는다**(소스 주석 명시). 대신 내부에 헤더 저장소를 감싸고, 도메인 특화 접근자를 제공한다.

```java
HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.APPLICATION_JSON);  // "Content-Type: application/json"
headers.setBearerAuth(token);                         // "Authorization: Bearer ..."
MediaType ct = headers.getContentType();              // 파싱된 타입으로 되돌려 받음
long len = headers.getContentLength();
```

핵심은 단순 문자열 맵이 아니라 **타입 안전한 접근자**(`setContentType`, `getAccept`, `setCacheControl`, `setRange` …)를 200개 넘게 제공한다는 점이다. 읽기 전용이 필요하면 `ReadOnlyHttpHeaders`가 캐싱과 함께 불변 뷰를 준다. `EmptyHttpHeaders`/`HttpHeaders.EMPTY` 상수도 있다.

### HttpMethod — enum이 아니라 final class

```java
public final class HttpMethod implements Comparable<HttpMethod>, Serializable {
    public static final HttpMethod GET = new HttpMethod("GET");
    ...
}
```

`HttpMethod`는 6.0부터 **enum이 아니라 `final class`**다. 표준 메서드는 상수로 두되, `HttpMethod.valueOf("PROPFIND")`처럼 **표준에 없는 확장 메서드**(WebDAV 등)도 동등하게 표현할 수 있어야 했기 때문이다. enum이면 불가능한 개방성이다.

### MediaType — MimeType + 품질(q) 파라미터

```java
public class MediaType extends MimeType implements Serializable { ... }
```

`MediaType`은 `spring-core`의 `MimeType`(타입/서브타입/파라미터)을 상속해 HTTP 특화 개념을 더한다. 콘텐츠 협상의 핵심인 **`q` 품질값**, 그리고 매칭 연산이 그 핵심이다.

- `includes(other)` — `application/*`가 `application/json`을 **포함**하는가 (와일드카드 포용, 비대칭).
- `isCompatibleWith(other)` — 양방향 호환 여부.
- `MediaType.sortBySpecificityAndQuality(...)` — 구체성→품질 순 정렬. Accept 헤더 협상의 기반.

02장 `AbstractHttpMessageConverter.canRead/canWrite`가 바로 이 `includes`/`isCompatibleWith`로 "이 변환기가 이 미디어 타입을 처리할 수 있나"를 판정한다.

### HttpStatusCode / HttpStatus — sealed 인터페이스

```java
public sealed interface HttpStatusCode extends Serializable
        permits DefaultHttpStatusCode, HttpStatus {
    boolean is1xxInformational();
    boolean is2xxSuccessful();
    ...
}
```

상태 코드도 `HttpMethod`와 같은 고민을 푼다. `HttpStatus`는 표준 코드를 담은 enum이지만, 표준에 없는 코드(예: 299)는 `DefaultHttpStatusCode`로 표현된다. 둘 다 `HttpStatusCode` **sealed 인터페이스**를 구현하므로 `is2xxSuccessful()` 같은 계열 판정을 코드 숫자를 직접 비교하지 않고 할 수 있다. 클라이언트의 `onStatus(HttpStatusCode::is4xxClientError, ...)` 같은 술어가 여기에 기댄다.

### HttpEntity 계층 — 헤더와 바디를 한 덩어리로

`HttpEntity<T>`는 **헤더 + 바디**를 묶은 불변 컨테이너다. 바디 타입 `T`는 변환 전 자바 객체(예: `String`, `User`)다.

```java
HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.TEXT_PLAIN);
HttpEntity<String> entity = new HttpEntity<>("Hello World", headers);
```

여기서 두 방향으로 확장된다.

- `RequestEntity<T>` — `HttpMethod` + 대상 `URI`를 추가. **클라이언트 요청 한 건을 통째로** 담는다. `RestTemplate.exchange(requestEntity, ...)`에 그대로 넘긴다.
- `ResponseEntity<T>` — `HttpStatusCode`를 추가. **서버 응답 / 클라이언트가 받은 응답**을 담는다. 컨트롤러에서 `return ResponseEntity.ok().header(...).body(...)` 빌더로 응답을 조립하는 그 타입이다.

```
HttpEntity<T>  =  헤더 + 바디
   │
   ├─ RequestEntity<T>  = + method + URI   (요청 디스크립터)
   └─ ResponseEntity<T> = + statusCode     (응답 디스크립터)
```

### ProblemDetail — RFC 9457 오류 표현

`ProblemDetail`은 RFC 9457(구 7807) "Problem Details for HTTP APIs"를 구현한다. `type`/`title`/`status`/`detail`/`instance` + 확장 프로퍼티를 담아 `application/problem+json`으로 직렬화된다. `ErrorResponse`(모듈 루트의 인터페이스)와 `ErrorResponseException`이 이를 감싸 예외→표준 오류 응답 변환의 기반이 된다. JSON 직렬화는 02장의 `ProblemDetailJacksonMixin`이 담당한다.

### 그 밖의 값 타입

- `ContentDisposition` — `Content-Disposition` 헤더 파싱/빌드(파일명, `filename*` 인코딩). 멀티파트(05장)와 파일 다운로드에서 사용.
- `CacheControl` — `Cache-Control` 디렉티브 빌더(`maxAge`, `noStore`, `staleWhileRevalidate` …).
- `ETag` — 엔티티 태그 파싱(약한/강한 비교). `ShallowEtagHeaderFilter`(04장)가 활용.
- `HttpRange` — `Range` 헤더 → 바이트 범위. `ResourceRegionHttpMessageConverter`가 부분 전송에 사용.
- `HttpCookie` / `ResponseCookie` — 요청/응답 쿠키(후자는 `Max-Age`, `Secure`, `SameSite` 속성 포함).

## 동작 흐름 — 변환기가 메시지 타입을 어떻게 쓰는가

`http` 패키지 타입은 그 자체로 동작하기보다 **다른 컴포넌트의 어휘로 소비**된다. 대표 흐름은 서버가 응답 바디를 쓰는 경로다.

```
컨트롤러가 ResponseEntity<User> 반환
        │
        ▼
프레임워크가 상태/헤더를 응답에 반영, 바디(User)를 변환 위임
        │
        ▼  write(user, MediaType.APPLICATION_JSON, outputMessage)
┌──────────────────────────────┐
│ HttpMessageConverter (02장)   │
│   ├ canWrite(User, json)?     │  ← MediaType.includes/isCompatibleWith
│   └ outputMessage.getHeaders()│  ← HttpOutputMessage = HttpMessage
│     .setContentType(json)     │
│     outputMessage.getBody()   │  ← OutputStream으로 JSON 기록
└──────────────────────────────┘
```

이처럼 1장의 타입들은 02장(변환), 03장(클라이언트), 06장(리액티브)에서 계속 재등장한다. 먼저 이 어휘를 익혀두면 이후 장이 훨씬 쉽게 읽힌다.

## 핵심 메서드

- `HttpMessage.getHeaders()` — 모든 메시지의 단일 진입점. 변환기/필터가 헤더를 읽고 쓰는 통로.
- `MediaType.includes()` / `isCompatibleWith()` — 협상·변환기 매칭의 판정 연산. 와일드카드 비대칭성(`includes`)과 대칭성(`isCompatibleWith`)을 구분해 쓴다.
- `HttpStatusCode.is2xxSuccessful()` 등 — 코드 숫자를 노출하지 않고 계열을 판정. 클라이언트 상태 핸들러 술어의 기반.
- `ResponseEntity.status(code).headers(h).body(t)` — 응답 디스크립터를 fluent하게 조립. 빌더가 불변 인스턴스를 만든다.

## 설계 포인트 / 확장점

- **채널 독립성**: `HttpInputMessage`/`HttpOutputMessage`라는 최소 추상이 서버/클라이언트 코드 공유를 가능케 한다. 같은 변환기가 양쪽에서 동작하는 근거.
- **enum 탈피로 얻은 개방성**: `HttpMethod`/`HttpStatusCode`를 enum이 아닌 (sealed)클래스/인터페이스로 두어 비표준 값까지 동일 타입으로 표현한다.
- **값 타입의 자기완결성**: `MediaType`, `CacheControl`, `ContentDisposition` 등은 파싱·비교·빌드를 스스로 책임진다. 헤더 문자열 가공 로직이 흩어지지 않는다.
- **확장점**: `HttpHeaders`는 임의 헤더도 일반 맵 접근으로 다룰 수 있어 표준 외 헤더를 막지 않는다.

## 정리

`org.springframework.http`는 HTTP를 자바 타입으로 옮긴 **공용 어휘 사전**이다. `HttpMessage` 삼형제가 채널 독립적 골격을 세우고, `HttpHeaders`·`HttpMethod`·`MediaType`·`HttpStatusCode` 같은 값 타입이 헤더·메서드·미디어타입·상태를 자기완결적으로 모델링하며, `HttpEntity` 계층이 헤더와 바디를 한 덩어리로 묶는다. 이 어휘 위에서 02장의 변환, 03장의 클라이언트, 06장의 리액티브 토대가 모두 같은 말을 쓰게 된다.
