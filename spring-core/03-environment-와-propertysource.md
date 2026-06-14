# 03. Environment 와 PropertySource

## 무엇을 / 왜

같은 애플리케이션이 로컬, 스테이징, 운영에서 다르게 동작해야 한다. DB URL이 다르고, 어떤 빈은 운영에서만 떠야 한다. 이를 위해 Spring은 실행 환경을 **두 축**으로 모델링한다.

- **Properties** — 이름/값 쌍의 출처(시스템 프로퍼티, 환경 변수, `.properties`, JNDI, 명령행 인자…)를 우선순위로 묶어 조회.
- **Profiles** — 빈 정의의 논리적 그룹. 활성 프로파일에 속한 빈만 등록.

`core.env`는 이 두 축을 `Environment` 한 인터페이스로 노출하고, 프로퍼티 출처는 `PropertySource` 추상으로, 우선순위 검색은 `PropertyResolver`로 구현한다. `${...}` 플레이스홀더 치환도 여기서 일어난다.

소스: `spring-core/src/main/java/org/springframework/core/env/`

## 핵심 타입

```
   PropertyResolver  (getProperty, resolvePlaceholders, getRequiredProperty …)
        ▲ extends
   Environment  (+ getActiveProfiles / getDefaultProfiles / acceptsProfiles)
        ▲ extends
   ConfigurableEnvironment  (+ setActiveProfiles / getPropertySources / merge …)
        ▲ implements
   AbstractEnvironment  ──── customizePropertySources(hook) 로 출처 기여
        ▲ extends
   StandardEnvironment  (system properties + system environment 두 출처 추가)
        ▲ extends (각 모듈)
   StandardServletEnvironment / StandardReactiveWebEnvironment …

   PropertySource<T>  (name + source 객체, getProperty(name))
   ├── MapPropertySource              Map 기반
   │   └── SystemEnvironmentPropertySource   환경변수 (SPRING_X → spring.x 매핑)
   ├── PropertiesPropertySource       Properties 기반
   ├── CompositePropertySource        여러 출처를 하나로
   ├── CommandLinePropertySource      명령행 인자
   └── EnumerablePropertySource       getPropertyNames() 가능한 출처

   MutablePropertySources  ── 순서 있는 PropertySource 리스트(우선순위 관리)
```

`PropertySource`의 정체성은 **내용이 아니라 이름**으로 결정된다(`PropertySource.java` 주석). 그래서 `MutablePropertySources`에서 이름으로 찾고, 교체하고, "이 출처 앞에/뒤에" 끼워 넣는 우선순위 조작이 가능하다.

## 동작 흐름 1 — 프로퍼티 해석

`env.getProperty("db.url")`을 부르면 `ConfigurableEnvironment` 내부의 `PropertySourcesPropertyResolver`가 등록된 출처들을 **순서대로** 훑는다.

```
   getProperty("db.url")
        │
        ▼
   PropertySourcesPropertyResolver
        │  for each PropertySource in MutablePropertySources (선언 순서 = 우선순위)
        │      ┌────────────────────────────────────────┐
        │      │ commandLineArgs   → 없음                │
        │      │ systemProperties  → 없음                │  ← 먼저 매칭되는 출처가 승리
        │      │ systemEnvironment → "DB_URL" 매핑 시도   │
        │      │ applicationConfig → "jdbc:..." ✔ 반환    │
        │      └────────────────────────────────────────┘
        ▼
   값에 ${...} 가 있으면 PropertyPlaceholderHelper 로 재귀 치환 후 반환
```

`StandardEnvironment`는 `customizePropertySources` 훅에서 **systemProperties → systemEnvironment** 순으로 두 출처를 기본 등록한다. 그래서 JVM `-D` 시스템 프로퍼티가 OS 환경 변수보다 우선한다. `SystemEnvironmentPropertySource`는 셸이 점(`.`)을 금지하는 점을 보완해 `spring.profiles.active`를 `SPRING_PROFILES_ACTIVE` 같은 변형 이름으로도 찾아준다.

## 동작 흐름 2 — 프로파일 평가

```
   acceptsProfiles(Profiles.of("prod & !legacy"))
        │
        ├─ 활성 프로파일 결정:
        │    explicit setActiveProfiles() 있으면 그것,
        │    없으면 "spring.profiles.active" 프로퍼티,
        │    그래도 없으면 defaultProfiles("default")
        │
        ▼
   Profiles 표현식 트리 평가 (& | ! 괄호)
        →  활성 집합에 대해 boolean 판정
```

`Profiles.of("(p1 & p2) | p3")`는 `ProfilesParser`가 불리언 표현식을 파싱해 `Predicate<Set<String>>` 형태의 `Profiles` 객체로 만든다. `Environment.matchesProfiles(String...)`는 이 `of(...)`+`acceptsProfiles`의 단축형이다. 구식 `acceptsProfiles(String...)`는 5.1부터 deprecated이고, 표현식 기반 API가 권장된다.

## 핵심 메서드

- **`AbstractEnvironment.customizePropertySources(MutablePropertySources)`**: 하위 클래스가 기본 출처를 기여하는 **확장 훅**. `AbstractEnvironment` 자체는 아무것도 안 넣고, `StandardEnvironment`가 시스템 두 출처를 넣는다. 웹 모듈은 여기에 서블릿 컨텍스트/세션 파라미터 출처를 추가한다.
- **`PropertyResolver.resolvePlaceholders(text)` / `resolveRequiredPlaceholders`**: `${key:default}` 패턴을 `PropertyPlaceholderHelper`(util)로 치환. required 변형은 미해결 플레이스홀더에서 예외를 던진다.
- **`ConfigurablePropertyResolver.setConversionService(...)`**: 프로퍼티를 요청 타입으로 변환할 때 2장의 `ConversionService`를 사용한다 — `getProperty("port", Integer.class)`가 동작하는 이유.
- **`MutablePropertySources.addFirst / addBefore / addAfter / replace`**: 우선순위를 코드로 정밀 제어. `ApplicationContext` refresh 전에 출처를 끼워 넣는 표준 방식.

## 설계 포인트 / 확장점

- **출처 우선순위 = 리스트 순서**: 복잡한 머지 규칙 대신 "먼저 매칭되는 출처가 이긴다"는 단순 규칙. 순서는 `MutablePropertySources`로 조작.
- **이름 기반 정체성**: 출처를 이름으로 교체/탐색 가능하게 해, 테스트에서 mock 출처로 갈아끼우기 쉽다.
- **`@PropertySource` 와의 연결**: `core.io.support`의 `PropertySourceFactory`/`ResourcePropertySource`가 `Resource`를 `PropertySource`로 바꿔, `@PropertySource("classpath:app.properties")`가 `Environment`에 합류한다(1장과 직접 연결).
- **앱 코드는 직접 만지지 말 것**: 문서 권고는 빈에서 `Environment`를 직접 조회하기보다 `PropertySourcesPlaceholderConfigurer`로 `${...}`를 주입받으라는 것. `Environment`는 인프라 레벨 API다.

## 정리

`core.env`는 실행 환경을 Properties와 Profiles 두 축으로 모델링한다. 프로퍼티는 이름으로 식별되는 `PropertySource`들을 `MutablePropertySources`에 순서대로 쌓고, `PropertyResolver`가 그 순서를 우선순위로 삼아 첫 매칭을 반환하며 `${...}`를 치환한다. 프로파일은 불리언 표현식으로 평가되어 조건부 빈 등록을 가능케 한다. 출처를 끼워 넣는 훅(`customizePropertySources`)과 순서 조작 API가 환경 구성의 확장점이다.
