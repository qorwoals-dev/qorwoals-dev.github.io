---
title: "mockito 5.9와 sealed class: provideDummy를 지워도 되는 경우와 아직 안 되는 경우"
tags: [flutter, dart, testing, mockito]
english_post: /blog/mockito-5-9-sealed-class-dummies-flutter/
---

Flutter 앱에서 결과 타입이나 UI 상태를 `sealed` class로 모델링하고, mockito가 생성한 mock으로 테스트한다면 메서드를 처음 stub할 때 이런 에러를 본 적이 있을 겁니다.

```text
MissingDummyValueError: LoginResult
```

지금까지의 해결책은 그런 메서드를 mock하는 테스트 파일마다 `provideDummy<LoginResult>(...)`를 호출하는 것이었습니다. 2026년 12월 8일 pub.dev에 올라온 mockito 5.9.0은 코드 생성기를 바꿔서, `@GenerateMocks`로 만든 mock은 대부분의 sealed 타입에 대해 이 호출이 더 이상 필요 없게 했습니다. 12월 17일에 나온 5.9.1은 Flutter 개발자에게 가장 중요한 경우, 즉 상태가 sealed class인 `Cubit`을 mock할 때 생성기가 죽는 버그를 고쳤습니다.

지금 이 릴리스를 봐야 하는 이유가 하나 더 있습니다. `build_runner` 2.17.1 이상은 `package:build` 5.0.0을 요구하는데, mockito 5.9.0 이전 버전은 `build` 5.0.0 미만만 허용합니다. 최신 `build_runner`를 쓰려면 어차피 mockito 5.9로 올려야 합니다.

아래 예제는 모두 Flutter stable에서 직접 실행했습니다. 다만 새 동작에는 분명한 한계가 있습니다. nice mock에는 도움이 되지 않고, 하위 클래스가 전부 `final`인 sealed class에도 도움이 되지 않습니다. 이 글에서는 그 경계가 어디인지 보여 드립니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter | 3.50.4 stable (Dart 3.14.4), Linux x64, headless |
| mockito | 5.8.1, 5.9.0, 5.9.1 (비교) |
| build_runner / build | mockito 5.8.1에서는 2.16.2+1 / 4.0.11, 5.9.x에서는 2.17.2 / 5.0.0 |
| analyzer | 14.8.0 |
| flutter_bloc / bloc | 9.1.4 / 9.2.3 |
| material_ui | 1.14.0 (`flutter create --empty` 템플릿에 포함) |

아래 테스트 출력은 모두 그 실행 결과에서 복사했습니다. 절대 경로는 `test/...`로 줄였고 루트 실행 경고는 뺐으며, 그 밖에는 고치지 않았습니다. AI 코딩 에이전트 안에서 실행했기 때문에 일반 테스트 리포터를 쓰려고 `env -u CLAUDECODE -u AI_AGENT flutter test`로 돌렸습니다.

## 배경: mockito에는 왜 dummy 값이 필요한가

null safety 환경에서 생성된 mock은 stub을 기록하는 중이라도 모든 메서드에서 선언된 타입의 실제 값을 돌려줘야 합니다. 다음 줄에서 어떤 일이 일어나는지 보겠습니다.

```text
when(repo.login(any, any)).thenAnswer(...)
```

Dart는 먼저 `repo.login(any, any)`를 평가합니다. 이 호출은 mock의 `login` 메서드로 들어가고, 그 메서드는 `Mock.noSuchMethod`로 넘깁니다. mockito는 지금 `when`이 진행 중이라는 걸 알아채고 호출을 기록한 뒤, 생성된 코드가 넘겨 준 `returnValue` 인자를 그대로 돌려줍니다. 이 값은 곧바로 버려지지만, 메서드의 반환 타입이 `Future<LoginResult>`이므로 진짜 `LoginResult`를 담은 진짜 `Future`여야 합니다.

