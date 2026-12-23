---
title: "package:test 1.34의 skip()과 globalSetup: dart test, Flutter stable, 3.52 beta에서 각각 어디까지 되나"
tags: [flutter, dart, testing]
english_post: /blog/dart-test-1-34-skip-globalsetup-flutter/
---

테스트 파일이 몇 개를 넘어가면 거의 모든 프로젝트에서 두 가지 문제가 생깁니다. 첫째, 어떤 조건이 갖춰졌을 때만 돌려야 하는 테스트가 있습니다. API 키, 실제 백엔드, 오래 걸리는 골든 이미지 단계 같은 것들입니다. 둘째, 준비 작업이 무거워서 테스트 파일마다가 아니라 실행 한 번에 한 번만 하고 싶은 경우가 있습니다. 가짜 서버를 띄우거나 fixture 데이터베이스를 만드는 일이 그렇습니다.

2026년 12월 8일 pub.dev에 올라온 `package:test` 1.34.0은 이 두 가지에 각각 API를 추가했습니다. `skip(message)`는 현재 테스트를 skip으로 표시하고 그 자리에서 바로 멈춥니다. `globalSetup(uri)`는 호스트 테스트 러너에서 setup 스크립트를 한 번만 실행하고, 캐시된 결과를 모든 테스트 파일에 똑같이 나눠 줍니다. 정리 작업은 `addGlobalTearDown`으로 실행 끝에 합니다.

Flutter 앱을 만든다면 테스트는 `dart test`가 아니라 `flutter test`로 돌릴 가능성이 크고, Flutter는 테스트 패키지 버전을 자체적으로 고정합니다. 그래서 이 글에서는 세 곳을 확인했습니다. `dart test`로 돌리는 순수 Dart 패키지, 현재 stable 릴리스의 Flutter 앱, 3.52 beta의 Flutter 앱입니다. beta에서는 두 API가 모두 동작하지만, 각각 changelog에 나오지 않는 함정이 하나씩 있습니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Dart SDK | 3.14.4 stable (단독 설치, Linux x64) |
| test / test_api / test_core | 1.34.0 / 0.7.16 / 0.6.22 |
| Flutter stable | 3.50.4 (Dart 3.14.4), test_api 0.7.14로 고정 |
| Flutter beta | 3.52.0-0.2.pre (Dart 3.15.0), test_api 0.7.16으로 고정 |
| http | 1.7.0 |

모두 Linux에서 headless로 실행했고, 아래 출력은 그 실행 결과를 그대로 옮긴 것입니다. 실행할 때는 `CLAUDECODE`와 `AI_AGENT` 환경 변수를 지웠습니다. 이유는 글 끝부분에 있습니다.

## 배경: 지금까지의 skip 방법

1.34 이전에는 선택지가 두 가지였습니다. `test()`와 `group()`의 `skip:` 파라미터는 테스트를 선언할 때 정해지기 때문에, 테스트가 실행되는 중에야 알 수 있는 조건에는 쓸 수 없습니다. `markTestSkipped(message)`는 실행 중에 부를 수 있지만 결과만 바꿀 뿐입니다. 테스트 본문은 계속 실행되므로 바로 뒤에 `return`이 필요하고, 이 호출이 helper 함수나 `setUp` 안에 있으면 그 `return`으로는 테스트를 멈출 수 없습니다.

공유 setup의 경우 `setUpAll`은 테스트 파일마다 한 번씩 실행되고, `dart test`는 각 파일을 별도 isolate에서 돌립니다. 가짜 서버를 띄우는 파일이 열 개면 서버도 열 개가 뜹니다.

## skip()의 동작

`package:test_api` 0.7.16에서 `skip`은 `lib/src/scaffolding/utils.dart`에 있는 짧은 함수입니다.

```dart
Never skip(String message) {
  markTestSkipped(message);
  throw TestSkipped(message);
}
```

테스트 러너의 `Invoker`는 에러를 처리할 때 `TestSkipped`를 무시하므로, 테스트는 실패가 아니라 skip으로 끝납니다. doc comment에는 규칙이 두 가지 더 있습니다. `tearDown` 콜백은 그래도 실행되고, 다른 곳(예를 들어 `tearDown`)에서 예외가 나면 skip된 테스트도 실패할 수 있습니다.

반환 타입이 `Never`라는 점이 쓸모 있습니다. analyzer는 `skip()` 뒤의 코드가 실행될 수 없다는 걸 알기 때문에, null 체크 다음에 `skip()`을 부르면 변수가 promotion됩니다. 아래 테스트에서 체크 다음 줄의 `url`은 `String`입니다. 같은 파일에서 `skip`을 `markTestSkipped`로 바꿨더니 `dart analyze`가 `The argument type 'String?' can't be assigned to the parameter type 'String'.`을 보고했습니다.

예제로 쓸 작은 순수 Dart 패키지 `weather_core`에는 `http.Client`를 감싼 `WeatherApi` 클래스가 있습니다.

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

누군가 URL을 넣어 줬을 때만 돌아야 하는 실제 API 테스트입니다.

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

환경 변수 없이 `dart test test/live_api_test.dart`를 실행한 결과입니다.

```text
00:00 +0: loading test/live_api_test.dart
00:00 +0: live API returns a plausible temperature
  Set WEATHER_API_URL to run live API tests
tearDown ran (api created: false)
00:00 +0 ~1: All tests skipped.
```

skip이 `setUp`에서 일어났으므로 테스트 본문은 실행되지 않았습니다. 그래도 `tearDown`은 실행됐고, 그래서 `tearDown`에서 `api`가 없는 경우를 따로 처리합니다. 종료 코드는 0이었습니다.

## globalSetup의 동작

`globalSetup(Uri uri)`는 `package:test/scaffolding.dart`(그리고 `package:test/test.dart`)에 있고, `addGlobalTearDown`은 `package:test/global.dart`에 있습니다. 0.7.16의 doc comment와 test_core 0.6.22 소스를 읽고 확인한 규칙은 이렇습니다.

- `uri`가 가리키는 파일에는 JSON으로 인코딩할 수 있는 값(또는 그런 값의 `Future`)을 반환하는 최상위 `setUp()` 함수가 있어야 합니다.
- 스크립트는 URI마다 한 번, 테스트의 isolate가 아니라 러너 프로세스 안의 새 isolate에서 실행됩니다. 호출한 쪽은 모두 캐시된 결과를 받습니다. 각자 복사본을 받으므로, 반환된 map을 바꿔도 다른 호출자에게는 영향이 없습니다.
- 테스트, `setUp`, `setUpAll` 안에서 불러야 합니다. `main()`에서 바로 부르면 `StateError`가 납니다.
- `/`로 시작하는 URI는 패키지 루트 기준, 상대 URI는 테스트 파일이 있는 디렉터리 기준으로 풀리고, `package:` URI는 package config로 풀립니다.
- 스크립트가 `addGlobalTearDown`을 부르면 그 isolate는 살아 있다가 러너가 닫힐 때 콜백을 실행합니다. teardown 하나에 30초가 주어집니다.

setup 스크립트는 가짜 날씨 서버를 띄우고 요청 수를 셉니다.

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

작은 helper(`test/test_server.dart`)가 `globalSetup(Uri(path: '/test/fake_server_setup.dart'))`를 부르고 `baseUrl`을 `Uri`로 바꿔 줍니다. 각 테스트 파일은 이걸 `setUp`에서 씁니다.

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

두 번째 파일 `unknown_city_test.dart`도 같은 `setUp`을 쓰고, 모르는 도시를 요청하면 `ClientException`이 나는지 확인합니다. 세 파일 전체에 `dart test`를 실행한 결과입니다.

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

두 파일이 썼지만 서버는 한 번만 떴고, 마지막 테스트가 끝난 뒤 내려갔습니다. 서버는 필요할 때 처음 뜹니다. `live_api_test.dart`만 돌렸을 때는 아무도 `globalSetup`을 부르지 않았으니 `[global setup]` 줄이 출력되지 않았습니다.

## Flutter 3.50.4 stable: 아직 쓸 수 없음

`flutter_test`는 `test_api`를 정확한 버전으로 고정하기 때문에, 테스트 패키지를 직접 올릴 수 없습니다. Flutter 3.50.4에서 `flutter pub add dev:test:^1.34.0`은 실패합니다.

```text
Note: test_api is pinned to version 0.7.14 by flutter_test from the flutter SDK.
See https://dart.dev/go/sdk-version-pinning for details.


Because test >=1.34.0 depends on test_api 0.7.16 and every version of flutter_test from sdk depends on test_api 0.7.14, test >=1.34.0 is incompatible with flutter_test from sdk.
So, because stable_app depends on both flutter_test from sdk and test ^1.34.0, version solving failed.
Failed to update packages.
```

`test_api` 0.7.14의 `scaffolding.dart`는 `skip`도 `globalSetup`도 export하지 않습니다. 그래서 지금 stable에서는 위 예제처럼 `dart test`로 테스트하는 프로젝트 안의 순수 Dart 패키지(데이터 계층이나 API 클라이언트 패키지)에서만 쓸 수 있습니다.

## Flutter 3.52 beta: 동작하지만 함정이 두 개

Flutter 3.52.0-0.2.pre(beta, 12월 19일)는 `test_api` 0.7.16과 `test_core` 0.6.22로 고정되어 있고, `flutter pub add dev:test`는 1.34.0으로 풀립니다. `flutter_test`는 `skip`과 `globalSetup`을 다시 export하지 않으므로 `package:test_api/scaffolding.dart`에서 import해야 합니다. `depend_on_referenced_packages` lint가 뜨지 않도록 `test_api`를 `dev_dependencies`에 넣어 두세요. Flutter가 버전을 고정하므로 버전은 항상 맞습니다.

### 함정 1: testWidgets 안의 skip()은 테스트를 실패시킨다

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

`flutter test` 출력(일부 발췌, 절대 경로는 `test/...`로 줄임):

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

skip 메시지는 기록되지만 테스트는 결국 실패합니다. `testWidgets`는 본문을 자체 에러 zone(`TestWidgetsFlutterBinding._runTest`)에서 실행하는데, 이 zone은 잡히지 않은 예외를 모두 `FlutterError.reportError`로 보고하고 테스트를 실패시킵니다. 3.52 beta 소스를 보면 이 경로에서 `TestSkipped`를 따로 처리하는 코드가 없습니다. 일반 `test()` 블록에서는 `skip()`이 잘 동작합니다. `testWidgets` 안에서는 계속 `markTestSkipped` 다음에 `return`을 쓰세요. 이 문제를 다룬 Flutter 이슈는 찾지 못했습니다.

### 함정 2: 위젯 테스트 본문에서 globalSetup을 기다리면 멈춘다

`globalSetup` 자체는 `flutter test`에서도 동작합니다. 테스트 파일이 두 개일 때 가짜 서버는 한 번만 떴고 두 파일 모두 같은 URL을 받았습니다. 하지만 `testWidgets` 본문은 fake-async zone에서 실행되고, `globalSetup`은 러너가 보내는 실제 메시지를 기다립니다. `testWidgets` 본문에서 바로 await했더니 결과가 이미 캐시돼 있었는데도 테스트가 타임아웃으로 끝났습니다(`TimeoutException after 0:00:10.000000`). fake zone 밖에서 실행되는 `setUpAll`이나 `setUp`에서 부르거나, `tester.runAsync`로 감싸세요.

가짜 HTTP 서버에는 문제가 하나 더 있습니다. 브라우저가 아닌 테스트에서 `TestWidgetsFlutterBinding`은 `HttpClient`를 모든 요청에 상태 코드 400을 돌려주는 가짜로 바꿉니다. 바인딩이 한 번 초기화되면 같은 파일의 일반 `test()` 블록에도 적용됩니다. 아래 테스트는 setup 스크립트를 줄인 버전(`test/support/fake_weather_server.dart`, `package:test_api/global.dart`를 import하고 항상 서울 JSON으로 응답)을 씁니다.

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

제약이 하나 더 있습니다. setup 스크립트는 `flutter_tester`가 아니라 `flutter` 도구의 Dart VM(제 환경에서는 `bin/cache/dart-sdk/bin/dart`)에서 실행됩니다. `dart:ui`를 import한 setup 스크립트는 `Dart library 'dart:ui' is not available on this platform.`과 함께 컴파일에 실패했습니다. 즉 global setup 스크립트에서는 `package:flutter`를 쓸 수 없습니다.

## 트레이드오프와 언제 쓸지

위 실행 결과를 바탕으로 한 제 권장 사항입니다.

- **`skip()`**은 `dart test` 스위트와 일반 `test()` 블록에서 실행 시점의 조건에 쓰세요. 인증 정보가 없을 때, 도구가 없는 플랫폼일 때, 백엔드가 떠 있지 않을 때 같은 경우입니다. `setUp`에서 skip하면 그 범위의 테스트가 모두 skip되므로 조건을 한 곳에 둘 수 있습니다. 위젯 테스트에서는 `testWidgets`가 `TestSkipped`를 처리하게 될 때까지 `markTestSkipped`와 `return`을 그대로 쓰세요.
- skip이 CI에서 망가진 setup을 가려서는 안 됩니다. CI에서 꼭 필요한 변수라면 CI에서는 skip하지 말고 실패시키세요.
- **`globalSetup`**은 느리고, 안전하게 공유할 수 있고, JSON으로 표현할 수 있는 준비 작업에 쓰세요. 가짜 서버 URL, 임시 디렉터리 경로, 생성된 fixture 파일 같은 것입니다. 공유된 상태는 테스트 파일 사이에서도 공유됩니다. 가짜 서버의 데이터를 바꾸는 테스트는 다른 파일의 테스트에 영향을 줄 수 있습니다. 공유 리소스는 읽기 전용으로 두거나, 테스트마다 고유 사용자 ID 같은 별도 namespace를 쓰세요.
- Flutter 위젯 테스트의 HTTP fake는 실제 서버보다 코드에 `MockClient`를 주입하는 편이 더 간단한 경우가 많습니다. 실제 소켓이 필요하면 위처럼 `runAsync`와 `HttpOverrides`를 쓰세요.
- Flutter stable에서는 `test_api` 0.7.16 이상으로 고정된 다음 stable 릴리스가 나온 뒤에 앱 테스트에서 쓰세요. 그 릴리스가 언제 나올지는 확인하지 않았습니다.

같은 릴리스에서 기본 reporter도 바뀌었습니다. test_core 0.6.22가 환경 변수(예: `CLAUDECODE`, `GEMINI_CLI`, `CURSOR_AGENT`, `CODEX_SANDBOX`)로 AI 코딩 에이전트를 감지하면 `dart test`는 기본으로 `failures-only` reporter를 씁니다. 전체 로그가 필요하면 `--reporter`를 지정하세요.

## 정리

- `package:test` 1.34.0(2026년 12월 8일)은 테스트를 즉시 멈추고 `Never`를 반환하는 `skip()`, 그리고 스크립트를 실행당 한 번 돌리고 JSON 결과를 공유하는 `globalSetup`/`addGlobalTearDown`을 추가했습니다.
- `dart test`에서는 둘 다 문서대로 동작합니다. `skip()` 뒤에도 `tearDown`은 실행되고, setup 스크립트는 필요할 때 한 번만 실행됩니다.
- Flutter 3.50.4 stable은 `test_api`를 0.7.14로 고정하므로 앱 테스트에서는 아직 두 API를 쓸 수 없습니다. 3.52 beta는 0.7.16으로 고정합니다.
- beta에서 `testWidgets` 안의 `skip()`은 테스트를 실패시키고, `testWidgets` 본문에서 `globalSetup`을 바로 await하면 멈춥니다. `markTestSkipped`와 `return`을 쓰고, `globalSetup`은 `setUpAll`에서 부르세요.
- 위젯 테스트는 `HttpClient`를 400을 돌려주는 가짜로 바꾸고, setup 스크립트에서는 `dart:ui`를 import할 수 없습니다.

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
