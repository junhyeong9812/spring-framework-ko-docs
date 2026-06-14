# 05 — FreeMarker 템플릿 구성

## 무엇을 / 왜

FreeMarker로 템플릿을 렌더링하려면 먼저 `freemarker.template.Configuration` 객체를 만들어야 한다. 여기에는 설정(인코딩, FreeMarker settings), 공유 변수, 그리고 **템플릿을 어디서 읽을지**를 결정하는 `TemplateLoader`가 들어간다. 문제는 FreeMarker의 기본 `TemplateLoader`들이 Spring의 리소스 추상화(`classpath:`, `ServletContext`, jar 내부 등)를 모른다는 점이다.

`org.springframework.ui.freemarker` 패키지는 이 `Configuration` 조립을 Spring 방식으로 캡슐화한다.

- `FreeMarkerConfigurationFactory` — 설정·변수·템플릿 로더를 모아 `Configuration`을 만드는 조립기.
- `FreeMarkerConfigurationFactoryBean` — 그 조립기를 `FactoryBean`으로 노출해 빈으로 주입 가능하게 함.
- `SpringTemplateLoader` — Spring `ResourceLoader` 위에서 동작하는 FreeMarker `TemplateLoader` 어댑터.
- `FreeMarkerTemplateUtils` — 템플릿을 문자열로 렌더링하는 정적 유틸(예: 메일 본문 생성).

이 패키지는 Spring MVC의 FreeMarker 뷰(`spring-webmvc`의 `FreeMarkerConfigurer`)가 의존하는 토대이기도 하다.

## 핵심 타입

```
FreeMarkerConfigurationFactory          ← 조립 로직(설정/변수/로더)
   ▲ extends
FreeMarkerConfigurationFactoryBean      ← FactoryBean<Configuration>, InitializingBean
                                           (웹 무관 컨텍스트에서 Configuration 빈 제공)

TemplateLoader (FreeMarker SPI)
   ├── FileTemplateLoader        (파일시스템, 변경 핫 감지 가능)  ← FreeMarker 기본
   └── SpringTemplateLoader      (Spring ResourceLoader 기반)    ← 이 패키지가 제공
         findTemplateSource / getReader / getLastModified

FreeMarkerTemplateUtils.processTemplateIntoString(template, model)  ← 렌더링 유틸
```

## 동작 흐름 1 — Configuration 조립

`createConfiguration()`이 조립의 본체다. 빈 `Configuration`을 만들고, 설정 파일/로컬 프로퍼티를 병합해 적용하고, 공유 변수와 인코딩을 세팅한 뒤, **여러 출처의 `TemplateLoader`를 순서대로 합쳐** 등록한다.

```
createConfiguration()
   │
   ├─ config = newConfiguration()                        새 Configuration
   │
   ├─ props 병합:
   │     configLocation(있으면) + freemarkerSettings
   │     비어있지 않으면 config.setSettings(props)        ← FreeMarker가 아는 키만 허용
   │
   ├─ freemarkerVariables → config.setAllSharedVariables(SimpleHash)
   ├─ defaultEncoding → config.setDefaultEncoding(...)
   │
   ├─ TemplateLoader 목록 구성(순서가 곧 우선순위):
   │     [templateLoaders] + [preTemplateLoaders]
   │       + (templateLoaderPaths 각각 → getTemplateLoaderForPath(path))
   │     postProcessTemplateLoaders(...)
   │       + [postTemplateLoaders]
   │
   ├─ loader = getAggregateTemplateLoader(목록)           여러 개면 MultiTemplateLoader로 묶음
   │     config.setTemplateLoader(loader)
   │
   ├─ postProcessConfiguration(config)                    서브클래스 훅
   ▼
   return config
```

`config.setSettings`/`setAllSharedVariables`는 FreeMarker가 아는 키만 받아들이므로, 사용자가 넘긴 설정이 곧바로 FreeMarker 제약의 검증을 받는다. 여러 출처의 로더를 `pre` → 경로 기반 → `post` 순으로 합치는 구조라, 우선순위를 세밀하게 제어할 수 있다.

## 동작 흐름 2 — 경로를 TemplateLoader로 변환 (핵심 결정)

`getTemplateLoaderForPath`는 이 패키지에서 가장 흥미로운 결정 지점이다. 같은 경로라도 **파일시스템으로 풀리면 FreeMarker 네이티브 로더, 안 풀리면 Spring 로더**를 쓴다. 이 선택이 "템플릿 변경 핫 감지" 가능 여부를 좌우한다.

```
getTemplateLoaderForPath(path)
   │
   preferFileSystemAccess (기본 true)?
   │
   ├─ true:
   │    try {
   │        Resource r = resourceLoader.getResource(path)
   │        File f = r.getFile()        ← 파일시스템에 없으면 예외
   │        return new FileTemplateLoader(f)   ← 변경 핫 감지 O
   │    } catch (Exception) {
   │        return new SpringTemplateLoader(resourceLoader, path)  ← 폴백(스트림, 핫 감지 X)
   │    }
   │
   └─ false:
        return new SpringTemplateLoader(resourceLoader, path)      ← 항상 스트림 로딩
```

왜 이렇게 나누는가? `FileTemplateLoader`는 파일의 최종 수정 시각을 보고 템플릿 변경을 즉시 감지할 수 있다(개발 편의). 하지만 템플릿이 jar 안에 있거나 `File`로 풀 수 없는 위치면 이 방식이 불가능하다. 그럴 때 `SpringTemplateLoader`가 스트림 기반으로 안전하게 폴백한다. jar 안과 펼쳐진 클래스 디렉터리에 템플릿이 섞여 있어 일관성이 필요하면 `preferFileSystemAccess=false`로 항상 `SpringTemplateLoader`를 쓰도록 강제할 수 있다.

