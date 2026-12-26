---
title: "cross_file 0.4 rewrites XFile: the new API, the flutter test trap, and why image_picker apps can't upgrade yet"
tags: [flutter, dart, cross-file, plugins]
---

If your Flutter app picks photos, accepts drag-and-drop, or shares files, it already uses `XFile`. The class comes from `package:cross_file`, and `image_picker`, `file_selector`, `camera`, `share_plus`, `file_picker` and `desktop_drop` re-export it or depend on it. Version 0.4 of that package is a rewrite. `XFile(path)` is gone. `name` is now an async method. `mimeType`, `saveTo` and `XFile.fromData` were removed. The package itself is now a federated plugin with a separate implementation for each platform.

0.4.0 came out on September 24, 2026. 0.4.1, published on December 17, moved `dispose()` to a shared base class and raised the minimum to Flutter 3.44 / Dart 3.12. On the same day, `cross_file_platform_interface` 1.2.0 added `toFilePath()` for platform implementations. The update is easy to miss because most apps never depend on `cross_file` directly. You notice it the day `flutter pub add` hands you a five-year-old `image_picker`.

This post covers three things: what the new API looks like, which tests break and why, and where the ecosystem stands on December 27, 2026. I ran everything below; the setup is listed next.

## Versions used

| Component | Version |
|---|---|
| Flutter | 3.50.4 stable (Dart 3.14.4), Linux x64 |
| cross_file | 0.4.1 (compared with 0.3.5+5 where noted) |
| cross_file_platform_interface / cross_file_io | 1.2.0 / 1.0.0 |
| cross_file_android / cross_file_darwin / cross_file_web | 1.0.0 / 1.1.0 / 1.1.1 (source read, not run) |
| image_picker / image_picker_platform_interface | 1.2.4 / 2.11.2 |
| desktop_drop | 0.9.2 |

The Linux runs used `flutter test` and a real `flutter build linux` binary under Xvfb. I didn't run anything on Android, iOS, macOS or the web. When I describe those platforms, I'm going by the package sources.

## Background: what 0.3 was

In 0.3, `XFile` was one concrete class, chosen by conditional import. On `dart:io` it wrapped a `File`. On the web it wrapped a blob URL or bytes held in memory. You built one with `XFile(path)` or `XFile.fromData(bytes)`. It had a synchronous `path` and `name`, an optional `mimeType` that you had to pass in yourself, and `saveTo(path)`. Each plugin turned whatever the platform gave it into a path or a blob and handed you the result.

That design assumed every resource has a path. Android content URIs, iOS security-scoped bookmarks and photo-library assets don't fit that assumption. Plugins worked around it by copying such files into a cache directory. 0.4 drops the assumption.

## The new model

0.4 has three layers:

- `XEntity` is the base class. It has `uri`, `exists()`, `dispose()` and `getExtension<T>()`.
- `XFile` and `XDirectory` extend it. `XFile` reads: `readAsBytes`, `readAsString`, `openRead(start, end)`, `length()`, `lastModified()` and `name()`. `XDirectory.list()` returns a stream of entities.
- Each one comes in two flavours. **FileSystem** (`FileSystemXFile`, `FileSystemXDirectory`) is for ordinary paths. It adds a `path` getter, and the file version also has `writeAsBytes`. **ScopedStorage** (`ScopedStorageXFile`, `ScopedStorageXDirectory`) is for URIs that the platform controls. It adds `canRead()`.

None of these classes does any I/O itself. Each wraps a `PlatformXFile` or `PlatformXDirectory`, which it gets from `CrossFilePlatform.instance`. The default implementations are listed in `cross_file`'s pubspec. `cross_file_io` is used on Linux and Windows, `cross_file_android` on Android, `cross_file_darwin` on iOS and macOS, and `cross_file_web` on the web. Reading their sources shows how the work is split. Android and Darwin send file-system paths to `CrossFileIO` and add their own scoped-storage classes. The web implementation only overrides scoped storage. `cross_file_io` only does file system.

That split matters, because each platform falls back to the base class for anything it doesn't override. The base class does not throw on creation. It returns an object for which `exists()` is `false`, `name()` and `length()` are `null`, and every read throws `UnsupportedError`. On Linux that means `XFile.scopedStorage(...)` gives you a file that is never there (shown below). Going by the source, `XFile.fileSystem(...)` on the web behaves the same way. I haven't run that.

## Migrating from 0.3

