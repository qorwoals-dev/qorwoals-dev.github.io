---
title: "cross_file 0.4가 XFile을 새로 썼다: 바뀐 API, flutter test 함정, 그리고 image_picker 앱이 아직 못 올리는 이유"
tags: [flutter, dart, cross-file, plugins]
english_post: /blog/cross-file-0-4-xfile-migration-flutter/
---

사진을 고르거나, 드래그 앤 드롭을 받거나, 파일을 공유하는 Flutter 앱이라면 이미 `XFile`을 쓰고 있습니다. 이 클래스는 `package:cross_file`에서 오고, `image_picker`, `file_selector`, `camera`, `share_plus`, `file_picker`, `desktop_drop`이 이 클래스를 다시 내보내거나 이 패키지에 의존합니다. 그런데 이 패키지의 0.4 버전은 사실상 새로 쓴 것입니다. `XFile(path)`가 사라졌고, `name`은 비동기 메서드가 됐고, `mimeType`, `saveTo`, `XFile.fromData`는 삭제됐습니다. 패키지 자체도 플랫폼마다 구현이 따로 있는 federated 플러그인으로 바뀌었습니다.

0.4.0은 2026년 9월 24일에 나왔습니다. 12월 17일에 나온 0.4.1은 `dispose()`를 공통 기반 클래스로 올리고 최소 버전을 Flutter 3.44 / Dart 3.12로 높였습니다. 같은 날 `cross_file_platform_interface` 1.2.0도 나왔는데, 플랫폼 구현용 `toFilePath()`가 추가됐습니다. 대부분의 앱은 `cross_file`에 직접 의존하지 않기 때문에 이 변화를 놓치기 쉽습니다. 그러다 어느 날 `flutter pub add`가 5년 전 `image_picker`를 깔아 주면 그제야 알게 됩니다.

이 글에서는 세 가지를 다룹니다. 새 API가 어떻게 생겼는지, 어떤 테스트가 왜 깨지는지, 그리고 2026년 12월 27일 기준으로 생태계가 어디까지 따라왔는지입니다. 아래 내용은 모두 직접 실행해 봤고, 실행 환경은 바로 다음 표에 정리했습니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter | 3.50.4 stable (Dart 3.14.4), Linux x64 |
| cross_file | 0.4.1 (필요한 곳은 0.3.5+5와 비교) |
| cross_file_platform_interface / cross_file_io | 1.2.0 / 1.0.0 |
| cross_file_android / cross_file_darwin / cross_file_web | 1.0.0 / 1.1.0 / 1.1.1 (소스만 읽음, 실행 안 함) |
| image_picker / image_picker_platform_interface | 1.2.4 / 2.11.2 |
| desktop_drop | 0.9.2 |

Linux에서는 `flutter test`로 테스트를 돌렸고, `flutter build linux`로 만든 실제 바이너리도 Xvfb에서 실행했습니다. Android, iOS, macOS, 웹에서는 아무것도 실행하지 않았습니다. 이 플랫폼들에 대한 설명은 패키지 소스를 읽고 쓴 것입니다.

## 배경: 0.3은 어땠나

0.3의 `XFile`은 conditional import로 고르는 구체 클래스 하나였습니다. `dart:io`에서는 `File`을 감쌌고, 웹에서는 blob URL이나 메모리에 든 바이트를 감쌌습니다. 객체는 `XFile(path)`나 `XFile.fromData(bytes)`로 만들었습니다. 동기 `path`/`name`이 있었고, 직접 넘겨줘야 하는 선택적 `mimeType`과 `saveTo(path)`가 있었습니다. 플러그인은 플랫폼에서 받은 것을 경로나 blob으로 바꿔 이 클래스에 담아 돌려줬습니다.

이 설계는 모든 리소스에 경로가 있다고 가정합니다. 하지만 Android content URI, iOS security-scoped bookmark, 사진 라이브러리 에셋은 이 가정에 맞지 않습니다. 그래서 플러그인들은 이런 파일을 캐시 디렉터리로 복사하는 식으로 우회했습니다. 0.4는 이 가정을 버렸습니다.

## 새 모델

0.4는 세 층으로 되어 있습니다.

