# 04 — Quartz 스케줄링 통합

## 무엇을 / 왜

Quartz는 강력한 독립 스케줄링 라이브러리지만, Spring과 결이 다른 두 가지 문제가 있다. (1) `Scheduler`를 직접 만들고 시작/종료를 손으로 관리해야 하고, (2) Quartz가 Job 인스턴스를 **자기 손으로 생성**하기 때문에 Spring의 의존성 주입이 끼어들 틈이 없다.

`org.springframework.scheduling.quartz` 패키지는 이 두 간극을 메운다.

- `SchedulerFactoryBean` — Quartz `Scheduler`를 Spring 빈으로 만들고, 컨텍스트 생명주기(`InitializingBean`/`DisposableBean`/`SmartLifecycle`)에 연결해 자동 시작·종료한다. JobDetail·Trigger·Calendar를 한 번에 등록한다.
- `QuartzJobBean` / `SpringBeanJobFactory` — Quartz Job에 데이터/의존성을 주입하는 두 가지 방식.
- `*FactoryBean`(JobDetail, CronTrigger, SimpleTrigger) — Quartz 메타데이터 객체를 빈 설정으로 선언하게 해 주는 헬퍼.

## 핵심 타입

```
FactoryBean<Scheduler>
   │
   ▼
SchedulerFactoryBean  ──extends── SchedulerAccessor (Job/Trigger 등록 골격)
   implements: BeanNameAware, ApplicationContextAware,
               InitializingBean, DisposableBean, SmartLifecycle
   │ 조립/주입
   ├── JobFactory  ────────────────┐
   │     AdaptableJobFactory       │ Quartz가 Job 만들 때 가로채는 SPI
   │       └ SpringBeanJobFactory  │  (DI 적용)
   │                               │
   ├── ThreadPool 연동: LocalTaskExecutorThreadPool / SimpleThreadPoolTaskExecutor
   └── 영속 JobStore: LocalDataSourceJobStore (Spring DataSource/트랜잭션 연동)

Job 작성 두 갈래:
   (A) QuartzJobBean  (abstract, implements org.quartz.Job)
         execute(): JobDataMap+SchedulerContext를 빈 프로퍼티로 주입 후 executeInternal()
   (B) 임의 POJO Job  + SpringBeanJobFactory
         createJobInstance(): ApplicationContext로 빈 생성 + 프로퍼티 주입

메타데이터 선언:
   JobDetailFactoryBean → JobDetail
   CronTriggerFactoryBean / SimpleTriggerFactoryBean → Trigger
```

## 동작 흐름 1 — SchedulerFactoryBean의 초기화

`afterPropertiesSet`이 전체 조립의 중심이다. SchedulerFactory를 준비하고, Scheduler를 만들고, 리스너·Job·Trigger를 등록한다. 등록 도중 실패하면 만들어 둔 스케줄러를 정리(`shutdown`)하고 예외를 다시 던진다.

```
afterPropertiesSet()
   │ DataSource 기본값/ResourceLoader(=ApplicationContext) 보정
   ▼
prepareSchedulerFactory()
   │   StdSchedulerFactory 생성 + initSchedulerFactory(props)
   │     - ResourceLoader 있으면 → ClassLoadHelper = ResourceLoaderClassLoadHelper
   │     - taskExecutor 있으면 → ThreadPool = LocalTaskExecutorThreadPool
   │       없으면 → SimpleThreadPool + threadCount 기본 10
   │     - configLocation/quartzProperties 병합
   │     - dataSource 있으면 → JobStore = LocalDataSourceJobStore
   │     - scheduler 이름 결정(빈 이름까지 폴백)
   ▼
prepareScheduler(factory)
   │   configTime*Holder(ThreadLocal)에 ResourceLoader/Executor/DataSource 노출
   │   createScheduler(factory, name)  ← 실제 org.quartz Scheduler 획득
   │   populateSchedulerContext(scheduler)
   │   jobFactory 주입 (기본 AdaptableJobFactory)
   │     - ApplicationContextAware/SchedulerContextAware면 콜백 적용
   │     - scheduler.setJobFactory(jobFactory)
   │   finally: ThreadLocal 정리
   ▼
registerListeners(); registerJobsAndTriggers();
   (실패 시 scheduler.shutdown(true) 후 예외 재던짐)
```

