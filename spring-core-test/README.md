# spring-core-test — AOT/코어 테스트 지원 도구

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

`spring-core-test`는 **메인 산출물이 아니라 테스트를 돕는 모듈**이다. AOT(Ahead-Of-Time)로 생성된 자바 소스를 메모리 안에서 즉석 컴파일·로딩하고, 리플렉션/리소스 호출을 바이트코드 수준에서 가로채 `RuntimeHints` 설정이 실제 동작을 빠짐없이 덮는지 검증하는 도구 모음이다.

## 이 모듈이 푸는 문제

Spring 6부터 도입된 AOT 처리는 빌드 시점에 빈 정의·프록시·리플렉션 메타데이터를 **자바 소스 코드로 생성**한다. 이 생성된 코드가 정말 컴파일되고 의도대로 동작하는지 단위 테스트에서 확인하려면 두 가지가 필요하다.

1. **생성된 소스를 실제로 컴파일해 클래스로 띄우는 수단** — 디스크에 파일을 쓰지 않고, 테스트 클래스패스를 오염시키지 않으면서. → `org.springframework.core.test.tools` (`TestCompiler`).
2. **GraalVM 네이티브 이미지에서 필요한 `RuntimeHints`가 누락되지 않았는지 확인하는 수단** — 코드가 실행 중 실제로 어떤 리플렉션/리소스/프록시를 쓰는지 기록하고, 설정된 힌트와 대조. → `org.springframework.aot.agent` (Java Agent, 7.0에서 deprecated).

이 모듈은 위 두 축을 중심으로, AOT 생성 결과를 컴파일러에 넘기는 어댑터(`TestGenerationContext`, `CompilerFiles`)와 `SpringFactoriesLoader` 목 구현(`MockSpringFactoriesLoader`)을 함께 제공한다.

## 의존 관계

```
        ┌───────────────────────────────────────────────┐
        │                spring-core-test                │
        │  (Premain-Class: RuntimeHintsAgent)            │
        └───────────────┬───────────────────────────────┘
                        │ api
                        ▼
                  ┌───────────┐
                  │spring-core│   ← aot.hint / aot.generate / io.support / asm
                  └───────────┘

  optional / 컴파일 전용:
    assertj-core         (AssertJ 단언 — *Assert 클래스)
    junit-jupiter-api    (@CompileWithForkedClassLoader, @EnabledIfRuntimeHintsAgent)
    junit-platform-launcher (포크된 클래스로더로 테스트 재실행)
    qdox                 (소스에서 클래스명 파싱)
```

- **의존하는 모듈**: `spring-core` 하나뿐(api). 내부적으로 `spring-core`의 `org.springframework.asm`(ASM 재패키징), `aot.hint`, `aot.generate` 패키지를 직접 사용한다.
- **의존받는 모듈**: 프레임워크 전반의 테스트 코드. 특히 `spring-context`/`spring-beans`의 AOT 테스트, `spring-core`의 RuntimeHints 검증 테스트.

## 하위 챕터 목차

1. [01-모듈-지형도.md](01-모듈-지형도.md) — 네 개 패키지가 각각 무엇을 책임지는가, 두 개의 큰 축
2. [02-TestCompiler-동적-컴파일.md](02-TestCompiler-동적-컴파일.md) — 메모리 안에서 자바 소스를 컴파일·로딩하는 엔진
3. [03-포크된-클래스로더-격리.md](03-포크된-클래스로더-격리.md) — `@CompileWithForkedClassLoader`로 클래스패스를 격리하는 메커니즘
4. [04-AOT-생성-테스트-브리지.md](04-AOT-생성-테스트-브리지.md) — `TestGenerationContext`·`CompilerFiles`·`MockSpringFactoriesLoader`
5. [05-RuntimeHints-Agent.md](05-RuntimeHints-Agent.md) — 바이트코드 계측으로 리플렉션 호출을 기록·검증하는 Java Agent

## 전체 패키지 구조 ASCII 맵

```
spring-core-test/src/main/java
│
├── org/springframework/core/test/tools/        ← [축 1] 동적 컴파일 엔진
│   ├── TestCompiler                  컴파일 진입점(불변, with* 빌더)
│   ├── Compiled                      컴파일 결과 + 클래스 로딩/인스턴스화
│   ├── DynamicFile (sealed)          ├─ SourceFile   (.java + 클래스명 파싱)
│   │                                 └─ ResourceFile (임의 리소스)
│   ├── SourceFiles / ResourceFiles / ClassFiles   불변 컬렉션 래퍼
│   ├── ClassFile                     in-memory 바이트코드
│   ├── DynamicJavaFileManager        컴파일 산출물을 메모리에 보관
│   ├── DynamicClassLoader            생성된 클래스/리소스를 노출
│   ├── DynamicJavaFileObject / DynamicClassFileObject / DynamicResourceFileObject
│   ├── *Assert (Source/Resource/DynamicFile)      AssertJ 지원
│   ├── CompileWithForkedClassLoader  ← [축 1-b] 클래스패스 격리 애너테이션
│   │   + ...Extension + ...ClassLoader            JUnit 확장 + 포크 클래스로더
│   └── CompilationException / WritableContent
│
├── org/springframework/aot/test/generate/      ← [축 1-c] AOT→컴파일러 어댑터
│   ├── TestGenerationContext         InMemoryGeneratedFiles 기반 GenerationContext
│   └── CompilerFiles                 GeneratedFiles → TestCompiler 변환
│
├── org/springframework/core/test/io/support/   ← 기타 코어 테스트 보조
│   └── MockSpringFactoriesLoader     spring.factories 목 구현
│
├── org/springframework/aot/agent/               ← [축 2] Java Agent (deprecated 7.0)
│   ├── RuntimeHintsAgent             premain 진입점
│   ├── InvocationsRecorderClassTransformer / ...Visitor   ASM 바이트코드 재작성
│   ├── InstrumentedBridgeMethods     계측된 JDK 메서드 대체 구현
│   ├── InstrumentedMethod (enum)     계측 대상 + 힌트 매처
│   ├── RecordedInvocation            기록된 1회 호출
│   ├── RecordedInvocationsPublisher / ...Listener   리스너 발행
│   └── HintType / MethodReference
│
└── org/springframework/aot/test/agent/          ← [축 2-b] Agent 테스트 API
    ├── RuntimeHintsRecorder          record(Runnable) → 호출 수집
    ├── RuntimeHintsInvocations + ...Assert   AssertJ로 힌트 대조
    └── EnabledIfRuntimeHintsAgent    Agent 미적재 시 테스트 비활성화
```
