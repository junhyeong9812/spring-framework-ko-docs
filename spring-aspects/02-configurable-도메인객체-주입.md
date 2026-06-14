# 02 · @Configurable — Spring이 만들지 않은 객체에 DI 꽂기

> 패키지: `org.springframework.beans.factory.aspectj`, `org.springframework.context.annotation.aspectj`

## 무엇을 / 왜

도메인 객체는 보통 `new Order(...)`처럼 코드에서 직접 생성하거나, JPA/직렬화 메커니즘이 만들어 준다. 이런 객체는 **Spring 컨테이너를 거치지 않기 때문에** `@Autowired` 필드가 채워지지 않는다. 그래서 전통적으로 도메인 객체에는 리포지토리·서비스를 주입할 수 없었고, "빈약한 도메인 모델"이 강요됐다.

`@Configurable`은 이 제약을 깬다. 클래스에 `@Configurable`을 붙이고 위빙을 활성화하면, **그 클래스의 인스턴스가 생성되는 바로 그 순간**(생성자 실행 시점) 애스펙트가 끼어들어 Spring 컨테이너에서 의존성을 찾아 주입한다. `new`로 만들어도, 역직렬화로 부활해도 DI가 걸린다. 이것이 spring-aspects가 spring-aop만으로는 절대 못 하는, 이 모듈의 **고유 가치**다.

이 챕터는 두 패키지를 함께 다룬다. `beans.factory.aspectj`가 실제 위빙 애스펙트이고, `context.annotation.aspectj`가 그것을 켜는 스위치(`@EnableSpringConfigured`)다.

## 핵심 타입

```
                  AbstractDependencyInjectionAspect.aj
                  ├─ 생성/역직렬화 조인포인트 골격
                  ├─ before/after advice 3개
                  └─ abstract configureBean(Object)
                              ▲
                              │ extends
        AbstractInterfaceDrivenDependencyInjectionAspect.aj
        ├─ DI 대상 = ConfigurableObject 구현 타입
        ├─ readResolve() ITD 도입 (역직렬화 재주입)
        └─ ConfigurableDeserializationSupport 내부 인터페이스
                ▲                                    ▲
       extends │                          extends    │
  AnnotationBeanConfigurerAspect.aj        GenericInterfaceDriven...Aspect<I>
  ├─ inConfigurableBean() = @Configurable  ├─ inConfigurableBean() = within(I+)
  ├─ declare parents:                      └─ 사용자가 configure(I) 구현
  │    @Configurable * implements              (애너테이션 없이 타입세이프 DI)
  │    ConfigurableObject
  └─ configureBean → BeanConfigurerSupport

  [활성화 스위치]
  @EnableSpringConfigured ──@Import──▶ SpringConfiguredConfiguration
                                       └─ @Bean AnnotationBeanConfigurerAspect.aspectOf()

  ConfigurableObject : 빈 마커 인터페이스. "이 객체는 애스펙트로 DI 받겠다"
```

- **`ConfigurableObject`**: 메서드 없는 마커 인터페이스. DI 대상임을 타입으로 표시한다.
- **`AbstractDependencyInjectionAspect`**: "객체가 생성/역직렬화될 때 `configureBean()`을 부른다"는 골격만 정의. 무엇이 대상인지, configureBean이 무엇을 하는지는 하위에 위임.
- **`AbstractInterfaceDrivenDependencyInjectionAspect`**: 대상을 `ConfigurableObject` 구현 타입으로 못 박고, 역직렬화 대응 로직(`readResolve()` 도입)을 추가.
- **`AnnotationBeanConfigurerAspect`**: `@Configurable`이 붙은 클래스를 대상으로 삼는 **구체 애스펙트**. 실제 DI는 spring-beans의 `BeanConfigurerSupport`에 위임.
- **`GenericInterfaceDrivenDependencyInjectionAspect<I>`**: 애너테이션 없이, 사용자가 직접 서브 애스펙트를 만들어 특정 타입 `I`에 타입세이프하게 DI를 거는 확장 경로.

## 동작 흐름 1 — `new`로 만든 `@Configurable` 객체에 주입