- `XEntity`가 기반 클래스입니다. `uri`, `exists()`, `dispose()`, `getExtension<T>()`가 있습니다.
- `XFile`과 `XDirectory`가 이를 상속합니다. `XFile`에는 읽기 API인 `readAsBytes`, `readAsString`, `openRead(start, end)`, `length()`, `lastModified()`, `name()`이 있습니다. `XDirectory.list()`는 엔티티 스트림을 돌려줍니다.
- 각각 두 종류가 있습니다. **FileSystem**(`FileSystemXFile`, `FileSystemXDirectory`)은 일반 경로용입니다. `path` getter가 추가되고, 파일 쪽에는 `writeAsBytes`도 있습니다. **ScopedStorage**(`ScopedStorageXFile`, `ScopedStorageXDirectory`)는 플랫폼이 관리하는 URI용이고, `canRead()`가 추가됩니다.

이 클래스들은 직접 I/O를 하지 않습니다. 각 클래스는 `CrossFilePlatform.instance`에서 받은 `PlatformXFile`이나 `PlatformXDirectory`를 감쌀 뿐입니다. 기본 구현은 `cross_file`의 pubspec에 정해져 있습니다. Linux와 Windows는 `cross_file_io`, Android는 `cross_file_android`, iOS와 macOS는 `cross_file_darwin`, 웹은 `cross_file_web`을 씁니다. 소스를 읽어 보면 역할이 이렇게 나뉩니다. Android와 Darwin은 파일 시스템 경로를 `CrossFileIO`에 넘기고, scoped storage는 자기 클래스로 처리합니다. 웹 구현은 scoped storage만 오버라이드하고, `cross_file_io`는 파일 시스템만 다룹니다.

이 분담이 중요한 이유가 있습니다. 플랫폼이 오버라이드하지 않은 부분은 기반 클래스의 기본 구현으로 넘어가는데, 이 기본 구현은 생성할 때 예외를 던지지 않습니다. 대신 `exists()`는 `false`, `name()`과 `length()`는 `null`을 돌려주고, 읽기는 모두 `UnsupportedError`를 던지는 객체를 만듭니다. 그래서 Linux에서 `XFile.scopedStorage(...)`를 만들면 영원히 존재하지 않는 파일이 됩니다(아래에서 확인합니다). 소스로 보면 웹에서 `XFile.fileSystem(...)`도 똑같이 동작할 텐데, 이건 실행해 보지 않았습니다.

## 0.3에서 옮겨 가기

아래 표는 0.4.0 changelog를 바탕으로 0.3.5+5와 0.4.1 소스를 대조해 확인한 것입니다.

| 0.3 | 0.4 |
|---|---|
| `XFile(path)` | `XFile.fileSystem(path: path)` 또는 `FileSystemXFile(path)` |
| `XFile.fromData(bytes, name: ...)` | 삭제. 웹: `WebScopedStorageXFileCreationParams.fromBytes` (cross_file_web 1.1.0+). 그 외: 파일로 써야 함 |
| `file.path` | 모든 `XFile`에서는 `file.uri`, `path`는 `FileSystemXFile`에만 있음 |
| `file.name` (동기 `String`) | `await file.name()` (`String?`) |
| `file.mimeType` | 삭제 |
| `file.saveTo(path)` | `FileSystemXFile.writeAsBytes`, 웹은 `WebScopedStorageXFileExtension.download` |
| `length()` → `Future<int>` | `Future<int?>` |
| `lastModified()` → `Future<DateTime>` | `Future<DateTime?>` |
| — | `exists()`, `dispose()`, `getExtension<T>()`, `XDirectory` |

이 중 세 가지는 단순한 찾아 바꾸기로 끝나지 않습니다.

**네이티브에는 메모리 기반 `XFile`이 없습니다.** 0.3에서는 생성한 바이트를 `share_plus`에 넘기거나 테스트용 가짜 파일을 만들 때 `XFile.fromData`를 썼습니다. 0.4에서는 `dart:io` 환경에서 바이트를 `XFile`로 만들려면 디스크에 써야 합니다. 제가 쓴 헬퍼와, 어떤 종류의 `XFile`에도 쓸 수 있는 `describe` 함수입니다.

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

