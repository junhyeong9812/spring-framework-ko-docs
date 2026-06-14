# 07. 선언적 HTTP 인터페이스 클라이언트

## 무엇을 / 왜

03장의 `RestClient`는 강력하지만, 외부 API를 호출할 때마다 `get().uri(...).retrieve().body(...)`를 손으로 적어야 한다. 같은 API를 여러 곳에서 부르면 호출 코드가 흩어지고, 엔드포인트 시그니처가 코드로 드러나지 않는다.

선언적 HTTP 인터페이스는 이를 뒤집는다. **인터페이스에 `@HttpExchange` 메서드만 선언**하면, 프레임워크가 그 인터페이스를 구현하는 **프록시**를 만들어 준다. 메서드를 호출하면 프록시가 애너테이션·인자를 읽어 HTTP 요청으로 번역하고, 응답을 반환 타입으로 역직렬화한다. JPA Repository나 Retrofit과 같은 발상이다. 이 메커니즘이 `web.service` 패키지이며, 이 장의 주제다.

```java
interface UserClient {
    @GetExchange("/users/{id}")
    User getUser(@PathVariable long id);

    @PostExchange("/users")
    User create(@RequestBody User user);
}

UserClient client = factory.createClient(UserClient.class);  // 프록시 생성
User u = client.getUser(42);   // → GET /users/42 실행, 응답을 User로
```

## 핵심 타입

```
선언 (web.service.annotation)
  @HttpExchange  (+ 단축형 @GetExchange/@PostExchange/@PutExchange/…)

프록시 생성 (web.service.invoker)
  HttpServiceProxyFactory ──createClient(UserClient.class)──► 프록시
        │  메서드별로
        ▼
  HttpServiceMethod : @HttpExchange 메서드 1개의 실행 단위
        ├ HttpServiceArgumentResolver[]  (인자 → 요청 값 채움)
        ├ HttpRequestValues (불변 요청 디스크립터)
        └ HttpExchangeAdapter  (실제 전송)
              ├ RestClientAdapter      (web.client.support, 동기)
              ├ RestTemplateAdapter    (web.client.support, 동기)
              └ WebClientAdapter       (webflux, 리액티브)

등록 (web.service.registry)
  @ImportHttpServices / AbstractHttpServiceRegistrar
        └ HttpServiceProxyRegistry : 그룹별 프록시 빈을 컨테이너에 등록
```

### @HttpExchange — 엔드포인트를 정적으로 선언

`@HttpExchange`는 인터페이스 메서드를 HTTP 엔드포인트로 표시한다(소스: `web/service/annotation/HttpExchange.java`). `url`/`method`/`contentType`/`accept` 속성으로 요청 형태를 정적으로 박아두고, 동적인 부분은 메서드 인자로 받는다. 타입 레벨에 붙이면 공통 베이스 경로 등이 모든 메서드에 상속된다. 메서드 레벨에선 보통 단축 애너테이션(`@GetExchange`, `@PostExchange`, `@PutExchange`, `@PatchExchange`, `@DeleteExchange`)을 쓰며, 각각 `@HttpExchange`로 메타 애너테이션돼 있다.

흥미롭게도 같은 인터페이스를 `@Controller`가 **구현**해 서버 핸들러로도 쓸 수 있다(소스 주석). 즉 `@HttpExchange`는 클라이언트/서버가 공유하는 계약이 될 수 있다.

### HttpServiceProxyFactory — 프록시 공장

핵심 진입점이다(소스: `web/service/invoker/HttpServiceProxyFactory.java`). `createClient(serviceType)`가 하는 일:

```java
public <S> S createClient(Class<S> serviceType) {
    List<HttpServiceMethod> httpServiceMethods =
        MethodIntrospector.selectMethods(serviceType, this::isExchangeMethod).stream()
            .map(method -> createHttpServiceMethod(serviceType, method))
            .toList();
    return getProxy(serviceType, httpServiceMethods);   // Spring AOP ProxyFactory
}
```

