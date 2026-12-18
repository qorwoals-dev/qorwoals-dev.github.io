---
title: "Flutter 3.50은 RTL 텍스트 속 WidgetSpan을 제자리에 놓는다: 무엇이 움직였고, 어떻게 테스트하고, 어떤 우회 코드를 지워야 하나"
tags: [flutter, text-rendering, rtl, widgetspan]
english_post: /blog/flutter-3-50-widgetspan-rtl-bidi-order/
---

텍스트 안에 위젯을 넣는 앱이 많습니다. 문장 속 아이콘, 이름 뒤에 붙는 배지, 채팅 말풍선 속 칩 같은 것들입니다. 이런 앱이 아랍어, 히브리어, 페르시아어, 우르두어를 지원한다면 Flutter 3.50에서 그 위젯들의 위치가 바뀌었을 수 있습니다. 3.50 이전에는 텍스트는 오른쪽에서 왼쪽으로(RTL) 읽히도록 제대로 재배치됐지만, 인라인 위젯은 그렇지 않았습니다. 위젯은 소스 순서대로 놓였기 때문에, 같은 RTL 줄에 있는 아이콘 두 개가 서로 자리를 바꿔 나타날 수 있었습니다. 3.50은 이 문제를 텍스트 레이아웃 엔진에서 고쳤습니다.

반가운 수정이지만, breaking change로 분류된 데는 이유가 있습니다. 예전 버그를 우회하던 앱은 이제 이미 올바른 레이아웃 위에 보정을 한 번 더 하는 셈이라서, 위젯이 다시 엉뚱한 자리로 갑니다. 이 글에서는 무엇이 바뀌었는지 설명하고, 3.47과 3.50에서 직접 돌려 볼 수 있는 테스트로 차이를 보여 드리고, 찾아서 지워야 할 우회 코드를 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter stable (변경 후) | 3.50.3 (Dart 3.14.3), 2026-12-10 릴리스 |
| Flutter stable (변경 전) | 3.47.9 (Dart 3.13.7), 2026-10-29 릴리스 |
| 웹 테스트 | `flutter test --platform chrome`, Chrome for Testing 158 (3.50.3은 `--wasm`도 실행) |
| 머신 | Linux x64 |

두 SDK 모두 `flutter/flutter` 저장소를 릴리스 태그로 clone해서 설치했습니다. 아래의 숫자는 모두 `flutter test` 실행 결과입니다. 실제 폰이나 데스크톱 창에서는 실행하지 않았습니다.

## 배경: placeholder와 bidi 알고리즘

`WidgetSpan`은 텍스트 대신 위젯을 담는 `InlineSpan`입니다. Flutter가 문단을 만들 때 각 `WidgetSpan`은 *placeholder*가 됩니다. placeholder는 정해진 크기의 빈 상자로, 텍스트 안에서 문자 한 자리(U+FFFC, object replacement character)를 차지합니다. 엔진이 문단을 레이아웃해서 placeholder마다 사각형을 돌려주면, 프레임워크가 그 사각형 위에 자식 위젯을 배치합니다. 3.50.3 소스에서도 확인할 수 있습니다. `RenderParagraph`는 `positionInlineChildren(_textPainter.inlinePlaceholderBoxes!)`를 호출하고, 텍스트 필드에서는 `RenderEditable`이 같은 일을 합니다.

텍스트 레이아웃 자체는 Skia의 SkParagraph 모듈이 맡고, 엔진은 이를 `txt` 라이브러리로 감싸서 씁니다. 방향이 섞인 텍스트에서 SkParagraph는 유니코드 양방향 알고리즘(Unicode Bidirectional Algorithm)을 실행합니다. 각 줄을 run으로 나누고, run마다 bidi 레벨을 매긴 다음, run들을 *시각적* 순서로 재배치합니다. "Hi אבג ‹아이콘› דהו ‹아이콘› זחט end" 같은 문장이라면, 영어 단어 사이의 히브리어 부분이 하나의 RTL run이 됩니다. 이 run은 오른쪽에서 왼쪽으로 그려지므로, 소스에서 첫 번째인 아이콘이 두 번째 아이콘의 *오른쪽*에 놓입니다.

## 3.50 이전에는 무엇이 잘못됐나

breaking change 페이지는 이렇게 요약합니다. "Skia's paragraph layout previously placed inline widget placeholders in source order, even when the surrounding text was visually reordered."

이를 고친 Skia 변경(CL 1366676, "[skparagraph] Fix bidirectional placeholder layout", 2026-10-05 머지)을 보면 정확히 어떻게 동작했는지 알 수 있습니다. 예전 `TextLine.cpp`는 bidi 알고리즘으로 시각적 run 순서를 만든 뒤, 그 순서에서 placeholder가 있는 칸마다 *소스 순서상 다음 placeholder*를 끼워 넣었습니다. 삭제된 코드의 주석이 그 이유를 설명합니다. "The API does not provide a way to indicate that a placeholder position was moved due to bidi reordering." 텍스트 run은 재배치됐지만 placeholder는 재배치되지 않았던 겁니다.

여기서 두 가지가 따라 나오고, 둘 다 제가 측정한 결과와 맞습니다.

- **일부 줄만 영향을 받았습니다.** 한 줄에 있는 placeholder의 시각적 순서가 소스 순서와 같다면, 끼워 넣기를 해도 달라지는 게 없습니다. 인라인 위젯이 하나뿐인 줄, 그리고 RTL run 안에 placeholder가 없는 LTR 텍스트가 여기에 해당합니다. 두 경우 모두 3.47.9와 3.50.3에서 확인했고, 위치가 같았습니다.
- **버그는 한 줄 안에서만 일어났습니다.** 끼워 넣기가 줄 단위로 이뤄졌기 때문에 위젯이 다른 줄로 넘어가지는 않았습니다. 같은 줄 안에서 위젯끼리 자리가 바뀌었을 뿐입니다.

새 코드는 placeholder에도 bidi 순서를 적용합니다. 그러면서도 placeholder 상자는 여전히 builder에 추가된 순서대로 돌려줍니다. `Paragraph.h`에 새로 붙은 문서 주석은 상자가 "in the order they were added to the builder, regardless of their visual order after bidirectional text layout" 순서로 반환된다고 적고 있습니다. 이 점은 Flutter에 중요합니다. `RenderParagraph`는 상자 `i`를 자식 `i`에 대응시키기 때문입니다. Dart API(`Paragraph.getBoxesForPlaceholders`)는 원래부터 이 순서를 약속하고 있었습니다. 바뀐 것은 상자 안의 좌표뿐입니다. 문서 표현으로는 "No public API signatures changed."입니다.

같은 CL은 placeholder의 hit testing도 바꿉니다("Translate placeholder glyph positions from their shaping origin to the visual run position when hit testing, avoiding a duplicated offset"). 아래 테스트에서 그 결과를 볼 수 있습니다.

어느 SDK에 수정이 들어 있는지도 확인했습니다. Flutter 3.47.9의 `DEPS`는 Skia를 `8df24be…`로 고정하는데, 여기의 `TextLine.cpp`에는 `placeholdersInOriginalOrder` 끼워 넣기 코드가 아직 있습니다. Flutter 3.50.3은 `0e5d8d1…`로 고정하는데, 여기에는 그 코드가 없습니다. breaking change 페이지에는 이 변경이 3.50.0-0.1.pre에 들어갔다고 적혀 있습니다.

## 변경을 보여 주는 테스트

아래 테스트는 `package:flutter/widgets.dart`만 쓰므로 새 `material_ui` 패키지를 쓰든 안 쓰든 동작합니다. `flutter test`의 기본 폰트가 모든 문자를 폰트 크기만 한 정사각형으로 그린다는 점을 이용합니다. 히브리 문자도 마찬가지로 그려지고, bidi 알고리즘은 여전히 이를 RTL로 처리합니다. 아무 Flutter 프로젝트에 `test/widgetspan_bidi_test.dart`로 저장하세요.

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

**Flutter 3.50.3**의 출력입니다(네이티브 테스트 러너. Chrome과 Chrome `--wasm`에서도 같은 값이 나옵니다).

```text
RTL paragraph:        a=330.0, b=230.0
LTR + Hebrew phrase:  a=160.0, b=70.0
reversed workaround:  first=250.0, second=280.0, third=330.0
box 0: 170.0..190.0, tap near right edge -> offset 7
box 1: 80.0..120.0, tap near right edge -> offset 13
00:00 +4: All tests passed!
```

**Flutter 3.47.9**의 출력입니다(네 테스트가 모두 실패하는데, 바로 그게 요점입니다).

```text
RTL paragraph:        a=230.0, b=310.0
LTR + Hebrew phrase:  a=70.0, b=140.0
reversed workaround:  first=370.0, second=320.0, third=250.0
box 0: 80.0..100.0, tap near right edge -> offset 8
box 1: 150.0..190.0, tap near right edge -> offset 14
00:00 +0 -4: Some tests failed.
```

각 케이스가 보여 주는 내용은 이렇습니다.

- **RTL 문단.** 오른쪽부터 읽으면 `שלום`, 칩 `a`, `עולם`, 칩 `b` 순서입니다. 3.50.3에서는 `a`가 첫 단어(50 px) 바로 다음인 330에서 시작하고, `b`는 맨 왼쪽에 있습니다. 3.47.9에서는 두 칩이 자리를 바꿔서 `a`가 왼쪽에 있습니다.
- **히브리어 구절이 들어간 LTR 텍스트.** 리뷰에서 놓치기 쉬운 케이스입니다. 문단은 LTR이지만 두 칩이 모두 히브리 문자 사이에 있어서, bidi 알고리즘이 칩을 히브리어 텍스트와 같은 RTL run에 넣습니다. 3.50.3에서는 `a`가 `b`의 오른쪽에 옵니다. 3.47.9에서는 소스 순서대로 놓여서 히브리어 독자에게는 거꾸로 읽힙니다. `TextDirection.rtl`을 한 번도 쓰지 않았더라도, "사용자가 입력한 히브리어가 섞인 LTR" UI라면 영향을 받을 수 있습니다.
- **span을 뒤집는 우회 코드.** 3.47.9에서는 RTL일 때 span을 뒤집으면 결과가 맞아 보였습니다(`first`가 370, 맨 오른쪽). 3.50.3에서는 같은 코드가 `first`를 왼쪽에 놓습니다. 이 우회 코드를 배포했다면 3.50으로 올리는 순간 위젯이 다시 뒤집힙니다.
- **TextPainter.** 두 버전 모두 `inlinePlaceholderBoxes`의 첫 번째 항목은 20 px 상자입니다. 목록 순서는 그대로이고 x 좌표만 바뀌었습니다. 3.50.3에서는 각 위젯의 오른쪽 가장자리 근처에 hit test(`getPositionForOffset`)를 하면 위젯 *앞* 오프셋(7과 13)이 나옵니다. RTL run에서는 오른쪽 가장자리가 논리적 시작점이므로 이것이 맞습니다. 3.47.9에서는 같은 지점이 위젯 뒤 오프셋(8과 14)으로 나왔습니다. Skia CL의 hit testing 수정이 바로 이 부분입니다. 인라인 위젯 옆을 탭해서 커서를 놓거나 선택을 시작할 때 차이를 느낄 수 있습니다.

## 찾아서 지워야 할 우회 코드

마이그레이션 가이드는 세 가지 패턴을 꼽습니다. 실제 코드에서는 각각 이런 모습이고, 출발점으로 쓸 수 있는 `grep`도 함께 적었습니다.

1. **RTL일 때 `WidgetSpan`의 소스 순서를 뒤집는 코드.** `WidgetSpan`이나 `TextSpan(children:` 근처의 `.reversed`, 그리고 span을 만드는 코드 안의 `TextDirection.rtl` 분기를 찾아보세요. span은 논리적(읽는) 순서대로 두고 배치는 레이아웃에 맡기세요.
2. **`Transform.translate`나 `GlobalKey` 측정값으로 위젯을 옮기는 코드.** 문서의 예시는 `WidgetSpan`의 자식을 `Transform.translate(offset: rtlSwapOffset, ...)`로 감싼 경우입니다. 감싼 위젯*과* 오프셋을 계산하던 코드를 함께 지우세요. rich text를 만드는 위젯 안에서 `Transform.translate`와 `localToGlobal`을 검색해 보세요.
3. **커스텀 레이아웃 코드에서 placeholder의 x 좌표를 반전하는 코드.** 커스텀 `RenderBox`, 채팅 말풍선, 멘션 하이라이트 등에서 `TextPainter.inlinePlaceholderBoxes`나 `Paragraph.getBoxesForPlaceholders`를 직접 호출하고 RTL일 때 `left`/`right`를 뒤집고 있다면 그만두세요. 반환된 좌표를 그대로 쓰면 됩니다.

```bash
grep -rnE "reversed|Transform\.translate|inlinePlaceholderBoxes|getBoxesForPlaceholders" lib/ \
  | grep -iE "span|rtl|placeholder|translate"
```

이 명령은 후보만 찾아 줍니다. 지우기 전에 하나하나 확인하세요.

그다음 테스트를 고치세요. RTL이나 방향이 섞인 텍스트에서 한 줄에 인라인 위젯이 두 개 이상 있는 상태로 찍은 golden 파일은 바뀝니다. 문서는 줄바꿈된 줄도 확인하라고 합니다. 위와 같은 위치 기반 테스트를 추가해 두면 좋습니다. 픽셀 대신 칩의 위치를 비교하므로 폰트에 의존하지 않고, 네이티브와 웹 테스트 러너 모두에서 동작합니다.

## 트레이드오프와 한계

- **3.50 이전과 이후 버전을 모두 지원한다면**(예를 들어 패키지라면), 같은 우회 코드가 양쪽에서 다 맞을 수는 없습니다. 3.47을 고치는 우회 코드는 3.50을 망가뜨리고, 반대도 마찬가지입니다. 가장 간단한 방법은 우회 코드를 지우고 Flutter 3.50을 요구하는 것입니다(`environment`의 `flutter` 하한을 올립니다). 그럴 수 없다면 오래된 SDK에서는 RTL 인라인 위젯이 뒤바뀔 수 있다고 문서에 적어 두세요.
- **텍스트 필드도 영향을 받습니다.** `RenderEditable`도 같은 placeholder 상자로 인라인 자식을 배치합니다. 인라인 위젯이 들어간 `TextField`는 따로 테스트하지 않았으니, 위젯이 들어가는 에디터를 만든다면 직접 확인하세요.
- **웹.** 위 테스트는 3.50.3에서 `flutter test --platform chrome`(CanvasKit)과 `--wasm` 모두 같은 숫자를 냅니다. 3.47.9의 웹 러너는 네이티브와 마찬가지로 예전 순서를 보여 줍니다. 테스트 러너 밖의 실제 브라우저에서는 확인하지 않았습니다.
- **테스트하지 않은 것:** 실제 기기, iOS/Android/데스크톱 창, Impeller 고유의 출력(텍스트 레이아웃은 렌더링 전에 SkParagraph가 처리하지만 그리기 결과는 확인하지 않았습니다), 실제 폰트를 쓴 아랍어 셰이핑, 여러 줄에 걸쳐 줄바꿈되는 인라인 위젯.

## 정리

1. Flutter 3.50부터 RTL 및 방향이 섞인 텍스트의 `WidgetSpan`은 유니코드 bidi의 시각적 순서를 따릅니다. 3.50 이전에는 소스 순서대로 놓였기 때문에 같은 줄 안에서 자리가 바뀔 수 있었습니다.
2. 영향을 받은 것은 시각적 순서가 소스 순서와 다른 인라인 위젯이 두 개 이상 있는 줄뿐입니다. 위젯이 들어간 RTL 구절을 포함한 LTR 텍스트도 여기에 들어갑니다.
3. `inlinePlaceholderBoxes`와 `getBoxesForPlaceholders`의 순서는 그대로입니다. 상자 `i`는 여전히 span `i`의 것입니다. 바뀐 것은 좌표뿐입니다. RTL run 안의 인라인 위젯에 대한 hit testing도 올바른 쪽으로 판정됩니다.
4. 우회 코드를 지우세요. 뒤집은 span 목록, `Transform.translate` 오프셋, 반전한 placeholder 좌표가 남아 있으면 3.50에서 위젯이 다시 엉뚱한 곳에 놓입니다.
5. 위와 같은 위치 기반 테스트를 추가하세요. 3.47에서는 실패하고 3.50에서는 통과하므로, 어느 방향의 회귀든 잡아 줍니다.

## 참고 자료

- Breaking change: "WidgetSpan order in right-to-left text": https://docs.flutter.dev/release/breaking-changes/widgetspan-rtl-bidi-order
- Breaking changes index (Released in Flutter 3.50): https://docs.flutter.dev/release/breaking-changes
- What's new in Flutter 3.50 (Nov 11, 2026): https://flutter.dev/blog/whats-new-in-flutter-3-50
- Skia CL 1366676, "[skparagraph] Fix bidirectional placeholder layout": https://skia-review.googlesource.com/c/skia/+/1366676
- Flutter issue #54400 (breaking change 페이지와 Skia CL에서 링크됨): https://github.com/flutter/flutter/issues/54400
- `Paragraph.getBoxesForPlaceholders` API reference: https://api.flutter.dev/flutter/dart-ui/Paragraph/getBoxesForPlaceholders.html
- `TextPainter.inlinePlaceholderBoxes` API reference: https://api.flutter.dev/flutter/painting/TextPainter/inlinePlaceholderBoxes.html
- `WidgetSpan` API reference: https://api.flutter.dev/flutter/widgets/WidgetSpan-class.html
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
