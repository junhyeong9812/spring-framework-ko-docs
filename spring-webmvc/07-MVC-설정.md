# 07. MVC 설정 — @EnableWebMvc, WebMvcConfigurer, WebMvcConfigurationSupport

## 무엇을 / 왜

01~06장의 전략 빈들(`RequestMappingHandlerMapping`, `RequestMappingHandlerAdapter`, 메시지 컨버터, 뷰 리졸버, 예외 리졸버 ...)을 일일이 손으로 등록하면 수십 개를 정확한 순서/의존으로 엮어야 한다. `@EnableWebMvc`는 이 전부를 **검증된 기본값으로 한 번에 부트스트랩**하고, `WebMvcConfigurer`로 필요한 부분만 **콜백으로 커스터마이징**하게 한다.

```
@Configuration
@EnableWebMvc
public class WebConfig implements WebMvcConfigurer {
    @Override public void addInterceptors(InterceptorRegistry registry) { ... }
    @Override public void addArgumentResolvers(List<HandlerMethodArgumentResolver> r) { ... }
}
```

## 핵심 타입

```
@EnableWebMvc
   │ @Import(DelegatingWebMvcConfiguration.class)
   ▼
DelegatingWebMvcConfiguration  extends  WebMvcConfigurationSupport
   │  @Autowired List<WebMvcConfigurer>  ← 컨텍스트의 모든 Configurer 수집
   │  WebMvcConfigurerComposite 로 묶어, 각 콜백을 전체에 위임(fan-out)
   ▼
WebMvcConfigurationSupport      모든 전략 빈을 @Bean 으로 정의(기본값)
                                + 보호된 콜백(addInterceptors 등)을 비워둠
   ▲
   │ (대안) 직접 상속해 @Bean 메서드 오버라이드 = 더 낮은 수준의 완전 제어
   └ WebMvcConfigurer (인터페이스, 모든 메서드 default) ← 사용자가 구현
```

소스: `config/annotation/EnableWebMvc.java`, `config/annotation/DelegatingWebMvcConfiguration.java`, `config/annotation/WebMvcConfigurationSupport.java`, `config/annotation/WebMvcConfigurer.java`, `config/annotation/WebMvcConfigurerComposite.java`

## 동작 흐름: 부트스트랩

```
@EnableWebMvc
   → @Import(DelegatingWebMvcConfiguration)
        → 컨테이너가 DelegatingWebMvcConfiguration 을 @Configuration 으로 처리
        → @Autowired(required=false) setConfigurers(List<WebMvcConfigurer>)
             컨텍스트의 모든 WebMvcConfigurer 빈을 WebMvcConfigurerComposite 에 모음
        → 부모 WebMvcConfigurationSupport 의 @Bean 메서드들이 호출되며
          각 빈 생성 도중 필요한 지점에서 configurer 콜백을 fan-out
```

`WebMvcConfigurationSupport`가 정의하는 주요 `@Bean` (각각 01~05장의 전략):

```
requestMappingHandlerMapping     (order=0)  02장: @RequestMapping 매핑
requestMappingHandlerAdapter                03장: @RequestMapping 실행 + 컨버터/리졸버
handlerExceptionResolver                    05장: 예외 리졸버 3종 조립
mvcViewResolver                             04장: 뷰 리졸버
beanNameHandlerMapping / routerFunctionMapping / resourceHandlerMapping ...
mvcContentNegotiationManager, mvcConversionService, mvcValidator ...
```

### 위임(Delegation): 콜백이 빈에 반영되는 지점

`DelegatingWebMvcConfiguration`은 부모의 비어있는 보호 메서드를 오버라이드해, 모은 configurer들에게 넘긴다.

```java
// DelegatingWebMvcConfiguration
@Override protected void addInterceptors(InterceptorRegistry registry) {
    this.configurers.addInterceptors(registry);   // 모든 WebMvcConfigurer.addInterceptors 호출
}
@Override protected void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
    this.configurers.addArgumentResolvers(resolvers);
}
// addFormatters, addCorsMappings, addViewControllers, addResourceHandlers,
// configureMessageConverters, configureHandlerExceptionResolvers ... 동일 패턴
```

예를 들어 `requestMappingHandlerMapping` 빈을 만들 때 부모가 `getInterceptors()`를 호출하면, 그게 `addInterceptors(registry)` → (Delegating 오버라이드) → 모든 사용자 `WebMvcConfigurer.addInterceptors`로 퍼진다. 결과적으로 **사용자는 빈 정의를 건드리지 않고 콜백만 구현**해 전략 빈의 일부를 조정한다.

## 핵심: `WebMvcConfigurer` 콜백 카탈로그

모든 메서드가 `default`(빈 구현)라 필요한 것만 골라 오버라이드한다. 각 콜백이 어느 챕터의 전략을 손보는지:

| 콜백 | 무엇을 조정 | 챕터 |
|------|-----------|------|
| `addInterceptors` | `HandlerInterceptor`(경로 패턴 포함) 등록 | 02 |
| `configurePathMatch` | PathPattern·경로 프리픽스 | 02 |
| `addArgumentResolvers` | 커스텀 인자 리졸버(catch-all 직전 삽입) | 03 |
| `addReturnValueHandlers` | 커스텀 반환값 핸들러 | 03 |
| `configureMessageConverters` / `extendMessageConverters` | `HttpMessageConverter` 교체/추가 | 03 |
| `addFormatters` | `Formatter`/`Converter`(바인딩·변환) | 03 |
| `configureViewResolvers` / `addViewControllers` | 뷰 리졸버, 로직 없는 뷰 매핑 | 04 |
| `configureHandlerExceptionResolvers` / `extend...` | 예외 리졸버 교체/추가 | 05 |
| `addCorsMappings` | 전역 CORS | 02 |
| `addResourceHandlers` | 정적 리소스 핸들러 | (resource) |
| `configureAsyncSupport` | 비동기 타임아웃/Executor | 01·03 |
| `configureContentNegotiation` | 미디어 타입 판정 전략 | 04 |
| `configureApiVersioning` | API 버전 전략 (7.0+) | 02 |

`add...`(추가)와 `configure...`/전체 교체, `extend...`(기본값 뒤에 더하기)의 의미 차이에 주의한다. 예컨대 `configureMessageConverters`로 리스트를 채우면 기본 컨버터가 사라지고, `extendMessageConverters`는 기본값을 유지한 채 보탠다.

## 두 가지 커스터마이징 깊이

```
얕음 ──────────────────────────────────────────► 깊음
@EnableWebMvc + WebMvcConfigurer 구현            WebMvcConfigurationSupport 직접 상속
 · 콜백으로 부분 조정                              · @Bean 메서드 오버라이드로 완전 제어
 · 여러 Configurer 공존 가능(모두 fan-out)         · @EnableWebMvc 없이 사용
 · 대부분의 경우 충분 (권장)                        · 전략 빈 생성 자체를 바꿔야 할 때
```

- **`WebMvcConfigurer` 구현** : 가장 흔하고 권장되는 방식. 콜백만 제공하며 여러 개를 등록하면 모두 적용된다(`WebMvcConfigurerComposite`).
- **`WebMvcConfigurationSupport` 상속** : `@EnableWebMvc`를 *쓰지 않고* 이 클래스를 직접 상속해 `@Bean`(예: `createRequestMappingHandlerMapping`)을 오버라이드한다. 전략 빈의 타입/생성 자체를 바꿔야 하는 드문 경우.

> Spring Boot는 보통 `@EnableWebMvc`를 쓰지 않는다. Boot의 `WebMvcAutoConfiguration`이 `WebMvcConfigurationSupport`가 *없을 때만* 동작하는 자동 구성을 제공하고, 사용자의 `WebMvcConfigurer`들을 그 위에 적용하기 때문이다. `@EnableWebMvc`를 추가하면 Boot의 자동 구성이 꺼지고 순수 Spring MVC 기본값으로 돌아간다.

## 설계 포인트 / 확장점

- **위임 + 합성** : `Delegating...`이 "기본 빈 정의(부모)"와 "사용자 콜백(`WebMvcConfigurerComposite`)"을 분리해, 사용자는 인프라 빈 배선을 몰라도 된다. Configurer가 여러 개여도 fan-out으로 모두 반영된다.
- **레지스트리 DSL** : `InterceptorRegistry`, `CorsRegistry`, `ViewControllerRegistry`, `ResourceHandlerRegistry` 등은 콜백 안에서 쓰는 빌더형 등록기다. 명령형 빈 정의보다 읽기 쉽다.
- **오버라이드 가능한 팩토리 메서드** : `createRequestMappingHandlerMapping`처럼 `protected` 팩토리가 있어, 상속 시 전략의 서브클래스를 끼울 수 있다.
- **`@Order`로 Configurer 우선순위** : 여러 Configurer가 같은 리스트(컨버터 등)를 만질 때 순서가 중요하면 `Ordered`로 조정한다.

## 정리

`@EnableWebMvc`는 `DelegatingWebMvcConfiguration`을 import 한다. 이 클래스는 `WebMvcConfigurationSupport`(모든 전략 빈을 기본값으로 정의)를 상속하면서, 컨텍스트의 모든 `WebMvcConfigurer`를 `WebMvcConfigurerComposite`로 모아 각 콜백을 빈 생성 지점에 fan-out 한다. 덕분에 사용자는 인터셉터·인자 리졸버·메시지 컨버터·뷰·예외 처리 등 앞 장에서 본 전략들을 빈 배선 없이 콜백만으로 조정한다. 더 깊은 제어가 필요하면 `WebMvcConfigurationSupport`를 직접 상속해 `@Bean`을 오버라이드한다.
