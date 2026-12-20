---
title: "Riverpod 3.5의 ProviderDisposedException: 중간에 버려진 로딩을 크래시로 보고하지 않기"
tags: [flutter, riverpod, state-management, error-handling]
english_post: /blog/riverpod-3-5-provider-disposed-exception/
---

사용자가 채팅방에 들어갔다가, 메시지가 아직 로딩 중일 때 뒤로 가기를 누릅니다. 앱에는 아무 문제가 없습니다. 그런데 `ProviderObserver`에서 `providerDidFail`을 Crashlytics나 Sentry로 넘기고 있었다면, Riverpod 3.4는 이 뒤로 가기 한 번에 `Bad state: The provider ... was disposed during loading state, yet no value could be emitted.` 같은 에러를 보낼 수 있었습니다. riverpod#4706을 고친 PR 설명이 바로 이 상황입니다. 로딩 도중 화면을 벗어나는 것만으로 "dispose된 provider에서 나온 `StateError`가 Sentry를 뒤덮고 있었다(was flooding Sentry with `StateError`s from disposed providers)"는 내용입니다.

2026년 11월 6일에 flutter_riverpod, hooks_riverpod 3.5.0과 함께 나온 Riverpod 3.5.0은 이 문제를 두 가지로 고쳤습니다. 하나는 provider가 이미 사라진 뒤에 생긴 실패를 observer에 알리지 않는 것이고, 다른 하나는 이 에러 자체를 `StateError` 대신 전용 타입인 `ProviderDisposedException`으로 바꾼 것입니다. 그런데 두 번째 변경에는 changelog에 없는 부작용이 있습니다. Riverpod 3의 자동 재시도(retry)가 새 타입을 다르게 다룹니다. 이 글에서는 먼저 Flutter 위젯 테스트로 변경 전후를 비교하고, 이어서 재시도 쪽 변화를 살펴본 뒤, 같은 릴리스에 들어 있는 `provider.exists` 이름 함정으로 마무리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter | 3.50.3 stable (Dart 3.14.3), 릴리스 태그로 clone |
| flutter_riverpod / riverpod | 3.5.0, 비교 대상 3.4.3 |
| material_ui | 1.14.0 |
| 순수 Dart 확인 | Dart SDK 3.14.3, `riverpod` 3.5.0과 3.4.3 |
| 머신 | Linux x64, `flutter test` (headless) |

글에 나오는 출력은 모두 실제 실행 결과를 그대로 옮긴 것입니다. 실제 폰에서는 실행하지 않았습니다.

## 배경: "로딩 중에 dispose된다"는 것

`autoDispose` provider는 마지막 리스너가 사라지고 나면 곧 정리됩니다. Flutter에서 그 리스너는 보통 `ref.watch`를 호출한 `ConsumerWidget`이고, 화면을 pop하면 함께 사라집니다. 이때 provider가 아직 로딩 중이었다면, 그 값을 기다리던 쪽에 무언가를 알려 줘야 합니다.

무엇을 알려 주는지는 provider 종류에 따라 다릅니다. `FutureProvider`는 실제 `Future`를 갖고 있습니다. 그래서 로딩 중에 dispose되더라도 대기 중인 `.future`는 그 future의 결과로 완료됩니다. 3.5.0에서 직접 확인해 봤습니다. `autoDispose` `FutureProvider` 체인을 로딩 중에 dispose했는데, 기다리던 `.future`는 지연이 끝난 뒤 그대로 `Hello Ada`를 출력했습니다.

`StreamProvider`에는 이런 대안이 없습니다. 이 provider의 `.future`는 "스트림의 첫 번째 값"을 뜻하는데, dispose된 스트림은 그 값을 영영 내놓지 않습니다. 그래서 Riverpod은 `.future`를 에러로 완료합니다. 3.4.3에서는 그 에러가 `StateError`였습니다. 그리고 실시간 데이터는 대부분 스트림으로 받습니다. 예를 들어 Supabase의 `.stream()` 쿼리 빌더는 `Stream`을 상속하고(`supabase` 2.16.6에서 확인), Firestore 스냅샷도 스트림입니다.

