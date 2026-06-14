# 02. 파싱과 AST

## 무엇을 / 왜

`parser.parseExpression("1 + 2 * name.length()")` 한 줄이 호출되면, 그 안에서 두 단계가 일어난다. **렉싱**(문자열 → 토큰 스트림)과 **파싱**(토큰 → 추상 구문 트리, AST). 이 장은 SpEL이 어떻게 사람이 쓴 표현식 문자열을 평가 가능한 트리로 바꾸는지를 다룬다.

SpEL 파서가 흥미로운 이유는 ANTLR 같은 파서 생성기를 쓰지 않고 **손으로 짠 재귀 하강 파서**라는 점이다. 클래스 주석도 "Handwritten SpEL parser"라고 못 박는다. 이 선택 덕분에 의존성이 가볍고, 연산자 우선순위가 메서드 호출 구조에 그대로 드러난다.

## 핵심 타입

```
 SpelExpressionParser  (공개 진입점, 재사용/thread-safe)
        │ doParseExpression
        ▼
 InternalSpelExpressionParser  (1회용, thread-unsafe)
        │
        ├─(1)─▶ Tokenizer ──────▶ List<Token>   토큰 스트림
        │                          (TokenKind + 위치 + payload)
        │
        └─(2)─▶ 재귀 하강 파싱 ──▶ SpelNodeImpl (AST 루트)
                                       │
                                  SpelExpression 으로 래핑
```

### `SpelExpressionParser` — 얇은 공개 진입점

사용자가 직접 만드는 단 하나의 파서 클래스다. 실제 로직은 거의 없다. `SpelParserConfiguration`을 들고 있다가, 파싱 요청이 오면 **매번 새로운 `InternalSpelExpressionParser`를 만들어** 위임한다(`SpelExpressionParser.doParseExpression`).

```java
protected SpelExpression doParseExpression(String expressionString, ParserContext context) {
    return new InternalSpelExpressionParser(this.configuration)
            .doParseExpression(expressionString, context);
}
```

왜 매번 새로? 내부 파서가 파싱 중간 상태(토큰 포인터, 노드 스택)를 필드에 들고 있어 thread-safe하지 않기 때문이다. 공개 파서는 재사용 가능해야 하므로, 상태를 가진 부분을 1회용 객체로 격리한 것이다. 참고로 `SpelExpressionParser`는 `TemplateAwareExpressionParser`를 상속하는데, 이는 `#{...}` 템플릿 처리를 위한 것으로 [06장](./06-템플릿-표현식과-common.md)에서 다룬다.

### `Tokenizer` / `Token` / `TokenKind` — 렉서

`Tokenizer`는 입력 문자열을 한 글자씩 훑으며 토큰을 쌓는다(`Tokenizer.process()`). 알파벳이면 식별자를 모으고, 그 외에는 큰 `switch`로 연산자·구분자를 분류한다. 두 글자 토큰(`++`, `&&`, `?.` 등)은 다음 글자를 미리 보고 판단한다.

```java
case '+':
    if (isTwoCharToken(TokenKind.INC)) pushPairToken(TokenKind.INC);  // ++
    else pushCharToken(TokenKind.PLUS);                                // +
    break;
```

성능 디테일도 보인다. 숫자/16진수 판별을 위해 256칸짜리 `FLAGS` 바이트 배열을 정적 초기화해 두고 비트 검사로 빠르게 분류한다. 또 한 가지, `instanceof`·`matches`·`between`·`and`·`or` 같은 **텍스트형 연산자**는 토크나이저가 그냥 식별자로 흘려보내고, 파서가 문맥에서 연산자로 재해석한다(`ALTERNATIVE_OPERATOR_NAMES` 와 `maybeEatRelationalOperator`).

### `SpelNode` / `SpelNodeImpl` — AST의 뼈대