```java
@Configurable
public class Order {
    @Autowired private PricingService pricingService; // 컨테이너 밖에서 생성돼도 채워진다
    ...
}

Order o = new Order();   // ← 이 시점에 애스펙트가 끼어든다
```

```
new Order()
   │
   │ AspectJ가 Order 생성자에 위빙해 둔 코드
   ▼
AbstractDependencyInjectionAspect.after(bean) returning
   │   조건: beanConstruction(bean)               (= 객체 생성 조인포인트)
   │       && postConstructionCondition()         (= 가장 구체적 서브타입 + 생성 후 주입)
   │       && inConfigurableBean()                (= @this(Configurable))
   ▼
configureBean(bean)
   │   (AnnotationBeanConfigurerAspect 구현)
   ▼
BeanConfigurerSupport.configureBean(bean)
   │
   ▼  AnnotationBeanWiringInfoResolver가 @Configurable에서 빈 이름/autowire 모드 해석
   ▼  컨테이너에서 의존성 찾아 bean 필드/프로퍼티에 주입
Order 인스턴스 DI 완료
```

`AbstractDependencyInjectionAspect`는 **생성 전 주입**과 **생성 후 주입** 두 가지를 모두 지원한다.

```
// AbstractDependencyInjectionAspect (발췌)
before(Object bean) :                       // 생성자 본문 실행 "전" 주입
    beanConstruction(bean) && preConstructionCondition() && inConfigurableBean() {
    configureBean(bean);
}
after(Object bean) returning :              // 생성자 본문 실행 "후" 주입 (기본값)
    beanConstruction(bean) && postConstructionCondition() && inConfigurableBean() {
    configureBean(bean);
}
```

`@Configurable(preConstruction = true)`이면 `preConstructionConfiguration()` pointcut이 활성화돼 **생성자 본문이 돌기 전에** 의존성이 채워진다(생성자 안에서 주입된 협력 객체를 쓰고 싶을 때). 기본값은 false이므로 생성 후 주입이다. 이 분기는 `mostSpecificSubTypeConstruction()`(가장 구체적인 클래스의 초기화 조인 포인트만 선택)과 결합해, 상속 계층이 있어도 **주입이 정확히 한 번만** 일어나게 한다.

## 동작 흐름 2 — 역직렬화된 객체 재주입

직렬화로 저장됐다가 복원된 객체는 생성자를 거치지 않으므로 위 흐름으로는 못 잡는다. `AbstractInterfaceDrivenDependencyInjectionAspect`는 영리한 우회로를 쓴다.

```
[문제] 역직렬화는 생성자를 호출하지 않는다 → before/after(construction)로 못 잡음

[해법] Java 직렬화가 호출해 주는 readResolve()에 advice를 건다
   1) declare parents: ConfigurableObject+ && Serializable+
                        implements ConfigurableDeserializationSupport;
      → 직렬화 가능한 모든 ConfigurableObject에 마커 인터페이스를 ITD로 부여
   2) ITD로 readResolve() 메서드 자체를 도입:
        public Object ConfigurableDeserializationSupport.readResolve() { return this; }
   3) 그 readResolve() 실행을 beanDeserialization pointcut으로 잡아 advice 실행:
        after(bean) returning : beanDeserialization(bean) && inConfigurableBean()
                                → configureBean(bean)
```

`readResolve()`를 고른 이유가 주석에 상세히 적혀 있다. 역직렬화 후 호출되는 후보 메서드 중 `readObject`는 `private`이어야 해서 애스펙트로 도입할 수 없지만, `readResolve()`는 접근 제어자 제약이 없어 도입(ITD)이 가능하다. 사용자 클래스가 이미 `readResolve()`를 갖고 있으면 그쪽이 우선한다(우리는 역직렬화 시점을 "감지"하기만 하면 되므로 문제없다).

## 동작 흐름 3 — `@EnableSpringConfigured`로 켜기

애스펙트가 위빙됐어도, 그 싱글톤에 `BeanFactory`가 주입돼 있어야 컨테이너에서 의존성을 찾을 수 있다. 이 연결을 `@EnableSpringConfigured`가 한다.