문제의 노이즈는 스트림 *다음*에 있는 provider에서 나왔습니다. #4706을 닫은 커밋 c5e4967e는 그 경로를 이렇게 설명합니다.

1. `autoDispose` `StreamProvider`가 첫 값을 내기 전에 dispose됩니다.
2. 그 `dispose()`가 `.future`를 에러로 완료합니다.
3. `upstream.future`를 기다리던 의존 `FutureProvider`가 microtask에서 그 에러를 받습니다.
4. 의존 provider의 `onError()`가 실행되어 `providerDidFail`을 호출합니다. 그 에러는 화면이 닫혔다는 뜻일 뿐인데도 말입니다.

## 3.5.0에서 바뀐 점

수정은 두 부분으로 되어 있습니다.

- `ElementWithFuture`의 `onData`와 `onError`가 이제 `!_disposed`를 확인합니다. dispose 이후의 결과는 `provider.future`로만 전달됩니다. 상태를 갱신하지 않고 observer에게도 알리지 않습니다. `ProviderObserver.providerDidFail` 문서에도 이제 "provider가 첫 값을 내기 전에 dispose된 경우에는 호출되지 않는다(see ProviderDisposedException)"고 적혀 있습니다.
- `_missingLastValueError()`가 `StateError` 대신 `ProviderDisposedException(origin)`을 반환합니다. 이 클래스는 `final`이고 `Exception`을 구현하며, dispose된 provider를 가리키는 `provider` 필드를 갖습니다. 문서 주석은 이 상황을 "정상적인 생명주기 이벤트(a normal lifecycle event)"이며 "프로그래밍 오류가 아니다(not a programming error)"라고 설명합니다.

새 타입은 `package:riverpod/misc.dart`와 `package:flutter_riverpod/misc.dart`에서 export되고, 메인 라이브러리인 `flutter_riverpod.dart`에서는 **export되지 않습니다**. 쓰려면 import를 하나 더 추가해야 합니다.

## 차이를 보여 주는 테스트

작은 앱을 하나 만들었습니다. 채팅방 화면은 `previewProvider`를 watch하고, `previewProvider`는 repository에서 오는 `autoDispose` 스트림인 `messagesProvider`의 첫 값을 기다립니다. observer는 실패를 보고용 콜백으로 넘깁니다.

```yaml
name: lifecycle_demo
publish_to: none
version: 0.1.0+1

environment:
  sdk: ^3.14.3

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: 3.5.0
  material_ui: ^1.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
```

```dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_riverpod/misc.dart' show ProviderDisposedException;
import 'package:material_ui/material_ui.dart';

/// Talks to the backend. In a real app this could wrap a Supabase
/// realtime query or a Firestore snapshot stream.
abstract interface class ChatRepository {
  Stream<String> watchMessages(String roomId);
}

class DelayedChatRepository implements ChatRepository {
  @override
  Stream<String> watchMessages(String roomId) async* {
    await Future<void>.delayed(const Duration(seconds: 2));
    yield 'Welcome to $roomId';
  }
}

final chatRepositoryProvider = Provider<ChatRepository>(
  (ref) => DelayedChatRepository(),
);

final messagesProvider = StreamProvider.autoDispose.family<String, String>(
  (ref, roomId) => ref.watch(chatRepositoryProvider).watchMessages(roomId),
);

/// Depends on the first message of the room.
final previewProvider = FutureProvider.autoDispose.family<String, String>((
  ref,
  roomId,
) async {
  final message = await ref.watch(messagesProvider(roomId).future);
  return 'Latest: $message';
});

/// Sends provider failures to a crash reporter.
final class CrashReportingObserver extends ProviderObserver {
  CrashReportingObserver(this.report);

  final void Function(Object error, StackTrace stackTrace) report;

  @override
  void providerDidFail(
    ProviderObserverContext context,
    Object error,
    StackTrace stackTrace,
  ) {
    // A provider that outlived the one it was waiting for can still fail
    // with this exception. It is not a bug, so don't report it.
    if (error is ProviderDisposedException) return;
    report(error, stackTrace);
  }
}

/// Default Riverpod retry, except for disposal: retrying would only
/// recreate the upstream provider so that it can be disposed again.
Duration? retryPolicy(int retryCount, Object error) {
  if (error is ProviderDisposedException) return null;
  return ProviderContainer.defaultRetry(retryCount, error);
}

void main() {
  runApp(
    ProviderScope(
      retry: retryPolicy,
      observers: [
        // Replace with e.g. FirebaseCrashlytics.instance.recordError.
        CrashReportingObserver((error, stack) => debugPrint('REPORT: $error')),
      ],
      child: const ChatApp(),
    ),
  );
}

class ChatApp extends StatelessWidget {
  const ChatApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Builder(
        builder: (context) => Scaffold(
          body: Center(
            child: ElevatedButton(
              onPressed: () => Navigator.of(context).push(
                MaterialPageRoute<void>(
                  builder: (_) => const RoomScreen(roomId: 'general'),
                ),
              ),
              child: const Text('Open room'),
            ),
          ),
        ),
      ),
    );
  }
}

class RoomScreen extends ConsumerWidget {
  const RoomScreen({super.key, required this.roomId});

  final String roomId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final preview = ref.watch(previewProvider(roomId));
    return Scaffold(
      appBar: AppBar(title: Text(roomId)),
      body: Center(
        child: switch (preview) {
          AsyncData(:final value) => Text(value),
          AsyncError(:final error) => Text('Error: $error'),
          _ => const CircularProgressIndicator(),
        },
      ),
    );
  }
}
```

