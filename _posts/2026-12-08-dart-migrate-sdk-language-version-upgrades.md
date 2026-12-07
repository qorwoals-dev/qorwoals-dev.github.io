---
title: "dart migrate: upgrading your Dart and Flutter projects to a new language version, one step at a time"
tags: [flutter, dart, tooling, migration]
---

Upgrading the Flutter SDK is one command. Upgrading your *code* to the new Dart language version is a different job, and until recently it was manual: edit the SDK constraint in `pubspec.yaml`, run `dart pub get`, fix whatever the analyzer now complains about, and hope you did not miss a behavior change.

Dart 3.14, released on November 11, 2026, adds a dedicated tool for this: **`dart migrate`**. It bumps your package's minimum SDK constraint and applies the code fixes that the new language version requires, in a defined order, with a dry run first. If you are on Flutter, Flutter 3.50.0 shipped the same day with Dart 3.14.0, so you already have it.

This post explains why such a tool is needed, how it works step by step, and how to fit it into a real project.

## Why your SDK constraint is more than a version number

In Dart, the **lower bound** of `environment.sdk` in `pubspec.yaml` sets your package's *language version*. A package with `sdk: ^3.12.0` is compiled with Dart 3.12 language semantics, even when you run it on a Dart 3.14 SDK. That is what lets the language evolve without breaking every package on pub.dev the day a new SDK ships.

The flip side is that new language features — and the breaking changes that come with them — only reach your code when *you* raise that lower bound. The Dart 3.13 release is a good example of why that step can hurt.

Dart 3.13 made [primary constructors](https://dart.dev/language/primary-constructors) stable:

```dart
// Dart 3.13+: fields and constructor declared in the class header.
class Point(var int x, var int y);
```

To make this syntax work, `final` and `var` on parameters are now **reserved for declaring parameters** in primary constructors. Using them on parameters anywhere else — top-level functions, methods, closures, in-body constructors — is a compile-time error (`extraneous_modifier`) once your package's language version is 3.13 or higher:

```dart
// Valid: primary constructor declaring parameter.
class Point(final int x, final int y);

// Compile-time error at language version 3.13+:
void printValue(final int x) => print(x);
```

Some teams wrote `final` on every parameter as a style rule. For them, raising `sdk: ^3.12.0` to `^3.13.0` turns a working codebase into hundreds of errors. The fix is mechanical (remove the modifier), but it has to happen *before* or *together with* the constraint bump, and it is easy to get the order wrong. That ordering problem is exactly what `dart migrate` was built to solve.

## What `dart migrate` does

The [official documentation](https://dart.dev/tools/dart-migrate) describes four stages, which run in order:

1. **Dependency check.** It verifies that the dependencies in your `pubspec.yaml` support the target SDK. If any don't, it stops and names the packages you need to update first.
2. **`prepare` step.** It applies automated fixes for code that breaks or changes behavior in the target language version — *before* touching `pubspec.yaml`.
3. **`bump` step.** It raises the lower bound of `environment.sdk` and re-analyzes the project under the new language version.
4. **`cleanup` step (optional).** It applies fixes that adopt new features of the target version. These are not applied by default; the summary lists them so you can opt in.

Two details matter in practice:

- The tool runs the relevant migration lints and quick fixes **even if your `analysis_options.yaml` doesn't enable them**. This is the main difference from `dart fix`, which only fixes lints you have enabled and never changes your SDK constraint.
- If any step fails, it leaves your source files and `pubspec.yaml` **unchanged** and prints a summary of the incompatible dependencies or files with errors.

By default it moves **one minor version** at a time (for example `^3.12.0` → `^3.13.0`) and runs `prepare,bump`.

## A walk-through

Here is the example from the documentation. A package at language version 3.12:

```yaml
# pubspec.yaml
name: my_pkg
environment:
  sdk: ^3.12.0
```

```dart
// lib/greeter.dart
class EmptyNameException implements Exception {}

void greet(final String greeting, final String name) {
  if (name.isEmpty) {
    throw EmptyNameException();
  }
  print('$greeting, $name!');
}
```

First, preview. `--dry-run` (or `-n`) changes nothing:

```console
$ dart migrate --dry-run
```

The documented output:

```text
my_pkg:
  3.12.0 -> 3.13.0:
    Preparatory changes:
      2 changes would be made in 1 file.

      my_pkg/lib/greeter.dart
        avoid_final_parameters • 2 changes

    SDK constraint:
      Would bump ^3.12.0 -> ^3.13.0

Optional cleanup fixes can modernize your code further:

  my_pkg: 1 change in 1 file
    empty_container_bodies • 1 change

To preview them, apply this migration, run 'dart pub get', and then run 'dart migrate --dry-run --step=cleanup' on the same packages.

To apply the proposed changes, run:
  dart migrate --apply
```

The summary separates what is *required* (two `final` modifiers that would become errors) from what is *optional* (an empty class body that could use the new `;` syntax). To apply everything, including the cleanup:

```console
$ dart migrate --apply --step=all
```

The result:

```yaml
# pubspec.yaml
name: my_pkg
environment:
  sdk: ^3.13.0
```

```dart
// lib/greeter.dart
class EmptyNameException implements Exception;

void greet(String greeting, String name) {
  if (name.isEmpty) {
    throw EmptyNameException();
  }
  print('$greeting, $name!');
}
```

`final` is gone from the parameters (the `prepare` step, using the `avoid_final_parameters` fix), the constraint is bumped (`bump`), and the empty `{}` body became `;` (`cleanup`, using `empty_container_bodies`). Since Dart 3.13, an empty body of a class, mixin class, extension or extension type can be written as `;`.

## The options you will actually use

| Option | Meaning |
|---|---|
| `-n`, `--dry-run` | Preview; modify nothing. |
| `--apply` | Write changes to `pubspec.yaml` and source files. |
| `--target-sdk=X.Y.Z` | Migrate to a specific version. If it is several minor versions ahead, the tool still goes one minor version at a time until it gets there. It can't be newer than the SDK you have installed. |
| `--step=...` | `prepare`, `bump`, `cleanup`, or `all`; one value or a comma-separated list. Default: `prepare,bump`. |
| paths | `dart migrate --apply my_app packages/my_pkg` migrates several projects; with no paths it migrates the current directory. |

The `--step` option is what makes this usable on a big codebase. You can split the migration into reviewable pull requests:

```console
# PR 1: only the fixes that are safe on the current language version.
$ dart migrate --apply --step=prepare

# PR 2: bump the constraint and adopt the new syntax.
$ dart migrate --apply --step=bump,cleanup
```

There is a guard rail: if you run `--step=bump` while required `prepare` fixes are still missing, the tool stops **without** updating `pubspec.yaml`. You can't accidentally bump into a broken state.

## Using it in a Flutter app

`dart migrate` doesn't upgrade your installed SDK; it only changes your project. For a Flutter app, the order is:

```console
$ flutter upgrade          # get Flutter 3.50.x, which bundles Dart 3.14.x
$ git status               # make sure your working tree is clean
$ dart migrate --dry-run   # read the summary
$ dart migrate --apply
$ flutter pub get
$ flutter analyze && flutter test
```

The "clean working tree" step is not decoration. The documentation says plainly that `dart migrate` **doesn't check for uncommitted changes**, so commit or stash first; that way `git diff` shows exactly what the tool did.

A few more things to know before you run it:

- **Dart 3.0 or later only.** Projects whose minimum SDK constraint is below 3.0 are not supported.
- **No Pub workspaces yet.** The docs say workspaces are not supported, and the 3.14.3 changelog entry says `dart migrate` now rejects pub workspace roots instead of editing member files. In a monorepo, pass each package path explicitly.
- **Dependencies first.** If a package you depend on doesn't support the target SDK, the dependency check stops the migration. Update it (or wait for its maintainers) before trying again.
- **One minor version is the default for a reason.** Each language version can have its own required fixes. Letting the tool walk version by version, even with `--target-sdk`, keeps each set of fixes in the right context.

## `dart migrate` vs. `dart fix`

They overlap, so it helps to keep the split clear:

- **`dart migrate`** changes your SDK constraint and language version, and applies its own required and recommended migrations for each version, regardless of your lint settings.
- **`dart fix`** fixes analyzer diagnostics, the lints *you* enabled, and outdated package API usage through [data-driven fixes](https://dart.dev/tools/pub/data-driven-fixes). It never changes your SDK constraint.

A reasonable rhythm is to use `dart migrate` when you raise the language version, and keep using `dart fix` day to day and after upgrading a package that ships data-driven fixes.

## Limitations and trade-offs

- **It is new.** Dart 3.14 is the first release with the tool, and the changelog already shows fixes in patch releases. Read the dry-run output; don't pipe `--apply` blindly into CI.
- **It only covers what the Dart team automated.** Behavior changes that can't be detected statically still need your tests. The tool reports files it could not migrate, but "it compiled" is not the same as "it behaves the same."
- **Cleanup is opinionated.** The optional fixes rewrite code toward new idioms (for example `;` bodies). That's a style decision for your team, which is why it is off by default.
- **If you are on an old language version**, raising it several versions at once produces a large diff. Splitting by `--target-sdk` one version at a time, with `--step=prepare` and `--step=bump,cleanup` as separate commits, keeps reviews readable.

## Takeaways

- Your package's language version is the lower bound of `environment.sdk`; new language features and breaking changes arrive only when you raise it.
- Dart 3.14 (also in Flutter 3.50) adds `dart migrate`, which runs a dependency check, then `prepare` → `bump` → optional `cleanup`.
- Always start with `--dry-run`, work from a clean git tree, and consider separate commits for `prepare` and `bump,cleanup`.
- The Dart 3.13 rule that reserves `final`/`var` on parameters for primary constructors is the kind of break this tool fixes for you automatically.
- Use `dart migrate` for language-version upgrades and `dart fix` for everything else.

*Note: the commands and output above come from the official `dart migrate` documentation; they were not re-run for this post.*

## References

- `dart migrate` documentation: https://dart.dev/tools/dart-migrate
- Announcing Dart 3.14 (Nov 11, 2026): https://dart.dev/blog/announcing-dart-3-14
- Announcing Dart 3.13 (Aug 12, 2026): https://dart.dev/blog/announcing-dart-3-13
- Primary constructors (parameter modifier restrictions, empty bodies): https://dart.dev/language/primary-constructors
- Dart SDK changelog: https://dart.googlesource.com/sdk/+/stable/CHANGELOG.md
- Dart "What's new" page: https://dart.dev/guides/whats-new
- Flutter release archive data (Flutter 3.50.0 ↔ Dart 3.14.0): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- Data-driven fixes: https://dart.dev/tools/pub/data-driven-fixes