여기서 영리한 부분이 **ThreadLocal 핸드오프**다. Quartz는 ThreadPool·JobStore·ClassLoadHelper 같은 컴포넌트를 프로퍼티에 적힌 클래스명으로 **스스로 인스턴스화**한다. 그래서 Spring이 만든 `TaskExecutor`나 `DataSource`를 그 컴포넌트에 직접 넘길 길이 없다. 해결책으로, Scheduler 생성 직전 `configTimeTaskExecutorHolder`/`configTimeDataSourceHolder` 등 정적 `ThreadLocal`에 객체를 심어 두고, Quartz가 생성한 `LocalTaskExecutorThreadPool`/`LocalDataSourceJobStore`가 그 ThreadLocal에서 자기에게 필요한 Spring 객체를 꺼내 간다. 생성이 끝나면 `finally`에서 즉시 비운다.

```java
// initSchedulerFactory(...) 발췌 — 설정에 따라 Quartz 컴포넌트 클래스를 지정
if (this.taskExecutor != null) {
    mergedProps.setProperty(StdSchedulerFactory.PROP_THREAD_POOL_CLASS,
            LocalTaskExecutorThreadPool.class.getName());
}
...
if (this.dataSource != null) {
    mergedProps.putIfAbsent(StdSchedulerFactory.PROP_JOB_STORE_CLASS,
            LocalDataSourceJobStore.class.getName());
}
```

`createScheduler`는 스레드 컨텍스트 ClassLoader를 잠시 교체하고(Quartz의 단순한 ClassLoadHelper 우회), `SchedulerRepository`(Quartz 전역 레지스트리)를 동기화하여 동명 스케줄러 중복을 막는다. `exposeSchedulerInRepository`가 꺼져 있으면 — 기본값 — 새로 만든 스케줄러를 전역 레지스트리에서 제거해, Quartz가 스케줄러 인스턴스를 의도치 않게 공유하는 것을 차단한다.

생명주기: `SmartLifecycle`이라 컨텍스트 시작 시 스케줄러가 자동 `start`되고(또는 `autoStartup`/`startupDelay` 설정 반영), 종료 시 `waitForJobsToCompleteOnShutdown` 옵션에 따라 정상 종료된다.

## 동작 흐름 2 — Job에 데이터/의존성 주입하기

Quartz는 매 실행마다 새 Job 인스턴스를 만든다(공유되는 것은 JobDetail 서술자뿐). Spring은 이 생성 지점에 두 가지 방식으로 개입한다.

### (A) QuartzJobBean — JobDataMap을 빈 프로퍼티로

`QuartzJobBean`을 상속하면, `execute`가 `SchedulerContext`와 머지된 `JobDataMap`을 **빈 프로퍼티로 바인딩**한 뒤 `executeInternal`을 호출한다. 즉 Job에 `setMyParam(int)`를 두면 JobDataMap의 `myParam` 값이 자동 주입된다. JobDataMap 항목이 SchedulerContext 항목보다 우선한다.

```java
@Override
public final void execute(JobExecutionContext context) throws JobExecutionException {
    try {
        BeanWrapper bw = PropertyAccessorFactory.forBeanPropertyAccess(this);
        MutablePropertyValues pvs = new MutablePropertyValues();
        pvs.addPropertyValues(context.getScheduler().getContext());     // SchedulerContext
        pvs.addPropertyValues(context.getMergedJobDataMap());           // JobDataMap (우선)
        bw.setPropertyValues(pvs, true);
    }
    catch (SchedulerException ex) {
        throw new JobExecutionException(ex);
    }
    executeInternal(context);
}
```

이 방식은 Spring 기반 클래스에 의존하지 않고도(=`org.quartz.Job`만 알아도) 데이터 주입을 받는다. 다만 Spring 빈 자동 와이어링은 아니다.

### (B) SpringBeanJobFactory — ApplicationContext로 빈 생성

진짜 DI가 필요하면 `SpringBeanJobFactory`를 JobFactory로 지정한다(`AdaptableJobFactory`를 상속). Quartz가 Job을 만들 때 `createJobInstance`가 가로채, `ApplicationContext`의 `createBean(...)`으로 Job을 생성한다 — 즉 **Spring 컨테이너가 Job을 만든다**. 그 후 SchedulerContext / JobDataMap / Trigger DataMap을 프로퍼티로 채운다.

