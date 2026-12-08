---
title: "Primary constructor 실전: Dart 3.13+로 Flutter 위젯·모델·enum 짧게 쓰기"
tags: [flutter, dart, primary-constructors, language-features]
english_post: /blog/dart-primary-constructors-flutter-widgets-models/
---

Flutter 코드베이스에는 값 몇 개를 들고 있는 게 전부인 작은 클래스가 수백 개 있다. 파라미터 두어 개짜리 위젯, 불변 모델, `switch`로 분기할 상태 클래스, enhanced enum 같은 것들이다. 그리고 이런 클래스마다 필드 이름을 여러 번 쓴다. 필드 선언에 한 번, 생성자에 한 번, 때로는 initializer list에 또 한 번.

2026년 8월 12일에 나온 Dart 3.13에서, Dart 3.12의 실험적 프리뷰를 거쳐 **primary constructor**가 stable이 됐다. 클래스 헤더에서 생성자와 필드를 *한 번에* 선언하는 문법이다. Flutter 3.47 이상을 쓰고 있다면 이미 쓸 수 있다. Flutter 3.47.0이 Dart 3.13.0과 함께 나왔고, 현재 stable인 Flutter 3.50.2에는 Dart 3.14.2가 들어 있다.

이 글에서는 문법이 무슨 뜻인지, 실제 Flutter 앱에 있는 종류의 클래스에 어떻게 적용되는지, 그리고 어디서는 예전 방식을 유지하는 게 나은지 실용적인 관점에서 정리한다.

## 배경: Dart가 이걸 왜 넣었나

Dart 언어 저장소에서 오랫동안 열린 이슈 1위는 Kotlin 스타일 data class 요청이었다. Dart 팀의 Bob Nystrom은 Dart 블로그의 설계 회고 글에서, 그 스레드의 사람들 대부분이 원한 건 자동 equality가 아니라 *상태를 선언하는 보일러플레이트를 줄이는 것*이었다고 말한다. Kotlin data class의 그 부분은 사실 더 기본적인 기능인 primary constructor에서 나온다. Scala, C#, Java(record)에도 형태는 달라도 비슷한 기능이 있다.

Dart 3.13 이전에 필드 두 개짜리 클래스를 가장 짧게 쓰는 방법은 initializing formal이었다.

```dart
class Point {
  final int x;
  final int y;

  Point(this.x, this.y);
}
```

그래도 클래스 이름을 두 번, 필드 이름을 각각 두 번 써야 한다. primary constructor를 쓰면 이렇게 된다.

```dart
class Point(final int x, final int y);
```

끝의 `;`는 빈 `{}` 본문을 대신한다. 이것도 Dart 3.13에서 새로 생긴 규칙이고, 클래스·mixin class·extension·extension type 모두에 쓸 수 있다.

primary constructor는 순수한 문법 설탕이다. 공식 문서도 선언을 쓰는 방식만 바뀔 뿐 런타임 동작은 바뀌지 않는다고 분명히 말한다. 그러니 동작 변화 걱정 없이 파일 단위로 조금씩 도입해도 된다.

## 동작 방식

### 선언 파라미터와 일반 파라미터

헤더에서 `final`이나 `var`를 붙인 파라미터는 **선언 파라미터(declaring parameter)**다. 같은 이름의 필드를 만들고 그 값으로 초기화한다. modifier가 없는 파라미터는 평범한 생성자 파라미터이고 필드를 만들지 않는다.

```dart
// Declares the fields x and y.
class Point(var int x, var int y);

// Doesn't declare a field.
class User(String name);
```

그래서 Dart 3.13은 파라미터의 `final`과 `var`를 이 용도로 예약했다. 패키지 언어 버전이 3.13 이상이면 `void f(final int x)` 같은 코드는 컴파일 에러(`extraneous_modifier`)다. 팀 규칙으로 파라미터마다 `final`을 붙여 왔다면, 이를 자동으로 제거해 주는 [`dart migrate`에 관한 지난 글](/blog/dart-migrate-sdk-language-version-upgrades/)을 참고하자.

나머지 파라미터 문법은 그대로다. named 파라미터, `required`, 기본값, `super.` 파라미터, `this.` initializing formal 모두 쓸 수 있다.

### 두 가지 스코프

