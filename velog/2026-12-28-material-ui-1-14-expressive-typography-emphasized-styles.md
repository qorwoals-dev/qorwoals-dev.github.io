---
title: "material_ui 1.14의 Material 3 Expressive 타이포그래피: 함정 없이 Typography.material2025 적용하기"
tags: [flutter, material, typography, theming]
english_post: /blog/material-ui-1-14-expressive-typography-emphasized-styles/
---

Material이 Flutter SDK에서 `material_ui` 패키지로 분리된 뒤로는 분기마다가 아니라 거의 매주 새 버전이 나오고 있습니다. 2026년 12월 14일에 나온 1.14.0에는 Material 3 Expressive 타입 스케일인 `Typography.material2025`가 들어왔고, `TextTheme`에 `titleMediumEmphasized` 같은 필드 15개가 새로 생겼습니다.

문서만 보면 한 줄로 적용할 수 있을 것 같습니다. 그런데 테스트 프로젝트에서 직접 써 보니, emphasized 스타일이 null이 되거나, 폰트나 색이 틀어지거나, 흰 배경에 흰 글자로 그려지는 경우가 네 가지나 나왔습니다. 이 글에서는 새 스타일이 어떻게 만들어지는지, 어떤 테마 작성 패턴에서 깨지는지 정리하고, 이런 문제를 피하는 작은 헬퍼를 소개합니다. 모든 코드는 `flutter test`로 실행했고, 출력은 그 실행 결과를 그대로 옮긴 것입니다.

## 배경: 타입 스케일은 둘, TextTheme은 하나

Flutter의 타이포그래피는 예전부터 두 층으로 나뉘어 있습니다.

- **서체와 색**: `Typography.black`과 `Typography.white`. 폰트 패밀리, 폴백, decoration, 색을 담고 크기는 담지 않습니다.
- **지오메트리**: `Typography.englishLike`, `dense`, `tall`. 크기, 굵기, 자간, 줄 높이, 베이스라인을 담고 폰트 패밀리와 색은 담지 않습니다. 어느 것을 쓸지는 로케일의 스크립트 분류로 정해지며, 한국어·중국어·일본어는 `dense`를 씁니다.

`ThemeData.textTheme`에는 첫 번째 층만 들어 있습니다. 두 층은 나중에 `Theme.of(context)`가 호출하는 `ThemeData.localize`에서 합쳐집니다. 대략 `geometry.merge(textTheme)` 형태로, 로케일의 지오메트리와 테마의 텍스트 테마를 병합합니다. 이 구조가 아래 함정 중 하나의 원인이 되니 기억해 두세요.

1.14 이전까지 Material 3 앱은 기본으로 `Typography.material2021`을 썼습니다. `displayLarge`부터 `labelSmall`까지 15개 스타일입니다. 새 2025 스케일도 기본 스타일 15개는 똑같습니다. `englishLike2021`과 `englishLike2025`의 15개 스타일을 크기, 굵기, 자간, 줄 높이, 베이스라인, leading distribution까지 필드별로 비교해 봤는데 전부 일치했습니다. 추가된 것은 스타일마다 붙은 emphasized 짝뿐입니다.

## `Typography.material2025`가 실제로 주는 것

emphasized 스타일은 짝이 되는 기본 스타일과 크기, 줄 높이, 자간이 같고 굵기만 더 무겁습니다. `TextTheme` API 문서에 정리된 값은 다음과 같습니다.

| 기본 굵기 | Emphasized 굵기 | 스타일 |
|---|---|---|
| w400 (regular) | w500 (medium) | display*, headline*, titleLarge, body* |
| w500 (medium) | w700 (bold) | titleMedium, titleSmall, label* |

용도도 문서에 나와 있습니다. "bold, selected, or otherwise emphasized text", 즉 굵게 하거나 선택됐거나 강조할 텍스트에 쓰라고 합니다. Material 컴포넌트는 기본적으로 이 스타일을 쓰지 않습니다. 또 `ThemeData.typography`를 `Typography.material2025`로 만든 경우에만 값이 채워지고, 그렇지 않으면 `null`입니다.

