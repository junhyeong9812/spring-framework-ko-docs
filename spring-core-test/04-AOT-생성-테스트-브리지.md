# 04 — AOT 생성 결과를 컴파일러로 잇는 브리지

## 무엇을 / 왜

02~03장은 "소스 문자열을 컴파일하는 엔진"을 다뤘다. 그런데 AOT 처리가 실제로 만드는 산출물은 흩어진 문자열이 아니라 `GeneratedFiles`라는 **추상 컬렉션**(소스/리소스/클래스 종류별)이다. 테스트는 이 컬렉션을 통째로 `TestCompiler`에 먹여야 한다. `aot.test.generate` 패키지의 두 타입이 그 변환 어댑터다. 여기에 더해, `spring.factories` 메커니즘에 의존하는 코드를 테스트하기 위한 `MockSpringFactoriesLoader`를 함께 본다.

## 핵심 타입

```
   AOT 처리 (빈/프록시/힌트 등록 코드를 생성)
        │ 산출
        ▼
   InMemoryGeneratedFiles   (spring-core: Kind별 path→content 맵)
        ▲
        │ 보관
   TestGenerationContext     extends DefaultGenerationContext
        │                    implements UnaryOperator<TestCompiler>
        │ apply(testCompiler)
        ▼
   CompilerFiles             GeneratedFiles → TestCompiler.with*()
        │
        ▼
   TestCompiler (02장)


   [별도 보조]  MockSpringFactoriesLoader  extends SpringFactoriesLoader
```

## 동작 흐름: AOT 산출물을 컴파일하기까지

```
new TestGenerationContext(MyTarget.class)        // 1. InMemoryGeneratedFiles 준비
   │
   ├─ (AOT 코드가 context.getGeneratedFiles() 에 소스/리소스/클래스 등록)
   │
   ▼
TestCompiler.forSystem().with(generationContext)  // 2. UnaryOperator 로 자기 자신 주입
   │   └─ generationContext.apply(testCompiler)
   │         └─ CompilerFiles.from(generatedFiles).apply(testCompiler)
   │               ├─ Kind.SOURCE   → SourceFile.of(inputStreamSource)   → withSources
   │               ├─ Kind.RESOURCE → ResourceFile.of(...)               → withResources
   │               └─ Kind.CLASS    → ClassFile.of(toClassName(path),...) → withClasses
   │
   ▼
.compile(compiled -> { ... })                     // 3. 02장 엔진으로 컴파일·검증
```

`TestGenerationContext`가 `UnaryOperator<TestCompiler>`를 직접 구현한다는 점이 핵심이다. 그래서 `TestCompiler.with(context)` 한 줄로 "이 컨텍스트가 그동안 모은 생성 파일 전부"가 컴파일러 입력으로 흘러든다.

## 핵심 메서드

### `TestGenerationContext` — 테스트용 GenerationContext

`DefaultGenerationContext`(spring-core의 AOT 기반 클래스)를 상속하되, 생성 파일 저장소를 **메모리 구현(`InMemoryGeneratedFiles`)으로 고정**한다.

```java
public TestGenerationContext(ClassNameGenerator classNameGenerator) {
    super(classNameGenerator, new InMemoryGeneratedFiles());
}
```

여러 생성자 오버로드는 "AOT가 코드를 붙일 기본 타깃"을 받는 다양한 방법이다. 인자 없는 기본 생성자는 상수 `TEST_TARGET = ClassName.get("com.example", "TestTarget")`을 쓴다. `getGeneratedFiles()`는 반환 타입을 `InMemoryGeneratedFiles`로 좁혀(covariant override), 테스트가 생성 결과를 직접 들여다볼 수 있게 한다.

### `TestGenerationContext.apply(TestCompiler)`

`UnaryOperator` 구현체로서, 자신이 보관한 메모리 파일을 `CompilerFiles`에 위임해 컴파일러를 구성한 **새 `TestCompiler`**를 돌려준다. 02장에서 본 `with(UnaryOperator)` 훅이 바로 이걸 위해 존재한다.

### `CompilerFiles.apply(TestCompiler)` — 종류별 변환

```java
return testCompiler
    .withSources(adapt(Kind.SOURCE,  (path, in) -> SourceFile.of(in)))
    .withResources(adapt(Kind.RESOURCE, ResourceFile::of))
    .withClasses(adapt(Kind.CLASS, (path, in) -> ClassFile.of(ClassFile.toClassName(path), in)));
```

`adapt`는 `InMemoryGeneratedFiles`에서 해당 `Kind`의 모든 항목을 꺼내 `(경로, 내용)` 쌍을 `DynamicFile`/`ClassFile`로 변환하는 작은 헬퍼다. 소스는 `SourceFile`로(02장의 클래스명 파싱이 여기서 작동), 클래스는 경로를 클래스명으로 역산해 `ClassFile`로 주입된다. 즉 **AOT가 이미 컴파일해둔 클래스는 다시 컴파일하지 않고 바이트코드로 주입**되고, 소스만 `javac`를 탄다.

## MockSpringFactoriesLoader — spring.factories를 코드로

`SpringFactoriesLoader`는 보통 클래스패스의 `META-INF/spring.factories`를 읽어 팩토리 구현 목록을 로딩한다. 테스트에서 매번 리소스 파일을 두는 건 번거롭다. `MockSpringFactoriesLoader`는 부모(`SpringFactoriesLoader`)에 **빈 `factories` 맵을 직접 들고 들어가**, 코드로 항목을 채우게 한다.

```java
MockSpringFactoriesLoader loader = new MockSpringFactoriesLoader();
loader.add(MyFactory.class, MyFactoryImpl.class);   // 클래스명 등록 → 정상 인스턴스화
loader.addInstance(MyFactory.class, existingInstance); // 이미 만든 인스턴스 등록
```

두 등록 방식의 차이가 설계의 묘다.

- `add(...)`는 구현 **클래스명**을 맵에 넣는다. 로딩 시 부모의 표준 인스턴스화 경로를 탄다.
- `addInstance(...)`는 이미 만들어진 객체를 등록한다. 이때 맵에는 `"!타입:구현클래스명<시퀀스>"` 형태의 **`!`로 시작하는 가짜 참조 문자열**을 넣고, 실제 객체는 별도 `implementations` 맵에 보관한다.

로딩 훅 `instantiateFactory`는 이름이 `!`로 시작하면 새로 생성하지 않고 보관해둔 인스턴스를 그대로 반환한다.

```java
protected <T> T instantiateFactory(String implementationName, Class<T> type, ...) {
    if (implementationName.startsWith("!")) {
        Object implementation = this.implementations.get(implementationName);
        if (implementation != null) {
            return (T) implementation;
        }
    }
    return super.instantiateFactory(implementationName, type, ...);
}
```

`!` 접두사와 시퀀스 번호(`AtomicInteger`)는, 같은 타입의 인스턴스를 여러 개 등록해도 참조 문자열이 충돌하지 않게 하는 장치다. 덕분에 **클래스명만 아는 등록**과 **완성된 객체를 꽂는 등록**을 한 로더가 자연스럽게 섞어 다룬다.

## 설계 포인트

- **`UnaryOperator<TestCompiler>` 합성**: `TestGenerationContext`와 `CompilerFiles`가 모두 이 인터페이스를 구현해, `TestCompiler.with(...)`/`apply(...)` 체인으로 깔끔히 결합된다. 컴파일러는 자기 입력이 어디서 왔는지 몰라도 된다(02장 불변 빌더의 결실).
- **컴파일과 주입의 분리**: 이미 바이트코드가 있는 산출물(`Kind.CLASS`)은 `ClassFile`로 주입만 하고, 소스(`Kind.SOURCE`)만 컴파일한다. AOT가 부분적으로 미리 컴파일한 결과를 효율적으로 다룬다.
- **상속 훅 재정의**: `MockSpringFactoriesLoader`는 `SpringFactoriesLoader`의 `protected instantiateFactory`만 좁게 오버라이드해, 나머지 로딩 로직(캐싱·정렬·실패 처리)은 부모를 그대로 쓴다.

## 정리

`aot.test.generate`는 AOT의 `GeneratedFiles`라는 추상 산출물을 `SourceFile`/`ResourceFile`/`ClassFile`로 분해해 `TestCompiler`에 먹이는 **얇은 어댑터 층**이다. `TestGenerationContext`가 메모리 저장소 + `UnaryOperator` 역할을 겸하고, `CompilerFiles`가 종류별 변환을 담당한다. `MockSpringFactoriesLoader`는 그와 별개로, `spring.factories` 의존 코드를 파일 없이 코드로 테스트하게 해주는 독립 보조 도구다.
