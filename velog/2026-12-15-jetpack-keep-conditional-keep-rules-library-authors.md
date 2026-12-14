---
title: "라이브러리 작성자를 위한 Jetpack Keep: 어노테이션으로 만드는 조건부 keep 규칙, R8로 직접 확인하기"
tags: [android, r8, gradle, kotlin]
english_post: /blog/jetpack-keep-conditional-keep-rules-library-authors/
---

라이브러리가 리플렉션을 쓴다면 keep 규칙도 같이 배포해야 한다. 그러지 않으면 R8이 이름으로만 접근하는 코드를 지워 버리고, 사용자 앱의 릴리스 빌드가 깨진다. 대부분의 라이브러리는 `-keep class com.example.Foo { <init>(); }` 같은 규칙을 손으로 써서 해결한다. 이 규칙은 무조건적이다. 그 코드가 필요한 기능을 한 번도 호출하지 않는 앱이라도, 라이브러리에 의존하기만 하면 `Foo`가 살아남는다.

**Jetpack Keep**(`androidx.annotation.keep`)은 다르게 접근한다. 리플렉션을 하는 함수에 어노테이션을 달면, Gradle 플러그인이 이를 *조건부* 규칙으로 바꿔 준다. 호출하는 쪽을 R8이 남길 때만 대상도 남기라는 규칙이다. Android Developers Blog의 "Ship smarter keep rules"(2026년 11월 17일)는 라이브러리가 앱 수준 최적화를 막지 않게 하는 방법 중 하나로 이 라이브러리를 소개한다.

이 라이브러리는 아직 alpha이고, 문서도 주로 Android 모듈을 다룬다. 이 글은 Android SDK 없이 처음부터 끝까지 테스트할 수 있었던 경우, 즉 **순수 JVM 라이브러리**(Kotlin, `java-library`)를 다룬다. 실제 플러그인으로 빌드하고 실제 R8로 축소했다. 플러그인이 만드는 규칙, 네 가지 시나리오에서 R8이 그 규칙으로 하는 일, 그리고 문서에 나온 JVM 설정을 그대로 쓰면 배포(publishing)가 깨지는 배선 문제 하나를 살펴본다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| `androidx.annotation.keep:keep` 및 Gradle 플러그인 `androidx.annotation.keep` | 1.0.0-alpha01 (2026년 10월 12일 출시) |
| Android Gradle plugin (빌드 클래스패스에만 올림) | 9.5.3 |
| R8 | 9.5.29 (`com.android.tools:r8`, AGP 9.5.3의 `builder` jar에 번들된 버전) |
| Kotlin Gradle plugin | 2.5.0 |
| Gradle | 9.9.4 |
| JDK | OpenJDK 21.0.13 |

R8은 커맨드라인에서 `--classfile` 모드로 돌렸고, 결과물은 JVM에서 실행했다. APK를 빌드하지도, 기기에서 돌리지도, 어떤 모듈에도 AGP를 적용하지도 않았다. 문서에 따르면 Android 모듈은 아래에 나오는 추가 배선이 필요 없지만, 직접 테스트하지는 않았다.

## 배경: 무조건적인 규칙이 왜 손해인가

consumer keep 규칙은 AAR이나 JAR 안에 들어가 배포되고, 그 라이브러리에 의존하는 모든 앱에 R8이 적용한다. "Optimization for library authors" 가이드는 라이브러리가 "must not include broad keep rules"라고 말한다. 리플렉션보다 코드 생성(codegen)을 권하고, 리플렉션 대상만 콕 집어서 keep하라고도 한다. 11월 블로그 글도 같은 주장을 한다. R8은 받은 keep 규칙의 범위 안에서만 최적화할 수 있고, 그 규칙에는 모든 라이브러리의 consumer 규칙이 포함된다.

그런데 범위가 좁은 규칙도 비용이 있을 수 있다. 선택적 exporter들이 별도 아티팩트로 나뉘어 있고 클래스 이름으로 로드되는 텔레메트리 라이브러리를 생각해 보자. `-keep class com.example.telemetry.otlp.OtlpExporter { <init>(); }`는 범위가 좁은 규칙이다. 그래도 무조건적이다. OTLP 아티팩트를 포함했지만 텔레메트리는 전혀 쓰지 않는 앱에서도 exporter가 남는다.

ProGuard 문법에는 "~일 때만"을 표현하는 방법이 있다. `-if <조건> -keep <대상>`이다. Jetpack Keep은 어노테이션이 붙은 위치를 근거로 이 `-if` 규칙을 대신 써 준다.

## 동작 방식

어노테이션은 네 가지다.

