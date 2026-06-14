# spring-orm — JPA/Hibernate 통합 계층

## 한 줄 정의

`spring-orm`은 JPA(그리고 그 위에 얹힌 Hibernate)를 Spring의 IoC 컨테이너·트랜잭션 추상화·예외 변환 체계에 통합하는 모듈이다. 표준 JPA를 "Spring 방식"으로 부트스트랩하고, `EntityManager`를 스레드/트랜잭션에 묶어 공유하며, `@Transactional`로 JPA 트랜잭션을 제어할 수 있게 한다.

## 이 모듈이 푸는 문제

순수 JPA만으로 애플리케이션을 작성하면 다음 문제를 직접 해결해야 한다.

- **부트스트랩**: `Persistence.createEntityManagerFactory()`를 직접 호출하고 `persistence.xml`에 모든 설정을 박아야 한다. Spring의 `DataSource`·엔티티 스캔·LoadTimeWeaver와 통합되지 않는다.
- **EntityManager 수명 관리**: `EntityManager`는 스레드 안전하지 않다. 트랜잭션마다 열고 닫아야 하며, 같은 트랜잭션 안에서는 같은 인스턴스를 재사용해야 한다. 이걸 DAO 코드가 직접 하면 누수와 보일러플레이트가 생긴다.
- **트랜잭션 경계**: `em.getTransaction().begin()/commit()`을 손으로 호출하면 선언적 트랜잭션(`@Transactional`)을 쓸 수 없고, 같은 트랜잭션에서 JDBC와 JPA를 섞어 쓸 수 없다.
- **예외 변환**: JPA는 `PersistenceException`(unchecked) 계층을 던진다. Spring의 일관된 `DataAccessException` 계층으로 바꿔야 데이터 접근 기술에 독립적인 예외 처리가 가능하다.
- **벤더 차이**: Hibernate·EclipseLink는 표준 JPA가 노출하지 않는 기능(JDBC Connection 접근, 격리 수준, flush mode 등)을 제각각 제공한다.

`spring-orm`은 이 다섯 가지를 각각 `FactoryBean` + 프록시, `EntityManagerHolder` + 스레드 바인딩, `JpaTransactionManager`, `PersistenceExceptionTranslator`, `JpaDialect`/`JpaVendorAdapter`로 해결한다.

## 의존 관계

```
        ┌────────────────────────────────────────────────┐
        │                  spring-orm                     │
        └────────────────────────────────────────────────┘
            │          │           │            │
            ▼          ▼           ▼            ▼
      spring-tx   spring-jdbc  spring-beans  spring-core
      (트랜잭션    (DataSource  (FactoryBean, (유틸,
       추상화)      Connection   BeanPost-     ClassUtils,
                    Holder)      Processor)    AOT hint)
            │
            ▼ (OSIV 한정)
        spring-web (OpenEntityManagerInViewFilter)

   외부: jakarta.persistence (JPA API), org.hibernate (Hibernate ORM)
```

- **spring-tx**: `AbstractPlatformTransactionManager`, `TransactionSynchronizationManager`를 상속/사용한다. 이 모듈의 트랜잭션 매니저는 모두 spring-tx의 골격 위에 올라간다.
- **spring-jdbc**: `ConnectionHolder`, `DataSourceUtils`, `JdbcTransactionObjectSupport`를 재사용해 JPA 트랜잭션을 JDBC 트랜잭션으로 노출한다(같은 트랜잭션에서 JPA + JDBC 혼용).
- **spring-beans / spring-context**: `FactoryBean`, `BeanPostProcessor`, AOT 처리, `ResourceLoaderAware` 등 컨테이너 통합점.
- **spring-web**: OSIV(Open EntityManager in View) 필터/인터셉터만 의존. 나머지 코어는 웹 비의존.

의존받는 쪽: Spring Data JPA, 애플리케이션 DAO 계층 등이 이 모듈을 깔고 동작한다.

## 하위 챕터 목차

1. [01-아키텍처-개관.md](01-아키텍처-개관.md) — 모듈 전체 지도, 패키지 책임, 핵심 추상화 5가지, 루트 예외
2. [02-EntityManagerFactory-부트스트랩.md](02-EntityManagerFactory-부트스트랩.md) — `LocalContainerEntityManagerFactoryBean`이 어떻게 EMF를 만들고 프록시로 감싸는가, persistence unit 스캔과 AOT
3. [03-EntityManager-관리와-프록시.md](03-EntityManager-관리와-프록시.md) — 공유 EM / 확장 EM 프록시, 스레드 바인딩, `@PersistenceContext` 주입
4. [04-JpaTransactionManager-트랜잭션.md](04-JpaTransactionManager-트랜잭션.md) — 트랜잭션 begin/commit/rollback 전체 흐름, JpaDialect, JDBC 연동
5. [05-Vendor와-Hibernate-통합.md](05-Vendor와-Hibernate-통합.md) — `JpaVendorAdapter`, Hibernate 전용 경로(`LocalSessionFactoryBean`, `HibernateTransactionManager`, `SpringSessionContext`)
6. [06-OSIV와-예외변환.md](06-OSIV와-예외변환.md) — Open EntityManager in View, JPA → DataAccessException 변환 체계

## 전체 패키지 구조 ASCII 맵

```
org.springframework.orm
│
├── ObjectOptimisticLockingFailureException     ← O/R 매핑 공통 DAO 예외
├── ObjectRetrievalFailureException             (기술 독립적 상위 예외)
│
└── jpa/                                         ★ JPA 통합 코어
    │
    ├── [부트스트랩 — FactoryBean 계열]
    │   ├── AbstractEntityManagerFactoryBean      EMF 생성 + 프록시 + 예외변환 공통 골격
    │   ├── LocalContainerEntityManagerFactoryBean  컨테이너 부트스트랩(권장)
    │   ├── LocalEntityManagerFactoryBean         SE 스타일 부트스트랩
    │   ├── EntityManagerFactoryInfo              Spring EMF 프록시 메타데이터 인터페이스
    │   └── EntityManagerFactoryAccessor          EMF 보유 베이스 클래스
    │
    ├── [EntityManager 관리]
    │   ├── EntityManagerFactoryUtils             스레드 바인딩 EM 획득/정리 + 예외변환
    │   ├── EntityManagerHolder                   스레드에 묶이는 EM 래퍼
    │   ├── EntityManagerProxy                    타깃 EM 노출 인터페이스
    │   ├── SharedEntityManagerCreator            공유(트랜잭션) EM 프록시 생성
    │   └── ExtendedEntityManagerCreator          확장(application/container) EM 프록시
    │
    ├── [트랜잭션]
    │   ├── JpaTransactionManager                 단일 EMF용 PlatformTransactionManager
    │   ├── JpaDialect (interface)                벤더 SPI: JDBC 접근/격리수준/savepoint
    │   └── DefaultJpaDialect                     표준 JPA만 쓰는 기본 구현
    │
    ├── [예외]
    │   ├── JpaSystemException, JpaOptimisticLockingFailureException
    │   ├── JpaObjectRetrievalFailureException
    │   └── EntityManagerRuntimeHints (AOT)
    │
    ├── persistenceunit/                          ★ persistence unit 메타 빌드
    │   ├── PersistenceUnitManager (interface)
    │   ├── DefaultPersistenceUnitManager         persistence.xml 파싱 + 엔티티 스캔
    │   ├── PersistenceManagedTypes(+Scanner)     관리 타입 목록(AOT 최적화 대상)
    │   ├── MutablePersistenceUnitInfo / SpringPersistenceUnitInfo
    │   ├── PersistenceUnitReader                 persistence.xml 리더
    │   └── *AotProcessor, *RuntimeHints          AOT/네이티브 이미지 지원
    │
    ├── support/                                  ★ 컨테이너/웹 통합
    │   ├── PersistenceAnnotationBeanPostProcessor  @PersistenceContext/@PersistenceUnit 주입
    │   ├── SharedEntityManagerBean               공유 EM을 빈으로 노출하는 FactoryBean
    │   ├── OpenEntityManagerInViewFilter         OSIV 서블릿 필터
    │   ├── OpenEntityManagerInViewInterceptor    OSIV 핸들러 인터셉터
    │   └── AsyncRequestInterceptor               비동기 요청 시 EM 바인딩 관리
    │
    ├── vendor/                                   ★ 벤더 어댑터
    │   ├── AbstractJpaVendorAdapter              공통 설정(database/showSql/generateDdl)
    │   ├── HibernateJpaVendorAdapter / HibernateJpaDialect
    │   ├── EclipseLinkJpaVendorAdapter / EclipseLinkJpaDialect
    │   ├── SpringHibernateJpaPersistenceProvider
    │   └── Database (enum)
    │
    └── hibernate/                                ★ 네이티브 Hibernate 경로
        ├── LocalSessionFactoryBean / Builder     Hibernate SessionFactory 생성
        ├── HibernateTransactionManager           SessionFactory용 트랜잭션 매니저
        ├── SpringSessionContext                  getCurrentSession() → 스프링 트랜잭션 Session
        ├── SpringSessionSynchronization / SpringFlushSynchronization
        ├── SpringBeanContainer                   Hibernate BeanContainer → Spring BeanFactory
        ├── HibernateExceptionTranslator          Hibernate 예외 → DataAccessException
        └── ConfigurableJtaPlatform, SessionHolder, SharedSessionCreator ...
```
