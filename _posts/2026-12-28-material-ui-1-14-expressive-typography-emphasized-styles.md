---
title: "material_ui 1.14 adds Material 3 Expressive typography: opting into Typography.material2025 without the traps"
tags: [flutter, material, typography, theming]
---

Since Material moved out of the Flutter SDK into the `material_ui` package, it has been releasing roughly once a week instead of once a quarter. Version 1.14.0, published on December 14, 2026, adds `Typography.material2025`, the Material 3 Expressive type scale, and fifteen new `TextTheme` fields such as `titleMediumEmphasized`.

On paper, opting in is one line. I tried it in a test project and found four ways to end up with emphasized styles that are null, use the wrong font or color, or paint white text on a white background. This post explains how the new styles are built, which theming patterns break them, and gives a small helper that avoids those problems. Everything below was run with `flutter test`. The outputs are copied from those runs.

## Background: two type scales, one TextTheme

Flutter has always kept typography in two layers:

- **Typeface and color**: `Typography.black` and `Typography.white`. These hold the font family, fallbacks, decoration and color, but no sizes.
- **Geometry**: `Typography.englishLike`, `dense` and `tall`. These hold size, weight, letter spacing, height and baseline, but no font family or color. The geometry used depends on the locale's script category, so Korean, Chinese and Japanese get `dense`.

`ThemeData.textTheme` only holds the first layer. The two layers are combined later, in `ThemeData.localize`, which `Theme.of(context)` calls. It merges the locale's geometry with the theme's text theme, roughly `geometry.merge(textTheme)`. That detail matters for one of the problems below.

Until 1.14, Material 3 apps used `Typography.material2021` by default: fifteen styles from `displayLarge` down to `labelSmall`. The new 2025 scale has the same fifteen baseline styles. I compared all fifteen in `englishLike2021` and `englishLike2025` field by field (size, weight, letter spacing, height, baseline, leading distribution) and they are identical. The only addition is an emphasized twin for every style.

## What `Typography.material2025` actually gives you

Each emphasized style has the same size, height and letter spacing as its baseline style. Only the weight is heavier. The `TextTheme` API docs list the values:

| Baseline weight | Emphasized weight | Styles |
|---|---|---|
| w400 (regular) | w500 (medium) | display*, headline*, titleLarge, body* |
| w500 (medium) | w700 (bold) | titleMedium, titleSmall, label* |

The docs also say what the styles are for: "bold, selected, or otherwise emphasized text". Material components don't use them by default. They are only populated when `ThemeData.typography` is created with `Typography.material2025`. Otherwise they are `null`.

The factory has a different signature from the 2021 one:

- `typeface` replaces the old `black`/`white` parameters. It is a `TextTheme` that carries only font family, fallbacks and decoration. If it's omitted, the factory picks one by platform: `Typography.cupertino` on iOS, `redwoodCity` on macOS, `redmond` on Windows, `helsinki` on Linux, and `mountainView` otherwise. These five typeface themes are also new in 1.14.
- Any emphasized style missing from the typeface is copied from its baseline style. That way emphasized text uses the same font family as the baseline text.
- Colors come from `colorScheme`. With a light scheme, everything in `black` uses `onSurface` and everything in `white` uses `surface`. A dark scheme swaps them.
- `platform` defaults to `TargetPlatform.android`, and `colorScheme` defaults to `const ColorScheme.light()`.

Those last two defaults cause the first of the four problems.

## A helper that opts in correctly

This is the helper I use. It passes the same platform and color scheme to both `ThemeData` and `Typography.material2025`. It also has an extension getter for widgets that may run under a theme without 2025 typography:

```dart
import 'package:flutter/foundation.dart' show defaultTargetPlatform;
import 'package:material_ui/material_ui.dart';

/// A Material 3 theme that opts into the Material 3 Expressive (2025)
/// type scale, including the emphasized styles.
ThemeData buildExpressiveTheme({
  required ColorScheme colorScheme,
  TargetPlatform? platform,
  String? fontFamily,
}) {
  final TargetPlatform resolved = platform ?? defaultTargetPlatform;
  return ThemeData(
    colorScheme: colorScheme,
    platform: resolved,
    fontFamily: fontFamily,
    typography: Typography.material2025(
      platform: resolved,
      colorScheme: colorScheme,
    ),
  );
}

extension EmphasizedFallback on TextTheme {
  /// [TextTheme.titleMediumEmphasized] when the theme uses
  /// Typography.material2025, otherwise a bold [TextTheme.titleMedium].
  TextStyle? get titleMediumStrong =>
      titleMediumEmphasized ??
      titleMedium?.copyWith(fontWeight: FontWeight.w700);
}
```

Here is a typical use, a selectable list where the selected row is emphasized. Because the emphasized style keeps the same metrics, the row height and baseline don't jump when the selection changes:

```dart
import 'package:material_ui/material_ui.dart';

import 'app_theme.dart';

void main() => runApp(const DemoApp());

class DemoApp extends StatelessWidget {
  const DemoApp({super.key});

  @override
  Widget build(BuildContext context) {
    final scheme = ColorScheme.fromSeed(seedColor: Colors.teal);
    return MaterialApp(
      theme: buildExpressiveTheme(colorScheme: scheme),
      home: const Scaffold(body: PlanPicker()),
    );
  }
}

class PlanPicker extends StatefulWidget {
  const PlanPicker({super.key});

  @override
  State<PlanPicker> createState() => _PlanPickerState();
}

class _PlanPickerState extends State<PlanPicker> {
  static const plans = ['Free', 'Pro', 'Team'];
  String selected = 'Pro';

  @override
  Widget build(BuildContext context) {
    final TextTheme text = TextTheme.of(context);
    return ListView(
      children: [
        for (final plan in plans)
          ListTile(
            title: Text(
              plan,
              // Same size, height and spacing; only the weight changes.
              style: plan == selected ? text.titleMediumStrong : text.titleMedium,
            ),
            selected: plan == selected,
            onTap: () => setState(() => selected = plan),
          ),
      ],
    );
  }
}
```

## The test suite, and the four problems

This test file checks each claim in this post. Versions: Flutter 3.50.4 stable (Dart 3.14.4) and `material_ui` 1.14.0 (constraint `^1.14.0`; the package requires Flutter 3.47 or later). Under `flutter test` the default target platform is Android, so the platform typeface is Roboto unless a test overrides it.

```dart
// ignore_for_file: avoid_print

import 'package:flutter_test/flutter_test.dart';
import 'package:m3e_type/app_theme.dart';
import 'package:m3e_type/main.dart';
import 'package:material_ui/material_ui.dart';

/// Returns Theme.of(context).textTheme, i.e. color/typeface merged with
/// the locale's geometry, for [theme].
Future<TextTheme> resolvedTextTheme(WidgetTester tester, ThemeData theme) async {
  late TextTheme result;
  await tester.pumpWidget(MaterialApp(
    theme: theme,
    home: Builder(builder: (context) {
      result = TextTheme.of(context);
      return const SizedBox();
    }),
  ));
  // MaterialApp animates between themes; let it finish.
  await tester.pumpAndSettle();
  return result;
}

String describe(TextStyle? s) => s == null
    ? 'null'
    : '${s.fontFamily} ${s.fontSize} w${s.fontWeight?.value} '
        'h=${s.height} color=${s.color?.toARGB32().toRadixString(16)}';

void main() {
  final light = ColorScheme.fromSeed(seedColor: Colors.teal);
  final dark = ColorScheme.fromSeed(
    seedColor: Colors.teal,
    brightness: Brightness.dark,
  );

  testWidgets('default ThemeData has no emphasized styles', (tester) async {
    final text = await resolvedTextTheme(tester, ThemeData(colorScheme: light));
    expect(text.titleMedium, isNotNull);
    expect(text.titleMediumEmphasized, isNull);
  });

  testWidgets('material2025 adds a heavier twin of each style', (tester) async {
    final text = await resolvedTextTheme(
      tester,
      buildExpressiveTheme(colorScheme: light, platform: TargetPlatform.android),
    );
    print('titleMedium           ${describe(text.titleMedium)}');
    print('titleMediumEmphasized ${describe(text.titleMediumEmphasized)}');
    print('bodyMediumEmphasized  ${describe(text.bodyMediumEmphasized)}');
    expect(text.titleMediumEmphasized!.fontSize, text.titleMedium!.fontSize);
    expect(text.titleMediumEmphasized!.fontWeight, FontWeight.w700);
    expect(text.bodyMediumEmphasized!.fontWeight, FontWeight.w500);
  });

  testWidgets('textTheme overrides do not reach emphasized styles', (tester) async {
    final viaTextTheme = await resolvedTextTheme(
      tester,
      ThemeData(
        colorScheme: light,
        typography: Typography.material2025(colorScheme: light),
        textTheme: const TextTheme(bodyMedium: TextStyle(fontFamily: 'Brand')),
      ),
    );
    print('textTheme:  bodyMedium=${viaTextTheme.bodyMedium!.fontFamily} '
        'bodyMediumEmphasized=${viaTextTheme.bodyMediumEmphasized!.fontFamily}');

    final viaFontFamily = await resolvedTextTheme(
      tester,
      buildExpressiveTheme(colorScheme: light, fontFamily: 'Brand'),
    );
    print('fontFamily: bodyMedium=${viaFontFamily.bodyMedium!.fontFamily} '
        'bodyMediumEmphasized=${viaFontFamily.bodyMediumEmphasized!.fontFamily}');
    expect(viaFontFamily.bodyMediumEmphasized!.fontFamily, 'Brand');
  });

  testWidgets('copyWith(typography:) gives geometry-only emphasized styles', (tester) async {
    final theme = ThemeData(colorScheme: light)
        .copyWith(typography: Typography.material2025(colorScheme: light));
    final text = await resolvedTextTheme(tester, theme);
    print('titleMedium           ${describe(text.titleMedium)}');
    print('titleMediumEmphasized ${describe(text.titleMediumEmphasized)}');
    expect(text.titleMediumEmphasized!.color, isNull);
    expect(text.titleMediumEmphasized!.fontFamily, isNull);
  });

  testWidgets('pass platform and colorScheme explicitly', (tester) async {
    final iosDefaults = await resolvedTextTheme(
      tester,
      ThemeData(
        colorScheme: dark,
        platform: TargetPlatform.iOS,
        typography: Typography.material2025(),
      ),
    );
    final iosExplicit = await resolvedTextTheme(
      tester,
      buildExpressiveTheme(colorScheme: dark, platform: TargetPlatform.iOS),
    );
    print('onSurface=${dark.onSurface.toARGB32().toRadixString(16)}');
    print('material2025()         ${describe(iosDefaults.titleMediumEmphasized)}');
    print('buildExpressiveTheme() ${describe(iosExplicit.titleMediumEmphasized)}');
    expect(iosExplicit.titleMediumEmphasized!.fontFamily, 'CupertinoSystemText');
    expect(iosExplicit.titleMediumEmphasized!.color, dark.onSurface);
  });

  testWidgets('selected plan uses the emphasized style', (tester) async {
    await tester.pumpWidget(const DemoApp());
    TextStyle styleOf(String label) =>
        tester.widget<Text>(find.text(label)).style!;
    expect(styleOf('Pro').fontWeight, FontWeight.w700);
    expect(styleOf('Free').fontWeight, FontWeight.w500);
    await tester.tap(find.text('Free'));
    await tester.pump();
    expect(styleOf('Free').fontWeight, FontWeight.w700);
    expect(styleOf('Free').fontSize, styleOf('Pro').fontSize);
  });
}
```

Output (the long "loading" line removed):

```text
00:00 +0: default ThemeData has no emphasized styles
00:00 +1: material2025 adds a heavier twin of each style
titleMedium           Roboto 16.0 w500 h=1.5 color=ff161d1c
titleMediumEmphasized Roboto 16.0 w700 h=1.5 color=ff161d1c
bodyMediumEmphasized  Roboto 14.0 w500 h=1.43 color=ff161d1c
00:00 +2: textTheme overrides do not reach emphasized styles
textTheme:  bodyMedium=Brand bodyMediumEmphasized=Roboto
fontFamily: bodyMedium=Brand bodyMediumEmphasized=Brand
00:00 +3: copyWith(typography:) gives geometry-only emphasized styles
titleMedium           Roboto 16.0 w500 h=1.5 color=ff161d1c
titleMediumEmphasized null 16.0 w700 h=1.5 color=null
00:00 +4: pass platform and colorScheme explicitly
onSurface=ffdde4e1
material2025()         Roboto 16.0 w700 h=1.5 color=ffffffff
buildExpressiveTheme() CupertinoSystemText 16.0 w700 h=1.5 color=ffdde4e1
00:00 +5: selected plan uses the emphasized style
00:01 +6: All tests passed!
```

`flutter analyze` reports no issues on the project.

### Problem 1: emphasized styles are null unless you opt in

`ThemeData()` still defaults to `Typography.material2021`, so `titleMediumEmphasized` is `null`. A shared widget that writes `TextTheme.of(context).titleMediumEmphasized!` will throw in any app, or any test harness, that hasn't opted in. Reusable widgets should either use a fallback like `titleMediumStrong` or document that they need 2025 typography.

### Problem 2: a custom `textTheme` doesn't reach the emphasized styles

When you pass `textTheme:` to `ThemeData`, it is merged field by field. If you override `bodyMedium`, `bodyMediumEmphasized` is left alone and keeps the platform typeface. The `ThemeData.textTheme` docs say this and recommend the `fontFamily`/`fontFamilyFallback` constructor parameters. Those are applied to every style, including the emphasized ones, as the second output line shows.

This matters for anyone using `google_fonts`. In version 9.0.0, its `xxxTextTheme()` helpers (for example `interTextTheme`) build a `TextTheme` with the fifteen baseline styles only. I checked this in the package source. So with that pattern, your baseline text uses Inter and your emphasized text stays in Roboto. Because google_fonts encodes the weight variant in the family name, the simple `fontFamily:` fix doesn't apply. Instead, run each emphasized style from the 2025 typography through the same font function, so it gets its own weight variant. I did not run google_fonts in this setup because it fetches fonts over the network.

### Problem 3: `copyWith(typography:)` gives emphasized styles with no font and no color

This one surprised me most. A lot of code starts from an existing theme, such as `ThemeData.light()` or `Theme.of(context)`, and calls `copyWith`. `copyWith(typography: Typography.material2025(...))` replaces the typography object, but it doesn't rebuild `textTheme`, which was computed in the `ThemeData` factory from the old 2021 typography and has no emphasized entries. Later, `localize` merges the new 2025 geometry into it. The emphasized styles then come only from the geometry layer: correct size and weight, but `fontFamily: null` and `color: null`. The `inherit: false` they carry comes from the geometry definitions.

To see what that means on screen, I rendered a `Text` with each style in a light theme as a golden image in `flutter test`. The baseline text was painted in `onSurface`. The emphasized text was painted pure white (`#FFFFFF`) on the light surface, so it was effectively invisible. I only checked this in the test renderer, not on a device. Either way, a style with no font family and no color is not what you want. Pass `typography:` to the `ThemeData` constructor, not to `copyWith`. (`ThemeData.from` has no `typography` parameter.)

### Problem 4: the defaults ignore your platform and color scheme

`Typography.material2025()` with no arguments assumes Android and `ColorScheme.light()`. In the run above, a dark iOS theme ended up with Roboto instead of `CupertinoSystemText`, and its text was pure white instead of the scheme's `onSurface` (`ffdde4e1`). In a light theme the color drifts too, to `ColorScheme.light().onSurface`, which is black. The default `material2021` typography that `ThemeData` creates for you doesn't have this problem, because `ThemeData` passes its own platform and scheme. Once you build the typography yourself, you have to pass them, which is what `buildExpressiveTheme` does.

A smaller testing note: `MaterialApp` animates theme changes. If one test pumps two different themes, call `pumpAndSettle()` before reading `Theme.of` (or set `themeAnimationDuration`). Otherwise you read the old theme in the middle of the animation. I hit this while writing the suite above.

## Trade-offs and what this release doesn't do

- **It's opt-in and visually neutral.** The baseline styles are identical to 2021, so switching typography changes nothing on screen until you use an emphasized style somewhere. That makes it a low-risk change. It also means it adds no visual update by itself.
- **Components don't use the new styles.** 1.14 also adds Material 3 Expressive variants for `TextButton` and `FloatingActionButton`, joining `FilledButton` and `OutlinedButton` from 1.13. You opt into those per component with `variant: StyleVariant.material3Expressive` on the component's theme data. That switch is separate from typography. The expressive `FloatingActionButton` uses `titleMedium` for its extended label, per its docs, and none of these components read the emphasized fields. The `StyleVariant.material3Expressive` docs also warn that Expressive support is still in development and opted-in components may change visually as more features land.
- **Dense and tall scripts get the same treatment.** `dense2025` (used for Korean, Chinese and Japanese) and `tall2025` have the same sizes and emphasized weights as `englishLike2025`; `dense2025` uses an ideographic baseline, so CJK apps get the emphasized styles too.
- **Typeface themes are a new mental model.** `typeface` replaces the platform typeface entirely rather than merging with it. If you pass a partial `TextTheme`, every missing baseline style becomes null. The docs suggest starting from `Typography.mountainView.merge(...)` or the matching platform typeface.

## Takeaways

1. `material_ui` 1.14.0 (2026-12-14) adds `Typography.material2025`, which has the same baseline scale as 2021 plus fifteen `*Emphasized` styles that differ only in weight.
2. Opt in through the `ThemeData` constructor and always pass `platform` and `colorScheme` to `Typography.material2025`.
3. Don't opt in with `copyWith(typography:)`. The emphasized styles end up with no font family and no color.
4. Custom fonts: use `ThemeData(fontFamily: ...)`, or fill in the emphasized styles yourself. A baseline-only `textTheme`, including google_fonts' `xxxTextTheme()`, leaves them in the platform font.
5. Shared widgets should handle `null` emphasized styles, because the default theme still doesn't populate them.

## References

- material_ui changelog (1.14.0 entries): https://pub.dev/packages/material_ui/changelog
- `Typography.material2025` API docs: https://pub.dev/documentation/material_ui/latest/material_ui/Typography/Typography.material2025.html
- `TextTheme` API docs (2021 and 2025 tables): https://pub.dev/documentation/material_ui/latest/material_ui/TextTheme-class.html
- `TextTheme.titleMediumEmphasized`: https://pub.dev/documentation/material_ui/latest/material_ui/TextTheme/titleMediumEmphasized.html
- `ThemeData.textTheme` (merge behaviour and the `fontFamily` advice): https://pub.dev/documentation/material_ui/latest/material_ui/ThemeData/textTheme.html
- `ThemeData.localize`: https://pub.dev/documentation/material_ui/latest/material_ui/ThemeData/localize.html
- `StyleVariant`: https://pub.dev/documentation/material_ui/latest/material_ui/StyleVariant.html
- `TextButtonThemeData.variant`: https://pub.dev/documentation/material_ui/latest/material_ui/TextButtonThemeData/variant.html
- `MaterialApp.themeAnimationDuration`: https://pub.dev/documentation/material_ui/latest/material_ui/MaterialApp/themeAnimationDuration.html
- google_fonts package: https://pub.dev/packages/google_fonts
- Migrating to material_ui and cupertino_ui: https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui
