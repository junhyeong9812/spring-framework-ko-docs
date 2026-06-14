# 05. WebClient — 리액티브 HTTP 클라이언트

## 무엇을 / 왜

서버만 논블로킹이고 외부 API 호출이 블로킹이면 백프레셔가 끊긴다. `WebClient`는 **요청을 보내고 응답을 받는 전 과정을 `Mono`/`Flux`로 다루는 논블로킹 클라이언트**다. Reactor Netty 같은 비동기 HTTP 라이브러리 위에 유창한 빌더 API를 얹어, 컨트롤러부터 외부 호출까지 하나의 리액티브 파이프라인으로 잇는다. (블로킹 대안인 `RestClient`는 `spring-web`에 있다.)

설계 철학은 서버 측 함수형 모델과 대칭이다. 서버가 `ServerRequest`/`ServerResponse`라면, 클라이언트는 `ClientRequest`/`ClientResponse`이고, 핵심 함수는 `ExchangeFunction`(요청→응답)이다.

## 핵심 타입

```
 WebClient                      ← 사용자 진입점 (인터페이스)
   get()/post()/put()/…  → UriSpec → HeadersSpec/BodySpec
                                 .retrieve() | .exchangeToMono(...)
        │ builder()
        ▼
 DefaultWebClient
   · ExchangeFunction        exchangeFunction   (실제 I/O 수행)
   · ExchangeFilterFunction  filterFunctions    (요청/응답 가로채기 체인)
   · 기본 헤더/쿠키/baseUrl/StatusHandler
        │
        ▼  요청 빌드 → exchange
 ExchangeFunction  @FunctionalInterface
   Mono<ClientResponse> exchange(ClientRequest)
        │  (ExchangeFunctions.create(connector, strategies) 가 구현)
        ▼
 ClientHttpConnector          ← Reactor Netty / Jetty / JDK HttpClient 어댑터
   (spring-web 의 추상화)

 ExchangeStrategies           ← codec(메시지 reader/writer) 묶음
 ExchangeFilterFunction       ← (ClientRequest, next) → Mono<ClientResponse>
   기본 제공: basicAuthentication / limitResponseSize …
```

- **`WebClient`**: 불변. `builder()`로 한 번 구성하면 스레드 세이프하게 재사용한다.
- **`ExchangeFunction`**: 클라이언트의 심장. `ClientRequest → Mono<ClientResponse>`. 서버의 `HandlerFunction`과 정확히 대칭인 함수형 인터페이스다. `filter()` 디폴트 메서드로 필터를 감싼다.
- **`ExchangeFilterFunction`**: `(request, next) → Mono<ClientResponse>`. `next.exchange()`를 호출해 체인을 진행하거나, 호출하지 않아 단락(short-circuit)시킬 수 있다. 서버의 `HandlerFilterFunction`/`WebFilter`와 같은 발상.

## 동작 흐름: 한 번의 GET 요청

```java
WebClient client = WebClient.builder()
        .baseUrl("https://api.example.com")
        .filter(ExchangeFilterFunctions.basicAuthentication("u", "p"))
        .build();

Mono<User> user = client.get()
        .uri("/users/{id}", 42)
        .retrieve()
        .bodyToMono(User.class);
```

```
 client.get().uri(...).retrieve().bodyToMono(User.class)
   │  (여기까지는 ClientRequest 명세를 쌓을 뿐, I/O 없음 — 콜드 Mono)
   ▼  user.subscribe()  ← 구독해야 비로소 실행
 DefaultWebClient ...exchange()
   │  ClientRequest 빌드 (메서드/URI/헤더/본문 BodyInserter)
   ▼
 필터 체인 적용:  filterFunctions.andThen(observationFilter)
   │  finalFilter.apply(exchangeFunction)  → 필터로 감싼 ExchangeFunction
   ▼
 ExchangeFunction.exchange(request)
   │  ClientHttpConnector 로 실제 네트워크 송신 (Reactor Netty 등)
   ▼  Mono<ClientResponse>
 retrieve() → DefaultResponseSpec
   │  · onStatus 핸들러로 4xx/5xx 검사 (기본: WebClientResponseException)
   │  · bodyToMono: ClientResponse.bodyToMono(User.class)
   │       → HttpMessageReader 로 본문 디코딩
   ▼
 Mono<User>
```

핵심은 **모든 것이 콜드(cold)** 라는 점이다. `retrieve().bodyToMono(...)`는 명세만 만들고, `subscribe()`(또는 상위 컨트롤러 파이프라인이 구독)할 때 비로소 요청이 나간다. 필터도 그 구독 시점에 실행된다.