## 동작 흐름 3 — SpringTemplateLoader의 리소스 해석

`SpringTemplateLoader`는 FreeMarker의 `TemplateLoader` SPI를 Spring `ResourceLoader`로 구현한다. 생성 시 경로 끝에 `/`를 붙여 정규화하고, 템플릿 이름이 들어오면 `경로 + 이름`을 `ResourceLoader.getResource(...)`로 풀어 `Resource`를 얻는다.

```java
@Override
public @Nullable Object findTemplateSource(String name) throws IOException {
    Resource resource = this.resourceLoader.getResource(this.templateLoaderPath + name);
    return (resource.exists() ? resource : null);
}

@Override
public Reader getReader(Object templateSource, String encoding) throws IOException {
    Resource resource = (Resource) templateSource;
    return new InputStreamReader(resource.getInputStream(), encoding);
}
```

- `findTemplateSource` — 존재하는 리소스면 그 `Resource`를 토큰으로 반환, 없으면 `null`(FreeMarker가 "템플릿 없음"으로 처리).
- `getReader` — 리소스의 입력 스트림을 지정 인코딩으로 읽는 `Reader`로 변환.
- `getLastModified` — `Resource.lastModified()`로 변경 시각을 제공(실패 시 `-1`).

스트림 기반이라 `classpath:`, jar 내부 등 `File`로 풀 수 없는 위치의 템플릿도 문제없이 읽는다. 이것이 `FileTemplateLoader`의 폴백으로서 가치다.

## 동작 흐름 4 — 빈으로 노출하기

`FreeMarkerConfigurationFactoryBean`은 위 조립기를 `FactoryBean<Configuration>`으로 감싼다. `InitializingBean.afterPropertiesSet`에서 `createConfiguration()`을 호출해 `Configuration`을 한 번 만들어 두고, `getObject()`로 그 싱글턴을 노출한다. 또한 `ResourceLoaderAware`라서 컨텍스트에서 동작하면 `ResourceLoader`가 `ApplicationContext`로 교체되어, 컨텍스트의 모든 리소스 해석 능력을 그대로 물려받는다.

```
컨텍스트 기동
   │
   ▼ (ResourceLoaderAware) setResourceLoader(applicationContext)
   ▼ afterPropertiesSet()
createConfiguration() → Configuration 1개 생성·보관
   │
   ▼ 다른 빈이 주입받음
getObject() → 그 Configuration 반환 (싱글턴)
```

## 핵심 메서드 / 타입 정리

- `FreeMarkerConfigurationFactory.createConfiguration()` — 설정·변수·로더를 합쳐 `Configuration`을 만드는 본체.
- `getTemplateLoaderForPath(path)` — 파일시스템 vs Spring 로더를 가르는 결정 로직. 핫 감지 여부의 근원.
- `SpringTemplateLoader.findTemplateSource/getReader` — Spring 리소스를 FreeMarker 템플릿 소스로 변환하는 어댑터 메서드.
- `FreeMarkerConfigurationFactoryBean.getObject()` — 조립된 `Configuration`을 빈으로 노출.
- `FreeMarkerTemplateUtils.processTemplateIntoString(...)` — `Template` + 모델을 받아 결과 문자열을 돌려주는 유틸. 메일 본문 같은 "문자열 렌더링" 시나리오에 쓴다.

## 설계 포인트 / 확장점

- **어댑터 패턴**: `SpringTemplateLoader`는 FreeMarker `TemplateLoader` SPI를 Spring `ResourceLoader`로 구현한 어댑터다. 덕분에 FreeMarker가 Spring 리소스 규약(`classpath:` 등)을 그대로 이해하게 된다.
- **폴백 전략**: "네이티브(핫 감지) 우선, 불가하면 스트림 폴백"으로 개발 편의와 배포 견고성을 모두 챙긴다. `preferFileSystemAccess`로 동작을 명시 제어한다.
- **합성 가능한 로더 체인**: `pre`/경로/`post` 로더를 순서대로 합쳐 `MultiTemplateLoader`로 묶으므로, 우선순위 있는 다중 템플릿 출처를 자연스럽게 구성한다.
- **오버라이드 훅**: `newConfiguration()`(Configuration 생성), `postProcessTemplateLoaders()`, `postProcessConfiguration()` 등 `protected` 훅으로 서브클래스(예: 웹의 `FreeMarkerConfigurer`)가 동작을 확장한다.
- **컨텍스트 통합**: `ResourceLoaderAware`로 `ApplicationContext`의 리소스 해석 능력을 자동 상속한다.

## 정리

`ui.freemarker`는 FreeMarker `Configuration` 조립을 Spring 방식으로 캡슐화한다. `FreeMarkerConfigurationFactory`가 설정·변수·여러 템플릿 로더를 합쳐 `Configuration`을 만들고, 경로마다 파일시스템 네이티브 로더와 Spring 어댑터(`SpringTemplateLoader`) 중 적절한 쪽을 골라 핫 감지와 폭넓은 리소스 지원을 균형 있게 제공한다. `FreeMarkerConfigurationFactoryBean`이 이를 빈으로 노출하며, 이 토대 위에서 Spring MVC의 FreeMarker 뷰가 동작한다.
