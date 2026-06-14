# 02. 프록시 생성 — JDK 동적 프록시 vs CGLIB

## 무엇을 / 왜

챕터 1에서 본 Advisor·TargetSource를 실제로 가로채기 위해서는 **대상과 같은 타입으로 행세하는 대리 객체(프록시)** 가 필요하다. 이 챕터는 그 프록시가 만들어지는 경로를 따라간다. 핵심 질문은 둘이다. (1) 설정(어드바이저·대상·인터페이스)은 어디에 보관되는가? (2) JDK 동적 프록시와 CGLIB 중 무엇이 언제 선택되는가?

## 핵심 타입

```
   ProxyConfig                 (proxyTargetClass, exposeProxy, optimize, frozen 플래그)
       ▲
   AdvisedSupport  implements Advised   ★ "프록시 설정의 보관소"
       │   - TargetSource targetSource
       │   - List<Advisor> advisors
       │   - List<Class> interfaces
       │   - methodCache (메서드별 인터셉터 체인 캐시)
       ▲
   ProxyCreatorSupport         createAopProxy() → AopProxyFactory에 위임
       ▲
   ┌───┴────────────────┬─────────────────────┐
ProxyFactory     ProxyFactoryBean      (autoproxy creator가 내부 생성)
(프로그램적 사용)  (FactoryBean으로 빈 등록)


   AopProxyFactory  ──createAopProxy(AdvisedSupport)──▶  AopProxy
       │ DefaultAopProxyFactory                          │ getProxy(ClassLoader)
       │                                                 │ getProxyClass(ClassLoader)
       └─선택─┬──────────────────┬─────                  ▲
              ▼                  ▼                ┌───────┴────────┐
        JdkDynamicAopProxy  ObjenesisCglibAopProxy │  실제 프록시 객체 │
        (InvocationHandler)  (extends CglibAopProxy)└────────────────┘
```

### AdvisedSupport — 프록시 한 개분의 모든 설정

`AdvisedSupport`는 **"이 프록시는 어떤 대상을, 어떤 인터페이스로, 어떤 어드바이저들로 감쌀 것인가"** 를 담는 상태 객체다. `Advised` 인터페이스를 구현하므로, 생성된 프록시를 `Advised`로 캐스팅해 런타임에 어드바이저를 들여다보거나 바꿀 수도 있다.

```java
public class AdvisedSupport extends ProxyConfig implements Advised {
    TargetSource targetSource = EMPTY_TARGET_SOURCE;   // 기본: 대상 없음
    private List<Advisor> advisors = new ArrayList<>();
    private List<Class<?>> interfaces = new ArrayList<>();
    private AdvisorChainFactory advisorChainFactory = DefaultAdvisorChainFactory.INSTANCE;
    private transient Map<MethodCacheKey, List<Object>> methodCache;  // 메서드별 체인 캐시
    ...
}
```

여기서 두 가지가 중요하다.

- `addAdvice(...)`로 단순 Advice를 넣으면 내부에서 `DefaultPointcutAdvisor`로 감싸 `advisors` 리스트에 넣는다. 즉 보관 단위는 항상 `Advisor`다.
- `methodCache`는 메서드별로 계산된 인터셉터 체인을 캐싱한다. 같은 메서드가 다시 호출될 때 챕터 3의 체인 계산을 반복하지 않기 위함이다. 어드바이스가 바뀌면(`adviceChanged()`) 캐시를 비운다.

### ProxyConfig — 프록시 동작 플래그

부모 클래스 `ProxyConfig`는 프록시 전반의 스위치를 갖는다.

- `proxyTargetClass`: `true`면 인터페이스 대신 클래스 자체를 CGLIB으로 프록시.
- `exposeProxy`: `true`면 현재 프록시를 `AopContext`의 ThreadLocal에 노출(자기 호출 시 프록시를 다시 얻기 위함).
- `optimize`: CGLIB 최적화 선호.
- `frozen`: 설정 고정(프록시 생성 후 어드바이저 변경 금지) → 최적화 여지.

### ProxyFactory — 프로그램적 진입점

`ProxyFactory`는 컨테이너 없이 코드로 프록시를 만드는 가장 단순한 출입구다.

```java
ProxyFactory pf = new ProxyFactory(myTarget);     // 대상의 모든 인터페이스를 프록시
pf.addAdvice(new MyMethodInterceptor());
MyService proxy = (MyService) pf.getProxy();
```

`getProxy()`는 부모 `ProxyCreatorSupport.createAopProxy()`를 호출하고, 그 결과 `AopProxy.getProxy()`를 부른다.

```java
// ProxyFactory
public Object getProxy() {
    return createAopProxy().getProxy();
}
// ProxyCreatorSupport
protected final synchronized AopProxy createAopProxy() {
    if (!this.active) { activate(); }                 // 최초 1회 리스너 통지
    return getAopProxyFactory().createAopProxy(this); // AdvisedSupport(this)를 넘김
}
```

`this`(=AdvisedSupport)를 `AopProxyFactory`에 그대로 넘긴다는 점이 핵심이다. 설정 객체와 프록시 생성기가 분리돼 있어, 같은 설정으로 JDK든 CGLIB든 만들 수 있다.

## 동작 흐름 — JDK냐 CGLIB냐

`DefaultAopProxyFactory.createAopProxy()`가 전략을 결정한다. 이 분기 규칙은 외워둘 가치가 있다.

```java
public AopProxy createAopProxy(AdvisedSupport config) {
    if (config.isOptimize() || config.isProxyTargetClass()
            || !config.hasUserSuppliedInterfaces()) {
        Class<?> targetClass = config.getTargetClass();
        if (targetClass == null && config.getProxiedInterfaces().length == 0) {
            throw new AopConfigException("... interface or target required ...");
        }
        if (targetClass == null || targetClass.isInterface()
                || Proxy.isProxyClass(targetClass) || ClassUtils.isLambdaClass(targetClass)) {
            return new JdkDynamicAopProxy(config);     // 대상이 인터페이스/프록시/람다
        }
        return new ObjenesisCglibAopProxy(config);     // 일반 클래스 → CGLIB
    }
    else {
        return new JdkDynamicAopProxy(config);          // 사용자 인터페이스 지정 → JDK
    }
}
```

```
   createAopProxy(config)
        │
   optimize? proxyTargetClass? 또는 사용자가 인터페이스를 안 줬는가?
        │
   ┌────┴─────┐
   아니오      예
   │           │
   JDK 프록시   targetClass 검사
              │
        인터페이스/이미 프록시/람다인가?
        ┌─────┴──────┐
        예            아니오
        │             │
     JDK 프록시     CGLIB 프록시 (ObjenesisCglibAopProxy)
```

정리하면:

- **사용자가 프록시할 인터페이스를 명시**했고 `proxyTargetClass`/`optimize`가 꺼져 있으면 → **JDK 동적 프록시**.
- `proxyTargetClass=true`거나, **대상이 구현한 인터페이스가 없으면** → **CGLIB**(클래스를 상속해 프록시).
- 대상 클래스 자체가 인터페이스거나 이미 프록시·람다면 CGLIB이 불가능하므로 JDK로 회귀.

### JDK 경로 — InvocationHandler

`JdkDynamicAopProxy`는 `InvocationHandler`이면서 `AopProxy`다. `getProxy()`는 표준 JDK API를 부른다.

```java
public Object getProxy(ClassLoader classLoader) {
    return Proxy.newProxyInstance(
        determineClassLoader(classLoader), this.cache.proxiedInterfaces, this);  // this == handler
}
```

생성 시 `AopProxyUtils.completeProxiedInterfaces()`로 프록시가 구현할 인터페이스 목록을 확정한다. 사용자 인터페이스에 더해 `SpringProxy`(프록시 식별용 마커), `Advised`(런타임 설정 접근용), `DecoratingProxy`(원본 타입 조회용)를 자동으로 추가한다. 이 메타데이터는 `ProxiedInterfacesCache`에 캐싱되어 `equals`/`hashCode`가 인터페이스에 정의됐는지까지 미리 계산한다.

JDK 프록시는 **인터페이스에 선언된 메서드만** 가로챌 수 있다는 한계가 있다. 실제 호출이 가로채진 뒤 무슨 일이 일어나는지는 챕터 3에서 `invoke()`를 정밀하게 본다.

### CGLIB 경로 — 서브클래스 생성

`CglibAopProxy`는 `Enhancer`로 **대상 클래스를 상속한 서브클래스**를 런타임 생성하고, 메서드를 오버라이드해 가로챈다. 인터페이스가 없어도 되고, 인터페이스에 없는 public/protected 메서드도 가로챌 수 있다. 대신 `final` 클래스/메서드는 오버라이드할 수 없어 프록시 대상에서 제외된다.

CGLIB 프록시는 메서드 종류별로 서로 다른 콜백을 등록한다(소스의 콜백 인덱스 상수).

```
   AOP_PROXY(0)      : 어드바이스가 있는 메서드 → 인터셉터 체인 실행
   INVOKE_TARGET(1)  : 어드바이스 없음 → 대상 직접 호출 (정적 TargetSource)
   NO_OVERRIDE(2)    : 가로채지 않음
   DISPATCH_TARGET(3): 대상으로 직접 디스패치
   DISPATCH_ADVISED(4): Advised 인터페이스 메서드 처리
   INVOKE_EQUALS(5) / INVOKE_HASHCODE(6) : equals/hashCode 특별 처리
```

`CallbackFilter`가 각 메서드를 위 콜백 중 하나에 매핑해서, 어드바이스가 없는 메서드는 체인 생성 없이 대상으로 곧장 보낸다(최적화). `ObjenesisCglibAopProxy`는 Objenesis를 써서 **생성자를 호출하지 않고** 프록시 인스턴스를 만든다 — 대상의 생성자가 부작용을 갖거나 인자가 까다로워도 안전하게 프록시화할 수 있다.

## 핵심 메서드

- `ProxyCreatorSupport.createAopProxy()`: 최초 호출 시 `active=true`로 전환하고 `AdvisedSupportListener`에 통지한 뒤, 설정된 `AopProxyFactory`에 자신(설정)을 넘겨 프록시를 만든다.
- `DefaultAopProxyFactory.createAopProxy()`: 위의 분기 규칙으로 JDK/CGLIB 결정.
- `AopProxyUtils.completeProxiedInterfaces()`: 사용자 인터페이스에 `SpringProxy`·`Advised`·`DecoratingProxy`를 합쳐 최종 프록시 인터페이스 집합을 만든다.
- `AdvisedSupport.adviceChanged()`: 어드바이저가 변경되면 `methodCache`를 무효화한다(설정 변경의 반영).

## 설계 포인트 / 확장점

- **전략 패턴**: 설정(`AdvisedSupport`)과 생성 전략(`AopProxyFactory`)을 분리해, 같은 설정으로 다른 프록시 메커니즘을 꽂을 수 있다. `setAopProxyFactory()`로 커스텀 전략 주입 가능.
- **JDK vs CGLIB 트레이드오프**: JDK는 인터페이스 기반·표준 API·빠른 생성. CGLIB은 클래스 상속·인터페이스 불필요·더 많은 메서드 커버, 대신 `final` 제약과 Objenesis 의존. Spring Boot는 기본적으로 `proxyTargetClass=true`(CGLIB)를 선호한다.
- **메타데이터 캐싱**: `ProxiedInterfacesCache`, `methodCache`가 프록시 생성·호출 경로의 반복 계산을 제거한다.
- **마커 인터페이스 자동 부착**: 생성된 프록시는 항상 `SpringProxy`(이게 프록시인지)·`Advised`(설정 접근)·`DecoratingProxy`(원본 타입)를 구현하므로, 프레임워크 다른 부분이 프록시를 식별·역참조할 수 있다.

## 정리

프록시 생성은 **설정 객체(`AdvisedSupport`) → 생성 전략(`DefaultAopProxyFactory`) → 실제 프록시(`JdkDynamicAopProxy` / `CglibAopProxy`)** 의 3단계다. 인터페이스를 명시하면 JDK 동적 프록시, 클래스를 직접 감싸야 하면 CGLIB이 선택된다. JDK는 `InvocationHandler`로, CGLIB은 서브클래싱+콜백으로 메서드를 가로챈다. 다음 챕터는 가로챈 그 순간 인터셉터 체인이 어떻게 구성되고 흐르는지를 본다.