팩토리 시그니처는 2021 버전과 다릅니다.

- 예전의 `black`/`white` 대신 `typeface`를 받습니다. 폰트 패밀리, 폴백, decoration만 담은 `TextTheme`입니다. 생략하면 플랫폼에 따라 고릅니다. iOS는 `Typography.cupertino`, macOS는 `redwoodCity`, Windows는 `redmond`, Linux는 `helsinki`, 나머지는 `mountainView`입니다. 이 다섯 typeface 테마도 1.14에서 새로 생겼습니다.
- typeface에 emphasized 스타일이 없으면 기본 스타일을 복사해서 채웁니다. 그래서 emphasized 텍스트도 기본 텍스트와 같은 폰트 패밀리를 씁니다.
- 색은 `colorScheme`에서 가져옵니다. 밝은 스킴이면 `black`의 모든 스타일이 `onSurface`를, `white`의 모든 스타일이 `surface`를 씁니다. 어두운 스킴이면 반대입니다.
- `platform`의 기본값은 `TargetPlatform.android`, `colorScheme`의 기본값은 `const ColorScheme.light()`입니다.

마지막 두 기본값이 네 가지 함정 중 첫 번째 원인입니다.

## 제대로 적용하는 헬퍼

제가 쓰는 헬퍼입니다. `ThemeData`와 `Typography.material2025`에 같은 플랫폼과 컬러 스킴을 넘깁니다. 2025 타이포그래피를 쓰지 않는 테마에서도 돌아가야 하는 위젯을 위해 확장 getter도 하나 넣었습니다.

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

전형적인 사용 예로, 선택된 항목만 emphasized로 보여 주는 목록을 만들어 보겠습니다. emphasized 스타일은 크기 관련 수치가 같아서 선택이 바뀌어도 행 높이나 베이스라인이 흔들리지 않습니다.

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

## 테스트 스위트와 네 가지 함정

아래 테스트 파일로 이 글의 주장을 하나씩 확인했습니다. 버전은 Flutter 3.50.4 stable(Dart 3.14.4)과 `material_ui` 1.14.0입니다(제약 `^1.14.0`, 이 패키지는 Flutter 3.47 이상이 필요합니다). `flutter test`에서는 기본 타깃 플랫폼이 Android이므로, 테스트에서 따로 바꾸지 않으면 플랫폼 서체는 Roboto입니다.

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

출력(긴 "loading" 줄은 뺐습니다):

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

프로젝트에 대해 `flutter analyze`를 돌린 결과 문제는 없었습니다.

### 함정 1: 직접 적용하지 않으면 emphasized 스타일은 null

`ThemeData()`의 기본값은 여전히 `Typography.material2021`이므로 `titleMediumEmphasized`는 `null`입니다. 공용 위젯에서 `TextTheme.of(context).titleMediumEmphasized!`라고 쓰면, 2025 타이포그래피를 적용하지 않은 앱이나 테스트 환경에서는 예외가 납니다. 재사용할 위젯이라면 `titleMediumStrong` 같은 폴백을 쓰거나, 2025 타이포그래피가 필요하다고 문서에 적어 두세요.

### 함정 2: 커스텀 `textTheme`은 emphasized 스타일까지 닿지 않는다

`ThemeData`에 넘긴 `textTheme:`은 필드별로 병합됩니다. `bodyMedium`을 바꿔도 `bodyMediumEmphasized`는 그대로 플랫폼 서체를 씁니다. `ThemeData.textTheme` 문서에도 이렇게 나와 있고, 대신 생성자의 `fontFamily`/`fontFamilyFallback` 파라미터를 쓰라고 권합니다. 이 파라미터는 출력 두 번째 줄에서 보듯 emphasized를 포함한 모든 스타일에 적용됩니다.

