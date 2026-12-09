---
title: "JNIgen이 stable이 됐다: Flutter 3.50에서 Dart로 Android API 직접 호출하기"
tags: [flutter, jnigen, native-interop, android]
english_post: /blog/flutter-jnigen-call-android-apis-from-dart/
---

Flutter 앱을 만들다 보면 결국 호스트 플랫폼에만 있는 기능이 필요해집니다. 시스템 서비스일 수도 있고, Jetpack 라이브러리나 AAR로만 배포되는 외부 SDK일 수도 있습니다. 지금까지는 **platform channel**이 정석이었습니다. Kotlin에 `MethodChannel` 핸들러를 만들고, Dart에서 메시지를 보낸 뒤 응답을 기다리는 방식입니다.

Flutter 3.50(2026년 11월 11일)에서 Flutter 팀은 **direct native interop**을 stable로 선언했습니다. Android에서는 **JNIgen**이 그 주인공입니다. JNIgen은 Java·Kotlin 클래스를 읽어서 JNI로 그 클래스를 호출하는 Dart 바인딩을 생성합니다. 호출은 현재 스레드에서 동기로 실행되고, 중간에 메시지 직렬화가 없습니다. 같은 시점에 Objective-C용 FFIgen도 stable이 됐고, Pigeon에는 두 생성기를 내부에서 쓰는 *preview* 모드가 추가됐습니다.

이 글은 Android 쪽에 집중합니다. 대부분 플러그인을 Android부터 만들기 때문입니다. JNIgen이 무엇을 생성하는지 보고, 공식 Toast 데모를 따라가 보고, Kotlin `suspend` 함수를 호출해 본 뒤, 실수하기 쉬운 부분인 참조 수명, 스레드, 타입 검사, 릴리스 빌드를 정리합니다.

## 배경: platform channel의 불편함

Flutter의 발표 글이 문제를 잘 요약합니다. platform channel 호출은 인자를 바이너리 버퍼로 직렬화해 플랫폼 쪽으로 보내고, 거기서 역직렬화해 네이티브 코드를 실행한 다음, 결과를 같은 과정을 거꾸로 거쳐 돌려보냅니다. 그래서 세 가지 비용이 생깁니다.

- **보일러플레이트.** 양쪽에 문자열 기반 핸들러를 유지해야 하고, 둘을 계속 맞춰야 합니다.
- **지연과 복사.** 즉시 끝나야 할 호출도 매번 직렬화된 비동기 왕복을 거칩니다.
- **모든 게 async.** 채널은 항상 비동기라서 단순한 getter 하나도 `Future`가 됩니다.