```java
@Override
protected Object createJobInstance(TriggerFiredBundle bundle) throws Exception {
    Object job = (this.applicationContext != null ?
            this.applicationContext.getAutowireCapableBeanFactory().createBean(bundle.getJobDetail().getJobClass()) :
            super.createJobInstance(bundle));

    if (isEligibleForPropertyPopulation(job)) {
        ... // schedulerContext + jobDetail.jobDataMap + trigger.jobDataMap 주입
    }
    return job;
}
```

`isEligibleForPropertyPopulation`은 기본적으로 `QuartzJobBean` 인스턴스를 제외한다 — 그런 Job은 자기 `execute`에서 스스로 프로퍼티를 주입하므로 이중 주입을 피한다. `ignoredUnknownProperties`로 매칭 안 되는 프로퍼티의 처리(무시할지, 예외 낼지)를 조절한다.

```
Trigger 발화
   │
   ▼ Quartz가 JobFactory.newJob(bundle) 호출
SpringBeanJobFactory.createJobInstance(bundle)
   ├─ applicationContext.createBean(jobClass)   ← Spring DI 적용된 인스턴스
   └─ schedulerContext + jobDataMap + triggerDataMap → 빈 프로퍼티 주입
   │
   ▼
job.execute(context)
```

## 동작 흐름 3 — 메타데이터를 빈으로 선언

`JobDetailFactoryBean`은 `afterPropertiesSet`에서 `jobClass`/`name`/`group`/`jobDataMap`/`durability` 등을 모아 `JobDetailImpl`을 만들어 노출한다. 이름을 안 주면 빈 이름을 쓰고, 그룹은 `Scheduler.DEFAULT_GROUP`으로 폴백한다. `applicationContextJobDataKey`를 주면 `ApplicationContext`를 JobDataMap에 넣어 주는데, 영속 JobStore에서는 컨텍스트를 직렬화할 수 없으니 SchedulerContext 쪽을 쓰라는 경고가 달려 있다.

`CronTriggerFactoryBean`/`SimpleTriggerFactoryBean`도 같은 패턴으로 Trigger 객체를 조립한다. 이렇게 만든 JobDetail/Trigger 빈들을 `SchedulerFactoryBean`의 `jobDetails`/`triggers` 프로퍼티로 넘기면 `registerJobsAndTriggers`가 스케줄러에 등록한다.

## 설계 포인트 / 확장점

- **FactoryBean + 생명주기 통합**: `SchedulerFactoryBean`이 `FactoryBean`이자 `SmartLifecycle`이라, 스케줄러의 생성·시작·종료가 전부 컨텍스트 생명주기에 묶인다. 애플리케이션 코드가 Scheduler를 직접 만들 일이 없다.
- **ThreadLocal 핸드오프 패턴**: Quartz가 컴포넌트를 스스로 인스턴스화하는 제약을, 설정 시점 `ThreadLocal`로 Spring 객체를 전달하는 방식으로 우회한다. `LocalDataSourceJobStore`/`LocalTaskExecutorThreadPool`가 그 수신부다 — Spring `DataSource`/`TaskExecutor`를 Quartz 내부에 끼워 넣는 핵심 트릭.
- **두 가지 DI 전략**: 가벼운 데이터 주입(`QuartzJobBean`) vs 완전한 컨테이너 DI(`SpringBeanJobFactory`). 둘이 충돌하지 않도록 후자는 전자를 주입 대상에서 제외한다.
- **영속성 + 트랜잭션**: `LocalDataSourceJobStore`로 Quartz의 JDBC JobStore를 Spring 관리 트랜잭션/DataSource에 연결한다. 영속 Job 사용 시 스케줄러 조작을 트랜잭션 안에서 하라는 권고가 Javadoc에 명시돼 있다.

## 정리

이 패키지는 독립 라이브러리 Quartz를 Spring 세계로 끌어들인다. `SchedulerFactoryBean`은 Scheduler를 빈으로 만들어 생명주기에 묶고, ThreadLocal 핸드오프로 Spring의 `DataSource`/`TaskExecutor`를 Quartz 내부 컴포넌트에 주입한다. Job에는 `QuartzJobBean`(데이터 바인딩) 또는 `SpringBeanJobFactory`(완전한 컨테이너 DI) 두 경로로 값을 주입하며, `*FactoryBean`들이 JobDetail/Trigger 메타데이터를 빈 설정으로 선언하게 해 준다.
