# 06. 템플릿 표현식과 common 패키지

## 무엇을 / 왜

지금까지는 `"name.toUpperCase()"`처럼 **문자열 전체가 표현식**인 경우를 다뤘다. 그런데 실무에서 가장 자주 보는 형태는 오히려 이쪽이다.

```
"Hello #{name}! 당신의 점수는 #{score * 2}점입니다."
```

리터럴 텍스트와 표현식 블록(`#{...}`)이 섞인 **템플릿**이다. `@Value("${...}")`의 사촌이며, 메시지·이메일 본문·동적 라벨 등에 쓰인다. 이 장은 SpEL이 이런 혼합 문자열을 어떻게 쪼개고 합치는지, 그리고 그 일을 담당하는 `common` 패키지를 다룬다.

`common` 패키지가 `spel`과 분리된 이유가 있다. 템플릿을 텍스트와 표현식으로 분해하는 로직은 **어떤 표현식 언어를 쓰든 동일**하다. 그래서 SpEL 구체 문법과 무관한 이 공통 기반을 별도 패키지로 빼서, `SpelExpressionParser`가 상속해 재사용한다.

## 핵심 타입

```
 ExpressionParser (interface)
        △
 TemplateAwareExpressionParser (abstract, common)
        │  parseExpression(str, ctx):
        │    ctx.isTemplate() ? 템플릿 분해 : doParseExpression(통째로)
        △
 SpelExpressionParser (spel.standard)  ← doParseExpression 구현

 ─── 템플릿 분해 결과 ───
 CompositeStringExpression  ── 조각들을 순서대로 평가 후 문자열 결합
        ├── LiteralExpression   ("Hello ", "! ...점입니다." 등 순수 텍스트)
        └── SpelExpression      (#{name}, #{score*2} 등 진짜 표현식)

 ─── 템플릿임을 알리는 신호 ───
 ParserContext.isTemplate() == true
   구현: ParserContext.TEMPLATE_EXPRESSION (#{ } 고정)
        TemplateParserContext (prefix/suffix 커스터마이즈 가능)
```

### `TemplateAwareExpressionParser` — 분해의 본체

[02장](./02-파싱과-AST.md)에서 `SpelExpressionParser`가 이 추상 클래스를 상속한다고 했다. 이 클래스의 `parseExpression`이 갈림길이다(`common/TemplateAwareExpressionParser.java`).

```java
public Expression parseExpression(String expressionString, ParserContext context) {
    if (context != null && context.isTemplate()) {
        return parseTemplate(expressionString, context);   // 템플릿이면 분해
    }
    else {
        return doParseExpression(expressionString, context);  // 아니면 통째로 SpEL 파싱
    }
}
```

`doParseExpression`은 추상 메서드로, 실제 SpEL 파싱은 서브클래스(`SpelExpressionParser` → `InternalSpelExpressionParser`)가 채운다. 즉 **템플릿을 조각내는 일은 common이, 각 조각을 진짜 표현식으로 파싱하는 일은 spel이** 맡는 역할 분담이다.

### `LiteralExpression` — 텍스트 조각

순수 텍스트 부분을 나타내는 가장 단순한 `Expression` 구현이다(`common/LiteralExpression.java`). 무엇을 평가하든 고정 문자열을 그대로 돌려준다.

```java
public String getValue() { return this.literalValue; }
public Class<?> getValueType(EvaluationContext context) { return String.class; }
```

평가 컨텍스트도, 루트 객체도 무시한다. 템플릿의 `"Hello "` 같은 부분이 이걸로 표현된다. 템플릿 전체가 텍스트뿐이면 `parseTemplate`은 단일 `LiteralExpression`을 반환한다.

### `CompositeStringExpression` — 조각의 합

조각이 둘 이상이면 `CompositeStringExpression`으로 묶인다(`common/CompositeStringExpression.java`). 평가 시 **각 조각을 String으로 평가해 순서대로 이어 붙인다**.

```java
public String getValue(Object rootObject) {
    StringBuilder sb = new StringBuilder();
    for (Expression expression : this.expressions) {
        String value = expression.getValue(rootObject, String.class);  // 각 조각 평가
        if (value != null) sb.append(value);
    }
    return sb.toString();
}
```

`LiteralExpression`은 텍스트를 그대로, `SpelExpression`은 실제 평가 결과를 String으로 변환해 기여한다. `getValue`의 모든 오버로드(컨텍스트/루트/기대타입 조합)가 같은 방식으로 조각을 순회한다. 결과는 항상 문자열이므로, 기대 타입을 주면 마지막에 한 번 변환한다.

