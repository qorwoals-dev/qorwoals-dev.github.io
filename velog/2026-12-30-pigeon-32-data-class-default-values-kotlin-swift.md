---
title: "Pigeon 32: Kotlin·Swift 데이터 클래스가 이제 기본값을 그대로 쓴다, 업그레이드 전에 네이티브 호출부를 점검하자"
tags: [flutter, pigeon, platform-channels, codegen]
english_post: /blog/pigeon-32-data-class-default-values-kotlin-swift/
---

## 왜 중요한가

Flutter 플러그인이나 앱에서 [Pigeon](https://pub.dev/packages/pigeon)으로 플랫폼 채널 코드를 생성하고 있다면, 스키마에 이런 클래스가 하나쯤 있을 겁니다. 필드는 nullable이고, 생성자에서 그중 일부에 기본값을 줍니다. 지금까지 그 기본값은 Dart 쪽에만 있었습니다. 생성된 Kotlin `data class`와 Swift `struct`는 스키마에 무엇을 적었든 nullable 필드를 모두 `= null` / `= nil`로 선언했습니다.

2026-12-29 pub.dev에 올라온 Pigeon 32.0.0이 이것을 바꿉니다. 메이저 버전이 올라간 이유는 breaking change 두 개인데, 둘 다 컴파일 에러를 내지 않습니다.

- **Kotlin과 Swift:** 기본값이 `bool`, `int`, `double`, `String` 리터럴이거나 enum 값인 nullable 필드는, 네이티브 코드가 인자를 생략하면 이제 그 값을 갖습니다. 전에는 `null`이나 `nil`이었습니다.
- **Dart:** 클래스가 필드를 먼저 선언하고 생성자를 *뒤에* 선언하면, Pigeon이 생성된 Dart 클래스에서 기본값을 빠뜨렸습니다. 32.0.0은 이를 유지합니다.

다시 생성해도 코드는 그대로 컴파일됩니다. 바뀌는 것은 런타임에 필드가 갖는 값이고, 그것도 인자를 생략한 호출부에서만 바뀝니다. 이 글에서는 생성 코드에서 무엇이 달라지는지 보여 주고, JVM과 Flutter 테스트에서 실제로 돌려 본 뒤, 업그레이드 전에 해 볼 수 있는 짧은 점검 방법을 정리합니다.

## 배경: 지금까지 Pigeon 기본값은 어디에 있었나

Pigeon 스키마는 Dart 파일입니다. 데이터 클래스는 평범한 Dart 클래스이고, Pigeon은 생성자 매개변수의 기본값을 필드 기본값으로 읽습니다. 업스트림 테스트 스키마 `pigeons/core_tests.dart`도 이 방식을 많이 씁니다(`this.aBool = false`, `this.anInt = 0`, `this.anEnum = AnEnum.one`).

32.0.0 이전에는 파서가 기본값을 문자열로만 기록했고, 그걸 쓰는 건 Dart 생성기뿐이었습니다. 31.1.0의 Kotlin 생성기에서 필드 줄은 그냥 `field.type.isNullable ? ' = null' : ''`였고, Swift 생성기도 `nil`로 똑같이 했습니다. 32.0.0에서는 AST의 `NamedType`에 새로 생긴 `literalDefaultValue`가 파싱된 값을 담습니다. 다만 필드 자신의 타입에 맞는 리터럴이거나 그 필드 enum의 멤버일 때만입니다. 두 네이티브 생성기는 이제 이 값을 씁니다. `const <String>['a']` 같은 다른 기본값은 네이티브 쪽에서 여전히 `null`이 됩니다. `literalDefaultValue`에 새로 붙은 문서 주석에도 이런 값은 "which only the Dart generator writes"라고 적혀 있습니다.

Dart 쪽 버그는 파싱 순서 때문이었습니다. 31.1.0의 파서는 생성자에 도달했을 때 기본값을 모았습니다. 필드가 생성자보다 앞에 있으면 이미 기본값 없이 읽힌 뒤였습니다. 32.0.0은 클래스에 들어가는 시점에, 필드를 방문하기 전에 생성자 기본값을 전부 읽습니다.

## 생성 코드에서 확인하기

환경: Linux x64에서 Flutter 3.50.4 stable(Dart 3.14.4). `flutter create --empty`로 만든 프로젝트 두 개이고, 차이는 `dev_dependencies`의 `pigeon: 31.1.0`과 `pigeon: 32.0.0`뿐입니다. 두 프로젝트 모두 같은 스키마를 씁니다.

```dart
import 'package:pigeon/pigeon.dart';

@ConfigurePigeon(
  PigeonOptions(
    dartOut: 'lib/src/messages.g.dart',
    kotlinOut:
        'android/app/src/main/kotlin/dev/example/app/Messages.g.kt',
    kotlinOptions: KotlinOptions(package: 'dev.example.app'),
    swiftOut: 'ios/Runner/Messages.g.swift',
  ),
)
enum SyncMode { off, wifiOnly, always }

class UploadSettings {
  UploadSettings({
    this.quality = 80,
    this.mode = SyncMode.wifiOnly,
    this.label = 'photos',
    this.retries,
  });

  int? quality;
  SyncMode? mode;
  String? label;
  int? retries;
}

class CacheConfig {
  int? maxEntries;
  bool? persist;

  CacheConfig({this.maxEntries = 100, this.persist = true});
}

@HostApi()
abstract class UploadApi {
  void configure(UploadSettings settings, CacheConfig cache);
}
```

`UploadSettings`는 생성자가 먼저 오는 흔한 형태입니다. `CacheConfig`는 필드를 먼저 선언했는데, Dart 수정이 바로 이 형태에 해당합니다. 31.1.0 출력을 커밋해 두고 32.0.0으로 다시 생성한 뒤 바뀐 줄만 뽑았습니다.

```bash
dart run pigeon --input pigeons/upload_settings.dart
git diff -U0 -- '*.g.dart' '*.g.kt' '*.g.swift' | grep '^[-+] '
```

버전 헤더를 빼면 차이는 이게 전부입니다.

```diff
-  val quality: Long? = null,
-  val mode: SyncMode? = null,
-  val label: String? = null,
+  val quality: Long? = 80L,
+  val mode: SyncMode? = SyncMode.WIFI_ONLY,
+  val label: String? = "photos",
-  val maxEntries: Long? = null,
-  val persist: Boolean? = null
+  val maxEntries: Long? = 100L,
+  val persist: Boolean? = true
-  var quality: Int64? = nil
-  var mode: SyncMode? = nil
-  var label: String? = nil
+  var quality: Int64? = 80
+  var mode: SyncMode? = SyncMode.wifiOnly
+  var label: String? = "photos"
-  var maxEntries: Int64? = nil
-  var persist: Bool? = nil
+  var maxEntries: Int64? = 100
+  var persist: Bool? = true
-    this.maxEntries,
-    this.persist,
+    this.maxEntries = 100,
+    this.persist = true,
```

눈여겨볼 점이 세 가지입니다. 필드 타입은 바뀌지 않습니다. 모두 여전히 nullable이라 컴파일이 깨지는 곳이 없습니다. Dart의 `UploadSettings`는 생성자가 원래 앞에 있었으므로 diff가 없습니다. 그리고 `CacheConfig`는 두 버그에 모두 걸려서 세 플랫폼에서 한꺼번에 바뀝니다.

이 diff가 곧 점검 목록입니다. `+` 줄 하나하나가 인자를 생략한 코드에서 값이 바뀌는 필드입니다.

## Kotlin 쪽 실행

changelog는 기본값이 있는 필드가 "now gets that value instead of `null` when the argument is omitted"라고 말합니다. 핵심은 "omitted"입니다. 그래서 두 버전이 만든 `Messages.g.kt`를 JDK 21 위에서 kotlinc 2.3.0으로 컴파일했습니다. 클래스패스에는 엔진 `9cd60c20`(Flutter 3.50.4의 엔진)용 Flutter embedding jar를 넣었습니다. 생성된 파일이 `android.util.Log`를 호출하는데, 기기가 아니라 데스크톱 JVM이라서 작은 stub 객체를 하나 추가했습니다. 실행 코드는 이렇습니다.

```kotlin
import dev.example.app.CacheConfig
import dev.example.app.UploadSettings

fun main() {
  // Built on the Kotlin side with the arguments omitted.
  println(UploadSettings(retries = 3))
  println(CacheConfig())
  // Decoded from a message in which Dart sent every field as null.
  println(UploadSettings.fromList(listOf(null, null, null, null)))
  // Opting back into the old value by passing null explicitly.
  println(CacheConfig(maxEntries = null, persist = null))
}
```

31.1.0 결과:

```text
UploadSettings(quality=null, mode=null, label=null, retries=3)
CacheConfig(maxEntries=null, persist=null)
UploadSettings(quality=null, mode=null, label=null, retries=null)
CacheConfig(maxEntries=null, persist=null)
```

32.0.0 결과:

```text
UploadSettings(quality=80, mode=WIFI_ONLY, label=photos, retries=3)
CacheConfig(maxEntries=100, persist=true)
UploadSettings(quality=null, mode=null, label=null, retries=null)
CacheConfig(maxEntries=null, persist=null)
```

가장 중요한 건 세 번째 줄입니다. Dart에서 온 메시지는 생성된 `fromList`가 디코딩하는데, 이 함수는 모든 필드를 위치 인자로 넘깁니다(`return UploadSettings(quality, mode, label, retries)`). Dart가 명시적으로 보낸 `null`은 예전처럼 `null`로 도착합니다. 새 기본값은 **네이티브 코드가 객체를 직접 만들면서** 인자를 생략할 때만 적용됩니다. 흔한 경우는 이렇습니다.

- Kotlin이나 Swift가 인자를 만들어 Dart로 보내는 `@FlutterApi` 호출(예전에는 `null`을 받던 Dart가 이제 `80`을 받습니다)
- 네이티브 쪽에서 만든 데이터 클래스를 반환하는 `@HostApi` 메서드
- 빈 인스턴스를 "설정 안 됨"의 의미로 쓰고 나중에 `settings.quality == null`을 확인하는 네이티브 코드
- 새로 만든 인스턴스와 디코딩된 인스턴스를 `equals`로 비교하는 코드

마지막 줄에서 보듯 changelog가 제안하는 해결책은 실제로 통합니다. 예전 값이 필요한 곳에서는 `null`을 명시적으로 넘기면 됩니다.

생성된 Swift도 같은 원리입니다. `var quality: Int64? = 80`이면 struct의 memberwise initializer에서 그 매개변수에 기본값이 생기고, `fromList`는 역시 모든 필드를 넘깁니다. 이 환경에는 Swift 툴체인이 없어서 Swift 출력은 컴파일하거나 실행하지 않았습니다. 이 글의 Swift 관련 내용은 생성된 소스와 changelog에 근거합니다.

## Dart 쪽 실행

Dart 쪽 변화는 평범한 `flutter test`로 쉽게 확인할 수 있습니다. mock 메시지 핸들러가 생성된 코덱으로 `UploadApi.configure`가 채널에 올린 내용을 디코딩합니다.

```dart
import 'package:flutter/services.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:p32/src/messages.g.dart';

void main() {
  TestWidgetsFlutterBinding.ensureInitialized();

  test('what the host receives', () async {
    const channel = 'dev.flutter.pigeon.p32.UploadApi.configure';
    const codec = UploadApi.pigeonChannelCodec;
    final messenger =
        TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger;
    messenger.setMockMessageHandler(channel, (ByteData? message) async {
      final args = codec.decodeMessage(message)! as List<Object?>;
      print('host got: ${args[0]}');
      print('host got: ${args[1]}');
      return codec.encodeMessage(<Object?>[]);
    });

    await UploadApi().configure(UploadSettings(retries: 3), CacheConfig());
    await UploadApi().configure(
      UploadSettings(quality: null),
      CacheConfig(maxEntries: null, persist: null),
    );
  });
}
```

(`p32`는 스크래치 프로젝트의 패키지 이름이고 채널 이름에도 들어갑니다. 31.1.0 프로젝트는 이를 복사한 것이라 둘 다 같은 이름을 씁니다.) 31.1.0 결과:

```text
host got: UploadSettings(quality: 80, mode: SyncMode.wifiOnly, label: photos, retries: 3)
host got: CacheConfig(maxEntries: null, persist: null)
host got: UploadSettings(quality: null, mode: SyncMode.wifiOnly, label: photos, retries: null)
host got: CacheConfig(maxEntries: null, persist: null)
```

32.0.0 결과:

```text
host got: UploadSettings(quality: 80, mode: SyncMode.wifiOnly, label: photos, retries: 3)
host got: CacheConfig(maxEntries: 100, persist: true)
host got: UploadSettings(quality: null, mode: SyncMode.wifiOnly, label: photos, retries: null)
host got: CacheConfig(maxEntries: null, persist: null)
```

바뀌는 건 `CacheConfig()` 줄뿐입니다. 위험한 쪽은 오히려 이 방향입니다. 32.0.0 이전에는 `CacheConfig()`라고 쓴 모든 Dart 호출부에서 호스트 코드가 `maxEntries`로 `null`을 받았습니다. 호스트는 아마 그 `null`을 자체 fallback으로 처리했을 테고, 그 값이 스키마에 적힌 100과 같았으리라는 보장은 없습니다. 업그레이드 후에는 호스트가 100(또는 스키마에 적힌 값)을 받고, 그 fallback은 더 이상 실행되지 않습니다.

## 어떤 기본값이 "리터럴"로 인정되나

경계 사례를 보려고 두 번째 스키마를 생성해 봤습니다.

```dart
import 'package:pigeon/pigeon.dart';

enum SyncMode { off, wifiOnly, always }

class Edge {
  Edge({
    this.count = 5,
    this.mode = .always,
    this.ratio = 1,
    this.tags = const <String>['a'],
    this.offset = -2,
  });

  int count;
  SyncMode? mode;
  double? ratio;
  List<String>? tags;
  int? offset;
}

@HostApi()
abstract class EdgeApi {
  void send(Edge edge);
}
```

Pigeon 32.0.0이 만든 Kotlin 클래스 헤더입니다(클래스 본문은 생략).

```kotlin
data class Edge (
  val count: Long = 5L,
  val mode: SyncMode? = SyncMode.ALWAYS,
  val ratio: Double? = 1.0,
  val tags: List<String>? = null,
  val offset: Long? = -2L
)
```

- **non-nullable 필드도 기본값을 받습니다.** 31.1.0에서 `count`는 필수 매개변수인 `val count: Long`이었는데 이제 선택 매개변수가 됩니다. 기본값이 추가될 뿐이라 기존에 컴파일되던 코드는 깨지지 않습니다.
- **dot shorthand도 됩니다.** `.always`는 `SyncMode.always`로 읽힙니다. 소스는 `Type.member`와 `.member`를 모두 처리합니다.
- **`double` 필드에 `int` 리터럴도 됩니다**(`1` → `1.0`). 앞에 붙은 `-`도 반영됩니다.
- **컬렉션은 안 됩니다.** `tags`는 Dart에서는 `const ['a']` 기본값을 유지하지만 Kotlin과 Swift에서는 `null`이 됩니다. 32.0.0에서 새로 생긴 불일치는 아니지만, 이제 스칼라 기본값은 양쪽이 같아졌기 때문에 컬렉션도 같겠거니 하고 넘어가기 쉬워졌습니다.
- **Java 출력은 바뀌지 않았습니다.** 같은 스키마로 두 버전에서 Java를 생성해 보니 버전 헤더와 클래스 이름만 달랐습니다. changelog도 네이티브 쪽 변경 범위를 `[kotlin, swift]`로 한정합니다. 이번 릴리스에서 C++, Objective-C, GObject 생성기의 변경은 상수에 관한 것이지 데이터 클래스 기본값과는 무관합니다.

Swift에서 `@SwiftClass`가 붙은 클래스도 생성된 `init(...)` 매개변수에 같은 기본값을 받습니다(생성 결과로 확인). 소스를 보면 Native Interop FFI(`useFfi`)를 켜면 Swift 기본값을 건너뛰는데, 그 브리지 클래스는 필드 타입이 다르기 때문입니다. FFI 빌드를 생성해서 확인하지는 않았습니다.

32.0.0은 enum 기본값도 검사합니다. `Bad({this.mode = SyncMode.sometimes})`가 있는 스키마는 이제 생성 단계에서 실패합니다.

```text
Error: pigeons/bad.dart:8: Default value "SyncMode.sometimes" of field "mode" isn't a member of enum "SyncMode".
```

Pigeon 31.1.0은 같은 파일을 받아들여 Kotlin에 `val mode: SyncMode? = null`을 생성했습니다. 같은 릴리스에는 최상위 `int` 상수 `-9223372036854775808`에서 파서가 죽던 문제의 수정도 들어 있고, 64비트에 들어가지 않는 상수는 이제 에러가 됩니다.

## 업그레이드 체크리스트

1. **깨끗한 작업 트리에서 다시 생성하고 생성 파일의 diff를 봅니다.** 위에서 한 그대로입니다. `.g.kt`나 `.g.swift` 필드에 새로 붙은 `= <값>`, `.g.dart` 생성자에 새로 생긴 `= <값>` 하나하나가 인자를 생략한 호출부에서 값이 바뀌는 필드입니다.
2. **해당 클래스마다 인자를 생략하는 네이티브 호출부를 찾습니다.** Kotlin에서는 그 필드를 건너뛰는 이름 있는 인자 호출이나 인자 없는 생성자 호출을, Swift에서는 그 필드를 건너뛰는 memberwise initializer를 찾습니다. `@FlutterApi`로 Dart에 보내는 객체와 `@HostApi` 메서드가 반환하는 값을 특히 주의해서 봅니다.
3. **필드가 생성자보다 앞에 있는 클래스는 Dart 호출부를 확인합니다**(예제의 `CacheConfig()`). 호스트가 `null` 대신 값을 받기 시작하는 곳이 바로 여기입니다.
4. **하나씩 결정합니다.** 새 기본값을 받아들이거나(대개 스키마가 원래 의도한 값입니다), `null`이 "설정 안 됨"을 뜻한다고 가정하는 코드라면 `null`을 명시적으로 넘깁니다.
5. **스키마 기본값을 중복 구현한 네이티브 fallback은 지웁니다.** Kotlin에서 `settings.quality ?: 80`을 하고 있었다면 이제 스키마가 그 일을 합니다.

## 트레이드오프와 한계

- Pigeon 업그레이드는 직접 선택하는 일이고 생성 파일은 보통 커밋되어 있으므로, 변경은 다시 생성할 때에만 들어옵니다. 그래서 검토하기는 쉽습니다. 누군가 생성된 diff를 그냥 받아들이지 않고 읽어 본다면 말이죠.
- 동작 자체는 전반적으로 더 낫습니다. 스칼라와 enum 기본값에 대해서는 이제 스키마 하나가 세 플랫폼에서 같은 의미를 갖습니다. 위험은 예전의 불일치에 기대던 코드에 있습니다.
- 실행한 것: 두 버전으로 코드 생성, `android.util.Log` stub을 넣은 데스크톱 JVM에서 생성된 Kotlin 실행, mock binary messenger를 쓴 `flutter test`에서 생성된 Dart 실행. 실행하지 않은 것: Android 기기나 에뮬레이터, iOS 빌드, Swift 컴파일, Native Interop(JNI/FFI) 모드.

## 정리

- Pigeon 32.0.0(2026-12-29)은 리터럴·enum 기본값을 생성된 Kotlin data class와 Swift struct/class에 써 넣고, 필드가 생성자보다 앞에 있을 때 Dart 기본값을 빠뜨리던 문제를 고쳤습니다.
- 코드는 그대로 컴파일되지만 런타임 값이 바뀌고, 그것도 인자를 생략한 곳에서만 바뀝니다. 디코딩된 메시지는 여전히 모든 필드를 명시적으로 넘깁니다.
- 다시 생성하고, 생성 파일을 diff하고, 인자를 생략하는 네이티브 호출부와 필드가 생성자보다 앞에 있는 클래스의 Dart 호출부를 점검하세요. 예전 동작이 필요한 곳에서는 `null`을 명시적으로 넘기면 됩니다.
- 컬렉션 기본값은 여전히 Dart에만 있습니다.

## 참고 자료

- Pigeon changelog (32.0.0 및 이전 항목): https://pub.dev/packages/pigeon/changelog
- pub.dev의 Pigeon 32.0.0: https://pub.dev/packages/pigeon/versions/32.0.0
- Kotlin 생성기 소스 (`_kotlinDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/kotlin/kotlin_generator.dart
- Swift 생성기 소스 (`_swiftDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/swift/swift_generator.dart
- 파서 소스 (`_constructorDefaultValues`, `_literalDefaultValue`, `_resolveEnumDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/pigeon_lib_internal.dart
- 생성자 기본값을 쓰는 업스트림 테스트 스키마: https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/pigeons/core_tests.dart
- Flutter 문서, 플랫폼 채널과 Pigeon: https://docs.flutter.dev/platform-integration/platform-channels
- `setMockMessageHandler` API 문서: https://api.flutter.dev/flutter/flutter_test/TestDefaultBinaryMessenger/setMockMessageHandler.html
- Kotlin 기본 인자: https://kotlinlang.org/docs/functions.html
- Swift memberwise initializer: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/
