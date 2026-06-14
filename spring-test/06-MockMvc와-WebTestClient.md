# 06 — MockMvc와 WebTestClient

## 무엇을 / 왜

컨트롤러 테스트를 진짜 톰캣을 띄워 HTTP로 호출하면 느리고 불안정하다. 반대로 컨트롤러 메서드를 직접 호출하면 — 매핑, 데이터 바인딩, 검증, 메시지 컨버터, 예외 처리, 필터, 인터셉터 같은 **Spring MVC/WebFlux의 실제 처리 파이프라인**을 건너뛰어 통합 가치를 잃는다.

`spring-test`의 웹 테스트 도구는 그 사이를 노린다. **실제 `DispatcherServlet`/`WebHandler` 파이프라인을 인메모리에서 실행**하되, 네트워크는 Mock 요청/응답으로 대체한다. 서버사이드는 `MockMvc`(MVC)와 mock 서버 모드의 `WebTestClient`(WebFlux), 클라이언트사이드 REST 테스트는 `MockRestServiceServer`가 담당한다. 이 장은 이 세 축의 구조와 흐름을 본다.

소스: `spring-test/src/main/java/org/springframework/test/web/`

## 핵심 타입

```
서버사이드 (요청을 우리가 만들어 우리 컨트롤러에 보냄)
┌────────────────────────────────────────────────────────────┐
│ MockMvc                  (Servlet / Spring MVC)              │
│   perform(RequestBuilder) → ResultActions → MvcResult        │
│   내부: TestDispatcherServlet + MockFilterChain               │
│                                                              │
│ WebTestClient            (WebFlux, 또는 MVC도 mock 연결)       │
│   bindToController/RouterFunction/ApplicationContext/Server   │
│   내부: 모의 ClientHttpConnector → WebHandler                  │
│                                                              │
│ MockMvcTester / WebTestClientResponse  (AssertJ 스타일 단언)   │
└────────────────────────────────────────────────────────────┘

클라이언트사이드 (우리 코드가 외부 REST 를 호출 — 그 외부를 가짜로)
┌────────────────────────────────────────────────────────────┐
│ MockRestServiceServer                                        │
│   bindTo(RestClient/RestTemplate.builder)                    │
│   expect(matcher).andRespond(creator)                        │
│   내부: RequestExpectationManager 가 기대/응답을 관리          │
└────────────────────────────────────────────────────────────┘
```

| 타입 | 역할 |
|------|------|
| `MockMvc` | 서버사이드 MVC 테스트 진입점. `perform()`으로 모의 요청을 실제 `DispatcherServlet`에 흘려보낸다. |
| `RequestBuilder` / `ResultMatcher` / `ResultHandler` | 요청 구성 / 응답 단언 / 부가 처리(출력 등)의 세 가지 확장 인터페이스. |
| `WebTestClient` | 논블로킹 클라이언트. WebFlux 앱(또는 mock 연결된 MVC)에 요청하고 fluent하게 응답을 검증. |
| `MockRestServiceServer` | 클라이언트측 REST 테스트. `RestClient`/`RestTemplate`이 보낼 요청을 가로채 기대값과 비교하고 모의 응답을 돌려준다. |
| `RestTestClient` / `MockMvcWebTestClient` | `MockMvc`를 `WebTestClient` 스타일 API로 감싼 어댑터(servlet.client 패키지). |

## 동작 흐름 1 — MockMvc.perform()

`MockMvc`의 핵심은 `perform(RequestBuilder)` 한 메서드다(`web/servlet/MockMvc.java`).

