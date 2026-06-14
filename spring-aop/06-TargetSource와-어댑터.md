# 06. TargetSource와 어댑터 레지스트리

## 무엇을 / 왜

지금까지 프록시는 호출을 가로채 인터셉터 체인을 흘린 뒤 **"대상"** 의 실제 메서드를 호출했다(챕터 3). 그런데 그 "대상"은 항상 같은 싱글톤일 필요가 없다. 매 호출마다 풀에서 빌려오거나, 스레드마다 다르거나, 운영 중 통째로 교체될 수도 있다. 그 유연성을 담당하는 것이 `TargetSource`다. 또한 챕터 1에서 봤듯 Spring 고유 어드바이스(`MethodBeforeAdvice` 등)는 인터셉터가 아니므로 체인에 합류하려면 변환이 필요하다 — 그 변환을 맡는 것이 어댑터 레지스트리다. 이 챕터는 이 두 보조 메커니즘을 다룬다.

## 핵심 타입 — TargetSource

```
   TargetSource  (getTarget() / releaseTarget() / isStatic())
        │
        ├ SingletonTargetSource           항상 같은 대상 (isStatic=true) — 기본
        ├ EmptyTargetSource               대상 없음 (introduction 전용 프록시 등)
        │
        ├ HotSwappableTargetSource        swap()으로 런타임 교체
        ├ AbstractLazyCreationTargetSource
        │   └ (지연 생성)
        ├ AbstractBeanFactoryBasedTargetSource    BeanFactory에서 대상 조회
        │   ├ SimpleBeanTargetSource       매 호출 getBean() (scoped proxy가 사용)
        │   ├ LazyInitTargetSource         첫 호출까지 대상 생성 지연
        │   └ AbstractPrototypeBasedTargetSource
        │       ├ PrototypeTargetSource     매 호출 새 프로토타입
        │       ├ ThreadLocalTargetSource   스레드마다 별도 인스턴스
        │       └ AbstractPoolingTargetSource
        │           └ CommonsPool2TargetSource  객체 풀에서 대여/반납
        │
        └ dynamic/  AbstractRefreshableTargetSource  주기적 갱신
```

`TargetSource`가 한 겹 끼어든 덕분에 챕터 3의 `invoke()`는 **대상의 생명주기를 전혀 몰라도 된다**. `getTarget()`으로 받고, finally에서 `isStatic()`이 아니면 `releaseTarget()`으로 돌려준다 — 그게 풀 반납이든 아무것도 안 하든 TargetSource가 알아서 한다.

### SingletonTargetSource — 기본값

가장 흔한 경우. 대상 하나를 고정 보관하고 `isStatic()=true`를 반환한다. 자동 프록시 생성기가 `new SingletonTargetSource(bean)`으로 빈을 감싸는 게 표준 경로다(챕터 4). `isStatic()=true`이므로 프록시는 `getTarget()` 결과를 캐싱하고 `releaseTarget()`을 건너뛴다.

### HotSwappableTargetSource — 무중단 교체

대상을 **운영 중에 통째로 바꾼다**. 프록시 참조는 그대로 둔 채 내부 대상만 교체하므로, 프록시를 주입받은 모든 곳이 자동으로 새 대상을 보게 된다.

```java
public class HotSwappableTargetSource implements TargetSource, Serializable {
    private Object target;

    public synchronized Object getTarget() { return this.target; }

    public synchronized Object swap(Object newTarget) {   // ★ 런타임 교체
        Assert.notNull(newTarget, "Target object must not be null");
        Object old = this.target;
        this.target = newTarget;
        return old;
    }
}
```

`swap()`과 `getTarget()`이 `synchronized`로 보호되어, 교체 도중의 호출도 일관된 대상을 본다.

### ThreadLocalTargetSource — 스레드별 인스턴스

스레드마다 독립적인 대상을 부여한다. 스레드별 상태를 가진 빈을 안전하게 공유 프록시 뒤에 둘 때 쓴다.

```java
public Object getTarget() throws BeansException {
    ++this.invocationCount;
    Object target = this.targetInThread.get();
    if (target == null) {
        target = newPrototypeInstance();      // 이 스레드 전용 인스턴스 생성
        this.targetInThread.set(target);
        synchronized (this.targetSet) { this.targetSet.add(target); }
    } else {
        ++this.hitCount;
    }
    return target;
}
```

`targetSet`으로 생성한 모든 스레드별 대상을 추적해, BeanFactory 종료 시 `destroy()`로 정리한다. `invocationCount`/`hitCount`는 `ThreadLocalTargetSourceStats`로 노출돼 모니터링에 쓰인다. 프로토타입 기반(`AbstractPrototypeBasedTargetSource`)이라 매 인스턴스는 컨테이너의 프로토타입 빈으로 새로 만들어진다.

### 풀링 — CommonsPool2TargetSource

`getTarget()`에서 객체 풀에서 인스턴스를 빌리고, `releaseTarget()`에서 반납한다. 그래서 챕터 3의 `invoke()`가 "가능한 한 늦게 `getTarget()`, finally에서 `releaseTarget()`" 패턴을 지키는 것이다 — 풀 객체를 점유하는 시간을 최소화하기 위함.

## 핵심 타입 — 어댑터 레지스트리

```
   AdvisorAdapterRegistry
        │   getInterceptors(Advisor) : MethodInterceptor[]   ← 핵심
        │   wrap(Object advice) : Advisor
        ▲
   DefaultAdvisorAdapterRegistry   (GlobalAdvisorAdapterRegistry.getInstance() 싱글톤)
        │   List<AdvisorAdapter> adapters
        ▼
   AdvisorAdapter  (supportsAdvice / getInterceptor)
        ├ MethodBeforeAdviceAdapter     → MethodBeforeAdviceInterceptor
        ├ AfterReturningAdviceAdapter   → AfterReturningAdviceInterceptor
        └ ThrowsAdviceAdapter           → ThrowsAdviceInterceptor
```

