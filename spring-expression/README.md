# spring-expression — SpEL, 런타임 표현식 엔진

> Spring Framework 7.1.0-SNAPSHOT 기준

## 한 줄 정의

`spring-expression`은 **문자열로 작성된 표현식을 파싱해 객체 그래프에 대해 동적으로 평가**하는 엔진, 즉 **SpEL(Spring Expression Language)** 을 제공하는 모듈이다.

## 이 모듈이 푸는 문제

애플리케이션을 짜다 보면 "코드를 다시 컴파일하지 않고도 런타임에 동작을 바꾸고 싶은" 지점이 자주 생긴다.

- `@Value("#{systemProperties['user.region']}")` 처럼 설정 값을 동적으로 주입하고 싶다.
- `@PreAuthorize("hasRole('ADMIN') and #user.id == principal.id")` 처럼 보안 규칙을 선언적으로 쓰고 싶다.
- 캐시 키(`@Cacheable(key = "#id")`), 메시지 템플릿, 조건 평가 등 **문자열 안에 작은 프로그램**을 박아 넣고 싶다.

SpEL은 이 모든 곳에서 공통으로 쓰이는 "작은 언어"다. 프로퍼티/메서드 접근, 산술/논리/관계 연산, 컬렉션 셀렉션·프로젝션, 타입 참조, 빈 참조, 생성자 호출, 삼항/엘비스 연산자까지 지원하면서도, 그 모든 동작을 **호출자가 갈아 끼울 수 있는 전략(SPI)** 으로 노출한다. 덕분에 같은 엔진이 데이터 바인딩처럼 안전하게 제한된 환경에서도, `@Bean` 정의처럼 전권을 가진 환경에서도 재사용된다.

또한 자주 평가되는 표현식은 **바이트코드로 컴파일**해 인터프리터 대비 훨씬 빠르게 실행할 수 있다.

## 의존 관계

```
            ┌────────────────────┐
            │   spring-core       │  TypeDescriptor, ConversionService,
            │   (convert, asm)    │  ReflectionUtils, ASM 바이트코드 라이브러리
            └─────────┬──────────┘
                      │ 의존
            ┌─────────▼──────────┐
            │  spring-expression  │  ◀── 이 모듈
            └─────────┬──────────┘
                      │ 의존받음
   ┌──────────────────┼───────────────────────┐
   │                  │                        │
spring-context     spring-security        spring-data, ...
(@Value, SpEL      (@PreAuthorize 등)     (쿼리 파생 등)
 빈 정의 평가)
```

- **의존하는 모듈**: `spring-core` 하나. 타입 변환(`TypeDescriptor`, `ConversionService`), 리플렉션 유틸, 그리고 컴파일을 위한 번들 ASM(`org.springframework.asm`)을 가져다 쓴다.
- **의존받는 모듈**: `spring-context`(빈 정의의 `#{...}` 평가, `@Value`), `spring-security`, 메시징/캐시 추상화 등 Spring 생태계 전반.

## 하위 챕터 목차

1. [01-핵심-개념과-아키텍처.md](./01-핵심-개념과-아키텍처.md) — `Expression` / `ExpressionParser` / `EvaluationContext` 3대 추상과 SPI 지형도
2. [02-파싱과-AST.md](./02-파싱과-AST.md) — Tokenizer와 손으로 짠 재귀 하강 파서, 그리고 AST의 구조
3. [03-평가-실행-흐름.md](./03-평가-실행-흐름.md) — `ExpressionState`, 노드 평가, 프로퍼티·메서드 접근의 실제 흐름
4. [04-평가-컨텍스트와-확장점.md](./04-평가-컨텍스트와-확장점.md) — Standard/Simple 컨텍스트와 Accessor·Resolver 전략
5. [05-컴파일러와-바이트코드.md](./05-컴파일러와-바이트코드.md) — SpEL 컴파일러, `CompiledExpression`, 컴파일 모드
6. [06-템플릿-표현식과-common.md](./06-템플릿-표현식과-common.md) — `common` 패키지: 템플릿(`#{...}`)과 리터럴/합성 표현식

## 전체 패키지 구조 ASCII 맵

```
org.springframework.expression
│
├── (root)  ── 언어 중립 추상 + SPI 계약
│     Expression, ExpressionParser, EvaluationContext, ParserContext
│     TypedValue, Operation, ExpressionException 계열
│     ── 확장 전략(SPI) ──
│     PropertyAccessor, IndexAccessor, MethodResolver/MethodExecutor,
│     ConstructorResolver/ConstructorExecutor, BeanResolver,
│     TypeLocator, TypeConverter, TypeComparator, OperatorOverloader,
│     TargetedAccessor
│
├── common  ── 파서 구현이 공유하는 기반
│     TemplateAwareExpressionParser  (템플릿 #{...} 분해)
│     LiteralExpression, CompositeStringExpression,
│     TemplateParserContext, ExpressionUtils
│
└── spel  ── SpEL 구체 구현
    │   SpelNode, ExpressionState, SpelParserConfiguration,
    │   SpelCompilerMode, CompiledExpression, CodeFlow,
    │   SpelEvaluationException / SpelParseException / SpelMessage
    │
    ├── standard  ── 진입점 + 렉서/파서 + 컴파일러
    │     SpelExpressionParser  (공개 진입점)
    │     SpelExpression        (파싱된 표현식 = AST 보관 + 평가/컴파일 제어)
    │     Tokenizer, Token, TokenKind
    │     InternalSpelExpressionParser  (재귀 하강 파서)
    │     SpelCompiler           (AST → JVM 바이트코드)
    │
    ├── ast  ── 추상 구문 트리 노드 (~50개)
    │     SpelNodeImpl(공통 상위)
    │     리터럴: IntLiteral, StringLiteral, BooleanLiteral, ...
    │     참조:   PropertyOrFieldReference, MethodReference, Indexer,
    │             VariableReference, FunctionReference, BeanReference,
    │             TypeReference, ConstructorReference
    │     연산자: OpPlus, OpMinus, OpEQ, OpAnd, Operator(상위), ...
    │     흐름:   Ternary, Elvis, Assign, CompoundExpression
    │     컬렉션: InlineList, InlineMap, Projection, Selection
    │
    └── support  ── SPI의 기본(reflection 기반) 구현
          StandardEvaluationContext, SimpleEvaluationContext
          ReflectivePropertyAccessor, ReflectiveMethodResolver/Executor,
          ReflectiveConstructorResolver/Executor, ReflectiveIndexAccessor,
          DataBindingPropertyAccessor, DataBindingMethodResolver, MapAccessor,
          StandardTypeLocator/Converter/Comparator, StandardOperatorOverloader,
          ReflectionHelper
```

이 책은 위 지형을 따라, **"표현식 문자열이 들어와서 값이 되어 나가기까지"** 의 여정을 단계별로 좇는다.