- `@UsesReflectionToConstruct`: 코드가 리플렉션으로 생성자를 호출한다. KDoc에 따르면 `@UsesReflectionToAccessMethod(methodName = "<init>")`의 편의 버전이다.
- `@UsesReflectionToAccessMethod`, `@UsesReflectionToAccessField`: 리플렉션을 통한 메서드 호출과 필드 접근.
- `@UnconditionallyKeep`: JNI처럼 Kotlin이나 Java 코드 바깥에서 호출되는 코드용이다. 이름 그대로 무조건적인 규칙을 만든다.

`@UsesReflection*` 어노테이션은 대상을 `classConstant`(컴파일러가 검사하는 `KClass`)나 `className`(컴파일 클래스패스에 없는 클래스를 위한 문자열) 중 하나로 지정한다. 반복해서 달 수 있다. `parameterTypes = []`는 "인자 없는 오버로드만"이라는 뜻이다. `parameterTypes`를 생략하면 모든 오버로드가 남는다. 이 어노테이션들은 retention이 `BINARY`라서 플러그인이 읽을 수 있도록 클래스 파일에는 남지만, 런타임 리플렉션으로는 보이지 않는다.

빌드할 때 플러그인은 모듈의 컴파일된 클래스에서 어노테이션을 읽는다. Android 앱 모듈이면 생성한 규칙을 R8에 바로 넘긴다(`<variant>ExtractKeepRules`). Android 라이브러리면 AAR의 `proguard.txt` 뒤에 덧붙인다. JVM 라이브러리라면 규칙을 넣은 JAR 사본을 만드는 태스크를 등록할 수 있게 해 준다. 문서에 따르면 이 모든 것에 AGP 8.7 이상이 필요하다. 또 플러그인이 "relies on AGP classes that it doesn't bundle"하기 때문에, JVM 전용 모듈이라도 루트 빌드 파일에서 AGP 옆에 플러그인을 선언해야 한다.

## 예제 라이브러리

텔레메트리 라이브러리다. 선택적 exporter 목록을 차례로 시도해서, 클래스패스에서 처음 찾은 것을 쓴다.

```kotlin
package com.example.telemetry

import androidx.annotation.keep.UsesReflectionToConstruct

interface Exporter {
    fun export(event: String): String
}

object Telemetry {
    // Exporters ship in optional artifacts, so this module can't
    // reference them at compile time. Use the first one on the classpath.
    private val exporterClassNames = listOf(
        "com.example.telemetry.otlp.OtlpExporter",
        "com.example.telemetry.zipkin.ZipkinExporter",
    )

    @UsesReflectionToConstruct(
        className = "com.example.telemetry.otlp.OtlpExporter",
        parameterTypes = [],
    )
    @UsesReflectionToConstruct(
        className = "com.example.telemetry.zipkin.ZipkinExporter",
        parameterTypes = [],
    )
    fun loadExporter(): Exporter? =
        exporterClassNames.firstNotNullOfOrNull { name ->
            try {
                Class.forName(name).getDeclaredConstructor().newInstance() as Exporter
            } catch (e: ClassNotFoundException) {
                null
            }
        }
}
```

클래스 이름을 일부러 리스트에서 가져온다. 처음에는 `Class.forName("com.example.telemetry.otlp.OtlpExporter")`처럼 문자열 리터럴을 바로 넘겼다. 그랬더니 R8 9.5.29가 규칙 없이도 이 호출을 처리했다. exporter를 남기고 이름까지 바꿨는데 앱은 그대로 잘 돌았다. 반면 리스트를 도는 루프는 R8이 추적할 수 없고, 규칙이 확실히 필요한 종류의 리플렉션이다. 리터럴인 경우라도 keep 규칙 모범 사례 문서는 리플렉션으로 접근하는 모든 것에 규칙을 유지하라고 한다. "even if such items are retained by R8 without explicit keep rules"이라도 그렇다. 나중에 코드가 바뀌면 R8이 더 이상 그 항목을 남기지 않을 수 있기 때문이다.

## JVM 라이브러리 배선

루트 `build.gradle.kts`에서는 플러그인을 AGP 옆에 선언만 하고 적용하지 않는다.

```kotlin
plugins {
    id("com.android.application") version "9.5.3" apply false
    id("org.jetbrains.kotlin.jvm") version "2.5.0" apply false
    id("androidx.annotation.keep") version "1.0.0-alpha01" apply false
}
```

라이브러리 모듈은 문서의 "Configure JVM libraries" 절을 따르되, 표시한 한 군데를 바꿨다.

