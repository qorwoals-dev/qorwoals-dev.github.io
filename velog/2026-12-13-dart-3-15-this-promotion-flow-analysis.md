---
title: "Dart 3.15 베타: `this`도 타입 승격된다, 그리고 flow analysis가 증명한 타입을 더 오래 기억한다"
tags: [flutter, dart, type-promotion, flow-analysis]
english_post: /blog/dart-3-15-this-promotion-flow-analysis/
---

Dart를 써 본 사람이라면 이런 우회 코드를 한 번쯤은 써 봤을 겁니다.

```dart
extension NameOrPlaceholder on String? {
  String get orPlaceholder {
    final self = this;
    if (self == null || self.isEmpty) return '(no name)';
    return self;
  }
}
```

`self` 변수는 오직 컴파일러를 달래기 위해 존재합니다. flow analysis는 `self == null` 뒤에 지역 변수를 승격(promotion)해 주지만, `this`에 대한 검사는 무시해 왔습니다. sealed 클래스 계층에서도 같은 문제가 생깁니다. 기반 클래스의 메서드에서 `this is Circle`을 검사해도, `this`를 지역 변수에 먼저 복사하지 않으면 `radius`를 읽을 수 없었습니다.

Dart 3.15가 이 제약을 없앱니다. `main` 브랜치의 SDK changelog(아직 "Unreleased" 상태)에는 flow analysis 변경이 두 가지 올라 있습니다. 첫째, **`this`도 지역 변수처럼 승격**됩니다. 둘째, 두 분기가 서로 다른 중간 타입을 거쳐 같은 타입에 도달했더라도, **두 분기가 공유하는 승격은 분기가 합쳐지는 지점에서도 유지**됩니다. 두 기능 모두 Dart `3.15.0-235.1.beta`에 들어 있고, 이 버전은 **Flutter 3.52.0-0.1.pre**에 포함되어 있습니다. Flutter 공식 releases JSON에 따르면 이 베타 빌드의 날짜는 2026년 12월 12일(01:12 UTC)입니다.

이 글에서는 무엇이 바뀌었는지, flow analysis 내부에서 어떻게 동작하는지, 그리고 직접 확인한 엣지 케이스를 다룹니다. 지금 컴파일되는 코드를 깨뜨릴 수 있는 패턴 승격 변경도 함께 살펴봅니다. 아래 코드는 전부 Linux x64에서 베타 SDK로 실행했고(비교 한 건은 Dart 3.14.3 stable 사용), 에러 메시지는 모두 그 실행 결과를 그대로 옮긴 것입니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter (beta) | 3.52.0-0.1.pre, 프레임워크 리비전 `4c07475758` |
| Dart (번들) | 3.15.0 (build 3.15.0-235.1.beta) |
| Flutter (stable, 비교용) | 3.50.3, Dart 3.14.3 번들 |
| `material_ui` | 1.13.0 (`flutter create`가 적어 준 `^1.1.0`에서 resolve됨) |

모두 베타 기능입니다. Dart 3.15는 아직 stable 릴리스가 없고, 그 전에 세부 사항이 바뀔 수 있습니다.

## 켜는 방법

두 기능 모두 이전 언어 변경과 마찬가지로 패키지의 언어 버전에 따라 결정됩니다. changelog는 SDK 제약의 하한을 3.15 이상으로 올리라고 안내합니다. 새 프로젝트라면 따로 할 일이 없었습니다. 베타 채널의 `flutter create`가 이미 이렇게 적어 줬습니다.

```yaml
environment:
  sdk: ^3.15.0-235.1.beta
```

prerelease 접미사에 주의하세요. changelog에 나온 `sdk: '^3.15.0'`은 3.15가 stable이 된 뒤에는 맞는 제약이지만, 베타에서는 resolve되지 않습니다. `dart pub get`이 "The current Dart SDK version is 3.15.0-235.1.beta. Because promo requires SDK version ^3.15.0, version solving failed."라며 멈춥니다. `^3.15.0-0`처럼 하한에 prerelease를 붙이면 동작합니다. 순수 Dart 테스트 패키지에서는 이 방법을 썼습니다.

