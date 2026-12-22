---
title: "Honoring Retry-After in Flutter apps with package:http 1.7's RetryClient.retryDelay"
tags: [flutter, dart, networking, http]
---

When an API says "slow down", it usually says how long to wait. Servers send `429 Too Many Requests` or `503 Service Unavailable` with a `Retry-After` header. A client that ignores the header and retries on its own timer just gets rejected again and uses up its retries.

`package:http` is the Dart team's HTTP package, and many Flutter apps use it directly or through other packages. Its `RetryClient` could not follow `Retry-After` until now: the wait before each retry came from a callback that only got the retry number. Version 1.7.0, published on pub.dev on December 10, 2026, adds a `retryDelay` callback that gets the response. The same release also fixes a `StateError` that happened when your `when` callback read the response body.

This post shows how the new callback fits into `RetryClient`'s retry loop and gives you a small, tested client that handles both forms of `Retry-After`. It also covers the cases where retrying automatically is a bad idea.

## Versions used

| Component | Version |
|---|---|
| Dart SDK | 3.14.4 stable (standalone, Linux x64) |
| Flutter | 3.50.4 stable (Dart 3.14.4), used to run the same tests with `flutter test` |
| http | 1.7.0 (compared with 1.6.0 where noted) |
| http_parser | 4.1.3 |
| test / fake_async | 1.34.0 / 1.3.3 |

All output below was copied from runs on that setup. Your timings will be a little different, because the fallback delay is random.

## Background: what RetryClient did before 1.7

`RetryClient` lives in `package:http/retry.dart`. It wraps any other `Client`: the default `IOClient` on mobile and desktop, `BrowserClient` on the web, or the native clients from `cupertino_http` and `cronet_http`. Before 1.7.0, these were its main options:

- `retries`: how many times to retry (default 3, so at most 4 requests).
- `when(response)`: should this response be retried? By default, only status code 503.
- `whenError(error, stackTrace)`: should this exception be retried? By default, no.
- `delay(retryCount)`: how long to wait before retry number `retryCount`, counted from zero. By default 500 ms, multiplied by 1.5 for each retry.
- `onRetry(request, response, retryCount)`: a hook for logging.

The problem is the `delay` signature. It only gets an `int`. If the server answers `Retry-After: 2`, you can't get that value into `delay`, and the default timer (0.5 s, 0.75 s, 1.125 s) runs out of retries in under 2.5 seconds. The client tries three times while the server is still saying no.

## How retryDelay works

Here is the 1.7.0 constructor, slightly simplified (the real one stores `inner` in a private field):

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

`RetryClient.withDelays` gets the same parameter. Reading `send()` in `lib/retry.dart` gives the exact order for each attempt:

1. Send a copy of the request. The body is buffered so that it can be sent again.
2. If this was the last allowed attempt, or `when(response)` returns `false`, return the response.
3. Otherwise discard the old response body, then call `retryDelay(response, i)`. If it returns a `Duration`, wait that long. If it returns `null`, wait `delay(i)`.
4. Call `onRetry`, then go back to step 1.

These details follow from the source and the package's tests:

- **`retryDelay` is synchronous.** It returns `Duration?`, not a `Future`, so it can't look anything up asynchronously.
- **It only runs for retries caused by a response.** If a retry happens because `whenError` returned `true` (a `SocketException`, for example), there is no response, and `delay` is used.
- **`null` means "use the normal backoff"**, so you can handle only the responses you understand.
- **`onRetry` runs after the wait**, just before the next request is sent. A log line from it marks the moment the next request goes out, not the moment the 429 arrived.

## The other fix: reading the body inside when

Some APIs put the retry decision in the body, for example a JSON error code. In 1.6.0, if `when` read `(response as StreamedResponse).stream`, `RetryClient` later tried to listen to the same single-subscription stream to drain it. That threw `Bad state: Stream has already been listened to.` In 1.7.0, `RetryClient` catches that case. I ran the same check against both versions: a `when` that reads the body of a 503 and returns `true`, then a 200 on the retry. With 1.6.0 it threw that `StateError`; with 1.7.0 it returned `200 ok`.

There is still a catch, and the 1.7.0 doc comment says so. A body can only be read once. If `when` reads the body and then returns `false`, the response goes back to the caller with its stream already used up. `client.get()` then throws a `StateError`. So read the body only for status codes that you are going to retry, or use headers only, like the client below.

## A client that follows the server's instructions

`Retry-After` comes in two forms (RFC 9110, section 10.2.3): a number of seconds (`Retry-After: 120`) or an HTTP-date (`Retry-After: Wed, 23 Dec 2026 09:00:30 GMT`). The example in the `RetryClient` doc comment only handles seconds. `package:http_parser`, which `http` already depends on, has `parseHttpDate`. It works on all platforms, including the web, unlike `HttpDate` from `dart:io`.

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

The regular expression follows the RFC grammar (`delay-seconds = 1*DIGIT`). `int.tryParse` would also accept `-5` and `+5`. The optional `now` parameter makes the date case testable.

Now the client:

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

Each piece has a reason:

- **429 is added to `when`.** The default only retries 503, but 429 is the status RFC 6585 defines for rate limiting, and it may carry `Retry-After`.
- **The limit is in `when`, not `retryDelay`.** `retryDelay` can only choose how long to wait; it can't cancel the retry. If a server says `Retry-After: 3600`, the right thing on a phone is to return the response and let the UI say "try again later", not to keep a `Future` waiting for an hour. Returning `false` from `when` does that.
- **The fallback uses jitter.** When there is no header, the delay is a random value between zero and 0.5 s × 2ⁿ (the "full jitter" strategy from the AWS Architecture Blog post below). If many clients failed at the same moment, random delays spread their retries out instead of sending them all at once again.
- **Header names are lowercase.** `BaseResponse.headers` documents that names are lowercased, so `'retry-after'` is the right key for real responses. (The 1.7.0 entry "Preserve header cases in IOClient" is about request headers that you send.)
- **`honorRetryAfter`** exists only so the demo can compare the two behaviors.

## Running it against a strict server

To see the difference, I wrote a local server that acts like a strict rate limiter. The first request gets `429` with `Retry-After: 2`. The next on-time request gets `503` with an HTTP-date two seconds ahead. After that it returns `200`. Any request that arrives before the announced time gets `429` again.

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

Output of `dart run bin/demo.dart`:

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

I ran it five times. With `retryDelay`, every run ended in `200` after 3.34 to 4.00 seconds, using two of the three retries. Without it, every run failed: three times with `429` and twice with `503`, after 0.90 to 2.62 seconds. The client without `retryDelay` was "faster" only because it gave up sooner, after spending all its retries on requests the server had already said it would reject.

Two more things show in the output. The second wait was about 1.5 s, not 2 s: an HTTP-date only has whole seconds, so the server's own time rounds down. And `onRetry`'s log line appears just before the next server line, after the wait, as described above.

## Testing it without waiting

Real waits make slow tests. `RetryClient` waits with `Future.delayed`, so `fake_async` can skip the time, and `MockClient` from `package:http/testing.dart` replaces the network:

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

`dart test` printed `+6: All tests passed!`. In a Flutter 3.50.4 app, the same file passed with `flutter test` after two changes: importing `package:flutter_test/flutter_test.dart` instead of `package:test/test.dart`, and adding `fake_async` as a dev dependency. `flutter analyze` reported no issues. The comment in the mock is there for a reason: I checked, and a `Response` built with `{'Retry-After': '7'}` keeps the capital letters, so `headers['retry-after']` returns `null`. A test written that way would pass for the wrong reason, with the backoff used instead of the header.

## Trade-offs and limits

**Only retry requests that are safe to repeat.** `RetryClient` doesn't look at the HTTP method. It will send a `POST` again just like a `GET`. RFC 9110 (section 9.2.2) says a client SHOULD NOT automatically retry a non-idempotent request unless it knows the request is safe to repeat. A 429 usually means the server didn't process the request, but a 503 from a proxy may not tell you that. Use the retrying client for reads, and for writes only when the API supports idempotency keys or similar.

**Flutter web needs a server change.** In the browser, JavaScript can only read response headers that are on the CORS safelist (`Cache-Control`, `Content-Language`, `Content-Length`, `Content-Type`, `Expires`, `Last-Modified`, `Pragma`) or listed in `Access-Control-Expose-Headers`. `Retry-After` is not on the safelist. If the API is on another origin and doesn't expose the header, `response.headers['retry-after']` is `null` on the web. The client then quietly falls back to jitter. Same code, different behavior on Android and on the web, so check this with your backend.

**Count the total wait.** With `retries: 3` and `maxServerWait: 20 s`, one call can take about a minute in the worst case. Choose these values for the screen that is waiting.

**The request body is held in memory.** The class documentation warns that `RetryClient` copies the request data so it can resend it. That matters for large uploads.

**Use one retry layer.** If you use `dio`, a GraphQL client, or a generated SDK, check whether it already retries before you wrap its `Client`. Two layers multiply the number of attempts.

## Other changes in 1.7.0

According to the changelog, 1.7.0 also adds `BrowserCredentialsMode` (including `omit`) for `BrowserClient`, preserves the case of request headers in `IOClient`, and stops `IOClient` from sending bodyless `GET`/`HEAD` requests with `Transfer-Encoding: chunked`. A `GET` or `HEAD` that streams a non-empty body without a `contentLength` now throws. It also fixes a leak when an `abortTrigger` outlives its response, and fixes `IOClient` returning a bare relative `BaseResponseWithUrl.url` after a relative redirect. The minimum SDK is now Dart 3.5. I only tested the two `RetryClient` changes; the rest is from the changelog.

## Takeaways

- Update to `http: ^1.7.0` and use `retryDelay` to follow `Retry-After`. Without it, `RetryClient` can't see the header and wastes its retries.
- Handle both forms of `Retry-After`. `parseHttpDate` from `http_parser` covers the date form on every platform.
- Add 429 to `when`, and put the "too long, give up" limit in `when`, because `retryDelay` can only choose a wait.
- Read the body in `when` only for responses you will retry. 1.7.0 fixes the crash in the retry path, but a body can still only be read once.
- Test with `fake_async` and `MockClient`, and use lowercase header names in mocks.
- On the web, ask the backend to add `Retry-After` to `Access-Control-Expose-Headers`.

## References

- package:http changelog (1.7.0): https://pub.dev/packages/http/changelog
- package:http 1.7.0 on pub.dev (publish date and source archive): https://pub.dev/packages/http/versions/1.7.0
- Pull request adding `retryDelay` (#2002), read from the squash commit in a clone of the repository: https://github.com/dart-lang/http/pull/2002
- Pull request fixing `when` reading the response stream (#2040), read from the squash commit: https://github.com/dart-lang/http/pull/2040
- `RetryClient` source at the http-v1.7.0 tag: https://github.com/dart-lang/http/blob/http-v1.7.0/pkgs/http/lib/retry.dart
- `BaseResponse.headers` documentation (lowercase names, CORS note): https://github.com/dart-lang/http/blob/http-v1.7.0/pkgs/http/lib/src/base_response.dart
- package:http_parser (`parseHttpDate`): https://pub.dev/packages/http_parser
- RFC 9110, section 10.2.3 (Retry-After) and section 9.2.2 (idempotent methods): https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 6585, section 4 (429 Too Many Requests): https://www.rfc-editor.org/rfc/rfc6585.html
- Fetch Standard, CORS-safelisted response-header name: https://fetch.spec.whatwg.org/#cors-safelisted-response-header-name
- AWS Architecture Blog, "Exponential Backoff And Jitter": https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
- Flutter release manifest (3.50.4, Dart 3.14.4): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