테스트에서는 repository를 아무것도 내보내지 않는 `StreamController` 기반 가짜로 바꿉니다(느린 네트워크 상황). 그다음 방을 열고, 스피너가 돌고 있는 동안 pop합니다.

```dart
import 'dart:async';

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_riverpod/misc.dart' show ProviderDisposedException;
import 'package:flutter_test/flutter_test.dart';
import 'package:lifecycle_demo/main.dart';
import 'package:material_ui/material_ui.dart';

class FakeChatRepository implements ChatRepository {
  FakeChatRepository(this.stream);

  final Stream<String> stream;

  @override
  Stream<String> watchMessages(String roomId) => stream;
}

Future<void> openRoom(
  WidgetTester tester,
  StreamController<String> server,
  List<Object> reports,
) async {
  await tester.pumpWidget(
    ProviderScope(
      retry: retryPolicy,
      overrides: [
        chatRepositoryProvider.overrideWithValue(
          FakeChatRepository(server.stream),
        ),
      ],
      observers: [CrashReportingObserver((error, _) => reports.add(error))],
      child: const ChatApp(),
    ),
  );
  await tester.tap(find.text('Open room'));
  await tester.pump(); // push the route
  await tester.pump(const Duration(seconds: 1)); // finish the transition
  expect(find.byType(CircularProgressIndicator), findsOneWidget);
}

void main() {
  testWidgets('leaving a room before the first message reports nothing', (
    tester,
  ) async {
    final server = StreamController<String>(); // slow network: never emits
    addTearDown(server.close);
    final reports = <Object>[];
    await openRoom(tester, server, reports);

    tester.state<NavigatorState>(find.byType(Navigator)).pop();
    await tester.pump();
    await tester.pump(const Duration(seconds: 1));

    expect(find.text('Open room'), findsOneWidget);
    expect(server.hasListener, isFalse); // the stream was cancelled
    expect(reports, isEmpty);
  });

  testWidgets('a real backend error is still reported', (tester) async {
    final server = StreamController<String>();
    addTearDown(server.close);
    final reports = <Object>[];
    await openRoom(tester, server, reports);

    server.addError(StateError('permission denied'));
    await tester.pump();

    expect(find.textContaining('permission denied'), findsOneWidget);
    // One report from messagesProvider, one from previewProvider.
    expect(reports, [isA<StateError>(), isA<StateError>()]);
  });

  test('ProviderDisposedException is an Exception, not an Error', () {
    final e = ProviderDisposedException(chatRepositoryProvider);
    expect(e, isA<Exception>());
    expect(e, isNot(isA<Error>()));
  });
}
```

flutter_riverpod 3.5.0에서는 `flutter analyze`에 문제가 없고, 테스트 세 개가 모두 통과합니다.

```text
00:00 +0: leaving a room before the first message reports nothing
00:00 +1: a real backend error is still reported
00:01 +2: ProviderDisposedException is an Exception, not an Error
00:01 +3: All tests passed!
```

이어서 `flutter_riverpod: 3.4.3`으로 고정하고, `ProviderDisposedException`이 나오는 두 줄을 지운 뒤(3.4.3에는 이 타입이 없습니다) 같은 위젯 테스트를 돌렸습니다. 첫 번째 테스트가 실패합니다.

```text
Expected: empty
  Actual: [
            StateError:Bad state: The provider StreamProvider<String>#e1c1f(general) was disposed
during loading state, yet no value could be emitted.
          ]
```

이 항목 하나가 뒤로 가기 한 번 때문에 받았을 크래시 리포트입니다.

두 번째 테스트에서는 이번 변경과 별개로 알아 둘 만한 점이 두 가지 있습니다. 첫째, 진짜 에러는 여전히 보고됩니다. 이번 수정이 실제 실패까지 숨기지는 않는다는 뜻입니다. 둘째, 그 에러가 **두 번** 보고됩니다. 한 번은 `messagesProvider`에서, 한 번은 `previewProvider`에서입니다. 의존 provider가 `.future`에서 받은 에러를 다시 던지기 때문입니다. 두 provider 이름은 observer에 임시로 print를 넣어서 확인했습니다. 크래시 리포터가 메시지 기준으로 묶는다면, 한 그룹에 횟수가 두 배로 잡힌다고 보면 됩니다.

테스트에서 일부러 `StateError`를 쓴 이유가 있습니다. Riverpod의 기본 재시도는 `Error`를 재시도하지 않아서 실패가 바로 드러납니다. 이 이야기는 다음 절로 이어집니다.

## 부작용: 이제 dispose 에러가 재시도된다

Riverpod 3는 실패한 provider를 자동으로 재시도합니다. 기본 정책인 `ProviderContainer.defaultRetry`는 두 가지 에러에서는 바로 포기합니다. `ProviderException`과, `Error`에 해당하는 모든 것입니다. 나머지는 최대 10번까지 재시도하고, 지연 시간은 200 ms에서 시작해 두 배씩 늘어나 최대 6.4 s에서 멈춥니다. 문서는 그 이유를 이렇게 설명합니다. `Error`는 "코드의 버그를 뜻하므로 재시도해도 도움이 되지 않는다(indicate a bug in the code, and retrying would not help)".

`StateError`는 `Error`이고, `ProviderDisposedException`은 `Exception`입니다. 그래서 같은 dispose 상황이 이제 재시도 단계에서 다른 경로를 탑니다. 오래 살아 있는 provider가 `autoDispose` provider를 `ref.read`로 읽으면 이 차이가 드러납니다. `ref.read`는 상대 provider를 살려 두지 않기 때문입니다.

```dart
import 'dart:async';

import 'package:riverpod/misc.dart' show ProviderDisposedException;
import 'package:riverpod/riverpod.dart';

var builds = 0;

final messagesProvider = StreamProvider.autoDispose<String>((ref) {
  builds++;
  final controller = StreamController<String>();
  ref.onDispose(controller.close);
  return controller.stream; // the server never answers
});

// Not autoDispose, and uses ref.read on an autoDispose provider.
final summaryProvider = FutureProvider<String>((ref) async {
  final message = await ref.read(messagesProvider.future);
  return 'Summary: $message';
});

Duration? retryPolicy(int retryCount, Object error) {
  if (error is ProviderDisposedException) return null;
  return ProviderContainer.defaultRetry(retryCount, error);
}

Future<void> run(String label, {Duration? Function(int, Object)? retry}) async {
  builds = 0;
  final container = ProviderContainer(retry: retry);
  final watch = Stopwatch()..start();
  final done = Completer<void>();
  container.listen(summaryProvider, (_, next) {
    if (next is AsyncError && !done.isCompleted) done.complete();
  });
  await done.future;
  print(
    '$label: AsyncError after ${watch.elapsed.inMilliseconds} ms, '
    'messagesProvider built $builds times',
  );
  print('  error: ${container.read(summaryProvider).error.runtimeType}');
  container.dispose();
}

Future<void> main() async {
  await run('default retry');
  await run('retryPolicy', retry: retryPolicy);
}
```

