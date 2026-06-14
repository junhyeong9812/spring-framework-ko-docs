# 07 — Mock 객체와 테스트 유틸리티

## 무엇을 / 왜

앞선 장들의 화려한 기능 — MockMvc, 트랜잭션 롤백, 컨텍스트 캐싱 — 은 모두 더 낮은 층의 **Mock 객체**와 **반사(reflection) 유틸리티** 위에 서 있다. 서블릿 컨테이너 없이 컨트롤러를 실행하려면 `HttpServletRequest`의 가짜 구현이 필요하고, `private` 필드를 검증하려면 캡슐화를 우회하는 도구가 필요하다.

이 장은 `spring-test`의 "토대"를 모은다. (1) `org.springframework.mock.*`의 인프라 Mock 군, (2) `org.springframework.test.util/json`의 반사·단언 유틸리티, (3) GraalVM 네이티브 이미지를 위한 AOT 테스트 처리. 화려하지 않지만 위 모든 기능이 실제로 동작하게 만드는 부품들이다.

소스: `spring-test/src/main/java/org/springframework/mock/`, `.../test/util/`, `.../test/json/`, `.../test/context/aot/`

## 핵심 타입 — Mock 객체 군

```
org.springframework.mock
├── web                  ── Servlet API 의 가짜 구현 (MockMvc 의 입출력)
│     MockHttpServletRequest / MockHttpServletResponse
│     MockHttpSession / MockServletContext / MockFilterChain
│     MockCookie / MockMultipartFile / MockPart / MockAsyncContext ...
│
├── env                  ── 환경/프로퍼티 Mock
│     MockEnvironment      (setProperty/withProperty 로 테스트용 프로퍼티)
│     MockPropertySource
│
└── http                 ── HTTP 메시지/커넥터 Mock
      MockHttpInputMessage / MockHttpOutputMessage
      client.MockClientHttpRequest / MockClientHttpResponse
      client.reactive.* / server.reactive.*   (반응형 변형)
```

| 타입 | 역할 |
|------|------|
| `MockHttpServletRequest` / `MockHttpServletResponse` | Servlet API의 완전한 인메모리 구현. `MockMvc`가 실제 `DispatcherServlet`에 흘려보내는 요청/응답이 바로 이것(6장). |
| `MockServletContext` / `MockFilterChain` | 서블릿 컨테이너·필터 체인의 가짜. 컨테이너 없이 웹 파이프라인을 구동. |
| `MockEnvironment` / `MockPropertySource` | `ConfigurableEnvironment` 구현. `@TestPropertySource` 없이도 코드로 프로퍼티를 주입해 환경 의존 코드를 테스트. |
| `MockClientHttpResponse` 등 | 클라이언트 HTTP 메시지의 가짜. `MockRestServiceServer`(6장)와 메시지 컨버터 테스트의 재료. |

이들은 단순하지만 **Servlet/HTTP 스펙을 충실히 구현**한다. 예컨대 `MockHttpServletResponse`는 상태 코드, 헤더, 쿠키, 본문 버퍼, 문자 인코딩, committed 여부까지 실제 컨테이너처럼 추적한다 — 그래야 `MockMvc`의 단언이 의미를 갖는다.

## 핵심 타입 — 테스트 유틸리티

```
org.springframework.test
├── util
│     ReflectionTestUtils   ── private 필드/메서드 set/get/invoke
│     AopTestUtils          ── 프록시에서 실제 target 빈 추출
│     AssertionErrors       ── fail/assertTrue/assertEquals (프레임워크 중립)
│     JsonPathExpectationsHelper / XpathExpectationsHelper  ── JSON·XML 단언
│     JsonExpectationsHelper / XmlExpectationsHelper
│     TestSocketUtils       ── 비어 있는 TCP 포트 탐색
│     ExceptionCollector    ── 여러 단언 실패를 모아 한 번에 보고
│
└── json
      JsonContent / JsonComparator / JsonCompareMode  ── JSON 비교 단언
```

