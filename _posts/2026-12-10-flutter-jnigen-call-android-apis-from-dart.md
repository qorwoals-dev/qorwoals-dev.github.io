---
title: "JNIgen is stable: calling Android APIs directly from Dart in Flutter 3.50"
tags: [flutter, jnigen, native-interop, android]
---

Sooner or later, every Flutter app needs something that only the host platform has: a system service, a Jetpack library, an SDK from a vendor that ships only an AAR. For years the standard answer has been a **platform channel**: write a `MethodChannel` handler in Kotlin, send a message from Dart, wait for the reply.

With Flutter 3.50 (November 11, 2026) the Flutter team declared **direct native interop** stable. On Android that means **JNIgen**: a code generator that reads Java and Kotlin classes and produces Dart bindings that call them through JNI, synchronously, on the current thread, with no message serialization in between. FFIgen for Objective-C became stable at the same time, and Pigeon gained a *preview* mode that uses both generators under the hood.

This post focuses on the Android side, because that is where most of us write plugins first. We will look at what JNIgen generates, walk through the official Toast demo, call a Kotlin `suspend` function, and then cover the parts that are easy to get wrong: reference lifetimes, threads, type checks and release builds.

## Background: why platform channels hurt

Flutter's announcement post sums up the problem. A platform channel call serializes its arguments into a binary buffer, sends them across to the platform side, deserializes them, runs the native code, and then does the same thing in reverse for the result. That costs you in three ways:

- **Boilerplate.** You maintain string-based handlers on both sides, and they have to stay in sync.
- **Latency and copying.** Every call is a serialized, asynchronous round trip, even for something that should be instant.
- **Async everywhere.** Channels are always asynchronous, so even a trivial getter becomes a `Future`.

