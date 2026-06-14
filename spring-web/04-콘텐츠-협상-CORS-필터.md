# 04. 콘텐츠 협상 · CORS · 필터

## 무엇을 / 왜

서버가 요청을 받아 응답을 돌려주기 전후로 처리해야 하는 **횡단(cross-cutting) 관심사**들이 있다.

- **콘텐츠 협상** — 같은 핸들러가 JSON도, XML도 내보낼 수 있어야 한다. 클라이언트의 `Accept` 헤더(또는 확장자/쿼리)를 보고 어떤 미디어 타입으로 응답할지 정해야 한다. (`web.accept`)
- **CORS** — 브라우저의 동일 출처 정책 때문에, 어떤 출처(origin)의 교차 요청을 허용할지 서버가 명시해야 한다. (`web.cors`)
- **서블릿 필터 인프라** — 인코딩, 로깅, 메서드 오버라이드, ETag 등 서블릿 컨테이너 레벨에서 요청을 가공하는 공통 필터. (`web.filter`)

이 셋은 모두 "MVC/WebFlux 본 처리 바깥에서 요청·응답을 조정"한다는 공통점이 있어 한 장에 묶었다.

## 핵심 타입

```
콘텐츠 협상 (web.accept)
  ┌───────────────────────────┐
  │ ContentNegotiationStrategy │  resolveMediaTypes(req) → List<MediaType>
  └─────────────┬─────────────┘
      ┌─────────┼──────────────┬────────────────────┐
      ▼         ▼              ▼                    ▼
  Header     Parameter      PathExtension(deprecated)  Fixed
  (Accept)   (?format=json)                            (고정)
      └────────────────┬───────────────────┘
                       ▼
            ContentNegotiationManager  (전략들을 묶어 순차 시도)

API 버저닝 (web.accept, 7.0+)
  ApiVersionStrategy : resolveVersion → parseVersion → validateVersion
    └ ApiVersionResolver(header/query/path) + ApiVersionParser(semantic)

CORS (web.cors)
  CorsConfigurationSource ──getCorsConfiguration(req)──► CorsConfiguration
  CorsProcessor.processRequest(config, req, resp) ──► 헤더 추가/거부

필터 (web.filter, 서블릿)
  GenericFilterBean ──► OncePerRequestFilter ──► (Cors/CharacterEncoding/
                                                  ShallowEtag/Forwarded… Filter)
  DelegatingFilterProxy : web.xml 필터 ↔ 스프링 빈 연결
```

### ContentNegotiationStrategy — "무엇으로 응답할까"를 묻다

```java
@FunctionalInterface
public interface ContentNegotiationStrategy {
    List<MediaType> resolveMediaTypes(NativeWebRequest webRequest)
            throws HttpMediaTypeNotAcceptableException;
}
```

전략은 요청에서 **원하는 미디어 타입 목록**을 뽑아낸다(구체성·품질 순 정렬). 구현이 여럿이다.

- `HeaderContentNegotiationStrategy` — `Accept` 헤더 파싱(표준 방식).
- `ParameterContentNegotiationStrategy` — `?format=json` 같은 쿼리 파라미터.
- `FixedContentNegotiationStrategy` — 항상 고정 타입.
- (`PathExtension` 기반은 보안 이슈로 비권장.)

이들을 묶는 `ContentNegotiationManager`는 **자신도 `ContentNegotiationStrategy`**이면서(컴포지트 패턴) 등록된 전략을 순서대로 시도해 첫 결과를 쓴다. 또한 `MediaTypeFileExtensionResolver`도 구현해 미디어타입↔확장자 역매핑을 제공한다. 결과 목록은 02장의 변환기 `canWrite`와 매칭되어 최종 응답 포맷이 결정된다.

```
Accept: application/json, text/*;q=0.5
        │  HeaderContentNegotiationStrategy
        ▼
[application/json, text/*(q=0.5)]   ← 구체성·품질 정렬
        │  변환기 canWrite와 교차
        ▼
JSON 변환기 선택 → application/json 응답
```

### ApiVersionStrategy — API 버저닝 (7.0+)

7.0은 API 버전 협상을 1급으로 들였다(소스: `web/accept/ApiVersionStrategy.java`).

```java
public interface ApiVersionStrategy {
    @Nullable String resolveVersion(HttpServletRequest request);   // 어디서 버전을 읽나
    Comparable<?> parseVersion(String version);                    // 문자열 → 비교 가능 객체
    void validateVersion(@Nullable Comparable<?> requestVersion,   // 필수/지원 검사
                         HttpServletRequest request);
}
```

