---
title: "Dart 3.15 beta: `this` gets type promotion, and flow analysis keeps more of what you proved"
tags: [flutter, dart, type-promotion, flow-analysis]
---

Every Dart developer has written this workaround at least once:

```dart
extension NameOrPlaceholder on String? {
  String get orPlaceholder {
    final self = this;
    if (self == null || self.isEmpty) return '(no name)';
    return self;
  }
}
```

The `self` variable is there only to keep the compiler happy. Flow analysis would promote a local variable after `self == null`, but it ignored checks on `this`. The same problem shows up in sealed class hierarchies. If a method on the base class checks `this is Circle`, it still can't read `radius` without copying `this` into a local first.

Dart 3.15 removes that limitation. The SDK changelog on `main` (still marked "Unreleased") lists two flow-analysis changes. First, **`this` can be promoted** just like a local variable. Second, **promotions that two branches share now survive where the branches meet**, even if each branch reached the same type through different intermediate types. Both are in Dart `3.15.0-235.1.beta`, which ships with **Flutter 3.52.0-0.1.pre**. Flutter's official releases JSON dates that beta build December 12, 2026 (01:12 UTC).

This post covers what changed, how it works inside flow analysis, and the edge cases I checked. It also covers a related change to pattern promotion that can break code that compiles today. I ran every snippet below on Linux x64 with the beta SDK (and Dart 3.14.3 stable for one comparison), and every error message is copied from those runs.

## Versions used

| Component | Version |
|---|---|
| Flutter (beta) | 3.52.0-0.1.pre, framework revision `4c07475758` |
| Dart (bundled) | 3.15.0 (build 3.15.0-235.1.beta) |
| Flutter (stable, for comparison) | 3.50.3, bundling Dart 3.14.3 |
| `material_ui` | 1.13.0 (resolved from the `^1.1.0` that `flutter create` wrote) |

These are beta features. Dart 3.15 has no stable release yet, and details can change before it does.

## How to turn it on

Both features depend on your package's language version, just like earlier language changes. The changelog says to set the SDK constraint's lower bound to 3.15 or higher. I didn't have to do anything for a new project: on the beta channel, `flutter create` already wrote this:

```yaml
environment:
  sdk: ^3.15.0-235.1.beta
```

Note the prerelease suffix. The changelog's `sdk: '^3.15.0'` is the right constraint once 3.15 is stable, but on the beta it doesn't resolve. `dart pub get` stops with "The current Dart SDK version is 3.15.0-235.1.beta. Because promo requires SDK version ^3.15.0, version solving failed." A prerelease lower bound such as `^3.15.0-0` works. I used that in my plain Dart test package.

An existing project with `sdk: ^3.14.0` keeps the old behavior, even when the 3.15 beta SDK analyzes it. I confirmed this by copying the same project and lowering the constraint (more on that below). For stable-to-stable upgrades, the `dart migrate` command from Dart 3.14 can raise the constraint for you; I covered it in an earlier post. I didn't try it against this beta.

The SDK's `tools/experimental_features.yaml` lists the features under their own flags, all `enabledIn: '3.15.0'`:
- `this-promotion`
- `promotion-chain-intersection-join`
- `single-combinators`

## Part 1: promoting `this`

### The rule

`this` can't be reassigned. A type test on `this` therefore stays true for the rest of the scope, as it would for a `final` local. The changelog says `this` is now promoted "just like a local variable". In my tests on 3.15, `is`, `is!`, `== null` checks and `switch` patterns on `this` all promoted it. The promotion also covers **implicit** `this`. After `if (this is Circle)`, a bare `radius` resolves to `this.radius`.

Here is a sealed state class of the kind many Flutter apps have. I put the rendering logic on the base class, so it relies on the promotion:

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

Four kinds of promotion appear here:

- `switch (this)` with an object pattern such as `FeedError()` promotes `this` inside that case. So `message` and `posts` resolve without binding a variable such as `FeedError(:final message)`.
- The promotion holds in the `when` guard, too (`posts.isEmpty`).
- `if (this is! FeedError) return false;` promotes the rest of the getter, because the early return removes the other path.
- In the extension on `String?`, the right side of `||` sees `this` as `String`, and so does `return this`.

