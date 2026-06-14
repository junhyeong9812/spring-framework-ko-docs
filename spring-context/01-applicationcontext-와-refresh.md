# 01. ApplicationContext와 refresh() 부팅 시퀀스

## 무엇을 / 왜

`BeanFactory`는 "빈을 요청하면 만들어 주는" 최소한의 컨테이너다. `ApplicationContext`는 그 위에 **부팅이라는 개념**을 추가한다. 즉, 누가 `getBean()`을 호출하기 전에 컨테이너가 스스로 한 번 "정리·준비"하는 단계를 거치는데, 이것이 `refresh()`다.

이 챕터는 두 가지를 다룬다. (1) `ApplicationContext`가 `BeanFactory`에 비해 추가로 약속하는 책임이 무엇인가. (2) `refresh()` 한 번에 어떤 일이 어떤 순서로 벌어지는가. 이 부팅 시퀀스를 이해하면 나머지 모든 기능(`@Configuration` 처리, 이벤트, 라이프사이클, AOP 프록시)이 "refresh의 어느 칸에 끼워지는가"로 자연스럽게 정리된다.

## 핵심 타입

```
              ┌──────────────────────────┐
              │   BeanFactory            │  (spring-beans) 빈 조회의 최소 계약
              └────────────┬─────────────┘
                           │ 확장
              ┌────────────▼─────────────┐
              │   ApplicationContext     │  + 환경/메시지/이벤트/리소스/계층
              │   (읽기 전용 클라이언트 뷰) │
              └────────────┬─────────────┘
                           │ + 부팅/종료 SPI
              ┌────────────▼─────────────┐
              │ ConfigurableApplication  │  refresh(), close(), getBeanFactory()
              │ Context                  │  start()/stop() (Lifecycle)
              └────────────┬─────────────┘
                           │ 템플릿 메서드 구현
              ┌────────────▼─────────────┐
              │ AbstractApplicationContext │  refresh()의 12단계 골격
              └──────┬──────────────┬─────┘
                     │              │
        ┌────────────▼───┐   ┌──────▼──────────────────────┐
        │ Generic        │   │ AbstractRefreshable          │
        │ ApplicationCtx │   │ ApplicationContext           │
        │ (BeanFactory   │   │ (refresh마다 BeanFactory 재생성)│
        │  내부 보유)     │   └──────┬──────────────────────┘
        └──┬─────────────┘          │
           │                ┌───────▼────────────┐
   ┌───────▼──────────┐     │ AbstractXmlApplica  │
   │ AnnotationConfig │     │ tionContext         │
   │ ApplicationCtx   │     │  → ClassPathXml...   │
   │ (Generic 기반)    │     └─────────────────────┘
   └──────────────────┘
```

`ApplicationContext`는 `ListableBeanFactory`, `HierarchicalBeanFactory`, `MessageSource`, `ApplicationEventPublisher`, `ResourcePatternResolver`, `EnvironmentCapable`을 한꺼번에 상속한다. 즉 "빈 조회 + 국제화 + 이벤트 + 리소스 로딩 + 환경"을 하나의 객체로 묶은 **퍼사드**다.

`ConfigurableApplicationContext`는 여기에 부팅용 메서드를 더한다 (`ConfigurableApplicationContext`).

```java
public interface ConfigurableApplicationContext extends ApplicationContext, Lifecycle, Closeable {
    void refresh() throws BeansException, IllegalStateException;
    ConfigurableListableBeanFactory getBeanFactory();
    void addBeanFactoryPostProcessor(BeanFactoryPostProcessor postProcessor);
    void close();
    // ENVIRONMENT_BEAN_NAME, CONVERSION_SERVICE_BEAN_NAME, BOOTSTRAP_EXECUTOR_BEAN_NAME ...
}
```

이 인터페이스가 노출하는 상수들(`messageSource`, `applicationEventMulticaster`, `conversionService`, `loadTimeWeaver`, `bootstrapExecutor` 등 빈 이름)이 곧 "컨테이너가 특별히 찾아보는 약속된 이름"이다.

## 동작 흐름: refresh() 12단계

`AbstractApplicationContext.refresh()`는 **템플릿 메서드 패턴**의 교과서다. 전체가 `startupShutdownLock`으로 보호되어 동시에 두 번 부팅되지 않는다.

```
refresh()
  │  startupShutdownLock.lock()
  ▼
1. prepareRefresh()            active=true, 프로퍼티소스 초기화,
  │                            필수 프로퍼티 검증, earlyApplicationEvents 버퍼 생성
  ▼
2. obtainFreshBeanFactory()    refreshBeanFactory() → 내부 BeanFactory 확보
  │                            (Generic은 그대로, Refreshable은 새로 만들고 정의 로딩)
  ▼
3. prepareBeanFactory(bf)      ClassLoader/SpEL 리졸버 설정,
  │                            ApplicationContextAwareProcessor 등록,
  │                            *Aware 의존성 무시 등록, environment/systemProperties 싱글톤 등록
  ▼
4. postProcessBeanFactory(bf)  서브클래스 훅 (웹 컨텍스트가 스코프 등록 등)
  ▼
5. invokeBeanFactoryPostProcessors(bf)   ★ 여기서 @Configuration 파싱·빈정의 생성
  │                                       (ConfigurationClassPostProcessor 동작)
  ▼
6. registerBeanPostProcessors(bf)   @Autowired/@Async/@Cacheable용 BPP들을 우선순위로 등록
  ▼
7. initMessageSource()         "messageSource" 빈 확보, 없으면 부모 위임 Delegating 사용
  ▼
8. initApplicationEventMulticaster()  "applicationEventMulticaster" 확보, 없으면 Simple 생성
  ▼
9. onRefresh()                 서브클래스 훅 (웹: 내장 서버 생성 등)
  ▼
10. registerListeners()        ApplicationListener 빈 등록, 버퍼된 earlyEvents 발행
  ▼
11. finishBeanFactoryInitialization(bf)  ★ 비-지연(non-lazy) 싱글톤 전부 인스턴스화
  │                                       conversionService 확정, 임베디드 값 리졸버 확정
  ▼
12. finishRefresh()            LifecycleProcessor 초기화 → 모든 SmartLifecycle.start(),
                               ContextRefreshedEvent 발행
```

실패하면 `catch` 블록에서 이미 시작된 `Lifecycle` 빈을 멈추고(`lifecycleProcessor.stop()`), 생성된 싱글톤을 파괴(`destroyBeans()`)한 뒤 예외를 다시 던진다. 즉 **부분적으로 떠오른 컨테이너를 깨끗이 되돌린다**.

3단계 `prepareBeanFactory`의 핵심은 "프레임워크가 약속한 콜백 배선"이다.

```java
beanFactory.addBeanPostProcessor(new ApplicationContextAwareProcessor(this));
beanFactory.ignoreDependencyInterface(EnvironmentAware.class);
// ... ResourceLoaderAware, ApplicationEventPublisherAware, MessageSourceAware, ApplicationContextAware

beanFactory.registerResolvableDependency(BeanFactory.class, beanFactory);
beanFactory.registerResolvableDependency(ResourceLoader.class, this);
beanFactory.registerResolvableDependency(ApplicationEventPublisher.class, this);
beanFactory.registerResolvableDependency(ApplicationContext.class, this);
beanFactory.addBeanPostProcessor(new ApplicationListenerDetector(this));
```

- `ApplicationContextAwareProcessor`는 빈 초기화 직전에 `xxxAware` 인터페이스를 보고 컨텍스트·환경·리소스로더 등을 **세터로 밀어넣는다**. 그래서 `*Aware`는 `ignoreDependencyInterface`로 자동주입 대상에서 제외된다 (수동 주입이므로).
- `registerResolvableDependency`는 `@Autowired ApplicationContext ctx` 같은 주입을 가능하게 한다. 컨텍스트 자신은 빈이 아니지만 "이 타입을 주입 요청하면 나를 주라"고 등록하는 것이다.

## 핵심 메서드

- **`obtainFreshBeanFactory()`** — 추상 메서드 `refreshBeanFactory()`를 호출한다. `GenericApplicationContext`는 생성자에서 만든 단일 `DefaultListableBeanFactory`를 그대로 쓰므로 두 번째 `refresh()`를 거부한다(부팅 1회용). 반면 `AbstractRefreshableApplicationContext`는 매번 **기존 팩토리를 버리고 새로 만들어** 빈 정의를 다시 로딩한다 — XML 컨텍스트의 리로딩 능력이 여기서 나온다.

- **`invokeBeanFactoryPostProcessors()`** — `PostProcessorRegistrationDelegate`에 위임한다. 여기서 `BeanDefinitionRegistryPostProcessor`(특히 `ConfigurationClassPostProcessor`)가 먼저 돌아 **새 빈 정의를 등록**하고, 그다음 일반 `BeanFactoryPostProcessor`가 정의를 수정한다. 이 단계가 끝나야 "어떤 빈들이 있는지"가 확정된다. (자세한 처리는 02장)

- **`finishBeanFactoryInitialization()`** — `beanFactory.preInstantiateSingletons()`를 호출해 지연 로딩이 아닌 모든 싱글톤을 미리 생성한다. 애플리케이션 시작 시점에 대부분의 빈이 만들어지고 의존성·AOP 프록시가 확정되는 것이 이 칸이다.

- **`finishRefresh()`** — `getLifecycleProcessor().onRefresh()`로 `SmartLifecycle` 빈을 phase 순서대로 start하고, `ContextRefreshedEvent`를 발행한다. 부팅 완료 신호.

- **`close()` / `doClose()`** — `ContextClosedEvent` 발행 → `LifecycleProcessor.onClose()`로 역순 stop → 싱글톤 파괴(`destroyBeans`) → 내부 팩토리 닫기. `registerShutdownHook()`을 호출해 두면 JVM 종료 시 `SpringContextShutdownHook` 스레드가 이를 대신 수행한다.

## 설계 포인트 / 확장점

- **템플릿 메서드 + 훅**: `refresh()`는 골격을 고정하고 `postProcessBeanFactory`, `onRefresh` 같은 protected 훅만 서브클래스에 연다. 웹 컨텍스트가 동일 시퀀스에 "서블릿 스코프 등록", "내장 톰캣 기동"을 끼워넣을 수 있는 이유다.
- **모든 게 빈으로**: MessageSource, EventMulticaster, LifecycleProcessor는 "약속된 이름의 빈이 있으면 그것을, 없으면 기본 구현을" 쓴다. 사용자는 동일 이름 빈을 정의하기만 하면 인프라를 갈아끼울 수 있다.
- **`GenericApplicationContext` vs `Refreshable`**: 코드 기반(annotation) 설정은 보통 `GenericApplicationContext` 계열(`AnnotationConfigApplicationContext`)을 쓰고, 리소스에서 정의를 다시 읽어야 하는 XML 계열은 `Refreshable`을 쓴다. 둘 다 같은 `refresh()` 골격을 공유한다.
- **확장점**: `ApplicationContextInitializer`(refresh 전에 컨텍스트를 손봄), `BeanFactoryPostProcessor`(정의 수정), `ApplicationListener`(이벤트 수신)가 외부에서 부팅에 개입하는 3대 훅이다.

## 정리

`ApplicationContext`는 `BeanFactory`에 환경·이벤트·국제화·리소스를 묶은 퍼사드이고, `ConfigurableApplicationContext.refresh()`는 그 컨테이너를 한 번에 떠올리는 12단계 템플릿이다. 핵심은 "특수 빈을 감지해 배선하고(3단계), `@Configuration`을 파싱해 정의를 확정하고(5단계), 싱글톤을 미리 만든 뒤(11단계), 라이프사이클을 시작하고 이벤트를 쏜다(12단계)"는 흐름이며, 이 모듈의 다른 모든 기능은 이 시퀀스의 특정 칸에 후처리기로 끼워진다.
