---
title: "Dart 3.15에서 `dart:html`이 기본으로 막힌다: `--no-deprecated-js-interop`로 Flutter 웹 앱을 지금 점검하기"
tags: [flutter, dart, flutter-web, js-interop]
english_post: /blog/dart-3-15-deprecated-js-interop-flutter-web-audit/
---

레거시 웹 라이브러리(`dart:html`, `dart:js`, `dart:js_util`, `package:js` 등)는 Dart 3.7부터 deprecated 상태였고, WebAssembly에서는 처음부터 동작하지 않았습니다. 그래도 지금까지는 analyzer 힌트가 뜨는 정도였습니다. 이제 그게 달라집니다. Dart 3.15 changelog에 따르면 두 JavaScript 컴파일러(dart2js와 dartdevc)가 이 라이브러리들을 기본으로 거부합니다. Dart 3.15는 아직 stable이 아니지만 Flutter beta 채널에는 이미 들어가 있습니다. 그리고 현재 stable인 Dart 3.14에서도 같은 검사를 플래그로 켤 수 있습니다.

컴파일 에러는 바로 눈에 띄니 오히려 다루기 쉽습니다. 알아채기 어려운 건 변경의 나머지 절반입니다. `if (dart.library.html)` 같은 조건부 import가 이제 `false`로 평가됩니다. 그래서 브라우저 구현을 고르던 코드가 아무 말 없이 stub을 고릅니다. 작은 Flutter 앱을 만들어 보니, 빌드 때는 경고 하나 없다가 프로덕션에서 런타임 실패로 나타났습니다. 이 글에서는 무엇이 바뀌는지, stable과 beta에서 실제로 무엇을 확인했는지, 그리고 기본값이 바뀌기 전에 두 종류의 문제를 어떻게 찾아내는지 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), 2026-12-10 릴리스 |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta), 2026-12-12 UTC 배포 |
| `package:web` | 1.1.2 |
| 브라우저 | Playwright의 Chromium headless shell, Linux x64 |

Dart 3.15는 아직 beta입니다. changelog의 해당 섹션 제목도 "Released on: Unreleased"라서, 아래 내용은 stable 출시 전에 바뀔 수 있습니다. Dart 3.15 stable 출시일은 공지된 것을 찾지 못했고, 이 글에서 추측하지도 않습니다.

## 배경: 선택에서 기본값으로

2026년 11월 11일 Dart 3.14 발표에서 `dart compile js`와 ddc에 `--no-deprecated-js-interop` 플래그가 추가되었고, Flutter 3.50의 `flutter build web`에도 들어갔습니다. 이 플래그를 켜면 다음과 같이 동작합니다.

- `dart:html`, `dart:html_common`, `dart:indexed_db`, `dart:js`, `dart:js_util`, `dart:svg`, `dart:web_audio`, `dart:web_gl`을 import하면 컴파일 에러가 납니다. `package:js`처럼 이 라이브러리를 쓰는 패키지를 직접 또는 전이적으로 import해도 마찬가지입니다.
- 대응하는 `dart.library.*` 환경 조건이 조건부 import와 `bool.fromEnvironment` 양쪽에서 `false`가 됩니다.
- dart2js는 어떤 패키지가 그 라이브러리를 끌어왔는지 보여 주는 최단 경로 import 트리를 중복 없이 출력합니다.

Dart 3.15 changelog는 두 컴파일러에서 이 동작을 기본값으로 만들고, 반대 플래그 `--deprecated-js-interop`를 일시적인 복귀 수단으로 추가합니다. changelog에 따르면 이 플래그는 "Dart 4.0.0에서 제거될" 예정입니다. `dart compile wasm`은 원래부터 이 라이브러리들을 거부했고, 두 플래그 모두 받지 않습니다.

Flutter 3.50.3에서는 이 플래그가 일반 도움말에 숨겨져 있습니다. `flutter build web -h -v`로 보면 나오고, `flutter run -h -v`와 `flutter test -h -v`에도 있습니다. beta의 도움말에는 한 줄이 더 붙어 있습니다. "If not specified, the Dart compiler default is used. Has no effect when compiling to WebAssembly."

## 조용한 실패: 조건부 import

Flutter 웹 코드에서 흔한 패턴입니다. 조건부 export 뒤에 둔 "파일 다운로드" 헬퍼입니다.

```dart
// lib/download/download.dart
export 'download_stub.dart'
    if (dart.library.html) 'download_html.dart';
```

```dart
// lib/download/download_stub.dart
void downloadText(String fileName, String text) =>
    throw UnsupportedError('Downloads are not supported on this platform.');
```

```dart
// lib/download/download_html.dart
import 'dart:html' as html;

void downloadText(String fileName, String text) {
  final blob = html.Blob([text], 'text/plain');
  final url = html.Url.createObjectUrlFromBlob(blob);
  html.AnchorElement(href: url)
    ..download = fileName
    ..click();
  html.Url.revokeObjectUrl(url);
}
```

앱에는 "Export CSV" 버튼이 있습니다. 누르면 `downloadText('report.csv', ...)`를 호출하고, `UnsupportedError`를 잡아서 결과를 텍스트로 보여 줍니다. 세 가지 방식으로 빌드한 뒤, Playwright로 headless Chromium에서 버튼을 눌러 봤습니다.

| 빌드 | 빌드 결과 | "Export CSV" 클릭 |
|---|---|---|
| 3.50.3 `flutter build web` | 성공 | `report.csv` 다운로드됨 |
| 3.50.3 `flutter build web --no-deprecated-js-interop` | 성공 | 다운로드 없음, "Failed: Downloads are not supported on this platform." |
| 3.52 beta `flutter build web` (플래그 없음) | 성공 | 다운로드 없음, 같은 실패 |

두 번째와 세 번째 빌드는 `download_html.dart`가 `dart:html`을 import하는데도 에러 없이 컴파일되었습니다. 그 import까지 아예 도달하지 않기 때문입니다. `dart.library.html`이 false이니 조건부 export가 stub을 고르고, `dart:html` 파일은 프로그램에 포함되지 않습니다. 확인하려고 `main.dart.js`를 grep해 봤습니다. 3.50.3 기본 빌드에는 `createObjectURL`이 있고 stub 메시지는 없었습니다. 나머지 두 빌드는 정반대였습니다.

Flutter 없이도 똑같습니다. 어느 분기를 탔는지와 두 환경 상수를 출력하는 작은 `dart compile js` 프로그램으로 확인했습니다.

```text
3.14.3  (default)                    -> dart:html branch, dart.library.html: true
3.14.3  --no-deprecated-js-interop   -> stub branch,      dart.library.html: false
3.15 β  (default)                    -> stub branch,      dart.library.html: false
3.15 β  --deprecated-js-interop      -> dart:html branch, dart.library.html: true
```

`dart.library.js_interop`은 네 경우 모두 `true`였습니다. (출력은 `window` shim을 넣은 Node.js에서 실행했습니다. 표는 제가 요약한 것이고, 프로그램은 값마다 한 줄씩 출력했습니다.)

결국 빌드가 통과했다고 안심할 수 없습니다. 앱이나 의존 패키지 중 하나가 `dart.library.html`로 웹 구현을 고르고 있다면, beta는 그 부분을 웹이 아닌 fallback으로 컴파일합니다. 문제는 그 코드 경로가 실행될 때에야 드러납니다.

## 시끄러운 실패: 직접 import와 전이적 import

직접 import는 문서대로 실패합니다. 개발이 중단된(discontinued) `package:js`(0.7.2)와, `dart:js_util`을 import하는 로컬 path 패키지를 의존성에 추가해 봤습니다. beta에서 플래그 없이 `flutter build web`을 실행하면 이렇게 멈춥니다(일부 생략, import마다 같은 에러가 출력됨).

```text
../legacy_widgets/lib/legacy_widgets.dart:1:8:
Error: Import of deprecated JS interop library 'dart:js_util' is not allowed.
Deprecated JS interop libraries are planned for removal in Dart 4.0.
Migrate to 'package:web' and 'dart:js_interop' (see https://dart.dev/interop/js-interop/past-js-interop), or temporarily enable the 'deprecated-js-interop' option.
import 'dart:js_util' as js_util;
       ^
Info: Deprecated JS interop libraries are imported through:
  main library
  └── package:web_audit/main.dart
      └── package:web_audit/legacy_hook.dart
          ├── package:js
          │   └── dart:js_util
          └── package:legacy_widgets
              └── dart:js_util
Error: Compilation failed.
```

여기서 유용한 건 트리입니다. 어떤 패키지를 업그레이드하거나 교체해야 하는지 바로 알려 줍니다. beta에서 `flutter run -d web-server`(dartdevc)도 import마다 같은 에러를 내고 "Failed to compile application."으로 끝났습니다. beta에서 `--deprecated-js-interop`를 붙이면 다시 빌드가 성공했습니다.

## beta 도구가 경고하는 것

beta에는 3.15 changelog에 나오지 않는 새 경고가 두 가지 있습니다.

1. analyzer가 내 패키지 안의 레거시 라이브러리 조건을 보고합니다.

   ```text
   warning • 'dart:html' is deprecated and shouldn't be used as an import/export configuration. Try using 'dart.library.js_interop' instead • lib/download/download.dart:2:9 • deprecated_web_configuration
   ```

   Flutter 3.50.3의 analyzer는 `dart:html` import 자체에 `deprecated_member_use`와 `avoid_web_libraries_in_flutter`만 보고하고, 조건에는 아무것도 보고하지 않습니다. 같은 조건을 path 의존성으로 옮겼더니 beta analyzer도 제 앱에서는 아무것도 보고하지 않았습니다.

2. `flutter build web`이 기본으로 실행하는 Wasm dry run이 같은 조건에 대해 `deprecated_web_configuration`을 보고했습니다. 제 앱 안의 조건과 path 의존성 안의 조건 모두 잡았습니다. 3.50.3에서는 원래 앱에 대해 dry run이 "Wasm dry run succeeded"라고 했습니다. Wasm에서는 조건이 이미 false여서 경고 없이 stub이 컴파일되었기 때문입니다.

도움이 되는 경고지만 어디까지나 경고일 뿐이고 빌드는 성공합니다. CI 로그에서 누가 이걸 읽어 줄 거라고 기대하지는 않는 게 좋습니다.

## 예제 마이그레이션

고칠 곳은 두 가지입니다. `dart.library.html` 대신 `dart.library.js_interop`을 조건으로 쓰고, 브라우저 코드를 `package:web`과 `dart:js_interop`으로 다시 작성합니다. Dart 문서가 조건부 import에 권장하는 조건이 바로 이것이고, dart2js와 dart2wasm 양쪽에서 true입니다.

```dart
// lib/download/download.dart
export 'download_stub.dart'
    if (dart.library.js_interop) 'download_web.dart';
```

```dart
// lib/download/download_web.dart
import 'dart:js_interop';

import 'package:web/web.dart' as web;

void downloadText(String fileName, String text) {
  final blob = web.Blob(
    [text.toJS].toJS,
    web.BlobPropertyBag(type: 'text/plain'),
  );
  final url = web.URL.createObjectURL(blob);
  web.HTMLAnchorElement()
    ..href = url
    ..download = fileName
    ..click();
  web.URL.revokeObjectURL(url);
}
```

명시적 변환에 주의하세요. `Blob`은 `JSArray<BlobPart>`를 받기 때문에 Dart `String`을 `.toJS`로 바꾸고, 리스트도 `.toJS`로 바꿔야 합니다. 이름도 `dart:html` 표기가 아니라 DOM 표기(`URL.createObjectURL`, `HTMLAnchorElement`)를 따릅니다. 두 SDK 모두에서 `flutter analyze`는 문제가 없다고 했습니다. `flutter pub add web` 후 마이그레이션한 앱을 세 가지로 빌드했습니다. 3.50.3에서 `--no-deprecated-js-interop`, beta에서 플래그 없이, beta에서 `--wasm`입니다. 세 경우 모두 버튼을 누르면 `report.csv`가 다운로드되었습니다.

## 의존성 안의 조건 찾기

import는 컴파일러가 잡아 줍니다. 조건은 beta의 dry run이 일부 잡아 주지만 경고일 뿐입니다. 의존성 그래프 어디에든 조건이 있으면 CI가 실패하도록, 아래 작은 스크립트를 썼습니다. `package_config.json`을 읽고 각 패키지의 `lib/`에서 레거시 `dart.library.*` 이름을 grep합니다.

```dart
// Lists conditional imports/exports, and bool.fromEnvironment checks, that
// test a deprecated web library. With --no-deprecated-js-interop (the default
// from Dart 3.15) these conditions are false, so the code silently takes
// another branch instead of failing to compile.
//
// Run from the app root after `flutter pub get`:
//   dart run tool/find_legacy_web_conditions.dart
import 'dart:convert';
import 'dart:io';

final _legacy = RegExp(
  r'dart\.library\.(html|js|js_util|indexed_db|svg|web_audio|web_gl)\b',
);

// The Flutter SDK's own engine sources (dart:ui, dart:ui_web) test
// dart.library.html internally. They are not part of your app's code and
// builds with the flag work, so skip them.
const _skip = {'sky_engine'};

Future<void> main() async {
  final configFile = File('.dart_tool/package_config.json').absolute;
  final config = jsonDecode(await configFile.readAsString()) as Map;
  var hits = 0;

  for (final package in config['packages'] as List) {
    if (_skip.contains(package['name'])) continue;
    final rootUri = package['rootUri'] as String;
    // Path dependencies have no trailing slash in rootUri.
    final root = configFile.uri.resolve(
      rootUri.endsWith('/') ? rootUri : '$rootUri/',
    );
    final lib = Directory.fromUri(
      root.resolve(package['packageUri'] as String? ?? 'lib/'),
    );
    if (!lib.existsSync()) continue;

    await for (final entity in lib.list(recursive: true)) {
      if (entity is! File || !entity.path.endsWith('.dart')) continue;
      final lines = await entity.readAsLines();
      for (var i = 0; i < lines.length; i++) {
        if (!_legacy.hasMatch(lines[i])) continue;
        hits++;
        final path = entity.path.substring(lib.path.length);
        stdout.writeln(
          '${package['name']}: lib/$path:${i + 1}: '
          '${lines[i].trim()}',
        );
      }
    }
  }
  stdout.writeln('$hits legacy web condition(s) found.');
  if (hits > 0) exitCode = 1;
}
```

마이그레이션 전 앱(같은 패턴을 쓰는 path 패키지에도 의존함)에서 실행한 결과입니다. 종료 코드는 1이었습니다.

```text
cond_pkg: lib/cond_pkg.dart:2: if (dart.library.html) 'src/html.dart';
web_audit: lib/download/download.dart:2: if (dart.library.html) 'download_html.dart';
2 legacy web condition(s) found.
```

`sky_engine`을 건너뛰는 이유도 적어 둡니다. Flutter 3.50.3의 `sky_engine`(Flutter SDK의 `dart:ui`/`dart:ui_web` 소스)에는 이런 검사가 아직 두 군데 있습니다. 예를 들면 `bool get isWasm => !const bool.fromEnvironment('dart.library.html');`입니다. 3.52 beta에서는 같은 getter가 `const bool.fromEnvironment('dart.tool.dart2wasm')`로 바뀌었고, 그 패키지에서 `dart.library.html`은 더 찾지 못했습니다. 3.50.3에서 플래그를 켜고 만든 JS 빌드가 정상적으로 렌더링되고 동작했으므로, SDK 내부 코드로 보고 제외했습니다. 이 스크립트는 단순 텍스트 검색입니다. 실제로 쓰이는 조건과 주석 속 문자열을 구분하지 못하고, `lib/` 밖에 있는 생성 코드 안의 `dart.library.*` 이름도 확인하지 않습니다.

## 지금 stable에서 쓸 수 있는 CI 레시피

```bash
flutter pub get
# Fails on any direct or transitive import of a legacy web library,
# and prints the import tree.
flutter build web --no-deprecated-js-interop
# Fails on legacy dart.library.* conditions that would silently pick a stub.
dart run tool/find_legacy_web_conditions.dart
```

지금 stable 3.50에서 두 명령을 모두 돌려 두세요. Dart 3.15가 stable이 되면 첫 번째 명령의 동작이 기본값이 되고, 플래그는 필요 없어집니다. Chrome에서 도는 테스트가 있다면, 이 플래그는 `flutter test -h -v`에도 나옵니다.

## 트레이드오프와 한계

- **아직 beta입니다.** 기본값 전환, 새 `deprecated_web_configuration` 경고, beta의 dry run 동작은 3.15.0-235.1.beta와 Flutter 3.52.0-0.1.pre에서 본 것입니다. stable이 나오면 changelog를 다시 확인하세요.
- **`--deprecated-js-interop`는 임시 다리일 뿐입니다.** 3.15에서 예전 동작을 되돌려 주지만, changelog에 따르면 Dart 4.0.0에서 제거됩니다. 이 라이브러리들을 처음부터 허용하지 않았던 `--wasm`에도 도움이 되지 않습니다.
- **중단된 패키지는 플래그로 해결되지 않습니다.** `package:js` 0.7.2는 pub.dev에서 discontinued로 표시되어 있습니다. 이 패키지를 통해 `dart:js_util`을 export하는 패키지는, 마이그레이션되거나 다른 패키지로 교체하기 전까지 3.15에서 빌드가 실패합니다.
- **마이그레이션은 찾아 바꾸기가 아닙니다.** 문서에 실제 의미 차이가 정리되어 있습니다. `package:web` 타입은 extension type이라 virtual dispatch도, `dynamic` 호출도 안 됩니다. mocking은 JS 객체를 바꿔 끼우는 방식으로 하고, `toJS` 같은 변환은 명시적으로 써야 합니다. analyzer가 대부분 잡아 주지만, 실제 코드 수정이 필요하다고 보고 계획하세요.
- **테스트하지 못한 것:** `webdev`/`build_web_compilers`(문서에 따르면 webdev 4.1.0+와 build_web_compilers 4.9.0+가 이 플래그를 지원), Firefox와 Safari, 그리고 규모가 큰 실제 앱입니다. 시간과 출력은 모두 작은 테스트 프로젝트에서 나온 것입니다.

## 정리

1. Dart 3.15(현재 Flutter 3.52 beta에 포함)에서는 dart2js와 dartdevc가 `dart:html`, `dart:js`, `dart:js_util`, `package:js`와 관련 라이브러리들을 기본으로 거부합니다. `--deprecated-js-interop`는 Dart 4.0.0까지만 쓸 수 있는 임시 탈출구입니다.
2. 위험한 건 import가 아니라 조건입니다. `if (dart.library.html)`이 false가 되면 코드는 빌드 에러 없이 stub으로 넘어갑니다. 제 테스트에서는 잘 되던 "Export CSV" 버튼이 아무것도 다운로드하지 않게 되었습니다.
3. Flutter 3.50 stable에서 `flutter build web --no-deprecated-js-interop`를 쓰면, 3.15 기본값이 어떻게 동작할지 지금 미리 볼 수 있습니다. 의존성 안의 레거시 `dart.library.*` 조건 검사도 함께 넣으세요.
4. 조건은 `dart.library.js_interop`으로 바꾸고, 브라우저 코드는 `package:web` + `dart:js_interop`으로 옮기세요. 그러면 같은 코드가 JS 빌드와 Wasm 빌드 모두에서 동작합니다.

## References

- Dart SDK CHANGELOG, 3.15.0 (Unreleased) — dart2js and dartdevc "Breaking change" entries: https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md
- Announcing Dart 3.14, "Legacy web library removal with --no-deprecated-js-interop": https://dart.dev/blog/announcing-dart-3-14
- Past JS interop, "Disallow deprecated JS interop libraries": https://dart.dev/interop/js-interop/past-js-interop
- Migrate to package:web, "Conditional imports": https://dart.dev/interop/js-interop/package-web
- dart-lang/sdk#64523 (referenced by the changelog entries): https://github.com/dart-lang/sdk/issues/64523
- `package:web` on pub.dev: https://pub.dev/packages/web
- `package:js` on pub.dev (discontinued): https://pub.dev/packages/js
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