실제 앱이라면 `path_provider`의 임시 디렉터리에 쓰고, 다 쓰면 지우는 편이 낫습니다. `writeAsBytes`는 새 `XFile`(`FileSystemXFile`이 아니라 `XFile` 타입)을 돌려주니 반환값을 쓰세요. 여기서 `writeAsBytes`는 호출한 객체를 바꾸지 않습니다.

**`name()`은 비동기이고 nullable입니다.** 위젯 트리의 `Text(file.name)`은 전부 `FutureBuilder`로 감싸거나 이름을 미리 읽어 두어야 합니다. Linux에서는 존재하지 않는 파일에도 `name()`이 base name을 돌려줬습니다. 이는 이 경우 null을 돌려준다는 문서 주석과 어긋납니다. 그러니 존재 여부는 `name()`에 기대지 말고 `exists()`로 직접 확인하세요.

**`XFile`은 이제 `abstract base class`입니다.** `class FakeXFile implements XFile`을 더는 쓸 수 없습니다. analyzer가 `invalid_use_of_type_outside_library`와 `subtype_of_base_or_final_is_not_base_final_or_sealed`를 보고합니다. 0.3 시절 손으로 만든 `XFile` fake는 컴파일되지 않습니다. 테스트에서는 실제 임시 파일을 쓰거나, 아래처럼 플랫폼을 바꿔 끼우세요.

## flutter test 함정

이번 실험에서 가장 의외였던 부분입니다. `cross_file_io`는 `dartPluginClass`(`CrossFileIO`)로 자신을 등록합니다. Flutter 도구는 앱을 빌드할 때 Dart 플러그인 registrant를 생성하고, 그 안에서 이런 클래스를 호출합니다. 그런데 `flutter test`는 그 registrant를 실행하지 않습니다. 제 `flutter test` 실행에서는 `CrossFilePlatform.instance`가 `null`이었고, 첫 `XFile.fileSystem(...)` 호출이 다음 assert에 걸렸습니다(메시지 발췌).

```text
'CrossFilePlatform.instance != null': A platform implementation for `cross_file` has not been set. Please ensure that an implementation of `CrossFilePlatform` has been set to `CrossFilePlatform.instance` before use. For unit testing, `CrossFilePlatform.instance` can be set with your own test implementation.
```

해결책은 `setUpAll(CrossFileIO.registerWith)` 한 줄입니다. 다만 이를 위해 `package:cross_file_io`를 import해야 하므로 pubspec에 직접 추가하세요. 그러지 않으면 `depend_on_referenced_packages` lint가 경고하고, 전이 의존성에 기대는 셈이 됩니다. fake 플랫폼을 만든다면 `cross_file_platform_interface`도 마찬가지입니다. 최종 의존성은 이렇습니다.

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

테스트 파일입니다. I/O 경로, 없는 파일, Linux의 scoped storage, 디렉터리 목록, dispose 후 사용, fake 플랫폼을 다룹니다.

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

`flutter test` 출력입니다.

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

출력에서 볼 점은 다음과 같습니다.

- `openRead(7, 17)`은 `File.openRead`와 같은 범위 규칙(start 포함, end 제외)을 씁니다. `XFile` 래퍼는 인자 검사를 하나 더 합니다. `start`가 음수이거나 `end`가 `start`보다 크지 않으면, 플랫폼을 부르기 전에 `RangeError`를 던집니다.
- 없는 파일이어도 메타데이터 조회는 예외를 던지지 않습니다. `length()`와 `lastModified()`는 `FileSystemException`을 잡아서 `null`을 돌려주고, 예외는 읽을 때만 납니다.
- `getExtension<IOFileSystemXFileExtension>()`으로 내부의 `dart:io` `File`을 꺼낼 수 있습니다. `File` API가 필요할 때 추상화 밖으로 나가는 공식 통로입니다. 현재 플랫폼이 그 extension을 제공하지 않으면 `null`을 돌려주므로, 이렇게 짠 코드는 모든 플랫폼에서 컴파일됩니다.
- fake 플랫폼은 `final class _NoFilesPlatform extends CrossFilePlatform {}` 한 줄이면 됩니다. `CrossFilePlatform`이 `abstract base class`이므로 하위 클래스는 `base`, `final`, `sealed` 중 하나여야 합니다. "리소스 없음" 기본 구현을 그대로 물려받기 때문에 에러 경로를 테스트하기 좋습니다.

## dispose(), 그리고 debug와 release

0.4.1에서 추가된 것 중 가장 잊기 쉬운 것이 `dispose()`입니다. `dart:io`에서는 아무 일도 하지 않습니다. 기반 클래스의 `PlatformXEntity.dispose()`가 비어 있기 때문입니다. Darwin에서는 security-scoped 구현이 `stopAccessingSecurityScopedResource()`를 호출합니다. 웹에서는 `XFile`이 직접 만든 blob URL이면 그 URL을 revoke합니다. cross_file_darwin 1.1.0과 cross_file_web 1.1.1은 직접 dispose하면 `Finalizer` 콜백도 떼어 내서, GC가 접근 권한을 한 번 더 회수하지 못하게 합니다. `XEntity` 문서 주석은 일부 플랫폼에서 dispose하면 같은 URI를 가리키는 새 인스턴스라도 `uri` 뒤의 리소스에 접근하지 못하게 될 수 있다고 경고합니다.

dispose 후 사용을 막는 장치는 `assert`뿐입니다. 같은 앱을 debug와 release로 빌드해 Linux에서 실행해 봤습니다.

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

출력에서 두 가지를 알 수 있습니다. 실제 앱에서는 registrant가 `CrossFileIO`를 제대로 설치합니다. 생성된 `dart_plugin_registrant.dart`가 Linux와 Windows용으로 `CrossFileIO.registerWith()`를 호출합니다. 그리고 release 모드의 Linux에서는 dispose한 `XFile`도 에러 없이 계속 동작합니다. 즉 `dispose()`를 빠뜨리거나 너무 일찍 불러도 데스크톱 테스트에서는 드러나지 않습니다. 정작 문제가 되는 iOS와 웹에서는 dispose한 `XFile`을 다시 읽으면 리소스 접근을 잃을 수 있고, release 빌드에서는 이를 검사하는 장치가 없습니다. `dispose()`는 스트림을 닫듯 다루세요. 패키지 README처럼 `try`/`finally` 안에 두는 것이 좋습니다.

## 생태계 현황 (2026년 12월 27일)

마이그레이션이 가능한지는 여기서 결정됩니다. 오늘 기준 최신 `image_picker_platform_interface`(2.11.2)는 `cross_file: ^0.3.1+1`을 요구합니다. `file_selector_platform_interface` 2.7.0, `camera_platform_interface` 2.15.1, `share_plus` 13.3.1, `file_picker` 13.6.3도 모두 0.3에 머물러 있습니다. `desktop_drop`은 10월 16일에 나온 0.9.0부터 0.4로 넘어갔습니다. Dart 패키지 그래프에서는 `cross_file` 버전을 하나만 고를 수 있으니 결과는 이렇습니다.

```text
$ flutter pub add image_picker:1.2.4 cross_file:^0.4.1
Because image_picker >=1.2.0 depends on image_picker_platform_interface ^2.11.0 which depends on cross_file ^0.3.1+1, image_picker >=1.2.0 requires cross_file ^0.3.1+1.
So, because conflict depends on both image_picker 1.2.4 and cross_file ^0.4.1, version solving failed.

$ flutter pub add image_picker:1.2.4 desktop_drop:0.9.2
Because desktop_drop >=0.9.0 depends on cross_file ^0.4.0 and image_picker_platform_interface >=2.2.0 depends on cross_file ^0.3.1+1, desktop_drop >=0.9.0 is incompatible with image_picker_platform_interface >=2.2.0.
And because image_picker >=1.2.0 depends on image_picker_platform_interface ^2.11.0, desktop_drop >=0.9.0 is incompatible with image_picker >=1.2.0.
So, because conflict depends on both image_picker 1.2.4 and desktop_drop 0.9.2, version solving failed.
```

(`conflict`는 제 테스트 프로젝트 이름입니다.) 이렇게 명시적으로 실패하면 차라리 다행입니다. 버전을 지정하지 않으면 pub은 아무 말 없이 버전을 되돌립니다.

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

`image_picker` 0.8.1+4는 2021년 7월에 나온 버전입니다. 이 버전은 `image_picker_platform_interface` 2.1.0(2021년 4월)을 허용하는데, 2.1.0은 `cross_file`에 아예 의존하지 않습니다. `cross_file` 제약은 2.2.0부터 생겼습니다. 그래서 pub이 이 조합을 고를 수 있습니다. 이 버전에는 `pickImage`도 없고 `XFile`도 내보내지 않습니다. 그래서 요즘 `image_picker`용으로 짠 코드는 `'XFile' isn't a type`과 `The method 'pickImage' isn't defined for the type 'ImagePicker'`로 실패합니다. 단서라고는 "(1.2.4 available)" 표시와, 실제(dry-run이 아닌) `pub add` 끝에 나오는 일반적인 "packages have newer versions incompatible with dependency constraints" 한 줄뿐이었습니다. `desktop_drop` 쪽은 더 조용합니다. 0.8.4는 최근 버전이고 잘 동작합니다. 그저 옛 API에 머물러 있을 뿐입니다.

## 트레이드오프와 권장 사항

위 실행 결과를 바탕으로 한 개인 의견입니다.

- **대부분의 앱은 기다리는 게 맞습니다.** 1st-party picker, camera, selector 플러그인 중 하나라도 쓴다면, 그 플랫폼 인터페이스들이 올라오기 전에는 `cross_file` 0.4로 갈 수 없습니다. `pubspec.yaml`에 `image_picker: ^1.2.4` 같은 제약을 명시해서, 다른 제약 때문에 pub이 2021년 버전으로 돌아가는 일을 막으세요. 파일 관련 패키지를 추가한 뒤에는 `flutter pub outdated`를 돌려 보세요.
- **옮길 수 있다면**(예를 들어 `desktop_drop`만 쓰고 picker 계열은 안 쓰는 데스크톱 앱이라면) 새 설계가 낫습니다. Android content URI 같은 플랫폼 관리 리소스가 자기 타입(`ScopedStorageXFile`)을 가지므로, 플러그인이 먼저 캐시 디렉터리로 복사할 필요가 없습니다. `XDirectory`로 사용자가 허용한 폴더를 탐색할 수 있습니다. `dispose()` 덕분에 0.3에서는 암묵적으로 처리되거나 아예 다뤄지지 않던 접근 수명을 직접 관리할 수 있습니다.
- **테스트는 지금부터 준비하세요.** 0.3에서도 손으로 만든 `XFile` fake를 그만두고 실제 임시 파일을 쓸 수 있습니다. 그렇게 해 두면 0.4로 넘어갈 때 fake를 다시 짤 필요 없이 `setUpAll(CrossFileIO.registerWith)`만 추가하면 됩니다.
- **존재 확인을 `name()`에 맡기지 말고, dispose 버그를 release 빌드로 잡으려 하지 마세요.** 둘 다 데스크톱에서는 API 계약보다 느슨하게 동작합니다.

## 정리

- `cross_file` 0.4는 `XFile`을 파일 시스템 타입과 scoped storage 타입으로 나누고, 그 뒤에 플랫폼별 federated 패키지를 둡니다. 0.4.1은 공통 기반 클래스에 `dispose()`를 추가했습니다.
- `XFile(path)`, `fromData`, `mimeType`, `saveTo`, 동기 `name`/`path`가 사라졌습니다. 네이티브에서 바이트를 `XFile`로 만들려면 파일을 거쳐야 합니다.
- `flutter test`에는 `CrossFilePlatform`이 등록되어 있지 않습니다. `setUpAll`에서 `CrossFileIO.registerWith()`를 부르고, `cross_file_io`를 직접 의존성에 추가하세요.
- dispose 후 사용은 `assert`로만 잡힙니다. Linux release 빌드에서는 아무 문제 없이 지나갔습니다.
- 2026년 12월 27일 기준 image_picker / file_selector / camera / share_plus / file_picker 계열은 아직 0.3을 요구합니다. 0.4 패키지를 섞으면 의존성 해결이 실패하거나, 조용히 다운그레이드됩니다.

## 참고 자료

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