| 타입 | 역할 |
|------|------|
| `ReflectionTestUtils` | `private`/`protected` 필드·메서드에 접근. ORM 도메인 엔티티나 DI된 비공개 필드를 테스트에서 set/get/invoke. 정적 멤버도 지원. |
| `AopTestUtils` | AOP 프록시로 감싸인 빈에서 *실제 target* 객체를 꺼낸다. 프록시 뒤 상태를 검증할 때 필수. |
| `JsonPathExpectationsHelper` / `XpathExpectationsHelper` | JSONPath/XPath 식으로 응답 본문을 단언. MockMvc·WebTestClient의 `jsonPath()`/`xpath()` 단언이 이걸 재사용한다. |
| `AssertionErrors` | 특정 테스트 프레임워크에 묶이지 않은 단언 헬퍼. MockMvc 단언이 JUnit/TestNG 어디서든 동작하게 하는 토대. |

## 동작 흐름 1 — ReflectionTestUtils로 비공개 상태 다루기

ORM 엔티티는 보통 `private` 필드 + 세터 없음이고, Spring DI도 `private` 필드에 직접 주입한다. 이런 객체를 테스트에서 조작하려면 캡슐화를 우회해야 한다.

```
ReflectionTestUtils.setField(entity, "id", 42L)
   → ReflectionUtils 로 "id" 필드 탐색 → makeAccessible → set

ReflectionTestUtils.getField(entity, "id")          → 값 읽기
ReflectionTestUtils.invokeMethod(bean, "init")      → 비공개 메서드 호출
ReflectionTestUtils.invokeSetterMethod(bean, "name", "x")  → 세터 규약 기반 호출
ReflectionTestUtils.setField(SomeClass.class, "COUNTER", 0)  → 정적 필드
```

내부적으로 `spring-core`의 `ReflectionUtils`에 위임해 필드/메서드를 찾고 `makeAccessible`로 접근 제한을 푼다. 세터/게터 변형(`invokeSetterMethod`/`invokeGetterMethod`)은 JavaBean 명명 규약(`setX`/`getX`)을 따른다. AOP 프록시 대상이면 `AopTestUtils.getUltimateTargetObject`로 실제 객체를 먼저 꺼낸 뒤 조작한다.

## 동작 흐름 2 — AOT 테스트 처리 (네이티브 이미지)

GraalVM 네이티브 이미지는 런타임 리플렉션·동적 빈 정의를 제한한다. 그래서 Spring은 빌드 시점(AOT)에 컨텍스트 초기화 코드를 **미리 생성**해 둔다. 테스트도 마찬가지로, 빌드 때 각 테스트의 `MergedContextConfiguration`별로 `ApplicationContextInitializer`를 생성해 둔다.

```
[빌드 타임 — AOT 처리]
 TestContextAotGenerator
   ├─ TestClassScanner 로 모든 테스트 클래스 탐색
   ├─ 각 테스트의 MergedContextConfiguration 산출 (2장)
   ├─ ApplicationContextAotGenerator 로 컨텍스트 초기화 코드 생성
   │     → AotTestContextInitializersCodeGenerator
   ├─ AotTestAttributes (빌드 시 결정된 키-값) 코드 생성
   └─ RuntimeHints 등록 (리플렉션/프록시/리소스 힌트)

[런타임 — 네이티브 이미지 실행]
 DefaultCacheAwareContextLoaderDelegate.loadContext(key)
   if key instanceof AotMergedContextConfiguration:
      → AotTestContextInitializers.getContextInitializer(testClass)
      → 미리 생성된 initializer 로 컨텍스트 구성 (리플렉션 없이)
```

