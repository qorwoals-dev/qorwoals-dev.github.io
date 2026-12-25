---
title: "mockito 5.9 and sealed classes: when you can delete provideDummy, and when you still can't"
tags: [flutter, dart, testing, mockito]
---

If your Flutter app models results and UI states with `sealed` classes, and you test it with mockito's generated mocks, you have probably seen this error the first time you stubbed a method:

```text
MissingDummyValueError: LoginResult
```

The usual fix was to call `provideDummy<LoginResult>(...)` in every test file that mocks such a method. mockito 5.9.0, published on pub.dev on December 8, 2026, changes the code generator so that mocks created with `@GenerateMocks` no longer need that call for most sealed types. Version 5.9.1, published on December 17, fixes a crash in the generator that hit exactly the case Flutter developers care about most: mocking a `Cubit` whose state is a sealed class.

There is a second reason to look at this release now. `build_runner` 2.17.1 and later require `package:build` 5.0.0, and mockito versions before 5.9.0 only allow `build` below 5.0.0. If you want a current `build_runner`, you have to move to mockito 5.9 anyway.

I ran every example below on Flutter stable. The new behaviour has clear limits, though: it doesn't help nice mocks, and it doesn't help sealed classes whose subclasses are all `final`. This post shows where the line is.

## Versions used

| Component | Version |
|---|---|
| Flutter | 3.50.4 stable (Dart 3.14.4), Linux x64, headless |
| mockito | 5.8.1, 5.9.0 and 5.9.1 (compared) |
| build_runner / build | 2.16.2+1 / 4.0.11 with mockito 5.8.1; 2.17.2 / 5.0.0 with 5.9.x |
| analyzer | 14.8.0 |
| flutter_bloc / bloc | 9.1.4 / 9.2.3 |
| material_ui | 1.14.0 (from the `flutter create --empty` template) |

All test output below was copied from those runs. I shortened absolute file paths to `test/...` and removed the tool's root warning; nothing else was edited. The runs used `env -u CLAUDECODE -u AI_AGENT flutter test`, because I ran them from an AI coding agent and wanted the normal test reporter.

## Background: why mockito needs dummy values at all

With null safety, a generated mock has to return a real value of the declared type from every method, even while you are only recording a stub. Look at what happens in this line:

```text
when(repo.login(any, any)).thenAnswer(...)
```

Dart evaluates `repo.login(any, any)` first. That calls the mock's `login` method, which forwards to `Mock.noSuchMethod`. mockito notices that a `when` is in progress, records the invocation, and returns the `returnValue` argument that the generated code passed in. The value is thrown away right after, but the method's return type is `Future<LoginResult>`, so it must be a real `Future` of a real `LoginResult`.

For a normal class, the generator writes a small `Fake` class that implements the type and returns an instance of it. A sealed class can't be implemented outside its own library, and the generated `.mocks.dart` file is a different library. So before 5.9 the generator gave up and emitted a call to `dummyValue<T>()`, which looks up values registered at run time with `provideDummy` or `provideDummyBuilder`. If nothing was registered, it throws `MissingDummyValueError`.

## The example app

Here is a small login feature. `lib/auth.dart` has two sealed hierarchies: the repository's result and the cubit's state.

```dart
import 'package:flutter_bloc/flutter_bloc.dart';

sealed class LoginResult {
  const LoginResult();
}

class LoginSuccess extends LoginResult {
  const LoginSuccess(this.userId);
  final String userId;
}

class LoginFailure extends LoginResult {
  const LoginFailure(this.reason);
  final String reason;
}

abstract interface class AuthRepository {
  Future<LoginResult> login(String email, String password);
}

sealed class LoginState {
  const LoginState();
}

class LoginIdle extends LoginState {
  const LoginIdle();
}

class LoginDone extends LoginState {
  const LoginDone(this.userId);
  final String userId;
}

class LoginError extends LoginState {
  const LoginError(this.message);
  final String message;
}

class LoginCubit extends Cubit<LoginState> {
  LoginCubit(this._repo) : super(const LoginIdle());

  final AuthRepository _repo;

  Future<void> submit(String email, String password) async {
    final result = await _repo.login(email, password);
    emit(switch (result) {
      LoginSuccess(:final userId) => LoginDone(userId),
      LoginFailure(:final reason) => LoginError(reason),
    });
  }
}
```

`lib/login_status.dart` renders the state:

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:material_ui/material_ui.dart';

import 'auth.dart';

class LoginStatus extends StatelessWidget {
  const LoginStatus({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocBuilder<LoginCubit, LoginState>(
      builder: (context, state) => Text(switch (state) {
        LoginIdle() => 'Please sign in',
        LoginDone(:final userId) => 'Welcome, $userId',
        LoginError(:final message) => 'Error: $message',
      }),
    );
  }
}
```

Two tests: a unit test that mocks the repository, and a widget test that mocks the cubit.

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/auth.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'login_cubit_test.mocks.dart';

@GenerateMocks([AuthRepository])
void main() {
  test('a failed login emits LoginError', () async {
    final repo = MockAuthRepository();
    when(repo.login(any, any))
        .thenAnswer((_) async => const LoginFailure('wrong password'));

    final cubit = LoginCubit(repo);
    await cubit.submit('jaemin@example.com', 'hunter2');

    expect(cubit.state, isA<LoginError>());
    verify(repo.login('jaemin@example.com', 'hunter2')).called(1);
  });
}
```

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/auth.dart';
import 'package:login_demo/login_status.dart';
import 'package:material_ui/material_ui.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'login_status_test.mocks.dart';

@GenerateMocks([LoginCubit])
void main() {
  testWidgets('shows the user id after login', (tester) async {
    final cubit = MockLoginCubit();
    when(cubit.state).thenReturn(const LoginDone('jaemin'));
    when(cubit.stream).thenAnswer((_) => const Stream.empty());

    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider<LoginCubit>.value(
          value: cubit,
          child: const LoginStatus(),
        ),
      ),
    );

    expect(find.text('Welcome, jaemin'), findsOneWidget);
  });
}
```

## Before: mockito 5.8.1

With mockito 5.8.1, `dart run build_runner build` succeeds, and both tests fail at the `when(...)` line. The unit test reports:

```text
MissingDummyValueError: LoginResult

This means Mockito was not smart enough to generate a dummy value of type
'LoginResult'. Please consider using either 'provideDummy' or 'provideDummyBuilder'
functions to give Mockito a proper dummy value.

Please note that due to implementation details Mockito sometimes needs users
to provide dummy values for some types, even if they plan to explicitly stub
all the called methods.

package:mockito/src/dummies.dart 161:3  dummyValue
test/login_cubit_test.mocks.dart 42:15  MockAuthRepository.login
test/login_cubit_test.dart 12:15        main.<fn>
```

The widget test fails in `MockLoginCubit.state` the same way. The generated getter shows why:

```dart
  @override
  _i2.LoginState get state => (super.noSuchMethod(
    Invocation.getter(#state),
    returnValue: _i3.dummyValue<_i2.LoginState>(
      this,
      Invocation.getter(#state),
    ),
  ) as _i2.LoginState);
```

## Upgrading, and the build_runner constraint

When I first asked pub for mockito 5.8.1 together with `build_runner: ^2.17.2`, version solving failed with this message:

```text
Because build_runner >=2.17.1 depends on build >=5.0.0 <5.1.0 and mockito >=5.5.1 <5.9.0 depends on build >=3.0.0 <5.0.0, build_runner >=2.17.1 is incompatible with mockito >=5.5.1 <5.9.0.
```

mockito 5.9.0 allows `build` 5.0.0. The dev dependencies after the upgrade:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  mockito: ^5.9.1
  build_runner: ^2.17.2
```

Use 5.9.1, not 5.9.0. With 5.9.0, code generation for the cubit test crashed:

```text
E mockito:mockBuilder on test/login_status_test.dart:
  Bad state: Asset URI is missing for class LoginIdle extends LoginState
```

This is the bug the 5.9.1 changelog describes: a mocked member returns a sealed class that the mocked class reaches only through a type argument of a supertype, "such as a `Cubit`'s `state`". `LoginCubit` never mentions `LoginState` in its own members; it inherits `LoginState get state` from `Cubit<LoginState>`.

With 5.9.1, generation succeeds and both tests pass with no `provideDummy` anywhere:

```text
00:00 +0: test/login_status_test.dart: shows the user id after login
00:00 +1: test/login_cubit_test.dart: a failed login emits LoginError
00:01 +2: All tests passed!
```

## How the generator picks a dummy now

Comparing the generated files from 5.8.1 and 5.9.1 shows the change. The cubit mock now declares a fake of one subclass and returns it from `state`:

```dart
class _FakeLoginIdle_0 extends _i1.SmartFake implements _i2.LoginIdle {
  _FakeLoginIdle_0(Object parent, Invocation parentInvocation)
    : super(parent, parentInvocation);
}
```

```dart
    returnValue: _FakeLoginIdle_0(this, Invocation.getter(#state)),
```

The repository mock does the same with `_FakeLoginSuccess_0`. `LoginSuccess` is a normal class in the same library, so the generator is allowed to implement it, and a `LoginSuccess` is a `LoginResult`.

Reading `lib/src/builder.dart` in the 5.9.1 archive, the rules for choosing a subtype are:

- Only direct subtypes declared in the sealed class's library are candidates. That matches the language rule that all direct subtypes of a sealed class live in its library.
- A candidate must be public and have no type parameters.
- A `base` or `final` class can't be faked, so it is skipped. A subclass that is itself `sealed` is searched recursively.
- If no class qualifies, a public enum that implements the sealed type is used, and the generated code returns one of its values.
- If nothing qualifies, the generator falls back to the old `dummyValue<T>()` call.

In my runs the generator picked the first declared subclass (`LoginIdle`, `LoginSuccess`). The source loops over the library's classes, so that is expected, but I wouldn't depend on which one you get.

Why is it safe to use an arbitrary subclass? The comment in the builder says the fake is only used "for values which are discarded after stubbing". `Mock.noSuchMethod` returns `returnValue` only while a `when`, `verify` or `untilCalled` is being recorded. For a real call with no matching stub, a `@GenerateMocks` mock throws a missing-stub error, as the mockito README describes. So the fake `LoginIdle` never reaches your cubit or widget. If something did call a member on it, `SmartFake` throws an error naming the unstubbed member.

## Where it still fails

### All subclasses are final

Many codebases declare sealed subclasses as `final class`. Here is a payment gateway written that way (`lib/payment.dart`):

```dart
sealed class PaymentResult {
  const PaymentResult();
}

final class Paid extends PaymentResult {
  const Paid();
}

final class Declined extends PaymentResult {
  const Declined();
}

abstract interface class PaymentGateway {
  Future<PaymentResult> charge(int cents);
}
```

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/payment.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'payment_test.mocks.dart';

@GenerateMocks([PaymentGateway])
void main() {
  test('charging 100 cents succeeds', () async {
    final gateway = MockPaymentGateway();
    when(gateway.charge(any)).thenAnswer((_) async => const Paid());

    expect(await gateway.charge(100), isA<Paid>());
  });
}
```

On 5.9.1 this still fails with `MissingDummyValueError: PaymentResult`, and the generated code still calls `dummyValue<PaymentResult>`. A `final` class can't be implemented outside its library, so there is nothing to fake. You can drop `final` from one subclass, or keep calling `provideDummy`.

### An enum implementing the sealed type works

```dart
sealed class Badge {}

enum StandardBadge implements Badge { gold, silver }

abstract interface class BadgeService {
  Badge badgeFor(String userId);
}
```

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/badge.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'badge_test.mocks.dart';

@GenerateMocks([BadgeService])
void main() {
  test('returns the stubbed badge', () {
    final service = MockBadgeService();
    when(service.badgeFor(any)).thenReturn(StandardBadge.silver);

    expect(service.badgeFor('jaemin'), StandardBadge.silver);
  });
}
```

This passes on 5.9.1. The generated mock uses `returnValue: _i2.StandardBadge.gold`.

### Nice mocks

The mockito README recommends `@GenerateNiceMocks` over `@GenerateMocks`. The 5.9.0 changelog says nice mocks "still need `provideDummy` for their default return value". In practice that means more than you might think. Here is the generated nice mock of `AuthRepository` on 5.9.1:

```dart
class MockAuthRepository extends _i1.Mock implements _i2.AuthRepository {
  @override
  _i3.Future<_i2.LoginResult> login(String? email, String? password) =>
      (super.noSuchMethod(
        Invocation.method(#login, [email, password]),
        returnValue: _i3.Future<_i2.LoginResult>.value(
          _FakeLoginSuccess_0(
            this,
            Invocation.method(#login, [email, password]),
          ),
        ),
        returnValueForMissingStub: _i3.Future<_i2.LoginResult>.value(
          _i4.dummyValue<_i2.LoginResult>(
            this,
            Invocation.method(#login, [email, password]),
          ),
        ),
      ) as _i3.Future<_i2.LoginResult>);
}
```

Both named arguments are evaluated before `noSuchMethod` runs. So the `dummyValue` call throws on every call, including the call inside `when(...)`. In a separate run I generated the same nice mock under another name and stubbed `login` without `provideDummy`. The test failed at the `when` line with `MissingDummyValueError: LoginResult`. The fix is the same as before 5.9:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/auth.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'nice_test.mocks.dart';

@GenerateNiceMocks([MockSpec<AuthRepository>()])
void main() {
  setUp(() => provideDummy<LoginResult>(const LoginFailure('dummy')));

  test('unstubbed call on a nice mock returns the provided dummy', () async {
    final repo = MockAuthRepository();
    final result = await repo.login('a@example.com', 'pw');
    expect(result, isA<LoginFailure>());
  });
}
```

This makes sense: for a nice mock, the dummy is the value your code under test receives when nothing was stubbed, so mockito shouldn't pick a subclass for you.

### One failure can break the next test

When I put several of these cases in one file, a test that only stubbed an enum-returning method failed with a confusing error:

```text
Invalid argument(s): An argument matcher (like `any`) was either not used as an immediate argument to Symbol("badgeFor") ...
```

The test before it had thrown `MissingDummyValueError` from inside `when(gateway.charge(any))`, after `any` had been stored but before the `when` finished. Run alone, the enum test passed. Adding `tearDown(resetMockitoState);` made the second test pass in the combined run. `resetMockitoState` clears stored argument matchers, and also clears dummies registered with `provideDummy`. Register dummies in `setUp`, not `setUpAll`, if you use it.

## Bonus: verify().called now shows the calls

5.9.0 also improves one failure message. This test checks that the cubit logs in once, but `submit` runs twice:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:login_demo/auth.dart';
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';

import 'verify_test.mocks.dart';

@GenerateMocks([AuthRepository])
void main() {
  test('logs in exactly once', () async {
    final repo = MockAuthRepository();
    when(repo.login(any, any))
        .thenAnswer((_) async => const LoginSuccess('jaemin'));

    final cubit = LoginCubit(repo);
    await cubit.submit('jaemin@example.com', 'first');
    await cubit.submit('jaemin@example.com', 'second');

    verify(repo.login('jaemin@example.com', any)).called(1);
  });
}
```

On 5.9.1 the failure lists the matching calls:

```text
Expected: <1>
  Actual: <2>
Unexpected number of calls. Matching calls:
  MockAuthRepository.login('jaemin@example.com', 'first')
  MockAuthRepository.login('jaemin@example.com', 'second')
```

On 5.8.1, with a `provideDummy` added so the test could run, the reason was only `Unexpected number of calls`. The source caps the list at 10 calls.

## Trade-offs and when to use it

These are my recommendations, not rules from the mockito team.

- If you use `@GenerateMocks`, upgrade to 5.9.1 and delete `provideDummy` calls for sealed types that have at least one plain subclass or an implementing enum. Regenerate and run the tests to see which ones you still need.
- If you use `@GenerateNiceMocks`, which the README recommends, nothing changes for sealed return types. Keep `provideDummy`, and pick a dummy that makes sense as a "nothing stubbed" result, because your code will see it.
- Don't make a subclass non-`final` only to please the mock generator. `final` documents a real design choice. A `provideDummy` line in a test helper is cheaper.
- Skip 5.9.0 if you mock cubits or blocs with sealed states. The generator crash is fixed in 5.9.1.
- I only tested Flutter 3.50.4 stable on Linux, with `bloc` and the mockito builder. I didn't test the 3.52 beta, web, or `package:bloc_test`'s `MockCubit`, which is built on mocktail rather than mockito.

## Takeaways

- mockito 5.9.0 (December 8, 2026) lets `@GenerateMocks` mocks stub methods that return sealed classes without `provideDummy`, by faking a subclass or using an enum value during stubbing only.
- 5.9.1 (December 17) fixes "Asset URI is missing" when the sealed type comes from a supertype's type argument, such as `Cubit<LoginState>.state`. Use 5.9.1.
- It doesn't help when every subclass is `final`, `base` or generic, and it doesn't help nice mocks at all, because their `returnValueForMissingStub` still calls `dummyValue` on every call.
- `build_runner` 2.17.1 and later need `build` 5.0.0, which only mockito 5.9.0 and later allow.
- `verify(...).called(n)` failures now list up to 10 matching calls.

## References

- mockito changelog (5.9.0, 5.9.1): https://pub.dev/packages/mockito/changelog
- mockito 5.9.1 on pub.dev: https://pub.dev/packages/mockito/versions/5.9.1
- mockito README, "Nice mocks vs classic mocks": https://pub.dev/packages/mockito
- mockito null safety README: https://github.com/dart-lang/build/blob/master/builder_pkgs/mockito/NULL_SAFETY_README.md
- `provideDummy` API: https://pub.dev/documentation/mockito/latest/mockito/provideDummy.html
- `GenerateNiceMocks` API: https://pub.dev/documentation/mockito/latest/annotations/GenerateNiceMocks-class.html
- build_runner changelog: https://pub.dev/packages/build_runner/changelog
- Dart class modifiers (`sealed`, `final`, `base`): https://dart.dev/language/class-modifiers
- bloc_test package: https://pub.dev/packages/bloc_test
- Flutter release archive JSON: https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