`sdk: ^3.14.0`인 기존 프로젝트는 3.15 베타 SDK로 분석하더라도 예전 동작을 그대로 유지합니다. 같은 프로젝트를 복사해 제약만 낮춰서 확인했습니다(아래에서 자세히 다룹니다). stable에서 stable로 올릴 때는 Dart 3.14의 `dart migrate` 명령이 제약을 대신 올려 줄 수 있고, 이전 글에서 다룬 적이 있습니다. 이번 베타에 대해서는 시도해 보지 않았습니다.

SDK의 `tools/experimental_features.yaml`에는 이 기능들이 각자의 플래그로 올라 있고, 모두 `enabledIn: '3.15.0'`입니다.
- `this-promotion`
- `promotion-chain-intersection-join`
- `single-combinators`

## 1부: `this` 승격

### 규칙

`this`는 다시 대입할 수 없습니다. 그래서 `this`에 대한 타입 검사는 `final` 지역 변수처럼 스코프 끝까지 참으로 유지됩니다. changelog는 이제 `this`가 "지역 변수와 똑같이" 승격된다고 설명합니다. 3.15에서 직접 테스트해 보니 `this`에 대한 `is`, `is!`, `== null` 검사와 `switch` 패턴이 모두 승격을 일으켰습니다. 승격은 **암묵적** `this`에도 적용됩니다. `if (this is Circle)` 뒤에서 그냥 `radius`라고 쓰면 `this.radius`로 해석됩니다.

많은 Flutter 앱에 있을 법한 sealed 상태 클래스를 예로 들어 보겠습니다. 렌더링 로직을 일부러 기반 클래스에 두어서 승격에 의존하게 만들었습니다.

```dart
import 'package:material_ui/material_ui.dart';

sealed class FeedState {
  const FeedState();

  Widget toWidget() => switch (this) {
        FeedLoading() => const CircularProgressIndicator(),
        FeedError() => Text('Error: $message'),
        FeedLoaded() when posts.isEmpty => const Text('No posts yet'),
        FeedLoaded() => ListView(
            children: [for (final p in posts) ListTile(title: Text(p))],
          ),
      };

  bool get canRetry {
    if (this is! FeedError) return false;
    return attempts < 3;
  }
}

class FeedLoading extends FeedState {
  const FeedLoading();
}

class FeedError extends FeedState {
  const FeedError(this.message, {this.attempts = 1});
  final String message;
  final int attempts;
}

class FeedLoaded extends FeedState {
  const FeedLoaded(this.posts);
  final List<String> posts;
}

extension NameOrPlaceholder on String? {
  String get orPlaceholder {
    if (this == null || isEmpty) return '(no name)';
    return this;
  }
}
```

여기에는 네 종류의 승격이 등장합니다.

- `switch (this)`에서 `FeedError()` 같은 객체 패턴은 해당 case 안에서 `this`를 승격합니다. 그래서 `FeedError(:final message)`처럼 변수를 바인딩하지 않아도 `message`와 `posts`가 해석됩니다.
- 승격은 `when` 가드(`posts.isEmpty`)에서도 유지됩니다.
- `if (this is! FeedError) return false;`는 이른 반환이 다른 경로를 없애 주므로 getter의 나머지 부분을 승격합니다.
- `String?` extension에서는 `||`의 오른쪽과 `return this`가 `this`를 `String`으로 봅니다.

3.15 베타에서 `flutter analyze`는 이슈를 하나도 보고하지 않았습니다. 각 상태를 렌더링하고 `canRetry`와 `orPlaceholder`를 확인하는 작은 위젯 테스트(본문에는 생략)의 출력은 다음과 같습니다.

```text
+2: All tests passed!
```

다음으로 프로젝트를 복사해 제약을 `^3.14.0`으로 낮추고, 같은 베타 SDK로 `flutter analyze`를 다시 실행했습니다.