1. 인터페이스에서 `@HttpExchange`가 붙은 메서드를 골라(`isExchangeMethod`),
2. 각각을 `HttpServiceMethod`(메서드 1개의 실행 단위)로 변환하고,
3. Spring AOP `ProxyFactory`로 인터페이스 프록시를 만든다. 프록시 호출은 `HttpServiceMethodInterceptor`가 가로채, 해당 `HttpServiceMethod.invoke(args)`로 위임한다.

빌더(`builderFor(exchangeAdapter)`)는 인자 리졸버 목록을 구성한다. 기본으로 `@RequestHeader`/`@RequestBody`/`@PathVariable`/`@RequestParam`/`@RequestPart`/`@CookieValue` 리졸버에 더해, `URI`·`UriBuilderFactory`·`HttpMethod` 타입 인자 리졸버까지 등록된다(소스 `initArgumentResolvers`). 7.1에선 `ProxyFactoryCustomizer`로 프록시에 AOP 인터셉터를 끼울 수도 있다.

### HttpExchangeAdapter — 전송 백엔드 추상

프록시는 "어떤 클라이언트로 보낼지" 모른다. 그 차이를 흡수하는 게 `HttpExchangeAdapter`다(소스: `invoker/HttpExchangeAdapter.java`).

```java
public interface HttpExchangeAdapter {
    boolean supportsRequestAttributes();
    void exchange(HttpRequestValues requestValues);
    HttpHeaders exchangeForHeaders(HttpRequestValues requestValues);
    <T> @Nullable T exchangeForBody(HttpRequestValues values, ParameterizedTypeReference<T> bodyType);
    ResponseEntity<Void> exchangeForBodilessEntity(HttpRequestValues values);
    <T> ResponseEntity<T> exchangeForEntity(HttpRequestValues values, ParameterizedTypeReference<T> bodyType);
}
```

반환 타입에 따라 어떤 `exchangeFor*`를 부를지가 갈린다. `void`면 `exchange`, `User`면 `exchangeForBody`, `ResponseEntity<User>`면 `exchangeForEntity`. 구현체가 실제 백엔드를 잇는다.

- `RestClientAdapter`/`RestTemplateAdapter`(`web.client.support`) — 03장의 동기 클라이언트로 전송.
- `WebClientAdapter`(`spring-webflux`) — 리액티브 전송. `Mono`/`Flux` 반환 타입은 `ReactorHttpExchangeAdapter`가 처리한다.

이 어댑터 덕에 **같은 `@HttpExchange` 인터페이스를 동기/리액티브 어느 백엔드로도** 구동할 수 있다.

### HttpRequestValues — 불변 요청 디스크립터

인자 리졸버들이 채우는 대상이 `HttpRequestValues`다. URI 템플릿/변수, HTTP 메서드, 헤더, 쿠키, 바디를 모은 불변 객체로, 빌더로 점진 조립된다. `HttpServiceMethod`가 메서드 호출 인자를 각 `HttpServiceArgumentResolver`에 흘려 이 빌더를 채운 뒤, 완성된 `HttpRequestValues`를 `HttpExchangeAdapter`에 넘긴다. 7.0의 `HttpRequestValues.Processor`로 모든 인자를 본 뒤 요청 값을 추가 가공할 수도 있다.

### 등록 — @ImportHttpServices와 레지스트리

프록시를 매번 `createClient`로 만들기보다 **스프링 빈으로 자동 등록**하고 싶다. `web.service.registry`가 이를 푼다. `@ImportHttpServices`(소스: `registry/ImportHttpServices.java`)로 HTTP 서비스 인터페이스들을 그룹으로 묶어 임포트하면, `AbstractHttpServiceRegistrar`가 각 인터페이스의 프록시를 빈으로 등록한다. `HttpServiceProxyRegistry`는 그룹별 프록시를 보관·조회하는 레지스트리이며, `HttpServiceGroupConfigurer`로 그룹마다 다른 클라이언트(베이스 URL 등)를 구성한다. AOT(`HttpServiceProxyBeanRegistrationAotProcessor`)도 지원해 네이티브 이미지에서도 동작한다.

## 동작 흐름 — client.getUser(42) 한 번

