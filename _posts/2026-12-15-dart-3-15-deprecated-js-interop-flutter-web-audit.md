---
title: "Dart 3.15 turns `dart:html` off by default: audit your Flutter web app now with `--no-deprecated-js-interop`"
tags: [flutter, dart, flutter-web, js-interop]
---

The legacy web libraries (`dart:html`, `dart:js`, `dart:js_util`, `package:js` and a few others) have been deprecated since Dart 3.7, and they never worked with WebAssembly. Up to now that only got you analyzer hints. That is about to change. In the Dart 3.15 changelog, both JavaScript compilers (dart2js and dartdevc) reject these libraries by default. Dart 3.15 isn't stable yet, but it already ships in the Flutter beta channel. Dart 3.14, which is stable today, gives you the same check behind a flag.

A hard compile error is easy to deal with. The second half of the change is harder to notice: conditional imports such as `if (dart.library.html)` now evaluate to `false`. Code that used to pick the browser implementation quietly picks the stub instead. I built a small Flutter app where this turns into a runtime failure in production, with no warning at build time. This post shows what changes, what I observed on stable and beta, and how to find both kinds of problems before the default flips on you.

## Versions used

| Component | Version |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), released 2026-12-10 |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta), published 2026-12-12 UTC |
| `package:web` | 1.1.2 |
| Browser | Chromium headless shell from Playwright, on Linux x64 |

Dart 3.15 is still a beta. Its changelog section is headed "Released on: Unreleased", so the details below may change before the stable release. I couldn't find an announced date for Dart 3.15 stable, and I don't guess one here.

## Background: from opt-in to default

The Dart 3.14 announcement (November 11, 2026) added the `--no-deprecated-js-interop` flag to `dart compile js` and ddc, and to `flutter build web` in Flutter 3.50. With the flag, these things happen:

- Importing `dart:html`, `dart:html_common`, `dart:indexed_db`, `dart:js`, `dart:js_util`, `dart:svg`, `dart:web_audio` or `dart:web_gl` is a compile-time error. So is a direct or transitive import of a package that uses them, such as `package:js`.
- The matching `dart.library.*` environment conditions evaluate to `false`, both in conditional imports and in `bool.fromEnvironment`.
- dart2js prints a deduplicated, shortest-path import tree showing which package pulled the library in.

The Dart 3.15 changelog makes this behavior the default for both compilers and adds the opposite flag, `--deprecated-js-interop`, as a temporary way back in. The changelog says that flag "will be removed in Dart 4.0.0". `dart compile wasm` has always rejected these libraries and doesn't accept either flag.

In Flutter 3.50.3 the flag is hidden from the normal help. `flutter build web -h -v` shows it, and so do `flutter run -h -v` and `flutter test -h -v`. The beta's help adds one line: "If not specified, the Dart compiler default is used. Has no effect when compiling to WebAssembly."

## The silent failure: conditional imports

Here is a common pattern in Flutter web code. It is a "download a file" helper behind a conditional export:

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

The app has an "Export CSV" button that calls `downloadText('report.csv', ...)`, catches `UnsupportedError`, and shows the result as text. I built it three ways and clicked the button in headless Chromium with Playwright:

| Build | Build result | Clicking "Export CSV" |
|---|---|---|
| 3.50.3 `flutter build web` | succeeds | `report.csv` downloads |
| 3.50.3 `flutter build web --no-deprecated-js-interop` | succeeds | no download; "Failed: Downloads are not supported on this platform." |
| 3.52 beta `flutter build web` (no flag) | succeeds | no download; same failure |

The second and third builds compiled without errors, even though `download_html.dart` imports `dart:html`. That's because the import is never reached. With `dart.library.html` false, the conditional export picks the stub, and the `dart:html` file is never part of the program. I grepped `main.dart.js` to confirm: the default 3.50.3 build contains `createObjectURL` and not the stub's message, and the other two builds are the other way round.

The same thing happens without Flutter. I compiled a small `dart compile js` program that prints which branch was taken along with both environment constants:

```text
3.14.3  (default)                    -> dart:html branch, dart.library.html: true
3.14.3  --no-deprecated-js-interop   -> stub branch,      dart.library.html: false
3.15 β  (default)                    -> stub branch,      dart.library.html: false
3.15 β  --deprecated-js-interop      -> dart:html branch, dart.library.html: true
```

`dart.library.js_interop` was `true` in all four. (I ran the output in Node.js with a `window` shim. The table is my summary; the program printed one line per value.)

So a build that passes isn't enough. If your app or one of its packages selects a web implementation with `dart.library.html`, the beta compiles it into the non-web fallback. You find out only when that code path runs.

## The loud failure: direct and transitive imports

Direct imports fail as documented. I added a dependency on the discontinued `package:js` (0.7.2) and on a local path package that imports `dart:js_util`. The beta's `flutter build web` with no flags stopped like this (abridged; the same error was printed for each import):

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

The tree is the useful part: it names the package to upgrade or replace. `flutter run -d web-server` on the beta (dartdevc) failed with the same per-import errors, ending in "Failed to compile application." Building the beta with `--deprecated-js-interop` succeeded again.

## What the beta tooling warns about

The beta has two new warnings that aren't in the 3.15 changelog:

1. The analyzer reports conditions on legacy libraries in your own package:

   ```text
   warning • 'dart:html' is deprecated and shouldn't be used as an import/export configuration. Try using 'dart.library.js_interop' instead • lib/download/download.dart:2:9 • deprecated_web_configuration
   ```

   Flutter 3.50.3's analyzer only reports `deprecated_member_use` and `avoid_web_libraries_in_flutter` on the `dart:html` import itself, and nothing on the condition. When I moved the same condition into a path dependency, the beta analyzer reported nothing for my app.

2. The Wasm dry run, which `flutter build web` runs by default, reported `deprecated_web_configuration` for the same condition, in my app and in the path dependency. On 3.50.3 the dry run said "Wasm dry run succeeded" for the original app. That's because under Wasm the condition was already false and the stub was compiled, with no warning.

These warnings help, but they're only warnings and the build still succeeds. I wouldn't count on anyone reading them in a CI log.

## Migrating the example

The fix has two parts: test `dart.library.js_interop` instead of `dart.library.html`, and rewrite the browser code with `package:web` and `dart:js_interop`. The Dart docs recommend exactly this condition for conditional imports. It is true on both dart2js and dart2wasm.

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

Note the explicit conversions. `Blob` takes a `JSArray<BlobPart>`, so the Dart `String` goes through `.toJS`, and so does the list. Names follow the DOM spelling (`URL.createObjectURL`, `HTMLAnchorElement`), not the `dart:html` spelling. `flutter analyze` reported no issues on both SDKs. After running `flutter pub add web`, I built the migrated app three ways: 3.50.3 with `--no-deprecated-js-interop`, the beta with no flags, and the beta with `--wasm`. In all three, clicking the button downloaded `report.csv`.

## Finding conditions in your dependencies

The compiler catches imports. The beta's dry run catches some conditions, but only as a warning. To fail CI on conditions anywhere in the dependency graph, I used this small script. It reads `package_config.json` and greps every package's `lib/` for a legacy `dart.library.*` name:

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

Here it is on the unmigrated app, which also depends on a path package with the same pattern. It exited with code 1:

```text
cond_pkg: lib/cond_pkg.dart:2: if (dart.library.html) 'src/html.dart';
web_audit: lib/download/download.dart:2: if (dart.library.html) 'download_html.dart';
2 legacy web condition(s) found.
```

About the `sky_engine` skip: in Flutter 3.50.3, `sky_engine` (the Flutter SDK's `dart:ui`/`dart:ui_web` sources) still has two such checks, for example `bool get isWasm => !const bool.fromEnvironment('dart.library.html');`. In the 3.52 beta, the same getter reads `const bool.fromEnvironment('dart.tool.dart2wasm')`, and I found no `dart.library.html` left in that package. My 3.50.3 JS builds with the flag rendered and worked, so I skip it as SDK-internal. This script is a text search. It can't tell a live condition from one in a comment, and it doesn't check `dart.library.*` names inside generated code that isn't under `lib/`.

## A CI recipe that works on stable today

```bash
flutter pub get
# Fails on any direct or transitive import of a legacy web library,
# and prints the import tree.
flutter build web --no-deprecated-js-interop
# Fails on legacy dart.library.* conditions that would silently pick a stub.
dart run tool/find_legacy_web_conditions.dart
```

Run both on stable 3.50 now. Once Dart 3.15 reaches stable, the first command is the default behavior and the flag becomes redundant. If you have test suites that run in Chrome, the flag is also listed in `flutter test -h -v`.

## Trade-offs and limitations

- **It's beta.** The default flip, the new `deprecated_web_configuration` warning and the beta dry-run behavior are what I saw in 3.15.0-235.1.beta and Flutter 3.52.0-0.1.pre. Check the stable changelog when it ships.
- **`--deprecated-js-interop` is only a bridge.** It brings the old behavior back on 3.15, but the changelog says it will be removed in Dart 4.0.0. It also doesn't help with `--wasm`, which never allowed these libraries.
- **Discontinued packages can't be fixed by flags.** `package:js` 0.7.2 is marked discontinued on pub.dev. Any package that still exports `dart:js_util` through it will fail to build on 3.15 until it migrates or you replace it.
- **Migration isn't search-and-replace.** The docs list real semantic differences: `package:web` types are extension types, so there's no virtual dispatch and no `dynamic` calls. Mocking works by swapping the JS object, and conversions such as `toJS` are explicit. The analyzer flags most of these, but plan for real code changes.
- **What I didn't test:** `webdev`/`build_web_compilers` (the docs say webdev 4.1.0+ with build_web_compilers 4.9.0+ supports the flag); Firefox and Safari; and any large real-world app. My timings and outputs come from small test projects.

## Takeaways

1. Dart 3.15 (now in the Flutter 3.52 beta) makes dart2js and dartdevc reject `dart:html`, `dart:js`, `dart:js_util`, `package:js` and the related libraries by default. `--deprecated-js-interop` is a temporary escape hatch until Dart 4.0.0.
2. The dangerous part is conditions, not imports. `if (dart.library.html)` becomes false, and the code falls back to its stub with no build error. In my test, a working "Export CSV" button stopped downloading anything.
3. On Flutter 3.50 stable, `flutter build web --no-deprecated-js-interop` shows you today what the 3.15 default will do. Add a check for legacy `dart.library.*` conditions in your dependencies too.
4. Switch conditions to `dart.library.js_interop`, and move browser code to `package:web` + `dart:js_interop`. The same code then works for JS and Wasm builds.

## References

- Dart SDK CHANGELOG, 3.15.0 (Unreleased) — dart2js and dartdevc "Breaking change" entries: https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md
- Announcing Dart 3.14, "Legacy web library removal with --no-deprecated-js-interop": https://dart.dev/blog/announcing-dart-3-14
- Past JS interop, "Disallow deprecated JS interop libraries": https://dart.dev/interop/js-interop/past-js-interop
- Migrate to package:web, "Conditional imports": https://dart.dev/interop/js-interop/package-web
- dart-lang/sdk#64523 (referenced by the changelog entries): https://github.com/dart-lang/sdk/issues/64523
- `package:web` on pub.dev: https://pub.dev/packages/web
- `package:js` on pub.dev (discontinued): https://pub.dev/packages/js
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