This table is based on the 0.4.0 changelog and checked against the 0.3.5+5 and 0.4.1 sources:

| 0.3 | 0.4 |
|---|---|
| `XFile(path)` | `XFile.fileSystem(path: path)` or `FileSystemXFile(path)` |
| `XFile.fromData(bytes, name: ...)` | Removed. Web: `WebScopedStorageXFileCreationParams.fromBytes` (cross_file_web 1.1.0+). Elsewhere: write a file. |
| `file.path` | `file.uri` on any `XFile`; `path` only on `FileSystemXFile` |
| `file.name` (sync `String`) | `await file.name()` (`String?`) |
| `file.mimeType` | Removed |
| `file.saveTo(path)` | `FileSystemXFile.writeAsBytes`; web: `WebScopedStorageXFileExtension.download` |
| `length()` → `Future<int>` | `Future<int?>` |
| `lastModified()` → `Future<DateTime>` | `Future<DateTime?>` |
| — | `exists()`, `dispose()`, `getExtension<T>()`, `XDirectory` |

Three changes need more than search and replace.

**There is no in-memory `XFile` on native platforms.** In 0.3, apps used `XFile.fromData` to hand generated bytes to `share_plus`, or to build fake files in tests. In 0.4 the only way to make bytes into an `XFile` on `dart:io` is to write them to disk. Here's the helper I used, with a `describe` function that works for any kind of `XFile`:

```dart
import 'dart:io';
import 'dart:typed_data';

import 'package:cross_file/cross_file.dart';

/// Replaces cross_file 0.3's `XFile.fromData(bytes, name: ...)` on
/// dart:io platforms: 0.4 has no in-memory XFile outside the web.
Future<XFile> writeTempXFile(Uint8List bytes, String name) async {
  final Directory dir = await Directory.systemTemp.createTemp('xfile_');
  final target = FileSystemXFile('${dir.path}${Platform.pathSeparator}$name');
  return target.writeAsBytes(bytes);
}

/// One-line summary that works for every kind of XFile.
Future<String> describe(XFile file) async {
  final String? name = await file.name(); // was a sync getter in 0.3
  final int? length = await file.length();
  final String kind = switch (file) {
    FileSystemXFile(:final path) => 'file system, path=$path',
    ScopedStorageXFile() => 'scoped storage, uri=${file.uri}',
    _ => 'other, uri=${file.uri}',
  };
  return '$name ($length bytes, $kind)';
}
```

In a real app you'd probably write into `path_provider`'s temporary directory and delete the file when you're done. `writeAsBytes` returns a new `XFile` (typed as `XFile`, not `FileSystemXFile`), so use the returned value. Here `writeAsBytes` doesn't modify the receiver.

**`name()` is async and nullable.** Every `Text(file.name)` in your widget tree now needs a `FutureBuilder`, or the name loaded ahead of time. On Linux, `name()` returned the base name even for a file that doesn't exist. That contradicts the doc comment, which says it returns null in that case. So check `exists()` yourself; don't rely on `name()` for this.

**`XFile` is now an `abstract base class`.** You can't write `class FakeXFile implements XFile` any more. The analyzer reports `invalid_use_of_type_outside_library` and `subtype_of_base_or_final_is_not_base_final_or_sealed`. Hand-written test fakes of `XFile` from 0.3 don't compile. In tests, use real temporary files, or replace the platform (see below).

## The flutter test trap

Here's the surprise from this experiment. `cross_file_io` registers itself through a `dartPluginClass` (`CrossFileIO`). The Flutter tool calls such classes from the Dart plugin registrant it generates when it builds an app. `flutter test` doesn't run that registrant. In my `flutter test` run, `CrossFilePlatform.instance` was `null`, and the first `XFile.fileSystem(...)` failed this assert (message excerpt):

```text
'CrossFilePlatform.instance != null': A platform implementation for `cross_file` has not been set. Please ensure that an implementation of `CrossFilePlatform` has been set to `CrossFilePlatform.instance` before use. For unit testing, `CrossFilePlatform.instance` can be set with your own test implementation.
```

The fix is one line, `setUpAll(CrossFileIO.registerWith)`. But you have to import `package:cross_file_io` for it, so add it to your pubspec. Otherwise the `depend_on_referenced_packages` lint complains, and you'd be relying on a transitive dependency. The same applies to `cross_file_platform_interface` if you write a fake platform. Here are the dependencies I ended up with:

```yaml
dependencies:
  cross_file: ^0.4.1
  cross_file_io: ^1.0.0
  flutter:
    sdk: flutter
  material_ui: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  cross_file_platform_interface: ^1.2.0
```

And here is the test file. It covers the I/O path, a missing file, scoped storage on Linux, directory listing, use after dispose, and a fake platform:

```dart
// ignore_for_file: avoid_print

import 'dart:convert';
import 'dart:io';
import 'dart:typed_data';

import 'package:cross_file/cross_file.dart';
import 'package:cross_file_io/cross_file_io.dart';
import 'package:cross_file_platform_interface/cross_file_platform_interface.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:xf_demo/xfile_helpers.dart';

void main() {
  group('with the dart:io implementation', () {
    // flutter test does not run the plugin registrant, so do it by hand.
    setUpAll(CrossFileIO.registerWith);

    test('write, read, describe', () async {
      final bytes = Uint8List.fromList(utf8.encode('hello, cross_file 0.4'));
      final XFile file = await writeTempXFile(bytes, 'note.txt');
      try {
        print(await describe(file));
        print('uri: ${file.uri}');
        print('range 7..17: ${utf8.decode(await file.openRead(7, 17).single)}');
        final io = file.getExtension<IOFileSystemXFileExtension>();
        print('extension: ${io.runtimeType}, file: ${io?.file.runtimeType}');
      } finally {
        await file.dispose();
      }
    });

    test('a missing file', () async {
      final file = XFile.fileSystem(path: '/no/such/dir/missing.txt');
      print('exists: ${await file.exists()}');
      print('name: ${await file.name()}');
      print('length: ${await file.length()}');
      print('lastModified: ${await file.lastModified()}');
      await expectLater(file.readAsString(), throwsA(isA<FileSystemException>()));
    });

    test('scoped storage is not implemented by cross_file_io', () async {
      final file = XFile.scopedStorage(uri: Uri.file('pubspec.yaml').toString());
      print('${file.runtimeType}: exists=${await file.exists()}');
      await expectLater(file.readAsString(), throwsUnsupportedError);
    });

    test('list a directory', () async {
      final Directory tmp = await Directory.systemTemp.createTemp('xdir_');
      File('${tmp.path}/a.txt').writeAsStringSync('a');
      Directory('${tmp.path}/sub').createSync();
      final dir = XDirectory.fileSystem(path: tmp.path);
      final List<String> kinds = await dir
          .list()
          .asyncMap((XEntity e) async => switch (e) {
                XFile() => 'file ${await e.name()}',
                XDirectory() => 'dir  ${e.uri.split('/').where((s) => s.isNotEmpty).last}',
                _ => 'other',
              })
          .toList();
      print((kinds..sort()).join('\n'));
      await dir.dispose();
    });

    test('use after dispose', () async {
      final XFile file = await writeTempXFile(Uint8List(3), 'x.bin');
      await file.dispose();
      await file.dispose(); // second call returns the same future
      await expectLater(file.length(), throwsA(isA<AssertionError>()));
      print('length() after dispose -> AssertionError (debug/test only)');
    });
  });

  group('with a fake platform', () {
    setUp(() => CrossFilePlatform.instance = _NoFilesPlatform());
    tearDown(() => CrossFilePlatform.instance = null);

    test('the base class defaults', () async {
      final file = XFile.fileSystem(path: 'anything.txt');
      print('exists: ${await file.exists()}, name: ${await file.name()}');
      await expectLater(file.readAsBytes(), throwsUnsupportedError);
    });
  });
}

// CrossFilePlatform is an `abstract base class`, so a subclass in another
// library must itself be base, final or sealed.
final class _NoFilesPlatform extends CrossFilePlatform {}
```

Output of `flutter test`:

```text
00:00 +0: with the dart:io implementation (setUpAll)
00:00 +0: with the dart:io implementation write, read, describe
note.txt (21 bytes, file system, path=/tmp/xfile_RCKUNZ/note.txt)
uri: file:///tmp/xfile_RCKUNZ/note.txt
range 7..17: cross_file
extension: IOFileSystemXFile, file: _File
00:00 +1: with the dart:io implementation a missing file
exists: false
name: missing.txt
length: null
lastModified: null
00:00 +2: with the dart:io implementation scoped storage is not implemented by cross_file_io
ScopedStorageXFile: exists=false
00:00 +3: with the dart:io implementation list a directory
dir  sub
file a.txt
00:00 +4: with the dart:io implementation use after dispose
length() after dispose -> AssertionError (debug/test only)
00:00 +5: with the dart:io implementation (tearDownAll)
00:00 +5: with a fake platform the base class defaults
exists: false, name: null
00:00 +6: All tests passed!
```