챕터 3에서 `DefaultAdvisorChainFactory`가 `registry.getInterceptors(advisor)`를 부르는 장면을 봤다. 그 `registry`가 바로 이것이다. 역할은 **"`Advisor`가 품은 `Advice`를, 실행 가능한 `MethodInterceptor[]`로 변환"** 하는 것.

- `Advice`가 이미 `MethodInterceptor`면 그대로 쓴다.
- `MethodBeforeAdvice`면 `MethodBeforeAdviceAdapter`가 `MethodBeforeAdviceInterceptor`로 감싼다(챕터 1에서 본 그 래퍼).
- `AfterReturningAdvice`, `ThrowsAdvice`도 각 어댑터가 대응 인터셉터로 변환한다.

```java
// MethodBeforeAdviceInterceptor — Spring 어드바이스를 인터셉터로 변환하는 어댑터의 결과물
public Object invoke(MethodInvocation mi) throws Throwable {
    this.advice.before(mi.getMethod(), mi.getArguments(), mi.getThis());  // before 실행
    return mi.proceed();                                                  // 그리고 진행
}
```

이 어댑터 패턴 덕분에 사용자는 친숙한 before/after-returning/throws 어드바이스를 작성하면서도, 엔진은 오직 `MethodInterceptor` 한 종류만 다루면 된다(챕터 1의 "모든 어드바이스는 around로 수렴"의 실현). `AdvisorAdapterRegistry`는 `registerAdvisorAdapter()`로 **커스텀 어드바이스 타입을 지원하도록 확장**할 수 있다.

## 동작 흐름 — 스코프 프록시(ScopedProxyFactoryBean)

TargetSource의 실전 응용으로 스코프 프록시를 보자. request/session 스코프 빈을 싱글톤에 주입하려면, 싱글톤이 받는 참조는 고정이되 실제 대상은 매번 현재 스코프에서 가져와야 한다. `ScopedProxyFactoryBean`이 `SimpleBeanTargetSource`로 이를 구현한다.

```
   싱글톤 빈 A 가 request-scope 빈 B 를 주입받음
        │
   B 자리에 ScopedProxyFactoryBean이 만든 프록시 주입 (고정 참조)
        │  내부: SimpleBeanTargetSource(targetBeanName="scopedTarget.B")
        ▼
   A.use() → BProxy.doThing()
        │  (챕터 3) invoke() → targetSource.getTarget()
        ▼
   SimpleBeanTargetSource.getTarget()
        │  beanFactory.getBean("scopedTarget.B")   ← 매 호출 현재 스코프에서 조회
        ▼
   현재 HTTP 요청의 B 인스턴스 .doThing()
```

`ScopedProxyFactoryBean`은 기본적으로 `proxyTargetClass=true`(클래스 프록시)로 설정되고, 생성된 프록시는 `ScopedObject` 인터페이스도 구현해 스코프에서 대상을 제거/재생성할 수 있게 한다. `getTarget()`이 매번 `getBean()`을 부르므로, 호출 시점의 현재 스코프 인스턴스가 투명하게 연결된다.

## 핵심 메서드

- `TargetSource.getTarget()` / `releaseTarget()`: 대상 획득/반납. `invoke()`의 try/finally와 짝을 이룬다.
- `TargetSource.isStatic()`: `true`면 프록시가 대상을 캐싱하고 반납을 생략(`SingletonTargetSource`).
- `HotSwappableTargetSource.swap()`: 런타임 대상 교체.
- `AdvisorAdapterRegistry.getInterceptors(Advisor)`: Advice → MethodInterceptor[] 변환. 챕터 3 체인 조립의 마지막 변환 단계.
- `DefaultAdvisorAdapterRegistry.registerAdvisorAdapter()`: 커스텀 어드바이스 타입 지원 확장점.

## 설계 포인트 / 확장점

- **간접 참조의 위력**: `TargetSource` 한 겹으로 풀링·핫스왑·스레드로컬·스코프·지연생성을 모두 프록시 로직 변경 없이 지원한다. `invoke()`는 단일 코드 경로를 유지한다.
- **정적/동적 대상 최적화**: `isStatic()`으로 캐싱 가능 여부를 알려, 싱글톤 대상은 매 호출 조회 비용을 없앤다.
- **어댑터 패턴으로 모델 단일화**: 다양한 어드바이스 종류를 `MethodInterceptor`로 환원해 엔진을 단순하게 유지하고, 레지스트리 등록으로 새 어드바이스 타입을 열어 둔다.
- **컨테이너 통합**: BeanFactory 기반 TargetSource(`SimpleBeanTargetSource`·`LazyInitTargetSource`)와 스코프 프록시(`ScopedProxyFactoryBean`)가 AOP와 IoC 스코프를 연결한다.

## 정리

`TargetSource`는 "프록시가 최종적으로 호출을 위임할 대상"을 추상화해, 싱글톤·핫스왑·스레드로컬·풀링·스코프 같은 다양한 대상 공급 전략을 프록시 로직과 분리한다. `invoke()`의 `getTarget()`/`releaseTarget()` 패턴이 이를 떠받친다. 한편 어댑터 레지스트리(`AdvisorAdapterRegistry`)는 Spring 고유 before/after 어드바이스를 `MethodInterceptor`로 변환해, 챕터 3의 단일 인터셉터 체인 모델로 모든 어드바이스를 수렴시킨다. 이로써 spring-aop의 전체 그림 — 추상화(1) → 프록시(2) → 체인(3) → 자동화(4) → AspectJ(5) → 대상·어댑터(6) — 가 완성된다.
