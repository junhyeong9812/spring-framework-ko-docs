# 05. @AspectJ 지원

## 무엇을 / 왜

대부분의 Spring 사용자는 `Advisor`나 `MethodInterceptor`를 직접 구현하지 않는다. 대신 `@Aspect` 클래스 안에 `@Around`/`@Before`/`@Pointcut` 애너테이션을 붙여 선언한다. 이 챕터는 그 **@AspectJ 스타일 선언이 어떻게 챕터 1~4의 Advisor·Interceptor 모델로 번역되는가**를 다룬다. 주의할 점: Spring은 AspectJ의 **애너테이션과 포인트컷 표현식 문법만 빌려 쓰고**, 위빙(weaving)은 하지 않는다. 여전히 런타임 프록시 기반이다. (AspectJ weaver 라이브러리는 포인트컷 표현식 *파싱*에만 쓰인다.)

## 핵심 타입

```
   @Aspect 클래스 (사용자 작성)
        │  AnnotationAwareAspectJAutoProxyCreator.findCandidateAdvisors()
        │  └ BeanFactoryAspectJAdvisorsBuilder.buildAspectJAdvisors()
        ▼
   ReflectiveAspectJAdvisorFactory   ★ 애스펙트 → Advisor[] 변환 공장
        │   getAdvisors(aspectInstanceFactory)
        │   ├ 각 @Before/@After/@Around 메서드마다 getAdvisor()
        │   └ @DeclareParents 필드마다 introduction advisor
        ▼
   InstantiationModelAwarePointcutAdvisorImpl  (PointcutAdvisor)
        │  getPointcut()  → AspectJExpressionPointcut
        │  getAdvice()    → AbstractAspectJAdvice 하위
        ▼
   AbstractAspectJAdvice (MethodInterceptor 또는 어댑트됨)
        ├ AspectJAroundAdvice       (around)
        ├ AspectJMethodBeforeAdvice (before)
        ├ AspectJAfterAdvice        (after/finally)
        ├ AspectJAfterReturningAdvice
        └ AspectJAfterThrowingAdvice
```

### 진입점 — AnnotationAwareAspectJAutoProxyCreator

챕터 4의 `AbstractAdvisorAutoProxyCreator`를 상속하고, **후보 어드바이저 수집 단계에 @AspectJ 처리를 끼워 넣는다**.

```java
protected List<Advisor> findCandidateAdvisors() {
    // 1) 부모: 컨테이너의 Advisor 타입 빈 수집 (챕터 4)
    List<Advisor> advisors = super.findCandidateAdvisors();
    // 2) 추가: @Aspect 빈들을 Advisor로 변환해 합류
    if (this.aspectJAdvisorsBuilder != null) {
        advisors.addAll(this.aspectJAdvisorsBuilder.buildAspectJAdvisors());
    }
    return advisors;
}
```

즉 @AspectJ 어드바이스는 변환만 되면 그 뒤로는 **일반 Advisor와 완전히 동일하게** 챕터 4의 필터·정렬·프록시 경로를 탄다. 또한 `@Aspect` 클래스 자신은 `isInfrastructureClass()`에서 프록시 대상에서 제외한다(애스펙트가 자기 어드바이스에 걸리는 것을 막음).

### 변환 공장 — ReflectiveAspectJAdvisorFactory

`@Aspect` 클래스 하나를 받아 `Advisor` 리스트를 뽑는 핵심이다.

```java
public List<Advisor> getAdvisors(MetadataAwareAspectInstanceFactory aif) {
    Class<?> aspectClass = aif.getAspectMetadata().getAspectClass();
    String aspectName = aif.getAspectMetadata().getAspectName();
    validate(aspectClass);

    // 애스펙트 인스턴스는 한 번만 생성하도록 lazy-singleton 데코레이터로 감쌈
    MetadataAwareAspectInstanceFactory lazyFactory =
            new LazySingletonAspectInstanceFactoryDecorator(aif);

    List<Advisor> advisors = new ArrayList<>();
    for (Method method : getAdvisorMethods(aspectClass)) {   // @Pointcut 제외한 어드바이스 메서드
        Advisor advisor = getAdvisor(method, lazyFactory, 0, aspectName);
        if (advisor != null) advisors.add(advisor);
    }

    // per-target 등 비-싱글톤 애스펙트면 인스턴스화용 synthetic advisor를 맨 앞에
    if (!advisors.isEmpty() && lazyFactory.getAspectMetadata().isLazilyInstantiated()) {
        advisors.add(0, new SyntheticInstantiationAdvisor(lazyFactory));
    }

    // @DeclareParents 필드 → introduction advisor
    for (Field field : aspectClass.getDeclaredFields()) {
        Advisor a = getDeclareParentsAdvisor(field);
        if (a != null) advisors.add(a);
    }
    return advisors;
}
```

메서드 순서에 대한 주석이 흥미롭다. Java 7 이후 리플렉션의 메서드 선언 순서가 불안정해, 어드바이스 정렬을 위해 `declarationOrderInAspect`를 `0`으로 고정하고 별도 비교자(`adviceMethodComparator`)로 어드바이스 종류 우선순위를 매긴다. **JVM 재시작 사이에 어드바이스 순서가 흔들리지 않도록** 하기 위한 안정성 장치다.

