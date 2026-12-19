---
title: "Flutter 3.50 adds MediaQuery.reduceMotion: honoring iOS Reduce Motion without breaking Android or the web"
tags: [flutter, accessibility, animation, mediaquery]
---

Some people get dizzy or nauseous from motion on screen: slides, zooms, parallax. iOS has a "Reduce Motion" switch for them, browsers have the `prefers-reduced-motion` media query, and Android has "Remove animations". Until Flutter 3.50, a Flutter widget could only follow the Android-style flag through `MediaQuery`. The iOS flag existed in `dart:ui`, but no `MediaQuery` field exposed it, so widgets had nothing to depend on when it changed.

Flutter 3.50 adds `MediaQueryData.reduceMotion`, plus `MediaQuery.reduceMotionOf` and `MediaQuery.maybeReduceMotionOf`. The change is small, but using it well means knowing what each platform actually sends and what the framework does with each flag. Those turn out to differ quite a bit. This post covers both, with a reusable widget and tests you can run.

## Versions used

| Component | Version |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3), framework revision `493b58a7f9` |
| Older SDK, for comparison | Flutter 3.47.9 (Dart 3.13.7) |
| Browsers for the web checks | Chromium 158.0.8127.107 bundled with Playwright 1.63; Chrome for Testing 158.0.8127.107 for `flutter test --platform chrome` |
| Machine | Linux x64 |

Both SDKs were cloned from `flutter/flutter` at their release tags. Every output below was copied from a real run. I did not run anything on a phone, a simulator or a desktop window. The per-platform claims come from reading the 3.50.3 engine source, except the web, which I checked in a browser.

## Background: two flags, not one

`dart:ui` has had both flags in `AccessibilityFeatures` for a long time:

- **`disableAnimations`**: "The platform is requesting that animations be disabled or reduced as much as possible."
- **`reduceMotion`**: "The platform is requesting that certain animations be simplified and parallax effects removed."

These are different requests. "Disable" means: get to the end state quickly. "Reduce motion" means: you may still animate, but avoid movement. The new `MediaQueryData.reduceMotion` docs put it this way: animations should be "reduced or replaced with cross-fades in preference to motion effects". A fade is fine; a slide or zoom is not.