`AotTestContextInitializers`(런타임)는 빌드 때 생성된 초기화기 맵을 들고, `AotDetector.useGeneratedArtifacts()`가 참이고 해당 테스트 클래스가 지원될 때 그 초기화기를 돌려준다(2장의 `loadContextInAotMode` 분기). `DisabledInAotMode`는 AOT에서 동작 불가한 테스트를 비활성화하는 조건이고, `AotTestExecutionListener`는 AOT 처리에 참여하려는 리스너용 마커다.

## 핵심 메서드

- **`ReflectionTestUtils.setField/getField/invokeMethod`**: 인스턴스/정적 멤버 모두 지원. `makeAccessible`로 `private`·`protected` 접근을 풀어, 세터 없는 엔티티나 DI 전용 비공개 필드를 테스트에서 직접 다룬다.
- **`AopTestUtils.getTargetObject` / `getUltimateTargetObject`**: 전자는 한 겹, 후자는 중첩 프록시를 모두 벗겨 최종 target을 반환. `@Transactional`·AOP가 적용된 빈의 실제 내부 상태를 검증할 때 쓴다.
- **`MockHttpServletResponse`의 상태 추적**: 상태 코드/헤더/쿠키/본문/인코딩/`committed`를 컨테이너처럼 관리해, `MockMvc`의 `status()`/`header()`/`content()` 단언이 실제 컨테이너와 동일한 의미를 갖게 한다.
- **`MockEnvironment.withProperty(...)`**: fluent하게 프로퍼티를 설정한 `ConfigurableEnvironment`를 만들어, 컨텍스트 없이도 `Environment` 의존 컴포넌트를 단위 테스트한다.
- **`TestContextAotGenerator.processAheadOfTime(...)`**: 테스트 스위트 전체를 훑어 네이티브 이미지용 컨텍스트 초기화 코드·런타임 힌트를 생성하는 빌드 타임 진입점.

## 설계 포인트 / 확장점

- **스펙 충실도**: Mock 객체가 단순 stub이 아니라 Servlet/HTTP 스펙을 충실히 구현하기에, 그 위의 MockMvc/WebTestClient 통합 테스트가 실제와 가까운 신뢰도를 갖는다.
- **프레임워크 중립 단언**: `AssertionErrors`가 JUnit/TestNG에 묶이지 않으므로, MockMvc·WebTestClient 단언이 어느 테스트 프레임워크에서나 동일하게 동작한다.
- **유틸의 재사용**: `JsonPathExpectationsHelper`/`XpathExpectationsHelper`는 MockMvc(servlet), WebTestClient(reactive), RestTestClient가 모두 공유한다 — 단언 로직을 한 곳에 두고 여러 클라이언트가 재사용하는 구조.
- **AOT 분리**: 빌드 타임 생성(`TestContextAotGenerator`)과 런타임 조회(`AotTestContextInitializers`)를 분리해, 일반 JVM 테스트는 영향 없이 네이티브 이미지에서만 미리 생성된 코드를 쓴다.

## 정리

`spring-test`의 화려한 기능들은 모두 이 장의 토대 위에 선다. `org.springframework.mock.*`의 Servlet·환경·HTTP Mock 군은 스펙을 충실히 구현해 MockMvc/WebTestClient가 컨테이너 없이도 신뢰성 있게 동작하게 한다. `ReflectionTestUtils`·`AopTestUtils`는 캡슐화와 프록시를 우회해 검증을 가능케 하고, `JsonPath`/`Xpath` 헬퍼와 프레임워크 중립 `AssertionErrors`는 여러 클라이언트가 공유하는 단언 엔진이다. 마지막으로 AOT 처리는 빌드 타임 코드 생성과 런타임 조회를 분리해 통합 테스트를 GraalVM 네이티브 이미지까지 확장한다. 이로써 STCF의 코어(1~2장)부터 프레임워크 어댑터(3장), 트랜잭션·Bean Override(4~5장), 웹 테스트(6장), 그리고 그 토대(7장)까지 `spring-test`의 전체 그림이 완성된다.
