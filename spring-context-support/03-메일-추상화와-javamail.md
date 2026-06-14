# 03 — 메일 추상화와 Jakarta Mail 통합

## 무엇을 / 왜

Jakarta Mail(구 JavaMail) API로 직접 메일을 보내려면 `Session`, `Transport`, `MimeMessage`를 일일이 다뤄야 하고, 그 코드는 메일 서버 인프라에 강하게 묶여 테스트도 어렵다. `org.springframework.mail` 패키지는 이를 **두 단계 추상화**로 감싼다.

- `MailSender` — 메일 시스템 종류와 무관한 "단순 메일 발송" 전략. JavaMail에 의존하지 않아 클라이언트 테스트가 쉽다.
- `JavaMailSender` — MIME(첨부·HTML·인라인 이미지)이 필요할 때 쓰는 확장 인터페이스. Jakarta Mail 기반.

핵심 가치는 "클라이언트 코드는 `Session`을 절대 다루지 않는다"이다. 세션·트랜스포트·자원 관리를 전부 sender 구현 뒤로 숨긴다.

## 핵심 타입

```
org.springframework.mail
┌───────────────────────────────────────────────────────────┐
│ MailSender                 send(SimpleMailMessage...)       │ 단순 발송 전략
│   ▲ extends                                                 │
│ JavaMailSender             send(MimeMessage...)             │ MIME 확장
│                            send(MimeMessagePreparator...)   │
│                            createMimeMessage()              │
└───────────────────────────────────────────────────────────┘
            ▲ implements
   JavaMailSenderImpl  ── host/port/username/password/Session 보유
            │ 사용/생성
            ├── SmartMimeMessage        기본 인코딩·FileTypeMap을 품은 MimeMessage
            ├── MimeMessageHelper       MIME 메시지 작성 헬퍼(첨부/HTML/인라인)
            ├── MimeMessagePreparator   콜백으로 메시지 준비
            └── ConfigurableMimeFileTypeMap  확장자→MIME 타입 매핑

   메시지 모델:                예외 계층(전부 unchecked MailException):
   MailMessage (공통 IF)       MailException
   ├ SimpleMailMessage         ├ MailParseException
   └ MimeMailMessage           ├ MailPreparationException
                               ├ MailAuthenticationException
                               └ MailSendException (실패 메시지 맵 보유)
```

`MailSender`는 인터페이스 자체에 배치 발송의 편의 메서드를 default로 담고 있다. 단건 `send(SimpleMailMessage)`는 배열 버전으로 위임한다.

```java
default void send(SimpleMailMessage simpleMessage) throws MailException {
    send(new SimpleMailMessage[] {simpleMessage});
}
void send(SimpleMailMessage... simpleMessages) throws MailException;
```

## 동작 흐름 1 — Preparator 콜백으로 MIME 메시지 보내기

`JavaMailSender`가 권장하는 사용법은 `MimeMessagePreparator` 콜백이다. 이 default 메서드는 "메시지 생성 → 사용자 콜백으로 채우기 → 발송"을 한 묶음으로 처리하며, **예외를 Spring의 `MailException` 계층으로 일괄 변환**한다.

```
send(MimeMessagePreparator...)
   │
   for each preparator:
   ├─ mimeMessage = createMimeMessage()      ← 빈 MIME 메시지 생성
   └─ preparator.prepare(mimeMessage)        ← 사용자 콜백이 내용 채움
   │
   ▼
send(MimeMessage[])                          ← 채워진 메시지들 배치 발송
   │
   예외 변환:
   MessagingException ─▶ MailParseException
   기타 Exception     ─▶ MailPreparationException
```

```java
default void send(MimeMessagePreparator... mimeMessagePreparators) throws MailException {
    try {
        List<MimeMessage> mimeMessages = new ArrayList<>(mimeMessagePreparators.length);
        for (MimeMessagePreparator preparator : mimeMessagePreparators) {
            MimeMessage mimeMessage = createMimeMessage();
            preparator.prepare(mimeMessage);
            mimeMessages.add(mimeMessage);
        }
        send(mimeMessages.toArray(new MimeMessage[0]));
    }
    catch (MailException ex) { throw ex; }
    catch (MessagingException ex) { throw new MailParseException(ex); }
    catch (Exception ex) { throw new MailPreparationException(ex); }
}
```

콜백 안에서 MIME 메시지를 직접 만지는 대신 보통 `MimeMessageHelper`로 감싸 작성한다. `helper.setTo(...)`, `setText(html, true)`, `addInline(...)`, `addAttachment(...)` 같은 메서드로 첨부·HTML·인라인 이미지를 다루고, 인코딩을 메시지 전체에 일괄 적용한다. 멀티파트 호환성(Outlook/Notes/Mac Mail 차이)을 위해 `MULTIPART_MODE_*` 상수로 멀티파트 구조를 고를 수 있다.

## 동작 흐름 2 — 실제 발송: 트랜스포트 재사용과 부분 실패 수집

`JavaMailSenderImpl.doSend`는 배치의 모든 메시지를 **하나의 트랜스포트 연결을 재사용**해 보낸다. 연결이 끊기면 재연결하고, 개별 메시지 실패는 즉시 중단하지 않고 모아 두었다가 마지막에 `MailSendException`으로 던진다.

