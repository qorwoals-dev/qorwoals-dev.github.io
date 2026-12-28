---
title: "dio 5.12: rejectCustom으로 인터셉터에서 내 예외 타입 그대로 던지기, 그리고 함께 챙겨야 할 receiveTimeout 수정"
tags: [flutter, dart, dio, networking]
english_post: /blog/dio-5-12-rejectcustom-typed-interceptor-exceptions/
---

## 왜 중요한가

Flutter 앱에서 `dio`로 API를 호출한다면 에러 처리는 대개 이런 모양입니다. 인터셉터가 401을 감지하고, 호출하는 쪽은 모두 `on DioException catch (e)`로 받은 뒤 `e.error`나 `e.response?.statusCode`를 뒤져서 무슨 일이 있었는지 알아냅니다. 지금까지 dio에서는 인터셉터가 만든 예외를 호출부에서 `on SessionExpired catch (e)`로 바로 받을 방법이 없었습니다. 그 예외 자체가 `DioException`이 아니라면 말이죠.

2026-12-28 pub.dev에 올라온 dio 5.12.0이 이를 위한 opt-in API, `DioException.custom(...)`과 `handler.rejectCustom(...)`을 추가했습니다. 같은 릴리스에는 5.11.1에서 생긴 회귀 수정도 들어 있습니다. 소비자가 느리면 정상적인 스트리밍 다운로드에서도 `receiveTimeout`이 터질 수 있던 문제입니다. 두 가지 모두 Dart VM에서 로컬 서버를 띄워 직접 돌려 봤습니다. 이 글에서는 새 API가 무엇을 하는지, 예상과 다르게 동작하는 두 가지(그중 하나는 토큰 갱신 인터셉터에서 드러납니다), 그리고 타임아웃 수정만으로도 업그레이드할 이유가 되는 이유를 다룹니다.

## 배경: dio는 인터셉터 에러를 어떻게 전달하나

dio는 request, response, error 인터셉터를 체인으로 실행합니다. 각 콜백은 handler를 받고 `next`, `resolve`, `reject` 중 하나를 호출해야 합니다. `Dio.fetch`의 마지막에서, 체인 끝까지 도달한 에러는 `DioException`으로 정규화되어 호출부로 던져집니다.

이 정규화 때문에 인터셉터 안에서 그냥 `throw`한 예외는 원래 모습 그대로 호출부에 도착하지 않습니다. dio가 이를 잡아 `unknown` 타입의 `DioException`으로 감싸고, 원래 예외는 `error`에 넣습니다. `await` 지점에서 특정 타입을 받으려면 예외를 `DioException`의 서브클래스로 만드는 방법밖에 없었습니다. 동작은 하지만 도메인 에러가 HTTP 클라이언트에 묶여 버립니다.

커스텀 에러를 풀어서 전달해 달라는 요청은 dio 이슈 #1950이었습니다. 5.12.0 changelog는 그 결과를 "an opt-in way for interceptors to throw a custom exception type to the caller, via `DioException.custom(...)` and `handler.rejectCustom(...)`, so `on MyException catch (e)` matches at the `await` instead of always seeing a `DioException`."이라고 설명합니다.

## 동작 방식

새 API는 작습니다.

- `DioException.custom(Object error, {required RequestOptions requestOptions, StackTrace? stackTrace, Response? response, String? message})`는 `type: DioExceptionType.unknown`인 private 서브클래스 `_CustomDioException`을 반환하는 factory입니다.
- `rejectCustom(Object error, RequestOptions requestOptions, [bool callFollowingErrorInterceptor = false])`는 `reject(DioException.custom(error, requestOptions: requestOptions), ...)`의 단축형입니다. `RequestInterceptorHandler`, `ResponseInterceptorHandler`, `ErrorInterceptorHandler`에 인스턴스 메서드가 아니라 extension 메서드로 추가됐습니다. 소스 주석에 따르면 이 handler들을 `implements`하는 클래스가 깨지지 않게 하려는 선택입니다.
- `isCustom`은 `DioException`에 대한 extension getter입니다. `DioException.custom`이나 `rejectCustom`으로 만든 예외, 그리고 이들의 `copyWith` 복사본에서 true입니다.

