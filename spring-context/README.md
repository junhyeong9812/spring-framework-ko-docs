# spring-context

> Spring Framework 7.1.0-SNAPSHOT 기준 해설

## 한 줄 정의

`spring-context`는 순수 `BeanFactory` 위에 **ApplicationContext**라는 상위 컨테이너를 얹어, 어노테이션 기반 설정(`@Configuration`/`@Bean`/`@ComponentScan`), 이벤트 발행, 라이프사이클 관리, 스케줄링·비동기·캐시 추상화, 검증·국제화 같은 "엔터프라이즈 기능"을 하나의 일관된 컨테이너 위에서 제공하는 모듈이다.

## 이 모듈이 푸는 문제

`spring-beans`의 `DefaultListableBeanFactory`만으로도 의존성 주입은 가능하다. 하지만 실제 애플리케이션은 그 이상을 요구한다.

- **설정을 코드로**: XML 대신 `@Configuration` 클래스와 `@Bean` 메서드, `@ComponentScan`으로 빈을 정의하고 싶다.
- **시작/종료 훅**: 컨테이너가 떠오를 때 리소스를 열고, 내려갈 때 닫는 순서를 보장해야 한다 (`Lifecycle`).
- **느슨한 결합의 통신**: 컴포넌트끼리 직접 참조하지 않고 이벤트로 통신하고 싶다 (`ApplicationEvent`).
- **횡단 관심사의 선언적 적용**: 메서드에 `@Cacheable`, `@Async`, `@Scheduled`, `@Validated`만 붙여 캐싱·비동기·스케줄링·검증을 켜고 싶다.
- **국제화**: 코드(`code`)로 메시지를 조회하고 로케일별로 번역을 내려주고 싶다 (`MessageSource`).

`ApplicationContext`는 이 모든 것을 "빈으로 등록된 특수 빈을 컨테이너가 알아서 감지·배선"하는 방식으로 통합한다. 이 모듈의 핵심 통찰은 **거의 모든 기능이 `BeanFactoryPostProcessor` / `BeanPostProcessor` / 특수 빈으로 구현되어 `refresh()`라는 단일 부팅 루틴에 끼워진다**는 점이다.

## 의존 관계

```
   spring-core ── spring-beans ── spring-aop ─┐
                                              ├─▶  spring-context
                  spring-expression ──────────┘
```

- **의존하는 모듈**: `spring-core`(리소스·환경·타입), `spring-beans`(BeanFactory·BeanDefinition), `spring-aop`(@Async·@Cacheable의 프록시), `spring-expression`(SpEL — `@Cacheable(key="...")`, `@EventListener(condition="...")`).
- **의존받는 모듈**: `spring-context-support`, `spring-web`, `spring-webmvc`, `spring-tx`, `spring-test` 등 거의 모든 상위 모듈이 `ApplicationContext`를 기반으로 동작한다.

## 하위 챕터 목차

| # | 제목 | 다루는 것 |
|---|------|-----------|
| 01 | [ApplicationContext와 refresh() 부팅 시퀀스](01-applicationcontext-와-refresh.md) | 컨텍스트 계층, `refresh()` 12단계, GenericApplicationContext |
| 02 | [어노테이션 설정과 Configuration 클래스 처리](02-어노테이션-설정.md) | `@Configuration`/`@Bean`/`@ComponentScan`, ConfigurationClassPostProcessor, CGLIB 인핸싱, `@Import`/`@Conditional` |
| 03 | [이벤트 발행과 리스너](03-이벤트.md) | ApplicationEvent, Multicaster, `@EventListener` |
| 04 | [라이프사이클·스케줄링·비동기](04-라이프사이클-스케줄링.md) | Lifecycle/SmartLifecycle, `@Scheduled`, `@Async`, Trigger/Cron |
| 05 | [캐시 추상화](05-캐시.md) | Cache/CacheManager, `@Cacheable`/`@CacheEvict`/`@CachePut`, CacheAspectSupport |
| 06 | [검증·국제화·포매팅](06-검증-i18n-포매팅.md) | Validator/Errors/DataBinder, MessageSource, LocaleContextHolder, Formatter |

## 전체 패키지 구조 (ASCII 맵)

```
org.springframework
│
├── context/                         ← ApplicationContext SPI와 핵심 콜백 인터페이스
│   ├── ApplicationContext           컨테이너 최상위 인터페이스
│   ├── ConfigurableApplicationContext   refresh()/close() 등 부팅 SPI
│   ├── Lifecycle / SmartLifecycle / Phased   시작·종료 라이프사이클
│   ├── ApplicationEvent / ApplicationListener / ApplicationEventPublisher
│   ├── MessageSource / HierarchicalMessageSource   국제화
│   ├── *Aware (ApplicationContextAware 등)   컨테이너 콜백 주입
│   │
│   ├── annotation/   @Configuration·@Bean·@ComponentScan·@Import·@Conditional
│   │                 ConfigurationClassPostProcessor / Parser / Enhancer
│   │                 AnnotationConfigApplicationContext, ClassPath...Scanner
│   ├── support/      AbstractApplicationContext(refresh 골격), GenericApplicationContext,
│   │                 ClassPathXmlApplicationContext, DefaultLifecycleProcessor,
│   │                 *MessageSource 구현체, PropertySourcesPlaceholderConfigurer
│   ├── event/        SimpleApplicationEventMulticaster, @EventListener 처리기
│   ├── i18n/         LocaleContextHolder, LocaleContext
│   ├── expression/   컨텍스트용 SpEL 리졸버
│   ├── config/       <context:...> XML 네임스페이스 핸들러
│   └── weaving/      LoadTimeWeaver 통합
│
├── scheduling/                      ← 스케줄링·비동기 추상화
│   ├── TaskScheduler / Trigger / TriggerContext
│   ├── annotation/   @Scheduled·@Async·@EnableScheduling·@EnableAsync 처리기
│   ├── config/       ScheduledTaskRegistrar, Task 정의들
│   ├── support/      CronExpression / CronTrigger / PeriodicTrigger
│   └── concurrent/   ThreadPool 기반 실행기 (별도)
│
├── cache/                           ← 캐시 추상화
│   ├── Cache / CacheManager         캐시 SPI
│   ├── annotation/   @Cacheable·@CacheEvict·@CachePut·@EnableCaching
│   ├── interceptor/  CacheAspectSupport / CacheInterceptor / KeyGenerator
│   ├── concurrent/   ConcurrentMapCacheManager
│   └── support/      추상 베이스, NoOp/Composite 매니저
│
├── validation/                      ← 검증·바인딩
│   ├── Validator / Errors / DataBinder / BindingResult
│   ├── annotation/   @Validated, MethodValidation 설정
│   ├── beanvalidation/  JSR-303(Bean Validation) 어댑터
│   └── method/       메서드 파라미터 검증
│
├── format/                          ← 타입 ↔ 문자열 포매팅
│   ├── Formatter / Parser / Printer / FormatterRegistry
│   ├── annotation/   @NumberFormat·@DateTimeFormat
│   ├── datetime/ , number/   기본 포매터들
│   └── support/      FormattingConversionService
│
├── stereotype/   @Component·@Service·@Repository·@Controller·@Indexed
├── ui/           Model / ModelMap (뷰 모델)
├── jmx/  jndi/  scripting/  ejb/  instrument/  resilience/   (부가 통합)
```

각 챕터는 위 맵에서 굵은 줄기(`context`, `scheduling`, `cache`, `validation/format`)를 하나씩 따라가며, "왜 존재하고 호출되면 무슨 일이 일어나는가"를 소스 기준으로 풀어낸다.
