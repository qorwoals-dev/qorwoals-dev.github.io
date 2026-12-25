---
title: "intl4x 1.1 for Flutter developers: locale parsing, Locale.system on Linux, and the formatting your tests don't see"
tags: [flutter, dart, i18n, testing]
---

Most Flutter apps format dates and numbers with `package:intl`. The Dart team also maintains a newer package, `intl4x`, built differently: on native platforms it calls ICU4X, the Unicode project's Rust internationalization library, through build hooks. On the web it calls the browser's own `Intl` objects instead, which keeps the JavaScript bundle small. Version 1.0.0 moved the package from "experimental" to "preview", and 1.1.0 was published on pub.dev on December 21, 2026.

The 1.1.0 changelog is long, and most of the entries are about the same thing: the native backend and the web backend giving different answers, or the package failing on locale strings that real systems produce. This post looks at three parts of that release that affect app code, and one older behaviour that surprises people the first time they write a test:

1. `Locale.parse` now accepts `en_US`, throws `FormatException`, and has a `tryParse`.
2. `Locale.system` on Linux finally returns something other than `und`.
3. Sign display is applied after rounding on native, so `-0.4` no longer prints as `-0`.
4. Inside `package:test` and `flutter test`, intl4x doesn't format at all unless you opt in.

Everything below was run on Linux, on the Dart VM, on Node, in headless Chrome, and under `flutter test`.

## Versions used

| Component | Version |
|---|---|
| Dart SDK | 3.14.5 stable (standalone, Linux x64) |
| Flutter | 3.50.4 stable (Dart 3.14.4) |
| intl4x | 1.1.0 (with icu4x 2.4.0), compared with 1.0.1 (icu4x 2.3.2) |
| test | 1.34.0 |
| hooks / code_assets | 2.2.0 / 2.2.0 |
| Node.js | 22.24.0 (for `dart test -p node`) |
| Chrome | Chrome for Testing 159.0.8154.112 (for `dart test -p chrome`) |

All output is copied from those runs.

## Background: two backends behind one API

intl4x has a separate entry point for each feature: `package:intl4x/locale.dart`, `number_format.dart`, `datetime_format.dart`, `plural_rules.dart`, and so on. Each one picks an implementation with a conditional import. For example, `locale.dart` imports `locale_4x.dart`, or `locale_ecma.dart` when `dart.library.js_interop` is available. So the same `Locale.parse('de-DE')` creates an ICU4X locale object on Android, iOS and desktop, and a JavaScript `Intl.Locale` on the web.

On native, the ICU4X library comes from `package:icu4x`'s build hook. According to that package's README, the default is to download a prebuilt library for the target platform from the ICU4X GitHub releases and check its SHA-256 hash. You can also point it at a local binary or a checkout. I used the default with no `hooks:` section in `pubspec.yaml`, and `dart run`, `dart test` and `flutter test` all printed "Running build hooks..." and worked. If your CI has no access to github.com, you will need the `local` mode.

The project for the Dart examples is just this:

```yaml
name: locale_lab
publish_to: none

environment:
  sdk: ^3.14.0

dependencies:
  intl4x: 1.1.0

dev_dependencies:
  test: ^1.34.0
```

## 1. Parsing locale strings from the outside world

Locale strings reach your app in many formats: `en_US` from a backend, `en-US` from a browser, `en_US.UTF-8` from a Linux environment. In 1.0.1, `Locale.parse` passed the string directly to ICU4X. Here is a small script run against 1.0.1:

```dart
import 'package:intl4x/locale.dart';

void main() {
  for (final input in ['en-US', 'en_US', 'en-US.UTF-8']) {
    try {
      print('$input -> ${Locale.parse(input)}');
    } catch (e) {
      print('$input -> ${e.runtimeType}: $e');
    }
  }
}
```

```text
en-US -> en-US
en_US -> LocaleParseError: LocaleParseError.language
en-US.UTF-8 -> LocaleParseError: LocaleParseError.subtag
```

There are two problems here. Underscores are rejected. And the error is `LocaleParseError`, an enum from `package:icu4x`, not a `FormatException`, so `on FormatException` won't catch it.

1.1.0 replaces `_` with `-` before parsing (in both backends), converts ICU4X's error into `FormatException('Invalid locale identifier: ...')`, and adds `Locale.tryParse`, which returns `null` instead. It also adds three getters: `maximized`, `minimized` and `canonicalized`. This test prints what each backend makes of a few inputs:

```dart
import 'package:intl4x/locale.dart';
import 'package:test/test.dart';

const inputs = ['en_US', 'zh_Hant_TW', 'iw-IL', 'sr', 'en-US.UTF-8', 'C'];

void main() {
  test('parse', () {
    for (final input in inputs) {
      final l = Locale.tryParse(input);
      print(l == null
          ? '$input -> null'
          : '$input -> $l | max ${l.maximized} | min ${l.minimized}'
              ' | canon ${l.canonicalized}');
    }
    final same = Locale.parse('iw-IL') == Locale.parse('he-IL');
    print('iw-IL == he-IL: $same');
    expect(() => Locale.parse('en-US.UTF-8'), throwsFormatException);
  });
}
```

Run with `dart test -p vm`, `-p node` and `-p chrome`:

```text
== vm
en_US -> en-US | max en-Latn-US | min en | canon en-US
zh_Hant_TW -> zh-Hant-TW | max zh-Hant-TW | min zh-TW | canon zh-Hant-TW
iw-IL -> iw-IL | max iw-Hebr-IL | min iw | canon he-IL
sr -> sr | max sr-Cyrl-RS | min sr | canon sr
en-US.UTF-8 -> null
C -> null
iw-IL == he-IL: false
+1: All tests passed!
== node
en_US -> en-US | max en-Latn-US | min en | canon en-US
zh_Hant_TW -> zh-Hant-TW | max zh-Hant-TW | min zh-TW | canon zh-Hant-TW
iw-IL -> he-IL | max he-Hebr-IL | min he | canon he-IL
sr -> sr | max sr-Cyrl-RS | min sr | canon sr
en-US.UTF-8 -> null
C -> null
iw-IL == he-IL: true
+1: All tests passed!
== chrome
en_US -> en-US | max en-Latn-US | min en | canon en-US
zh_Hant_TW -> zh-Hant-TW | max zh-Hant-TW | min zh-TW | canon zh-Hant-TW
iw-IL -> he-IL | max he-Hebr-IL | min he | canon he-IL
sr -> sr | max sr-Cyrl-RS | min sr | canon sr
en-US.UTF-8 -> null
C -> null
iw-IL == he-IL: true
+1: All tests passed!
```

Most rows match, and the likely-subtags data agrees (`sr` becomes `sr-Cyrl-RS`, `zh-Hant-TW` minimizes to `zh-TW`). The `iw-IL` row doesn't. `iw` is the old code for Hebrew. The browser's `Intl.Locale` canonicalizes it to `he` as soon as the object is created; Node gives `he-IL` for `new Intl.Locale('iw-IL').toString()` too. ICU4X keeps the tag as you wrote it, and only `canonicalized` changes it. `Locale.==` compares `toLanguageTag()`, so the two locales are equal on the web and not equal on native.

In practice: if you use locales as map keys or compare them with stored values, call `.canonicalized` first. Then both backends give `he-IL`.

Also note that `C` doesn't parse. That matters for the next section.

## 2. Locale.system on Linux

`Locale.system` is the default for every formatter's `locale:` parameter. On native, it starts from `Platform.localeName`. On Linux that comes from the `LANG` environment variable, which holds a POSIX name such as `en_US.UTF-8`. In 1.0.1, the getter tried `Locale.parse(Platform.localeName)` and fell back to `und` (undetermined) on any error. A POSIX name never parses as BCP 47, so on Linux you always got `und`.

1.1.0 adds a converter, `platformLocaleNameToBcp47`, in `lib/src/locale/platform_locale_name.dart`. It drops the codeset, maps glibc modifiers (`@latin` to the `Latn` script, `@euro` to `-u-cu-eur`), handles Windows sort-order suffixes such as `de-DE_phoneb` and Apple keywords such as `@calendar=japanese`, and returns `und` for `C` and `POSIX`. I checked the Linux cases with this script:

```dart
import 'dart:io';

import 'package:intl4x/locale.dart';

void main() {
  print('${Platform.localeName} -> ${Locale.system}');
}
```

Run once per `LANG` value (`LANG=... dart run bin/system.dart`). With 1.0.1:

```text
en_US.UTF-8 -> und
sr_RS.UTF-8@latin -> und
de_DE@euro -> und
C -> und
```

With 1.1.0:

```text
en_US.UTF-8 -> en-US
sr_RS.UTF-8@latin -> sr-Latn-RS
de_DE@euro -> de-DE-u-cu-eur
C -> und
```

This mostly matters for Dart CLIs, servers and Flutter desktop apps on Linux. For Flutter apps, the 1.1.0 docs for `Locale.system` warn that on Android `Platform.localeName` does not reflect the device locale. They recommend passing the locale explicitly from `PlatformDispatcher.instance.locale.toLanguageTag()`. I didn't test Android or the Windows and Apple branches; I only read their code.

In a widget, the locale you usually want is the one from `Localizations`, which may not be the system locale. Flutter's `Locale` and intl4x's `Locale` are different classes with the same name, so import intl4x with a prefix:

```dart
import 'package:flutter/widgets.dart';
import 'package:intl4x/datetime_format.dart' as i4x;
import 'package:intl4x/plural_rules.dart' as i4x;

class CartSummary extends StatelessWidget {
  const CartSummary({super.key, required this.items, required this.updated});

  final int items;
  final DateTime updated;

  @override
  Widget build(BuildContext context) {
    // Flutter's Locale and intl4x's Locale are different types.
    final tag = Localizations.maybeLocaleOf(context)?.toLanguageTag() ?? 'en';
    final locale = i4x.Locale.tryParse(tag) ?? i4x.Locale.parse('und');

    final label = i4x.PluralRules(locale: locale).select(
      items,
      one: '$items item',
      other: '$items items',
      exact: {0: 'Your cart is empty'},
    );
    final date = i4x.DateTimeFormat.yearMonthDay(locale: locale)
        .format(updated);
    return Text('$label · $date', textDirection: TextDirection.ltr);
  }
}
```

The `exact:` argument of `PluralRules.select` is also new in 1.1.0. It is for messages like "=0" in ICU MessageFormat, where a specific number gets its own text instead of its plural category.

## 3. Sign display after rounding

A common UI case is a delta, such as "+3" or "-1", with `SignDisplay.exceptZero` and no decimals. Before 1.1.0, the native backend decided the sign before rounding. So `-0.4` rounded to zero but still kept its minus sign. This is the test (the `real` helper is explained in the next section):

```dart
import 'dart:async';

import 'package:intl4x/number_format.dart';
import 'package:test/test.dart';

T real<T>(T Function() body) =>
    runZoned(body, zoneValues: {#test.allowFormatting: true});

void main() {
  test('sign display after rounding', () {
    final delta = NumberFormat(
      locale: Locale.parse('en-US'),
      signDisplay: SignDisplay.exceptZero,
      digits: const Digits.withFractionDigits(maximum: 0),
    );
    final out = real(() => [-0.4, 0.4, -0.6, 0.0].map(delta.format).join(' '));
    print(out);
  });
}
```

```text
== 1.0.1 vm
-0 +0 -1 0
+1: All tests passed!
== 1.0.1 node
0 0 -1 0
+1: All tests passed!
== 1.1.0 vm
0 0 -1 0
+1: All tests passed!
== 1.1.0 node
0 0 -1 0
+1: All tests passed!
```

With 1.0.1, the same Flutter widget would have shown `-0` on a phone and `0` in a browser. In 1.1.0 both print `0`, which matches what the changelog says ECMA-402 does.

## 4. Your tests see placeholders, not formatted text

This isn't new in 1.1.0, but you need to know it before writing tests against any of the code above. intl4x checks whether it is running inside a `package:test` declarer zone, and `flutter_test` runs its tests inside one too. If it is, most formatters return a placeholder instead of the real result. Here is the widget test for `CartSummary`:

```dart
import 'package:fapp/cart_summary.dart';
import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('empty cart', (tester) async {
    await tester.pumpWidget(
      Localizations(
        locale: const Locale('en', 'US'),
        delegates: const [DefaultWidgetsLocalizations.delegate],
        child: CartSummary(items: 0, updated: DateTime(2026, 12, 26)),
      ),
    );
    debugPrint(tester.widget<Text>(find.byType(Text)).data);
  });
}
```

`flutter test`, then `flutter test --dart-define=intl4x.brittle_i18n_testing=true`:

```text
00:00 +0: empty cart
0 items · 2026-12-26 00:00:00.000//en-US
00:00 +1: All tests passed!
00:00 +0: empty cart
Your cart is empty · 12/26/26
00:00 +1: All tests passed!
```

By default the date formatter returns `DateTime.toString()` plus `//` and the locale. `PluralRules.select` always returns `other`. It even skips the new `exact` map, because the test check comes before the `exact` lookup in `select`. So a test of "empty cart shows the empty message" fails, even though the app shows the message.

The reason is in `lib/src/test_checker.dart`: real output changes with each CLDR data update and differs between browsers and OS versions. So the package keeps it out of ordinary test assertions. There are two ways to opt in:

- The compile-time define `intl4x.brittle_i18n_testing=true`. With `flutter test --dart-define=...` this worked, as shown above. With plain `dart test`, running `dart -Dintl4x.brittle_i18n_testing=true test` still gave placeholders in my run. I didn't find a `dart test` option that passes the define through.
- The zone value `#test.allowFormatting: true`, which is what the `real` helper above uses and what intl4x's own test suite uses. This works in `dart test` on every platform I tried. It isn't in the README, only in a doc comment in `src/`, so treat it as an internal hook that could change.

My suggestion: test your own logic (which locale you pass, which branch you choose) against the placeholders. Turn on real formatting only in golden tests, and accept that those tests will need updating when the CLDR data changes.

## Trade-offs and limits

- **Preview status.** The README promises no breaking changes, but some features are still missing. The README lists compact, percent, unit and currency formatting and some display names as incomplete, and three spots in the 1.1.0 source are marked "Not implemented on native yet". Check the doc comment before you depend on a formatter.
- **Backends still differ.** 1.1.0 fixes several differences (sign display, Linux `Locale.system`, DST-gap and February-29 handling on the web according to the changelog), but the `iw-IL` row above shows that some remain. Output also depends on the browser's `Intl` data on web and on the bundled ICU4X data on native.
- **Build hook download.** By default, native builds download a binary from GitHub. Plan for that in CI and offline builds.
- **Not tested here:** Android, iOS, macOS and Windows devices, Flutter web, and `dart2wasm`. Everything native above ran on Linux x64.

Opinion: for an existing Flutter app built on `package:intl` and `flutter_localizations`, I wouldn't migrate yet. intl4x is a good fit for new pure-Dart code that has to run on both the VM and the web, and for anyone who wants ICU4X data on native. If you adopt it, 1.1.0 is the version to start from.

## Takeaways

- Upgrade to 1.1.0 before parsing locale strings you don't control. `Locale.tryParse` accepts `_` and returns `null` instead of throwing an ICU4X enum.
- Canonicalize before comparing: on native `Locale.parse('iw-IL') != Locale.parse('he-IL')`, but on the web they are equal.
- On Linux, `Locale.system` now converts `LANG` values. In Flutter, pass the locale from `Localizations` or `PlatformDispatcher` instead.
- With `SignDisplay.exceptZero`, values that round to zero now print `0` on every backend.
- In tests, intl4x returns placeholders by default, and `PluralRules.select` always returns `other`. Use `--dart-define=intl4x.brittle_i18n_testing=true` for Flutter golden tests.

## References

- intl4x changelog (1.1.0 and 1.0.x entries): https://pub.dev/packages/intl4x/changelog
- intl4x 1.1.0 on pub.dev (publish date, archive used for source reading): https://pub.dev/packages/intl4x/versions/1.1.0
- intl4x README (backends, preview status, limitations): https://pub.dev/packages/intl4x
- `Locale` API docs: https://pub.dev/documentation/intl4x/latest/locale/Locale-class.html
- `Locale.system` docs (Android note): https://pub.dev/documentation/intl4x/latest/locale/Locale/system.html
- `test_checker.dart` (test detection and opt-ins): https://raw.githubusercontent.com/dart-lang/i18n/main/pkgs/intl4x/lib/src/test_checker.dart
- `platform_locale_name.dart` (POSIX/Windows/Apple conversion): https://raw.githubusercontent.com/dart-lang/i18n/main/pkgs/intl4x/lib/src/locale/platform_locale_name.dart
- icu4x Dart package (build modes, default fetch): https://pub.dev/packages/icu4x
- MDN, `Intl.Locale` (the web backend's locale object): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale
- Flutter release manifest (3.50.4, Dart 3.14.4): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