[Pigeon](https://pub.dev/packages/pigeon) fixed the first problem by generating type-safe code from one Dart schema, but until now it still produced platform-channel code underneath.

The Flutter docs now describe interop as two approaches:

- **Bottom-up (FFIgen, JNIgen):** start from an existing native API and generate Dart bindings that mirror it. JNIgen reads Java and Kotlin classes, JAR and AAR files, and Android SDK packages, and produces "an Android-shaped Dart API".
- **Top-down (Pigeon):** start from a platform-neutral Dart schema and generate matching code for each platform.

The docs also name the price of the bottom-up approach: because the bindings call native code directly, *you* are responsible for native memory lifetimes and threading.

## Versions used in this post

| Component | Version | Source |
|---|---|---|
| Flutter stable | 3.50.2 (Dart 3.14.2), released 2026-12-05 | Flutter releases JSON |
| `jnigen` (dev dependency) | 1.1.1 on pub.dev (1.0.0 published 2026-09-03) | pub.dev |
| `jni` (runtime) | 1.2.1 | pub.dev |
| `jni_flutter` | 1.1.0 | pub.dev |
| `pigeon` (preview interop) | 30.0.4 | pub.dev |

JNIgen also needs a JDK. The README says it officially supports Java 17 to 21. By default it uses the JDK that Flutter is configured with, which is usually Android Studio's bundled one. Building `package:jni` also needs CMake and a C toolchain.

## How it works

The JNIgen README describes the pipeline in one paragraph. JNIgen scans compiled JAR files or Java sources to build a description of the API, then generates Dart bindings from it. The Dart bindings call C bindings, and those call the Java methods through JNI. The shared runtime lives in `package:jni`.

On Android, your Flutter app already runs inside the app's JVM process, so there is nothing to start. (On desktop you would call `Jni.spawn` to start a JVM yourself.) A generated call is therefore an ordinary FFI call into JNI on the calling thread: no message queue, no codec.

The generated Dart types are **extension types** over `JObject`. For example, this is the real generated header for `android.widget.Toast` from the official demo:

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

Two details in the generated code matter when you call it:

- **Overloads get suffixes.** Java has two `makeText` overloads (one takes a resource id, one a `CharSequence`). Dart has no overloading, so JNIgen emits `makeText` and `makeText$1`. The doc comment above each method shows which Java signature it maps to.
- **Nullability is explicit.** `makeText$1` is generated as `static Toast? makeText$1(Context? context, CharSequence? charSequence, int i)`, so you deal with nulls the way the Java signature allows.

## Walkthrough: showing an Android Toast from Dart

The official [`android_toast_demo`](https://github.com/flutter/demos/tree/main/native_interop_demos/android_toast_demo) in the flutter/demos repository shows a Toast from Dart without writing a plugin or any Kotlin. Its dependencies:

```yaml
dependencies:
  flutter:
    sdk: flutter
  jni: ^1.2.1
  jni_flutter: ^1.1.0

dev_dependencies:
  jnigen: ^1.1.0
```

`package:jni_flutter` is a small spin-off of `package:jni` that holds the Flutter-specific helpers, such as `androidApplicationContext` and `androidActivity(engineId)`.

### 1. A generator script

JNIgen 1.0 moved configuration to a Dart API: a `JniGenerator` with `Input` and `Output` objects. (The older YAML format is deprecated and will be removed in a future release, per the 1.0.1 changelog.) This is the demo's `tool/jnigen.dart`:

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

`AndroidSdk(addGradleDeps: true)` runs a Gradle stub to collect your Android project's compile classpath, which includes `android.jar`, so JNIgen can find `android.widget.Toast`. Run it with `dart run tool/jnigen.dart`, and run it again whenever the config or the Java/Kotlin sources change. Run `flutter pub get` at least once beforehand.

### 2. Calling the binding

This is the demo's call site, unchanged:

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

Nearly every line here deals with something platform channels used to hide:

- `androidApplicationContext` returns a plain `JObject`. `.as(Context.type)` casts it to the generated `Context` type, with a JNI runtime check.
- `'...'.toJString()` creates a Java `String`. It is cast to `CharSequence` because that is the parameter type of `makeText$1`.
- `releaseOriginal: true` releases the reference you cast *from*, since you no longer need it.
- `using((arena) { ... })` together with `..releasedBy(arena)` releases every Java reference when the block ends. `package:jni` re-exports `using` and `Arena` from `package:ffi`, so you don't need to import `package:ffi` yourself.

And it is synchronous: `showToast()` returns `void`, not `Future<void>`.

## Your own Kotlin code, including `suspend`

Bindings aren't limited to Android SDK classes. JNIgen's `kotlin_plugin` example generates bindings for this class:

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

Its generator script passes `classes: ['Example']`, uses the `SummarizerBackend.asm` backend (which builds the API summary from compiled classes on the classpath rather than from sources), and sets `AndroidSdk(addGradleDeps: true, androidExample: packageRoot.resolve('example/'))`. In the generated bindings, the `suspend` function becomes a Dart `Future`:

```dart
/// from: `public suspend fun thinkBeforeAnswering(): kotlin.String`
/// The returned object must be released after use, by calling the [release] method.
core$_.Future<jni$_.JString> thinkBeforeAnswering() async { /* generated */ }
```

Calling it looks like this. It is adapted from the example app, which does the same thing inside `setState` and `FutureBuilder`:

```dart
final example = Example();
final answer = await example.thinkBeforeAnswering();
print(answer.toDartString(releaseOriginal: true)); // 42
example.release();
```

Note the `@Keep` annotation. JNI looks classes and methods up **by name at runtime**, so if R8 removes or renames them in a release build, you get a `ClassNotFoundException` or `NoSuchMethodError`. The README recommends `androidx.annotation.Keep` for your own code and a ProGuard rules file for external libraries. If your app works in debug but fails in release, check this first.

## The sharp edges

### 1. Global references are a finite resource

Every Java object that comes back into Dart holds a JNI **global** reference, so `JObject`s can move between isolates and be used in async code. The jnigen lifecycle guide says there is a limit of about 50,000 global references. The Flutter docs call it a hard limit.

A native finalizer releases references when Dart's GC collects the wrapper, and the guide says that is usually enough for application code. For packages, or for code that runs in loops, it recommends releasing eagerly:

- call `.release()` when you are done with an object
- wrap short-lived objects in `using` / `releasedBy`
- pass `releaseOriginal: true` when you convert to a Dart value or cast
- prefer Java collections (`JList`, `JMap`) over Dart `List`s full of `JObject`s

If you are tracking down a `DoubleReleaseError` or `UseAfterReleaseError`, set `Jni.captureStackTraceOnRelease = true`. The error then includes the stack trace of the first release. This only works in debug mode, because it is implemented with `assert`.

### 2. Calls run on *your* thread

JNIgen calls run synchronously on the calling thread. This is the point of direct interop, but it changes how you design code:

- A slow synchronous Java method blocks the Dart isolate that called it. If the work is slow, make it a Kotlin `suspend` function (you get a `Future`), or call it from a background isolate.
- For APIs that must run on the platform thread, the Flutter docs point to `runOnPlatformThread` from `dart:ui`.
- `androidActivity(engineId)` comes with two strict rules in its API docs: call it only on the platform thread, and use the result immediately, with no `await` in between. The Activity can be destroyed during an `await`, for example on rotation. `androidApplicationContext`, in contrast, is documented as safe to store and to use from any thread.
- When you implement a Java interface in Dart, its callbacks run on the isolate that created them. If Java blocks a thread while waiting for that isolate, you can deadlock. For `void` callbacks, the threading guide suggests making them listeners with `run$async: true`, so Java doesn't wait for them.

### 3. `is` and `as` don't check the Java type

Generated wrappers are extension types whose runtime representation is always `JObject`. The jnigen docs warn that for two unrelated Java classes `Foo` and `Bar`, `x is Bar` evaluates to `true` at runtime when `x` is a `Foo`. Use the JNI-aware versions instead:

```dart
if (obj.isA(JString.type)) {
  final s = obj.as(JString.type, releaseOriginal: true);
  print(s.toDartString(releaseOriginal: true));
}
```

Also, because of Java type erasure, `isA` cannot tell `List<A>` from `List<B>`.

### 4. Platform coverage

JNIgen for Flutter supports Android, Linux and Windows. macOS is listed as "Not Yet". For an Android-only feature, that doesn't matter. A cross-platform plugin needs another binding for each of the other platforms.

## Where Pigeon fits: the preview mode

That last point is why the Flutter team also shipped **Pigeon with native interop** as a preview. You keep a single Pigeon schema. On Android (Kotlin, through JNIgen) and on iOS/macOS (Swift, through FFIgen), Pigeon generates direct bindings instead of channel code. On Windows and Linux it keeps using platform channels. You turn it on in the existing `@ConfigurePigeon` block:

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

Then run `dart run pigeon --input <file>` as usual. Pigeon generates a JNIgen config script under `tool/pigeon/`, runs it, and produces the bindings. A few points from the native interop guide:

- It needs `jnigen` 1.0.0+ and `jni` 1.1.1+ (the latter for the R8 keep rules). Flutter 3.50.0+ is strongly recommended for correct routing when an app runs several engines.
- `@TaskQueue`, `@EventChannelApi` and `@ProxyApi` are not supported with interop. Move those APIs to a separate Pigeon file that keeps using channels.
- On the Dart side you create the API with `MyApi.createWithNativeInteropApi()`. Create it lazily with `late final`, not in a constructor that runs during plugin registration: on Android that happens before JNI is initialized, and the app crashes at startup with `JNI is not initialized`.
- Unlike raw JNIgen, Pigeon handles data conversion and native object lifetimes for you.

The Flutter docs label this mode "in preview and isn't stable for production use". The team has migrated `shared_preferences` to it and is asking for feedback before recommending it as the default.

## When to use which

The Flutter docs suggest a simple rule, and here it is with the trade-offs above added:

- **Raw JNIgen:** Android-only features; wrapping a Java/Kotlin SDK or AAR; synchronous calls; moving large amounts of data. You accept manual reference management and thread awareness in return.
- **Pigeon with platform channels:** stable cross-platform plugins where call overhead doesn't matter.
- **Pigeon with native interop (preview):** you want one schema across Android and Apple platforms *and* synchronous calls, background-isolate calls or high-frequency data such as camera or audio frames. You are willing to try a preview.

## Takeaways

- As of Flutter 3.50, JNIgen and FFIgen for Objective-C are stable. You can call Android APIs from Dart synchronously, with generated, type-safe bindings and no channel code.
- The workflow is small: add `jni`/`jni_flutter` and `dev:jnigen`, write `tool/jnigen.dart` with `JniGenerator`, run it, and call the generated extension types.
- Kotlin `suspend` functions become Dart `Future`s, and overloaded Java methods get `$1`-style suffixes.
- The costs are real. Release references (`using`/`releasedBy`, `releaseOriginal`), know which thread you are on, use `isA`/`as(Type)` instead of `is`/`as`, and protect classes from R8 with `@Keep`.
- For cross-platform plugins, keep an eye on Pigeon's native interop preview. It combines the same direct calls with Pigeon's single schema.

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