`MediaQueryData` has had `disableAnimations` for years. The commit that added `reduceMotion` (flutter/flutter#190287, by Chris Bracken, merged on 31 July 2026, listed in the 3.50.0 release notes) explains the gap: the iOS flag "already exists at the engine layer … but it was never surfaced on MediaQueryData." The only framework widget that used it read it straight from the platform dispatcher. The commit adds three things, and does not change the engine:

- the `MediaQueryData.reduceMotion` field, filled in by `MediaQueryData.fromView` from `platformDispatcher.accessibilityFeatures.reduceMotion`
- `MediaQuery.reduceMotionOf(context)` and `MediaQuery.maybeReduceMotionOf(context)`
- a new `reduceMotion` aspect, so a widget that calls `reduceMotionOf` only rebuilds when this one field changes

On 3.47.9 none of these exist. My sample fails to compile there with `Member not found: 'MediaQuery.reduceMotionOf'`. A package that supports older Flutter versions needs a raised SDK lower bound before it can use the new API.

## What each platform actually sends

The flags only help if the platform sets them. I read the embedders in the 3.50.3 engine source:

| Platform | `disableAnimations` | `reduceMotion` | Source |
|---|---|---|---|
| iOS | never set | `UIAccessibility.isReduceMotionEnabled` | `AccessibilityFeatures.swift` |
| Android | `Settings.Global.TRANSITION_ANIMATION_SCALE` is `0` | never set (`REDUCE_MOTION(1 << 4), // NOT SUPPORTED`) | `AccessibilityBridge.java` |
| Web | `(prefers-reduced-motion: reduce)` | the same media query | `platform_dispatcher.dart` (web_ui) |
| Linux | `enable-animations` setting is off | never set | `fl_settings_handler.cc` |
| Windows | never set (only high contrast is sent) | never set | `flutter_windows_engine.cc` |
| macOS | I found no code that sends accessibility features | | `shell/platform/darwin/macos` |

Three things stand out.

**iOS and Android don't overlap.** An app that only checks `disableAnimations` ignores every iOS user with Reduce Motion on. An app that only checks the new `reduceMotion` ignores Android. You need both.

**The web sets both flags at once.** The engine's comment says: "There's no distinction on the web between 'reduceMotion' and 'disableAnimations', so we set both at the same time." I checked this in a release web build (CanvasKit) with Playwright's `reducedMotion` emulation. The probe app prints both flags every time its `MediaQuery` changes:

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

I served `build/web` from `flutter build web -t lib/web_probe.dart --no-web-resources-cdn` on localhost and drove it with this Node script. The `require` path points at the Playwright install on my machine, so adjust it for yours:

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

Both flags follow the media query, at startup and when it changes while the page is open.

**The `dart:ui` docs are out of date.** The doc comment on `AccessibilityFeatures.reduceMotion` in 3.50.3 still says "Only supported on iOS", but the web engine sets it too, as the run above shows.

## What the framework does with each flag

The two flags are not handled the same way inside the framework.

`disableAnimations` is applied automatically. `AnimationController` checks `SemanticsBinding.instance.disableAnimations`, not `MediaQuery`. When the flag is on and the controller's `animationBehavior` is `AnimationBehavior.normal` (the default for the `AnimationController` constructor), `forward()`, `reverse()` and `animateTo()` run at 5 % of their duration (`final scale = animationBehavior._enableAnimations ? 1.0 : 0.05;`). `fling()` multiplies its velocity by 200 instead. `AnimationController.unbounded` defaults to `AnimationBehavior.preserve`, which opts out. The `Image` docs also say animated GIFs pause when `MediaQueryData.disableAnimations` is set.

`reduceMotion` is not applied automatically. Its doc comment says so: "Unlike [disableAnimations], this flag does not automatically alter framework animations such as those controlled via [AnimationController]." In the 3.50.3 `packages/flutter` source, the only widget that reads it is `CupertinoMenuAnchor`. With `reduceMotion` on, it keeps the fade and the swipe scaling but drops the size animation. It reads the platform dispatcher directly, not `MediaQuery`. Everything else is up to you.

One more detail matters for testing. Because `AnimationController` reads the binding, wrapping a subtree in `MediaQuery(data: ... disableAnimations: true)` does **not** speed up its controllers. The `MediaQueryData.disableAnimations` docs say this, and the test below confirms it.

## A widget that handles all three levels

The helper below turns the two flags into three levels. `disableAnimations` comes first, because it is the stronger request, and because on the web both flags are always set together. The widget slides and fades its child in. With reduced motion it only fades. With animations disabled it shows the child at once. Save it as `lib/motion.dart`:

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

Two design choices are worth explaining.

**Use the `...Of` methods, not `MediaQuery.of(context)`.** `MediaQuery.of` makes the widget depend on every field, so it rebuilds when the keyboard opens or the window resizes. `disableAnimationsOf` and `reduceMotionOf` each depend on one aspect only. The test below counts the rebuilds.

**Keep the widget tree the same for every level.** The obvious way to write `build` is a `switch` that returns `SlideTransition(FadeTransition(child))`, `FadeTransition(child)` or plain `child`. But users can change the setting while your screen is open, and a different tree shape would make Flutter throw away the child's state. Here only the animations passed to the transitions change: `AlwaysStoppedAnimation(Offset.zero)` instead of the slide, and `kAlwaysCompleteAnimation` instead of the fade.

## Testing it

`flutter_test` can fake the platform flags with `tester.platformDispatcher.accessibilityFeaturesTestValue` and `FakeAccessibilityFeatures`. This sets them at the binding level, so `MediaQuery` and `AnimationController` both see them, as they would on a device. Save this as `test/motion_test.dart`:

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

Output of `flutter test test/motion_test.dart` on 3.50.3 (the same lines came out with `--platform chrome`):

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

The numbers check out. At 150 ms (half of 300 ms), `Curves.easeOutCubic`, which Flutter defines as the Bézier curve `Cubic(0.215, 0.61, 0.355, 1.0)`, returns 0.87512. The slide's remaining offset is 0.5 × 100 px × (1 − 0.87512) ≈ 6.24 px. With `reduceMotion`, the fade runs as before but the box does not move. With `disableAnimations`, the box shows at full opacity on the first frame. A bare `AnimationController` is unaffected by `reduceMotion` (0.067 after 20 ms, the same as normal). With `disableAnimations` it finishes inside 20 ms, because 5 % of 300 ms is 15 ms. A `MediaQuery` override changes nothing for the controller. The `reduceMotionOf` probe skipped the rebuild caused by the keyboard; the `MediaQuery.of` probe did not.

## Trade-offs and limitations

- **On the web you can't tell the two levels apart.** Both flags come from one media query, so the helper above always returns `none` in a browser. If you want a fade instead of nothing for web users with `prefers-reduced-motion`, check `kIsWeb` and treat `disableAnimations` as `reduced` there. Remember that `AnimationController` will still shorten `normal` animations to 5 % on the web.
- **Desktop mostly sends nothing.** Windows and macOS never set either flag in 3.50.3, and Linux only sets `disableAnimations`. Desktop apps that want to respect the OS setting need a plugin or a setting of their own.
- **You have to opt in, widget by widget.** `reduceMotion` changes nothing by itself. Your page transitions, hero animations, parallax headers and animated illustrations all need their own check. Look first at large movements and zooms. Small state changes, like a checkbox tick, matter less.
- **Before 3.50 you can read the raw flag, but you lose the dependency.** On older SDKs, `View.of(context).platformDispatcher.accessibilityFeatures.reduceMotion` returns the current value, but reading it registers no dependency on that flag. If you go that way, listen for `didChangeAccessibilityFeatures` in a `WidgetsBindingObserver` and rebuild yourself.
- **I did not test on devices.** The iOS, Android and desktop rows in the table come from reading the source, not from switching the settings on real hardware.

## Takeaways

1. Flutter 3.50 adds `MediaQueryData.reduceMotion` and `MediaQuery.reduceMotionOf`. They expose the iOS Reduce Motion setting with proper rebuilds. On 3.47 they don't exist.
2. iOS sets only `reduceMotion`, Android and Linux only `disableAnimations`, the web both, and Windows and macOS neither. Check both flags.
3. `disableAnimations` speeds up `AnimationController` automatically, through the binding and not through `MediaQuery`. `reduceMotion` never does. Swapping motion for a fade is your job.
4. Read the flags with the `...Of` methods, keep the widget tree the same for every level, and test with `FakeAccessibilityFeatures`.

## References

- Flutter 3.50.0 release notes (lists "Support reduceMotion accessibility feature in MediaQuery", #190287): https://docs.flutter.dev/release/release-notes/release-notes-3.50.0
- Commit a111cd0f, "Support reduceMotion accessibility feature in MediaQuery (#190287)": https://github.com/flutter/flutter/commit/a111cd0fa9c6912521546f1d606450324e37349a
- `MediaQueryData.reduceMotion` API docs: https://api.flutter.dev/flutter/widgets/MediaQueryData/reduceMotion.html
- `AccessibilityFeatures.reduceMotion` API docs: https://api.flutter.dev/flutter/dart-ui/AccessibilityFeatures/reduceMotion.html
- Framework source, 3.50.3: `packages/flutter/lib/src/widgets/media_query.dart`, `packages/flutter/lib/src/animation/animation_controller.dart`, `packages/flutter/lib/src/cupertino/menu_anchor.dart`: https://github.com/flutter/flutter/tree/3.50.3/packages/flutter/lib/src
- Engine source, 3.50.3: `engine/src/flutter/shell/platform/darwin/ios/framework/Source/AccessibilityFeatures.swift`, `engine/src/flutter/shell/platform/android/io/flutter/view/AccessibilityBridge.java`, `engine/src/flutter/lib/web_ui/lib/src/engine/platform_dispatcher.dart`, `engine/src/flutter/shell/platform/linux/fl_settings_handler.cc`, `engine/src/flutter/shell/platform/windows/flutter_windows_engine.cc`: https://github.com/flutter/flutter/tree/3.50.3/engine/src/flutter
- web.dev, "prefers-reduced-motion": https://web.dev/prefers-reduced-motion