```kotlin
plugins {
    id("java-library")
    id("org.jetbrains.kotlin.jvm")
    id("androidx.annotation.keep")
}

val jarTask = tasks.named<Jar>("jar")

val keepRulesJarTask = annotationKeep.registerJavaArchiveTransform(
    taskName = "keepRulesJar",
    input = jarTask.flatMap { it.archiveFile },
    fileName = jarTask.flatMap { it.archiveFileName }.map { it.replace(".jar", "-keep-rules.jar") },
)

configurations.configureEach {
    if (name == "apiElements" || name == "runtimeElements") {
        outgoing.artifacts.clear() // not in the docs; see below
        outgoing.artifact(keepRulesJarTask.flatMap { it.outputJar })
    }
}

dependencies {
    implementation("androidx.annotation.keep:keep:1.0.0-alpha01")
}
```

`./gradlew :telemetry:keepRulesJar`를 실행하면 클래스는 그대로이고 `META-INF/com.android.tools/r8/proguard.txt`가 추가된 JAR이 나온다. 모양이 같은 `ZipkinExporter`용 규칙 두 줄은 생략했다.

```text
#################################################################
#   Rules generated from androidx.annotation.keep annotations   #
#################################################################
# context: Lcom/example/telemetry/Telemetry;loadExporter()Lcom/example/telemetry/Exporter;
-if class com.example.telemetry.Telemetry { com.example.telemetry.Exporter loadExporter(); } -keepclasseswithmembers,allowaccessmodification class ** extends com.example.telemetry.otlp.OtlpExporter { void <init>(); }
# context: Lcom/example/telemetry/Telemetry;loadExporter()Lcom/example/telemetry/Exporter;
-if class com.example.telemetry.Telemetry { com.example.telemetry.Exporter loadExporter(); } -keepclasseswithmembers,allowaccessmodification class com.example.telemetry.otlp.OtlpExporter { void <init>(); }
```

눈여겨볼 점이 세 가지 있다.

- **조건은 어노테이션이 붙은 메서드 자체다.** R8이 `Telemetry.loadExporter()`를 남기지 않으면 두 규칙 모두 발동하지 않는다.
- **하위 클래스도 포함된다.** 어노테이션 하나마다 `** extends OtlpExporter`용 규칙이 하나 더 생긴다. 규칙이 "the class that you specify and in its subclasses or interface implementations"에 적용된다는 문서의 경고와 일치한다.
- **인자 없는 생성자만 남는다.** `parameterTypes = []` 덕분이다. 여기서 `allowaccessmodification`은 이 규칙들에 붙은 수식어다. 라이브러리 가이드가 배포하지 말라고 하는 전역 옵션 `-allowaccessmodification`과는 다르다.

규칙은 R8 전용 디렉터리(`META-INF/com.android.tools/r8/`)에만 들어가고, 레거시 위치인 `META-INF/proguard/`에는 들어가지 않는다. 라이브러리 가이드에 따르면 AGP는 이 전용 디렉터리가 있으면 그쪽을 읽는다. 아직 ProGuard를 쓰는 소비자는 이 규칙을 보지 못할 것이다. 그 경우는 테스트하지 않았다.

### 문서 스니펫 그대로 쓰면 생기는 배포 문제

문서의 스니펫은 `outgoing.artifact(...)`를 호출하기만 하고 원래 JAR을 빼지 않는다. 그래서 variant에 아티팩트가 **두 개** 남는다. 두 군데에서 이 문제를 확인했다.

- 이 라이브러리를 쓰는 프로젝트의 `runtimeClasspath`에 `telemetry.jar`와 `telemetry-keep-rules.jar`가 둘 다 잡혔다. 둘 다 R8에 넘기자 `Type com.example.telemetry.Exporter is defined multiple times`로 실패했다.
- `maven-publish`가 배포를 거부했다: `Invalid publication 'lib': multiple artifacts with the identical extension and classifier ('jar', 'null').`

변환된 JAR을 등록하기 전에 `outgoing.artifacts.clear()`를 넣으니 둘 다 해결됐다. 소비자는 `telemetry-1.0.0-keep-rules.jar` 하나만 받았고, 배포된 `telemetry-1.0.0.jar`에도 규칙 파일이 들어 있었다. 공식 샘플 프로젝트의 README도 추가만 하는 같은 패턴을 쓰니, 해석된 클래스패스와 배포된 아티팩트를 꼭 확인하자. 이건 내 우회책이지 공식 권장 사항이 아니다. 다음 alpha에서 API가 바뀔 수도 있다.

## R8은 이 규칙으로 무엇을 하나