헤더 파라미터는 클래스 안에서 두 가지 방식으로 보인다.

- **late가 아닌 필드 initializer**와 primary constructor의 **initializer list**에서는 `x` 같은 이름이 *파라미터*를 가리킨다. 덕분에 파라미터로 필드를 바로 계산할 수 있다.
- primary constructor의 **본문 블록**에서는 선언 파라미터의 이름이 *필드*를 가리키고, 일반 파라미터의 이름은 여전히 파라미터를 가리킨다.

```dart
class DeltaPoint(final int x, int delta) {
  // 'x' and 'delta' are the constructor parameters here.
  final int y = x + delta;
}
```

initializer 스코프에서 파라미터는 읽기 전용이다. 필드 initializer나 initializer list에서 `x = 5`나 `x++`를 쓰면 컴파일 에러다.

### `this` 블록: initializer list와 본문

검증이나 부수 효과가 필요해져도 클래스 본문 안 생성자로 돌아갈 필요가 없다. 클래스 안에 `this` 블록을 추가하면 된다.

```dart
class Point(var int x, var int y) {
  this : assert(x >= 0 && y >= 0) {
    print('Point initialized at ($x, $y)');
  }
}
```

이 블록에는 `this :` 뒤의 initializer list, `{ ... }` 본문, 또는 둘 다 올 수 있다. initializer list만 쓸 때는 세미콜론으로 끝낸다(`this : assert(x >= 0);`). 본문에는 `async`, `async*`, `sync*`를 쓸 수 없고 `=>`도 안 되며, 클래스 하나에 이런 블록은 하나만 둘 수 있다.

### const, named, private primary constructor

- `const`는 **클래스 이름 앞에** 쓴다: `class const ConstPoint(final int x, final int y);`. const primary constructor는 initializer list는 가질 수 있지만 **본문 블록은 가질 수 없고**, 모든 필드가 `final`이어야 하며 potentially constant한 식으로 초기화돼야 한다.
- 이름은 점 뒤에 붙인다: `class Point.custom(var int x, var int y);`. private 생성자라면 `class Point._(...)`.
- primary constructor가 있는 클래스는 본문에 *redirecting이 아닌 generative* 생성자를 따로 둘 수 없다. factory 생성자와 redirecting 생성자는 괜찮다.

Dart 3.13은 본문 안 생성자를 위한 짧은 문법도 함께 추가했다. 클래스 이름 대신 `new`를, `factory ClassName.name` 대신 `factory name`을 쓴다. 아래에서 보듯 primary constructor와 잘 어울린다.

## 코드 예제

모든 예제는 `pubspec.yaml`의 `environment: sdk:`가 `^3.13.0` 이상인 패키지를 전제로 한다(예: Dart 3.14가 들어 있는 Flutter 3.50 프로젝트).

### 1. JSON을 다루는 불변 모델

```dart
class const Todo({
  required final String id,
  required final String title,
  final bool done = false,
}) {
  factory fromJson(Map<String, Object?> json) => Todo(
    id: json['id'] as String,
    title: json['title'] as String,
    done: json['done'] as bool? ?? false,
  );

  Todo copyWith({bool? done}) =>
      Todo(id: id, title: title, done: done ?? this.done);

  Map<String, Object?> toJson() => {'id': id, 'title': title, 'done': done};
}
```

헤더가 `final` 필드 세 개와, 기본값을 포함한 named 파라미터를 받는 `const` 생성자를 선언한다. 본문에는 동작만 남는다. `factory fromJson`은 `factory Todo.fromJson`의 짧은 형태이고, 호출하는 쪽은 여전히 `Todo.fromJson(map)`이라고 쓴다. 메서드 안에서 `id`, `title`은 그냥 필드 참조다.

*얻지 못하는 것*도 짚고 가자. `==`, `hashCode`, `toString`은 생기지 않는다. primary constructor는 data class가 아니다. 값 동등성이 필요하면 여전히 직접 구현하거나 `equatable` 같은 패키지나 코드 생성기를 써야 한다.

### 2. `this` 블록에서 검증하기

```dart
class Temperature(final double celsius) {
  this : assert(celsius >= -273.15);

  double get fahrenheit => celsius * 9 / 5 + 32;
}
```

assert는 primary constructor의 initializer list에 들어가므로, 헤더는 클래스 상태를 한 줄로 요약한 모습 그대로 유지된다.

### 3. StatelessWidget

위젯은 primary constructor와 궁합이 좋다. 필드는 `final`이고, 생성자는 대개 `const`이며, `key`는 super 파라미터로 상위 클래스에 넘긴다.

```dart
import 'package:flutter/material.dart';

class const TodoTile({
  super.key,
  required final Todo todo,
  final VoidCallback? onToggle,
}) extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(todo.title),
      trailing: Checkbox(
        value: todo.done,
        onChanged: onToggle == null ? null : (_) => onToggle!(),
      ),
    );
  }
}
```

익숙한 형태와 비교해 보자. `final Todo todo;`, `final VoidCallback? onToggle;`, 그리고 `const TodoTile({super.key, required this.todo, this.onToggle});`. 파라미터 목록은 똑같고, 필드 선언과 반복되던 클래스 이름이 사라졌다. `extends` 절은 파라미터 목록 **뒤에** 온다. 문서의 `class Employee(super.name, super.age, final String role) extends Person;` 예제와 같은 순서다.

위젯 필드에는 `var`가 아니라 `final`을 쓰자. `Widget`에는 `@immutable`이 붙어 있어서, final이 아닌 필드를 가진 하위 클래스는 analyzer가 `must_be_immutable`로 경고한다. 어차피 `const` primary constructor는 `final` 필드를 요구한다.

### 4. StatefulWidget

바뀌는 건 위젯 클래스뿐이다. `State` 클래스는 평소 모양 그대로 두고, 설정값은 `widget`을 통해 읽는다.

```dart
class const Counter({super.key, final int start = 0})
    extends StatefulWidget {
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  late int _count = widget.start;

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => setState(() => _count++),
      child: Text('$_count'),
    );
  }
}
```

### 5. sealed UI 상태

로딩/성공/에러 상태를 표현하는 작은 sealed 계층은 Flutter 앱에서 아주 흔하다. 이것도 훨씬 짧아진다.

```dart
sealed class const LoadState();

class const Loading() extends LoadState;

class const Loaded(final List<Todo> items) extends LoadState;

class const Failed(final String message) extends LoadState;

Widget buildBody(LoadState state) => switch (state) {
  Loading() => const Center(child: CircularProgressIndicator()),
  Loaded(:final items) => ListView(
    children: [for (final t in items) TodoTile(todo: t)],
  ),
  Failed(:final message) => Center(child: Text(message)),
};
```

`sealed` 덕분에 `switch`의 exhaustiveness 검사는 그대로 동작하고, `Loaded(:final items)` 같은 object pattern도 선언된 필드를 예전처럼 읽는다. Flutter 공식 문서 사이트도 이런 모양을 쓴다. `site_shared` 패키지에 `sealed class const IdeTreeNode({...})`와 `class const IdeFileNode({required super.id, ...}) extends IdeTreeNode;` 같은 하위 클래스가 선언돼 있다.

### 6. Enhanced enum

```dart
enum Priority(final String label, final int weight) {
  low('Low', 1),
  medium('Medium', 2),
  high('High', 3),
}
```

enum의 primary constructor는 암묵적으로 const이므로 `const`를 쓰지 않는다. 쓰면 `unnecessary_const_in_enum_constructor` lint가 잡아낸다.

## 도입을 돕는 도구

Dart 3.13은 스타일을 통일하고 싶은 팀을 위해 자동 수정(fix)이 있는 lint를 추가했다.

| Lint | 권장하는 것 |
|---|---|
| `use_declaring_parameters` | 가능한 곳에서는 선언 파라미터 사용 |
| `empty_container_bodies` | 빈 클래스류 본문에 `{}` 대신 `;` |
| `unnecessary_primary_constructor_body` | 비어 있는 `this;` 블록 제거 |
| `unnecessary_type_name_in_constructor` | 클래스 이름 반복 대신 `new()` / `new name()` |
| `initialize_in_field_declaration` | primary constructor의 초기화를 필드 선언으로 이동 |
| `unnecessary_const_in_enum_constructor` | enum 생성자의 불필요한 `const` 제거 |

이 lint들은 미리 정의된 lint 세트에 들어 있지 않으므로 `analysis_options.yaml`에서 직접 켜야 한다. IDE에는 **Convert to primary constructor**, **Convert to in-body constructor**, **Convert to declaring parameter**, **Move initialization to the field declaration** 리팩터링도 있다. 양방향 변환이 되니 새 문법을 시험해 보는 비용이 낮다.

## 트레이드오프와 한계

- **헤더가 복잡해진다.** 클래스 헤더에는 이미 타입 파라미터, `extends`, `with`, `implements`가 들어갈 수 있다. 여기에 문서 주석이 달린 파라미터 열 개가 더해지면 읽기 어려워진다. Dart 팀도 본문 안 생성자가 구식이 된 게 아니라고 분명히 말한다. Flutter 웹사이트 저장소의 Dart 작성 가이드라인은 "타입이 주로 필드를 선언하고 파라미터로 초기화하는 경우" primary constructor를 고려하고, 검증·초기화·API 문서를 이해하기 쉽게 만든다면 전통적인 본문을 유지하라고 권한다.
- **const면 본문이 없다.** `class const` primary constructor는 initializer list만 가질 수 있고, 계산된 필드는 potentially constant여야 한다. const 위젯이라면 보통 파생 필드를 두지 말고 `build`에서 계산하는 게 낫다.
- **`late`나 `external` 선언 파라미터는 안 된다.** 그런 필드는 평소처럼 본문에 선언한다.
- **이름 충돌.** 선언 파라미터는 본문의 메서드나 다른 필드와 이름이 같을 수 없고, 필드를 선언부와 primary constructor 양쪽에서 동시에 초기화할 수도 없다.
- **언어 버전.** 이 문법을 쓰는 모든 라이브러리는 언어 버전 3.13 이상이어야 한다. 이를 위해 최소 SDK를 올리는 패키지 작성자는 예전 SDK 지원을 포기하게 된다. 앱이라면 대개 문제없지만, pub.dev에 배포하는 패키지라면 진지하게 따져 볼 결정이다.
- **`factory` 엣지 케이스.** 짧은 생성자 문법 때문에, 반환 타입 없이 `factory`라는 이름을 가진 메서드(`factory() {}`)는 factory 생성자로 파싱된다. 그런 메서드에는 반환 타입을 명시하자.

## 정리

- primary constructor는 Dart 3.13(Flutter 3.47+)부터 stable이며, 런타임 변화가 없는 순수 문법이다.
- 헤더 파라미터에 `final`/`var`를 붙이면 필드가 선언되고, modifier가 없으면 선언되지 않는다.
- const 생성자는 `class const Name(...)`, `extends`는 파라미터 목록 뒤, 위젯에서는 `super.key`를 쓴다.
- 검증과 부수 효과는 `this` 블록에 넣는다. 클래스가 커져도 예전 문법으로 돌아갈 필요가 없다.
- data class가 아니다. equality, `hashCode`, `copyWith`는 여전히 직접 챙겨야 한다.
- 기존 코드베이스를 바꾸고 싶다면 `use_declaring_parameters` 등의 lint를 켜거나 IDE 리팩터링을 활용하자.

*참고: 언어 수준의 예제는 공식 문서를 따랐다. Flutter 위젯 예제는 문서화된 규칙(super 파라미터, 헤더 뒤의 `extends`, const primary constructor)을 조합한 것이며, 이 글을 위해 직접 컴파일해 보지는 않았다.*

## 참고 자료

- Primary constructors (language documentation): https://dart.dev/language/primary-constructors
- Concise constructor syntax: https://dart.dev/language/constructors#concise-constructor-syntax
- Announcing Dart 3.13 (Aug 12, 2026): https://dart.dev/blog/announcing-dart-3-13
- Bringing Primary Constructors to Dart (Bob Nystrom, Aug 20, 2026): https://dart.dev/blog/bringing-primary-constructors-to-dart
- Announcing Dart 3.12 (experimental preview): https://dart.dev/blog/announcing-dart-3-12
- Linter rules (`use_declaring_parameters`, `empty_container_bodies`, ...): https://dart.dev/tools/linter-rules
- `must_be_immutable` diagnostic: https://dart.dev/tools/diagnostics/must_be_immutable
- Flutter website source, Dart style guidance and `site_shared` models using primary constructors: https://github.com/flutter/website
- Flutter release archive data (Flutter ↔ Dart versions): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
