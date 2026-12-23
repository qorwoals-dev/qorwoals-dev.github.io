---
title: "package:test 1.34's skip() and globalSetup: what works in dart test, Flutter stable, and the 3.52 beta"
tags: [flutter, dart, testing]
---

Two problems come up in almost every test suite that grows past a few files. Some tests should only run when something is available: an API key, a real backend, a slow golden-image step. And some setup is expensive enough that you want it to happen once per run, not once per test file: starting a fake server, building a fixture database.

`package:test` 1.34.0, published on pub.dev on December 8, 2026, adds an API for each. `skip(message)` marks the current test as skipped and stops it right away. `globalSetup(uri)` runs a setup script once on the host test runner and gives every test file the same cached result, and `addGlobalTearDown` cleans up at the end.

If you write Flutter apps, you probably run tests with `flutter test`, not `dart test`, and Flutter pins its own copy of the test packages. So this post checks three places: a pure Dart package under `dart test`, a Flutter app on the current stable release, and a Flutter app on the 3.52 beta. On the beta, both APIs work, but each has one trap that the changelog doesn't mention.

## Versions used

| Component | Version |
|---|---|
| Dart SDK | 3.14.4 stable (standalone, Linux x64) |
| test / test_api / test_core | 1.34.0 / 0.7.16 / 0.6.22 |
| Flutter stable | 3.50.4 (Dart 3.14.4), pins test_api 0.7.14 |
| Flutter beta | 3.52.0-0.2.pre (Dart 3.15.0), pins test_api 0.7.16 |
| http | 1.7.0 |

Everything ran headless on Linux. The output below was copied from those runs. I ran it with the `CLAUDECODE` and `AI_AGENT` environment variables removed; the reason is near the end.

## Background: how skipping worked before

Before 1.34 you had two options. The `skip:` parameter on `test()` and `group()` is decided when the test is declared, so it can't depend on anything you only find out while the test runs. `markTestSkipped(message)` can be called at run time, but it only sets the result. The test body keeps running, so you need a `return` right after it, and that `return` doesn't help when the call is in a helper or in `setUp`.

For shared setup, `setUpAll` runs once per test file, and `dart test` runs each file in its own isolate. Ten files that each start a fake server start ten servers.

## How skip() works

In `package:test_api` 0.7.16, `skip` is a short function in `lib/src/scaffolding/utils.dart`:

```dart
Never skip(String message) {
  markTestSkipped(message);
  throw TestSkipped(message);
}
```

The test runner's `Invoker` ignores `TestSkipped` when it handles errors, so the test ends up skipped, not failed. The doc comment adds two rules: `tearDown` callbacks still run, and a skipped test can still fail if something else throws, for example in `tearDown`.

The `Never` return type is useful. The analyzer knows that code after `skip()` can't run, so a null check followed by `skip()` promotes the variable. In the test below, `url` is a `String` on the line after the check. When I replaced `skip` with `markTestSkipped` in the same file, `dart analyze` reported `The argument type 'String?' can't be assigned to the parameter type 'String'.`

Here is a small pure Dart package, `weather_core`, with a `WeatherApi` class that wraps `http.Client`:

```yaml
name: weather_core
publish_to: none

environment:
  sdk: ^3.14.0

dependencies:
  http: ^1.7.0

dev_dependencies:
  test: ^1.34.0
```

A live API test that should only run when someone provides a URL:

```dart
import 'dart:io';

import 'package:test/test.dart';
import 'package:weather_core/weather_api.dart';

void main() {
  WeatherApi? api;

  setUp(() {
    final url = Platform.environment['WEATHER_API_URL'];
    if (url == null) skip('Set WEATHER_API_URL to run live API tests');
    api = WeatherApi(Uri.parse(url));
  });

  tearDown(() {
    print('tearDown ran (api created: ${api != null})');
    api?.close();
  });

  test('live API returns a plausible temperature', () async {
    final temp = await api!.currentTemperature('Seoul');
    expect(temp, inInclusiveRange(-60, 60));
  });
}
```

`dart test test/live_api_test.dart` without the variable:

```text
00:00 +0: loading test/live_api_test.dart
00:00 +0: live API returns a plausible temperature
  Set WEATHER_API_URL to run live API tests
tearDown ran (api created: false)
00:00 +0 ~1: All tests skipped.
```

The skip happened in `setUp`, so the test body never ran. `tearDown` still ran, which is why it guards against a missing `api`. The exit code was 0.

## How globalSetup works

`globalSetup(Uri uri)` is in `package:test/scaffolding.dart` (and in `package:test/test.dart`), and `addGlobalTearDown` is in `package:test/global.dart`. Reading the 0.7.16 doc comment and the test_core 0.6.22 source, I found these rules:

- The file at `uri` must have a top-level `setUp()` function that returns a JSON-encodable value (or a `Future` of one).
- The script runs once per URI, in a new isolate in the runner process, not in the test's isolate. Every caller gets the cached result. Each caller gets its own copy, so changing a returned map doesn't affect other callers.
- You must call it from inside a test, `setUp` or `setUpAll`. Calling it directly from `main()` throws a `StateError`.
- A URI that starts with `/` is resolved from the package root, a relative URI from the test file's directory, and `package:` URIs through the package config.
- If the script calls `addGlobalTearDown`, its isolate stays alive and the callback runs when the runner closes. Each teardown gets 30 seconds.

The setup script starts a fake weather server and counts requests:

```dart
import 'dart:convert';
import 'dart:io';

import 'package:test/global.dart';

/// Runs once per `dart test` invocation, in its own isolate on the host.
Future<Map<String, Object?>> setUp() async {
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  var requests = 0;
  server.listen((request) {
    requests++;
    final city = request.uri.queryParameters['city'];
    request.response.headers.contentType = ContentType.json;
    if (city == 'Seoul') {
      request.response.write(jsonEncode({'temp': -3.5}));
    } else {
      request.response.statusCode = HttpStatus.notFound;
    }
    request.response.close();
  });
  stderr.writeln('[global setup] fake server on port ${server.port}');

  addGlobalTearDown(() async {
    stderr.writeln('[global teardown] served $requests requests');
    await server.close();
  });

  return {'baseUrl': 'http://127.0.0.1:${server.port}/'};
}
```

A small helper (`test/test_server.dart`) calls `globalSetup(Uri(path: '/test/fake_server_setup.dart'))` and turns the `baseUrl` into a `Uri`. Each test file then uses it in `setUp`:

```dart
import 'package:test/test.dart';
import 'package:weather_core/weather_api.dart';

import 'test_server.dart';

void main() {
  late WeatherApi api;

  setUp(() async => api = WeatherApi(await fakeServerUrl()));
  tearDown(() => api.close());

  test('reads the temperature for Seoul', () async {
    expect(await api.currentTemperature('Seoul'), -3.5);
  });
}
```

A second file, `unknown_city_test.dart`, has the same `setUp` and checks that an unknown city throws `ClientException`. Running `dart test` on all three files:

```text
00:00 +0: loading test/live_api_test.dart
00:00 +0: test/live_api_test.dart: live API returns a plausible temperature
  Set WEATHER_API_URL to run live API tests
tearDown ran (api created: false)
00:00 +0 ~1: loading test/unknown_city_test.dart
00:00 +0 ~1: test/unknown_city_test.dart: throws for an unknown city
[global setup] fake server on port 40849
00:01 +1 ~1: loading test/seoul_test.dart
00:01 +1 ~1: test/seoul_test.dart: reads the temperature for Seoul
00:01 +2 ~1: All tests passed!
[global teardown] served 2 requests
```

The server started once for two files and shut down after the last test. It also starts lazily: running only `live_api_test.dart` printed no `[global setup]` line, because nothing called `globalSetup`.

## Flutter 3.50.4 stable: not available yet

`flutter_test` pins `test_api` to an exact version, so you can't upgrade the test packages yourself. On Flutter 3.50.4, `flutter pub add dev:test:^1.34.0` fails:

```text
Note: test_api is pinned to version 0.7.14 by flutter_test from the flutter SDK.
See https://dart.dev/go/sdk-version-pinning for details.


Because test >=1.34.0 depends on test_api 0.7.16 and every version of flutter_test from sdk depends on test_api 0.7.14, test >=1.34.0 is incompatible with flutter_test from sdk.
So, because stable_app depends on both flutter_test from sdk and test ^1.34.0, version solving failed.
Failed to update packages.
```

`test_api` 0.7.14's `scaffolding.dart` exports neither `skip` nor `globalSetup`. So on stable today, you can only use these APIs in the pure Dart packages of your project (a data layer or API client package tested with `dart test`), as above.

## Flutter 3.52 beta: works, with two traps

Flutter 3.52.0-0.2.pre (beta, December 19) pins `test_api` 0.7.16 and `test_core` 0.6.22, and `flutter pub add dev:test` resolves to 1.34.0. `flutter_test` doesn't re-export `skip` or `globalSetup`, so import them from `package:test_api/scaffolding.dart`. List `test_api` under `dev_dependencies` so the `depend_on_referenced_packages` lint stays quiet. Since Flutter pins it, the version always matches.

### Trap 1: skip() fails a testWidgets test

```dart
import 'dart:io';

import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:test_api/scaffolding.dart' show skip;

bool get goldensEnabled => Platform.environment.containsKey('RUN_GOLDENS');

void main() {
  test('skip() in test()', () {
    if (!goldensEnabled) skip('Set RUN_GOLDENS to run');
  });

  testWidgets('skip() in testWidgets()', (tester) async {
    if (!goldensEnabled) skip('Set RUN_GOLDENS to run');
    await tester.pumpWidget(const Text('hi', textDirection: TextDirection.ltr));
  });

  testWidgets('markTestSkipped() + return in testWidgets()', (tester) async {
    if (!goldensEnabled) {
      markTestSkipped('Set RUN_GOLDENS to run');
      return;
    }
    await tester.pumpWidget(const Text('hi', textDirection: TextDirection.ltr));
  });
}
```

`flutter test` output (an excerpt; absolute paths shortened to `test/...`):

```text
00:02 +3: test/skip_test.dart: skip() in test()
  Set RUN_GOLDENS to run
00:02 +3 ~1: test/skip_test.dart: skip() in testWidgets()
  Set RUN_GOLDENS to run
══╡ EXCEPTION CAUGHT BY FLUTTER TEST FRAMEWORK ╞════════════════════════════════════════════════════
The following TestSkipped was thrown running a test:
Set RUN_GOLDENS to run
...
00:02 +3 ~1 -1: test/skip_test.dart: skip() in testWidgets() [E]
  Test failed. See exception logs above.
...
00:02 +3 ~1 -1: test/skip_test.dart: markTestSkipped() + return in testWidgets()
  Set RUN_GOLDENS to run
00:02 +3 ~2 -1: Some tests failed.
```

The skip message is recorded, but the test fails anyway. `testWidgets` runs its body in its own error zone (`TestWidgetsFlutterBinding._runTest`), and that zone reports every uncaught exception through `FlutterError.reportError` and fails the test. In the 3.52 beta source, nothing there handles `TestSkipped`. In plain `test()` blocks, `skip()` works. Inside `testWidgets`, keep using `markTestSkipped` followed by `return`. I didn't find a Flutter issue about this.

### Trap 2: globalSetup inside a widget test body hangs

`globalSetup` itself works under `flutter test`. With two test files, the fake server started once and both files got the same URL. But `testWidgets` bodies run in a fake-async zone, and `globalSetup` waits for a real message from the runner. When I awaited it directly in a `testWidgets` body, the test timed out (`TimeoutException after 0:00:10.000000`), even though the result was already cached. Call it from `setUpAll` or `setUp`, which run outside the fake zone, or wrap it in `tester.runAsync`.

A fake HTTP server has one more problem. In non-browser tests, `TestWidgetsFlutterBinding` replaces `HttpClient` with a fake that returns status 400 for every request. Once the binding is initialized, that also applies to plain `test()` blocks in the same file. This test uses a trimmed copy of the setup script (`test/support/fake_weather_server.dart`, importing `package:test_api/global.dart` and always answering with Seoul's JSON):

```dart
// ignore_for_file: avoid_print
import 'dart:io';

import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:test_api/scaffolding.dart' show globalSetup;

/// An HttpOverrides that keeps dart:io's real HttpClient.
class _RealHttp extends HttpOverrides {}

void main() {
  late Uri baseUrl;

  // Outside testWidgets' fake-async zone, so the reply can arrive.
  setUpAll(() async {
    final config = await globalSetup(
      Uri(path: '/test/support/fake_weather_server.dart'),
    ) as Map<String, Object?>;
    baseUrl = Uri.parse(config['baseUrl'] as String);
  });

  testWidgets('default HttpClient in a widget test', (tester) async {
    final response = await tester.runAsync(() => http.get(baseUrl));
    print('default: ${response!.statusCode} "${response.body}"');
  });

  testWidgets('real HttpClient in a widget test', (tester) async {
    final response = await tester.runAsync(
      () => HttpOverrides.runWithHttpOverrides(
        () => http.get(baseUrl),
        _RealHttp(),
      ),
    );
    print('real: ${response!.statusCode} "${response.body}"');
  });
}
```

```text
00:00 +0: test/second_file_test.dart: a second file gets the same server
[global setup] fake server on port 33133
second file: http://127.0.0.1:33133/
00:01 +1: test/weather_widget_test.dart: (setUpAll)
00:01 +1: test/weather_widget_test.dart: default HttpClient in a widget test
default: 400 ""
00:01 +2: test/weather_widget_test.dart: real HttpClient in a widget test
real: 200 "{"temp":-3.5}"
```

One more limit: the setup script runs in the Dart VM of the `flutter` tool (`bin/cache/dart-sdk/bin/dart` in my run), not in `flutter_tester`. A setup script that imported `dart:ui` failed to compile with `Dart library 'dart:ui' is not available on this platform.` So global setup scripts can't use `package:flutter`.

## Trade-offs and when to use them

My recommendations, based on the runs above:

- Use **`skip()`** for run-time conditions in `dart test` suites and plain `test()` blocks: missing credentials, a platform without a tool, a backend that isn't running. Skipping in `setUp` skips every test in that scope, which keeps the condition in one place. In widget tests, keep `markTestSkipped` and `return` until `testWidgets` handles `TestSkipped`.
- A skip should not hide a broken setup in CI. If the variable is required in CI, fail there instead of skipping.
- Use **`globalSetup`** for setup that is slow, can be shared safely, and can be described in JSON: a fake server's URL, a temp directory path, generated fixture files. Shared state is shared between test files: a test that changes data on the fake server can affect another file's test. Keep the shared resource read-only, or give each test its own namespace (a unique user ID, for example).
- For HTTP fakes in Flutter widget tests, injecting a `MockClient` into your code is often simpler than a real server. If you need a real socket, use `runAsync` and `HttpOverrides` as shown.
- On Flutter stable, wait for the next stable release that pins `test_api` 0.7.16 or newer before you use these in app tests. I haven't checked when that release will come.

The same release also changes the default reporter. When test_core 0.6.22 detects an AI coding agent through environment variables (for example `CLAUDECODE`, `GEMINI_CLI`, `CURSOR_AGENT` or `CODEX_SANDBOX`), `dart test` defaults to the `failures-only` reporter. Pass `--reporter` if you need the full log.

## Takeaways

- `package:test` 1.34.0 (December 8, 2026) adds `skip()`, which stops a test immediately and returns `Never`, and `globalSetup`/`addGlobalTearDown`, which run a script once per run and share its JSON result.
- Under `dart test` both work as documented. `tearDown` still runs after `skip()`, and the setup script runs lazily and once.
- Flutter 3.50.4 stable pins `test_api` 0.7.14, so neither API is available in app tests yet. The 3.52 beta pins 0.7.16.
- On the beta, `skip()` inside `testWidgets` fails the test, and awaiting `globalSetup` directly in a `testWidgets` body hangs. Use `markTestSkipped` with `return`, and call `globalSetup` from `setUpAll`.
- Widget tests replace `HttpClient` with a fake that returns 400, and setup scripts can't import `dart:ui`.

## References

- https://pub.dev/packages/test/changelog
- https://pub.dev/packages/test_api/changelog
- https://pub.dev/packages/test_core/changelog
- https://pub.dev/documentation/test_api/latest/scaffolding/globalSetup.html
- https://pub.dev/documentation/test/latest/test/skip.html
- https://dart.dev/go/sdk-version-pinning
- https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_test/pubspec.yaml
- https://github.com/flutter/flutter/blob/3.52.0-0.2.pre/packages/flutter_test/pubspec.yaml
- https://github.com/flutter/flutter/blob/3.52.0-0.2.pre/packages/flutter_test/lib/src/binding.dart
- https://api.flutter.dev/flutter/flutter_test/TestWidgetsFlutterBinding-class.html
- https://api.flutter.dev/flutter/flutter_test/WidgetTester/runAsync.html
- https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
