---
title: "Pigeon 32: Kotlin and Swift data classes now use your default values, so audit native call sites before upgrading"
tags: [flutter, pigeon, platform-channels, codegen]
---

## Why this matters

If your Flutter plugin or app uses [Pigeon](https://pub.dev/packages/pigeon) to generate platform-channel code, your schema probably has a class like this: nullable fields, with a constructor that gives some of them defaults. Until now, those defaults existed only in Dart. The generated Kotlin `data class` and Swift `struct` declared every nullable field as `= null` / `= nil`, whatever you wrote in the schema.

Pigeon 32.0.0, published on pub.dev on 2026-12-29, changes that. It is a major version because of two breaking changes, and neither one causes a compile error:

- **Kotlin and Swift:** a nullable field whose default is a `bool`, `int`, `double` or `String` literal or an enum value now gets that value when the native code leaves the argument out. Before, it got `null` or `nil`.
- **Dart:** if the class declares its constructor *after* its fields, Pigeon used to drop the defaults from the generated Dart class. 32.0.0 keeps them.

Your code still compiles after you regenerate. What changes is the value a field holds at runtime, and only at call sites that leave the argument out. This post shows the change in generated code, runs it on the JVM and in a Flutter test, and gives a short audit you can run before you upgrade.

## Background: where Pigeon defaults lived before

A Pigeon schema is a Dart file. Data classes are ordinary Dart classes, and Pigeon reads constructor parameter defaults as the field defaults. The upstream test schema `pigeons/core_tests.dart` does this a lot (`this.aBool = false`, `this.anInt = 0`, `this.anEnum = AnEnum.one`).

Before 32.0.0, the parser recorded each default as a string, and only the Dart generator used it. In 31.1.0's Kotlin generator the field line was simply `field.type.isNullable ? ' = null' : ''`. The Swift generator did the same with `nil`. In 32.0.0 a new `literalDefaultValue` on the AST's `NamedType` holds the parsed value, but only when it is a literal of the field's own type or a member of the field's enum. Both native generators now write that value. Other defaults, such as `const <String>['a']`, still give `null` on the native side. The new doc comment on `literalDefaultValue` says these are values "which only the Dart generator writes".

The Dart bug came from the order of parsing. In 31.1.0 the parser collected defaults when it reached the constructor. If the fields came before it, they had already been read without defaults. 32.0.0 reads all constructor defaults when it enters the class, before it visits the fields.

## Seeing it in generated code

Setup: Flutter 3.50.4 stable (Dart 3.14.4) on Linux x64. Two `flutter create --empty` projects that differ only in `dev_dependencies: pigeon: 31.1.0` vs `pigeon: 32.0.0`. Both use the same schema:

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

`UploadSettings` is the usual layout, with the constructor first. `CacheConfig` declares its fields first, which is the layout the Dart fix is about. I committed the 31.1.0 output, regenerated with 32.0.0 and listed the changed lines:

```bash
dart run pigeon --input pigeons/upload_settings.dart
git diff -U0 -- '*.g.dart' '*.g.kt' '*.g.swift' | grep '^[-+] '
```

Apart from the version header, this is the whole difference:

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

Three things to notice. The field types do not change: everything is still nullable, so nothing fails to compile. `UploadSettings` in Dart has no diff because its constructor was already first. And `CacheConfig` changes on all three platforms at once, because it hit both bugs.

The diff is also the audit. Every `+` line is a field whose value changes for code that leaves its argument out.

## Running the Kotlin side

The changelog says that a field with a default "now gets that value instead of `null` when the argument is omitted". "Omitted" is the key word, so I compiled the generated `Messages.g.kt` from both versions with kotlinc 2.3.0 on JDK 21, against the Flutter embedding jar for engine `9cd60c20` (the engine in Flutter 3.50.4). The generated file calls `android.util.Log`, so I added a small stub object for it, because this is a desktop JVM and not a device. The driver:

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

With 31.1.0:

```text
UploadSettings(quality=null, mode=null, label=null, retries=3)
CacheConfig(maxEntries=null, persist=null)
UploadSettings(quality=null, mode=null, label=null, retries=null)
CacheConfig(maxEntries=null, persist=null)
```

With 32.0.0:

```text
UploadSettings(quality=80, mode=WIFI_ONLY, label=photos, retries=3)
CacheConfig(maxEntries=100, persist=true)
UploadSettings(quality=null, mode=null, label=null, retries=null)
CacheConfig(maxEntries=null, persist=null)
```

The third line matters most. Messages that come from Dart are decoded by the generated `fromList`, which passes every field positionally (`return UploadSettings(quality, mode, label, retries)`). An explicit `null` that Dart sent arrives as `null`, as before. The new defaults only apply where **native code builds the object itself** and leaves arguments out. The common cases are:

- a `@FlutterApi` call where Kotlin or Swift builds the argument and sends it to Dart (Dart now receives `80` where it used to receive `null`);
- a `@HostApi` method that returns a data class built on the native side;
- native code that uses an empty instance as "nothing set" and later checks `settings.quality == null`;
- `equals` comparisons between a newly built instance and a decoded one.

The fix that the changelog suggests works, as the last line shows: pass `null` explicitly where you need the old value.

The generated Swift is the same idea: `var quality: Int64? = 80` gives the struct's memberwise initializer a default for that parameter, and `fromList` again passes every field. I had no Swift toolchain in this environment, so I did not compile or run the Swift output. The Swift claims here rest on the generated source and the changelog.

## Running the Dart side

The Dart change is easy to check in a plain `flutter test`. A mock message handler decodes what `UploadApi.configure` puts on the channel, using the generated codec:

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

(`p32` is the scratch project's package name, which also appears in the channel name. The 31.1.0 project is a copy, so both use the same name.) With 31.1.0:

```text
host got: UploadSettings(quality: 80, mode: SyncMode.wifiOnly, label: photos, retries: 3)
host got: CacheConfig(maxEntries: null, persist: null)
host got: UploadSettings(quality: null, mode: SyncMode.wifiOnly, label: photos, retries: null)
host got: CacheConfig(maxEntries: null, persist: null)
```

With 32.0.0:

```text
host got: UploadSettings(quality: 80, mode: SyncMode.wifiOnly, label: photos, retries: 3)
host got: CacheConfig(maxEntries: 100, persist: true)
host got: UploadSettings(quality: null, mode: SyncMode.wifiOnly, label: photos, retries: null)
host got: CacheConfig(maxEntries: null, persist: null)
```

Only the `CacheConfig()` line changes. This direction is the riskier one: before 32.0.0 your host code received `null` for `maxEntries` from every Dart call site that wrote `CacheConfig()`. It probably handled that `null` with a fallback of its own, which may not have matched the 100 written in the schema. After the upgrade the host receives 100 (or whatever the schema says), and the fallback no longer runs.

## What counts as a "literal" default

I generated a second schema to check the edges:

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

Pigeon 32.0.0 produced this Kotlin class header (the class body is omitted):

```kotlin
data class Edge (
  val count: Long = 5L,
  val mode: SyncMode? = SyncMode.ALWAYS,
  val ratio: Double? = 1.0,
  val tags: List<String>? = null,
  val offset: Long? = -2L
)
```

- **Non-nullable fields get defaults too.** With 31.1.0 `count` was `val count: Long`, a required parameter. Now it is optional. This only adds a default, so nothing that compiled before breaks.
- **Dot shorthands work.** `.always` is read as `SyncMode.always`. The source handles both `Type.member` and `.member`.
- **An `int` literal works for a `double` field** (`1` → `1.0`), and a leading `-` is applied.
- **Collections do not.** `tags` keeps its `const ['a']` default in Dart and becomes `null` in Kotlin and Swift. That mismatch is not new in 32.0.0, but now that scalar defaults match on both sides, it is easier to assume collections do too.
- **Java output did not change.** I generated Java from the same schema with both versions, and the files differed only in the version header and class name. The changelog limits the native change to `[kotlin, swift]`. The C++, Objective-C and GObject generator changes in this release are about constants, not data class defaults.

In Swift, classes marked with `@SwiftClass` get the same defaults on their generated `init(...)` parameters (checked in the generated output). The source skips Swift defaults when Native Interop FFI (`useFfi`) is enabled, because those bridge classes use other field types. I did not generate an FFI build to confirm that.

32.0.0 also checks enum defaults. A schema with `Bad({this.mode = SyncMode.sometimes})` now fails generation:

```text
Error: pigeons/bad.dart:8: Default value "SyncMode.sometimes" of field "mode" isn't a member of enum "SyncMode".
```

Pigeon 31.1.0 accepted the same file and generated `val mode: SyncMode? = null` in Kotlin. The same release also fixes the parser crash on a top-level `int` constant of `-9223372036854775808`, and makes a constant that does not fit in 64 bits an error.

## An upgrade checklist

1. **Regenerate on a clean working tree and diff the generated files**, as shown above. Every added `= <value>` on a `.g.kt` or `.g.swift` field, and every new `= <value>` in a `.g.dart` constructor, is a field whose value changes at call sites that leave it out.
2. **For each of those classes, find native call sites that leave the argument out.** In Kotlin, look for constructor calls with named arguments that skip the field, or with no arguments. In Swift, look for memberwise initializers that skip it. Pay most attention to objects sent to Dart through `@FlutterApi` and to values returned from `@HostApi` methods.
3. **For classes with fields before the constructor, check the Dart call sites** (`CacheConfig()` in the example). These are the ones where the host starts receiving values instead of `null`.
4. **Choose for each one:** keep the new default (usually what the schema meant), or pass `null` explicitly where your code relies on `null` meaning "not set".
5. **Delete native fallbacks that duplicated schema defaults.** If Kotlin did `settings.quality ?: 80`, the schema now does that.

## Trade-offs and limitations

- Upgrading Pigeon is something you choose to do, and generated files are usually committed, so the change only arrives when you regenerate. That makes it easy to review, as long as someone reads the generated diff and does not just accept it.
- The behaviour is better overall: one schema now means the same thing on all three platforms for scalar and enum defaults. The risk is in code that depended on the old mismatch.
- What I ran: code generation with both versions, the generated Kotlin on a desktop JVM with an `android.util.Log` stub, and the generated Dart in `flutter test` with a mock binary messenger. What I did not run: an Android device or emulator, an iOS build, any Swift compilation, or Native Interop (JNI/FFI) modes.

## Takeaways

- Pigeon 32.0.0 (2026-12-29) writes literal and enum defaults into generated Kotlin data classes and Swift structs/classes, and stops dropping Dart defaults when fields come before the constructor.
- Your code still compiles, but values change at runtime, and only where an argument is left out. Decoded messages still pass every field explicitly.
- Regenerate, diff the generated files, and check native call sites that leave arguments out, plus Dart call sites for classes with fields before the constructor. Pass `null` explicitly where you need the old behaviour.
- Collection defaults are still Dart-only.

## References

- Pigeon changelog (32.0.0 and earlier entries): https://pub.dev/packages/pigeon/changelog
- Pigeon 32.0.0 on pub.dev: https://pub.dev/packages/pigeon/versions/32.0.0
- Kotlin generator source (`_kotlinDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/kotlin/kotlin_generator.dart
- Swift generator source (`_swiftDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/swift/swift_generator.dart
- Parser source (`_constructorDefaultValues`, `_literalDefaultValue`, `_resolveEnumDefaultValue`): https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/lib/src/pigeon_lib_internal.dart
- Upstream test schema with constructor defaults: https://raw.githubusercontent.com/flutter/packages/main/packages/pigeon/pigeons/core_tests.dart
- Flutter docs, platform channels and Pigeon: https://docs.flutter.dev/platform-integration/platform-channels
- `setMockMessageHandler` API docs: https://api.flutter.dev/flutter/flutter_test/TestDefaultBinaryMessenger/setMockMessageHandler.html
- Kotlin default arguments: https://kotlinlang.org/docs/functions.html
- Swift memberwise initializers: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/