Notes on the output:

- `openRead(7, 17)` uses the same start-inclusive, end-exclusive range as `File.openRead`. The `XFile` wrapper adds argument checks: a negative `start`, or an `end` that isn't greater than `start`, throws `RangeError` before the platform is called.
- A missing file doesn't throw on metadata. `length()` and `lastModified()` catch the `FileSystemException` and return `null`. Only the read throws.
- `getExtension<IOFileSystemXFileExtension>()` gives you the underlying `dart:io` `File`. This is the supported way out of the abstraction when you need `File` APIs. `getExtension` returns `null` if the current platform doesn't provide that extension, so code written this way still compiles everywhere.
- The fake platform is just `final class _NoFilesPlatform extends CrossFilePlatform {}`. Since `CrossFilePlatform` is an `abstract base class`, the subclass has to be `base`, `final` or `sealed`. It inherits the "no resource" defaults, which makes it handy for testing your error paths.

## dispose(), debug and release

`dispose()` is the 0.4.1 addition you're most likely to forget. On `dart:io` it does nothing: the base `PlatformXEntity.dispose()` is empty. On Darwin, the security-scoped implementation calls `stopAccessingSecurityScopedResource()`. On the web, it revokes the blob URL if the `XFile` created that URL itself. cross_file_darwin 1.1.0 and cross_file_web 1.1.1 also take the `Finalizer` callback off when you dispose by hand, so garbage collection can't revoke access a second time. The `XEntity` doc comment warns that on some platforms, disposing can remove access to the resource behind `uri`, even for a new instance that points to the same URI.

The protection against use after dispose is an `assert`. I built the same app in debug and in release mode and ran it on Linux:

```dart
import 'dart:io';

import 'package:cross_file/cross_file.dart';
import 'package:flutter/foundation.dart';
import 'package:flutter/widgets.dart';

import 'xfile_helpers.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  debugPrint('mode: ${kReleaseMode ? 'release' : 'debug'}');
  debugPrint('implementation: ${CrossFile.implementation.runtimeType}');

  final XFile file = await writeTempXFile(Uint8List.fromList([1, 2, 3]), 'a.bin');
  debugPrint(await describe(file));
  await file.dispose();
  try {
    debugPrint('length after dispose: ${await file.length()}');
  } on AssertionError {
    debugPrint('length after dispose: AssertionError');
  }
  exit(0);
}
```

```text
mode: debug
implementation: CrossFileIO
a.bin (3 bytes, file system, path=/tmp/xfile_GRCTOG/a.bin)
length after dispose: AssertionError
mode: release
implementation: CrossFileIO
a.bin (3 bytes, file system, path=/tmp/xfile_OFUUYJ/a.bin)
length after dispose: 3
```

The output shows two things. In a real app the registrant does install `CrossFileIO`; the generated `dart_plugin_registrant.dart` calls `CrossFileIO.registerWith()` for Linux and Windows. And in release mode a disposed `XFile` keeps working on Linux, with no error at all. So a missing `dispose()`, or an extra one, won't show up when you test on desktop. Where it matters, on iOS and on the web, a disposed `XFile` that is read again may lose access to its resource, and in release builds nothing checks for that. Treat `dispose()` like closing a stream: put it in `try`/`finally`, as the package README does.

## Where the ecosystem stands (December 27, 2026)

This decides whether you can migrate at all. As of today, the newest `image_picker_platform_interface` (2.11.2) requires `cross_file: ^0.3.1+1`. The same goes for `file_selector_platform_interface` 2.7.0, `camera_platform_interface` 2.15.1, `share_plus` 13.3.1 and `file_picker` 13.6.3, all 0.3. `desktop_drop` moved to 0.4 in 0.9.0, on October 16. A Dart package can resolve to only one version of `cross_file`, so:

```text
$ flutter pub add image_picker:1.2.4 cross_file:^0.4.1
Because image_picker >=1.2.0 depends on image_picker_platform_interface ^2.11.0 which depends on cross_file ^0.3.1+1, image_picker >=1.2.0 requires cross_file ^0.3.1+1.
So, because conflict depends on both image_picker 1.2.4 and cross_file ^0.4.1, version solving failed.

$ flutter pub add image_picker:1.2.4 desktop_drop:0.9.2
Because desktop_drop >=0.9.0 depends on cross_file ^0.4.0 and image_picker_platform_interface >=2.2.0 depends on cross_file ^0.3.1+1, desktop_drop >=0.9.0 is incompatible with image_picker_platform_interface >=2.2.0.
And because image_picker >=1.2.0 depends on image_picker_platform_interface ^2.11.0, desktop_drop >=0.9.0 is incompatible with image_picker >=1.2.0.
So, because conflict depends on both image_picker 1.2.4 and desktop_drop 0.9.2, version solving failed.
```

(`conflict` is the name of my test project.) An explicit failure is the good outcome. When you don't give a version, pub backtracks without telling you:

```text
# In a project that already depends on cross_file ^0.4.1:
$ flutter pub add image_picker --dry-run
+ image_picker 0.8.1+4 (1.2.4 available)
+ image_picker_for_web 2.0.0 (3.1.1 available)
+ image_picker_platform_interface 2.1.0 (2.11.2 available)

# In a project that already depends on image_picker ^1.2.4:
$ flutter pub add desktop_drop --dry-run
+ desktop_drop 0.8.4 (0.9.2 available)
```

`image_picker` 0.8.1+4 was published in July 2021. It allows `image_picker_platform_interface` 2.1.0 (April 2021), which doesn't depend on `cross_file` at all; the `cross_file` constraint only arrived in 2.2.0. So pub can use it. It has no `pickImage` and doesn't export `XFile`, so code written for current `image_picker` fails with `'XFile' isn't a type` and `The method 'pickImage' isn't defined for the type 'ImagePicker'`. The only hints were the "(1.2.4 available)" note and the generic "packages have newer versions incompatible with dependency constraints" line at the end of the real (non-dry-run) `pub add`. The `desktop_drop` case is quieter still: 0.8.4 is recent and works, it's just on the old API.

## Trade-offs and recommendations

My opinions, based on the runs above:

- **Most apps should wait.** If you use any of the first-party picker, camera or selector plugins, you can't move to `cross_file` 0.4 until their platform interfaces do. Pin `image_picker: ^1.2.4` (and similar) explicitly in `pubspec.yaml`, so a constraint elsewhere can't push pub back to 2021. Run `flutter pub outdated` after adding any file-related package.
- **If you can move** (for example, a desktop app that uses `desktop_drop` and nothing from the picker family), the new design is better. Platform-controlled resources such as Android content URIs get their own type (`ScopedStorageXFile`), so a plugin doesn't have to copy them into a cache directory first. `XDirectory` lets you browse a folder the user granted. And `dispose()` gives you explicit control over access lifetimes that 0.3 handled implicitly or not at all.
- **Get your tests ready now.** Even on 0.3, you can stop hand-writing `XFile` fakes and use real temp files. Then the move to 0.4 is a matter of adding `setUpAll(CrossFileIO.registerWith)`, not rewriting your fakes.
- **Don't trust `name()` for existence checks, or release builds for dispose bugs.** Both behave more leniently on desktop than the API contract suggests.

## Takeaways

- `cross_file` 0.4 splits `XFile` into file-system and scoped-storage types behind federated platform packages. 0.4.1 added `dispose()` on the shared base class.
- `XFile(path)`, `fromData`, `mimeType`, `saveTo` and the sync `name`/`path` are gone. On native platforms, bytes have to go through a file.
- `flutter test` has no `CrossFilePlatform` registered. Call `CrossFileIO.registerWith()` in `setUpAll`, and depend on `cross_file_io` directly.
- Use after dispose is caught only by an `assert`. In release builds it went unnoticed on Linux.
- As of December 27, 2026, the image_picker / file_selector / camera / share_plus / file_picker family still requires 0.3. Mixing in a 0.4 package either fails to resolve or quietly downgrades.

## References

- https://pub.dev/packages/cross_file/changelog
- https://pub.dev/packages/cross_file
- https://pub.dev/documentation/cross_file/latest/
- https://pub.dev/packages/cross_file_platform_interface/changelog
- https://pub.dev/packages/cross_file_io
- https://pub.dev/packages/cross_file_darwin/changelog
- https://pub.dev/packages/cross_file_web/changelog
- https://pub.dev/packages/image_picker_platform_interface
- https://pub.dev/packages/desktop_drop/changelog
- https://docs.flutter.dev/packages-and-plugins/developing-packages
- https://dart.dev/language/class-modifiers
- https://dart.dev/tools/pub/cmd/pub-outdated
