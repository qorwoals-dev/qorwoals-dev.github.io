---
title: "package:http 1.7의 RetryClient.retryDelay로 Flutter 앱에서 Retry-After 제대로 지키기"
tags: [flutter, dart, networking, http]
english_post: /blog/dart-http-1-7-retryclient-retry-after/
---

API가 "천천히 보내라"고 할 때는 보통 얼마나 기다리라는지도 같이 알려 줍니다. 서버는 `429 Too Many Requests`나 `503 Service Unavailable`에 `Retry-After` 헤더를 붙여 보냅니다. 이 헤더를 무시하고 자기 타이머대로 재시도하는 클라이언트는 또 거절당하고 재시도 횟수만 날립니다.

`package:http`는 Dart 팀이 만드는 HTTP 패키지로, 많은 Flutter 앱이 직접 쓰거나 다른 패키지를 통해 씁니다. 그런데 이 패키지의 `RetryClient`는 지금까지 `Retry-After`를 따를 수 없었습니다. 재시도 전 대기 시간을 정하는 콜백이 재시도 번호만 받았기 때문입니다. 2026년 12월 10일 pub.dev에 올라온 1.7.0에서 응답을 받는 `retryDelay` 콜백이 추가됐습니다. 같은 릴리스에서 `when` 콜백이 응답 body를 읽으면 `StateError`가 나던 문제도 고쳐졌습니다.

이 글에서는 새 콜백이 `RetryClient`의 재시도 루프 어디에 끼어드는지 살펴보고, `Retry-After`의 두 가지 형식을 모두 처리하는 작은 클라이언트를 테스트와 함께 만들어 봅니다. 자동 재시도가 오히려 위험한 경우도 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Dart SDK | 3.14.4 stable (단독 설치, Linux x64) |
| Flutter | 3.50.4 stable (Dart 3.14.4), 같은 테스트를 `flutter test`로 실행 |
| http | 1.7.0 (필요한 곳에서 1.6.0과 비교) |
| http_parser | 4.1.3 |
| test / fake_async | 1.34.0 / 1.3.3 |

아래 출력은 모두 이 환경에서 실행한 결과를 그대로 복사한 것입니다. fallback 대기 시간이 랜덤이라 직접 돌려 보면 시간은 조금씩 다르게 나옵니다.

## 배경: 1.7 이전의 RetryClient

`RetryClient`는 `package:http/retry.dart`에 있습니다. 모바일과 데스크톱의 기본 `IOClient`, 웹의 `BrowserClient`, `cupertino_http`와 `cronet_http`의 네이티브 클라이언트 등 어떤 `Client`든 감쌀 수 있습니다. 1.7.0 이전의 주요 옵션은 이렇습니다.

- `retries`: 재시도 횟수 (기본 3, 즉 요청은 최대 4번).
- `when(response)`: 이 응답을 재시도할지 여부. 기본값은 상태 코드 503일 때만.
- `whenError(error, stackTrace)`: 이 예외를 재시도할지 여부. 기본값은 재시도 안 함.
- `delay(retryCount)`: 0부터 세는 `retryCount`번째 재시도 전에 기다릴 시간. 기본값은 500ms에서 시작해 재시도마다 1.5배.
- `onRetry(request, response, retryCount)`: 로깅용 훅.

문제는 `delay`의 시그니처입니다. `int` 하나만 받습니다. 서버가 `Retry-After: 2`라고 답해도 그 값을 `delay`에 넘길 방법이 없고, 기본 타이머(0.5초, 0.75초, 1.125초)는 2.5초도 안 돼서 재시도를 다 써 버립니다. 서버가 아직 안 된다고 하는 동안 세 번을 다 시도하는 셈입니다.

## retryDelay의 동작

1.7.0의 생성자를 조금 단순화하면 이렇습니다(실제 코드는 `inner`를 private 필드에 저장합니다).

```dart
RetryClient(
  Client inner, {
  int retries = 3,
  FutureOr<bool> Function(BaseResponse) when = _defaultWhen,
  FutureOr<bool> Function(Object, StackTrace) whenError = _defaultWhenError,
  Duration Function(int retryCount) delay = _defaultDelay,
  Duration? Function(BaseResponse response, int retryCount)? retryDelay,
  FutureOr<void> Function(BaseRequest, BaseResponse?, int retryCount)? onRetry,
})
```