```
doSend(mimeMessages[], originalMessages[])
   transport = null
   failedMessages = {}
   │
   for i in messages:
   │   ┌ transport 연결 없음/끊김?
   │   │    └─▶ connectTransport()
   │   │           AuthenticationFailedException ─▶ MailAuthenticationException (즉시 중단)
   │   │           기타 연결 실패 ─▶ 남은 메시지 전부 failed 처리 후
   │   │                            MailSendException 던짐
   │   │
   │   ├ sentDate 없으면 현재 시각 설정
   │   ├ messageId 보존 → saveChanges() → 보존한 messageId 재설정
   │   └ transport.sendMessage(msg, recipients)
   │        실패 시 failedMessages.put(original, ex)  ← 모아두고 계속 진행
   │
   finally: transport.close()
   │
   ▼
failedMessages 비어있지 않으면 ─▶ MailSendException(failedMessages)
```

연결 획득은 `connectTransport`가 담당한다. 빈 문자열 username(플레이스홀더에서 흔히 발생)은 `null`로 정규화하고, `getTransport(session)`이 설정된 프로토콜(기본 `smtp`)로 트랜스포트를 연다.

```java
protected Transport connectTransport() throws MessagingException {
    String username = getUsername();
    String password = getPassword();
    if ("".equals(username)) {  // probably from a placeholder
        username = null;
        if ("".equals(password)) { password = null; }
    }
    Transport transport = getTransport(getSession());
    transport.connect(getHost(), getPort(), username, password);
    return transport;
}
```

`MailSendException`은 단순 메시지가 아니라 **어떤 메시지가 왜 실패했는지의 맵**을 담는다. 배치 발송에서 일부만 실패한 상황을 호출자가 정밀하게 다룰 수 있게 하는 설계다.

## 동작 흐름 3 — SimpleMailMessage도 결국 MIME으로

`JavaMailSenderImpl`은 `JavaMailSender`이면서 동시에 평범한 `MailSender`로도 쓸 수 있다. `send(SimpleMailMessage...)`가 호출되면, 각 단순 메시지를 `MimeMailMessage`로 복사한 뒤 같은 `doSend` 경로로 흘려보낸다.

```java
@Override
public void send(SimpleMailMessage... simpleMessages) throws MailException {
    List<MimeMessage> mimeMessages = new ArrayList<>(simpleMessages.length);
    for (SimpleMailMessage simpleMessage : simpleMessages) {
        MimeMailMessage message = new MimeMailMessage(createMimeMessage());
        simpleMessage.copyTo(message);
        mimeMessages.add(message.getMimeMessage());
    }
    doSend(mimeMessages.toArray(new MimeMessage[0]), simpleMessages);
}
```

`createMimeMessage()`가 반환하는 것은 평범한 `MimeMessage`가 아니라 `SmartMimeMessage`다. 이 객체는 sender에 설정된 **기본 인코딩과 기본 `FileTypeMap`을 품고** 있어서, 이후 `MimeMessageHelper`가 명시적 설정이 없을 때 이 기본값을 자동 감지해 사용한다.

## 핵심 메서드 / 타입 정리

- `JavaMailSender.send(MimeMessagePreparator...)` — 권장 사용 진입점. 생성·준비·발송·예외변환을 캡슐화.
- `JavaMailSenderImpl.doSend(...)` — 트랜스포트 재사용 + 부분 실패 수집의 본체.
- `JavaMailSenderImpl.getSession()` — `Session`을 지연 생성(또는 JNDI 주입)하여 클라이언트가 세션을 만질 일이 없게 한다.
- `MimeMessageHelper` — 첨부/HTML/인라인/인코딩을 다루는 MIME 작성 헬퍼. 고급 설정은 내부 `MimeMessage`에 직접 적용 가능.
- `ConfigurableMimeFileTypeMap` — 파일 확장자 → MIME 타입 매핑. Spring jar의 `mime.types`로 확장된 매핑을 제공해 첨부 콘텐츠 타입을 정확히 잡는다.
- `testConnection()` — 실제 발송 없이 설정된 서버에 연결만 시도해 구성을 검증한다.

## 설계 포인트 / 확장점

- **2단계 추상화**: 단순 발송이면 `MailSender`(라이브러리 독립, 테스트 쉬움), 리치 메일이면 `JavaMailSender`. 둘은 상속 관계라 점진적 확장이 자연스럽다.
- **콜백 + 예외 변환**: `MimeMessagePreparator`는 "메시지를 채우는 로직"만 사용자에게 맡기고, 생성·발송·자원 관리·예외 변환은 프레임워크가 가져간다. 전형적인 템플릿/콜백 패턴이다.
- **언체크 예외 계층**: 모든 메일 실패는 `MailException`(unchecked) 하위로 통일된다. 인증 실패/파싱 실패/발송 실패를 타입으로 구분하되, 호출자가 강제로 catch하지 않아도 되게 했다.
- **부분 실패의 가시성**: `MailSendException`이 실패 메시지 맵을 보유해, 배치 중 일부 실패를 정밀 처리할 수 있다.
- **세션 추상화**: `Session` 관리(로컬 프로퍼티 구성 또는 JNDI 주입)를 전적으로 sender가 가져가, 클라이언트와 테스트의 부담을 없앤다.

## 정리

`org.springframework.mail`은 메일 발송을 `MailSender`(단순)와 `JavaMailSender`(MIME)의 2단계로 추상화한다. `JavaMailSenderImpl`은 세션·트랜스포트 자원을 숨기고, 배치 발송에서 연결을 재사용하며 부분 실패를 맵으로 수집해 `MailSendException`으로 노출한다. 사용자는 `MimeMessagePreparator`/`MimeMessageHelper`로 메시지 내용만 작성하면 되고, 나머지 인프라와 예외 변환은 프레임워크가 책임진다.
