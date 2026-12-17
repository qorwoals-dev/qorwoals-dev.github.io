---
title: "Flutter 3.50은 이제 소프트 하이픈을 그린다: 달라진 점, 3.50의 버그 세 가지, Hyphens.hidden을 써야 할 때"
tags: [flutter, text-rendering, hyphens, migration]
english_post: /blog/flutter-3-50-soft-hyphens-hyphens-api/
---

2026년 11월 11일에 stable로 나온 Flutter 3.50은 보이지 않는 문자 하나를 그리는 방식을 바꿨습니다. 소프트 하이픈(U+00AD)에서는 원래도 줄이 나뉠 수 있었지만, 하이픈은 한 번도 그려지지 않아서 나뉜 단어가 잘려 보였습니다. 이제 네이티브 플랫폼에서는 그 자리에 `-`가 그려집니다. 이 동작은 새로 생긴 `Hyphens` enum으로 끌 수 있습니다.

대부분의 앱은 이 변화를 알아채지 못할 겁니다. 하지만 문자열을 CMS, 번역 파일, 하이픈 처리 도구에서 가져온다면 U+00AD가 들어 있을 수 있습니다. 그러면 화면의 픽셀이 실제로 달라집니다. golden 테스트가 실패하고, `TextWidthBasis.longestLine` 크기가 커지고, 3.50에는 알려진 버그도 세 가지 있습니다. 이 글에서는 무엇이 바뀌었는지 설명하고, 버그를 직접 돌려 볼 수 있는 테스트로 보여 드리고, 지금 stable에서 어떻게 하면 좋을지 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), 2026-12-10 릴리스 |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta), 2026-12-12 릴리스 |
| 웹 테스트 | `flutter test --platform chrome` (JS와 `--wasm`), Chrome for Testing 158 |
| 머신 | Linux x64 |

이 글의 숫자는 모두 위 SDK로 `flutter test`를 실행해서 얻었습니다. 휴대폰이나 데스크톱 창에서는 아무것도 실행하지 않았습니다.

## 배경: 소프트 하이픈이란

U+00AD SOFT HYPHEN은 단어를 나눠도 되는 위치를 표시합니다. Dart에서는 `'\u00AD'`로 쓰고, HTML에서는 `&shy;`로 씁니다. 그 위치에서 줄이 나뉘지 않으면 이 문자는 보이지 않습니다. 줄이 나뉘면 조판 규칙상 줄 끝에 하이픈이 나타나야 합니다.

3.50 이전의 Flutter는 앞부분(그 위치에서 줄 나누기)만 하고 뒷부분(하이픈 그리기)은 하지 않았습니다. breaking change 문서도 이렇게 적고 있습니다. "Flutter already broke lines at soft hyphens, but never drew the hyphen, so broken words looked cut off."

이것은 자동 하이픈 처리가 아니라는 점에 주의하세요. `Hyphens` 문서에 따르면 이 설정은 "does not change where lines break, since Flutter always treats U+00AD as a line-break opportunity"입니다. Flutter는 텍스트에 이미 들어 있는 소프트 하이픈만 사용하고, 새로 넣지는 않습니다.

## 3.50에서 바뀐 것

이 변경은 PR #185152 "Support soft hyphen (U+00AD) rendering with a Hyphens API"로 들어왔고, 별도의 breaking change 문서가 있습니다. API는 다음과 같습니다.

- `dart:ui`에 `enum Hyphens { manual, hidden }`이 새로 생겼습니다. `manual`은 소프트 하이픈에서 나뉜 줄 끝에 하이픈 글리프를 그립니다. `hidden`은 아무것도 그리지 않지만, 줄은 여전히 그 위치에서 나뉩니다.
- `Text`, `Text.rich`, `RichText`, `TextPainter`, `RenderParagraph`, `ui.ParagraphStyle`에 `hyphens` 파라미터가 생겼습니다. 기본값이 `Hyphens.manual`이라서, 끄지 않으면 새 렌더링이 적용됩니다.
- `TextStyle.getParagraphStyle`에 선택적 파라미터 `Hyphens? hyphens`가 추가됐습니다.

놓치기 쉬운 제약도 있습니다.

- **3.50에서는 웹이 빠져 있습니다.** 3.50.3 소스의 `TextPainter.hyphens` 문서에는 "Not yet supported on the web, where the hyphen glyph is never rendered."라고 적혀 있습니다.
- **편집 가능한 텍스트는 끌 방법이 없습니다.** breaking change 문서에 따르면 `TextField`, `SelectableText`처럼 `EditableText` 기반 위젯도 하이픈을 그리지만 "don't have a `hyphens` parameter yet"입니다.
- **상속되는 설정이 없습니다.** 3.50.3의 `DefaultTextStyle`에는 `hyphens` 필드가 없습니다. `Text`는 `hyphens ?? Hyphens.manual`을 쓰므로 위젯마다 따로 지정해야 합니다.

## 3.50의 버그 세 가지를 테스트로 확인하기

breaking change 문서에는 3.50의 알려진 문제가 세 가지 나와 있습니다.

1. 하이픈이 "can appear where a line doesn't break at the soft hyphen, such as at the end of the text or before a space or line break."
2. 하이픈이 "can extend slightly past the width of the paragraph." 수정된 버전에서는 대신 줄을 더 일찍 나눕니다.
3. 하이픈이 "isn't highlighted when the text is selected."

아래 테스트는 문자열 세 개를 두 `Hyphens` 값으로 각각 레이아웃합니다. `flutter test`의 기본 폰트는 `-`를 포함한 모든 글리프를 폰트 크기 한 변짜리 정사각형으로 그리기 때문에 숫자를 읽기 쉽습니다. 아무 Flutter 프로젝트에서나 `test/soft_hyphen_test.dart`로 저장하면 됩니다.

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

**Flutter 3.50.3 stable**(네이티브 테스트 러너)의 출력:

```text
wrap       manual lines=2 longestLine=60.0 firstLineSelectionRight=50.0
wrap       hidden lines=2 longestLine=50.0 firstLineSelectionRight=50.0
fit-check  manual lines=2 longestLine=90.0 firstLineSelectionRight=80.0
fit-check  hidden lines=2 longestLine=80.0 firstLineSelectionRight=80.0
before-\n  manual lines=2 longestLine=30.0 firstLineSelectionRight=30.0
before-\n  hidden lines=2 longestLine=20.0 firstLineSelectionRight=20.0
00:00 +1: All tests passed!
```

**Flutter 3.52.0-0.1.pre beta**의 출력:

```text
wrap       manual lines=2 longestLine=60.0 firstLineSelectionRight=60.0
wrap       hidden lines=2 longestLine=50.0 firstLineSelectionRight=50.0
fit-check  manual lines=2 longestLine=80.0 firstLineSelectionRight=30.0
fit-check  hidden lines=2 longestLine=80.0 firstLineSelectionRight=80.0
before-\n  manual lines=2 longestLine=20.0 firstLineSelectionRight=20.0
before-\n  hidden lines=2 longestLine=20.0 firstLineSelectionRight=20.0
+1: All tests passed!
```

각 경우가 보여 주는 것은 다음과 같습니다.

- **`wrap`: 기능 그 자체.** `manual`이면 첫 줄이 `inter-`가 되어 `longestLine`이 50에서 60으로 커집니다. golden을 깨뜨리고 `TextWidthBasis.longestLine` 레이아웃을 넓히는 게 바로 이 변화입니다. 3.50.3에서는 선택 박스가 여전히 50에서 끝납니다. 하이픈은 그려지지만 선택되지 않는 것입니다(버그 3). 베타에서는 선택에 포함됩니다(60).
- **`fit-check`: 넘침(버그 2).** `go inter`는 81 px에 들어가지만 `go inter-`는 90 px가 필요합니다. 3.50.3은 그 위치에서 줄을 나눈 채로 하이픈을 밖으로 삐져나오게 둡니다. 81 px 상자에서 `longestLine=90.0`이 나옵니다. 베타는 대신 `go` 뒤에서 줄을 나눕니다. 첫 줄의 선택은 30(`go`와 공백)에서 끝나고, `internet`은 둘째 줄에 통째로 들어갑니다.
- **`before-\n`: 엉뚱한 하이픈(버그 1).** 소프트 하이픈 바로 뒤에 강제 줄바꿈이 있으므로, 줄은 소프트 하이픈에서 나뉘는 게 아닙니다. 그런데도 3.50.3은 하이픈을 그립니다(20이 아니라 30). 베타는 아무것도 그리지 않습니다. 문서가 언급한 나머지 경우(텍스트 끝, 공백 앞)는 이 폰트로도 Roboto로도 재현하지 못했습니다.

`FontLoader`로 Roboto를 불러와서 문자열을 이미지로도 렌더링해 봤습니다. 픽셀 결과도 위 숫자와 같았습니다. `fit-check` 경우에 3.50.3에서는 하이픈의 잉크가 68.4 px 레이아웃 폭을 약 3.6 px 넘어갔고, 베타에서는 줄바꿈 위치가 앞으로 옮겨졌습니다.

### 베타가 다르게 동작하는 이유

네이티브 플랫폼에서 Flutter의 텍스트 레이아웃은 Skia의 SkParagraph를 씁니다. 베타의 git 기록에는 이에 맞는 수정이 담긴 Skia roll이 있고, 그중 어느 것도 3.50.3에는 없습니다. "[skparagraph] Only render a soft hyphen where the line breaks at it"(2026년 10월 14일 roll), "Include the rendered soft hyphen in getRectsForRange"(10월 20일), "Reserve room for the hyphen at soft hyphen line breaks"(10월 21일)입니다. breaking change 문서는 "a later release fixes"라고만 말합니다. 이 커밋들과 버그를 짝지은 것은 제가 커밋 로그를 읽고 내린 해석이고, 테스트 출력과 일치합니다.

### 웹

같은 테스트를 `flutter test --platform chrome`으로, JS 빌드와 `--wasm` 빌드 둘 다로 돌렸습니다. 3.50.3에서는 모든 경우에 `manual`과 `hidden`의 숫자가 같았습니다(예: `wrap manual ... longestLine=50`). 3.50의 웹에는 하이픈이 없다는 문서 내용과 일치합니다. 베타에서는 두 웹 빌드 모두 위의 네이티브 베타 실행과 같은 값을 출력했습니다. 베타에는 "[web] Render soft hyphens on Skwasm"(#193850)과 "[web] Render soft hyphens on CanvasKit"(#194339)이 들어 있습니다. 그러니 이 변경이 stable에 오면 웹 앱도 같은 변화를 겪게 되고, 문서도 웹 앱이 "might need the same updates at that point"라고 경고합니다.

## 컴파일 오류: `getParagraphStyle` 오버라이드

Dart에서는 오버라이드가 원래 메서드에 있는 named 파라미터를 빠뜨릴 수 없습니다. 그래서 `TextStyle.getParagraphStyle`를 오버라이드하는 클래스(대개 테스트 더블이나 프록시)는 컴파일이 안 됩니다. 3.50 이전의 파라미터 목록 그대로 두면 3.50.3에서 `flutter analyze`가 다음 오류를 냅니다(여기서는 줄였고, 실제 메시지에는 두 함수 타입 전체가 나옵니다).

```text
error • 'TrackedTextStyle.getParagraphStyle' ('ParagraphStyle Function({...})') isn't a valid override of 'TextStyle.getParagraphStyle' ('ParagraphStyle Function({..., Hyphens? hyphens, ...})') • lib/tracked_style.dart:13:21 • invalid_override
```

`hyphens`를 받아서 넘겨주도록 고친 버전은 다음과 같습니다.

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

"or the setting is lost"라는 주석은 사실입니다. `hyphens`를 받기만 하고 넘기지 않는 버전을 시험해 봤는데, `TextPainter`에 `hyphens: Hyphens.hidden`을 줘도 베타에서 하이픈이 그려지고 선택됐습니다(첫 줄 선택이 50이 아니라 60). 문서 내용과도 맞습니다. 오버라이드가 다른 `getParagraphStyle`로 위임한다면 `hyphens`를 넘겨야 합니다. 다른 방식으로 스타일을 만든다면 파라미터를 받기만 하고 무시해도 됩니다.

이걸 테스트할 때 함정이 하나 있습니다. `Text`는 여러분의 스타일을 `DefaultTextStyle`과 merge하는데, 이때 평범한 `TextStyle`이 새로 만들어집니다. 그래서 `Text`에 서브클래스를 넘기면 오버라이드가 호출되지 않습니다. 대신 `RichText`(또는 `TextPainter`)의 루트 `TextSpan`에 넣으세요. 그렇게 `RichText(hyphens: Hyphens.hidden, ...)`로 만든 위젯 테스트에서는 두 SDK 모두 `seenHyphens`에 `Hyphens.hidden`만 기록됐습니다.

## 3.50 stable에서 할 일

**1. 소프트 하이픈이 있기는 한지 먼저 확인하세요.** 앱의 어떤 문자열에도 U+00AD가 없다면 이 글의 내용은 해당되지 않습니다. 소프트 하이픈은 ARB 파일에 눈에 보이지 않는 문자 그대로 숨어 있거나 `\u00AD` 이스케이프로 들어 있을 수 있습니다. 아래 명령은 두 형태를 모두 찾습니다(GNU grep 3.11에서 테스트).

```bash
LC_ALL=C grep -rnP '\xC2\xAD|\\u00[Aa][Dd]' lib/
```

서버에서 받는 텍스트도 확인하세요. HTML 콘텐츠의 `&shy;`는 디코딩되면 U+00AD가 됩니다.

**2. 긴 글에는 `manual`을 유지하세요.** 기사, 설명, 도움말 페이지에서는 하이픈이 보이는 것이 원하던 개선입니다. 폭이 넓은 문단에서는 넘침 문제가 잘 생기지 않습니다.

**3. 공간이 좁은 곳에는 `hidden`을 쓰세요.** 버튼, 칩, 탭, 표 셀, 폭이 고정된 배지가 버그 2(넘침)가 가장 생기기 쉬운 곳입니다. `DefaultTextStyle`로는 이 설정을 전달할 수 없으니 작은 위젯으로 감쌉니다.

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

위젯 테스트에서 `LabelText` 아래의 `RenderParagraph`가 두 SDK 모두에서 `hyphens == Hyphens.hidden`임을 확인했습니다. `flutter analyze`는 오류나 경고 없이 위 테스트 파일의 `avoid_print` info만 보고했습니다. `withoutSoftHyphens`는 줄을 나눌 수 있는 위치도 함께 없애므로, 텍스트 필드 안의 긴 단어가 다르게 줄바꿈된다는 점에 주의하세요. 그래도 괜찮은 곳에서만 쓰세요.

**4. golden은 의도를 확인하고 업데이트하세요.** golden diff에 새 하이픈이 보이면, 그 텍스트가 정말 하이픈으로 나뉘어야 하는지 확인한 뒤에 받아들이세요. 수정이 들어간 릴리스로 올릴 때 다시 확인하세요. 넘침 수정 때문에 줄바꿈 위치가 바뀌기 때문입니다.

**5. 웹은 미리 대비하세요.** 3.50의 웹 앱에는 아무 변화가 없습니다. 새 렌더링은 이후 릴리스에서 들어오고, 베타에서는 이미 네이티브와 똑같이 동작합니다.

## 트레이드오프와 한계

- **`manual`이 맞는 기본값이지만 3.50에서는 버그가 있습니다.** 모든 곳에 `hidden`을 쓰면 예측 가능한 폭을 얻는 대신 예전 모습("잘린" 단어)으로 돌아갑니다. 좁은 한 줄짜리 위젯에만 `hidden`을 쓰는 것이 중간 지점입니다.
- **프레임워크에는 아직 하이픈 문자를 바꾸는 기능이 없습니다.** 3.52 베타는 `dart:ui`에 `ParagraphStyle.hyphenCharacter`를 추가했습니다(#195345, "If null, a hyphen-minus ("-") is drawn"). 그 베타의 `Text`와 `TextPainter`는 이 기능을 노출하지 않습니다.
- **테스트하지 않은 것:** 실제 기기, iOS·Android 텍스트 렌더링, Impeller 고유의 출력, 오른쪽에서 왼쪽으로 쓰는 문자, 양쪽 정렬 텍스트(베타에는 "Leave room for the soft hyphen when justifying"이라는 Skia 수정도 있습니다). 테스트 폰트로 얻은 숫자는 레이아웃을 보여 줄 뿐, 글리프가 어떻게 보이는지는 알려 주지 않습니다.

## 정리

1. Flutter 3.50부터 네이티브 플랫폼에서는 U+00AD에서 줄이 나뉘면 하이픈이 보입니다. 기본값은 `Hyphens.manual`이고, `Hyphens.hidden`을 쓰면 예전 모습으로 돌아갑니다.
2. 이 설정은 `Text`, `RichText`, `TextPainter`, `ParagraphStyle`에 있지만 `DefaultTextStyle`이나 `EditableText` 기반 위젯에는 없습니다.
3. 3.50.3에서는 하이픈이 문단 폭을 넘거나, 강제 줄바꿈 앞에 나타나거나, 선택 박스에서 빠질 수 있습니다. 제 테스트에서는 3.52 베타가 세 가지를 모두 고쳤습니다.
4. `TextStyle.getParagraphStyle` 오버라이드에는 `Hyphens? hyphens`를 추가해야 하고, 받은 값을 넘겨야 합니다.
5. 3.50의 웹은 하이픈을 그리지 않습니다. 3.52 베타는 CanvasKit과 Wasm 빌드 모두에서 그립니다.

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
