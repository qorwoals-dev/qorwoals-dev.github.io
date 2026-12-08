---
title: "Primary constructors in practice: shorter Flutter widgets, models and enums in Dart 3.13+"
tags: [flutter, dart, primary-constructors, language-features]
---

A typical Flutter codebase has hundreds of small classes whose only job is to hold a few values: widgets with a couple of parameters, immutable models, state classes for a `switch`, enhanced enums. In each of them you write every field name several times: once in the field declaration, once in the constructor, and often again in an initializer list.

Dart 3.13 (released August 12, 2026) made **primary constructors** stable, after an experimental preview in Dart 3.12. They let you declare the constructor *and* its fields in the class header. If you are on Flutter 3.47 or later you already have the feature: Flutter 3.47.0 shipped with Dart 3.13.0, and the current stable Flutter 3.50.2 ships with Dart 3.14.2.

This post is a practical tour: what the syntax means, how it applies to the kinds of classes a Flutter app actually contains, and where you should keep the old style.

## Background: why Dart added this

For years, the #1 open issue on the Dart language repository was a request for Kotlin-style data classes. In his design write-up on the Dart blog, Bob Nystrom of the Dart team notes that most people in that thread wanted *less boilerplate for declaring state*, not automatic equality. That part of Kotlin data classes comes from a more basic feature, the primary constructor, which Scala, C# and Java (records) also have in some form.

Before Dart 3.13, the shortest way to write a two-field class used initializing formals:

```dart
class Point {
  final int x;
  final int y;

  Point(this.x, this.y);
}
```

You still write the class name twice and each field name twice. With a primary constructor:

```dart
class Point(final int x, final int y);
```

The `;` at the end replaces an empty `{}` body. That is also new in Dart 3.13 and works for any class, mixin class, extension or extension type.

Primary constructors are purely syntax. The documentation says it directly: the shorthand changes how you write the declaration but doesn't change runtime behavior. So you can adopt them file by file without worrying about behavior changes.

## How it works

### Declaring and non-declaring parameters

A parameter marked with `final` or `var` in the header is a **declaring parameter**: it creates a field of the same name and initializes it. A parameter without a modifier is a normal constructor parameter and creates no field.

```dart
// Declares the fields x and y.
class Point(var int x, var int y);

// Doesn't declare a field.
class User(String name);
```

That is why Dart 3.13 also reserved `final` and `var` on parameters for this purpose: writing `void f(final int x)` is a compile-time error (`extraneous_modifier`) once your package's language version is 3.13 or higher. If your team used `final` parameters as a style rule, see the [previous post on `dart migrate`](/blog/dart-migrate-sdk-language-version-upgrades/), which removes them automatically.

Everything else about parameter lists works as before: named parameters, `required`, default values, `super.` parameters, and `this.` initializing formals.

### Two scopes

Header parameters are visible inside the class in two different ways:

- In **non-late field initializers** and the primary constructor's **initializer list**, a name like `x` refers to the *parameter*. This lets you compute fields directly from parameters.
- In the primary constructor's **body block**, a declaring parameter's name refers to the *field*, while a non-declaring parameter's name still refers to the parameter.

```dart
class DeltaPoint(final int x, int delta) {
  // 'x' and 'delta' are the constructor parameters here.
  final int y = x + delta;
}
```

Parameters are read-only in initializer scope: `x = 5` or `x++` in a field initializer or initializer list is a compile-time error.

### The `this` block: initializer list and body

When you need validation or side effects, you don't have to go back to an in-body constructor. Add a `this` block inside the class:

```dart
class Point(var int x, var int y) {
  this : assert(x >= 0 && y >= 0) {
    print('Point initialized at ($x, $y)');
  }
}
```

The block can have an initializer list after `this :`, a `{ ... }` body, or both. An initializer list alone ends with a semicolon: `this : assert(x >= 0);`. The body can't be `async`, `async*` or `sync*` and can't use `=>`, and a class can have only one such block.

### Constant, named and private primary constructors

- `const` goes **before the class name**: `class const ConstPoint(final int x, final int y);`. A const primary constructor may have an initializer list but **no body block**, and every field must be `final` and initialized with a potentially constant expression.
- A name goes after a dot: `class Point.custom(var int x, var int y);`, or `class Point._(...)` for a private constructor.
- A class with a primary constructor can't have other *non-redirecting generative* constructors in its body. Factory constructors and redirecting constructors are fine.

Dart 3.13 also added a shorter syntax for in-body constructors: `new` instead of the class name, and `factory name` instead of `factory ClassName.name`. That pairs well with primary constructors, as you will see below.

## Code examples

All examples assume a package whose `pubspec.yaml` has `environment: sdk: ^3.13.0` or higher (for example any project on Flutter 3.50, which ships Dart 3.14).

### 1. An immutable model with JSON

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

The header declares three `final` fields and a `const` constructor with named parameters, including a default. The body only has behavior. `factory fromJson` is the concise form of `factory Todo.fromJson`, and callers still write `Todo.fromJson(map)`. In methods, `id` and `title` are ordinary field references.

Note what you *don't* get: no `==`, `hashCode` or `toString`. Primary constructors are not data classes. If you need value equality, you still write it yourself or use a package such as `equatable` or a code generator.

### 2. Validation in the `this` block

```dart
class Temperature(final double celsius) {
  this : assert(celsius >= -273.15);

  double get fahrenheit => celsius * 9 / 5 + 32;
}
```

The assert sits in the primary constructor's initializer list, so the header stays a one-line summary of the class's state.

### 3. A StatelessWidget

Widgets are a natural fit: their fields are `final`, the constructor is usually `const`, and `key` is forwarded to the superclass with a super parameter.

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

Compare this with the familiar form: `final Todo todo;`, `final VoidCallback? onToggle;` and `const TodoTile({super.key, required this.todo, this.onToggle});`. The parameter list is the same; the field declarations and the repeated class name are gone. The `extends` clause comes **after** the parameter list, as in the documentation's `class Employee(super.name, super.age, final String role) extends Person;` example.

Use `final`, not `var`, for widget fields. `Widget` is annotated `@immutable`, and the analyzer reports `must_be_immutable` for a subclass with non-final fields. A `const` primary constructor requires `final` fields anyway.

### 4. A StatefulWidget

Only the widget class changes. The `State` class keeps its usual shape and reads configuration through `widget`:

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

### 5. Sealed UI state

Small sealed hierarchies for loading/success/error states are very common in Flutter apps. They get much shorter:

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

The `sealed` modifier still gives you exhaustiveness checking in the `switch`, and object patterns like `Loaded(:final items)` read the declared fields as before. Flutter's own documentation site uses this shape: its `site_shared` package declares `sealed class const IdeTreeNode({...})` with subclasses such as `class const IdeFileNode({required super.id, ...}) extends IdeTreeNode;`.

### 6. Enhanced enums

```dart
enum Priority(final String label, final int weight) {
  low('Low', 1),
  medium('Medium', 2),
  high('High', 3),
}
```

Enum primary constructors are implicitly constant, so you don't write `const`. The `unnecessary_const_in_enum_constructor` lint flags it if you do.

## Tooling that helps you adopt it

Dart 3.13 added lints, each with an automated fix, for teams that want a consistent style:

| Lint | What it encourages |
|---|---|
| `use_declaring_parameters` | Use a declaring parameter wherever it's valid |
| `empty_container_bodies` | `;` instead of `{}` for empty class-like bodies |
| `unnecessary_primary_constructor_body` | Remove an empty `this;` block |
| `unnecessary_type_name_in_constructor` | `new()` / `new name()` instead of repeating the class name |
| `initialize_in_field_declaration` | Move initialization from the primary constructor to the field declaration |
| `unnecessary_const_in_enum_constructor` | Drop the redundant `const` on enum constructors |

None of these is in a predefined lint set, so you have to enable them yourself in `analysis_options.yaml`. The IDE also has refactorings: **Convert to primary constructor**, **Convert to in-body constructor**, **Convert to declaring parameter**, and **Move initialization to the field declaration**. Because the conversion works in both directions, trying the new syntax is cheap.

## Trade-offs and limitations

- **Crowded headers.** A class header can already hold type parameters, `extends`, `with` and `implements`. Add ten documented parameters and the header gets hard to read. The Dart team explicitly says in-body constructors are not obsolete. The Dart-writing guidelines in the Flutter website repository suggest a primary constructor "when a type mainly declares fields and initializes them from parameters", and a traditional body when that makes validation, initialization or API docs easier to understand.
- **Const means no body.** A `class const` primary constructor can only have an initializer list, and computed fields must be potentially constant. For a const widget, that usually means no derived fields; compute them in `build` instead.
- **No `late` or `external` declaring parameters.** Declare those fields in the body as usual.
- **Name collisions.** A declaring parameter can't share a name with a method or another field in the body, and a field can't be initialized both at its declaration and by the primary constructor.
- **Language version.** Every library that uses the syntax needs language version 3.13 or higher. Package authors who raise their minimum SDK to adopt it drop support for older SDKs. For an app that is usually fine; for a published package it is a real decision.
- **The `factory` edge case.** With the concise syntax, a method named `factory` with no return type (`factory() {}`) is parsed as a factory constructor. Give such methods an explicit return type.

## Takeaways

- Primary constructors are stable since Dart 3.13 (Flutter 3.47+) and are pure syntax: no runtime change.
- `final`/`var` on a header parameter declares a field; a parameter without a modifier doesn't.
- Use `class const Name(...)` for const constructors, put `extends` after the parameter list, and use `super.key` for widgets.
- Validation and side effects go into a `this` block, so a growing class doesn't force you back to the old syntax.
- They are not data classes: equality, `hashCode` and `copyWith` are still up to you.
- Enable `use_declaring_parameters` and friends, or use the IDE refactorings, if you want to convert an existing codebase.

*Note: the language-level examples follow the official documentation. The Flutter widget examples combine documented rules (super parameters, `extends` after the header, const primary constructors) but were not compiled for this post.*

## References

- Primary constructors (language documentation): https://dart.dev/language/primary-constructors
- Concise constructor syntax: https://dart.dev/language/constructors#concise-constructor-syntax
- Announcing Dart 3.13 (Aug 12, 2026): https://dart.dev/blog/announcing-dart-3-13
- Bringing Primary Constructors to Dart (Bob Nystrom, Aug 20, 2026): https://dart.dev/blog/bringing-primary-constructors-to-dart
- Announcing Dart 3.12 (experimental preview): https://dart.dev/blog/announcing-dart-3-12
- Linter rules (`use_declaring_parameters`, `empty_container_bodies`, ...): https://dart.dev/tools/linter-rules
- `must_be_immutable` diagnostic: https://dart.dev/tools/diagnostics/must_be_immutable
- Flutter website source, Dart style guidance and `site_shared` models using primary constructors: https://github.com/flutter/website
- Flutter release archive data (Flutter ↔ Dart versions): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