```
@Configuration
@EnableSpringConfigured          ──@Import──▶ SpringConfiguredConfiguration
@EnableLoadTimeWeaving           (보통 함께; 로드 타임 위빙 활성화)
class AppConfig { }
                                                      │
                                                      ▼ @Bean
   AnnotationBeanConfigurerAspect.aspectOf()  ── 위버 싱글톤 획득
                                                      │
   그 애스펙트는 BeanFactoryAware → setBeanFactory()로 컨테이너 주입
                                                      │
   이후 어떤 @Configurable 객체가 new 되든 이 싱글톤이 컨테이너로 DI 수행
```

`AnnotationBeanConfigurerAspect`는 `BeanFactoryAware`, `InitializingBean`, `DisposableBean`을 구현해 라이프사이클을 `BeanConfigurerSupport`에 그대로 위임한다. `setBeanFactory`에서 `AnnotationBeanWiringInfoResolver`를 꽂아, 각 `@Configurable` 객체의 애너테이션 속성(빈 이름, autowire 모드, autowire 여부)을 해석할 준비를 한다.

또 하나 중요한 한 줄:

```
// AnnotationBeanConfigurerAspect
declare parents: @Configurable * implements ConfigurableObject;
```

`@Configurable`이 붙은 모든 타입이 자동으로 `ConfigurableObject`를 구현하도록 ITD로 선언한다. 덕분에 상위 애스펙트의 pointcut(`initialization(ConfigurableObject+.new(..))`)이 사용자가 마커 인터페이스를 직접 구현하지 않아도 매칭된다.

## 핵심 메서드

- **`configureBean(Object)`**: 모든 흐름이 최종적으로 도달하는 지점. `AnnotationBeanConfigurerAspect`에서 `BeanConfigurerSupport.configureBean()`으로 위임돼 실제 의존성 주입을 수행한다.
- **`inConfigurableBean()`**: "무엇이 DI 대상인가"를 정의하는 pointcut. 애너테이션 방식은 `@this(Configurable)`, 제네릭 방식은 `within(I+)`로 다르게 구현된다.
- **`mostSpecificSubTypeConstruction()`**: `thisJoinPoint.getSignature().getDeclaringType() == thisJoinPoint.getThis().getClass()` 조건으로, 상속 계층의 생성 조인 포인트 중 **가장 구체적인 클래스의 것 하나**만 선택해 중복 주입을 막는다.

## 설계 포인트 / 확장점

- **애너테이션 없는 타입세이프 DI**: `GenericInterfaceDrivenDependencyInjectionAspect<I>`를 상속하면 `@Configurable` 없이도 특정 타입에 DI를 걸 수 있다. 사용자는 AOP 구문 없이 `configure(I bean)`만 구현하면 된다(`declare parents: I implements ConfigurableObject;`로 대상이 자동 지정됨). 클래스에 애너테이션을 못 붙이는 서드파티 타입에 유용하다.
- **컨테이너 비의존 설계**: `configureBean()`은 Spring 없이도 구현 가능하도록 추상화돼 있다(주석 명시). 애스펙트 골격과 주입 구현이 분리돼 있다.
- **로드 타임 위빙 결합**: `@Configurable`은 대상 클래스가 사용자 코드 어디에서나 `new` 될 수 있으므로 보통 LTW(`@EnableLoadTimeWeaving`)와 함께 쓴다.

## 정리

`@Configurable`은 "Spring 컨테이너 밖에서 태어난 객체에도 DI를 주겠다"는 야심을 AspectJ 위빙으로 실현한다. `AbstractDependencyInjectionAspect`가 생성·역직렬화 시점을 advice로 잡고, `AnnotationBeanConfigurerAspect`가 `@Configurable`을 대상으로 지정하며 `BeanConfigurerSupport`에 실제 주입을 위임한다. 역직렬화는 `readResolve()` ITD라는 우회로로 처리하고, `@EnableSpringConfigured`가 애스펙트 싱글톤에 `BeanFactory`를 연결해 전체를 가동시킨다.
