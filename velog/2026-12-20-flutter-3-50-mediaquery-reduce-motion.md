---
title: "Flutter 3.50에 추가된 MediaQuery.reduceMotion: Android와 웹을 깨뜨리지 않고 iOS '동작 줄이기' 따르기"
tags: [flutter, accessibility, animation, mediaquery]
english_post: /blog/flutter-3-50-mediaquery-reduce-motion/
---

화면 속 움직임 때문에 어지럼증이나 메스꺼움을 느끼는 사람들이 있습니다. 슬라이드, 줌, 패럴랙스 같은 효과가 그렇습니다. 이런 사용자를 위해 iOS에는 '동작 줄이기(Reduce Motion)' 스위치가, 브라우저에는 `prefers-reduced-motion` 미디어 쿼리가, Android에는 '애니메이션 삭제(Remove animations)'가 있습니다. 그런데 Flutter 3.50 이전에는 위젯이 `MediaQuery`로 따를 수 있는 플래그가 Android 쪽 플래그 하나뿐이었습니다. iOS 플래그는 `dart:ui`에 있었지만 `MediaQuery` 필드로 노출되지 않았기 때문에, 값이 바뀌어도 위젯이 의존성을 걸 대상이 없었습니다.

Flutter 3.50은 `MediaQueryData.reduceMotion`과 함께 `MediaQuery.reduceMotionOf`, `MediaQuery.maybeReduceMotionOf`를 추가했습니다. 변경 자체는 작습니다. 하지만 제대로 쓰려면 플랫폼마다 실제로 어떤 값을 보내는지, 그리고 프레임워크가 각 플래그로 무엇을 하는지 알아야 합니다. 그리고 이 둘은 생각보다 많이 다릅니다. 이 글에서는 두 가지를 모두 다루고, 재사용할 수 있는 위젯과 직접 돌려 볼 수 있는 테스트를 함께 소개합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), 프레임워크 리비전 `493b58a7f9` |
| 비교용 이전 SDK | Flutter 3.47.9 (Dart 3.13.7) |
| 웹 확인에 쓴 브라우저 | Playwright 1.63에 포함된 Chromium 158.0.8127.107, `flutter test --platform chrome`에는 Chrome for Testing 158.0.8127.107 |
| 머신 | Linux x64 |

두 SDK 모두 `flutter/flutter` 저장소를 릴리스 태그로 clone해서 설치했습니다. 아래의 출력은 모두 실제 실행 결과를 그대로 옮긴 것입니다. 폰, 시뮬레이터, 데스크톱 창에서는 아무것도 실행하지 않았습니다. 플랫폼별 동작은 3.50.3 엔진 소스를 읽고 정리한 것이고, 웹만 브라우저에서 직접 확인했습니다.

## 배경: 플래그는 하나가 아니라 둘

`dart:ui`의 `AccessibilityFeatures`에는 오래전부터 두 플래그가 모두 있었습니다.

- **`disableAnimations`**: "The platform is requesting that animations be disabled or reduced as much as possible." (플랫폼이 애니메이션을 끄거나 최대한 줄여 달라고 요청함)
- **`reduceMotion`**: "The platform is requesting that certain animations be simplified and parallax effects removed." (일부 애니메이션을 단순화하고 패럴랙스 효과를 없애 달라고 요청함)

둘은 서로 다른 요청입니다. '끄기'는 최종 상태로 빨리 가라는 뜻입니다. '동작 줄이기'는 애니메이션은 해도 되지만 움직임은 피하라는 뜻입니다. 새로 추가된 `MediaQueryData.reduceMotion` 문서는 애니메이션을 "reduced or replaced with cross-fades in preference to motion effects", 즉 줄이거나 움직임 대신 크로스페이드로 바꾸라고 설명합니다. 페이드는 괜찮고, 슬라이드나 줌은 안 됩니다.