`RetryClient.withDelays`도 같은 파라미터를 받습니다. `lib/retry.dart`의 `send()`를 읽어 보면 시도 한 번의 순서는 다음과 같습니다.

1. 요청의 복사본을 보냅니다. 다시 보낼 수 있도록 body는 버퍼에 담아 둡니다.
2. 이번이 허용된 마지막 시도이거나 `when(response)`가 `false`를 반환하면 응답을 그대로 돌려줍니다.
3. 그렇지 않으면 이전 응답 body를 버리고 `retryDelay(response, i)`를 호출합니다. `Duration`을 반환하면 그만큼 기다리고, `null`을 반환하면 `delay(i)`만큼 기다립니다.
4. `onRetry`를 호출하고 1번으로 돌아갑니다.

소스와 패키지 테스트에서 확인할 수 있는 세부 사항은 다음과 같습니다.

- **`retryDelay`는 동기 함수입니다.** `Future`가 아니라 `Duration?`을 반환하므로 비동기로 무언가를 조회할 수 없습니다.
- **응답 때문에 재시도할 때만 호출됩니다.** `whenError`가 `true`를 반환해서 재시도하는 경우(예: `SocketException`)에는 응답이 없으므로 `delay`가 쓰입니다.
- **`null`은 "평소 backoff를 써라"라는 뜻입니다.** 그래서 이해할 수 있는 응답만 골라서 처리하면 됩니다.
- **`onRetry`는 대기가 끝난 뒤, 다음 요청을 보내기 직전에 호출됩니다.** 여기서 찍은 로그는 429를 받은 시점이 아니라 다음 요청이 나가는 시점을 나타냅니다.

## 또 하나의 수정: when 안에서 body 읽기

어떤 API는 재시도 여부를 body에 담아 보냅니다. JSON 에러 코드 같은 식으로요. 1.6.0에서는 `when`이 `(response as StreamedResponse).stream`을 읽으면, 이후 `RetryClient`가 같은 single-subscription 스트림을 비우려고 다시 listen하다가 `Bad state: Stream has already been listened to.` 예외를 던졌습니다. 1.7.0의 `RetryClient`는 이 경우를 잡아 줍니다. 503 응답의 body를 읽고 `true`를 반환하는 `when`과, 재시도하면 200을 주는 서버로 두 버전을 똑같이 확인해 봤습니다. 1.6.0에서는 그 `StateError`가 났고, 1.7.0에서는 `200 ok`가 돌아왔습니다.

다만 1.7.0의 doc 주석에도 적혀 있듯이 아직 함정이 하나 남아 있습니다. body는 한 번만 읽을 수 있습니다. `when`이 body를 읽고 `false`를 반환하면 응답은 이미 스트림이 소비된 상태로 호출한 쪽에 돌아가고, `client.get()`이 `StateError`를 던집니다. 그러니 body는 재시도할 상태 코드일 때만 읽거나, 아래 클라이언트처럼 헤더만 보세요.

## 서버 지시를 따르는 클라이언트

`Retry-After`는 두 가지 형식이 있습니다(RFC 9110, 10.2.3절). 초 단위 숫자(`Retry-After: 120`)이거나 HTTP-date(`Retry-After: Wed, 23 Dec 2026 09:00:30 GMT`)입니다. `RetryClient` doc 주석의 예제는 초 단위만 처리합니다. `http`가 이미 의존하는 `package:http_parser`에 `parseHttpDate`가 있는데, `dart:io`의 `HttpDate`와 달리 웹을 포함한 모든 플랫폼에서 동작합니다.

```dart
import 'package:http_parser/http_parser.dart';

final _delaySeconds = RegExp(r'^\d+$');

/// Parses a `Retry-After` value (RFC 9110, section 10.2.3).
///
/// The header is either a number of seconds or an HTTP-date.
/// Returns null if the value is missing or malformed.
Duration? parseRetryAfter(String? value, {DateTime? now}) {
  if (value == null) return null;
  final text = value.trim();

  if (_delaySeconds.hasMatch(text)) {
    return Duration(seconds: int.parse(text));
  }

  try {
    final until = parseHttpDate(text);
    final wait = until.difference(now ?? DateTime.now().toUtc());
    return wait.isNegative ? Duration.zero : wait;
  } on FormatException {
    return null;
  }
}
```

정규식은 RFC 문법(`delay-seconds = 1*DIGIT`)을 그대로 따릅니다. `int.tryParse`를 쓰면 `-5`나 `+5`도 통과합니다. 선택 파라미터 `now`는 날짜 형식을 테스트하기 위한 것입니다.

이제 클라이언트입니다.

```dart
import 'dart:math';

import 'package:http/http.dart' as http;
import 'package:http/retry.dart';

import 'retry_after.dart';

const _retryableStatus = {429, 503};
final _random = Random();

/// Wraps [inner] so that 429 and 503 responses are retried,
/// waiting as long as the server asks via `Retry-After`.
http.Client createApiClient(
  http.Client inner, {
  int retries = 3,
  Duration maxServerWait = const Duration(seconds: 20),
  bool honorRetryAfter = true,
  void Function(String message)? log,
}) {
  return RetryClient(
    inner,
    retries: retries,
    when: (response) {
      if (!_retryableStatus.contains(response.statusCode)) return false;
      final wait = parseRetryAfter(response.headers['retry-after']);
      // Hand the response back instead of sleeping for minutes.
      return wait == null || wait <= maxServerWait;
    },
    retryDelay: honorRetryAfter
        ? (response, retryCount) =>
            parseRetryAfter(response.headers['retry-after'])
        : null,
    // Fallback when there is no usable Retry-After: "full jitter" backoff.
    delay: (retryCount) =>
        const Duration(milliseconds: 500) *
        pow(2, retryCount) *
        _random.nextDouble(),
    onRetry: (request, response, retryCount) => log?.call(
      'retry #${retryCount + 1} of ${request.method} ${request.url.path} '
      'after ${response?.statusCode}',
    ),
  );
}
```

각 부분에는 이유가 있습니다.

- **`when`에 429를 추가했습니다.** 기본값은 503만 재시도하지만, RFC 6585가 rate limiting용으로 정의한 상태 코드는 429이고 여기에도 `Retry-After`가 붙을 수 있습니다.
- **상한 검사는 `retryDelay`가 아니라 `when`에 둡니다.** `retryDelay`는 얼마나 기다릴지만 정할 수 있고 재시도를 취소할 수는 없습니다. 서버가 `Retry-After: 3600`이라고 하면, 폰에서는 `Future`를 한 시간 동안 붙잡고 있는 것보다 응답을 돌려주고 UI에서 "잠시 후 다시 시도해 주세요"라고 보여 주는 게 맞습니다. `when`에서 `false`를 반환하면 그렇게 됩니다.
- **fallback에는 jitter를 넣었습니다.** 헤더가 없으면 0부터 0.5초 × 2ⁿ 사이의 랜덤 값만큼 기다립니다(아래 AWS Architecture Blog 글의 "full jitter" 방식). 많은 클라이언트가 같은 순간에 실패했을 때, 랜덤 대기는 재시도가 한꺼번에 다시 몰리지 않게 흩어 줍니다.
- **헤더 이름은 소문자입니다.** `BaseResponse.headers` 문서에 이름이 소문자로 바뀐다고 적혀 있으니, 실제 응답에서는 `'retry-after'`가 맞는 키입니다. (1.7.0의 "Preserve header cases in IOClient" 항목은 내가 보내는 요청 헤더 이야기입니다.)
- **`honorRetryAfter`**는 데모에서 두 동작을 비교하려고 넣은 것뿐입니다.

## 깐깐한 서버에 붙여 보기

차이를 직접 보려고 깐깐한 rate limiter처럼 동작하는 로컬 서버를 만들었습니다. 첫 요청에는 `429`와 `Retry-After: 2`를 줍니다. 그다음 제때 온 요청에는 2초 뒤를 가리키는 HTTP-date와 함께 `503`을 줍니다. 그 뒤로는 `200`을 돌려줍니다. 안내한 시각보다 일찍 온 요청은 다시 `429`를 받습니다.

```dart
import 'dart:io';

import 'package:http/http.dart' as http;
import 'package:http_parser/http_parser.dart';
import 'package:retry_demo/api_client.dart';

/// A strict rate limiter: it answers 429, then 503, then 200, and
/// rejects any request that arrives before its announced Retry-After.
Future<HttpServer> startServer(Stopwatch clock) async {
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  var step = 0;
  var notBefore = DateTime.utc(2000);

  server.listen((request) async {
    final now = DateTime.now().toUtc();
    final res = request.response;
    final t = (clock.elapsedMilliseconds / 1000).toStringAsFixed(2);

    if (now.isBefore(notBefore)) {
      final left = notBefore.difference(now).inMilliseconds / 1000;
      print('  server t=${t}s: too early -> 429');
      res
        ..statusCode = 429
        ..headers.set('retry-after', '${left.ceil()}');
    } else if (step == 0) {
      step++;
      notBefore = now.add(const Duration(seconds: 2));
      print('  server t=${t}s: 429, Retry-After: 2');
      res
        ..statusCode = 429
        ..headers.set('retry-after', '2');
    } else if (step == 1) {
      step++;
      // HTTP-dates have one-second resolution, so round-trip the value.
      final date = formatHttpDate(now.add(const Duration(seconds: 2)));
      notBefore = parseHttpDate(date);
      print('  server t=${t}s: 503, Retry-After: $date');
      res
        ..statusCode = 503
        ..headers.set('retry-after', date);
    } else {
      print('  server t=${t}s: 200');
      res.write('ok');
    }
    await res.close();
  });
  return server;
}

Future<void> run({required bool honorRetryAfter}) async {
  print('honorRetryAfter: $honorRetryAfter');
  final clock = Stopwatch()..start();
  final server = await startServer(clock);
  final client = createApiClient(
    http.Client(),
    honorRetryAfter: honorRetryAfter,
    log: (m) => print('  client: $m'),
  );
  try {
    final url = Uri.http('127.0.0.1:${server.port}', '/scores');
    final response = await client.get(url);
    final t = (clock.elapsedMilliseconds / 1000).toStringAsFixed(2);
    print('  result: ${response.statusCode} after ${t}s\n');
  } finally {
    client.close();
    await server.close();
  }
}

Future<void> main() async {
  await run(honorRetryAfter: true);
  await run(honorRetryAfter: false);
}
```

`dart run bin/demo.dart`의 출력입니다.

```text
honorRetryAfter: true
  server t=0.14s: 429, Retry-After: 2
  client: retry #1 of GET /scores after 429
  server t=2.15s: 503, Retry-After: Tue, 22 Dec 2026 22:44:20 GMT
  client: retry #2 of GET /scores after 503
  server t=3.62s: 200
  result: 200 after 3.63s

honorRetryAfter: false
  server t=0.00s: 429, Retry-After: 2
  client: retry #1 of GET /scores after 429
  server t=0.50s: too early -> 429
  client: retry #2 of GET /scores after 429
  server t=1.11s: too early -> 429
  client: retry #3 of GET /scores after 429
  server t=2.31s: 503, Retry-After: Tue, 22 Dec 2026 22:44:24 GMT
  result: 503 after 2.31s
```

다섯 번 돌려 봤습니다. `retryDelay`를 쓰면 다섯 번 모두 3.34~4.00초 뒤에 `200`으로 끝났고, 재시도는 세 번 중 두 번만 썼습니다. 쓰지 않으면 다섯 번 모두 실패했습니다. 세 번은 `429`, 두 번은 `503`이었고 0.90~2.62초 만에 끝났습니다. `retryDelay`가 없는 클라이언트가 "더 빨랐던" 건 서버가 이미 거절하겠다고 한 요청에 재시도를 다 써 버리고 일찍 포기했기 때문일 뿐입니다.

출력에서 두 가지를 더 볼 수 있습니다. 두 번째 대기는 2초가 아니라 약 1.5초였습니다. HTTP-date는 초 단위까지만 있어서 서버 쪽 시각이 내림되기 때문입니다. 그리고 `onRetry`의 로그는 앞에서 설명한 대로 대기가 끝난 뒤, 다음 서버 로그 바로 앞에 찍힙니다.

## 기다리지 않고 테스트하기

진짜로 기다리면 테스트가 느려집니다. `RetryClient`는 `Future.delayed`로 기다리므로 `fake_async`로 시간을 건너뛸 수 있고, 네트워크는 `package:http/testing.dart`의 `MockClient`로 대신합니다.

```dart
import 'package:fake_async/fake_async.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:retry_demo/api_client.dart';
import 'package:retry_demo/retry_after.dart';
import 'package:test/test.dart';

void main() {
  group('parseRetryAfter', () {
    final now = DateTime.utc(2026, 12, 23, 9);

    test('delay-seconds', () {
      expect(parseRetryAfter('120'), const Duration(minutes: 2));
    });

    test('HTTP-date', () {
      expect(
        parseRetryAfter('Wed, 23 Dec 2026 09:00:30 GMT', now: now),
        const Duration(seconds: 30),
      );
    });

    test('a date in the past means "now"', () {
      expect(
        parseRetryAfter('Wed, 23 Dec 2026 08:59:00 GMT', now: now),
        Duration.zero,
      );
    });

    test('garbage is ignored', () {
      expect(parseRetryAfter('soon'), isNull);
      expect(parseRetryAfter('-5'), isNull);
      expect(parseRetryAfter(null), isNull);
    });
  });

  test('waits exactly as long as Retry-After says', () {
    fakeAsync((async) {
      final calls = <Duration>[];
      final client = createApiClient(
        MockClient((request) async {
          calls.add(async.elapsed);
          return calls.length == 1
              // MockClient does not lowercase header names for you.
              ? http.Response('', 429, headers: {'retry-after': '7'})
              : http.Response('ok', 200);
        }),
      );

      http.Response? response;
      client.get(Uri.https('api.example.com', '/scores')).then(
            (r) => response = r,
          );
      async.elapse(const Duration(seconds: 10));

      expect(calls, [Duration.zero, const Duration(seconds: 7)]);
      expect(response?.statusCode, 200);
    });
  });

  test('gives up at once when the server asks for too long', () async {
    var calls = 0;
    final client = createApiClient(
      MockClient((request) async {
        calls++;
        return http.Response('', 503, headers: {'retry-after': '3600'});
      }),
    );

    final response = await client.get(Uri.https('api.example.com', '/'));

    expect(response.statusCode, 503);
    expect(calls, 1);
  });
}
```

`dart test`는 `+6: All tests passed!`를 출력했습니다. Flutter 3.50.4 앱에서도 두 가지만 바꾸면 같은 파일이 `flutter test`로 통과했습니다. `package:test/test.dart` 대신 `package:flutter_test/flutter_test.dart`를 import하고, `fake_async`를 dev dependency로 추가하는 것입니다. `flutter analyze`도 문제를 보고하지 않았습니다. mock 안의 주석에도 이유가 있습니다. 직접 확인해 보니 `{'Retry-After': '7'}`로 만든 `Response`는 대문자를 그대로 유지해서 `headers['retry-after']`가 `null`을 반환합니다. 그렇게 작성한 테스트는 헤더 대신 backoff가 쓰인 채로 엉뚱한 이유로 통과할 수 있습니다.

## 트레이드오프와 한계

**다시 보내도 안전한 요청만 재시도하세요.** `RetryClient`는 HTTP 메서드를 보지 않습니다. `GET`과 똑같이 `POST`도 다시 보냅니다. RFC 9110(9.2.2절)은 반복해도 안전하다는 걸 알 수 있는 경우가 아니면 클라이언트가 non-idempotent 요청을 자동으로 재시도하지 말아야 한다(SHOULD NOT)고 말합니다. 429는 보통 서버가 요청을 처리하지 않았다는 뜻이지만, 프록시가 준 503은 그걸 알려 주지 않을 수도 있습니다. 재시도 클라이언트는 조회에 쓰고, 쓰기 요청에는 API가 idempotency key 같은 것을 지원할 때만 쓰세요.

**Flutter 웹에서는 서버 쪽 변경이 필요합니다.** 브라우저에서 JavaScript는 CORS safelist(`Cache-Control`, `Content-Language`, `Content-Length`, `Content-Type`, `Expires`, `Last-Modified`, `Pragma`)에 있거나 `Access-Control-Expose-Headers`에 나열된 응답 헤더만 읽을 수 있습니다. `Retry-After`는 safelist에 없습니다. API가 다른 origin에 있고 이 헤더를 노출하지 않으면 웹에서는 `response.headers['retry-after']`가 `null`이고, 클라이언트는 조용히 jitter로 넘어갑니다. 같은 코드가 Android와 웹에서 다르게 동작하는 셈이니 백엔드와 꼭 확인하세요.

**전체 대기 시간을 계산해 두세요.** `retries: 3`과 `maxServerWait: 20초`라면 최악의 경우 호출 하나가 1분 가까이 걸립니다. 기다리는 화면에 맞게 값을 정하세요.

**요청 body는 메모리에 남습니다.** 클래스 문서에 `RetryClient`가 다시 보내기 위해 요청 데이터를 복사한다는 경고가 있습니다. 큰 업로드라면 신경 써야 합니다.

**재시도 계층은 하나만 두세요.** `dio`, GraphQL 클라이언트, 생성된 SDK를 쓴다면, 그 `Client`를 감싸기 전에 이미 재시도를 하고 있는지 확인하세요. 두 계층이 겹치면 시도 횟수가 곱해집니다.

## 1.7.0의 다른 변경 사항

changelog에 따르면 1.7.0은 `BrowserClient`용 `BrowserCredentialsMode`(`omit` 포함)를 추가했고, `IOClient`에서 요청 헤더의 대소문자를 유지하며, body 없는 `GET`/`HEAD` 요청을 `Transfer-Encoding: chunked`로 보내지 않게 바뀌었습니다. `contentLength` 없이 비어 있지 않은 body를 스트리밍하는 `GET`이나 `HEAD`는 이제 예외를 던집니다. 또 `abortTrigger`가 응답보다 오래 살아 있을 때의 누수를 고쳤고, 상대 경로 redirect 후 `IOClient`가 `BaseResponseWithUrl.url`로 상대 경로 `Uri`만 돌려주던 버그도 고쳤습니다. 최소 SDK는 Dart 3.5가 됐습니다. 제가 직접 테스트한 것은 `RetryClient` 관련 변경 두 가지뿐이고, 나머지는 changelog 내용입니다.

## 정리

- `http: ^1.7.0`으로 올리고 `retryDelay`로 `Retry-After`를 따르세요. 이게 없으면 `RetryClient`는 헤더를 볼 수 없어서 재시도를 낭비합니다.
- `Retry-After`의 두 형식을 모두 처리하세요. 날짜 형식은 `http_parser`의 `parseHttpDate`로 모든 플랫폼에서 처리할 수 있습니다.
- `when`에 429를 추가하고, "너무 길면 포기" 상한도 `when`에 두세요. `retryDelay`는 대기 시간만 정할 수 있습니다.
- `when`에서 body는 재시도할 응답일 때만 읽으세요. 1.7.0이 재시도 경로의 크래시는 고쳤지만, body는 여전히 한 번만 읽을 수 있습니다.
- `fake_async`와 `MockClient`로 테스트하고, mock에서는 헤더 이름을 소문자로 쓰세요.
- 웹에서는 백엔드에 `Retry-After`를 `Access-Control-Expose-Headers`에 추가해 달라고 요청하세요.

## References

- package:http changelog (1.7.0): https://pub.dev/packages/http/changelog
- pub.dev의 package:http 1.7.0 (배포일, 소스 아카이브): https://pub.dev/packages/http/versions/1.7.0
- `retryDelay`를 추가한 pull request (#2002), 저장소 clone의 squash 커밋으로 확인: https://github.com/dart-lang/http/pull/2002
- `when`이 응답 스트림을 읽는 문제를 고친 pull request (#2040), squash 커밋으로 확인: https://github.com/dart-lang/http/pull/2040
- http-v1.7.0 태그의 `RetryClient` 소스: https://github.com/dart-lang/http/blob/http-v1.7.0/pkgs/http/lib/retry.dart
- `BaseResponse.headers` 문서 (소문자 이름, CORS 관련 설명): https://github.com/dart-lang/http/blob/http-v1.7.0/pkgs/http/lib/src/base_response.dart
- package:http_parser (`parseHttpDate`): https://pub.dev/packages/http_parser
- RFC 9110, 10.2.3절 (Retry-After)과 9.2.2절 (idempotent 메서드): https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 6585, 4절 (429 Too Many Requests): https://www.rfc-editor.org/rfc/rfc6585.html
- Fetch Standard, CORS-safelisted response-header name: https://fetch.spec.whatwg.org/#cors-safelisted-response-header-name
- AWS Architecture Blog, "Exponential Backoff And Jitter": https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
- Flutter 릴리스 매니페스트 (3.50.4, Dart 3.14.4): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