```
mockMvc.perform(get("/form"))
   │
   ├─ requestBuilder.buildRequest(servletContext)  → MockHttpServletRequest
   │     (defaultRequest 가 있으면 Mergeable 로 병합)
   ├─ MockHttpServletResponse 준비
   ├─ SmartRequestBuilder 면 postProcessRequest() (RequestPostProcessor 적용)
   │
   ├─ MvcResult mvcResult = new DefaultMvcResult(request, response)
   ├─ request 에 MVC_RESULT_ATTRIBUTE 로 저장
   ├─ RequestContextHolder 에 ServletRequestAttributes 설정
   │
   ├─ MockFilterChain(servlet, filters).doFilter(request, response)
   │      ▼
   │   TestDispatcherServlet  ← 실제 DispatcherServlet 하위 클래스
   │      = 진짜 핸들러 매핑/어댑터/뷰 해석/예외 처리 파이프라인 실행
   │      처리 결과(핸들러, 모델, 뷰, 예외)를 MvcResult 에 기록
   │
   ├─ 비동기면 asyncContext 처리
   ├─ applyDefaultResultActions(mvcResult)  ← alwaysDo/alwaysExpect
   └─ RequestContextHolder 복원
   │
   ▼ return ResultActions
        .andExpect(status().isOk())      → ResultMatcher.match(mvcResult)
        .andDo(print())                  → ResultHandler.handle(mvcResult)
        .andReturn()                     → MvcResult
```

요점은 **`TestDispatcherServlet`이 진짜 `DispatcherServlet`을 상속**한다는 것. 따라서 `@RequestMapping` 매핑, `@Valid` 검증, `HttpMessageConverter`, `@ExceptionHandler`, 인터셉터, 심지어 서블릿 `Filter`까지 *실제 코드 경로*로 실행된다. 단 입출력만 `MockHttpServletRequest`/`Response`(7장)다. 처리 결과는 `MvcResult`에 담겨 `ResultMatcher`들이 검사한다.

### 빌더로 MockMvc 만들기

```
MockMvcBuilders
   ├─ webAppContextSetup(wac)   → 로드된 WebApplicationContext 의 전체 MVC 설정 사용
   └─ standaloneSetup(controllers...) → 지정 컨트롤러만 등록한 최소 MVC 설정
        (StandaloneMockMvcBuilder: 매핑·컨버터·검증기 등을 프로그램으로 구성)
```

`MockMvcConfigurer`(예: Spring Security 연동)로 빌더에 공통 설정을 끼울 수 있다. `RouterFunctionMockMvcBuilder`는 함수형 라우팅(`RouterFunction`)을 MockMvc로 테스트한다.

## 동작 흐름 2 — WebTestClient의 두 가지 모드

`WebTestClient`는 내부적으로 `WebClient`를 쓰되, **`ClientHttpConnector`를 갈아끼워** 네트워크 유무를 결정한다.

```
bindToController(ctrl) / bindToRouterFunction(fn) / bindToApplicationContext(ctx)
   → mock 모드: HttpHandlerConnector 가 요청을 직접 WebHandler 체인에 전달
                (네트워크 없이 인메모리로 WebFlux 파이프라인 실행)

bindToServer()
   → 실서버 모드: 실제 ReactorClientHttpConnector 로 진짜 HTTP 호출

client.get().uri("/x").exchange()
   .expectStatus().isOk()
   .expectBody(Foo.class).isEqualTo(...)
```

`exchange()` 결과는 `ExchangeResult`/`EntityExchangeResult`/`FluxExchangeResult`로 표현되고, `StatusAssertions`·`HeaderAssertions`·`CookieAssertions`·`JsonPathAssertions`·`XpathAssertions`가 fluent 단언을 제공한다. `WiretapConnector`가 요청/응답 본문을 가로채 검증용으로 보관한다. WebFlux는 비동기·스트리밍이므로 `Flux` 본문 단언(`FluxExchangeResult`)이 별도로 존재한다.

`servlet/client` 패키지의 `MockMvcWebTestClient`/`RestTestClient`는 **`MockMvc`를 `WebTestClient` 스타일로** 감싼 어댑터다. MVC 앱을 WebFlux 클라이언트의 일관된 API로 테스트하고 싶을 때 쓴다.

## 동작 흐름 3 — MockRestServiceServer (클라이언트측)

지금까지는 "우리 컨트롤러를 호출"하는 서버사이드였다. 반대로 **우리 코드가 외부 REST API를 호출**할 때, 그 외부를 가짜로 만드는 것이 `MockRestServiceServer`다.

```
RestClient.Builder b = RestClient.builder();
MockRestServiceServer server = MockRestServiceServer.bindTo(b).build();
RestClient client = b.build();

server.expect(once(), requestTo("/hotels/42"))   ← 기대 등록
      .andExpect(method(GET))
      .andRespond(withSuccess(json, APPLICATION_JSON));  ← 모의 응답

client.get().uri("/hotels/{id}", 42).retrieve()...  ← 실제 코드가 호출
server.verify();   ← 모든 기대가 충족됐는지 검증
```

내부 구조:

```
MockRestServiceServer
   └─ RequestExpectationManager (전략)
        ├─ SimpleRequestExpectationManager     순서대로 매칭
        └─ UnorderedRequestExpectationManager  순서 무관 매칭
   bindTo(builder) 가 builder 의 ClientHttpRequestFactory/Connector 를
   MockRestServiceServer 의 것으로 교체 → 실제 네트워크 대신 기대 매칭으로 응답
```

`expect()`는 `RequestExpectationManager.expectRequest()`로 위임되고, 실제 요청이 나가면 등록된 `RequestMatcher`들과 비교해 일치하는 기대의 `ResponseCreator`가 모의 응답을 만든다. `ExpectedCount`로 호출 횟수(once/manyTimes/min/max)를 지정하고 `verify()`로 미충족 기대를 잡는다.

## 핵심 메서드

- **`MockMvc.perform(RequestBuilder)`**: 모의 요청을 만들고 `MockFilterChain`을 통해 `TestDispatcherServlet`에 흘려, 실제 MVC 파이프라인을 실행한 뒤 `MvcResult`를 담은 `ResultActions`를 돌려준다. `ResultActions`의 `andExpect`/`andDo`/`andReturn`이 검증·출력·결과추출의 종착점이다.
- **`ResultMatcher.match(MvcResult)`**: `status()`, `content()`, `jsonPath()`, `model()`, `view()` 등 모든 단언이 이 단일 함수형 인터페이스 구현이다. `MockMvcResultMatchers` 정적 팩토리가 진입점.
- **`WebTestClient.exchange()`**: 요청을 보내고 `ResponseSpec`을 반환. 이후 `expectStatus()`/`expectBody()` 체인으로 검증한다. mock 모드면 네트워크 없이 `HttpHandlerConnector`가 `WebHandler`를 직접 호출한다.
- **`MockRestServiceServer.verify()`**: 등록한 모든 기대가 예상 횟수만큼 호출됐는지 확인한다. 누락이 있으면 실패시킨다.

## 설계 포인트 / 확장점

- **실 파이프라인 + 모의 I/O**: 세 도구 모두 "프레임워크 처리 로직은 진짜, 입출력만 가짜"라는 동일 철학을 공유한다. 그래서 단위 테스트보다 통합 신뢰도가 높으면서 컨테이너보다 빠르다.
- **세 가지 함수형 확장점**: 서버사이드 MVC는 `RequestBuilder`(요청), `ResultMatcher`(검증), `ResultHandler`(부가 처리)로 깔끔히 분리되어 각각 정적 팩토리(`MockMvcRequestBuilders`/`MockMvcResultMatchers`/`MockMvcResultHandlers`)로 노출된다.
- **AssertJ 스타일 대안**: `assertj` 하위 패키지의 `MockMvcTester`/`WebTestClientResponse`는 Hamcrest 기반 `andExpect` 대신 AssertJ `assertThat` 스타일 단언을 제공한다.
- **커넥터 교체로 모드 전환**: `WebTestClient`와 `MockRestServiceServer` 모두 `ClientHttpConnector`/`ClientHttpRequestFactory`를 갈아끼우는 방식으로 mock/실서버를 전환한다 — 동일 API로 두 모드를 쓰는 깔끔한 설계.

## 정리

웹 테스트의 핵심은 "실제 처리 파이프라인을 인메모리에서 돌리되 I/O만 Mock으로 대체"다. 서버사이드는 `MockMvc`(`TestDispatcherServlet`으로 진짜 MVC 실행)와 mock 모드 `WebTestClient`(`HttpHandlerConnector`로 WebFlux 실행)가 담당하며, `RequestBuilder`/`ResultMatcher`/`ResultHandler` 세 확장점으로 요청·검증·출력을 조립한다. 클라이언트사이드는 `MockRestServiceServer`가 `RestClient`/`RestTemplate`의 커넥터를 가로채 기대-응답 매칭을 수행한다. 다음 장에서는 이 모든 것의 토대인 Mock 객체군과 `ReflectionTestUtils` 같은 유틸리티, 그리고 AOT 테스트 처리를 본다.