On the 3.15 beta, `flutter analyze` reported no issues. A small widget test (not shown) rendered each state and checked `canRetry` and `orPlaceholder`. Its output:

```text
+2: All tests passed!
```

Next, I copied the project, lowered the constraint to `^3.14.0`, and ran `flutter analyze` again with the same beta SDK:

```text
  error • Undefined name 'message'. Try importing the library that defines 'message', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:8:38 • undefined_unqualified_name_read
  error • Undefined name 'posts'. Try importing the library that defines 'posts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:9:27 • undefined_unqualified_name_read
  error • Undefined name 'posts'. Try importing the library that defines 'posts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:11:40 • undefined_unqualified_name_read
  error • Undefined name 'attempts'. Try importing the library that defines 'attempts', correcting the name to one that is defined, or defining the name • lib/feed_state.dart:17:12 • undefined_unqualified_name_read
  error • The property 'isEmpty' can't be unconditionally accessed because the receiver can be 'null'. Try making the access conditional (using '?.') or adding a null check to the target ('!') • lib/feed_state.dart:38:25 • unchecked_use_of_nullable_value
  error • A value of type 'String?' can't be returned from the function 'orPlaceholder' because it has a return type of 'String' • lib/feed_state.dart:39:12 • return_of_invalid_type
6 issues found. (ran in 1.0s)
```

So the language version decides the behavior, not the SDK you run.

### Edge cases I checked

I tried a few cases the changelog doesn't mention. All of these held on the beta, but I found them by testing, so treat them as observations:

- **Closures.** After `if (this is Circle)`, a closure created inside the `if` can read `radius`. A local variable loses its promotion in a closure if something might write to it later. Nothing can write to `this`, so that rule never applies.
- **`await`.** The promotion survives an `await` inside the promoted block.
- **Covariant overrides.** Say the base class has `Object get value` and the subclass overrides it with `int get value`. After `this is IntNode`, the bare `value` has type `int`, so `value.isEven` compiles.
- **Fields and getters are a different story.** In a `State` subclass, `if (widget is Fancy) widget.color` is still an error, because `widget` is a getter and this change is only about `this`. A public getter can't be promoted, and the "Getters can't be promoted" section of Dart's non-promotion-reasons page still applies.

The "Can't promote this" section of that page still says promotion of `this` is "not yet supported". The site notes that it describes Dart 3.14, so expect that section to change once 3.15 is stable.

### Cleaning up old workarounds

A new lint, `unnecessary_this_alias`, flags locals that exist only to work around the old rule. Its page on dart.dev marks it as experimental and says it was released in Dart 3.14. On a 3.14 language version it didn't fire for me. On a 3.15 project it did, and `dart fix` rewrote the code. I enabled it in `analysis_options.yaml` and ran it on the `self` snippet from the top of this post (output abridged):

```text
$ dart analyze
   info - lib/names.dart:3:11 - Unnecessary 'this' alias. Try removing the variable and using 'this' directly. - unnecessary_this_alias

$ dart fix --apply
lib/names.dart
  unnecessary_this_alias - 1 fix

1 fix made in 1 file.
```

The fix removed the variable and also rewrote `self.isEmpty` to the implicit `isEmpty`. The result matched the 3.15 version of `orPlaceholder` above.

## Part 2: keeping promotions where branches join

### The old rule and the new one

Flow analysis records a variable's promotions as a **promotion chain**, a list of types where each type is a strict subtype of the one before it. Take `x as num; x as int;`. That leaves the chain `[num, int]`. When two control-flow paths meet, for example after an `if`/`else`, the analyzer has to merge two chains.

The flow-analysis spec in the `dart-lang/language` repo defines the merge precisely. The join of two chains is their **greatest common subsequence**: it keeps every promotion that appears on both paths. The changelog describes the old behavior: if the two branches reached the same type through different intermediate types, *all* promotions were discarded.

The difference only shows up when the chains diverge before they converge. Here is a byte-buffer example where each branch checks a different supertype of `Uint8List` first:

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

The chains are `[TypedData, Uint8List]` and `[List<int>, Uint8List]`. On 3.15 their join is `[Uint8List]`, and the function compiles and runs. On a 3.14 language version, the analyzer says:

```text
  error - join.dart:11:18 - The member 'lengthInBytes' isn't defined for the type 'Object'. Try importing the library that defines 'lengthInBytes', correcting the name to the name of an existing member, or defining a method, getter, or field named 'lengthInBytes'. - undefined_instance_member_read
```

I also tried simpler shapes on 3.14, and they already worked. One branch had `[num, int]` and the other `[int]`. In another test, one branch had `[B, D]` and the other `[D]`. In both, the old rule kept the final type. So you only notice this change where two branches take genuinely different routes to the same type.

### A pattern change that can break existing code

The same changelog entry includes a less welcome change. Sometimes a pattern promotes its scrutinee more than once, as in a logical-and pattern or in successive `switch` cases. Each promotion is now relative to the scrutinee's *current* type, the way a series of `is` checks works. I wrote a small test:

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

Each language version gave a different error (messages trimmed):

```text
3.14:  error - pat.dart:18:13 - The member 'label' isn't defined for the type 'Clickable'. ...
3.15:  error - pat.dart:19:7 - The member 'click' isn't defined for the type 'Labeled'. ...
```

On 3.14, `v` ended up as the *last* type tested, `Clickable`. On 3.15, `Clickable` isn't a subtype of `Labeled`, so the second test doesn't promote, and `v` stays `Labeled`. That matches what `v is Labeled && v is Clickable` has always done. Neither version gives you "both". Code that relied on the old last-type-wins behavior will fail when you raise the constraint. Here are two fixes that don't depend on either rule:
- match the concrete type (`case Button()`)
- bind each view to its own name (`case Labeled l && Clickable c`)

## Smaller language changes worth knowing

**One combinator per directive.** `import 'dart:math' show max, min hide min;` used to produce a `multiple_combinators` *warning*. On a 3.15 language version it's an error: "At most one 'show' or 'hide' combinator can be used on an import or export directive."

**Static access through type aliases.** Take `typedef Pair = (int, int);`. On the beta, `Pair.hashCode` is now the error "The type alias 'Pair' doesn't have a static member named 'hashCode'". The changelog says this applies to all language versions, and my test agreed: the 3.14 copy of the project failed the same way on the beta SDK, while Dart 3.14.3 accepted it. The fix is `(Pair).hashCode`.

## Trade-offs and when to adopt

- **It's beta.** Use it on a branch or in a side project. A package on pub.dev that requires `^3.15.0` locks out stable users until Dart 3.15 ships.
- **Implicit `this` is quieter, but also less visible.** `Text('Error: $message')` in a base class depends on a promotion earlier in the method. Teams that like explicit code can keep writing `switch (this) { FeedError(:final message) => ... }`. That still works and makes the binding visible.
- **Lexical scope still wins.** An unqualified name refers to a local or top-level declaration with that name before `this.name`. Promotion doesn't change that lookup order.
- **Expect a few new errors when you bump.** The pattern change and the combinator rule can both turn code that compiles today into errors. Raise the constraint in its own commit and run `dart analyze` before mixing in other changes.

## Takeaways

1. On a 3.15 language version, `is`, `is!`, null checks and patterns on `this` promote it, including implicit member access. Delete your `final self = this;` lines with the `unnecessary_this_alias` lint and `dart fix`.
2. Flow analysis now merges promotion chains by greatest common subsequence. Branches that reach the same type through different supertypes keep it after the join.
3. Logical-and patterns now promote the way chained `is` checks do. If you relied on the last pattern's type, match a concrete type or bind names instead.
4. The language version decides the behavior. A beta SDK alone changes nothing. New beta projects already get `^3.15.0-235.1.beta`.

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