`google_fonts`를 쓴다면 특히 신경 써야 합니다. 패키지 소스를 확인해 보니 9.0.0의 `xxxTextTheme()` 헬퍼(예: `interTextTheme`)는 기본 스타일 15개만 담은 `TextTheme`을 만듭니다. 그래서 이 패턴을 쓰면 기본 텍스트는 Inter, emphasized 텍스트는 Roboto로 나옵니다. google_fonts는 굵기 변형을 패밀리 이름에 넣기 때문에 `fontFamily:`로 간단히 고칠 수도 없습니다. 2025 타이포그래피의 emphasized 스타일을 하나씩 같은 폰트 함수에 넣어서 각자 맞는 굵기 변형을 받게 해야 합니다. google_fonts는 네트워크로 폰트를 받아 오기 때문에 이번 환경에서는 실행해 보지 않았습니다.

### 함정 3: `copyWith(typography:)`를 쓰면 emphasized 스타일에 폰트도 색도 없다

가장 놀라웠던 부분입니다. `ThemeData.light()`나 `Theme.of(context)` 같은 기존 테마에서 출발해 `copyWith`를 부르는 코드는 흔합니다. `copyWith(typography: Typography.material2025(...))`는 typography 객체만 갈아 끼우고 `textTheme`은 다시 만들지 않습니다. 이 `textTheme`은 `ThemeData` 팩토리에서 예전 2021 타이포그래피로 계산한 것이라 emphasized 항목이 없습니다. 그 뒤에 `localize`가 새 2025 지오메트리를 병합하면, emphasized 스타일은 지오메트리 층에서만 값을 받습니다. 크기와 굵기는 맞지만 `fontFamily: null`, `color: null`입니다. 붙어 있는 `inherit: false`도 지오메트리 정의에서 온 것입니다.

화면에서 어떻게 보이는지 확인하려고, 밝은 테마에서 두 스타일로 각각 `Text`를 그려 `flutter test` 골든 이미지로 렌더링해 봤습니다. 기본 텍스트는 `onSurface` 색으로 그려졌는데, emphasized 텍스트는 밝은 surface 위에 순백색(`#FFFFFF`)으로 그려져서 사실상 보이지 않았습니다. 기기에서는 확인하지 않았고 테스트 렌더러에서만 본 결과입니다. 어느 쪽이든 폰트 패밀리도 색도 없는 스타일은 원하는 결과가 아닙니다. `typography:`는 `copyWith`가 아니라 `ThemeData` 생성자에 넘기세요. (`ThemeData.from`에는 `typography` 파라미터가 없습니다.)

### 함정 4: 기본값이 플랫폼과 컬러 스킴을 무시한다

인자 없이 `Typography.material2025()`를 부르면 Android와 `ColorScheme.light()`를 가정합니다. 위 실행에서 어두운 iOS 테마는 `CupertinoSystemText` 대신 Roboto를 받았고, 글자색도 스킴의 `onSurface`(`ffdde4e1`)가 아닌 순백색이었습니다. 밝은 테마에서도 색이 `ColorScheme.light().onSurface`, 즉 검정으로 바뀝니다. `ThemeData`가 알아서 만드는 기본 `material2021` 타이포그래피에는 이 문제가 없습니다. `ThemeData`가 자신의 플랫폼과 스킴을 넘겨 주기 때문입니다. 타이포그래피를 직접 만든다면 이 둘을 직접 넘겨야 하고, `buildExpressiveTheme`이 그 일을 합니다.

테스트 관련해서 작은 팁도 하나 있습니다. `MaterialApp`은 테마가 바뀌면 애니메이션을 합니다. 한 테스트에서 서로 다른 테마를 두 번 pump한다면 `Theme.of`를 읽기 전에 `pumpAndSettle()`을 부르거나 `themeAnimationDuration`을 설정하세요. 그렇지 않으면 애니메이션 중간의 이전 테마를 읽게 됩니다. 위 테스트를 작성하다가 실제로 겪은 문제입니다.

## 트레이드오프와 이번 릴리스가 하지 않는 것