일반 class라면 생성기가 그 타입을 implement하는 작은 `Fake` class를 만들어 그 인스턴스를 돌려줍니다. 하지만 sealed class는 자기 라이브러리 밖에서 implement할 수 없고, 생성된 `.mocks.dart` 파일은 다른 라이브러리입니다. 그래서 5.9 이전의 생성기는 포기하고 `dummyValue<T>()` 호출을 넣었습니다. 이 함수는 런타임에 `provideDummy`나 `provideDummyBuilder`로 등록된 값을 찾고, 등록된 게 없으면 `MissingDummyValueError`를 던집니다.

## 예제 앱

작은 로그인 기능입니다. `lib/auth.dart`에는 sealed 계층이 두 개 있습니다. repository의 결과와 cubit의 상태입니다.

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

`lib/login_status.dart`는 상태를 화면에 그립니다.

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

테스트는 두 개입니다. repository를 mock하는 unit test와 cubit을 mock하는 widget test입니다.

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

## 이전: mockito 5.8.1

mockito 5.8.1에서는 `dart run build_runner build`는 성공하지만, 두 테스트 모두 `when(...)` 줄에서 실패합니다. unit test의 출력은 이렇습니다.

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

widget test도 `MockLoginCubit.state`에서 같은 이유로 실패합니다. 생성된 getter를 보면 이유가 보입니다.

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

## 업그레이드와 build_runner 제약

처음에 mockito 5.8.1과 `build_runner: ^2.17.2`를 함께 요청했더니 버전 해석이 다음 메시지와 함께 실패했습니다.

```text
Because build_runner >=2.17.1 depends on build >=5.0.0 <5.1.0 and mockito >=5.5.1 <5.9.0 depends on build >=3.0.0 <5.0.0, build_runner >=2.17.1 is incompatible with mockito >=5.5.1 <5.9.0.
```

mockito 5.9.0부터 `build` 5.0.0을 허용합니다. 업그레이드한 뒤의 dev dependency는 다음과 같습니다.

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
  mockito: ^5.9.1
  build_runner: ^2.17.2
```

5.9.0이 아니라 5.9.1을 쓰세요. 5.9.0에서는 cubit 테스트의 코드 생성이 이렇게 죽었습니다.

```text
E mockito:mockBuilder on test/login_status_test.dart:
  Bad state: Asset URI is missing for class LoginIdle extends LoginState
```

5.9.1 changelog가 설명하는 버그가 바로 이것입니다. mock 대상 멤버가 sealed class를 반환하는데, mock 대상 class가 그 타입에 supertype의 타입 인자를 통해서만 닿는 경우, changelog의 표현으로는 "such as a `Cubit`'s `state`"입니다. `LoginCubit`은 자기 멤버에서 `LoginState`를 한 번도 언급하지 않고, `LoginState get state`를 `Cubit<LoginState>`에게서 상속받습니다.

5.9.1에서는 생성이 성공하고, `provideDummy` 없이 두 테스트가 모두 통과합니다.

```text
00:00 +0: test/login_status_test.dart: shows the user id after login
00:00 +1: test/login_cubit_test.dart: a failed login emits LoginError
00:01 +2: All tests passed!
```

## 생성기가 이제 dummy를 고르는 방법

5.8.1과 5.9.1이 생성한 파일을 비교하면 무엇이 바뀌었는지 보입니다. cubit mock은 이제 하위 클래스 하나의 fake를 선언하고 `state`에서 그것을 돌려줍니다.

```dart
class _FakeLoginIdle_0 extends _i1.SmartFake implements _i2.LoginIdle {
  _FakeLoginIdle_0(Object parent, Invocation parentInvocation)
    : super(parent, parentInvocation);
}
```

```dart
    returnValue: _FakeLoginIdle_0(this, Invocation.getter(#state)),
```

repository mock도 `_FakeLoginSuccess_0`으로 같은 일을 합니다. `LoginSuccess`는 같은 라이브러리에 있는 평범한 class라서 생성기가 implement할 수 있고, `LoginSuccess`는 `LoginResult`이기도 합니다.

5.9.1 아카이브의 `lib/src/builder.dart`를 읽어 보면 하위 타입을 고르는 규칙은 다음과 같습니다.

- sealed class와 같은 라이브러리에 선언된 직접 하위 타입만 후보가 됩니다. sealed class의 직접 하위 타입은 모두 그 라이브러리에 있어야 한다는 언어 규칙과 맞습니다.
- 후보는 public이어야 하고 타입 파라미터가 없어야 합니다.
- `base`나 `final` class는 fake를 만들 수 없으므로 건너뜁니다. 하위 클래스가 다시 `sealed`이면 재귀적으로 찾습니다.
- 조건에 맞는 class가 없으면 그 sealed 타입을 implement하는 public enum을 쓰고, 생성된 코드는 그 enum 값 중 하나를 돌려줍니다.
- 그것도 없으면 예전처럼 `dummyValue<T>()` 호출로 돌아갑니다.

제가 실행했을 때는 생성기가 처음 선언된 하위 클래스(`LoginIdle`, `LoginSuccess`)를 골랐습니다. 소스가 라이브러리의 class 목록을 순서대로 도는 구조라 예상할 수 있는 결과지만, 어느 것이 골라지는지에 기대지는 않는 게 좋습니다.

아무 하위 클래스나 써도 왜 안전할까요? builder의 주석에 따르면 이 fake는 "stub한 뒤에 버려지는 값에만" 쓰입니다. `Mock.noSuchMethod`는 `when`, `verify`, `untilCalled`를 기록하는 동안에만 `returnValue`를 돌려줍니다. 일치하는 stub이 없는 실제 호출이면, mockito README 설명대로 `@GenerateMocks` mock은 missing-stub 에러를 던집니다. 그래서 가짜 `LoginIdle`이 cubit이나 widget에 전달될 일은 없습니다. 만약 누군가 그 객체의 멤버를 호출하면 `SmartFake`가 stub되지 않은 멤버 이름을 담은 에러를 던집니다.

## 여전히 실패하는 경우

### 하위 클래스가 전부 final일 때

sealed 하위 클래스를 `final class`로 선언하는 코드베이스가 많습니다. 그렇게 작성한 결제 gateway입니다(`lib/payment.dart`).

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

5.9.1에서도 이 테스트는 `MissingDummyValueError: PaymentResult`로 실패하고, 생성된 코드도 여전히 `dummyValue<PaymentResult>`를 호출합니다. `final` class는 라이브러리 밖에서 implement할 수 없으니 fake로 만들 대상이 없습니다. 하위 클래스 하나에서 `final`을 빼거나, 계속 `provideDummy`를 쓰면 됩니다.

### sealed 타입을 implement하는 enum은 된다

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

이 테스트는 5.9.1에서 통과합니다. 생성된 mock은 `returnValue: _i2.StandardBadge.gold`를 씁니다.

### nice mock

mockito README는 `@GenerateMocks`보다 `@GenerateNiceMocks`를 권장합니다. 5.9.0 changelog에는 nice mock이 "기본 반환값을 위해서는 여전히 `provideDummy`가 필요하다"고 적혀 있습니다. 실제로는 생각보다 범위가 넓습니다. 5.9.1이 생성한 `AuthRepository`의 nice mock은 이렇습니다.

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

두 named 인자는 `noSuchMethod`가 실행되기 전에 모두 평가됩니다. 그래서 `dummyValue` 호출이 `when(...)` 안의 호출을 포함해 모든 호출에서 예외를 던집니다. 별도 실행에서 같은 nice mock을 다른 이름으로 생성하고 `provideDummy` 없이 `login`을 stub해 봤더니, 테스트가 `when` 줄에서 `MissingDummyValueError: LoginResult`로 실패했습니다. 해결 방법은 5.9 이전과 같습니다.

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

생각해 보면 납득이 갑니다. nice mock에서 dummy는 아무것도 stub하지 않았을 때 테스트 대상 코드가 실제로 받는 값이므로, mockito가 하위 클래스를 마음대로 골라 주면 안 됩니다.

### 실패 하나가 다음 테스트를 망가뜨린다

이 경우들을 한 파일에 몰아넣었더니, enum을 반환하는 메서드만 stub하는 테스트가 엉뚱한 에러로 실패했습니다.

```text
Invalid argument(s): An argument matcher (like `any`) was either not used as an immediate argument to Symbol("badgeFor") ...
```

바로 앞 테스트가 `when(gateway.charge(any))` 안에서 `MissingDummyValueError`를 던졌는데, 그 시점은 `any`가 저장된 뒤이고 `when`이 끝나기 전이었습니다. enum 테스트만 따로 돌리면 통과했습니다. `tearDown(resetMockitoState);`를 추가하자 같은 묶음 실행에서도 두 번째 테스트가 통과했습니다. `resetMockitoState`는 저장된 argument matcher를 지우고, `provideDummy`로 등록한 dummy도 함께 지웁니다. 이 함수를 쓴다면 dummy 등록은 `setUpAll`이 아니라 `setUp`에서 하세요.

## 덤: verify().called가 이제 호출 목록을 보여 준다

5.9.0은 실패 메시지 하나도 개선했습니다. 다음 테스트는 cubit이 로그인을 한 번만 하는지 확인하지만, `submit`이 두 번 실행됩니다.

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

5.9.1에서는 실패 메시지에 일치한 호출이 나열됩니다.

```text
Expected: <1>
  Actual: <2>
Unexpected number of calls. Matching calls:
  MockAuthRepository.login('jaemin@example.com', 'first')
  MockAuthRepository.login('jaemin@example.com', 'second')
```

5.8.1에서는(테스트가 돌아가도록 `provideDummy`를 추가한 상태로) 이유가 `Unexpected number of calls` 한 줄뿐이었습니다. 소스상 목록은 최대 10개까지만 나옵니다.

## 트레이드오프와 언제 쓸지

아래는 제 권장 사항이며, mockito 팀이 정한 규칙은 아닙니다.

- `@GenerateMocks`를 쓴다면 5.9.1로 올리고, 평범한 하위 클래스나 implement하는 enum이 하나라도 있는 sealed 타입에 대해서는 `provideDummy` 호출을 지우세요. 다시 생성하고 테스트를 돌려 보면 아직 필요한 것이 무엇인지 알 수 있습니다.
- README가 권장하는 `@GenerateNiceMocks`를 쓴다면 sealed 반환 타입에 대해서는 바뀌는 게 없습니다. `provideDummy`를 유지하고, 코드가 실제로 그 값을 보게 되므로 "아무것도 stub하지 않았다"는 결과로 말이 되는 dummy를 고르세요.
- mock 생성기를 만족시키려고 하위 클래스에서 `final`을 빼지는 마세요. `final`은 실제 설계 의도를 나타냅니다. 테스트 helper에 `provideDummy` 한 줄을 두는 편이 비용이 적습니다.
- sealed 상태를 가진 cubit이나 bloc을 mock한다면 5.9.0은 건너뛰세요. 생성기 crash는 5.9.1에서 고쳐졌습니다.
- 저는 Linux의 Flutter 3.50.4 stable에서 `bloc`과 mockito builder만 테스트했습니다. 3.52 beta, web, 그리고 mockito가 아니라 mocktail 기반인 `package:bloc_test`의 `MockCubit`은 테스트하지 않았습니다.

## 정리

- mockito 5.9.0(2026년 12월 8일)부터 `@GenerateMocks` mock은 sealed class를 반환하는 메서드를 `provideDummy` 없이 stub할 수 있습니다. stub하는 동안에만 하위 클래스의 fake나 enum 값을 씁니다.
- 5.9.1(12월 17일)은 sealed 타입이 `Cubit<LoginState>.state`처럼 supertype의 타입 인자에서 올 때 나던 "Asset URI is missing"을 고쳤습니다. 5.9.1을 쓰세요.
- 하위 클래스가 모두 `final`, `base`이거나 제네릭이면 도움이 되지 않고, nice mock에는 전혀 도움이 되지 않습니다. nice mock의 `returnValueForMissingStub`은 여전히 매 호출마다 `dummyValue`를 부르기 때문입니다.
- `build_runner` 2.17.1 이상은 `build` 5.0.0이 필요하고, 이를 허용하는 것은 mockito 5.9.0 이상뿐입니다.
- `verify(...).called(n)` 실패 메시지에 일치한 호출이 최대 10개까지 나옵니다.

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
