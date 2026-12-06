---
title: "flutter/material.dart is deprecated: migrating to the material_ui and cupertino_ui packages"
tags: [flutter, dart, material, migration]
---

For as long as Flutter has existed, the first line of almost every app has been:

```dart
import 'package:flutter/material.dart';
```

In Flutter 3.50, that import is deprecated. Material and Cupertino now live in two standalone pub.dev packages, `material_ui` and `cupertino_ui`, and the in-framework copies are frozen. They have not been removed yet, but the direction is clear.

This post explains why Flutter split the design libraries out, what the timeline looked like, and — most importantly — what actually breaks when you migrate and how to fix it.

## Why decouple the design systems?

Bundling Material and Cupertino inside the SDK made getting started easy, but it tied design updates to the SDK's release train. The official [migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) lists the problems:

- Widget fixes and new components could only ship with quarterly Flutter SDK releases.
- Contributions moved slower than they would in a regular Dart package.
- Apps could not update the design library without also updating the engine and framework.

The Flutter team's announcement post, ["Material and Cupertino decoupling are here"](https://flutter.dev/blog/decoupling-material-cupertino) (September 9, 2026), adds a practical angle: upgrading Flutter for a security fix also pulled in Material visual changes, which often blocked teams from upgrading for weeks. And with stable releases roughly every three months, a fix that just missed a cutoff could wait about 16 weeks.

As standalone packages, `material_ui` and `cupertino_ui` can release on their own schedule (the docs say weekly releases are planned), follow semantic versioning, and accept contributions in the [`flutter/packages`](https://github.com/flutter/packages) repository. The team also states that it is *not* deprioritizing Material or Cupertino — work on Material 3 Expressive and Liquid Glass is ongoing — and that part of this effort is filling gaps in the base `widgets` library so that other design systems are easier to build.

## The timeline

The plan evolved a bit along the way, so here is what the official sources say:

| When | What happened | Source |
|---|---|---|
| April 7, 2026 | Contributions to Material/Cupertino in `flutter/flutter` frozen | [Code freeze post](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze) |
| Flutter 3.44 | Freeze in effect for the SDK copies | [Migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) |
| Flutter 3.47 (Aug 2026) | `material_ui` and `cupertino_ui` 1.0 published; opt-in migration | [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47) |
| Flutter 3.50 (Nov 2026) | In-framework libraries formally deprecated | [Migration guide](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) |
| Future | Removal from the framework (no date announced) | [Decoupling post](https://flutter.dev/blog/decoupling-material-cupertino) |

The 1.0.0 versions were cut to match the frozen framework code exactly, so the migration is designed to be a drop-in change. At the time of writing, pub.dev documentation for `material_ui` is at version 1.11.1 — the package has already moved on from the frozen code.

Note: the April freeze post originally said deprecation would come in "the stable release after 3.44". The current migration guide places the formal deprecation in 3.50, so go by the migration guide.

## Step 1: automated migration with `dart fix`

The migration is mostly mechanical. Flutter ships a dedicated fix rule:

```console
$ dart fix --apply --code=migrate_design_widgets
```

This rewrites your imports:

```dart
// Before
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';

// After
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:material_ui/material_ui.dart';
```

If `dart fix` does not add the dependencies to `pubspec.yaml` for you, add them manually:

```console
$ flutter pub add material_ui
$ flutter pub add cupertino_ui   # only if you use Cupertino widgets
```

Then run `dart fix --apply` once more to pick up any remaining fixes, such as import sorting lints.

The class names don't change — `MaterialApp`, `Scaffold`, `ThemeData`, `ColorScheme` are all still there — only the library they come from. A minimal app after migration looks exactly like before, apart from the import:

```dart
import 'package:material_ui/material_ui.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF6750A4)),
      ),
      home: const Scaffold(body: Center(child: Text('Hello, material_ui'))),
    );
  }
}
```

## Step 2: localizations (the part that actually breaks)

If your app supports more than one language, this is where you need to pay attention. Localization delegates for Material and Cupertino have moved *out of* `flutter_localizations` and *into* the design packages.

The old setup:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';

MaterialApp(
  localizationsDelegates: const <LocalizationsDelegate<dynamic>>[
    GlobalCupertinoLocalizations.delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ],
  // ...
);
```

The new setup is shorter:

```dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  // ...
);
```

`GlobalMaterialLocalizations.delegates` (plural) includes the Material, Cupertino, and Widgets delegates.

Three pitfalls the migration guide documents:

**Ambiguous imports.** `dart fix` adds the new imports but does not remove `package:flutter_localizations/flutter_localizations.dart`. That library still exports its own (deprecated) `GlobalMaterialLocalizations` and `GlobalCupertinoLocalizations`, so you get an `ambiguous_import` error. Remove the import, or if you still need `GlobalWidgetsLocalizations`, restrict it:

```dart
import 'package:flutter_localizations/flutter_localizations.dart'
    show GlobalWidgetsLocalizations;
import 'package:material_ui/material_ui.dart';
```

**`CupertinoApp` that uses Material widgets.** `GlobalCupertinoLocalizations.delegates` does not include a `MaterialLocalizations` delegate, and unlike `MaterialApp`, `CupertinoApp` does not add a default one. If any Material widget appears inside a `CupertinoApp`, use `GlobalMaterialLocalizations.delegates` or you will hit "No MaterialLocalizations found".

**`flutter gen-l10n` in 3.50.** The generated `app_localizations.dart` still imports `flutter_localizations` and builds `AppLocalizations.localizationsDelegates` from the deprecated delegates. English keeps working because the app falls back to English-only defaults, but **non-English locales fail at runtime**. This is the nastiest one, because your tests in English will pass. Until the fix ([flutter/flutter#191072](https://github.com/flutter/flutter/issues/191072)) ships in stable, build the list yourself:

```dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';

MaterialApp(
  localizationsDelegates: const [
    AppLocalizations.delegate,
    ...GlobalMaterialLocalizations.delegates,
  ],
  supportedLocales: AppLocalizations.supportedLocales,
  // ...
);
```

and silence the deprecation warnings in generated files by adding a header to `l10n.yaml`:

```yaml
header: '// ignore_for_file: deprecated_member_use'
```

Remove that header once you are on a Flutter release that includes the `gen-l10n` fix.

## Step 3: third-party packages that haven't migrated

Your app can migrate before its dependencies do, but there is a subtlety. Types from `package:flutter/material.dart` and `package:material_ui` are *different types* to the Dart compiler, even though they have the same names.

For dependencies that only *read* design state from context — `Theme.of(context)`, `MaterialLocalizations.of(context)` — the packages provide a temporary bridge. `MaterialUiCompatibilityBridge` (and `CupertinoUiCompatibilityBridge`) injects theme and localization data so unmigrated widgets still find it:

```dart
MaterialApp(
  builder: (BuildContext context, Widget? child) {
    // ignore: deprecated_member_use
    return MaterialUiCompatibilityBridge(child: child!);
  },
  home: const HomeScreen(),
);
```

The bridge is deprecated by design — it exists only for the transition, so it triggers `deprecated_member_use` and should be removed once your dependencies catch up.

What the bridge **cannot** fix: a dependency whose *public API* takes or returns Material types. If a package expects a `ColorScheme` or `TextTheme` from `package:flutter/material.dart` as a parameter, you cannot pass it one from `material_ui`. Dart's static typing treats them as unrelated. Those dependencies must migrate first.

Before migrating, it is worth listing your UI-related dependencies and checking each one's changelog or issue tracker for `material_ui` support. Packages that only render widgets are usually fine behind the bridge; packages whose constructors take Material types (themes, color schemes, FAB locations) are the ones that can block you.

## If you maintain a package

The guide is explicit: although symbol names are unchanged, they now come from a different library, so switching your package to `material_ui` is a **breaking change** for consumers. Release it as a new major version.

## Trade-offs

- **Upside:** you can take Material fixes without an SDK upgrade, and SDK upgrades no longer force visual changes on you. You can also pin the design package version independently.
- **Downside:** one more dependency to keep up to date. Since `material_ui` follows semver and is planned to release weekly, your app's look can change when you bump it — read its changelog like you would any other UI library.
- **Transition cost:** the ecosystem is mid-migration. Expect a period where some packages need the bridge and a few block you entirely because of type coupling.
- **No rush yet:** deprecated is not removed. If your app depends on many unmigrated packages, it is reasonable to wait — but run `dart fix` on a branch now so you know what will break.

## Takeaways

- Flutter 3.50 deprecates `package:flutter/material.dart` and `package:flutter/cupertino.dart` in favor of `material_ui` and `cupertino_ui` on pub.dev.
- `dart fix --apply --code=migrate_design_widgets` handles the imports; class names are unchanged.
- Localizations are where things break: watch for ambiguous imports, `CupertinoApp` + Material widgets, and `gen-l10n` silently breaking non-English locales.
- `MaterialUiCompatibilityBridge` helps with dependencies that read from context, but not with ones that expose Material types in their API.
- Package authors should treat the switch as a major version bump.

## References

- [Migrate to standalone material_ui and cupertino_ui packages](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) — official breaking-change guide
- [Material and Cupertino decoupling are here](https://flutter.dev/blog/decoupling-material-cupertino) — Flutter blog, Sept 9, 2026
- [Flutter's Material and Cupertino code freeze](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze) — Flutter blog, April 7, 2026
- [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47) — Flutter blog, Aug 12, 2026
- [Flutter 3.50.0 release notes](https://docs.flutter.dev/release/release-notes/release-notes-3.50.0) — "Deprecate design libraries" ([PR 192957](https://github.com/flutter/flutter/pull/192957))
- [material_ui on pub.dev](https://pub.dev/packages/material_ui) and [cupertino_ui on pub.dev](https://pub.dev/documentation/cupertino_ui)
- [flutter/flutter#191072](https://github.com/flutter/flutter/issues/191072) — `gen-l10n` issue
