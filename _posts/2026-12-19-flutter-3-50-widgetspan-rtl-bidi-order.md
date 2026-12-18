---
title: "Flutter 3.50 puts WidgetSpans in the right place in RTL text: what moved, how to test it, and which workarounds to delete"
tags: [flutter, text-rendering, rtl, widgetspan]
---

If your app shows inline widgets inside text (an icon in a sentence, a badge after a name, a chip in a chat bubble) and you support Arabic, Hebrew, Persian or Urdu, Flutter 3.50 may have moved those widgets. Before 3.50, the text was reordered correctly for right-to-left (RTL) reading, but the inline widgets were not. They were placed in source order, so two icons on the same RTL line could show up swapped. 3.50 fixes this in the text layout engine.

The fix is good news, but it is listed as a breaking change for a reason. Apps that worked around the old bug now apply a correction on top of a layout that is already correct, so their widgets end up in the wrong place again. This post explains what changed, shows the difference with a test you can run on 3.47 and 3.50, and lists the workarounds you should look for and delete.

## Versions used

| Component | Version |
|---|---|
| Flutter stable (after the change) | 3.50.3 (Dart 3.14.3), released 2026-12-10 |
| Flutter stable (before the change) | 3.47.9 (Dart 3.13.7), released 2026-10-29 |
| Web tests | `flutter test --platform chrome`, Chrome for Testing 158 (3.50.3 also with `--wasm`) |
| Machine | Linux x64 |

Both SDKs were installed by cloning the `flutter/flutter` repository at the release tags. Every number below comes from `flutter test` runs. I did not run anything on a phone or in a desktop window.

## Background: placeholders and the bidi algorithm

A `WidgetSpan` is an `InlineSpan` that holds a widget instead of text. When Flutter builds the paragraph, each `WidgetSpan` becomes a *placeholder*: an empty box of a given size that takes up one character position (U+FFFC, the object replacement character) in the text. The engine lays out the paragraph, returns a rectangle for each placeholder, and the framework then positions the child widgets on those rectangles. You can see this in the 3.50.3 source: `RenderParagraph` calls `positionInlineChildren(_textPainter.inlinePlaceholderBoxes!)`, and `RenderEditable` does the same thing for text fields.

Text layout itself is done by Skia's SkParagraph module, which the engine wraps in its `txt` library. For mixed-direction text, SkParagraph runs the Unicode Bidirectional Algorithm. It splits each line into runs, gives each run a bidi level, and then reorders the runs into *visual* order. In a sentence like "Hi אבג ‹icon› דהו ‹icon› זחט end", the Hebrew part between the English words is one RTL run. It is drawn from right to left, so the first icon in the source ends up to the *right* of the second one.

## What was wrong before 3.50

The breaking-change page sums it up: "Skia's paragraph layout previously placed inline widget placeholders in source order, even when the surrounding text was visually reordered."

The Skia change that fixed it (CL 1366676, "[skparagraph] Fix bidirectional placeholder layout", merged on 2026-10-05) shows exactly how. In `TextLine.cpp`, the old code built the visual run order with the bidi algorithm. Then, for each slot in that order that held a placeholder, it put in the *next placeholder in source order*. A comment in the removed code explained why: "The API does not provide a way to indicate that a placeholder position was moved due to bidi reordering." Text runs were reordered, but placeholders were not.

Two things follow from this, and both match what I measured:

- **Only some lines were affected.** If the visual order of the placeholders on a line matches their source order, the substitution changes nothing. That covers a line with only one inline widget, and LTR text where no placeholder is inside an RTL run. I checked both cases on 3.47.9 and 3.50.3, and the positions were the same.
- **The bug was limited to one line.** The substitution happened line by line, so a widget never jumped to another line. Widgets swapped places within their line.

The new code uses the bidi order for placeholders too. It still returns the placeholder boxes in the order the placeholders were added to the builder. The updated doc comment in `Paragraph.h` says the boxes come back "in the order they were added to the builder, regardless of their visual order after bidirectional text layout." This matters for Flutter: `RenderParagraph` matches box `i` to child `i`. The Dart API (`Paragraph.getBoxesForPlaceholders`) already promised this order. Only the coordinates inside the boxes changed. As the docs put it, "No public API signatures changed."

The same CL also changes hit testing on placeholders ("Translate placeholder glyph positions from their shaping origin to the visual run position when hit testing, avoiding a duplicated offset"). You can see this in the test below.

I checked which SDKs contain the fix. Flutter 3.47.9's `DEPS` pins Skia at `8df24be…`, where `TextLine.cpp` still has the `placeholdersInOriginalOrder` substitution. Flutter 3.50.3 pins `0e5d8d1…`, where it is gone. The breaking-change page says the change landed in 3.50.0-0.1.pre.

## A test that shows the change

The test below uses only `package:flutter/widgets.dart`, so it works with or without the new `material_ui` package. It uses the fact that the default font in `flutter test` draws every character as a square one font size wide. Hebrew letters work too, and the bidi algorithm still treats them as RTL. Save it as `test/widgetspan_bidi_test.dart` in any Flutter project:

```dart
import 'dart:ui' as ui;

import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';

// In `flutter test`, the default test font draws every character as a
// square one font size wide. At fontSize 10, each character is 10 px.
const TextStyle style = TextStyle(fontSize: 10);

/// A 10 px tall inline widget we can find by its key.
Widget chip(String id, double width) =>
    SizedBox(key: ValueKey<String>(id), width: width, height: 10);

/// Lays out [spans] in a 400 px wide paragraph and returns the left edge
/// of each chip, in the order of [ids].
Future<List<double>> chipLefts(
  WidgetTester tester, {
  required TextDirection direction,
  required List<InlineSpan> spans,
  required List<String> ids,
}) async {
  await tester.pumpWidget(
    Directionality(
      textDirection: direction,
      child: Align(
        alignment: Alignment.topLeft,
        child: SizedBox(
          width: 400,
          child: Text.rich(TextSpan(style: style, children: spans)),
        ),
      ),
    ),
  );
  return [
    for (final id in ids) tester.getTopLeft(find.byKey(ValueKey<String>(id))).dx,
  ];
}

void main() {
  testWidgets('RTL text: the first WidgetSpan is the rightmost one',
      (tester) async {
    final lefts = await chipLefts(
      tester,
      direction: TextDirection.rtl,
      spans: [
        const TextSpan(text: 'שלום '),
        WidgetSpan(child: chip('a', 20)),
        const TextSpan(text: ' עולם '),
        WidgetSpan(child: chip('b', 40)),
      ],
      ids: ['a', 'b'],
    );
    print('RTL paragraph:        a=${lefts[0]}, b=${lefts[1]}');
    expect(lefts[0], greaterThan(lefts[1]));
  });

  testWidgets('LTR text with a Hebrew phrase: chips follow the phrase',
      (tester) async {
    final lefts = await chipLefts(
      tester,
      direction: TextDirection.ltr,
      spans: [
        const TextSpan(text: 'Hi אבג '),
        WidgetSpan(child: chip('a', 20)),
        const TextSpan(text: ' דהו '),
        WidgetSpan(child: chip('b', 40)),
        const TextSpan(text: ' זחט end'),
      ],
      ids: ['a', 'b'],
    );
    print('LTR + Hebrew phrase:  a=${lefts[0]}, b=${lefts[1]}');
    expect(lefts[0], greaterThan(lefts[1]));
  });

  testWidgets('the old "reverse the spans for RTL" workaround now backfires',
      (tester) async {
    List<InlineSpan> badges(List<Widget> icons, TextDirection direction) {
      final spans = [for (final icon in icons) WidgetSpan(child: icon)];
      // Old workaround for flutter/flutter#54400. Remove it on 3.50+.
      return direction == TextDirection.rtl ? spans.reversed.toList() : spans;
    }

    final lefts = await chipLefts(
      tester,
      direction: TextDirection.rtl,
      spans: badges(
        [chip('first', 30), chip('second', 50), chip('third', 70)],
        TextDirection.rtl,
      ),
      ids: ['first', 'second', 'third'],
    );
    print('reversed workaround:  first=${lefts[0]}, second=${lefts[1]}, '
        'third=${lefts[2]}');
    // In RTL, "first" should be on the right. With the workaround it is not.
    expect(lefts[0], lessThan(lefts[2]));
  });

  test('TextPainter: boxes stay in span order, coordinates are visual', () {
    final painter = TextPainter(
      textDirection: TextDirection.rtl,
      text: TextSpan(style: style, children: [
        const TextSpan(text: 'Hi אבג '), // offsets 0..6
        WidgetSpan(child: chip('a', 20)), // offset 7
        const TextSpan(text: ' דהו '), // offsets 8..12
        WidgetSpan(child: chip('b', 40)), // offset 13
        const TextSpan(text: ' זחט end'),
      ]),
    )
      ..setPlaceholderDimensions(const [
        PlaceholderDimensions(
            size: Size(20, 10), alignment: ui.PlaceholderAlignment.middle),
        PlaceholderDimensions(
            size: Size(40, 10), alignment: ui.PlaceholderAlignment.middle),
      ])
      ..layout(maxWidth: 400);

    final boxes = painter.inlinePlaceholderBoxes!;
    for (final (i, box) in boxes.indexed) {
      final rightHalf = painter.getPositionForOffset(Offset(box.right - 2, 5));
      print('box $i: ${box.left}..${box.right}, '
          'tap near right edge -> offset ${rightHalf.offset}');
    }
    // Index 0 is still the first WidgetSpan (20 px wide), even though
    // it is drawn to the right of the second one.
    expect(boxes[0].right - boxes[0].left, 20);
    expect(boxes[0].left, greaterThan(boxes[1].left));
    painter.dispose();
  });
}
```

Output on **Flutter 3.50.3** (native test runner; Chrome and Chrome `--wasm` print the same values):

```text
RTL paragraph:        a=330.0, b=230.0
LTR + Hebrew phrase:  a=160.0, b=70.0
reversed workaround:  first=250.0, second=280.0, third=330.0
box 0: 170.0..190.0, tap near right edge -> offset 7
box 1: 80.0..120.0, tap near right edge -> offset 13
00:00 +4: All tests passed!
```

Output on **Flutter 3.47.9** (all four tests fail, which is the point):

```text
RTL paragraph:        a=230.0, b=310.0
LTR + Hebrew phrase:  a=70.0, b=140.0
reversed workaround:  first=370.0, second=320.0, third=250.0
box 0: 80.0..100.0, tap near right edge -> offset 8
box 1: 150.0..190.0, tap near right edge -> offset 14
00:00 +0 -4: Some tests failed.
```

Here is what each case shows:

- **RTL paragraph.** Read from the right: `שלום`, then chip `a`, then `עולם`, then chip `b`. On 3.50.3, `a` starts at 330, right after the first 50 px word, and `b` sits at the far left. On 3.47.9 the two chips trade places: `a` is on the left.
- **LTR text with a Hebrew phrase.** This is the case that is easy to miss in review. The paragraph is LTR, but both chips are between Hebrew letters, so the bidi algorithm puts them in the same RTL run as the Hebrew text. On 3.50.3, `a` ends up to the right of `b`. On 3.47.9 they are in source order, which reads wrong to a Hebrew reader. A UI that is "LTR with some user-generated Hebrew" can be affected even if you never set `TextDirection.rtl`.
- **The reversed-spans workaround.** On 3.47.9, reversing the spans for RTL made the result look right (`first` at 370, the far right). On 3.50.3 the same code puts `first` on the left. If you shipped this workaround, upgrading to 3.50 flips your widgets back.
- **TextPainter.** `inlinePlaceholderBoxes` still lists the 20 px box first on both versions. The order of the list did not change, only the x-coordinates. On 3.50.3, a hit test (`getPositionForOffset`) near the right edge of each widget resolves to the offset *before* it (7 and 13). That is correct for an RTL run, where the right edge is the logical start. On 3.47.9 the same point resolved to the offset after the widget (8 and 14). That is the hit-testing part of the Skia CL. You will notice it if you place the caret or start a selection by tapping next to inline widgets.

## Workarounds to look for and delete

The migration guide lists three patterns. Here is what each one looks like in practice, with a `grep` you can use as a starting point:

1. **Reversing the source order of `WidgetSpan`s for RTL.** Look for `.reversed` near `WidgetSpan` or `TextSpan(children:`, and for `TextDirection.rtl` checks inside span builders. Keep spans in logical (reading) order and let the layout place them.
2. **Moving widgets with `Transform.translate` or `GlobalKey` measurements.** The docs' example is a `WidgetSpan` whose child is wrapped in `Transform.translate(offset: rtlSwapOffset, ...)`. Remove the wrapper *and* the code that computed the offset. Search for `Transform.translate` and `localToGlobal` inside widgets that build rich text.
3. **Mirroring placeholder x-coordinates in custom layout code.** If you call `TextPainter.inlinePlaceholderBoxes` or `Paragraph.getBoxesForPlaceholders` yourself (custom `RenderBox`es, chat bubbles, mention highlighting), and you flip `left`/`right` for RTL, stop. Use the coordinates as they are returned.

```bash
grep -rnE "reversed|Transform\.translate|inlinePlaceholderBoxes|getBoxesForPlaceholders" lib/ \
  | grep -iE "span|rtl|placeholder|translate"
```

This only finds candidates. Look at each match before you delete anything.

Then update your tests. Golden files taken with RTL or mixed-direction text and two or more inline widgets on a line will change. The docs also say to check wrapped lines. Position-based tests like the ones above are a useful addition. They compare chip positions instead of pixels, so they don't depend on fonts and work on both native and web test runners.

## Trade-offs and limits

- **If you support Flutter versions before and after 3.50**, for example in a package, the same workaround can't be right on both. A workaround that fixes 3.47 breaks 3.50, and the other way round. The simplest choice is to drop the workaround and require Flutter 3.50 (raise the `flutter` lower bound in `environment`). If you can't, document that RTL inline widgets may be swapped on older SDKs.
- **Text fields are affected too.** `RenderEditable` positions inline children from the same placeholder boxes. I did not test a `TextField` with inline widgets separately, so verify it if you build editors with embedded widgets.
- **Web.** The test above gives the same numbers on 3.50.3 with `flutter test --platform chrome` (CanvasKit) and with `--wasm`. On 3.47.9 the web runner shows the old order, the same as native. I did not test real browsers outside the test runner.
- **What I did not test:** real devices, iOS/Android/desktop windows, Impeller-specific output (text layout is done by SkParagraph before rendering, but I did not check the drawing), Arabic shaping with real fonts, or inline widgets that wrap across lines.

## Takeaways

1. Since Flutter 3.50, `WidgetSpan`s in RTL and mixed-direction text follow the Unicode bidi visual order. Before 3.50, they were placed in source order, so they could swap places on the same line.
2. Only lines with two or more inline widgets whose visual order differs from source order were affected. That includes LTR text that contains an RTL phrase with widgets in it.
3. The order of `inlinePlaceholderBoxes` and `getBoxesForPlaceholders` did not change: box `i` still belongs to span `i`. Only the coordinates are fixed. Hit testing on inline widgets in RTL runs also resolves to the correct side.
4. Delete workarounds: reversed span lists, `Transform.translate` offsets and mirrored placeholder coordinates. Otherwise 3.50 puts your widgets in the wrong place again.
5. Add a position-based test like the one above. It fails on 3.47 and passes on 3.50, so it protects you from regressions in both directions.

## References

- Breaking change: "WidgetSpan order in right-to-left text": https://docs.flutter.dev/release/breaking-changes/widgetspan-rtl-bidi-order
- Breaking changes index (Released in Flutter 3.50): https://docs.flutter.dev/release/breaking-changes
- What's new in Flutter 3.50 (Nov 11, 2026): https://flutter.dev/blog/whats-new-in-flutter-3-50
- Skia CL 1366676, "[skparagraph] Fix bidirectional placeholder layout": https://skia-review.googlesource.com/c/skia/+/1366676
- Flutter issue #54400 (linked from the breaking-change page and the Skia CL): https://github.com/flutter/flutter/issues/54400
- `Paragraph.getBoxesForPlaceholders` API reference: https://api.flutter.dev/flutter/dart-ui/Paragraph/getBoxesForPlaceholders.html
- `TextPainter.inlinePlaceholderBoxes` API reference: https://api.flutter.dev/flutter/painting/TextPainter/inlinePlaceholderBoxes.html
- `WidgetSpan` API reference: https://api.flutter.dev/flutter/widgets/WidgetSpan-class.html
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