파싱 결과는 `SpelNodeImpl`을 상위로 하는 트리다. `SpelNode` 인터페이스(`spel/SpelNode.java`)가 노드의 공개 계약을, 추상 클래스 `SpelNodeImpl`(`spel/ast/SpelNodeImpl.java`)이 공통 구현을 담는다. 모든 노드는 자식 배열(`children`)과 표현식 문자열 내 위치(`startPos`/`endPos`)를 가진다. 위치 정보는 정확한 오류 메시지를 위한 것이다.

```
 SpelNode (interface) ── getValue / setValue / isWritable / toStringAST
        △                  isCompilable / generateCode (컴파일용, 05장)
        │
 SpelNodeImpl (abstract) implements SpelNode, Opcodes
        △   getValueInternal(...) ← 각 노드가 구현하는 평가 진입점
        │   exitTypeDescriptor    ← 평가하며 학습한 결과 타입(컴파일에 사용)
        ├── Literal 계열 (IntLiteral, StringLiteral, BooleanLiteral ...)
        ├── PropertyOrFieldReference, MethodReference, Indexer
        ├── VariableReference, FunctionReference, BeanReference, TypeReference
        ├── Operator 계열 (OpPlus, OpEQ, OpAnd ...)
        ├── Ternary, Elvis, Assign, CompoundExpression
        └── InlineList, InlineMap, Projection, Selection
```

`ast` 패키지에는 50개에 가까운 노드가 있지만, 종류로 묶으면 **리터럴 / 참조 / 연산자 / 흐름제어 / 컬렉션** 다섯 갈래다.

## 동작 흐름 — 재귀 하강과 연산자 우선순위

`InternalSpelExpressionParser`의 진입점은 `doParseExpression`이다. 토크나이즈한 뒤 `eatExpression()`을 호출하고, 토큰이 남으면 오류를 낸다.

```java
this.tokenStream = new Tokenizer(expressionString).process();
SpelNodeImpl ast = eatExpression();
if (peekToken() != null) throw ...MORE_INPUT;   // 다 안 먹었으면 잘못된 입력
return new SpelExpression(expressionString, ast, this.configuration);
```

핵심은 `eatXxx` 메서드들의 **호출 계층이 곧 연산자 우선순위**라는 점이다. 우선순위가 낮은 연산자일수록 바깥쪽에서 파싱된다.

```
eatExpression            : 할당(=), 엘비스(?:), 삼항(?:)
   └ eatLogicalOrExpression    : or, ||
        └ eatLogicalAndExpression : and, &&
             └ eatRelationalExpression : > < >= <= == != instanceof matches between
                  └ eatSumExpression        : + -
                       └ eatProductExpression   : * / %
                            └ eatPowerIncDecExpression : ^ , ++ --
                                 └ eatUnaryExpression      : 전위 + - ! ++ --
                                      └ eatPrimaryExpression
                                           └ eatStartNode  : 리터럴/괄호/타입/메서드/...
```

예를 들어 `1 + 2 * 3`을 파싱하면, `eatSumExpression`이 `+`를 만나기 전에 `eatProductExpression`이 먼저 `2 * 3`을 한 노드로 묶는다. 그래서 곱셈이 덧셈보다 트리에서 더 깊이(먼저 평가되도록) 들어간다.

```
        OpPlus
        /     \
   IntLiteral  OpMultiply
      (1)       /     \
          IntLiteral  IntLiteral
             (2)         (3)
```

각 `eatXxx`는 보통 `while (peekToken(연산자)) { ... new OpXxx(left, right) }` 패턴으로, 왼쪽 결합 연산자를 왼쪽으로 치우친 트리로 쌓는다.

### startNode — 잎(leaf) 만들기

재귀의 바닥인 `eatStartNode()`는 표현식의 "원자"를 만든다. 리터럴, 괄호식, `T(...)` 타입 참조, `null`, `new ...` 생성자, 메서드/프로퍼티, `#var`/`#func`, `@bean`, 프로젝션/셀렉션, 인라인 리스트/맵을 차례로 시도한다.

```java
private SpelNodeImpl eatStartNode() {
    if (maybeEatLiteral()) return pop();
    else if (maybeEatParenExpression()) return pop();
    else if (maybeEatTypeReference() || maybeEatNullReference() ||
             maybeEatConstructorReference() || maybeEatMethodOrProperty(false) ||
             maybeEatFunctionOrVar()) return pop();
    else if (maybeEatBeanReference()) return pop();
    else if (maybeEatProjection(false) || maybeEatSelection(false) ||
             maybeEatIndexer(false)) return pop();
    else if (maybeEatInlineListOrMap()) return pop();
    else return null;
}
```

`maybeEatXxx`는 "맞으면 노드를 만들어 스택(`constructedNodes`)에 push하고 true 반환" 규약을 따른다. 만들어진 노드는 `pop()`으로 꺼낸다. 이 작은 스택이 파서가 부분 결과를 주고받는 통로다.

### 점(.)으로 이어지는 체인 — CompoundExpression

`person.address.city` 처럼 점으로 이어진 접근은 `eatPrimaryExpression`이 처리한다. 시작 노드를 하나 먹은 뒤, `eatNode()`로 `.`·`?.`(널 세이프)·`[...]`가 이어지는 동안 노드를 모은다. 두 개 이상이면 `CompoundExpression`으로 묶는다.

```java
SpelNodeImpl start = eatStartNode();
SpelNodeImpl node = eatNode();
while (node != null) { nodes.add(node); node = eatNode(); }
return new CompoundExpression(...);   // 평가 시 왼쪽 결과를 다음의 컨텍스트로 전달
```

`CompoundExpression`은 평가될 때 첫 노드의 결과를 "활성 컨텍스트 객체"로 만들고, 그 위에서 다음 노드를 평가하는 식으로 체인을 흐른다(상세는 [03장](./03-평가-실행-흐름.md)).

## 핵심 메서드 정리

- **`Tokenizer.process()`** — 문자열을 토큰 리스트로. 두 글자 연산자 선판단, 텍스트형 연산자를 식별자로 흘리기가 포인트.
- **`InternalSpelExpressionParser.eatExpression()`** — 파싱의 최상위. 할당·삼항·엘비스를 가장 바깥에서 처리.
- **`eatStartNode()` / `maybeEatXxx`** — 잎 노드 생성. push/pop 스택 규약.
- **`maybeEatInlineListOrMap()`** — `{1,2,3}`(리스트)와 `{a:1}`(맵)을 첫 구분자(`,` vs `:`)를 보고 분기하는 영리한 부분.

## 설계 포인트 / 확장점

- **파서 생성기 없이 손으로**: 우선순위가 메서드 콜 그래프로 표현되어 읽기 쉽고, 빌드 의존성이 없다. 대신 문법 변경은 직접 코드를 고쳐야 한다.
- **상태 격리**: 공개 파서는 stateless·재사용, 내부 파서는 stateful·1회용. thread-safety를 타입 분리로 달성했다.
- **위치 추적**: 모든 노드가 `startPos`/`endPos`를 보존해, 평가/파싱 오류가 `SpelParseException`에 정확한 위치를 실어 보낼 수 있다.
- **확장점은 거의 없음**: 파서 자체는 닫힌 구현이다. SpEL의 확장은 문법이 아니라 **평가 단계의 SPI**(04장)에서 일어난다.

## 정리

파싱은 `SpelExpressionParser`(얇은 진입점) → `InternalSpelExpressionParser`(1회용 재귀 하강 파서) → `Tokenizer`(렉서)의 협업이다. 토크나이저가 문자열을 토큰으로 쪼개면, 파서는 연산자 우선순위 순서로 배치된 `eatXxx` 메서드 계층을 따라 내려가며 `SpelNodeImpl` 트리를 쌓는다. 이렇게 만들어진 AST는 `SpelExpression` 안에 담겨, 다음 장에서 다룰 평가의 입력이 된다.