`ApiVersionResolver`가 버전 출처(헤더 `HeaderApiVersionResolver`, 쿼리 `QueryApiVersionResolver`, 경로 `PathApiVersionResolver`, 미디어타입 파라미터)를 추상화하고, `ApiVersionParser`(예: `SemanticApiVersionParser`)가 `"1.2.0"`을 `Comparable`로 만든다. `DefaultApiVersionStrategy`가 이들을 엮어, 누락 시 `MissingApiVersionException`, 미지원 시 `InvalidApiVersionException`을 던진다. `ApiVersionDeprecationHandler`로 구버전 폐기 경고 헤더도 붙일 수 있다. 같은 추상화가 03장 `RestClient`의 `ApiVersionInserter`(클라이언트가 버전을 주입)와 대칭을 이룬다.

### CORS — CorsConfiguration / CorsProcessor

CORS는 "**무엇을 허용하나**(설정)"와 "**그 설정으로 무엇을 하나**(처리)"를 분리한다.

```java
public interface CorsProcessor {
    boolean processRequest(@Nullable CorsConfiguration configuration,
                           HttpServletRequest request, HttpServletResponse response);
}
```

- `CorsConfiguration` — 허용 출처/메서드/헤더, credentials, `maxAge` 등을 담는 설정 객체. `checkOrigin`/`checkHttpMethod`/`checkHeaders` 같은 검증 메서드와, 두 설정을 합치는 `combine(other)`, 관대한 기본값을 적용하는 `applyPermitDefaultValues()`를 제공한다.
- `CorsConfigurationSource` — 요청별로 적용할 `CorsConfiguration`을 고른다. `UrlBasedCorsConfigurationSource`가 URL 패턴별 매핑을 제공.
- `DefaultCorsProcessor` — 실제 처리기. 프리플라이트(OPTIONS)면 허용 메서드/헤더를 검증해 응답 헤더를 채우고, 단순 요청이면 `Access-Control-Allow-Origin` 등을 붙인다. 거부 시 `false`를 반환하고 403 처리. `PreFlightRequestHandler`가 프리플라이트 전용 분기다.

이 컴포넌트는 MVC의 `HandlerMapping`이 호출하지만, 서블릿 필터(`CorsFilter`)로도 쓸 수 있어 디스패처 진입 전에 처리 가능하다. 리액티브 측은 `web.cors.reactive`에 대칭 구현(`CorsProcessor`가 `ServerWebExchange` 기반)이 있다.

### 서블릿 필터 인프라 — web.filter

서블릿 `Filter`는 디스패처보다 바깥에서 도는 가공 지점이다. `spring-web`은 빈으로 관리되는 필터 베이스를 제공한다.

```
GenericFilterBean              : Filter + 스프링 빈 라이프사이클/환경 인식
  └ OncePerRequestFilter       : 디스패치당 정확히 1회 실행 보장
       ├ CharacterEncodingFilter   : 요청 인코딩 강제
       ├ CorsFilter                : 위 CorsProcessor를 필터로
       ├ ShallowEtagHeaderFilter   : 응답 바디 해시로 ETag/304
       ├ ForwardedHeaderFilter     : X-Forwarded-* 반영
       ├ HiddenHttpMethodFilter    : _method 파라미터로 PUT/DELETE 흉내
       ├ FormContentFilter         : PUT/PATCH의 폼 바디 파싱
       └ RequestContextFilter, ServerHttpObservationFilter …
```

**`OncePerRequestFilter`**가 핵심 베이스다(소스: `web/filter/OncePerRequestFilter.java`). 서블릿은 forward/include/async 디스패치로 같은 필터를 여러 번 호출할 수 있는데, 이 클래스는 요청 속성(`<filterName>.FILTERED`)에 플래그를 심어 **디스패치당 1회**만 `doFilterInternal`이 돌게 보장한다.

```java
boolean hasAlreadyFiltered = request.getAttribute(attrName) != null;
if (skipDispatch(req) || shouldNotFilter(req)) {
    filterChain.doFilter(request, response);      // 이 필터 건너뛰기
}
else if (hasAlreadyFiltered) {
    filterChain.doFilter(request, response);      // 중복 실행 방지
}
else {
    request.setAttribute(attrName, TRUE);
    try { doFilterInternal(httpReq, httpResp, filterChain); }   // 본 처리 1회
    finally { request.removeAttribute(attrName); }
}
```

