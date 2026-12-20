---
title: "Riverpod 3.5's ProviderDisposedException: stop reporting abandoned loads as crashes"
tags: [flutter, riverpod, state-management, error-handling]
---

A user opens a chat room, the messages are still loading, and they hit back. Nothing is wrong with the app. But if your `ProviderObserver` forwards `providerDidFail` to Crashlytics or Sentry, Riverpod 3.4 could send you a `Bad state: The provider ... was disposed during loading state, yet no value could be emitted.` for that tap. The pull request that fixed riverpod#4706 describes exactly this: navigating away from a screen mid-load "was flooding Sentry with `StateError`s from disposed providers".

Riverpod 3.5.0 (released November 6, 2026, together with flutter_riverpod and hooks_riverpod 3.5.0) fixes this in two ways. Observers are no longer told about failures that happen after a provider is gone, and the error itself is now a dedicated `ProviderDisposedException` instead of a `StateError`. The second change has a side effect the changelog doesn't mention: Riverpod 3's automatic retry treats the new type differently. This post shows the before and after with a Flutter widget test, then the retry change, and ends with a small `provider.exists` naming trap from the same release.

## Versions used

| Component | Version |
|---|---|
| Flutter | 3.50.3 stable (Dart 3.14.3), cloned at the release tag |
| flutter_riverpod / riverpod | 3.5.0, compared with 3.4.3 |
| material_ui | 1.14.0 |
| Pure Dart checks | Dart SDK 3.14.3, `riverpod` 3.5.0 and 3.4.3 |
| Machine | Linux x64, `flutter test` (headless) |

Every output in this post was copied from a real run. Nothing ran on a phone.

## Background: what "disposed while loading" means

An `autoDispose` provider is destroyed shortly after its last listener goes away. In Flutter, the listener is usually a `ConsumerWidget` that called `ref.watch`, so popping the screen removes it. If the provider is still loading at that moment, anything that was waiting for its value has to be told something.

What it is told depends on the provider type. A `FutureProvider` owns a real `Future`: if you dispose it mid-load, a pending `.future` still completes with that future's result. I checked this on 3.5.0: an `autoDispose` `FutureProvider` chain was disposed while loading, and the awaited `.future` still printed `Hello Ada` once the delay ended.

A `StreamProvider` has no such fallback. Its `.future` means "the first value of the stream", and a disposed stream will never produce one. So Riverpod completes `.future` with an error. In 3.4.3 that error was a `StateError`. Streams are what many apps listen to for live data. Supabase's `.stream()` query builder, for example, extends `Stream` (checked in `supabase` 2.16.6), and Firestore snapshots are streams too.

The noise came from the provider *after* the stream. Commit c5e4967e, which closes #4706, explains the path:

1. An `autoDispose` `StreamProvider` is disposed before emitting its first value.
2. Its `dispose()` completes `.future` with the error.
3. A dependent `FutureProvider` that was awaiting `upstream.future` receives the error in a microtask.
4. The dependent's `onError()` runs and calls `providerDidFail`, even though the error only means the screen went away.

## What changed in 3.5.0

The fix has two parts:

- In `ElementWithFuture`, both `onData` and `onError` now check `!_disposed`. After disposal, a result is only forwarded to `provider.future`. It no longer updates the state, and observers are not notified. `ProviderObserver.providerDidFail` documents this now: it is "not called when a provider is disposed before emitting its first value (see ProviderDisposedException)".
- `_missingLastValueError()` returns `ProviderDisposedException(origin)` instead of a `StateError`. The class is `final`, `implements Exception`, and has a `provider` field naming the provider that was disposed. Its doc comment calls this "a normal lifecycle event" and "not a programming error".

The new type is exported from `package:riverpod/misc.dart` and `package:flutter_riverpod/misc.dart`, **not** from the main `flutter_riverpod.dart` library. You need a second import to use it.

## A test that shows the difference

Here is a small app: a room screen watches `previewProvider`, which awaits the first value of `messagesProvider`, an `autoDispose` stream from a repository. The observer forwards failures to a reporting callback.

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

The tests swap the repository for one backed by a `StreamController` that never emits (a slow network), open the room, and pop it while the spinner is still showing:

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

On flutter_riverpod 3.5.0, `flutter analyze` reports no issues and all three tests pass:

```text
00:00 +0: leaving a room before the first message reports nothing
00:00 +1: a real backend error is still reported
00:01 +2: ProviderDisposedException is an Exception, not an Error
00:01 +3: All tests passed!
```

I then pinned `flutter_riverpod: 3.4.3`, removed the two `ProviderDisposedException` lines (the type doesn't exist there), and ran the same widget tests. The first test fails:

```text
Expected: empty
  Actual: [
            StateError:Bad state: The provider StreamProvider<String>#e1c1f(general) was disposed
during loading state, yet no value could be emitted.
          ]
```

That one entry is the crash report you would have received for a back tap.

Two details from the second test are worth knowing even outside this change. First, a real error is still reported, so the fix doesn't hide genuine failures. Second, it is reported **twice**, once from `messagesProvider` and once from `previewProvider`, because the dependent rethrows the error it got from `.future`. I confirmed the two provider names with a temporary print in the observer. If your crash reporter groups by message, expect one group with doubled counts.

The test uses a `StateError` on purpose. Errors are not retried by Riverpod's default retry, so the failure shows up immediately. That leads to the next section.

## The side effect: disposal errors are now retried

Riverpod 3 retries failing providers automatically. The default, `ProviderContainer.defaultRetry`, gives up immediately for two kinds of error: `ProviderException` and anything that is an `Error`. Everything else is retried up to 10 times, with a delay that doubles from 200 ms up to a 6.4 s cap. The docs give the reasoning: `Error`s "indicate a bug in the code, and retrying would not help."

`StateError` is an `Error`. `ProviderDisposedException` is an `Exception`. So the same disposal now takes a different path through retry. You can see this when a long-lived provider reads an `autoDispose` one with `ref.read`, which doesn't keep it alive:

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

On riverpod 3.5.0:

```text
default retry: AsyncError after 38302 ms, messagesProvider built 11 times
  error: ProviderDisposedException
retryPolicy: AsyncError after 1 ms, messagesProvider built 1 times
  error: ProviderDisposedException
```

The same program on 3.4.3 (without the `retryPolicy` run, which needs the new type):

```text
default retry: AsyncError after 44 ms, messagesProvider built 1 times
  error: StateError
```

With the default policy on 3.5.0, `summaryProvider` sits in `AsyncLoading` with `retrying == true` for about 38 seconds. That is 200 + 400 + 800 + 1600 + 3200 + 5 × 6400 ms. Every retry runs the body again, which creates `messagesProvider` again, opens the stream again, and disposes it again. In a separate run that logged observer calls, `providerDidFail` fired once, at the very end, with a `ProviderDisposedException`. So this case still reaches your observer: it comes from a provider that is alive. The `is ProviderDisposedException` check in the observer above is there for this case.

The real fix is in the provider: `ref.read` on an `autoDispose` provider inside another provider's body is the bug here. With `ref.watch(messagesProvider.future)` instead, the same program resolves `Summary: hello` with one build of the stream provider (checked with a stream that emits after 300 ms). The custom `retryPolicy` is a safety net. Disposal errors fail fast, and everything else keeps the default behaviour, because the function delegates to `ProviderContainer.defaultRetry`.

## Migration checklist

- **Catch the new type.** Code with `on StateError` around `await ref.watch(x.future)` to ignore disposal no longer matches it. Import `ProviderDisposedException` from `misc.dart` and catch that instead. The class doc suggests returning a neutral value in the dependent.
- **Keep the observer filter.** 3.5.0 removes the noisy path through disposed providers, but live providers can still fail with this exception, as shown above.
- **Decide on retry.** If you have providers that may lose an upstream, either fix the dependency (`ref.watch`) or add a retry function like `retryPolicy`. `ProviderScope` and `ProviderContainer` both take `retry:`.

## A naming trap in the same release: `provider.exists`

3.5.0 also deprecates `ref.exists(provider)` and `container.exists(provider)` in favour of a listenable, so you can write `ref.listen` on whether a provider is mounted. The changelog calls it `provider.exist`, and the deprecation message says "Use `ref.read/watch/listen(provider.exist)` instead". But the getter in the 3.5.0 source is `exists`:

```text
error - exist_typo.dart:5:32 - The getter 'exist' isn't defined for the type 'Provider<int>'. ... - undefined_getter
 info - exist_typo.dart:6:19 - 'exists' is deprecated and shouldn't be used. Use `ref.read/watch/listen(provider.exist)` instead. ...
```

Use `container.read(counter.exists)` or `ref.listen(counter.exists, ...)`. When I listened on an `autoDispose` provider's `exists`, it reported `false -> true` when a listener mounted it and `true -> false` after the listener closed. Notifications are delivered in a microtask, while `read` returns the current value right away. Reading `exists` does not create the provider. The getter was still named `exists` on the main branch on December 18, 2026.

The release has a few more items I didn't test, so here they are as changelog claims only. DevTools now keeps only the current provider snapshot unless you set `debugTrackProviderHistory = true`. A diamond-dependency `markNeedsBuild` error when resuming paused subscriptions was fixed. `StreamProvider` no longer retains obsolete dependency subscriptions. And riverpod_lint 3.2.0 adds `prefer_keep_alive_annotation`.

## Trade-offs and limits

- **Fewer reports, less visibility.** If you were (perhaps unknowingly) using those `StateError`s to see which screens start loads that users abandon, that signal is gone from observers. If you want it back, you have to log it yourself.
- **Retry is a behaviour change.** The changelog doesn't mention retry. The 38-second loop comes from combining the new `Exception` type with the existing default retry, and I measured it on 3.5.0. It only matters for providers whose upstream can be disposed while they are still alive.
- **Not tested on devices.** Everything here ran in `flutter test` and the Dart VM. The lifecycle logic is pure Dart, but I did not check timing with a real router or a real backend.

## Takeaways

1. In Riverpod 3.5.0, a provider disposed before its first value completes `.future` with `ProviderDisposedException` instead of `StateError`, and observers are no longer notified about it.
2. The problem only shows up with providers that have no future to fall back on, mostly `StreamProvider`s. `FutureProvider`s still resolve with their own future.
3. Import the type from `misc.dart`. Filter it in your crash-reporting observer and catch it where you previously caught `StateError`.
4. Because it is an `Exception`, Riverpod's default retry now retries it: 10 retries over about 38 s in my test. Fix `ref.read` misuse, or add a retry function that returns `null` for it.
5. The new existence listenable is `provider.exists`, not `provider.exist` as the changelog says.

## References

- riverpod 3.5.0 changelog: https://pub.dev/packages/riverpod/changelog
- flutter_riverpod 3.5.0 changelog: https://pub.dev/packages/flutter_riverpod/changelog
- Commit c5e4967e, "fix: avoid calling providerDidFail after provider disposal (#4706) (#4733)": https://github.com/rrousselGit/riverpod/commit/c5e4967e6a4d7ee2a417a302339d969121b4d3b3
- Commit 0313d051, "Deprecate old .exist (#4881)": https://github.com/rrousselGit/riverpod/commit/0313d051713158b11aeb6b698c57981563021dae
- Source at tag riverpod-v3.5.0 (`element.dart`, `provider_container.dart`, `provider/provider.dart`, `misc.dart`): https://github.com/rrousselGit/riverpod/tree/riverpod-v3.5.0/packages/riverpod/lib
- Riverpod docs, "Automatic retry": https://riverpod.dev/docs/concepts2/retry
- Issue #4706 (closed by the commit above): https://github.com/rrousselGit/riverpod/issues/4706
