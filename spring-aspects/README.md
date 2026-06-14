# spring-aspects — AspectJ 애스펙트 모듈

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

Spring의 핵심 횡단 관심사(의존성 주입, 트랜잭션, 캐시, 비동기 실행)를 **동적 프록시가 아니라 AspectJ로 직접 위빙(weaving)** 해서 적용하는, 미리 작성된 애스펙트(`*.aj`) 묶음이다.

## 이 모듈이 푸는 문제

Spring의 선언적 기능(`@Transactional`, `@Cacheable`, `@Async`)은 기본적으로 **프록시 기반 AOP**로 동작한다. 프록시 방식은 두 가지 한계를 가진다.

1. **Spring 컨테이너가 만든 빈만** 가로챌 수 있다. `new`로 직접 생성한 도메인 객체나, 다른 프레임워크가 만든 객체에는 부가 기능이 적용되지 않는다.
2. **자기 호출(self-invocation) 문제**가 있다. 같은 객체 안에서 `this.otherMethod()`를 호출하면 프록시를 거치지 않아 어드바이스가 동작하지 않는다. 또한 `public` 메서드만, 인터페이스를 통한 호출만 가로챌 수 있는 등 가시성 제약도 있다.

spring-aspects는 이 문제를 **AspectJ 위빙**으로 해결한다. 컴파일 타임(AJC) 또는 로드 타임(LTW)에 바이트코드 자체에 어드바이스를 짜 넣기 때문에, 객체가 어떻게 생성되든·어디서 호출되든 부가 기능이 적용된다. 특히 `@Configurable`은 **Spring이 관리하지 않는 객체에 의존성 주입**을 가능하게 하는, 이 모듈만의 고유 가치다.

이 모듈이 제공하는 애스펙트는 직접 로직을 갖지 않는다. 실제 트랜잭션/캐시/비동기 로직은 spring-tx, spring-context의 `*AspectSupport` 추상 클래스에 이미 구현돼 있고, 여기의 애스펙트는 **"어떤 조인 포인트를 잡을 것인가(pointcut)"** 와 **"잡은 지점에서 그 support의 메서드를 어떻게 호출할 것인가(advice)"** 만 담당한다. 즉 spring-aspects는 기존 어드바이스 로직에 **AspectJ 위빙 진입점을 끼워 넣는 얇은 어댑터 계층**이다.

## 의존 관계

```
          ┌─────────────────────────────────────────────┐
          │              spring-aspects                  │
          │  (pointcut 정의 + AspectJ advice 어댑터)     │
          └───────────────────────┬─────────────────────┘
                                   │ extends / 위임
        ┌──────────────┬──────────┼───────────┬──────────────┐
        ▼              ▼          ▼            ▼              ▼
  BeanConfigurer  TransactionAspect  CacheAspect   AsyncExecution   JCacheAspect
   Support         Support           Support        AspectSupport    Support
  (spring-beans)  (spring-tx)      (spring-context) (spring-context) (spring-context)
        │              │              │             │
        └──────────────┴──────────────┴─────────────┴── 실제 횡단 로직 구현
```

- **의존하는 모듈**: spring-beans(`BeanConfigurerSupport`), spring-tx(`TransactionAspectSupport`), spring-context(`CacheAspectSupport`, `AsyncExecutionAspectSupport`, `JCacheAspectSupport`), spring-core, 그리고 외부 라이브러리 **AspectJ**(`org.aspectj`).
- **의존받는 모듈**: 애플리케이션이 `@EnableTransactionManagement(mode = ASPECTJ)`, `@EnableCaching(mode = ASPECTJ)`, `@EnableAsync(mode = ASPECTJ)`, `@EnableSpringConfigured`를 쓸 때 활성화된다. 빌드 시 AspectJ 컴파일러나 로드 타임 위버가 필요하다.

## 내부 목차

1. [01-aspectj-위빙-개요.md](01-aspectj-위빙-개요.md) — 왜 프록시 대신 위빙인가. `aspect`/`aspectOf()`/`@Enable...(mode=ASPECTJ)`로 이어지는 공통 골격과 모든 애스펙트가 따르는 "support 위임" 패턴.
2. [02-configurable-도메인객체-주입.md](02-configurable-도메인객체-주입.md) — `@Configurable`과 `@EnableSpringConfigured`. `new`로 만든 객체와 역직렬화된 객체에 DI를 꽂는 `beans.factory.aspectj`·`context.annotation.aspectj`.
3. [03-트랜잭션-애스펙트.md](03-트랜잭션-애스펙트.md) — `@Transactional`(Spring/JTA)을 위빙으로 적용하는 `transaction.aspectj`. self-invocation·비public 메서드까지 잡는 원리.
4. [04-캐시-애스펙트.md](04-캐시-애스펙트.md) — `@Cacheable`/`@CacheEvict`/`@CachePut` 및 JSR-107(JCache) 애너테이션을 위빙으로 적용하는 `cache.aspectj`.
5. [05-async-애스펙트.md](05-async-애스펙트.md) — `@Async` 메서드를 비동기 실행으로 라우팅하는 `scheduling.aspectj`. 컴파일 타임 반환 타입 검증(`declare error`)까지.

## 전체 패키지 구조 ASCII 맵

```
org.springframework
├── beans.factory.aspectj ─────────── @Configurable DI 위빙
│   ├── ConfigurableObject                          (DI 대상 마커 인터페이스)
│   ├── AbstractDependencyInjectionAspect.aj        (생성/역직렬화 조인포인트 골격)
│   ├── AbstractInterfaceDrivenDependencyInjectionAspect.aj  (readResolve 도입 등)
│   ├── GenericInterfaceDrivenDependencyInjectionAspect.aj   (제네릭 타입세이프 DI)
│   └── AnnotationBeanConfigurerAspect.aj           (@Configurable 구체 애스펙트)
│
├── context.annotation.aspectj ────── @Configurable 활성화 진입점
│   ├── EnableSpringConfigured                      (@Import 트리거 애너테이션)
│   └── SpringConfiguredConfiguration               (configurer 애스펙트 빈 등록)
│
├── transaction.aspectj ───────────── @Transactional 위빙
│   ├── AbstractTransactionAspect.aj                (around advice → invokeWithinTransaction)
│   ├── AnnotationTransactionAspect.aj              (Spring @Transactional pointcut)
│   ├── JtaAnnotationTransactionAspect.aj           (jakarta.transaction @Transactional)
│   ├── AspectJTransactionManagementConfiguration   (aspectOf() 빈 등록)
│   └── AspectJJtaTransactionManagementConfiguration
│
├── cache.aspectj ─────────────────── @Cacheable / JSR-107 위빙
│   ├── AbstractCacheAspect.aj                       (around advice → execute)
│   ├── AnnotationCacheAspect.aj                     (Spring 캐시 애너테이션 pointcut)
│   ├── JCacheCacheAspect.aj                         (JSR-107 pointcut)
│   ├── AnyThrow.java                                (checked 예외 우회 트릭)
│   ├── AspectJCachingConfiguration                  (aspectOf() 빈 등록)
│   └── AspectJJCacheConfiguration
│
└── scheduling.aspectj ────────────── @Async 위빙
    ├── AbstractAsyncExecutionAspect.aj              (around advice → doSubmit)
    ├── AnnotationAsyncExecutionAspect.aj            (@Async pointcut + declare error)
    └── AspectJAsyncConfiguration                    (aspectOf() 빈 등록)
```