```text
  error • Undefined name 'message'. Try importing the library that defines 'message', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:8:38 • undefined_unqualified_name_read
  error • Undefined name 'posts'. Try importing the library that defines 'posts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:9:27 • undefined_unqualified_name_read
  error • Undefined name 'posts'. Try importing the library that defines 'posts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:11:40 • undefined_unqualified_name_read
  error • Undefined name 'attempts'. Try importing the library that defines 'attempts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:17:12 • undefined_unqualified_name_read
  error • The property 'isEmpty' can't be unconditionally accessed because the receiver can be 'null'. Try making the access conditional (using '?.') or adding a null check to the target ('!') • lib/feed_state.dart:38:25 • unchecked_use_of_nullable_value
  error • A value of type 'String?' can't be returned from the function 'orPlaceholder' because it has a return type of 'String' • lib/feed_state.dart:39:12 • return_of_invalid_type
6 issues found. (ran in 1.0s)
```

즉 동작을 결정하는 것은 실행하는 SDK가 아니라 언어 버전입니다.

### 직접 확인한 엣지 케이스

changelog에 나오지 않는 경우도 몇 가지 시험해 봤습니다. 모두 베타에서 성립했지만, 테스트로 알아낸 것이니 관찰 결과로 받아들여 주세요.

- **클로저.** `if (this is Circle)` 안에서 만든 클로저도 `radius`를 읽을 수 있습니다. 지역 변수는 나중에 무언가가 값을 쓸 수 있으면 클로저 안에서 승격을 잃습니다. `this`에는 아무것도 쓸 수 없으니 그 규칙이 적용될 일이 없습니다.
- **`await`.** 승격된 블록 안의 `await` 뒤에서도 승격이 유지됩니다.
- **공변 오버라이드.** 기반 클래스에 `Object get value`가 있고 하위 클래스가 이를 `int get value`로 오버라이드했다고 해 봅시다. `this is IntNode` 뒤에서 그냥 `value`의 타입은 `int`이므로 `value.isEven`이 컴파일됩니다.
- **필드와 getter는 별개입니다.** `State` 하위 클래스에서 `if (widget is Fancy) widget.color`는 여전히 에러입니다. `widget`은 getter이고, 이번 변경은 `this`에만 해당하기 때문입니다. public getter는 승격될 수 없고, Dart non-promotion-reasons 페이지의 "Getters can't be promoted" 항목은 그대로 유효합니다.

같은 페이지의 "Can't promote this" 항목은 아직도 `this` 승격이 "not yet supported"라고 적혀 있습니다. 사이트에 Dart 3.14 기준이라고 명시되어 있으니, 3.15가 stable이 되면 이 항목도 바뀔 것으로 보입니다.

### 예전 우회 코드 정리하기

새 lint인 `unnecessary_this_alias`는 예전 규칙을 피하려고만 존재하는 지역 변수를 찾아냅니다. dart.dev의 lint 페이지는 이 규칙을 experimental로 표시하고, Dart 3.14에서 릴리스됐다고 적고 있습니다. 3.14 언어 버전에서는 이 lint가 동작하지 않았습니다. 3.15 프로젝트에서는 동작했고, `dart fix`가 코드를 고쳐 줬습니다. `analysis_options.yaml`에서 lint를 켜고, 글 맨 위의 `self` 코드에 실행해 봤습니다(출력 일부 생략).

```text
$ dart analyze
   info - lib/names.dart:3:11 - Unnecessary 'this' alias. Try removing the variable and using 'this' directly. - unnecessary_this_alias

$ dart fix --apply
lib/names.dart
  unnecessary_this_alias - 1 fix

1 fix made in 1 file.
```

fix는 변수를 지웠을 뿐 아니라 `self.isEmpty`도 암묵적 `isEmpty`로 바꿨습니다. 결과는 위에 나온 3.15 버전의 `orPlaceholder`와 똑같았습니다.

## 2부: 분기가 합쳐지는 지점에서 승격 유지하기

### 예전 규칙과 새 규칙

flow analysis는 변수의 승격을 **promotion chain**으로 기록합니다. 각 타입이 바로 앞 타입의 엄격한 하위 타입(strict subtype)인 타입 목록입니다. `x as num; x as int;`를 실행하면 체인은 `[num, int]`가 됩니다. 예를 들어 `if`/`else` 뒤처럼 두 제어 흐름 경로가 만나면, 분석기는 두 체인을 합쳐야 합니다.

`dart-lang/language` 저장소의 flow analysis 명세는 이 병합을 정확히 정의합니다. 두 체인의 join은 **최대 공통 부분 수열(greatest common subsequence)**, 즉 두 경로에 모두 나타나는 승격을 전부 남기는 것입니다. changelog는 예전 동작을 이렇게 설명합니다. 두 분기가 서로 다른 중간 타입을 거쳐 같은 타입에 도달하면 승격이 *전부* 버려졌습니다.

차이는 체인이 갈라졌다가 다시 만나는 경우에만 드러납니다. 각 분기가 `Uint8List`의 서로 다른 상위 타입을 먼저 검사하는 바이트 버퍼 예제를 보겠습니다.

```dart
import 'dart:typed_data';

int sizeOf(Object payload, bool fromSocket) {
  if (fromSocket) {
    if (payload is! TypedData) throw ArgumentError('not typed data');
    if (payload is! Uint8List) throw ArgumentError('not bytes');
  } else {
    if (payload is! List<int>) throw ArgumentError('not a list');
    if (payload is! Uint8List) throw ArgumentError('not bytes');
  }
  return payload.lengthInBytes;
}
```

두 체인은 `[TypedData, Uint8List]`와 `[List<int>, Uint8List]`입니다. 3.15에서는 join이 `[Uint8List]`가 되어 함수가 컴파일되고 실행됩니다. 3.14 언어 버전에서는 분석기가 이렇게 말합니다.

```text
  error - join.dart:11:18 - The member 'lengthInBytes' isn't defined for the type 'Object'. Try importing the library that defines 'lengthInBytes', correcting the name to the name of an existing member, or defining a method, getter, or field named 'lengthInBytes'. - undefined_instance_member_read
```

3.14에서 더 단순한 모양도 시험해 봤는데, 이미 잘 동작했습니다. 한 분기가 `[num, int]`, 다른 분기가 `[int]`인 경우, 그리고 한 분기가 `[B, D]`, 다른 분기가 `[D]`인 경우입니다. 두 경우 모두 예전 규칙도 마지막 타입을 유지했습니다. 그러니 이 변경은 두 분기가 정말로 다른 경로로 같은 타입에 도달하는 곳에서만 체감됩니다.

### 기존 코드를 깨뜨릴 수 있는 패턴 변경

같은 changelog 항목에는 덜 반가운 변경도 들어 있습니다. logical-and 패턴이나 연속된 `switch` case처럼, 패턴이 scrutinee를 여러 번 승격하는 경우가 있습니다. 이제 각 승격은 연속된 `is` 검사처럼 scrutinee의 *현재* 타입을 기준으로 이뤄집니다. 작은 테스트를 작성해 봤습니다.

```dart
abstract interface class Clickable {
  void click();
}

abstract interface class Labeled {
  String get label;
}

class Button implements Clickable, Labeled {
  @override
  void click() => print('click');
  @override
  String get label => 'OK';
}

void handle(Object? v) {
  if (v case Labeled() && Clickable()) {
    print(v.label);
    v.click();
  }
}
```

언어 버전마다 다른 에러가 나왔습니다(메시지 일부 생략).

```text
3.14:  error - pat.dart:18:13 - The member 'label' isn't defined for the type 'Clickable'. ...
3.15:  error - pat.dart:19:7 - The member 'click' isn't defined for the type 'Labeled'. ...
```

3.14에서는 `v`가 *마지막*으로 검사한 타입인 `Clickable`이 됐습니다. 3.15에서는 `Clickable`이 `Labeled`의 하위 타입이 아니므로 두 번째 검사가 승격을 일으키지 않고, `v`는 `Labeled`로 남습니다. 이는 `v is Labeled && v is Clickable`이 늘 해 오던 동작과 같습니다. 어느 버전도 "둘 다"를 주지는 않습니다. 예전의 "마지막 타입이 이긴다" 동작에 기대던 코드는 제약을 올리는 순간 실패합니다. 어느 규칙에도 의존하지 않는 해결책은 두 가지입니다.
- 구체 타입으로 매칭하기 (`case Button()`)
- 각 관점을 별도 이름으로 바인딩하기 (`case Labeled l && Clickable c`)

## 알아 둘 만한 작은 언어 변경

**directive 하나에 combinator 하나.** `import 'dart:math' show max, min hide min;`은 예전에는 `multiple_combinators` *경고*였습니다. 3.15 언어 버전에서는 에러입니다: "At most one 'show' or 'hide' combinator can be used on an import or export directive."

**type alias를 통한 static 접근.** `typedef Pair = (int, int);`가 있다고 해 봅시다. 베타에서는 `Pair.hashCode`가 "The type alias 'Pair' doesn't have a static member named 'hashCode'" 에러가 됩니다. changelog는 이 변경이 모든 언어 버전에 적용된다고 하고, 제 테스트도 그랬습니다. 프로젝트의 3.14 사본도 베타 SDK에서 똑같이 실패했고, Dart 3.14.3은 이 코드를 받아들였습니다. 해결책은 `(Pair).hashCode`입니다.

## 트레이드오프와 도입 시점

- **베타입니다.** 브랜치나 사이드 프로젝트에서 써 보세요. `^3.15.0`을 요구하는 pub.dev 패키지는 Dart 3.15가 나올 때까지 stable 사용자를 막아 버립니다.
- **암묵적 `this`는 조용한 만큼 잘 안 보입니다.** 기반 클래스의 `Text('Error: $message')`는 메서드 앞부분의 승격에 의존합니다. 명시적인 코드를 선호하는 팀이라면 `switch (this) { FeedError(:final message) => ... }`를 계속 써도 됩니다. 여전히 동작하고 바인딩이 눈에 보입니다.
- **렉시컬 스코프가 여전히 우선합니다.** 한정자 없는 이름은 `this.name`보다 같은 이름의 지역 선언이나 최상위 선언을 먼저 가리킵니다. 승격은 이 탐색 순서를 바꾸지 않습니다.
- **올릴 때 새 에러 몇 개는 각오하세요.** 패턴 변경과 combinator 규칙 모두 지금 컴파일되는 코드를 에러로 바꿀 수 있습니다. 제약 상향은 별도 커밋으로 하고, 다른 변경을 섞기 전에 `dart analyze`를 돌리세요.

## 정리

1. 3.15 언어 버전에서는 `this`에 대한 `is`, `is!`, null 검사, 패턴이 `this`를 승격하고, 암묵적 멤버 접근에도 적용됩니다. `final self = this;` 줄은 `unnecessary_this_alias` lint와 `dart fix`로 지우세요.
2. 이제 flow analysis는 promotion chain을 최대 공통 부분 수열로 병합합니다. 서로 다른 상위 타입을 거쳐 같은 타입에 도달한 분기는 합쳐진 뒤에도 그 타입을 유지합니다.
3. logical-and 패턴은 이제 연속된 `is` 검사처럼 승격합니다. 마지막 패턴의 타입에 기대고 있었다면 구체 타입으로 매칭하거나 이름을 바인딩하세요.
4. 동작을 결정하는 것은 언어 버전입니다. 베타 SDK만 설치해서는 아무것도 바뀌지 않습니다. 새 베타 프로젝트는 이미 `^3.15.0-235.1.beta`를 받습니다.

## References

- Dart SDK CHANGELOG, 3.15.0 section (unreleased, `main` branch): https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md
- Dart SDK experimental feature flags: https://github.com/dart-lang/sdk/blob/main/tools/experimental_features.yaml
- Flow analysis specification (promotion chains and join): https://github.com/dart-lang/language/blob/main/resources/type-system/flow-analysis.md
- Language issue: type promotion of `this`: https://github.com/dart-lang/language/issues/1397
- Language issue: promotion chain join: https://github.com/dart-lang/language/issues/4757
- Language issue: one combinator per directive: https://github.com/dart-lang/language/issues/2824
- SDK issue: pattern promotion relative to the current type: https://github.com/dart-lang/sdk/issues/64812
- Non-promotion reasons (dart.dev): https://dart.dev/tools/non-promotion-reasons
- `unnecessary_this_alias` lint: https://dart.dev/tools/linter-rules/unnecessary_this_alias
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