### `ParserContext` / `TemplateParserContext` — 템플릿 신호와 구분자

파서에게 "이건 템플릿이야"라고 알리는 것이 `ParserContext`다([01장](./01-핵심-개념과-아키텍처.md)). `isTemplate()`이 true이면서 표현식 블록의 prefix/suffix를 알려준다. 두 가지 기성품이 있다.

- `ParserContext.TEMPLATE_EXPRESSION` — prefix `#{`, suffix `}` 로 고정된 상수.
- `TemplateParserContext` — 생성자로 prefix/suffix를 지정(기본도 `#{`/`}`). `new TemplateParserContext("${", "}")`처럼 바꿀 수 있다.

## 동작 흐름 — 템플릿 한 줄의 여정

```
parser.parseExpression("Hello #{name}!", new TemplateParserContext())
        │ context.isTemplate() == true
        ▼
 parseTemplate → parseExpressions("Hello #{name}!", ctx)
        │  prefix "#{" 를 찾아가며 조각 분리
        │   "Hello "  → LiteralExpression
        │   "name"    → doParseExpression("name") = SpelExpression
        │   "!"       → LiteralExpression
        ▼
 CompositeStringExpression[ Literal("Hello "), Spel(name), Literal("!") ]

 ── 평가 ──
 exp.getValue(person)
        │ 조각별 평가:
        │   "Hello "   → "Hello "
        │   name(SpEL) → person.getName() → "홍길동"
        │   "!"        → "!"
        ▼
 "Hello 홍길동!"
```

분해 로직의 까다로운 부분은 **중첩과 문자열 리터럴 처리**다. `parseExpressions`는 `skipToCorrectEndSuffix`로 표현식 내부의 괄호 짝(`()[]{}`)을 스택으로 추적하고, 작은따옴표/큰따옴표 문자열 리터럴 안의 구분자는 무시한다. 덕분에 `#{ {1:'a}b'} }` 처럼 표현식 안에 `}`가 들어 있어도 올바른 끝을 찾는다. 닫는 suffix가 없거나 괄호 짝이 안 맞으면 `ParseException`을 위치 정보와 함께 던진다.

## 핵심 메서드 정리

- **`TemplateAwareExpressionParser.parseExpression`** — 템플릿 여부로 분기. SpEL과 공통 분해 로직의 접합점.
- **`parseExpressions` / `skipToCorrectEndSuffix`** — prefix~suffix 사이를 잘라 표현식으로, 나머지는 리터럴로. 괄호·문자열 리터럴을 고려한 중첩 안전 분해.
- **`CompositeStringExpression.getValue`** — 조각들을 String으로 평가·결합. 템플릿 평가의 본체.
- **`LiteralExpression.getValue`** — 컨텍스트 무관 고정 문자열 반환.

## 설계 포인트 / 확장점

- **공통/구체 분리**: 템플릿 분해(언어 무관)는 `common`에, 표현식 파싱(SpEL 고유)은 `spel`에. `TemplateAwareExpressionParser`의 추상 메서드 하나가 둘을 잇는다.
- **모든 조각이 `Expression`**: 텍스트조차 `LiteralExpression`이라는 `Expression`으로 균일화해, `CompositeStringExpression`이 종류를 구분하지 않고 순회·결합할 수 있다(컴포지트 패턴).
- **구분자 커스터마이즈**: `TemplateParserContext`로 `#{}` 외의 구분자도 지원. 다른 템플릿 관습과 공존한다.
- **중첩·리터럴 안전 파싱**: 단순 문자열 검색이 아니라 괄호 스택과 리터럴 스킵으로 견고하게 끝을 찾는다.

## 정리

`common` 패키지는 "리터럴 텍스트 + `#{...}` 표현식 블록"이 섞인 템플릿을 다루는 언어 중립 기반이다. `TemplateAwareExpressionParser`가 템플릿을 조각으로 분해하되 각 조각의 실제 파싱은 SpEL에 위임하고, 분해 결과는 `LiteralExpression`(텍스트)과 `SpelExpression`(표현식)을 담은 `CompositeStringExpression`으로 표현된다. 평가 시 조각들을 String으로 풀어 이어 붙이면 최종 문자열이 완성된다. 이로써 `@Value("#{...}")`부터 동적 메시지까지, 모듈의 모든 진입 형태가 하나의 `Expression` 추상으로 수렴한다.