**`DelegatingFilterProxy`**는 다른 축의 문제를 푼다. `web.xml`/서블릿 컨테이너에 등록되는 필터는 스프링 컨텍스트 밖에서 인스턴스화되는데, 실제 로직은 스프링 빈(예: Spring Security의 `springSecurityFilterChain`)으로 두고 싶다. 이 프록시는 컨테이너에 등록되되, 첫 호출 시 `WebApplicationContext`에서 같은 이름의 빈을 찾아(`initDelegate`) 모든 `doFilter`를 위임한다. 컨테이너 필터와 스프링 빈을 잇는 다리다.

## 동작 흐름 — 필터 → 협상 → 응답

서블릿 요청 하나가 이 장의 컴포넌트들을 어떻게 거치는지 통합해 보면:

```
HTTP 요청
  │
  ▼  서블릿 필터 체인 (web.filter)
[CharacterEncodingFilter] → [ForwardedHeaderFilter] → [CorsFilter?] → …
  │  (각 OncePerRequestFilter는 1회만)
  ▼
DispatcherServlet (spring-webmvc)
  │
  ├─ CORS 사전검사: HandlerMapping이 CorsConfigurationSource 조회
  │     → DefaultCorsProcessor.processRequest(config, req, resp)
  │        (프리플라이트면 여기서 종료)
  │
  ├─ 핸들러 실행 → 반환값(객체)
  │
  ▼  응답 작성 직전: 콘텐츠 협상
ContentNegotiationManager.resolveMediaTypes(req) → [application/json, …]
  │  변환기 canWrite와 교차 (02장)
  ▼
선택된 MediaType으로 바디 직렬화 → 응답
```

콘텐츠 협상과 CORS는 디스패처 내부에서, 필터는 그 바깥에서 동작한다는 위치 관계가 핵심이다.

## 핵심 메서드

- `ContentNegotiationStrategy.resolveMediaTypes` — 요청 → 원하는 미디어타입 목록. 협상의 단일 계약.
- `ContentNegotiationManager.getStrategy(type)` — 컴포지트에서 특정 전략을 꺼내 재구성. MVC 설정이 활용.
- `CorsProcessor.processRequest` — 설정과 요청을 받아 응답 헤더를 채우거나 거부(`false`). 프리플라이트/단순 요청 분기 포함.
- `CorsConfiguration.combine` / `applyPermitDefaultValues` — 전역+로컬 CORS 설정 병합, 기본 허용값 적용.
- `OncePerRequestFilter.doFilterInternal` — 중복 실행을 막은 안전한 필터 확장점.
- `DelegatingFilterProxy.initDelegate` — 컨테이너 필터를 스프링 빈으로 잇는 지연 바인딩.

## 설계 포인트 / 확장점

- **전략 + 컴포지트**: 협상은 여러 `ContentNegotiationStrategy`를 `ContentNegotiationManager`가 순차 시도하는 컴포지트로 조립된다. 새 협상 방식 추가가 쉽다.
- **설정/처리 분리(CORS)**: `CorsConfigurationSource`(무엇을 허용)와 `CorsProcessor`(어떻게 적용)를 나눠, 같은 처리기를 다양한 설정 소스와 조합한다.
- **클라이언트/서버 대칭**: API 버저닝은 서버 `ApiVersionStrategy`와 클라이언트 `ApiVersionInserter`(03장)가 대칭. 한쪽 개념으로 양쪽을 이해할 수 있다.
- **1회 실행 보장**: `OncePerRequestFilter`가 서블릿 디스패치 다중성을 흡수해 필터 작성자의 부담을 없앤다.
- **확장점**: 커스텀 `ContentNegotiationStrategy`/`ApiVersionResolver`, `CorsConfigurationSource`, `OncePerRequestFilter` 상속이 표준 확장 경로다.

## 정리

이 장은 본 처리 바깥에서 요청·응답을 조정하는 세 인프라를 다뤘다. `ContentNegotiationStrategy`/`ContentNegotiationManager`는 `Accept` 등으로부터 응답 미디어타입을 결정해 02장 변환기와 맞물리고, 7.0의 `ApiVersionStrategy`가 버전 협상을 더한다. `web.cors`는 `CorsConfiguration`(설정)과 `CorsProcessor`(처리)를 분리해 교차 출처 정책을 적용한다. `web.filter`는 `OncePerRequestFilter`(1회 실행 보장)와 `DelegatingFilterProxy`(컨테이너↔빈 연결)를 축으로 서블릿 레벨 공통 가공을 제공한다.