에러가 체인을 지나는 동안에는 여전히 `DioException`이므로, 뒤쪽 error 인터셉터는 평범한 `DioException` 객체를 봅니다. dio는 `Dio.fetch`의 마지막 단계에서만 `isCustom`을 확인합니다. true이고 `error`가 null이 아니면 래퍼를 던지는 대신 `Error.throwWithStackTrace(error, stackTrace)`를 호출합니다. 직접 작성한 `DioException` 서브클래스는 영향을 받지 않습니다. 이들의 `isCustom`은 false이고, 예전처럼 그대로 호출부에 도착합니다.

## 실행해 보기

환경: Linux x64에서 Dart SDK 3.14.5 stable(현재 Dart stable이며, Flutter 3.50.4 stable에는 Dart 3.14.4가 포함되어 있습니다). 고정한 dio 버전만 다른 스크래치 프로젝트 두 개를 만들었습니다.

```yaml
name: dio_demo
publish_to: none
environment:
  sdk: ^3.14.0
dependencies:
  dio: 5.12.0
```

다른 프로젝트는 `dio: 5.11.1`로 고정했습니다. 모든 스크립트는 로컬 `HttpServer`를 상대로 `dart run`으로 실행했습니다. Flutter 앱, 기기, 웹 빌드는 쓰지 않았습니다. dio의 인터셉터 파이프라인은 순수 Dart라서 Flutter 앱에서도 똑같이 동작하지만, 이 스크립트들을 Flutter 앱 안에서 돌려 보지는 않았습니다.

서버는 최소한으로 만들었습니다. `/me`는 올바른 bearer 토큰이 있을 때만 200을 반환하고, 나머지 요청은 모두 401을 받습니다.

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

첫 번째 스크립트는 그냥 `throw`한 경우, `rejectCustom`을 쓴 경우, 그리고 `rejectCustom` 뒤에 로깅용 error 인터셉터를 하나 더 붙인 경우를 비교합니다.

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

dio 5.12.0에서의 출력:

```text
throw: DioException(unknown, error: SessionExpired(/me), isCustom: false)
rejectCustom: caught SessionExpired(/me)
follow=false
  result: caught SessionExpired(/me)
follow=true
  logger saw _CustomDioException, isCustom: true
  result: caught SessionExpired(/me)
```

눈여겨볼 점 세 가지:

1. **그냥 `throw`하면 여전히 감싸집니다.** 업그레이드만으로는 기존 인터셉터에 아무 변화가 없습니다. 이 기능은 직접 호출할 때만 적용됩니다.
2. **`rejectCustom`은 설명대로 동작합니다.** 호출부의 `on SessionExpired` 절이 매칭되고, `on DioException` 절은 쓰이지 않습니다.
3. **뒤쪽 error 인터셉터는 기본적으로 실행되지 않습니다.** `reject`와 마찬가지로 `rejectCustom`도 세 번째 선택적 위치 인자 `callFollowingErrorInterceptor`에 `true`를 넘기지 않으면 error 체인을 끝냅니다. auth 인터셉터 뒤에서 도는 로깅이나 크래시 리포팅 인터셉터에 의존하고 있다면, 그 인터셉터는 이 에러를 보지 못합니다. `true`를 넘기거나 로거를 앞에 두세요. 실행되더라도 로거가 받는 것은 `SessionExpired`가 아니라 `isCustom == true`인 `DioException`(private `_CustomDioException`)입니다. 그래서 `err.type`을 읽는 로거는 `unknown`이라고 기록합니다.

## 토큰 갱신 함정

README는 이 점을 한 문장으로 경고합니다. 인터셉터가 같은 `dio` 인스턴스로 보내는 요청도 "throw the custom exception as well, not a `DioException`." 5.12 이전에 작성한 전형적인 갱신 인터셉터에서 갱신 호출에 `rejectCustom`을 추가하면 다음과 같은 일이 생깁니다.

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

dio 5.12.0에서의 출력:

```text
catchCustom=false: caller got DioException(unknown, error: SessionExpired)
catchCustom=true: caller caught SessionExpired
```

안쪽의 `dio.post('/refresh')`도 전체 파이프라인을 거치며, 자기 자신의 `fetch` 마지막 단계도 거칩니다. 그래서 `DioException`이 아니라 `SessionExpired`를 던지고, 기존의 `on DioException` 분기는 실행되지 않습니다. `catchCustom=false`인 경우 `SessionExpired`는 바깥 `onError` 콜백 밖으로 빠져나갑니다. dio는 인터셉터 콜백에서 던져진 예외를 위의 1번 경우와 똑같이 처리해서 평범한 `DioException(unknown)`으로 감쌉니다. 호출부에 보여주려던 타입은 이제 `e.error` 안에 묻히고, 호출부의 `on SessionExpired`는 매칭되지 않습니다. 크게 실패하는 것도 아닙니다. 에러가 조용히 다른 경로로 갈 뿐입니다.

해결책은 README가 제시하는 그대로입니다. 인터셉터 안에서 커스텀 타입을 잡아 `handler.rejectCustom(e, err.requestOptions)`로 다시 넘기세요. 같은 `Dio`를 다시 호출하는 재시도·중복 제거 인터셉터에도 똑같이 적용됩니다. 재귀를 피하려고 많은 앱이 그러듯, 갱신 호출에 그 인터셉터가 없는 별도의 `Dio` 인스턴스를 쓴다면 영향이 없습니다.

## 5.12 이전 방식도 여전히 동작한다

특정 타입 하나만 필요하고 그것이 `DioException`이어도 괜찮다면, 서브클래스 방식은 예전부터 동작했습니다. 아래 스크립트를 수정 없이 5.11.1과 5.12.0 양쪽에서 실행했습니다.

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

차이는 결합도입니다. `rejectCustom`을 쓰면 repository 계층이 `package:dio`를 전혀 import하지 않는 도메인 예외를 던지고 잡을 수 있습니다. HTTP 클라이언트를 바꾸거나 dio 타입 없이 repository를 테스트하고 싶을 때 의미가 있습니다.

`rejectCustom`이나 `isCustom`을 호출하는 패키지를 배포한다면 하한을 `dio: ^5.12.0`으로 올리세요. 5.11.1에서는 첫 번째 스크립트가 컴파일되지 않습니다. `dart analyze`가 보고하는 에러 중 하나는 다음과 같습니다.

```text
  error - typed_errors.dart:41:24 - The method 'rejectCustom' isn't defined for the type 'ErrorInterceptorHandler'. Try correcting the name to the name of an existing method, or defining a method named 'rejectCustom'. - undefined_method
```

## 더 중요할 수 있는 수정: 느린 소비자와 receiveTimeout

5.11.1 changelog는 backpressure를 고쳤습니다. 소비자가 스트리밍 응답을 일시정지하면, 이제 dio는 메모리에 버퍼링하는 대신 하위 소켓 subscription을 일시정지합니다. 5.12.0 changelog는 그 부작용을 이렇게 설명합니다. "Since 5.11.1 the pause also paused the source, so no chunk arrived to reset the timer." 그래서 `receiveTimeout`이 "on a healthy response while the consumer of its stream is paused, for example while an `await for` body awaits" 발생할 수 있었습니다.

5.12.0 소스(`response_stream_handler.dart`)에서는 stream controller의 `onPause`가 소스를 일시정지하기 전에 receive-timeout 감시를 멈추고, `onResume`이 이를 다시 시작합니다. 재현 코드는 이렇습니다. 32 MiB 본문을 최대한 빨리 보내고, `receiveTimeout`은 300 ms, 소비자는 chunk마다 400 ms를 씁니다.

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

한 쌍의 실행 결과(5.11.1, 그다음 5.12.0):

```text
dio 5.11.1: after 10 chunks: DioException(receiveTimeout)
dio 5.12.0: done after 34 chunks
```

5.11.1에서 여섯 번, 5.12.0에서 다섯 번 실행했습니다. 5.11.1은 매번 4~11개 chunk 뒤에 `receiveTimeout`으로 실패했고, 5.12.0은 매번 34~38개 chunk 뒤에 완료됐습니다. chunk 수가 달라지는 것은 소켓이 매번 다른 크기로 데이터를 넘겨주기 때문입니다. 결과 자체는 달라지지 않았습니다. 테스트는 Dart VM의 기본 IO 어댑터와 loopback으로 했습니다. 웹 어댑터나 실제 모바일 네트워크에서는 테스트하지 않았습니다. 5.11.1을 쓰면서 `receiveTimeout`을 설정하고 다운로드를 디스크로 스트리밍하고 있다면, 이것이 업그레이드할 가장 현실적인 이유입니다.

## 작은 수정들, 확인 완료

changelog의 URL 생성 관련 수정 두 가지는 네트워크 없이 확인할 수 있습니다.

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

5.11.1에서는 쿼리 문자열이 fragment 안으로 들어가서 서버가 `lang`을 받지 못했고, `ListFormat.tsv`는 탭(`%09`) 대신 문자 그대로의 백슬래시-t(`%5C` + `t`)를 보냈습니다. changelog에는 재현하지 않은 수정이 더 있습니다. 스트림 소비자가 일찍 멈출 때(`break`, `first`, `take`) 응답 해제, 요청 인코딩 중 취소, 인터셉터에서 `copyWith`로 교체한 cancel token, `maxConnectionsPerHost` 아래에서 연결을 기다리는 중 `connectTimeout`이 발생할 때 `IOHttpClientAdapter`의 풀링된 연결 누수, 그리고 handler가 두 번 완료될 때 던지는 `StateError`에 요청 method와 path 추가입니다.

## 트레이드오프와 사용 시점

- **앱 계층이 분기해야 하는 에러에 `rejectCustom`을 쓰세요.** 세션 만료, 점검 모드, 강제 업데이트처럼 호출부마다 상태 코드를 확인하는 것보다 도메인 타입이 더 읽기 좋은 경우입니다.
- **기존의 `on DioException` 핸들러는 모두 이 에러를 보지 못하게 됩니다.** 그게 이 기능의 목적이지만, 모든 네트워크 에러가 `DioException`이라고 가정하는 호출부, 전역 에러 리포터, `runZonedGuarded` 핸들러를 점검하세요.
- **인터셉터 순서와 `callFollowingErrorInterceptor`를 확인하세요.** 그래야 로깅과 크래시 리포팅이 여전히 에러를 봅니다.
- **같은 인스턴스로 보내는 중첩 요청(갱신, 재시도)에서는 `rejectCustom`으로 다시 감싸세요.** 그렇지 않으면 위에서 본 것처럼 타입이 `DioException(unknown)`으로 떨어집니다.
- **`QueuedInterceptor`:** API 문서는 이 표시가 `QueuedInterceptor`를 거쳐도 유지된다고 말합니다. 직접 테스트하지는 않았습니다.

## 정리

- dio 5.12.0(2026-12-28)에서는 인터셉터가 `handler.rejectCustom(error, requestOptions)`이나 `DioException.custom(...)`으로 내 예외 타입을 `await` 지점까지 그대로 보낼 수 있습니다. 그냥 `throw`하면 여전히 감싸집니다.
- 체인 안에서는 여전히 `isCustom == true`인 `DioException`입니다. 뒤쪽 error 인터셉터는 `callFollowingErrorInterceptor`에 `true`를 넘겨야만 실행됩니다.
- 인터셉터가 같은 `Dio`로 보내는 요청은 이제 커스텀 타입을 던집니다. 잡아서 `rejectCustom`을 다시 호출하지 않으면 호출부는 `DioException(unknown)`을 받습니다.
- 이와 별개로, `receiveTimeout`을 설정하고 응답을 스트리밍한다면 5.11.1에서 업그레이드하세요. 5.11.1에서는 느린 소비자가 매번 잘못된 타임아웃을 맞았고, 5.12.0에서는 그러지 않았습니다.

## 참고 자료

- dio changelog (5.12.0, 5.11.1 항목): https://pub.dev/packages/dio/changelog
- dio 패키지 페이지 (버전, 배포일): https://pub.dev/packages/dio
- `DioException.custom` API 문서: https://pub.dev/documentation/dio/latest/dio/DioException/DioException.custom.html
- `rejectCustom` API 문서: https://pub.dev/documentation/dio/latest/dio/RequestInterceptorHandlerCustomExtension/rejectCustom.html
- `isCustom` API 문서: https://pub.dev/documentation/dio/latest/dio/DioExceptionCustomExtension/isCustom.html
- 공식 예제 `custom_exception_interceptor.dart`: https://raw.githubusercontent.com/cfug/dio/main/example_dart/lib/custom_exception_interceptor.dart
- Dart SDK 3.14.5 stable VERSION 파일 (배포일): https://storage.googleapis.com/dart-archive/channels/stable/release/3.14.5/VERSION
- Flutter 릴리스 JSON (Flutter 3.50.4 stable, Dart 3.14.4 포함): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
