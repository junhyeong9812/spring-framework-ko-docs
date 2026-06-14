# spring-oxm — 객체와 XML 사이의 변환 추상화

## 한 줄 정의

`spring-oxm`은 자바 객체를 XML로 직렬화(marshal)하고 XML을 다시 객체로 역직렬화(unmarshal)하는 작업을, 구체적인 라이브러리(JAXB, XStream 등)와 무관한 **Spring 고유의 통일된 추상화**(`Marshaller` / `Unmarshaller`)로 감싸는 모듈이다. O/X Mapping = "Object/XML Mapping"의 약자다.

## 이 모듈이 푸는 문제

자바 진영에는 객체를 XML로 바꾸는 기술이 여럿 있다. JAXB(표준 데이터 바인딩), XStream(리플렉션 기반 직렬화) 등은 각자 API가 다르고, 던지는 예외도 다르며, 입출력 대상을 표현하는 방식도 제각각이다. 애플리케이션 코드가 이 중 하나에 직접 묶이면 기술을 갈아끼우기 어렵고, 예외 처리도 라이브러리마다 따로 짜야 한다.

`spring-oxm`은 이 문제를 세 가지로 정리한다.

- **통일된 계약**: 모든 변환기는 `marshal(Object, Result)` / `unmarshal(Source)` 단 두 메서드로 노출된다. 호출자는 JAXB를 쓰는지 XStream을 쓰는지 알 필요가 없다.
- **JAXP 표준 입출력**: 입력은 `javax.xml.transform.Source`, 출력은 `javax.xml.transform.Result`로 받는다. DOM·SAX·StAX·Stream 어느 형태든 같은 메서드로 처리된다.
- **일관된 예외 변환**: 라이브러리별 예외를 Spring의 `DataAccessException`과 동일한 철학을 가진 비검사 예외 계층(`XmlMappingException`)으로 번역한다.

이 추상화는 `spring-web`의 `MarshallingHttpMessageConverter`, `spring-webmvc`의 `MarshallingView` 같은 상위 모듈이 "어떤 XML 라이브러리든 꽂아 쓸 수 있게" 만드는 토대가 된다.

## 의존 관계

```
        ┌────────────────────────────────────────────┐
        │  사용하는 쪽 (상위 모듈/애플리케이션)         │
        │  spring-web, spring-webmvc, spring-ws ...    │
        └───────────────────┬────────────────────────┘
                            │ Marshaller / Unmarshaller 로만 의존
                            ▼
        ┌────────────────────────────────────────────┐
        │                spring-oxm                   │
        └───────────────────┬────────────────────────┘
                            │ 의존
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
       spring-core      spring-beans    (선택) 외부 라이브러리
       (NestedRuntime   (Bean 생명주기   JAXB(jakarta.xml.bind),
        Exception,       Aware 인터페이스, XStream(com.thoughtworks)
        StaxUtils,       Namespace 파서)
        Resource)
```

- **의존하는 모듈**: `spring-core`(예외 기반 클래스 `NestedRuntimeException`, `StaxUtils`, `Resource`, 클래스패스 스캐닝), `spring-beans`(`InitializingBean`·`BeanClassLoaderAware`, XML 네임스페이스 파서 기반 클래스).
- **선택적 외부 라이브러리**: JAXB(`jakarta.xml.bind`)와 XStream은 **컴파일 시 optional**이다. 실제로 쓰는 구현에 해당하는 라이브러리만 런타임에 있으면 된다.
- **의존받는 모듈**: `spring-web`, `spring-webmvc`, Spring Web Services 등 XML 메시지를 객체와 변환해야 하는 모든 상위 모듈.

## 내부 목차

1. [핵심 추상화 — Marshaller·Unmarshaller와 예외 계층](01-핵심-추상화.md)
2. [AbstractMarshaller — Source/Result 디스패치와 템플릿 메서드](02-추상-기반-클래스.md)
3. [Jaxb2Marshaller — JAXB 통합과 보안](03-jaxb2-marshaller.md)
4. [XStreamMarshaller와 XML 네임스페이스 설정](04-xstream과-설정.md)

## 전체 패키지 구조 ASCII 맵

```
org.springframework.oxm
│
├── (root)  ─────────── 핵심 계약 + 예외 계층
│     ├── Marshaller                 객체 → XML (marshal)
│     ├── Unmarshaller               XML → 객체 (unmarshal)
│     ├── GenericMarshaller          제네릭 Type 지원 (supports(Type))
│     ├── GenericUnmarshaller        제네릭 Type 지원
│     │
│     ├── XmlMappingException        (추상) 모든 O/X 예외의 뿌리
│     │     ├── MarshallingException (추상)
│     │     │     ├── MarshallingFailureException
│     │     │     └── UnmarshallingFailureException
│     │     ├── ValidationFailureException
│     │     └── UncategorizedMappingException
│
├── support  ─────────── 추상 기반 구현 + 보조 유틸
│     ├── AbstractMarshaller         Source/Result 종류별 디스패치 (템플릿 메서드)
│     ├── MarshallingSource          Marshaller 를 JAXP Source 로 어댑트
│     └── SaxResourceUtils           Resource → SAX InputSource
│
├── mime  ─────────────── 바이너리 첨부(MTOM/XOP/SwA) 최적화
│     ├── MimeContainer              첨부 컨테이너 (SOAP/메일 메시지 추상)
│     ├── MimeMarshaller             첨부를 분리 저장하는 marshal
│     └── MimeUnmarshaller           첨부를 읽어오는 unmarshal
│
├── jaxb  ─────────────── JAXB(jakarta.xml.bind) 구현
│     ├── Jaxb2Marshaller            대표 구현. Generic+Mime 전부 구현
│     └── ClassPathJaxb2TypeScanner  패키지 스캔으로 JAXB 클래스 탐지
│
├── xstream  ──────────── XStream 구현
│     ├── XStreamMarshaller          AbstractMarshaller 확장
│     └── CatchAllConverter          보안용 catch-all 컨버터
│
└── config  ───────────── XML <oxm:...> 네임스페이스 지원
      ├── OxmNamespaceHandler             네임스페이스 핸들러
      └── Jaxb2MarshallerBeanDefinitionParser  <oxm:jaxb2-marshaller/> 파서
```

> 버전 기준: Spring Framework 7.1.0-SNAPSHOT.