### getAdvisor / getAdvice — 애너테이션 → 객체

각 어드바이스 메서드에서 포인트컷과 어드바이스를 만든다.

```java
public Advisor getAdvisor(Method method, MetadataAwareAspectInstanceFactory aif, int order, String name) {
    AspectJExpressionPointcut pointcut = getPointcut(method, aif.getAspectMetadata().getAspectClass());
    if (pointcut == null) return null;   // @Pointcut 표현식이 없는 메서드는 스킵
    return new InstantiationModelAwarePointcutAdvisorImpl(pointcut, method, this, aif, order, name);
}
```

`getPointcut()`은 메서드의 `@Before("execution(...)")` 등에서 표현식 문자열을 꺼내 `AspectJExpressionPointcut`을 만든다. 그리고 실제 어드바이스 객체는 `getAdvice()`가 애너테이션 종류로 분기해 생성한다.

```java
switch (aspectJAnnotation.getAnnotationType()) {
    case AtPointcut -> { return null; }   // @Pointcut: 어드바이스 아님, 표현식 정의만
    case AtAround        -> springAdvice = new AspectJAroundAdvice(method, pointcut, aif);
    case AtBefore        -> springAdvice = new AspectJMethodBeforeAdvice(method, pointcut, aif);
    case AtAfter         -> springAdvice = new AspectJAfterAdvice(method, pointcut, aif);
    case AtAfterReturning-> { springAdvice = new AspectJAfterReturningAdvice(...); /* returning 바인딩 */ }
    case AtAfterThrowing -> { springAdvice = new AspectJAfterThrowingAdvice(...); /* throwing 바인딩 */ }
}
springAdvice.setAspectName(aspectName);
springAdvice.setDeclarationOrder(declarationOrder);
springAdvice.calculateArgumentBindings();   // 메서드 파라미터 ↔ 포인트컷 바인딩 계산
```

`calculateArgumentBindings()`가 중요하다. `@AfterReturning(returning="result")`이나 `args(name)` 같은 표현식에서 **어드바이스 메서드의 파라미터를 조인포인트 정보(반환값·인자·JoinPoint 객체)에 매핑**하는 작업을 미리 계산해 둔다.

## 동작 흐름 — @Around 어드바이스가 실행되기까지

```
   [컨테이너 기동 시 — 변환]
   @Aspect MyAspect { @Around("execution(* svc.*(..))") Object log(ProceedingJoinPoint pjp){...} }
        │
   ReflectiveAspectJAdvisorFactory.getAdvisors()
        │  → InstantiationModelAwarePointcutAdvisorImpl
        │       pointcut = AspectJExpressionPointcut("execution(* svc.*(..))")
        │       advice   = AspectJAroundAdvice(log 메서드, pointcut, aif)
        ▼
   (챕터 4) 이 Advisor가 대상 빈 svc 에 적용 가능 → svc 프록시 생성
        │  extendAdvisors()가 ExposeInvocationInterceptor.ADVISOR를 맨 앞에 추가
        ▼
   [런타임 — 호출]
   svcProxy.doWork()
        │  (챕터 3) 인터셉터 체인 proceed()
        ▼
   ExposeInvocationInterceptor.invoke()   ← 현재 MethodInvocation을 ThreadLocal에 저장
        │  proceed()
        ▼
   AspectJAroundAdvice.invoke(mi)
        │  pjp = new MethodInvocationProceedingJoinPoint(mi)   // ProceedingJoinPoint 생성
        │  invokeAdviceMethod(pjp, ...)  → log(pjp) 호출
        │     사용자 코드에서 pjp.proceed() 부르면 → mi.proceed() → 대상 doWork()
        ▼
   결과 반환
```

`AspectJAroundAdvice.invoke()`의 실제 코드:

```java
public Object invoke(MethodInvocation mi) throws Throwable {
    if (!(mi instanceof ProxyMethodInvocation pmi))
        throw new IllegalStateException("...not a Spring ProxyMethodInvocation...");
    ProceedingJoinPoint pjp = lazyGetProceedingJoinPoint(pmi);  // mi를 감싼 JoinPoint
    JoinPointMatch jpm = getJoinPointMatch(pmi);
    return invokeAdviceMethod(pjp, jpm, null, null);            // 사용자 @Around 메서드 호출
}
```

around 어드바이스는 `ProceedingJoinPoint`를 사용자에게 넘기고, 사용자가 `pjp.proceed()`를 부르면 그것이 다시 챕터 3의 `mi.proceed()`로 연결돼 체인이 이어진다. 즉 **AspectJ의 `ProceedingJoinPoint`는 `MethodInvocation`을 감싼 어댑터**(`MethodInvocationProceedingJoinPoint`)다.

### 종류별 어드바이스가 proceed()를 다루는 방식

각 어드바이스가 `MethodInterceptor.invoke()`에서 `proceed()`를 언제 호출하느냐로 의미가 갈린다. after-throwing의 예:

```java
// AspectJAfterThrowingAdvice
public Object invoke(MethodInvocation mi) throws Throwable {
    try {
        return mi.proceed();                       // 먼저 대상 실행
    } catch (Throwable ex) {
        if (shouldInvokeOnThrowing(ex))            // 예외 타입이 throwing 절과 호환되면
            invokeAdviceMethod(getJoinPointMatch(), null, ex);  // 어드바이스 실행
        throw ex;                                  // 예외는 그대로 전파
    }
}
```

- **before**: `MethodBeforeAdviceInterceptor`가 어댑팅 — `advice.before(...)` 후 `proceed()`.
- **after(finally)**: `try { proceed() } finally { invokeAdviceMethod() }`.
- **after-returning**: `proceed()` 결과를 받아 어드바이스에 전달.
- **after-throwing**: 위 코드처럼 예외 시에만, 타입이 맞을 때만 실행.
- **around**: 사용자가 `proceed()` 호출 시점·횟수를 직접 제어.

### currentJoinPoint — JoinPoint를 어떻게 얻나

before/after 어드바이스 메서드가 `JoinPoint` 파라미터를 받으면, 그 객체는 ThreadLocal에서 온다.

```java
public static JoinPoint currentJoinPoint() {
    MethodInvocation mi = ExposeInvocationInterceptor.currentInvocation();  // ThreadLocal
    ProxyMethodInvocation pmi = (ProxyMethodInvocation) mi;
    JoinPoint jp = (JoinPoint) pmi.getUserAttribute(JOIN_POINT_KEY);
    if (jp == null) {
        jp = new MethodInvocationProceedingJoinPoint(pmi);
        pmi.setUserAttribute(JOIN_POINT_KEY, jp);   // invocation에 캐싱
    }
    return jp;
}
```

이것이 `extendAdvisors()`에서 `ExposeInvocationInterceptor`를 체인 맨 앞에 넣어야 하는 이유다 — JoinPoint를 만들려면 현재 invocation에 접근해야 하고, 그것은 ThreadLocal로 노출돼 있어야 한다. JoinPoint는 `MethodInvocation`의 user attribute에 캐싱돼 같은 호출 내에서 재사용된다.

## 핵심 메서드

- `BeanFactoryAspectJAdvisorsBuilder.buildAspectJAdvisors()`: 컨테이너의 `@Aspect` 빈을 찾아 어드바이저로 변환하고 캐싱.
- `ReflectiveAspectJAdvisorFactory.getAdvisors()` / `getAdvice()`: 애스펙트 메서드 → Advisor/Advice 변환.
- `AspectJExpressionPointcut.matches()`: AspectJ weaver의 `PointcutExpression`으로 클래스·메서드를 판정(정적), 필요 시 런타임 인자까지(`isRuntime`).
- `AspectJAroundAdvice.invoke()`: `ProceedingJoinPoint`를 만들어 사용자 around 메서드 호출.
- `AbstractAspectJAdvice.calculateArgumentBindings()`: 어드바이스 파라미터와 포인트컷/조인포인트 정보의 바인딩 계산.

## 설계 포인트 / 확장점

- **어댑터로의 통일**: @AspectJ의 풍부한 어드바이스 종류를 모두 `Advisor`+`MethodInterceptor`로 환원한다. 변환 이후엔 챕터 3·4의 단일 경로를 공유하므로 엔진이 단순해진다.
- **표현식만 차용**: AspectJ weaver는 포인트컷 표현식 파싱/매칭에만 쓰고 실행은 Spring 프록시가 한다. 그래서 컴파일/로드타임 위빙 없이 순수 런타임으로 동작한다.
- **인스턴스 모델 분리**: `MetadataAwareAspectInstanceFactory`로 애스펙트가 싱글톤인지 per-target인지 등을 추상화하고, `LazySingletonAspectInstanceFactoryDecorator`로 인스턴스화를 한 번으로 보장한다.
- **순서 안정성**: declarationOrder 고정 + 비교자 + `@Order`/`AspectJPrecedenceComparator`로 여러 애스펙트/어드바이스 간 실행 순서를 결정한다.
- **AOT 지원**: `AspectJAdvisorBeanRegistrationAotProcessor` 등으로 네이티브 이미지/AOT 처리도 대비돼 있다.

## 정리

@AspectJ 지원은 **선언(애너테이션) → 변환(`ReflectiveAspectJAdvisorFactory`) → 일반 Advisor 합류(`AnnotationAwareAspectJAutoProxyCreator`)** 의 구조다. 각 `@Around`/`@Before`/`@After` 메서드는 `AspectJExpressionPointcut`과 `AbstractAspectJAdvice` 하위 인터셉터로 번역돼, 변환 후엔 챕터 3·4의 표준 프록시·체인 경로를 그대로 탄다. `ProceedingJoinPoint`는 `MethodInvocation`의 어댑터이고, `ExposeInvocationInterceptor`가 JoinPoint 접근을 위한 ThreadLocal 다리를 놓는다. 다음 챕터는 대상 객체 공급 전략(TargetSource)과 어댑터 레지스트리를 본다.