[Pigeon](https://pub.dev/packages/pigeon)은 하나의 Dart 스키마에서 타입 안전한 코드를 생성해서 첫 번째 문제를 해결했습니다. 하지만 지금까지는 그 아래에서 여전히 platform channel 코드를 만들었습니다.

Flutter 문서는 이제 interop을 두 가지 접근으로 설명합니다.

- **Bottom-up (FFIgen, JNIgen):** 이미 있는 네이티브 API에서 출발해 그 모양 그대로 Dart 바인딩을 생성합니다. JNIgen은 Java·Kotlin 클래스, JAR·AAR 파일, Android SDK 패키지를 읽어서 문서 표현으로 "Android 모양의 Dart API"를 만듭니다.
- **Top-down (Pigeon):** 플랫폼 중립적인 Dart 스키마에서 출발해 플랫폼마다 맞는 코드를 생성합니다.

문서는 bottom-up 방식의 대가도 분명히 적어 둡니다. 바인딩이 네이티브 코드를 직접 호출하기 때문에 네이티브 메모리 수명과 스레드 관리는 *개발자*의 몫입니다.

## 이 글에서 쓰는 버전

| 구성 요소 | 버전 | 출처 |
|---|---|---|
| Flutter stable | 3.50.2 (Dart 3.14.2), 2026-12-05 출시 | Flutter releases JSON |
| `jnigen` (dev dependency) | pub.dev 기준 1.1.1 (1.0.0은 2026-09-03 게시) | pub.dev |
| `jni` (런타임) | 1.2.1 | pub.dev |
| `jni_flutter` | 1.1.0 | pub.dev |
| `pigeon` (interop preview) | 30.0.4 | pub.dev |

JNIgen을 쓰려면 JDK도 있어야 합니다. README에 따르면 공식 지원 범위는 Java 17~21입니다. 기본적으로 Flutter에 설정된 JDK를 쓰는데, 보통 Android Studio에 번들된 JDK입니다. `package:jni`를 빌드하려면 CMake와 C 툴체인도 필요합니다.

## 동작 원리

JNIgen README는 파이프라인을 한 문단으로 설명합니다. JNIgen은 컴파일된 JAR나 Java 소스를 스캔해 API 명세를 만들고, 그 명세로 Dart 바인딩을 생성합니다. Dart 바인딩은 C 바인딩을 호출하고, C 바인딩이 JNI를 통해 Java 메서드를 호출합니다. 공통 런타임은 `package:jni`에 들어 있습니다.

Android에서는 Flutter 앱이 이미 앱의 JVM 프로세스 안에서 돌기 때문에 따로 띄울 것이 없습니다. (데스크톱에서는 `Jni.spawn`으로 JVM을 직접 띄웁니다.) 그래서 생성된 호출은 호출한 스레드에서 JNI로 들어가는 평범한 FFI 호출입니다. 메시지 큐도, 코덱도 없습니다.

생성되는 Dart 타입은 `JObject` 위의 **extension type**입니다. 아래는 공식 데모에서 `android.widget.Toast`에 대해 실제로 생성된 코드의 앞부분입니다.

```dart
/// from: `android.widget.Toast`
extension type Toast._(jni$_.JObject _$this) implements jni$_.JObject {
  static final _class = jni$_.JClass.forName(r'android/widget/Toast');

  /// The type which includes information such as the signature of this class.
  static const jni$_.JType<Toast> type = $Toast$Type$();

  /// from: `static public final int LENGTH_LONG`
  static const LENGTH_LONG = 1;
  // ...
}
```

호출할 때 알아 둘 점이 두 가지 있습니다.

- **오버로드에는 접미사가 붙습니다.** Java의 `makeText`에는 오버로드가 두 개 있습니다(리소스 id를 받는 것과 `CharSequence`를 받는 것). Dart에는 오버로딩이 없어서 JNIgen은 `makeText`와 `makeText$1`을 만듭니다. 각 메서드 위의 doc 주석에 어떤 Java 시그니처에 대응하는지 적혀 있습니다.
- **nullability가 드러납니다.** `makeText$1`은 `static Toast? makeText$1(Context? context, CharSequence? charSequence, int i)`로 생성되므로, Java 시그니처가 허용하는 만큼 null을 직접 다뤄야 합니다.

## 따라 하기: Dart에서 Android Toast 띄우기

flutter/demos 저장소의 공식 [`android_toast_demo`](https://github.com/flutter/demos/tree/main/native_interop_demos/android_toast_demo)는 플러그인도, Kotlin 코드도 없이 Dart에서 Toast를 띄웁니다. 의존성은 다음과 같습니다.

```yaml
dependencies:
  flutter:
    sdk: flutter
  jni: ^1.2.1
  jni_flutter: ^1.1.0

dev_dependencies:
  jnigen: ^1.1.0
```

`package:jni_flutter`는 `package:jni`에서 갈라져 나온 작은 패키지로, `androidApplicationContext`나 `androidActivity(engineId)` 같은 Flutter 전용 헬퍼를 담고 있습니다.

### 1. 생성기 스크립트

JNIgen 1.0부터 설정은 Dart API로 작성합니다. `Input`과 `Output` 객체를 받는 `JniGenerator`입니다. (기존 YAML 형식은 1.0.1 changelog에서 deprecated됐고 이후 릴리스에서 제거될 예정입니다.) 데모의 `tool/jnigen.dart`는 다음과 같습니다.

```dart
import 'dart:io';

import 'package:jnigen/jnigen.dart';

Future<void> main(List<String> args) async {
  final packageRoot = Platform.script.resolve('../');
  Directory.current = packageRoot.toFilePath();
  await JniGenerator(
    output: Output(
      dart: DartOutput(
        path: packageRoot.resolve('lib/gen/'),
        structure: OutputStructure.packageStructure,
      ),
    ),
    input: Input(
      androidSdk: AndroidSdk(addGradleDeps: true),
      classes: [
        'android.widget.Toast', // provided by Android OS
      ],
    ),
  ).generate();
}
```

`AndroidSdk(addGradleDeps: true)`는 Gradle stub을 실행해서 Android 프로젝트의 컴파일 classpath를 모읍니다. 여기에 `android.jar`가 포함되므로 JNIgen이 `android.widget.Toast`를 찾을 수 있습니다. `dart run tool/jnigen.dart`로 실행하고, 설정이나 Java/Kotlin 소스가 바뀔 때마다 다시 실행합니다. 그 전에 `flutter pub get`을 한 번은 실행해 두어야 합니다.

### 2. 바인딩 호출하기

데모의 호출 코드를 그대로 옮겼습니다.

```dart
import 'package:android_toast_demo/gen/android/content/Context.dart';
import 'package:android_toast_demo/gen/android/widget/_package.dart';
import 'package:android_toast_demo/gen/java/lang/CharSequence.dart';
import 'package:jni/jni.dart';
import 'package:jni_flutter/jni_flutter.dart';

void showToast() {
  using((arena) {
    final context = androidApplicationContext
        .as(Context.type, releaseOriginal: true)
      ..releasedBy(arena);
    final message = 'The time is now ${DateTime.now()}'
        .toJString()
        .as(CharSequence.type, releaseOriginal: true)
      ..releasedBy(arena);

    Toast.makeText$1(context, message, Toast.LENGTH_LONG)
      ?..releasedBy(arena)
      ..show();
  });
}
```

거의 모든 줄이 예전에는 platform channel이 감춰 주던 일을 하고 있습니다.

- `androidApplicationContext`는 그냥 `JObject`를 돌려줍니다. `.as(Context.type)`은 이를 생성된 `Context` 타입으로 캐스트하면서 JNI 런타임 검사를 합니다.
- `'...'.toJString()`은 Java `String`을 만듭니다. `makeText$1`의 파라미터 타입이 `CharSequence`라서 그 타입으로 캐스트합니다.
- `releaseOriginal: true`는 캐스트 전의 원래 참조를 해제합니다. 더는 필요 없기 때문입니다.
- `using((arena) { ... })`와 `..releasedBy(arena)`를 함께 쓰면 블록이 끝날 때 Java 참조가 모두 해제됩니다. `package:jni`가 `package:ffi`의 `using`과 `Arena`를 re-export하므로 `package:ffi`를 따로 import할 필요는 없습니다.

그리고 동기 호출입니다. `showToast()`의 반환 타입은 `Future<void>`가 아니라 `void`입니다.

## 내가 짠 Kotlin 코드와 `suspend` 함수

Android SDK 클래스만 바인딩할 수 있는 것은 아닙니다. JNIgen의 `kotlin_plugin` 예제는 다음 클래스의 바인딩을 생성합니다.

```kotlin
import androidx.annotation.Keep
import kotlinx.coroutines.*

@Keep
class Example {
  public suspend fun thinkBeforeAnswering(): String {
    delay(1000L)
    return "42"
  }
}
```

이 예제의 생성기 스크립트는 `classes: ['Example']`을 넘기고, `SummarizerBackend.asm` 백엔드(소스가 아니라 classpath의 컴파일된 클래스로 API 명세를 만드는 방식)를 쓰고, `AndroidSdk(addGradleDeps: true, androidExample: packageRoot.resolve('example/'))`를 설정합니다. 생성된 바인딩에서 `suspend` 함수는 Dart `Future`가 됩니다.

```dart
/// from: `public suspend fun thinkBeforeAnswering(): kotlin.String`
/// The returned object must be released after use, by calling the [release] method.
core$_.Future<jni$_.JString> thinkBeforeAnswering() async { /* generated */ }
```

호출은 이렇게 합니다. 예제 앱이 `setState`와 `FutureBuilder` 안에서 하는 일을 간단히 옮긴 코드입니다.

```dart
final example = Example();
final answer = await example.thinkBeforeAnswering();
print(answer.toDartString(releaseOriginal: true)); // 42
example.release();
```

`@Keep` 어노테이션에 주목하세요. JNI는 클래스와 메서드를 **런타임에 이름으로** 찾습니다. 그래서 릴리스 빌드에서 R8이 이것들을 지우거나 이름을 바꾸면 `ClassNotFoundException`이나 `NoSuchMethodError`가 납니다. README는 직접 작성한 코드에는 `androidx.annotation.Keep`을, 외부 라이브러리에는 ProGuard rules 파일을 쓰라고 권합니다. debug에서는 되는데 release에서 깨진다면 이것부터 확인하세요.

## 조심할 부분

### 1. 글로벌 참조는 한정된 자원이다

Dart로 넘어오는 모든 Java 객체는 JNI **global** reference를 하나씩 잡습니다. 그래야 `JObject`를 isolate 사이에서 옮기거나 async 코드에서 쓸 수 있습니다. jnigen의 lifecycle 가이드는 global reference 한도를 약 50,000개라고 하고, Flutter 문서는 이를 hard limit이라고 부릅니다.

래퍼 객체가 Dart GC에 수거되면 native finalizer가 참조를 해제하고, 가이드는 일반 앱 코드라면 보통 이것으로 충분하다고 설명합니다. 하지만 패키지 코드나 반복문 안에서 도는 코드라면 직접 빨리 해제하라고 권합니다.

- 다 쓴 객체는 `.release()`를 호출합니다.
- 잠깐 쓰는 객체는 `using` / `releasedBy`로 묶습니다.
- Dart 값으로 변환하거나 캐스트할 때 `releaseOriginal: true`를 넘깁니다.
- `JObject`를 Dart `List`에 쌓기보다 Java 컬렉션(`JList`, `JMap`)을 씁니다.

`DoubleReleaseError`나 `UseAfterReleaseError`를 추적할 때는 `Jni.captureStackTraceOnRelease = true`를 켜세요. 처음 해제한 지점의 스택 트레이스가 에러에 함께 찍힙니다. `assert`로 구현돼 있어서 debug 모드에서만 동작합니다.

### 2. 호출은 *호출한* 스레드에서 실행된다

JNIgen 호출은 호출한 스레드에서 동기로 실행됩니다. direct interop의 핵심이 바로 이것이지만, 코드 설계 방식은 달라집니다.

- 오래 걸리는 동기 Java 메서드는 그것을 호출한 Dart isolate를 막습니다. 무거운 작업이라면 Kotlin `suspend` 함수로 만들거나(Dart에서는 `Future`가 됩니다) 백그라운드 isolate에서 호출하세요.
- 플랫폼 스레드에서 실행해야 하는 API라면 Flutter 문서는 `dart:ui`의 `runOnPlatformThread`를 쓰라고 안내합니다.
- `androidActivity(engineId)`의 API 문서에는 엄격한 규칙이 두 가지 있습니다. 플랫폼 스레드에서만 호출할 것, 그리고 받은 값을 `await` 없이 바로 쓸 것. `await` 사이에 화면 회전 등으로 Activity가 파괴될 수 있기 때문입니다. 반면 `androidApplicationContext`는 저장해 두고 어느 스레드에서 써도 안전하다고 문서화돼 있습니다.
- Java 인터페이스를 Dart로 구현하면 콜백은 그 객체를 만든 isolate에서 실행됩니다. Java가 그 isolate를 기다리며 스레드를 막으면 데드락이 생길 수 있습니다. threading 가이드는 `void` 콜백이라면 `run$async: true`로 listener로 만들어 Java가 기다리지 않게 하라고 제안합니다.

### 3. `is`와 `as`는 Java 타입을 검사하지 않는다

생성된 래퍼는 extension type이라서 런타임 표현이 항상 `JObject`입니다. jnigen 문서는 서로 무관한 Java 클래스 `Foo`와 `Bar`가 있을 때, `x`가 `Foo`라도 `x is Bar`가 런타임에 `true`가 된다고 경고합니다. JNI를 이해하는 버전을 쓰세요.

```dart
if (obj.isA(JString.type)) {
  final s = obj.as(JString.type, releaseOriginal: true);
  print(s.toDartString(releaseOriginal: true));
}
```

또 Java의 type erasure 때문에 `isA`는 `List<A>`와 `List<B>`를 구분하지 못합니다.

### 4. 지원 플랫폼

Flutter에서 JNIgen은 Android, Linux, Windows를 지원하고, macOS는 "Not Yet"으로 표시돼 있습니다. Android 전용 기능이라면 상관없습니다. 크로스 플랫폼 플러그인이라면 나머지 플랫폼마다 별도의 바인딩이 필요합니다.

## Pigeon의 자리: preview 모드

바로 이 마지막 문제 때문에 Flutter 팀은 **Pigeon with native interop**도 preview로 내놓았습니다. Pigeon 스키마는 하나로 유지합니다. Android(Kotlin, JNIgen 사용)와 iOS/macOS(Swift, FFIgen 사용)에서는 Pigeon이 채널 코드 대신 직접 바인딩을 생성하고, Windows와 Linux에서는 계속 platform channel을 씁니다. 기존 `@ConfigurePigeon` 블록에서 켭니다.

```dart
@ConfigurePigeon(
  PigeonOptions(
    // ...keep your existing input and output paths...
    appDirectory: 'example/',
    swiftOptions: SwiftOptions(useFfi: true),
    kotlinOptions: KotlinOptions(useJni: true),
  ),
)
```

그다음 평소처럼 `dart run pigeon --input <file>`을 실행하면, Pigeon이 `tool/pigeon/` 아래에 JNIgen 설정 스크립트를 만들고 실행해서 바인딩을 생성합니다. native interop 가이드에서 짚을 점은 다음과 같습니다.

- `jnigen` 1.0.0 이상과 `jni` 1.1.1 이상이 필요합니다(`jni`는 R8 keep rule 때문). 앱이 엔진을 여러 개 쓸 때 라우팅이 정확하려면 Flutter 3.50.0 이상을 강하게 권장합니다.
- interop 모드에서는 `@TaskQueue`, `@EventChannelApi`, `@ProxyApi`를 지원하지 않습니다. 이런 API는 채널을 계속 쓰는 별도 Pigeon 파일로 옮겨야 합니다.
- Dart에서는 `MyApi.createWithNativeInteropApi()`로 API 객체를 만듭니다. 플러그인 등록 중에 실행되는 생성자 안에서 만들지 말고 `late final`로 늦게 만드세요. Android에서는 플러그인 등록이 JNI 초기화보다 먼저 일어나서, 앱이 시작하자마자 `JNI is not initialized`로 크래시합니다.
- raw JNIgen과 달리 데이터 변환과 네이티브 객체 수명은 Pigeon이 처리해 줍니다.

Flutter 문서는 이 모드를 "preview이며 프로덕션용으로 stable하지 않다"고 명시합니다. 팀은 `shared_preferences`를 이 방식으로 옮겼고, 기본 방식으로 권장하기 전에 피드백을 받고 있습니다.

## 언제 무엇을 쓸까

Flutter 문서가 제시하는 간단한 기준에 위에서 본 trade-off를 더해 정리하면 다음과 같습니다.

- **raw JNIgen:** Android 전용 기능, Java/Kotlin SDK나 AAR 래핑, 동기 호출, 대용량 데이터 전달. 그 대가로 참조를 직접 관리하고 스레드를 의식해야 합니다.
- **platform channel 기반 Pigeon:** 호출 오버헤드가 중요하지 않은, 안정적인 크로스 플랫폼 플러그인.
- **native interop 기반 Pigeon(preview):** Android와 Apple 플랫폼에 스키마 하나를 쓰면서 *동시에* 동기 호출, 백그라운드 isolate 호출, 카메라·오디오 프레임 같은 고빈도 데이터가 필요할 때. preview를 써 볼 의향이 있어야 합니다.

## 정리

- Flutter 3.50부터 JNIgen과 Objective-C용 FFIgen이 stable입니다. 채널 코드 없이, 생성된 타입 안전한 바인딩으로 Dart에서 Android API를 동기 호출할 수 있습니다.
- 흐름은 단순합니다. `jni`/`jni_flutter`와 `dev:jnigen`을 추가하고, `JniGenerator`로 `tool/jnigen.dart`를 작성해 실행한 뒤, 생성된 extension type을 호출하면 됩니다.
- Kotlin `suspend` 함수는 Dart `Future`가 되고, Java 오버로드에는 `$1` 같은 접미사가 붙습니다.
- 비용도 분명합니다. 참조를 해제하고(`using`/`releasedBy`, `releaseOriginal`), 지금 어느 스레드인지 의식하고, `is`/`as` 대신 `isA`/`as(Type)`을 쓰고, `@Keep`으로 클래스를 R8에서 지켜야 합니다.
- 크로스 플랫폼 플러그인이라면 Pigeon의 native interop preview를 지켜보세요. 같은 직접 호출을 Pigeon의 단일 스키마와 결합한 방식입니다.

## References

- Announcing stable direct native interoperability (Flutter blog, Nov 12, 2026): https://flutter.dev/blog/stable-native-interop
- What's new in Flutter 3.50 (Nov 11, 2026): https://flutter.dev/blog/whats-new-in-flutter-3-50
- Flutter docs, Native interop overview: https://docs.flutter.dev/interop
- Flutter docs, JNIgen: https://docs.flutter.dev/interop/jnigen
- Flutter docs, Pigeon: https://docs.flutter.dev/interop/pigeon
- JNIgen README and changelog: https://github.com/dart-lang/native/tree/main/pkgs/jnigen
- JNIgen guides (lifecycle, threading, Java runtime types, debugging): https://github.com/dart-lang/native/tree/main/pkgs/jnigen/doc
- `kotlin_plugin` example: https://github.com/dart-lang/native/tree/main/pkgs/jnigen/example/kotlin_plugin
- `jni_flutter` source: https://github.com/dart-lang/native/tree/main/pkgs/jni_flutter
- `android_toast_demo`: https://github.com/flutter/demos/tree/main/native_interop_demos/android_toast_demo
- Pigeon native interop guide: https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md
- Pigeon native interop migration guide: https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_migration_guide.md
- pub.dev packages: https://pub.dev/packages/jnigen, https://pub.dev/packages/jni, https://pub.dev/packages/jni_flutter, https://pub.dev/packages/pigeon
- Flutter releases JSON: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