- **직접 켜야 하고, 켜도 화면은 그대로입니다.** 기본 스타일이 2021과 같아서, 타이포그래피를 바꿔도 emphasized 스타일을 어딘가에서 쓰기 전까지는 화면에 변화가 없습니다. 위험이 적은 변경이지만, 그것만으로 디자인이 새로워지지도 않습니다.
- **컴포넌트는 새 스타일을 쓰지 않습니다.** 1.14에서는 `TextButton`과 `FloatingActionButton`에도 Material 3 Expressive 변형이 추가됐습니다(`FilledButton`, `OutlinedButton`은 1.13에서 추가). 컴포넌트 테마 데이터에 `variant: StyleVariant.material3Expressive`를 설정해서 컴포넌트별로 켜며, 타이포그래피 설정과는 별개입니다. 문서에 따르면 Expressive `FloatingActionButton`의 확장 라벨은 `titleMedium`을 쓰고, 이 컴포넌트들 중 emphasized 필드를 읽는 것은 없습니다. `StyleVariant.material3Expressive` 문서는 Expressive 지원이 아직 개발 중이라 기능이 추가되면서 켜 둔 컴포넌트의 모양이 바뀔 수 있다고 경고합니다.
- **dense, tall 스크립트도 똑같이 지원됩니다.** `dense2025`(한국어·중국어·일본어용)와 `tall2025`는 `englishLike2025`와 크기, emphasized 굵기가 같고, `dense2025`는 ideographic 베이스라인을 씁니다. 그래서 한중일 앱에서도 emphasized 스타일을 그대로 쓸 수 있습니다.
- **typeface 테마는 새로운 사고방식입니다.** `typeface`는 플랫폼 서체와 병합되지 않고 통째로 대체합니다. 일부만 채운 `TextTheme`을 넘기면 빠진 기본 스타일은 전부 null이 됩니다. 문서에서는 `Typography.mountainView.merge(...)`처럼 해당 플랫폼의 typeface에서 출발하라고 권합니다.

## 정리

1. `material_ui` 1.14.0(2026-12-14)에 추가된 `Typography.material2025`는 2021과 같은 기본 스케일에, 굵기만 다른 `*Emphasized` 스타일 15개를 더한 것입니다.
2. `ThemeData` 생성자로 적용하고, `Typography.material2025`에는 항상 `platform`과 `colorScheme`을 넘기세요.
3. `copyWith(typography:)`로 적용하지 마세요. emphasized 스타일에 폰트 패밀리도 색도 없어집니다.
4. 커스텀 폰트는 `ThemeData(fontFamily: ...)`를 쓰거나 emphasized 스타일을 직접 채우세요. google_fonts의 `xxxTextTheme()`처럼 기본 스타일만 담은 `textTheme`을 쓰면 emphasized 스타일은 플랫폼 폰트로 남습니다.
5. 기본 테마에서는 여전히 emphasized 스타일이 채워지지 않으니, 공용 위젯은 `null`에 대비해야 합니다.

## 참고 자료

- material_ui changelog (1.14.0 항목): https://pub.dev/packages/material_ui/changelog
- `Typography.material2025` API 문서: https://pub.dev/documentation/material_ui/latest/material_ui/Typography/Typography.material2025.html
- `TextTheme` API 문서 (2021, 2025 표): https://pub.dev/documentation/material_ui/latest/material_ui/TextTheme-class.html
- `TextTheme.titleMediumEmphasized`: https://pub.dev/documentation/material_ui/latest/material_ui/TextTheme/titleMediumEmphasized.html
- `ThemeData.textTheme` (병합 동작과 `fontFamily` 권장): https://pub.dev/documentation/material_ui/latest/material_ui/ThemeData/textTheme.html
- `ThemeData.localize`: https://pub.dev/documentation/material_ui/latest/material_ui/ThemeData/localize.html
- `StyleVariant`: https://pub.dev/documentation/material_ui/latest/material_ui/StyleVariant.html
- `TextButtonThemeData.variant`: https://pub.dev/documentation/material_ui/latest/material_ui/TextButtonThemeData/variant.html
- `MaterialApp.themeAnimationDuration`: https://pub.dev/documentation/material_ui/latest/material_ui/MaterialApp/themeAnimationDuration.html
- google_fonts 패키지: https://pub.dev/packages/google_fonts
- material_ui, cupertino_ui 마이그레이션 가이드: https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui
