---
title: "dio 5.12: typed exceptions from interceptors with rejectCustom, and the receiveTimeout fix to take with it"
tags: [flutter, dart, dio, networking]
---

## Why this matters

If your Flutter app talks to an API through `dio`, your error handling probably looks like this: an interceptor notices a 401, and every caller then writes `on DioException catch (e)` and digs through `e.error` or `e.response?.statusCode` to work out what happened. Until now dio gave you no way to let a caller write `on SessionExpired catch (e)` for an exception your interceptor created, unless that exception was itself a `DioException`.

dio 5.12.0, published on pub.dev on 2026-12-28, adds an opt-in for this: `DioException.custom(...)` and `handler.rejectCustom(...)`. The same release also fixes a regression from 5.11.1 that can make `receiveTimeout` fire on a healthy streamed download when the consumer is slow. I ran both against a local server on the Dart VM. This post covers what the new API does, two behaviours that can surprise you (one of them shows up in token-refresh interceptors), and why the timeout fix alone is a reason to upgrade.

## Background: how dio surfaces interceptor errors

dio runs request, response and error interceptors as a chain. Each callback gets a handler and must call `next`, `resolve` or `reject`. At the end of `Dio.fetch`, whatever error reached the end of the chain is normalized into a `DioException` and thrown to the caller.

That normalization is why a plain `throw` inside an interceptor does not reach your caller as itself. dio catches it and wraps it in a `DioException` of type `unknown`, with your exception in `error`. The only way to get a specific type at the `await` was to make your exception a subclass of `DioException`. That works, but it ties your domain errors to the HTTP client.

The request to unwrap custom errors was dio issue #1950. The 5.12.0 changelog describes the result as "an opt-in way for interceptors to throw a custom exception type to the caller, via `DioException.custom(...)` and `handler.rejectCustom(...)`, so `on MyException catch (e)` matches at the `await` instead of always seeing a `DioException`."

## How it works

The new API is small:

- `DioException.custom(Object error, {required RequestOptions requestOptions, StackTrace? stackTrace, Response? response, String? message})` is a factory that returns a private subclass, `_CustomDioException`, with `type: DioExceptionType.unknown`.
- `rejectCustom(Object error, RequestOptions requestOptions, [bool callFollowingErrorInterceptor = false])` is a shortcut for `reject(DioException.custom(error, requestOptions: requestOptions), ...)`. It is added to `RequestInterceptorHandler`, `ResponseInterceptorHandler` and `ErrorInterceptorHandler` as extension methods, not instance methods. The source comments say this is so that classes that `implements` those handlers do not break.
- `isCustom` is an extension getter on `DioException`. It is true for exceptions created by `DioException.custom`, by `rejectCustom`, and for their `copyWith` copies.

While the error moves through the chain it is still a `DioException`, so later error interceptors see a normal `DioException` object. Only at the end of `Dio.fetch` does dio check `isCustom`. If it is true and `error` is not null, dio calls `Error.throwWithStackTrace(error, stackTrace)` instead of throwing the wrapper. Subclasses of `DioException` that you write yourself are not affected: `isCustom` is false for them and they reach the caller as before.

## Running it

Setup: Dart SDK 3.14.5 stable (the current Dart stable; Flutter 3.50.4 stable bundles Dart 3.14.4), on Linux x64. There are two scratch projects that differ only in the pinned dio version:

```yaml
name: dio_demo
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  dio: 5.12.0
```

The other project pins `dio: 5.11.1`. Every script runs with `dart run` against a local `HttpServer`. No Flutter app, device or web build was involved. dio's interceptor pipeline is plain Dart and runs the same way in a Flutter app, but I did not run these scripts inside one.

The server is minimal. `/me` returns 200 only with the right bearer token, and every other request gets a 401:

```dart
import 'dart:io';

/// A tiny local API: /me needs `Authorization: Bearer good`,
/// /refresh always answers 401 (the refresh token has expired).
Future<HttpServer> startServer() async {
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  server.listen((req) {
    final auth = req.headers.value('authorization');
    final ok = req.uri.path == '/me' && auth == 'Bearer good';
    req.response
      ..statusCode = ok ? 200 : 401
      ..write(ok ? '{"name":"kim"}' : '{"error":"unauthorized"}')
      ..close();
  });
  return server;
}
```

The first script compares a plain `throw`, `rejectCustom`, and `rejectCustom` followed by a second, logging error interceptor:

```dart
import 'package:dio/dio.dart';

import 'server.dart';

class SessionExpired implements Exception {
  SessionExpired(this.path);
  final String path;
  @override
  String toString() => 'SessionExpired($path)';
}

Future<void> call(String label, Dio dio) async {
  try {
    await dio.get<String>('/me');
  } on SessionExpired catch (e) {
    print('$label: caught $e');
  } on DioException catch (e) {
    print('$label: DioException(${e.type.name}, error: ${e.error}, '
        'isCustom: ${e.isCustom})');
  }
}

void main() async {
  final server = await startServer();
  Dio client() => Dio(BaseOptions(baseUrl: 'http://127.0.0.1:${server.port}'));

  // 1. Throwing from an interceptor: wrapped in a DioException.
  final a = client()
    ..interceptors.add(InterceptorsWrapper(onError: (err, handler) {
      if (err.response?.statusCode == 401) {
        throw SessionExpired(err.requestOptions.path);
      }
      handler.next(err);
    }));
  await call('throw', a);

  // 2. rejectCustom: the caller sees SessionExpired itself.
  final b = client()
    ..interceptors.add(InterceptorsWrapper(onError: (err, handler) {
      if (err.response?.statusCode == 401) {
        return handler.rejectCustom(
            SessionExpired(err.requestOptions.path), err.requestOptions);
      }
      handler.next(err);
    }));
  await call('rejectCustom', b);

  // 3. An error interceptor added after it is skipped, unless
  //    callFollowingErrorInterceptor is true.
  for (final follow in [false, true]) {
    final c = client()
      ..interceptors.addAll([
        InterceptorsWrapper(onError: (err, handler) {
          if (err.response?.statusCode == 401) {
            return handler.rejectCustom(
                SessionExpired(err.requestOptions.path),
                err.requestOptions,
                follow);
          }
          handler.next(err);
        }),
        InterceptorsWrapper(onError: (err, handler) {
          print('  logger saw ${err.runtimeType}, isCustom: ${err.isCustom}');
          handler.next(err);
        }),
      ]);
    print('follow=$follow');
    await call('  result', c);
  }

  await server.close(force: true);
}
```

Output with dio 5.12.0:

```text
throw: DioException(unknown, error: SessionExpired(/me), isCustom: false)
rejectCustom: caught SessionExpired(/me)
follow=false
  result: caught SessionExpired(/me)
follow=true
  logger saw _CustomDioException, isCustom: true
  result: caught SessionExpired(/me)
```

Three things to note:

1. **A plain `throw` is still wrapped.** Upgrading changes nothing for existing interceptors. The feature only applies when you call it.
2. **`rejectCustom` works as described.** The caller's `on SessionExpired` clause matches, and the `on DioException` clause is not used.
3. **Later error interceptors do not run by default.** Like `reject`, `rejectCustom` ends the error chain unless you pass `true` as its optional third positional argument, `callFollowingErrorInterceptor`. If you rely on a logging or crash-reporting interceptor that runs after your auth interceptor, it will not see these errors. Either pass `true` or put the logger first. When it does run, it gets a `DioException` (the private `_CustomDioException`) with `isCustom == true`, not your `SessionExpired`, so a logger that reads `err.type` will report `unknown`.

## The token-refresh trap

The README warns about this in one sentence: requests that an interceptor sends through the same `dio` instance "throw the custom exception as well, not a `DioException`." Here is what happens in a typical refresh interceptor written before 5.12, once `rejectCustom` has been added for the refresh call:

```dart
import 'package:dio/dio.dart';

import 'server.dart';

class SessionExpired implements Exception {
  @override
  String toString() => 'SessionExpired';
}

/// On a 401, try to refresh through the same Dio, then retry once.
Dio buildDio(int port, {required bool catchCustom}) {
  final dio = Dio(BaseOptions(baseUrl: 'http://127.0.0.1:$port'));
  dio.interceptors.add(InterceptorsWrapper(onError: (err, handler) async {
    final isRefresh = err.requestOptions.path == '/refresh';
    if (err.response?.statusCode != 401 || isRefresh) {
      if (isRefresh) {
        return handler.rejectCustom(SessionExpired(), err.requestOptions);
      }
      return handler.next(err);
    }
    try {
      await dio.post<String>('/refresh');
      // ...store the new token and retry err.requestOptions here.
      handler.next(err);
    } on DioException catch (e) {
      handler.reject(e); // Never reached: /refresh threw SessionExpired.
    } on SessionExpired catch (e) {
      if (!catchCustom) rethrow;
      handler.rejectCustom(e, err.requestOptions);
    }
  }));
  return dio;
}

void main() async {
  final server = await startServer();
  for (final catchCustom in [false, true]) {
    final dio = buildDio(server.port, catchCustom: catchCustom);
    try {
      await dio.get<String>('/me');
    } on SessionExpired {
      print('catchCustom=$catchCustom: caller caught SessionExpired');
    } on DioException catch (e) {
      print('catchCustom=$catchCustom: caller got '
          'DioException(${e.type.name}, error: ${e.error})');
    }
  }
  await server.close(force: true);
}
```

Output with dio 5.12.0:

```text
catchCustom=false: caller got DioException(unknown, error: SessionExpired)
catchCustom=true: caller caught SessionExpired
```

The nested `dio.post('/refresh')` goes through the full pipeline, including its own end-of-`fetch` step. So it throws `SessionExpired`, not a `DioException`, and the existing `on DioException` branch never runs. In the `catchCustom=false` case, `SessionExpired` escapes the outer `onError` callback. dio handles an exception thrown from an interceptor callback the same way as in case 1 above: it wraps it in a plain `DioException(unknown)`. The type you meant the caller to see is now buried in `e.error`, and the caller's `on SessionExpired` does not match. Nothing fails loudly. The error just takes a different path.

The fix is the one the README gives: catch the custom type inside the interceptor and pass it on again with `handler.rejectCustom(e, err.requestOptions)`. The same applies to retry and deduplication interceptors that call back into the same `Dio`. If your refresh call uses a separate `Dio` instance without that interceptor, which many apps do to avoid recursion, it is not affected.

## The pre-5.12 alternative still works

If you only need one specific type and are fine with it being a `DioException`, subclassing has always worked. I ran this script unchanged on both 5.11.1 and 5.12.0:

```dart
import 'package:dio/dio.dart';

import 'server.dart';

/// Works before 5.12 too: the exception *is* a DioException.
class SessionExpiredDio extends DioException {
  SessionExpiredDio(RequestOptions o) : super(requestOptions: o);
}

void main() async {
  final server = await startServer();
  final dio = Dio(BaseOptions(baseUrl: 'http://127.0.0.1:${server.port}'))
    ..interceptors.add(InterceptorsWrapper(onError: (err, handler) {
      if (err.response?.statusCode == 401) {
        return handler.reject(SessionExpiredDio(err.requestOptions));
      }
      handler.next(err);
    }));
  try {
    await dio.get<String>('/me');
  } on SessionExpiredDio catch (e) {
    print('caught ${e.runtimeType} (type: ${e.type.name})');
  }
  await server.close(force: true);
}
```

```text
caught SessionExpiredDio (type: unknown)
```

The difference is coupling. With `rejectCustom`, your repository layer can throw and catch domain exceptions that do not import `package:dio` at all. That matters if you want to swap the HTTP client or test the repository without dio types.

If you publish a package that calls `rejectCustom` or `isCustom`, raise your lower bound to `dio: ^5.12.0`. On 5.11.1 the first script fails to compile. `dart analyze` reports, among others:

```text
  error - typed_errors.dart:41:24 - The method 'rejectCustom' isn't defined for the type 'ErrorInterceptorHandler'. Try correcting the name to the name of an existing method, or defining a method named 'rejectCustom'. - undefined_method
```

## The fix that may matter more: receiveTimeout on slow consumers

The 5.11.1 changelog fixed backpressure: when a consumer paused a streamed response, dio now paused the underlying socket subscription instead of buffering into memory. The 5.12.0 changelog explains the side effect: "Since 5.11.1 the pause also paused the source, so no chunk arrived to reset the timer," so `receiveTimeout` could fire "on a healthy response while the consumer of its stream is paused, for example while an `await for` body awaits."

In the 5.12.0 source (`response_stream_handler.dart`), the stream controller's `onPause` now stops the receive-timeout watch before pausing the source, and `onResume` restarts it. Here is a reproduction: a 32 MiB body sent as fast as possible, a 300 ms `receiveTimeout`, and a consumer that spends 400 ms on each chunk:

```dart
import 'dart:io';

import 'package:dio/dio.dart';

void main() async {
  // Sends a 32 MiB body as fast as the socket allows.
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 0);
  server.listen((req) async {
    for (var i = 0; i < 32; i++) {
      req.response.add(List.filled(1024 * 1024, i));
      await req.response.flush();
    }
    await req.response.close();
  });

  final dio = Dio(BaseOptions(
    baseUrl: 'http://127.0.0.1:${server.port}',
    receiveTimeout: const Duration(milliseconds: 300),
  ));
  final res = await dio.get<ResponseBody>('/file',
      options: Options(responseType: ResponseType.stream));
  var chunks = 0;
  try {
    await for (final _ in res.data!.stream) {
      chunks++;
      // Slow consumer, e.g. writing each chunk to disk.
      await Future<void>.delayed(const Duration(milliseconds: 400));
    }
    print('done after $chunks chunks');
  } on DioException catch (e) {
    print('after $chunks chunks: DioException(${e.type.name})');
  }
  await server.close(force: true);
}
```

One pair of runs (5.11.1, then 5.12.0):

```text
dio 5.11.1: after 10 chunks: DioException(receiveTimeout)
dio 5.12.0: done after 34 chunks
```

I ran this six times on 5.11.1 and five times on 5.12.0. 5.11.1 always failed with `receiveTimeout`, after 4 to 11 chunks. 5.12.0 always completed, after 34 to 38 chunks. The counts vary because the socket delivers chunks of varying size. The result did not vary. This used the default IO adapter on the Dart VM over loopback. I did not test the web adapter or a real mobile network. If you are on 5.11.1 and stream downloads to disk with a `receiveTimeout` set, this is the most practical reason to upgrade.

## Smaller fixes, verified

Two URL-building fixes from the changelog can be checked without a network:

```dart
import 'package:dio/dio.dart';

void main() {
  final fragment = RequestOptions(
    baseUrl: 'https://api.example.com',
    path: '/docs#intro',
    queryParameters: {'lang': 'ko'},
  );
  print('fragment: ${fragment.uri}');

  final tsv = RequestOptions(
    baseUrl: 'https://api.example.com',
    path: '/search',
    queryParameters: {'ids': ListParam(['a', 'b'], ListFormat.tsv)},
  );
  print('tsv:      ${tsv.uri}');
}
```

```text
== dio 5.11.1
fragment: https://api.example.com/docs#intro?lang=ko
tsv:      https://api.example.com/search?ids=a%5Ctb
== dio 5.12.0
fragment: https://api.example.com/docs?lang=ko#intro
tsv:      https://api.example.com/search?ids=a%09b
```

On 5.11.1 the query string ended up inside the fragment, so a server would never receive `lang`, and `ListFormat.tsv` sent a literal backslash-t (`%5C` + `t`) instead of a tab (`%09`). The changelog lists more fixes that I did not reproduce: releasing the response when a stream consumer stops early (`break`, `first`, `take`), cancellation during request encoding, a cancel token replaced via `copyWith` in an interceptor, a pooled-connection leak in `IOHttpClientAdapter` when `connectTimeout` fires while waiting for a connection under `maxConnectionsPerHost`, and request method and path added to the `StateError` thrown when a handler is completed twice.

## Trade-offs and when to use it

- **Use `rejectCustom` for errors your app layer must branch on**, such as session expired, maintenance mode or forced upgrade, where a domain type reads better than checking status codes at every call site.
- **Every existing `on DioException` handler stops seeing those errors.** That is the point of the feature, but audit call sites, global error reporters and `runZonedGuarded` handlers that assume all network errors are `DioException`.
- **Check interceptor order and `callFollowingErrorInterceptor`** so logging and crash reporting still see the error.
- **Re-wrap in nested same-instance requests** (refresh, retry) with `rejectCustom`, or the type degrades to `DioException(unknown)` as shown above.
- **`QueuedInterceptor`:** the API documentation says the marker survives `QueuedInterceptor`s. I did not test that.

## Takeaways

- dio 5.12.0 (2026-12-28) lets interceptors send your own exception type to the `await` via `handler.rejectCustom(error, requestOptions)` or `DioException.custom(...)`. A plain `throw` is still wrapped.
- Inside the chain it is still a `DioException` with `isCustom == true`. Later error interceptors only run if you pass `true` for `callFollowingErrorInterceptor`.
- Requests that an interceptor sends through the same `Dio` now throw the custom type. Catch it and call `rejectCustom` again, or the caller gets `DioException(unknown)`.
- Separately, upgrade from 5.11.1 if you stream responses with `receiveTimeout`. A slow consumer reliably hit a false timeout there and did not on 5.12.0.

## References

- dio changelog (5.12.0, 5.11.1 entries): https://pub.dev/packages/dio/changelog
- dio package page (version, publish date): https://pub.dev/packages/dio
- `DioException.custom` API docs: https://pub.dev/documentation/dio/latest/dio/DioException/DioException.custom.html
- `rejectCustom` API docs: https://pub.dev/documentation/dio/latest/dio/RequestInterceptorHandlerCustomExtension/rejectCustom.html
- `isCustom` API docs: https://pub.dev/documentation/dio/latest/dio/DioExceptionCustomExtension/isCustom.html
- Official example `custom_exception_interceptor.dart`: https://raw.githubusercontent.com/cfug/dio/main/example_dart/lib/custom_exception_interceptor.dart
- Dart SDK 3.14.5 stable VERSION file (release date): https://storage.googleapis.com/dart-archive/channels/stable/release/3.14.5/VERSION
- Flutter releases JSON (Flutter 3.50.4 stable with Dart 3.14.4): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