`DefaultWebClient`의 실제 교환 코드는 다음 형태다(요지).

```java
ExchangeFilterFunction filterFunction = new ObservationFilterFunction(...);
if (filterFunctions != null) {
    filterFunction = filterFunctions.andThen(filterFunction);
}
return Mono.defer(() ->
        finalFilterFunction.apply(exchangeFunction).exchange(request));
```

사용자 필터 체인 뒤에 옵저버빌리티 필터를 붙이고, `apply()`로 `ExchangeFunction`을 감싼 뒤 `exchange()`를 호출한다. `Mono.defer`로 감싸 매 구독마다 새 교환이 일어나게 한다.

## 핵심 메서드

- **`WebClient.builder()`** → `DefaultWebClientBuilder` — `baseUrl`, 기본 헤더/쿠키, `ClientHttpConnector`, `ExchangeStrategies`(코덱), 필터들을 모아 `DefaultWebClient`를 만든다. connector를 안 주면 클래스패스에서 Reactor Netty 등을 자동 선택한다.
- **`retrieve()`** — 응답 본문에 집중하는 간편 경로. `DefaultResponseSpec`을 반환하며 상태 코드 검사(`onStatus`)와 `bodyToMono`/`bodyToFlux`/`toEntity`를 제공한다. 기본적으로 4xx/5xx는 `WebClientResponseException`으로 변환된다.
- **`exchangeToMono(Function<ClientResponse, Mono<V>>)`** — 응답 전체(상태·헤더·본문)에 대한 완전한 제어가 필요할 때. 단, 본문을 반드시 소비(또는 release)해야 커넥션 누수가 없다 — 문서가 강조하는 주의점이다.
- **`ExchangeFilterFunction.andThen()` / `apply()`** — 필터 합성. `andThen`은 두 필터를 순서대로 잇고(앞 필터의 `next`가 뒤 필터를 부르도록), `apply`는 필터로 `ExchangeFunction`을 감싼 새 `ExchangeFunction`을 만든다. 이 두 디폴트 메서드가 필터 체인 구성의 전부다.
- **`ExchangeFunctions.create(connector, strategies)`** — 기본 `ExchangeFunction` 구현 생성. 요청을 `ClientHttpRequest`로 직렬화(`BodyInserter` + `ExchangeStrategies`의 writer)하고, 응답을 `ClientResponse`로 감싼다.

## 설계 포인트 / 확장점

- **함수형 대칭성**: `ExchangeFunction`(클라이언트)과 `HandlerFunction`(서버)은 같은 형태의 함수형 인터페이스다. 필터도 양쪽 모두 "현재 요청 + 다음 함수"를 받는 동일 패턴이라, 한쪽을 이해하면 다른 쪽이 그대로 보인다.
- **필터 = 횡단 관심사**: 인증 헤더 주입, 재시도, 로깅, 옵저버빌리티가 모두 `ExchangeFilterFunction`으로 표현된다. `ExchangeFilterFunctions`에 `basicAuthentication`, `limitResponseSize` 등 기본 구현이 있다.
- **코덱 재사용**: 본문 직렬화/역직렬화는 `spring-web`의 `HttpMessageReader`/`Writer`를 `ExchangeStrategies`로 묶어 쓴다. 서버 측 `ServerCodecConfigurer`와 같은 코덱 인프라다 — 즉 Jackson 설정 등이 서버/클라이언트에서 일관된다.
- **불변 + 콜드 스트림**: `WebClient` 인스턴스는 불변이라 공유 안전하고, 반환되는 `Mono`/`Flux`는 콜드라 구독할 때마다 새 요청이 나간다. 재시도(`retry`)·타임아웃(`timeout`) 같은 Reactor 연산자를 그대로 합성할 수 있다.
- **옵저버빌리티 내장**: `DefaultWebClient`가 교환 직전 `ObservationFilterFunction`을 항상 끼워 Micrometer Observation(`ClientRequestObservationContext`)을 생성한다.

## 정리

`WebClient`는 서버 측 함수형 모델을 클라이언트로 뒤집은 것이다. 사용자는 유창한 빌더로 `ClientRequest`를 쌓고, 내부적으로는 `ExchangeFilterFunction` 체인으로 감싼 `ExchangeFunction`이 `ClientHttpConnector`를 통해 논블로킹으로 요청을 보낸다. 전 과정이 콜드 `Mono`/`Flux`라 구독 시점에 실행되고, 서버 컨트롤러의 리액티브 파이프라인에 그대로 이어 붙어 백프레셔를 끝까지 전파한다.
