# spring-context-indexer — 컴파일타임 컴포넌트 인덱서

> **한 줄 정의**: 자바 애너테이션 프로세서로 빌드(컴파일) 시점에 `@Indexed` 계열 컴포넌트 후보를 미리 스캔해 `META-INF/spring.components` 인덱스 파일을 생성하는 모듈.

버전: Spring Framework 7.1.0-SNAPSHOT 기준.

> 주의: 이 모듈의 핵심 클래스 `CandidateComponentsIndexer`는 **6.1부터 `@Deprecated(forRemoval = true)`** 로 표시되어 있다. 런타임 클래스패스 스캐닝을 컴파일타임 인덱스로 대체하려던 기능이지만, 이후 등장한 AOT 엔진과 AOT 기반 컴포넌트 인덱스가 그 역할을 이어받기로 하면서 더는 권장되지 않는다. 이 챕터는 "왜 이런 방식이 존재했고 어떻게 동작하는가"를 코드 레벨로 이해하는 데 초점을 둔다.

---

## 1. 이 모듈이 푸는 문제

스프링의 클래스패스 컴포넌트 스캐닝(`@ComponentScan`)은 애플리케이션 기동 시 지정한 베이스 패키지 아래의 모든 `.class` 파일을 ASM으로 열어 `@Component` 같은 스테레오타입 애너테이션이 붙었는지 검사한다. 후보가 많거나 패키지가 넓으면 이 스캐닝 비용이 기동 시간으로 직결된다.

이 모듈은 그 검사를 **빌드 시점으로 앞당긴다.** 컴파일러가 소스를 컴파일하는 동안 애너테이션 프로세서가 동작해, 인덱싱 대상 타입과 그 "스테레오타입(마커)"의 목록을 평범한 `.properties` 형식 파일(`META-INF/spring.components`)로 산출물에 함께 묶어 둔다. 런타임에는 디렉토리를 뒤지는 대신 이 인덱스를 읽기만 하면 된다.

```
[ 빌드 타임 ]                              [ 런타임 ]
 javac + Processor                         ApplicationContext 기동
   │                                          │
   │ 소스의 @Indexed 메타애너테이션 탐색       │ @ComponentScan
   ▼                                          ▼
 META-INF/spring.components  ────읽기────▶  CandidateComponentsIndex
 (type=stereotype,stereotype...)            (런타임 클래스패스 스캔 생략)
```

런타임 쪽 소비자(`CandidateComponentsIndex`, `CandidateComponentsIndexLoader`)는 **spring-context** 모듈에 있고, 이 모듈은 그 인덱스 파일을 **생산**하는 책임만 진다.

---

## 2. 의존 관계

- **의존하는 것**: 사실상 JDK의 `javax.annotation.processing`, `javax.lang.model.*`(애너테이션 프로세싱 API)에만 의존한다. 스프링 다른 모듈에 대한 컴파일 의존이 없는 독립 프로세서다. 단 인덱싱 마커인 `org.springframework.stereotype.Indexed`는 **문자열 상수**로만 참조한다(직접 import 하지 않음).
- **의존받는 것(런타임 소비자)**: `../spring-context/README.md` 의 `CandidateComponentsIndexLoader`가 이 모듈이 만든 `META-INF/spring.components`를 로드한다.
- **등록 방식**: `META-INF/services/javax.annotation.processing.Processor`에 `CandidateComponentsIndexer`가 등록되어 있어, 이 jar를 애너테이션 프로세서 경로에 두면 컴파일러가 자동으로 발견한다.

---

## 3. 하위 챕터 목차

1. [01-애너테이션-프로세서-구조.md](01-애너테이션-프로세서-구조.md) — `CandidateComponentsIndexer`가 `Processor`로서 도는 생명주기와 전체 처리 흐름.
2. [02-스테레오타입-수집.md](02-스테레오타입-수집.md) — `StereotypesProvider` 3종과 `TypeHelper`: 어떤 타입을 인덱싱 대상으로 골라내고 무엇을 마커로 기록하는가.
3. [03-메타데이터-저장과-증분빌드.md](03-메타데이터-저장과-증분빌드.md) — `MetadataCollector`/`MetadataStore`/`PropertiesMarshaller`/`SortedProperties`: 인덱스를 모으고 병합하고 파일로 직렬화하는 과정.

---

## 4. 전체 패키지 구조 ASCII 맵

모든 클래스가 단일 패키지 `org.springframework.context.index.processor`에 들어 있다. 소스 루트는 `spring-context-indexer/src/main/java/`.

```
org.springframework.context.index.processor
│
├── CandidateComponentsIndexer      ← 진입점. javax Processor 구현 (@Deprecated)
│      init() / process()             전체 오케스트레이션
│
├── StereotypesProvider (interface)  ← "이 Element의 마커들을 내놔라"
│   ├── IndexedStereotypesProvider     @Indexed 메타애너테이션 추적(슈퍼클래스/인터페이스 포함)
│   ├── StandardStereotypesProvider    jakarta.* 애너테이션을 마커로
│   └── PackageInfoStereotypesProvider package-info → "package-info" 마커
│
├── TypeHelper                       ← javax.lang.model 위의 타입/애너테이션 유틸
│
├── ItemMetadata                     ← 인덱스 한 줄: type + stereotypes 집합
├── CandidateComponentsMetadata      ← ItemMetadata 목록(인덱스 전체)
│
├── MetadataCollector                ← 라운드마다 ItemMetadata 누적 + 이전 메타데이터 병합
├── MetadataStore                    ← META-INF/spring.components 읽기/쓰기 (Filer)
├── PropertiesMarshaller             ← 메타데이터 ↔ .properties 직렬화
├── SortedProperties                 ← 키 정렬 + 주석 제거된 결정적 출력
│
└── package-info.java
```

세 부류로 읽으면 된다. (1) **드라이버**=`CandidateComponentsIndexer`, (2) **무엇을 인덱싱할지 판정**=`StereotypesProvider` 3종 + `TypeHelper`, (3) **모델과 영속화**=`*Metadata` + `Metadata*` + `*Marshaller`/`SortedProperties`.