```
client.getUser(42)
    │  JDK/CGLIB 프록시
    ▼  HttpServiceMethodInterceptor.invoke
HttpServiceMethod.invoke([42])
    │
    ├─ 1. @GetExchange("/users/{id}") 메타 읽기
    │       → HttpRequestValues.Builder (method=GET, uriTemplate="/users/{id}")
    │
    ├─ 2. 인자 해석: @PathVariable long id=42
    │       PathVariableArgumentResolver → builder.setUriVariable("id", "42")
    │       (다른 인자: @RequestBody → 바디, @RequestParam → 쿼리 …)
    │
    ├─ 3. (Processor 후처리) → HttpRequestValues 완성
    │
    ▼  4. 반환 타입(User)에 맞춰 어댑터 호출
HttpExchangeAdapter.exchangeForBody(values, User.class)
    │       └ RestClientAdapter → RestClient (03장) → 실제 GET /users/42
    │            └ 변환기로 응답 JSON → User (02장)
    ▼
return User
```

전체가 **애너테이션 + 인자 → `HttpRequestValues` → 어댑터 → 03장 클라이언트 → 02장 변환기**로 분해된다. 이 장의 코드는 "선언을 요청 값으로 번역"하는 얇은 층이고, 실제 전송·변환은 앞 장들이 떠받친다.

## 핵심 메서드

- `HttpServiceProxyFactory.createClient(Class)` — 인터페이스 → 동작하는 프록시. 선언적 클라이언트의 단일 진입점.
- `HttpServiceMethod.invoke(args)` — 메서드 1개를 애너테이션+인자→요청→응답으로 실행하는 핵심 루프.
- `HttpServiceArgumentResolver` — 각 인자(`@PathVariable` 등)를 `HttpRequestValues`에 반영하는 전략. 02·03장의 변환과는 다른, "인자→요청 값" 단계.
- `HttpExchangeAdapter.exchangeFor*` — 반환 타입별 전송 분기. 동기/리액티브 백엔드를 잇는 경계.
- `@ImportHttpServices` + `HttpServiceProxyRegistry` — 프록시를 스프링 빈으로 자동 등록.

## 설계 포인트 / 확장점

- **선언 vs 실행 분리**: `@HttpExchange`는 무엇을 호출할지 정적으로 선언하고, 실행은 프록시+어댑터가 담당한다. 호출 코드가 인터페이스로 문서화된다.
- **백엔드 무관**: `HttpExchangeAdapter`가 전송을 추상화해, 같은 인터페이스를 `RestClient`/`RestTemplate`/`WebClient` 어디로도 구동한다(동기/리액티브 포함).
- **계층 재사용**: 이 장은 얇다. 실제 일은 03장(전송)·02장(변환)이 한다. 선언적 층은 그 위에 "번역기"만 얹는다.
- **인자 리졸버 전략**: `HttpServiceArgumentResolver` 목록으로 인자 처리 방식을 확장한다. 커스텀 리졸버를 빌더에 추가 가능.
- **확장점**: 커스텀 `HttpServiceArgumentResolver`, `HttpRequestValues.Processor`(7.0), `HttpExchangeAdapterDecorator`, `ProxyFactoryCustomizer`(7.1), `HttpServiceGroupConfigurer`(등록 커스터마이즈)가 표준 경로다.

## 정리

선언적 HTTP 인터페이스 클라이언트는 `@HttpExchange` 인터페이스를 동작하는 프록시로 바꾸는 메커니즘이다. `HttpServiceProxyFactory.createClient`가 메서드별 `HttpServiceMethod`를 만들고, 호출 시 `HttpServiceArgumentResolver`들이 인자를 불변 `HttpRequestValues`로 번역한 뒤 `HttpExchangeAdapter`가 03장 클라이언트로 전송한다. 어댑터 추상 덕에 같은 인터페이스가 동기(`RestClient`)/리액티브(`WebClient`) 어느 백엔드로도 돌아가며, `@ImportHttpServices`/`HttpServiceProxyRegistry`로 프록시를 스프링 빈으로 등록한다. 이 장의 층은 얇고, 전송·변환은 앞 장들이 떠받친다 — `spring-web`의 모든 조각이 한데 모이는 지점이다.