riverpod 3.5.0의 결과입니다.

```text
default retry: AsyncError after 38302 ms, messagesProvider built 11 times
  error: ProviderDisposedException
retryPolicy: AsyncError after 1 ms, messagesProvider built 1 times
  error: ProviderDisposedException
```

같은 프로그램을 3.4.3에서 돌린 결과입니다(`retryPolicy` 실행은 새 타입이 필요해서 뺐습니다).

```text
default retry: AsyncError after 44 ms, messagesProvider built 1 times
  error: StateError
```

3.5.0에서 기본 정책을 쓰면 `summaryProvider`는 약 38초 동안 `retrying == true`인 `AsyncLoading` 상태에 머뭅니다. 200 + 400 + 800 + 1600 + 3200 + 5 × 6400 ms입니다. 재시도할 때마다 본문이 다시 실행되므로 `messagesProvider`가 다시 만들어지고, 스트림이 다시 열렸다가, 다시 dispose됩니다. observer 호출을 기록하는 별도 실행에서는 `providerDidFail`이 마지막에 딱 한 번, `ProviderDisposedException`과 함께 호출됐습니다. 즉 이 경우는 여전히 observer까지 도달합니다. 살아 있는 provider에서 나온 실패이기 때문입니다. 위 observer에 `is ProviderDisposedException` 검사를 넣어 둔 것이 바로 이 경우 때문입니다.

근본적인 해결책은 provider 쪽에 있습니다. 여기서 버그는 다른 provider 본문 안에서 `autoDispose` provider에 `ref.read`를 쓴 것입니다. `ref.watch(messagesProvider.future)`로 바꾸면 같은 프로그램이 `Summary: hello`로 완료되고, 스트림 provider도 한 번만 만들어집니다(300 ms 뒤에 값을 내는 스트림으로 확인). 커스텀 `retryPolicy`는 안전망입니다. dispose 에러는 바로 실패시키고, 나머지는 `ProviderContainer.defaultRetry`에 위임하므로 기본 동작을 그대로 유지합니다.

## 마이그레이션 체크리스트

- **새 타입을 catch하세요.** dispose를 무시하려고 `await ref.watch(x.future)`를 `on StateError`로 감싸 둔 코드는 이제 걸리지 않습니다. `misc.dart`에서 `ProviderDisposedException`을 import해서 그 타입을 잡으세요. 클래스 문서의 예제는 의존 provider에서 중립적인 값을 반환하는 방식을 보여 줍니다.
- **observer 필터는 남겨 두세요.** 3.5.0은 dispose된 provider를 거치는 노이즈 경로를 없앴지만, 위에서 본 것처럼 살아 있는 provider도 이 예외로 실패할 수 있습니다.
- **재시도 정책을 정하세요.** upstream을 잃을 수 있는 provider가 있다면, 의존 관계를 고치거나(`ref.watch`) `retryPolicy` 같은 재시도 함수를 추가하세요. `ProviderScope`와 `ProviderContainer` 모두 `retry:`를 받습니다.

## 같은 릴리스의 이름 함정: `provider.exists`

3.5.0은 `ref.exists(provider)`와 `container.exists(provider)`도 deprecated로 바꾸고, 그 대신 listenable을 추가했습니다. 이제 provider가 mount되어 있는지를 `ref.listen`할 수 있습니다. changelog에는 이것이 `provider.exist`로 적혀 있고, deprecation 메시지도 "Use `ref.read/watch/listen(provider.exist)` instead"라고 안내합니다. 하지만 3.5.0 소스의 getter 이름은 `exists`입니다.

```text
error - exist_typo.dart:5:32 - The getter 'exist' isn't defined for the type 'Provider<int>'. ... - undefined_getter
 info - exist_typo.dart:6:19 - 'exists' is deprecated and shouldn't be used. Use `ref.read/watch/listen(provider.exist)` instead. ...
```

`container.read(counter.exists)`나 `ref.listen(counter.exists, ...)`로 쓰면 됩니다. `autoDispose` provider의 `exists`를 listen해 보니, 리스너가 provider를 mount할 때 `false -> true`, 리스너를 닫은 뒤에 `true -> false`가 전달됐습니다. 알림은 microtask에서 전달되지만, `read`는 현재 값을 바로 반환합니다. `exists`를 읽는다고 provider가 생성되지는 않습니다. 2026년 12월 18일 기준 main 브랜치에서도 getter 이름은 여전히 `exists`였습니다.

이 릴리스에는 직접 테스트하지 않은 항목이 몇 가지 더 있어서, changelog 내용으로만 소개합니다. DevTools는 이제 `debugTrackProviderHistory = true`를 설정하지 않으면 현재 provider 스냅샷만 보관합니다. 일시 정지된 구독을 재개할 때 다이아몬드 의존 구조에서 생기던 `markNeedsBuild` 에러가 고쳐졌습니다. `StreamProvider`가 더 이상 쓸모없어진 의존 구독을 붙잡고 있지 않습니다. 그리고 riverpod_lint 3.2.0에 `prefer_keep_alive_annotation` 규칙이 추가됐습니다.

## 트레이드오프와 한계

- **보고가 줄면 보이는 것도 줄어듭니다.** 혹시 (모르는 사이에) 이 `StateError`들로 사용자가 자주 포기하는 로딩 화면을 파악하고 있었다면, 그 신호는 이제 observer에 오지 않습니다. 계속 보고 싶다면 직접 로그를 남겨야 합니다.
- **재시도는 동작 변경입니다.** changelog에는 재시도 이야기가 없습니다. 38초짜리 루프는 새 `Exception` 타입과 기존 기본 재시도가 맞물려서 생긴 것이고, 3.5.0에서 직접 측정했습니다. upstream이 dispose될 때 아직 살아 있는 provider에만 해당합니다.
- **기기에서는 테스트하지 않았습니다.** 모든 실행은 `flutter test`와 Dart VM에서 했습니다. 생명주기 로직은 순수 Dart지만, 실제 라우터나 실제 백엔드에서의 타이밍은 확인하지 않았습니다.

## 정리

1. Riverpod 3.5.0에서는 첫 값을 내기 전에 dispose된 provider의 `.future`가 `StateError` 대신 `ProviderDisposedException`으로 완료되고, observer에는 알려지지 않습니다.
2. 이 문제는 대신 넘겨줄 future가 없는 provider, 주로 `StreamProvider`에서만 생깁니다. `FutureProvider`는 여전히 자기 future의 결과로 완료됩니다.
3. 타입은 `misc.dart`에서 import하세요. 크래시 리포팅 observer에서 걸러 내고, 예전에 `StateError`를 잡던 곳에서는 이 타입을 잡으세요.
4. 이 타입은 `Exception`이라서 Riverpod의 기본 재시도 대상이 됩니다. 테스트에서는 약 38초 동안 10번 재시도했습니다. `ref.read` 오용을 고치거나, 이 타입이면 `null`을 반환하는 재시도 함수를 추가하세요.
5. 새 존재 여부 listenable의 이름은 changelog에 적힌 `provider.exist`가 아니라 `provider.exists`입니다.

## 참고 자료

- riverpod 3.5.0 changelog: https://pub.dev/packages/riverpod/changelog
- flutter_riverpod 3.5.0 changelog: https://pub.dev/packages/flutter_riverpod/changelog
- Commit c5e4967e, "fix: avoid calling providerDidFail after provider disposal (#4706) (#4733)": https://github.com/rrousselGit/riverpod/commit/c5e4967e6a4d7ee2a417a302339d969121b4d3b3
- Commit 0313d051, "Deprecate old .exist (#4881)": https://github.com/rrousselGit/riverpod/commit/0313d051713158b11aeb6b698c57981563021dae
- Source at tag riverpod-v3.5.0 (`element.dart`, `provider_container.dart`, `provider/provider.dart`, `misc.dart`): https://github.com/rrousselGit/riverpod/tree/riverpod-v3.5.0/packages/riverpod/lib
- Riverpod docs, "Automatic retry": https://riverpod.dev/docs/concepts2/retry
- Issue #4706 (closed by the commit above): https://github.com/rrousselGit/riverpod/issues/4706