`MediaQueryData`에는 `disableAnimations`가 몇 년 전부터 있었습니다. `reduceMotion`을 추가한 커밋(flutter/flutter#190287, Chris Bracken 작성, 2026년 7월 31일 머지, 3.50.0 릴리스 노트에 수록)은 그 공백을 이렇게 설명합니다. iOS 플래그는 "already exists at the engine layer … but it was never surfaced on MediaQueryData", 즉 엔진에는 이미 있었지만 `MediaQueryData`에 노출된 적이 없었다는 것입니다. 이 플래그를 쓰던 유일한 프레임워크 위젯도 플랫폼 디스패처에서 직접 값을 읽었습니다. 커밋은 엔진은 건드리지 않고 다음 세 가지를 추가합니다.

- `MediaQueryData.reduceMotion` 필드. `MediaQueryData.fromView`가 `platformDispatcher.accessibilityFeatures.reduceMotion`에서 값을 채웁니다.
- `MediaQuery.reduceMotionOf(context)`와 `MediaQuery.maybeReduceMotionOf(context)`
- 새 `reduceMotion` aspect. 덕분에 `reduceMotionOf`를 호출한 위젯은 이 필드 하나가 바뀔 때만 다시 빌드됩니다.

3.47.9에는 이 중 어느 것도 없습니다. 제 예제를 3.47.9에서 돌리면 `Member not found: 'MediaQuery.reduceMotionOf'`로 컴파일이 실패합니다. 이전 Flutter 버전을 지원하는 패키지라면 새 API를 쓰기 전에 SDK 하한을 올려야 합니다.

## 플랫폼마다 실제로 보내는 값

플래그는 플랫폼이 설정해 줘야 쓸모가 있습니다. 3.50.3 엔진 소스의 임베더를 읽어 보면 다음과 같습니다.

| 플랫폼 | `disableAnimations` | `reduceMotion` | 소스 |
|---|---|---|---|
| iOS | 설정하지 않음 | `UIAccessibility.isReduceMotionEnabled` | `AccessibilityFeatures.swift` |
| Android | `Settings.Global.TRANSITION_ANIMATION_SCALE`이 `0`일 때 | 설정하지 않음 (`REDUCE_MOTION(1 << 4), // NOT SUPPORTED`) | `AccessibilityBridge.java` |
| 웹 | `(prefers-reduced-motion: reduce)` | 같은 미디어 쿼리 | `platform_dispatcher.dart` (web_ui) |
| Linux | `enable-animations` 설정이 꺼져 있을 때 | 설정하지 않음 | `fl_settings_handler.cc` |
| Windows | 설정하지 않음 (고대비만 보냄) | 설정하지 않음 | `flutter_windows_engine.cc` |
| macOS | 접근성 기능 플래그를 보내는 코드를 찾지 못함 | | `shell/platform/darwin/macos` |

눈에 띄는 점이 세 가지 있습니다.

**iOS와 Android는 겹치지 않습니다.** `disableAnimations`만 확인하는 앱은 '동작 줄이기'를 켠 iOS 사용자를 모두 무시합니다. 새 `reduceMotion`만 확인하는 앱은 Android를 무시합니다. 둘 다 확인해야 합니다.

**웹은 두 플래그를 한꺼번에 설정합니다.** 엔진 주석에는 "There's no distinction on the web between 'reduceMotion' and 'disableAnimations', so we set both at the same time."이라고 적혀 있습니다. 웹에서는 둘을 구분하지 않으니 동시에 설정한다는 뜻입니다. 저는 이것을 릴리스 웹 빌드(CanvasKit)와 Playwright의 `reducedMotion` 에뮬레이션으로 확인했습니다. 아래 프로브 앱은 `MediaQuery`가 바뀔 때마다 두 플래그를 출력합니다.

```dart
import 'package:flutter/widgets.dart';

void main() => runApp(const Probe());

class Probe extends StatelessWidget {
  const Probe({super.key});

  @override
  Widget build(BuildContext context) {
    final MediaQueryData data = MediaQuery.of(context);
    // ignore: avoid_print
    print('flags disableAnimations=${data.disableAnimations} reduceMotion=${data.reduceMotion}');
    return const SizedBox();
  }
}
```

`flutter build web -t lib/web_probe.dart --no-web-resources-cdn`으로 만든 `build/web`을 localhost에서 띄우고, 아래 Node 스크립트로 조작했습니다. `require` 경로는 제 머신의 Playwright 설치 위치이니 각자 환경에 맞게 바꾸세요.

```javascript
const { chromium } = require('/opt/npm-tools/node_modules/playwright');
(async () => {
  const browser = await chromium.launch();
  for (const initial of ['no-preference', 'reduce']) {
    const page = await browser.newPage({ reducedMotion: initial });
    page.on('console', (m) => { if (m.text().startsWith('flags')) console.log(`[start=${initial}]`, m.text()); });
    await page.goto(process.argv[2]);
    await page.waitForTimeout(4000);
    const flip = initial === 'reduce' ? 'no-preference' : 'reduce';
    console.log(`[start=${initial}] emulateMedia reducedMotion=${flip}`);
    await page.emulateMedia({ reducedMotion: flip });
    await page.waitForTimeout(1500);
    await page.close();
  }
  await browser.close();
})();
```

```text
[start=no-preference] flags disableAnimations=false reduceMotion=false
[start=no-preference] emulateMedia reducedMotion=reduce
[start=no-preference] flags disableAnimations=true reduceMotion=true
[start=reduce] flags disableAnimations=true reduceMotion=true
[start=reduce] emulateMedia reducedMotion=no-preference
[start=reduce] flags disableAnimations=false reduceMotion=false
```

두 플래그 모두 미디어 쿼리를 그대로 따라갑니다. 앱 시작 시점에도, 페이지가 열려 있는 동안 값이 바뀔 때도 마찬가지입니다.

**`dart:ui` 문서는 최신 상태가 아닙니다.** 3.50.3의 `AccessibilityFeatures.reduceMotion` 문서 주석에는 여전히 "Only supported on iOS"라고 적혀 있습니다. 하지만 위 실행 결과처럼 웹 엔진도 이 값을 설정합니다.

## 프레임워크가 각 플래그로 하는 일

프레임워크 안에서 두 플래그는 똑같이 다뤄지지 않습니다.

`disableAnimations`는 자동으로 적용됩니다. `AnimationController`는 `MediaQuery`가 아니라 `SemanticsBinding.instance.disableAnimations`를 확인합니다. 이 플래그가 켜져 있고 컨트롤러의 `animationBehavior`가 `AnimationBehavior.normal`이면(`AnimationController` 기본 생성자의 기본값), `forward()`, `reverse()`, `animateTo()`가 원래 길이의 5 %로 실행됩니다(`final scale = animationBehavior._enableAnimations ? 1.0 : 0.05;`). `fling()`은 대신 속도에 200을 곱합니다. `AnimationController.unbounded`는 기본값이 `AnimationBehavior.preserve`라서 이 동작에서 빠집니다. `Image` 문서에 따르면 `MediaQueryData.disableAnimations`가 켜져 있으면 애니메이션 GIF도 멈춥니다.

`reduceMotion`은 자동으로 적용되지 않습니다. 문서 주석에도 "Unlike [disableAnimations], this flag does not automatically alter framework animations such as those controlled via [AnimationController]."라고 명시되어 있습니다. 3.50.3의 `packages/flutter` 소스에서 이 플래그를 읽는 위젯은 `CupertinoMenuAnchor` 하나뿐입니다. `reduceMotion`이 켜지면 페이드와 스와이프 스케일은 유지하고 크기 애니메이션만 뺍니다. 그리고 이 위젯도 `MediaQuery`가 아니라 플랫폼 디스패처에서 값을 직접 읽습니다. 나머지는 전부 개발자의 몫입니다.

테스트할 때 중요한 점이 하나 더 있습니다. `AnimationController`는 바인딩을 읽기 때문에, 서브트리를 `MediaQuery(data: ... disableAnimations: true)`로 감싸도 그 안의 컨트롤러는 빨라지지 **않습니다**. `MediaQueryData.disableAnimations` 문서에도 그렇게 나와 있고, 아래 테스트로도 확인했습니다.

## 세 단계를 모두 처리하는 위젯

아래 헬퍼는 두 플래그를 세 단계로 바꿉니다. `disableAnimations`를 먼저 확인하는데, 더 강한 요청이기도 하고 웹에서는 두 플래그가 항상 함께 켜지기 때문입니다. 위젯은 자식을 슬라이드와 페이드로 등장시킵니다. 동작 줄이기가 켜져 있으면 페이드만 하고, 애니메이션 끄기가 켜져 있으면 자식을 바로 보여 줍니다. `lib/motion.dart`로 저장하세요.

```dart
import 'package:flutter/widgets.dart';

/// How much motion the platform asks for, from most to least.
enum MotionPreference { full, reduced, none }

/// Reads both accessibility flags. Each `...Of` call registers a dependency
/// on one MediaQuery aspect only, so this widget rebuilds when one of these
/// two flags changes, not when the keyboard opens or the window resizes.
MotionPreference motionPreferenceOf(BuildContext context) {
  if (MediaQuery.disableAnimationsOf(context)) return MotionPreference.none;
  if (MediaQuery.reduceMotionOf(context)) return MotionPreference.reduced;
  return MotionPreference.full;
}

/// Slides [child] up and fades it in. With reduced motion it only fades.
/// With animations disabled it shows the child at once.
class EntranceTransition extends StatefulWidget {
  const EntranceTransition({
    super.key,
    required this.child,
    this.duration = const Duration(milliseconds: 300),
  });

  final Widget child;
  final Duration duration;

  @override
  State<EntranceTransition> createState() => _EntranceTransitionState();
}

class _EntranceTransitionState extends State<EntranceTransition>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller = AnimationController(
    vsync: this,
    duration: widget.duration,
  )..forward();

  late final Animation<double> _curve = CurvedAnimation(
    parent: _controller,
    curve: Curves.easeOutCubic,
  );

  late final Animation<Offset> _slide = _curve.drive(
    Tween<Offset>(begin: const Offset(0, 0.5), end: Offset.zero),
  );

  static const Animation<Offset> _still = AlwaysStoppedAnimation<Offset>(
    Offset.zero,
  );

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final MotionPreference motion = motionPreferenceOf(context);
    // Keep the same widget tree for every preference, so the child keeps
    // its state if the user changes the setting while it is on screen.
    return SlideTransition(
      position: motion == MotionPreference.full ? _slide : _still,
      child: FadeTransition(
        opacity: motion == MotionPreference.none
            ? kAlwaysCompleteAnimation
            : _curve,
        child: widget.child,
      ),
    );
  }
}
```

설계에서 짚고 넘어갈 점이 두 가지 있습니다.

**`MediaQuery.of(context)` 대신 `...Of` 메서드를 쓰세요.** `MediaQuery.of`를 쓰면 위젯이 모든 필드에 의존하게 되어, 키보드가 열리거나 창 크기가 바뀔 때도 다시 빌드됩니다. `disableAnimationsOf`와 `reduceMotionOf`는 각각 aspect 하나에만 의존합니다. 아래 테스트에서 리빌드 횟수를 세어 봅니다.

**단계와 상관없이 위젯 트리 모양을 똑같이 유지하세요.** `build`를 가장 단순하게 쓰면 `switch`로 `SlideTransition(FadeTransition(child))`, `FadeTransition(child)`, `child` 중 하나를 반환하게 됩니다. 하지만 사용자는 화면이 열려 있는 동안에도 설정을 바꿀 수 있고, 트리 모양이 달라지면 Flutter가 자식의 상태를 버립니다. 여기서는 트랜지션에 넘기는 애니메이션만 바꿉니다. 슬라이드 대신 `AlwaysStoppedAnimation(Offset.zero)`를, 페이드 대신 `kAlwaysCompleteAnimation`을 넘깁니다.

## 테스트

`flutter_test`에서는 `tester.platformDispatcher.accessibilityFeaturesTestValue`와 `FakeAccessibilityFeatures`로 플랫폼 플래그를 흉내 낼 수 있습니다. 바인딩 수준에서 값을 바꾸기 때문에, 실제 기기에서처럼 `MediaQuery`와 `AnimationController`가 모두 이 값을 봅니다. `test/motion_test.dart`로 저장하세요.

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:motion_demo/motion.dart';

const Key box = ValueKey<String>('box');

Widget entrance() => const Directionality(
  textDirection: TextDirection.ltr,
  child: Align(
    alignment: Alignment.topLeft,
    child: EntranceTransition(
      child: SizedBox(key: box, width: 100, height: 100),
    ),
  ),
);

/// Pumps the entrance, waits [elapsed], and reports the box's vertical
/// offset (px) and the fade's opacity at that moment.
Future<(double, double)> sample(WidgetTester tester, Duration elapsed) async {
  await tester.pumpWidget(entrance());
  await tester.pump(elapsed);
  final double dy = tester.getTopLeft(find.byKey(box)).dy;
  final double opacity = tester
      .widget<FadeTransition>(find.byType(FadeTransition))
      .opacity
      .value;
  return (dy, opacity);
}

void setFeatures(WidgetTester tester, FakeAccessibilityFeatures features) {
  tester.platformDispatcher.accessibilityFeaturesTestValue = features;
  addTearDown(tester.platformDispatcher.clearAccessibilityFeaturesTestValue);
}

void main() {
  const Duration half = Duration(milliseconds: 150);

  testWidgets('full motion: slides and fades', (WidgetTester tester) async {
    final (double dy, double opacity) = await sample(tester, half);
    debugPrint(
      'full     dy=${dy.toStringAsFixed(2)} opacity=${opacity.toStringAsFixed(3)}',
    );
    expect(dy, greaterThan(0));
    expect(opacity, inExclusiveRange(0, 1));
  });

  testWidgets('reduceMotion: fades in place', (WidgetTester tester) async {
    setFeatures(tester, const FakeAccessibilityFeatures(reduceMotion: true));
    final (double dy, double opacity) = await sample(tester, half);
    debugPrint(
      'reduced  dy=${dy.toStringAsFixed(2)} opacity=${opacity.toStringAsFixed(3)}',
    );
    expect(dy, 0);
    expect(opacity, inExclusiveRange(0, 1));
  });

  testWidgets('disableAnimations: shows at once', (WidgetTester tester) async {
    setFeatures(
      tester,
      const FakeAccessibilityFeatures(disableAnimations: true),
    );
    final (double dy, double opacity) = await sample(tester, Duration.zero);
    debugPrint(
      'disabled dy=${dy.toStringAsFixed(2)} opacity=${opacity.toStringAsFixed(3)}',
    );
    expect(dy, 0);
    expect(opacity, 1);
  });

  testWidgets(
    'AnimationController reads only the platform disableAnimations flag',
    (WidgetTester tester) async {
      Future<double> valueAfter(Duration elapsed) async {
        final AnimationController controller = AnimationController(
          vsync: const TestVSync(),
          duration: const Duration(milliseconds: 300),
        );
        addTearDown(controller.dispose);
        controller.forward();
        await tester.pump();
        await tester.pump(elapsed);
        return controller.value;
      }

      const Duration t = Duration(milliseconds: 20);
      final double normal = await valueAfter(t);

      tester.platformDispatcher.accessibilityFeaturesTestValue =
          const FakeAccessibilityFeatures(reduceMotion: true);
      final double reduced = await valueAfter(t);

      tester.platformDispatcher.accessibilityFeaturesTestValue =
          const FakeAccessibilityFeatures(disableAnimations: true);
      final double disabled = await valueAfter(t);
      tester.platformDispatcher.clearAccessibilityFeaturesTestValue();

      debugPrint(
        'controller value after 20 ms: normal=${normal.toStringAsFixed(3)} '
        'reduceMotion=${reduced.toStringAsFixed(3)} disableAnimations=${disabled.toStringAsFixed(3)}',
      );
      expect(reduced, normal);
      expect(disabled, 1.0);
    },
  );

  testWidgets('a MediaQuery override does not change AnimationController', (
    WidgetTester tester,
  ) async {
    late AnimationController controller;
    await tester.pumpWidget(
      MediaQuery(
        data: const MediaQueryData(disableAnimations: true, reduceMotion: true),
        child: Builder(
          builder: (BuildContext context) {
            controller = AnimationController(
              vsync: const TestVSync(),
              duration: const Duration(milliseconds: 300),
            )..forward();
            return const SizedBox();
          },
        ),
      ),
    );
    addTearDown(controller.dispose);
    await tester.pump(const Duration(milliseconds: 20));
    debugPrint(
      'override: controller value after 20 ms = ${controller.value.toStringAsFixed(3)}',
    );
    expect(controller.isCompleted, isFalse);
  });

  testWidgets('reduceMotionOf does not rebuild on unrelated changes', (
    WidgetTester tester,
  ) async {
    Widget app(MediaQueryData data) => MediaQuery(
      data: data,
      child: const Column(children: <Widget>[_AspectProbe(), _WholeProbe()]),
    );

    const MediaQueryData base = MediaQueryData();
    await tester.pumpWidget(app(base));
    // The keyboard opens: only viewInsets changes.
    await tester.pumpWidget(
      app(base.copyWith(viewInsets: const EdgeInsets.only(bottom: 300))),
    );
    // The user turns on Reduce Motion.
    await tester.pumpWidget(app(base.copyWith(reduceMotion: true)));

    debugPrint(
      'builds: reduceMotionOf=$aspectBuilds MediaQuery.of=$wholeBuilds',
    );
    expect(aspectBuilds, 2);
    expect(wholeBuilds, 3);
  });

  testWidgets('child keeps its state when the setting changes', (
    WidgetTester tester,
  ) async {
    await tester.pumpWidget(
      const Directionality(
        textDirection: TextDirection.ltr,
        child: EntranceTransition(child: _Stateful(key: box)),
      ),
    );
    final State before = tester.state(find.byKey(box));

    setFeatures(tester, const FakeAccessibilityFeatures(reduceMotion: true));
    await tester.pump();
    expect(tester.state(find.byKey(box)), same(before));

    tester.platformDispatcher.accessibilityFeaturesTestValue =
        const FakeAccessibilityFeatures(disableAnimations: true);
    await tester.pump();
    expect(tester.state(find.byKey(box)), same(before));
    // The rebuild really happened: the fade is now pinned at fully visible.
    expect(
      tester.widget<FadeTransition>(find.byType(FadeTransition)).opacity,
      same(kAlwaysCompleteAnimation),
    );
    debugPrint('state kept across full -> reduced -> none');
  });
}

int aspectBuilds = 0;
int wholeBuilds = 0;

class _AspectProbe extends StatelessWidget {
  const _AspectProbe();
  @override
  Widget build(BuildContext context) {
    aspectBuilds++;
    MediaQuery.reduceMotionOf(context);
    return const SizedBox();
  }
}

class _WholeProbe extends StatelessWidget {
  const _WholeProbe();
  @override
  Widget build(BuildContext context) {
    wholeBuilds++;
    MediaQuery.of(context);
    return const SizedBox();
  }
}

class _Stateful extends StatefulWidget {
  const _Stateful({super.key});
  @override
  State<_Stateful> createState() => _StatefulState();
}

class _StatefulState extends State<_Stateful> {
  @override
  Widget build(BuildContext context) => const SizedBox(width: 10, height: 10);
}
```

3.50.3에서 `flutter test test/motion_test.dart`를 실행한 결과입니다(`--platform chrome`에서도 같은 줄이 출력됐습니다).

```text
full     dy=6.24 opacity=0.875
reduced  dy=0.00 opacity=0.875
disabled dy=0.00 opacity=1.000
controller value after 20 ms: normal=0.067 reduceMotion=0.067 disableAnimations=1.000
override: controller value after 20 ms = 0.067
builds: reduceMotionOf=2 MediaQuery.of=3
state kept across full -> reduced -> none
00:00 +7: All tests passed!
```

숫자도 맞아떨어집니다. 150 ms(300 ms의 절반) 시점에서 `Curves.easeOutCubic`은 0.87512를 반환합니다. Flutter는 이 커브를 베지어 곡선 `Cubic(0.215, 0.61, 0.355, 1.0)`으로 정의합니다. 남은 슬라이드 오프셋은 0.5 × 100 px × (1 − 0.87512) ≈ 6.24 px입니다. `reduceMotion`에서는 페이드는 그대로 진행되지만 박스는 움직이지 않습니다. `disableAnimations`에서는 첫 프레임부터 불투명도가 1입니다. 그냥 만든 `AnimationController`는 `reduceMotion`의 영향을 받지 않습니다(20 ms 후 0.067로, 평소와 같음). `disableAnimations`에서는 300 ms의 5 %인 15 ms 만에 끝나므로 20 ms 안에 완료됩니다. `MediaQuery`로 덮어써도 컨트롤러에는 아무 변화가 없습니다. 키보드 때문에 생긴 리빌드를 `reduceMotionOf` 프로브는 건너뛰었고, `MediaQuery.of` 프로브는 건너뛰지 못했습니다.

## 트레이드오프와 한계

- **웹에서는 두 단계를 구분할 수 없습니다.** 두 플래그가 미디어 쿼리 하나에서 나오기 때문에, 위 헬퍼는 브라우저에서 항상 `none`을 반환합니다. `prefers-reduced-motion`을 켠 웹 사용자에게 아무 효과 없이 보여 주기보다 페이드를 보여 주고 싶다면, `kIsWeb`을 확인해서 웹에서는 `disableAnimations`를 `reduced`로 취급하세요. 다만 웹에서도 `AnimationController`는 `normal` 애니메이션을 5 %로 줄인다는 점을 기억해야 합니다.
- **데스크톱은 대부분 아무것도 보내지 않습니다.** 3.50.3에서 Windows와 macOS는 두 플래그 중 어느 것도 설정하지 않고, Linux는 `disableAnimations`만 설정합니다. OS 설정을 존중하고 싶은 데스크톱 앱은 플러그인이나 자체 설정이 필요합니다.
- **위젯마다 직접 적용해야 합니다.** `reduceMotion`은 그 자체로는 아무것도 바꾸지 않습니다. 페이지 전환, Hero 애니메이션, 패럴랙스 헤더, 움직이는 일러스트레이션 모두 각자 확인 코드가 필요합니다. 큰 움직임과 줌부터 살펴보세요. 체크박스 체크 표시 같은 작은 상태 변화는 덜 중요합니다.
- **3.50 이전에도 원시 플래그는 읽을 수 있지만, 의존성은 잃습니다.** 이전 SDK에서도 `View.of(context).platformDispatcher.accessibilityFeatures.reduceMotion`으로 현재 값을 읽을 수는 있습니다. 하지만 이렇게 읽어도 그 플래그에 대한 의존성은 등록되지 않습니다. 이 방법을 쓴다면 `WidgetsBindingObserver`에서 `didChangeAccessibilityFeatures`를 받아 직접 다시 빌드해야 합니다.
- **실제 기기에서는 테스트하지 않았습니다.** 표의 iOS, Android, 데스크톱 항목은 실제 하드웨어에서 설정을 바꿔 본 결과가 아니라 소스를 읽고 정리한 것입니다.

## 정리

1. Flutter 3.50은 `MediaQueryData.reduceMotion`과 `MediaQuery.reduceMotionOf`를 추가했습니다. iOS '동작 줄이기' 설정을 제대로 된 리빌드와 함께 노출합니다. 3.47에는 없습니다.
2. iOS는 `reduceMotion`만, Android와 Linux는 `disableAnimations`만, 웹은 둘 다 설정하고, Windows와 macOS는 둘 다 설정하지 않습니다. 두 플래그를 모두 확인하세요.
3. `disableAnimations`는 `MediaQuery`가 아니라 바인딩을 통해 `AnimationController`를 자동으로 빠르게 만듭니다. `reduceMotion`은 그런 일을 하지 않습니다. 움직임을 페이드로 바꾸는 일은 개발자의 몫입니다.
4. 플래그는 `...Of` 메서드로 읽고, 단계와 상관없이 위젯 트리 모양을 유지하고, `FakeAccessibilityFeatures`로 테스트하세요.

## 참고 자료

- Flutter 3.50.0 release notes ("Support reduceMotion accessibility feature in MediaQuery", #190287 수록): https://docs.flutter.dev/release/release-notes/release-notes-3.50.0
- Commit a111cd0f, "Support reduceMotion accessibility feature in MediaQuery (#190287)": https://github.com/flutter/flutter/commit/a111cd0fa9c6912521546f1d606450324e37349a
- `MediaQueryData.reduceMotion` API 문서: https://api.flutter.dev/flutter/widgets/MediaQueryData/reduceMotion.html
- `AccessibilityFeatures.reduceMotion` API 문서: https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures/reduceMotion.html
- 프레임워크 소스, 3.50.3: `packages/flutter/lib/src/widgets/media_query.dart`, `packages/flutter/lib/src/animation/animation_controller.dart`, `packages/flutter/lib/src/cupertino/menu_anchor.dart`: https://github.com/flutter/flutter/tree/3.50.3/packages/flutter/lib/src
- 엔진 소스, 3.50.3: `engine/src/flutter/shell/platform/darwin/ios/framework/Source/AccessibilityFeatures.swift`, `engine/src/flutter/shell/platform/android/io/flutter/view/AccessibilityBridge.java`, `engine/src/flutter/lib/web_ui/lib/src/engine/platform_dispatcher.dart`, `engine/src/flutter/shell/platform/linux/fl_settings_handler.cc`, `engine/src/flutter/shell/platform/windows/flutter_windows_engine.cc`: https://github.com/flutter/flutter/tree/3.50.3/engine/src/flutter
- web.dev, "prefers-reduced-motion": https://web.dev/prefers-reduced-motion
