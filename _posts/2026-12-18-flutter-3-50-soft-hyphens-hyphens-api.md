---
title: "Flutter 3.50 now draws soft hyphens: what changed, three 3.50 bugs, and when to use Hyphens.hidden"
tags: [flutter, text-rendering, hyphens, migration]
---

Flutter 3.50 (stable since November 11, 2026) changed how one invisible character is drawn. Lines could already break at a soft hyphen (U+00AD), but the hyphen was never shown, so the broken word looked cut off. On native platforms Flutter now draws a `-` at that break. A new `Hyphens` enum lets you turn this off.

Most apps will never notice. But if your strings come from a CMS, a translation file, or a hyphenation tool, they may contain U+00AD. Then the change can move pixels: golden tests fail, `TextWidthBasis.longestLine` sizes grow, and in 3.50 there are three known bugs. This post explains the change, shows the bugs in a test you can run, and explains what to do on stable today.

## Versions used

| Component | Version |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), released 2026-12-10 |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta), released 2026-12-12 |
| Web tests | `flutter test --platform chrome` (JS and `--wasm`), Chrome for Testing 158 |
| Machine | Linux x64 |

Every number in this post comes from `flutter test` runs with these SDKs. I did not run anything on a phone or a desktop window.

## Background: what a soft hyphen is

U+00AD SOFT HYPHEN marks a place where a word may be split. In Dart you write it as `'\u00AD'`. HTML has `&shy;` for it. When the line doesn't break there, the character is invisible. When the line does break there, typesetting rules say a hyphen should appear at the end of the line.

Before 3.50, Flutter did the first part (break there) but not the second (draw the hyphen). The breaking-change page says it directly: "Flutter already broke lines at soft hyphens, but never drew the hyphen, so broken words looked cut off."

Note that this is not automatic hyphenation. The `Hyphens` docs say the setting "does not change where lines break, since Flutter always treats U+00AD as a line-break opportunity." Flutter only uses soft hyphens that are already in your text. It does not add any.

## What changed in 3.50

The change came in PR #185152, "Support soft hyphen (U+00AD) rendering with a Hyphens API", and it has its own breaking-change page. Here is the API:

- `dart:ui` has a new `enum Hyphens { manual, hidden }`. `manual` draws a hyphen glyph at the end of a line that breaks on a soft hyphen. `hidden` draws nothing, but the line still breaks there.
- `Text`, `Text.rich`, `RichText`, `TextPainter`, `RenderParagraph` and `ui.ParagraphStyle` have a `hyphens` parameter. The default is `Hyphens.manual`, so the new rendering is on unless you opt out.
- `TextStyle.getParagraphStyle` has a new optional `Hyphens? hyphens` parameter.

Some limits that are easy to miss:

- **Web is excluded in 3.50.** In the 3.50.3 source, the `TextPainter.hyphens` docs say: "Not yet supported on the web, where the hyphen glyph is never rendered."
- **Editable text can't opt out.** The breaking-change page says widgets built on `EditableText`, such as `TextField` and `SelectableText`, also draw the hyphen but "don't have a `hyphens` parameter yet."
- **There is no inherited setting.** In 3.50.3, `DefaultTextStyle` has no `hyphens` field. `Text` uses `hyphens ?? Hyphens.manual`, so you must set it on each widget.

## Three bugs in 3.50, shown in a test

The breaking-change page lists three known issues in 3.50:

1. The hyphen "can appear where a line doesn't break at the soft hyphen, such as at the end of the text or before a space or line break."
2. It "can extend slightly past the width of the paragraph." The fixed version breaks the line earlier instead.
3. It "isn't highlighted when the text is selected."

The test below lays out three strings with both `Hyphens` values. In `flutter test`, the default font draws every glyph, including `-`, as a square one font-size wide, so the numbers are easy to read. Save it as `test/soft_hyphen_test.dart` in any Flutter project:

```dart
import 'dart:ui' as ui;

import 'package:flutter/painting.dart';
import 'package:flutter_test/flutter_test.dart';

// In `flutter test`, the default font draws every glyph, including '-',
// as a square one font size wide. At fontSize 10, each character is 10 px.
const style = TextStyle(fontSize: 10);

String describe(String text, double maxWidth, Hyphens hyphens) {
  final painter = TextPainter(
    text: TextSpan(text: text, style: style),
    textDirection: TextDirection.ltr,
    hyphens: hyphens,
  )..layout(maxWidth: maxWidth);
  final lines = painter.computeLineMetrics().length;
  // Paragraph.longestLine is not clamped to the layout width.
  final builder =
      ui.ParagraphBuilder(style.getParagraphStyle(hyphens: hyphens))
        ..pushStyle(style.getTextStyle())
        ..addText(text);
  final paragraph = builder.build()
    ..layout(ui.ParagraphConstraints(width: maxWidth));
  final selection = painter.getBoxesForSelection(
    TextSelection(baseOffset: 0, extentOffset: text.length),
  );
  final result =
      '${hyphens.name.padRight(6)} lines=$lines '
      'longestLine=${paragraph.longestLine} '
      'firstLineSelectionRight=${selection.first.right}';
  painter.dispose();
  paragraph.dispose();
  return result;
}

void main() {
  test('soft hyphen layout', () {
    // "inter-" is 6 characters = 60 px, so the line breaks at the soft hyphen.
    for (final h in Hyphens.values) {
      print('wrap       ${describe('inter\u00ADnet', 61, h)}');
    }
    // "go inter" is 8 characters = 80 px, so it just fits in 81 px.
    for (final h in Hyphens.values) {
      print('fit-check  ${describe('go inter\u00ADnet', 81, h)}');
    }
    // A soft hyphen followed by a hard line break.
    for (final h in Hyphens.values) {
      print('before-\\n  ${describe('ab\u00AD\ncd', 500, h)}');
    }
  });
}
```

Output on **Flutter 3.50.3 stable** (native test runner):

```text
wrap       manual lines=2 longestLine=60.0 firstLineSelectionRight=50.0
wrap       hidden lines=2 longestLine=50.0 firstLineSelectionRight=50.0
fit-check  manual lines=2 longestLine=90.0 firstLineSelectionRight=80.0
fit-check  hidden lines=2 longestLine=80.0 firstLineSelectionRight=80.0
before-\n  manual lines=2 longestLine=30.0 firstLineSelectionRight=30.0
before-\n  hidden lines=2 longestLine=20.0 firstLineSelectionRight=20.0
00:00 +1: All tests passed!
```

Output on **Flutter 3.52.0-0.1.pre beta**:

```text
wrap       manual lines=2 longestLine=60.0 firstLineSelectionRight=60.0
wrap       hidden lines=2 longestLine=50.0 firstLineSelectionRight=50.0
fit-check  manual lines=2 longestLine=80.0 firstLineSelectionRight=30.0
fit-check  hidden lines=2 longestLine=80.0 firstLineSelectionRight=80.0
before-\n  manual lines=2 longestLine=20.0 firstLineSelectionRight=20.0
before-\n  hidden lines=2 longestLine=20.0 firstLineSelectionRight=20.0
+1: All tests passed!
```

Here is what each case shows:

- **`wrap`: the feature itself.** With `manual`, the first line is `inter-`, so `longestLine` grows from 50 to 60. This is the change that can break goldens and widen `TextWidthBasis.longestLine` layouts. On 3.50.3 the selection box still ends at 50: the hyphen is drawn but not selected (bug 3). On the beta, the selection includes it (60).
- **`fit-check`: overflow (bug 2).** `go inter` fits in 81 px, but `go inter-` needs 90. On 3.50.3 the line keeps the break and the hyphen sticks out: `longestLine=90.0` in an 81 px box. On the beta, the line breaks after `go` instead. The first line's selection ends at 30 (`go` plus the space), and `internet` fits on line two.
- **`before-\n`: a stray hyphen (bug 1).** There is a hard line break right after the soft hyphen, so the line does not break at the soft hyphen. On 3.50.3 a hyphen is drawn anyway (30 instead of 20). The beta draws nothing. For the other cases the docs mention (end of text, before a space), I could not reproduce the stray hyphen with this font or with Roboto.

I also rendered the strings to images with Roboto loaded through `FontLoader`. The pixel results matched the numbers above: on 3.50.3 the hyphen's ink went about 3.6 px past a 68.4 px layout width in the `fit-check` case, and the beta moved the break.

### Why the beta behaves differently

Flutter's text layout on native platforms uses Skia's SkParagraph. The beta's git history has Skia rolls with matching fixes, none of which are in 3.50.3: "[skparagraph] Only render a soft hyphen where the line breaks at it" (rolled October 14, 2026), "Include the rendered soft hyphen in getRectsForRange" (October 20), and "Reserve room for the hyphen at soft hyphen line breaks" (October 21). The breaking-change page says only that "a later release fixes" the issues. Linking them to these commits is my own reading of the commit log, and it matches the test output.

### The web

I ran the same test with `flutter test --platform chrome`, as a JS build and with `--wasm`. On 3.50.3 `manual` and `hidden` gave identical numbers in every case (for example `wrap manual ... longestLine=50`). That matches the docs: no hyphen on the web in 3.50. On the beta, both web builds printed the same values as the native beta run above. The beta contains "[web] Render soft hyphens on Skwasm" (#193850) and "[web] Render soft hyphens on CanvasKit" (#194339). So when this ships to stable, web apps will see the same change, and the docs warn that they "might need the same updates at that point."

## The compile break: overriding `getParagraphStyle`

Dart does not let an override drop a named parameter that the overridden method has. Any class that overrides `TextStyle.getParagraphStyle` (usually a test double or a proxy) stops compiling. With the pre-3.50 parameter list, `flutter analyze` on 3.50.3 reports (shortened here; the real message lists both full function types):

```text
error • 'TrackedTextStyle.getParagraphStyle' ('ParagraphStyle Function({...})') isn't a valid override of 'TextStyle.getParagraphStyle' ('ParagraphStyle Function({..., Hyphens? hyphens, ...})') • lib/tracked_style.dart:13:21 • invalid_override
```

Here is the fixed version. It accepts `hyphens` and passes it on:

```dart
import 'dart:ui' as ui;

import 'package:flutter/painting.dart';

/// A TextStyle test double that records the hyphens value each
/// getParagraphStyle call receives.
class TrackedTextStyle extends TextStyle {
  TrackedTextStyle({super.fontSize});

  final List<ui.Hyphens?> seenHyphens = [];

  @override
  ui.ParagraphStyle getParagraphStyle({
    TextAlign? textAlign,
    TextDirection? textDirection,
    TextScaler textScaler = TextScaler.noScaling,
    String? ellipsis,
    int? maxLines,
    ui.TextHeightBehavior? textHeightBehavior,
    ui.Hyphens? hyphens, // New in Flutter 3.50.
    Locale? locale,
    String? fontFamily,
    double? fontSize,
    FontWeight? fontWeight,
    FontStyle? fontStyle,
    double? height,
    StrutStyle? strutStyle,
  }) {
    seenHyphens.add(hyphens);
    return super.getParagraphStyle(
      textAlign: textAlign,
      textDirection: textDirection,
      textScaler: textScaler,
      ellipsis: ellipsis,
      maxLines: maxLines,
      textHeightBehavior: textHeightBehavior,
      hyphens: hyphens, // Forward it, or the setting is lost.
      locale: locale,
      fontFamily: fontFamily,
      fontSize: fontSize,
      fontWeight: fontWeight,
      fontStyle: fontStyle,
      height: height,
      strutStyle: strutStyle,
    );
  }
}
```

The comment "or the setting is lost" is true. I tried a variant that accepted `hyphens` but didn't forward it. With `hyphens: Hyphens.hidden` on the `TextPainter`, the beta still drew and selected the hyphen (first-line selection 60 instead of 50). That fits the docs: if your override forwards to another `getParagraphStyle`, pass `hyphens` through. If it builds the style some other way, you can accept the parameter and ignore it.

There is one trap when testing this. `Text` merges your style with `DefaultTextStyle`, which creates a plain `TextStyle`, so a subclass passed to `Text` is never called. Put it on the root `TextSpan` of a `RichText` (or a `TextPainter`). A widget test doing that, with `RichText(hyphens: Hyphens.hidden, ...)`, saw only `Hyphens.hidden` in `seenHyphens` on both SDKs.

## What to do on 3.50 stable

**1. Find out if you have soft hyphens at all.** If no string in your app contains U+00AD, nothing in this post affects you. They can hide in ARB files as a literal character that you can't see, or as a `\u00AD` escape. This finds both forms (tested with GNU grep 3.11):

```bash
LC_ALL=C grep -rnP '\xC2\xAD|\\u00[Aa][Dd]' lib/
```

Also check server-provided text. `&shy;` from HTML content becomes U+00AD once decoded.

**2. Keep `manual` for long-form text.** In articles, descriptions and help pages, the visible hyphen is the fix you wanted. Wide paragraphs rarely hit the overflow case.

**3. Use `hidden` where space is tight.** Buttons, chips, tabs, table cells and fixed-width badges are where bug 2 (overflow) is most likely. Since `DefaultTextStyle` can't carry the setting, put it in a small widget:

```dart
import 'package:flutter/widgets.dart';

/// Single-line labels (buttons, chips, table cells) where a drawn soft
/// hyphen could overflow on Flutter 3.50. DefaultTextStyle has no
/// hyphens setting, so a small wrapper keeps the choice in one place.
class LabelText extends StatelessWidget {
  const LabelText(this.data, {super.key});

  final String data;

  @override
  Widget build(BuildContext context) {
    return Text(
      data,
      maxLines: 1,
      overflow: TextOverflow.ellipsis,
      hyphens: Hyphens.hidden,
    );
  }
}

/// EditableText-based widgets (TextField, SelectableText) draw the hyphen
/// and have no hyphens parameter in 3.50. If you don't want it there,
/// remove U+00AD from the text you put in the controller.
String withoutSoftHyphens(String text) => text.replaceAll('\u00AD', '');
```

A widget test confirmed that the `RenderParagraph` under `LabelText` has `hyphens == Hyphens.hidden` on both SDKs. `flutter analyze` reported no errors or warnings (only `avoid_print` infos in the test file above). Note that `withoutSoftHyphens` also removes the break opportunity, so long words in a text field will wrap differently. Use it only where that's acceptable.

**4. Update goldens on purpose.** If a golden diff shows new hyphens, accept it only after checking the text is meant to be hyphenated. Re-check when you upgrade to the release that contains the fixes, because the overflow fix moves line breaks.

**5. Plan for the web.** Web apps on 3.50 see no change. They get the new rendering in a later release, and on the beta it already behaves like native.

## Trade-offs and limits

- **`manual` is the right default, but in 3.50 it has bugs.** Turning on `hidden` everywhere goes back to the old look ("cut-off" words) in exchange for predictable widths. A middle ground is `hidden` only in tight single-line widgets.
- **No custom hyphen character in the framework yet.** The 3.52 beta adds `ParagraphStyle.hyphenCharacter` to `dart:ui` (#195345; "If null, a hyphen-minus ("-") is drawn"). In that beta, `Text` and `TextPainter` don't expose it.
- **What I didn't test:** real devices, iOS or Android text rendering, Impeller-specific output, right-to-left scripts, and justified text (the beta also has a Skia fix titled "Leave room for the soft hyphen when justifying"). The test-font numbers show layout, not how the glyph looks.

## Takeaways

1. Since Flutter 3.50, a line break at U+00AD draws a visible hyphen on native platforms. `Hyphens.manual` is the default, and `Hyphens.hidden` brings back the old look.
2. The setting exists on `Text`, `RichText`, `TextPainter` and `ParagraphStyle`, but not on `DefaultTextStyle` or `EditableText`-based widgets.
3. In 3.50.3 the hyphen can overflow the paragraph width, show up before a hard line break, and be left out of selection boxes. The 3.52 beta fixes all three in my tests.
4. Overrides of `TextStyle.getParagraphStyle` must add `Hyphens? hyphens` and should forward it.
5. The web doesn't draw the hyphen in 3.50. The 3.52 beta does, on both CanvasKit and Wasm builds.

## References

- Breaking change: "Soft hyphens render at line breaks": https://docs.flutter.dev/release/breaking-changes/soft-hyphen-rendering
- Breaking changes index (Released in Flutter 3.50): https://docs.flutter.dev/release/breaking-changes
- What's new in Flutter 3.50 (Nov 11, 2026): https://flutter.dev/blog/whats-new-in-flutter-3-50
- Flutter 3.50.0 release notes: https://docs.flutter.dev/release/release-notes/release-notes-3.50.0
- `Hyphens` API reference: https://api.flutter.dev/flutter/dart-ui/Hyphens.html
- `TextStyle.getParagraphStyle` API reference: https://api.flutter.dev/flutter/painting/TextStyle/getParagraphStyle.html
- `TextPainter` API reference: https://api.flutter.dev/flutter/painting/TextPainter-class.html
- PR #185152, "Support soft hyphen (U+00AD) rendering with a Hyphens API": https://github.com/flutter/flutter/pull/185152
- PR #193850, "[web] Render soft hyphens on Skwasm": https://github.com/flutter/flutter/pull/193850
- PR #194339, "[web] Render soft hyphens on CanvasKit": https://github.com/flutter/flutter/pull/194339
- Skia roll with "Only render a soft hyphen where the line breaks at it": https://github.com/flutter/flutter/commit/bc09bcd643d4dc83ba0801e0d5dd56103a6d0644
- Skia roll with "Include the rendered soft hyphen in getRectsForRange": https://github.com/flutter/flutter/commit/837cfd12e6bf6b0504a363c7df6ca7e2f677f303
- Skia roll with "Reserve room for the hyphen at soft hyphen line breaks": https://github.com/flutter/flutter/commit/1b3c6d8c828e2465f64fe7eda7b196f76c1953f9
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