`main` 함수 하나짜리 아주 작은 소비자 "앱"을 세 개 만들었다. `app-a`는 `Telemetry.loadExporter()`를 호출한다. `app-b`는 라이브러리에 의존하지만 호출하지 않는다. `app-c`는 다음 절에 나오는 `ExporterFactory`를 호출한다. 각 앱을 라이브러리 JAR, `telemetry-otlp.jar`와 함께 R8로 축소했다.

```bash
java -cp r8-9.5.29.jar com.android.tools.r8.R8 --release --classfile \
  --lib "$JAVA_HOME" \
  --classpath kotlin-stdlib-2.5.0.jar --classpath annotations-13.0.jar \
  --classpath keep-jvm-1.0.0-alpha01.jar \
  --pg-conf main.pro \
  --output out.jar \
  app-a.jar telemetry-1.0.0-keep-rules.jar telemetry-otlp.jar

java -cp out.jar:kotlin-stdlib-2.5.0.jar com.example.app.MainKt
```

`main.pro`는 `com.example.app.MainKt.main`만 keep한다. 생성된 규칙은 `--pg-conf`로 넘기지 않았다. R8이 입력 JAR의 `META-INF/com.android.tools/r8/` 디렉터리에서 알아서 읽었기 때문이다. R8이 출력한 "rule does not match anything" 메시지도 JAR 안의 그 경로를 가리켰다.

| 시나리오 | 결과물에 `OtlpExporter`가 있나? | 프로그램 출력 |
|---|---|---|
| `app-a`, 규칙 **없는** 라이브러리 JAR | 없음 | `no exporter` |
| `app-a`, 생성된 규칙이 **있는** 라이브러리 JAR | 있음 | `otlp:app_start` |
| `app-b`(텔레메트리를 호출하지 않음), 생성된 규칙 | 없음 | `telemetry not used` |
| `app-b`, 규칙 없는 JAR + 손으로 쓴 `-keep class ...OtlpExporter { <init>(); }` | 있음 | `telemetry not used` |

첫 줄이 바로 규칙이 막으려는 버그인데, 조용히 일어난다. 라이브러리가 `ClassNotFoundException`을 잡기 때문에, 축소된 앱은 텔레메트리 없이 그냥 돌아간다. 크래시도 없고, 알려 주는 것도 없다.

셋째와 넷째 줄이 조건부 규칙의 핵심이다. 생성된 규칙을 쓰면 R8은 exporter를 로드하지 않는 앱에서 exporter를 지웠다. 손으로 쓴 무조건적 규칙을 쓰면 그대로 남았다. 이 장난감 예제에서는 클래스 하나지만, 실제 라이브러리라면 선택적 통합 기능 전체와 그것이 참조하는 모든 코드일 수 있다.

둘째 줄에서도 R8은 라이브러리 자체 클래스의 이름을 바꿨다(결과물에 `a/a`, `a/b` 같은 클래스가 있었다). 하지만 `OtlpExporter`는 규칙이 난독화를 허용하지 않기 때문에 이름을 유지했다. `Class.forName`에는 원래 이름이 필요하니 맞는 동작이다.

## 클래스 대신 인터페이스를 대상으로

클래스 이름이 런타임에 앱 설정에서 온다면 클래스를 지정할 수 없다. 상위 타입만 지정할 수 있다.

```kotlin
package com.example.telemetry

import androidx.annotation.keep.UsesReflectionToConstruct

object ExporterFactory {
    // The class name comes from app configuration at runtime.
    @UsesReflectionToConstruct(classConstant = Exporter::class, parameterTypes = [])
    fun create(className: String): Exporter =
        Class.forName(className).getDeclaredConstructor().newInstance() as Exporter
}
```

플러그인이 생성한 규칙은 다음과 같다.

```text
-if class com.example.telemetry.ExporterFactory { com.example.telemetry.Exporter create(java.lang.String); } -keepclasseswithmembers,allowaccessmodification class ** extends com.example.telemetry.Exporter { void <init>(); }
```

`app-c`가 `ExporterFactory.create("com.example.telemetry.otlp.OtlpExporter")`를 호출하자, 축소된 앱은 `otlp:app_start`를 출력했다. 규칙 없는 JAR로는 `java.lang.ClassNotFoundException: com.example.telemetry.otlp.OtlpExporter`로 크래시가 났다. 대가는 범위다. 이 규칙은 `create`에 도달할 수 있는 한, 앱에 있는 *모든* `Exporter` 구현체의 인자 없는 생성자를 남긴다. 문서가 가능한 한 가장 구체적인 클래스를 대상으로 하라고 하는 이유다.

## 트레이드오프와 한계

- **Alpha다.** 문서는 새 버전이 이전보다 적은 코드를 keep하는 규칙을 생성할 수도 있다고 경고한다. 빌드는 여전히 성공하지만 릴리스 빌드에서 `ClassNotFoundException`이 날 수 있다. 업그레이드할 때마다 생성된 규칙을 비교하자.
- **어노테이션 기반 리플렉션은 아직 지원하지 않는다.** 클래스나 멤버를 *어노테이션으로* 찾는 리플렉션은 감지하지 못하고, 문서는 이 경우 계속 규칙을 직접 쓰라고 한다.
- **조건은 호출 그래프만큼만 정확하다.** 규칙은 어노테이션이 붙은 메서드를 조건으로 삼는다. 모두가 호출하는 공개 진입점(예를 들어 `init()`)이 리플렉션을 한다면, 그걸 호출하는 모든 앱에서 규칙이 발동한다. 리플렉션은 최대한 좁은 함수 안에 두자.
- **JVM 라이브러리는 배선을 직접 해야 한다.** 그리고 위에서 봤듯이 문서대로 배선하면 variant에 JAR이 두 개 남을 수 있다.
- **Lint는 여기서 검증하지 못했다.** 문서는 `ReflectionWithoutKeepAnnotations`와 `MissingKeepAnnotationPlugin` lint 검사와 자동 수정을 설명한다. 1.0.0-alpha01에서 lint 검사는 `keep-jvm`이 아니라 Android 아티팩트(`keep-android` AAR) 안의 `lint.jar`로 배포된다. `com.android.lint` 플러그인을 적용한 JVM 모듈에 그 `lint.jar`를 직접 추가해 봤다. Lint는 두 검사가 로드됐다고 표시했지만, 어노테이션 없는 `Class.forName(...).getDeclaredConstructor().newInstance()`에 대해 아무것도 보고하지 않았다. 이게 JVM 모듈의 한계인지 내 설정 실수인지는 모르겠다. 직접 확인하기 전까지는 JVM 모듈에서 lint에 기대지 말자.
- **코드 생성을 대체하지 않는다.** 라이브러리 가이드는 여전히 리플렉션보다 코드 생성을 선호한다. Jetpack Keep은 피할 수 없는 리플렉션의 비용을 줄여 줄 뿐, 공짜로 만들어 주지는 않는다.

## 정리

- Jetpack Keep은 `@UsesReflection*` 어노테이션을, 어노테이션이 붙은 메서드를 조건으로 하는 `-if ... -keep...` 규칙으로 바꾼다. R8 9.5.29로 돌려 보니 호출하는 쪽에 도달할 수 있으면 대상이 남았고, 아니면 지워졌다. 같은 내용을 손으로 쓴 `-keep` 규칙은 두 경우 모두 대상을 남겼다.
- 생성된 규칙은 하위 클래스까지 포함하고, `parameterTypes = []`면 인자 없는 생성자만 남긴다. 가능한 한 가장 구체적인 클래스를 대상으로 하자.
- R8은 상수 문자열을 쓰는 리플렉션 일부를 스스로 추적할 수 있다. 그래서 단순화한 테스트는 규칙 없이도 통과할 수 있다. 실제 리플렉션 패턴으로 테스트하고, 어쨌든 어노테이션은 달자.
- JVM 라이브러리라면 소비자가 JAR을 정확히 하나만 받는지, 배포가 되는지 확인하자. 내 빌드에서는 `outgoing.artifacts.clear()`가 필요했다.
- 배포하는 아티팩트 안의 `META-INF/com.android.tools/r8/proguard.txt`를 열어 보고, 축소된 테스트 앱을 CI에서 돌리자. 라이브러리가 alpha인 동안에는 더욱 그렇다.

## References

- Android Developers Blog, "Ship smarter keep rules: How library providers can unblock app-level DEX code optimization" (November 17, 2026): https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization
- Android Developers, Generate keep rules from annotations (Jetpack Keep): https://developer.android.com/topic/performance/app-optimization/jetpack-keep-annotations
- Jetpack Keep release notes (1.0.0-alpha01, October 12, 2026): https://developer.android.com/jetpack/androidx/releases/annotation-keep
- Android Developers, Optimization for library authors: https://developer.android.com/topic/performance/app-optimization/library-optimization
- Android Developers, Keep rule best practices: https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices
- Jetpack Keep sample (README): https://github.com/android/performance-samples/tree/main/KeepAnnotationsSample
- Google Maven, `androidx.annotation.keep` group index: https://dl.google.com/android/maven2/androidx/annotation/keep/group-index.xml
- Google Maven, R8 9.5.29: https://dl.google.com/android/maven2/com/android/tools/r8/9.5.29/r8-9.5.29.jar
