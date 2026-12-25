---
title: "Flutter 개발자를 위한 intl4x 1.1: 로케일 파싱, Linux의 Locale.system, 그리고 테스트에서는 보이지 않는 포맷팅"
tags: [flutter, dart, i18n, testing]
english_post: /blog/intl4x-1-1-locales-native-web-tests/
---

대부분의 Flutter 앱은 날짜와 숫자를 `package:intl`로 포맷합니다. 그런데 Dart 팀은 구조가 다른 패키지도 하나 더 관리하고 있습니다. 바로 `intl4x`입니다. 네이티브 플랫폼에서는 build hook을 통해 Unicode 프로젝트의 Rust 국제화 라이브러리인 ICU4X를 호출합니다. 웹에서는 브라우저에 내장된 `Intl` 객체를 그대로 써서 JavaScript 번들 크기를 줄입니다. 1.0.0에서 상태가 "experimental"에서 "preview"로 바뀌었고, 1.1.0은 2026년 12월 21일 pub.dev에 배포됐습니다.

1.1.0 changelog는 꽤 깁니다. 그런데 대부분의 항목이 두 가지 문제로 모입니다. 네이티브 백엔드와 웹 백엔드가 서로 다른 결과를 내는 문제, 그리고 실제 시스템이 만들어 내는 로케일 문자열을 패키지가 처리하지 못하는 문제입니다. 이 글에서는 그중 앱 코드에 직접 영향을 주는 세 가지 변경과, 테스트를 처음 작성할 때 다들 한 번씩 당황하는 기존 동작 하나를 살펴봅니다.

1. `Locale.parse`가 이제 `en_US`를 받아들이고, 실패하면 `FormatException`을 던지며, `tryParse`가 추가됐습니다.
2. Linux에서 `Locale.system`이 드디어 `und`가 아닌 값을 돌려줍니다.
3. 네이티브에서 부호 표시를 반올림 뒤에 적용하므로 `-0.4`가 더 이상 `-0`으로 찍히지 않습니다.
4. `package:test`와 `flutter test` 안에서는 opt-in하지 않으면 intl4x가 실제로 포맷하지 않습니다.

아래 내용은 모두 Linux에서 Dart VM, Node, headless Chrome, `flutter test`로 직접 실행해 확인했습니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Dart SDK | 3.14.5 stable (단독 설치, Linux x64) |
| Flutter | 3.50.4 stable (Dart 3.14.4) |
| intl4x | 1.1.0 (icu4x 2.4.0), 비교용 1.0.1 (icu4x 2.3.2) |
| test | 1.34.0 |
| hooks / code_assets | 2.2.0 / 2.2.0 |
| Node.js | 22.24.0 (`dart test -p node`용) |
| Chrome | Chrome for Testing 159.0.8154.112 (`dart test -p chrome`용) |

출력은 모두 이 환경에서 실행한 결과를 그대로 복사했습니다.

## 배경: 하나의 API, 두 개의 백엔드

intl4x는 기능마다 진입점이 따로 있습니다. `package:intl4x/locale.dart`, `number_format.dart`, `datetime_format.dart`, `plural_rules.dart` 같은 식입니다. 각 진입점은 conditional import로 구현을 고릅니다. 예를 들어 `locale.dart`는 `locale_4x.dart`를 import하고, `dart.library.js_interop`이 있으면 `locale_ecma.dart`를 대신 import합니다. 그래서 같은 `Locale.parse('de-DE')`가 Android, iOS, 데스크톱에서는 ICU4X 로케일 객체를, 웹에서는 JavaScript `Intl.Locale`을 만듭니다.

네이티브에서 쓰는 ICU4X 라이브러리는 `package:icu4x`의 build hook이 준비합니다. 이 패키지의 README에 따르면 기본 동작은 ICU4X GitHub releases에서 대상 플랫폼용 prebuilt 라이브러리를 내려받아 SHA-256 해시를 검사하는 것입니다. 로컬 바이너리나 체크아웃을 지정할 수도 있습니다. 저는 `pubspec.yaml`에 `hooks:` 섹션을 넣지 않고 기본값으로 썼고, `dart run`, `dart test`, `flutter test` 모두 "Running build hooks..."를 출력한 뒤 정상 동작했습니다. CI에서 github.com에 접근할 수 없다면 `local` 모드를 써야 합니다.

Dart 예제 프로젝트의 pubspec은 이게 전부입니다.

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

## 1. 외부에서 들어오는 로케일 문자열 파싱

로케일 문자열은 여러 형식으로 앱에 들어옵니다. 백엔드에서는 `en_US`, 브라우저에서는 `en-US`, Linux 환경 변수에서는 `en_US.UTF-8` 같은 식입니다. 1.0.1의 `Locale.parse`는 문자열을 그대로 ICU4X에 넘겼습니다. 아래 스크립트를 1.0.1로 실행해 보겠습니다.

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

문제가 두 가지 보입니다. 밑줄을 받아들이지 않습니다. 그리고 에러가 `FormatException`이 아니라 `package:icu4x`의 enum인 `LocaleParseError`라서 `on FormatException`으로는 잡히지 않습니다.

1.1.0은 파싱 전에 `_`를 `-`로 바꾸고(두 백엔드 모두), ICU4X 에러를 `FormatException('Invalid locale identifier: ...')`으로 바꿔 던지며, 실패 시 `null`을 돌려주는 `Locale.tryParse`를 추가했습니다. `maximized`, `minimized`, `canonicalized` getter도 새로 생겼습니다. 아래 테스트는 각 백엔드가 몇 가지 입력을 어떻게 처리하는지 출력합니다.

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

`dart test -p vm`, `-p node`, `-p chrome`로 실행한 결과입니다.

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

대부분의 줄은 같고, likely-subtags 데이터도 일치합니다(`sr`은 `sr-Cyrl-RS`가 되고, `zh-Hant-TW`는 `zh-TW`로 줄어듭니다). 다른 건 `iw-IL` 줄입니다. `iw`는 히브리어의 옛 코드입니다. 브라우저의 `Intl.Locale`은 객체를 만드는 순간 이를 `he`로 정규화합니다. Node에서도 `new Intl.Locale('iw-IL').toString()`은 `he-IL`을 돌려줍니다. 반면 ICU4X는 입력한 태그를 그대로 두고, `canonicalized`를 호출해야만 바꿉니다. `Locale.==`는 `toLanguageTag()`를 비교하므로 두 로케일은 웹에서는 같고 네이티브에서는 다릅니다.

실무에서는 이렇게 하면 됩니다. 로케일을 map의 key로 쓰거나 저장된 값과 비교한다면 먼저 `.canonicalized`를 호출하세요. 그러면 두 백엔드 모두 `he-IL`이 됩니다.

`C`가 파싱되지 않는다는 점도 기억해 두세요. 다음 절에서 중요해집니다.

## 2. Linux의 Locale.system

`Locale.system`은 모든 포매터의 `locale:` 파라미터 기본값입니다. 네이티브에서는 `Platform.localeName`에서 시작합니다. Linux에서는 이 값이 `LANG` 환경 변수에서 오고, `en_US.UTF-8` 같은 POSIX 이름이 들어 있습니다. 1.0.1의 getter는 `Locale.parse(Platform.localeName)`를 시도하고, 에러가 나면 무조건 `und`(undetermined)로 fallback했습니다. POSIX 이름은 BCP 47로 파싱될 수 없으니 Linux에서는 항상 `und`가 나왔습니다.

1.1.0은 `lib/src/locale/platform_locale_name.dart`에 변환 함수 `platformLocaleNameToBcp47`을 추가했습니다. codeset을 떼어 내고, glibc modifier를 변환하고(`@latin`은 `Latn` 스크립트, `@euro`는 `-u-cu-eur`), `de-DE_phoneb` 같은 Windows 정렬 순서 접미사와 `@calendar=japanese` 같은 Apple 키워드도 처리합니다. `C`와 `POSIX`에는 `und`를 돌려줍니다. Linux 경우는 이 스크립트로 확인했습니다.

```dart
import 'dart:io';

import 'package:intl4x/locale.dart';

void main() {
  print('${Platform.localeName} -> ${Locale.system}');
}
```

`LANG` 값마다 한 번씩 실행했습니다(`LANG=... dart run bin/system.dart`). 1.0.1 결과입니다.

```text
en_US.UTF-8 -> und
sr_RS.UTF-8@latin -> und
de_DE@euro -> und
C -> und
```

1.1.0 결과입니다.

```text
en_US.UTF-8 -> en-US
sr_RS.UTF-8@latin -> sr-Latn-RS
de_DE@euro -> de-DE-u-cu-eur
C -> und
```

이 변경은 주로 Dart CLI, 서버, Linux용 Flutter 데스크톱 앱에 영향을 줍니다. Flutter 앱이라면 1.1.0의 `Locale.system` 문서에 나오는 경고를 봐야 합니다. Android에서는 `Platform.localeName`이 기기 로케일을 반영하지 않으니, `PlatformDispatcher.instance.locale.toLanguageTag()`로 로케일을 명시적으로 넘기라고 권장합니다. Android와 Windows, Apple 분기는 테스트하지 않았고 코드만 읽었습니다.

위젯 안에서 보통 필요한 로케일은 시스템 로케일이 아니라 `Localizations`의 로케일입니다. 둘은 다를 수 있습니다. 그리고 Flutter의 `Locale`과 intl4x의 `Locale`은 이름만 같은 다른 클래스이므로 intl4x는 prefix를 붙여 import하세요.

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

`PluralRules.select`의 `exact:` 인자도 1.1.0에서 새로 생겼습니다. ICU MessageFormat의 "=0"처럼, 특정 숫자에 복수형 범주 대신 전용 문구를 붙일 때 씁니다.

## 3. 반올림 뒤에 적용되는 부호 표시

UI에서 자주 쓰는 경우가 "+3", "-1" 같은 변화량 표시입니다. `SignDisplay.exceptZero`에 소수점은 없이 씁니다. 1.1.0 이전에는 네이티브 백엔드가 반올림 전에 부호를 정했습니다. 그래서 `-0.4`는 0으로 반올림되면서도 마이너스 부호를 달고 있었습니다. 아래가 테스트입니다(`real` helper는 다음 절에서 설명합니다).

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

1.0.1에서는 같은 Flutter 위젯이 폰에서는 `-0`, 브라우저에서는 `0`을 보여 줬을 겁니다. 1.1.0에서는 둘 다 `0`을 출력하고, changelog 설명대로 ECMA-402의 동작과 같아졌습니다.

## 4. 테스트에서는 포맷된 텍스트 대신 placeholder가 나온다

1.1.0에서 새로 생긴 동작은 아니지만, 위 코드에 대한 테스트를 쓰기 전에 꼭 알아야 합니다. intl4x는 자신이 `package:test`의 declarer zone 안에서 실행 중인지 확인합니다. `flutter_test`도 테스트를 그런 zone 안에서 실행합니다. zone 안이라면 대부분의 포매터가 실제 결과 대신 placeholder를 돌려줍니다. `CartSummary`의 위젯 테스트입니다.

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

`flutter test`와 `flutter test --dart-define=intl4x.brittle_i18n_testing=true`를 차례로 실행한 결과입니다.

```text
00:00 +0: empty cart
0 items · 2026-12-26 00:00:00.000//en-US
00:00 +1: All tests passed!
00:00 +0: empty cart
Your cart is empty · 12/26/26
00:00 +1: All tests passed!
```

기본 상태에서 날짜 포매터는 `DateTime.toString()` 뒤에 `//`와 로케일을 붙여 돌려줍니다. `PluralRules.select`는 항상 `other`를 돌려줍니다. 새 `exact` map도 건너뜁니다. `select` 안에서 테스트 여부 검사가 `exact` 조회보다 먼저 있기 때문입니다. 그래서 앱에서는 빈 장바구니 문구가 제대로 나오는데도 "빈 장바구니면 안내 문구가 보인다"는 테스트는 실패합니다.

이유는 `lib/src/test_checker.dart`에 적혀 있습니다. 실제 출력은 CLDR 데이터가 업데이트될 때마다 바뀌고 브라우저와 OS 버전마다 다릅니다. 그래서 패키지가 일반적인 테스트 assertion에서 실제 출력을 빼 둔 것입니다. opt-in 방법은 두 가지입니다.

- 컴파일 타임 define `intl4x.brittle_i18n_testing=true`. 위에서 보듯 `flutter test --dart-define=...`으로는 동작했습니다. 일반 `dart test`에서는 `dart -Dintl4x.brittle_i18n_testing=true test`로 실행해도 제 환경에서는 placeholder가 그대로 나왔습니다. define을 전달하는 `dart test` 옵션은 찾지 못했습니다.
- zone 값 `#test.allowFormatting: true`. 위의 `real` helper가 쓰는 방법이고, intl4x 자체 테스트도 이 방법을 씁니다. 제가 시도한 모든 플랫폼의 `dart test`에서 동작했습니다. 다만 README에는 없고 `src/` 안의 doc comment에만 나오므로, 언제든 바뀔 수 있는 내부 hook으로 보는 게 좋습니다.

제 의견은 이렇습니다. 앱 로직(어떤 로케일을 넘기는지, 어떤 분기를 타는지)은 placeholder 상태에서 테스트하세요. 실제 포맷은 golden 테스트에서만 켜고, CLDR 데이터가 바뀌면 그 테스트도 갱신해야 한다는 점을 받아들이세요.

## 트레이드오프와 한계

- **Preview 상태.** README는 breaking change가 없을 거라고 약속하지만 아직 빠진 기능이 있습니다. README는 compact, percent, unit, currency 포맷과 일부 display name을 미완성으로 적고 있고, 1.1.0 소스에도 "Not implemented on native yet" 표시가 세 군데 있습니다. 어떤 포매터에 의존하기 전에 doc comment를 확인하세요.
- **백엔드 차이는 아직 남아 있습니다.** changelog에 따르면 1.1.0은 여러 차이를 고쳤습니다(부호 표시, Linux의 `Locale.system`, 웹의 DST gap과 2월 29일 처리). 하지만 위의 `iw-IL` 줄에서 보듯 일부는 남아 있습니다. 출력은 웹에서는 브라우저의 `Intl` 데이터에, 네이티브에서는 번들된 ICU4X 데이터에 따라 달라집니다.
- **Build hook 다운로드.** 기본 설정에서 네이티브 빌드는 GitHub에서 바이너리를 내려받습니다. CI와 오프라인 빌드에서는 미리 대비하세요.
- **이 글에서 테스트하지 않은 것:** Android, iOS, macOS, Windows 기기, Flutter web, `dart2wasm`. 위의 네이티브 결과는 모두 Linux x64에서 나왔습니다.

제 의견으로는, 이미 `package:intl`과 `flutter_localizations`로 만든 Flutter 앱이라면 아직 마이그레이션할 때는 아닙니다. intl4x는 VM과 웹에서 모두 돌아야 하는 새 순수 Dart 코드나, 네이티브에서 ICU4X 데이터를 쓰고 싶은 경우에 잘 맞습니다. 도입한다면 1.1.0부터 시작하세요.

## 정리

- 직접 통제하지 않는 로케일 문자열을 파싱한다면 1.1.0으로 올리세요. `Locale.tryParse`는 `_`를 받아들이고, ICU4X enum을 던지는 대신 `null`을 돌려줍니다.
- 비교하기 전에 canonicalize하세요. 네이티브에서는 `Locale.parse('iw-IL') != Locale.parse('he-IL')`이지만 웹에서는 둘이 같습니다.
- Linux에서 `Locale.system`은 이제 `LANG` 값을 변환합니다. Flutter에서는 `Localizations`나 `PlatformDispatcher`의 로케일을 넘기세요.
- `SignDisplay.exceptZero`에서 0으로 반올림되는 값은 이제 모든 백엔드에서 `0`으로 출력됩니다.
- 테스트에서 intl4x는 기본적으로 placeholder를 돌려주고, `PluralRules.select`는 항상 `other`를 돌려줍니다. Flutter golden 테스트에서는 `--dart-define=intl4x.brittle_i18n_testing=true`를 쓰세요.

## References

- intl4x changelog (1.1.0과 1.0.x 항목): https://pub.dev/packages/intl4x/changelog
- pub.dev의 intl4x 1.1.0 (배포일, 소스를 읽은 아카이브): https://pub.dev/packages/intl4x/versions/1.1.0
- intl4x README (백엔드, preview 상태, 한계): https://pub.dev/packages/intl4x
- `Locale` API 문서: https://pub.dev/documentation/intl4x/latest/locale/Locale-class.html
- `Locale.system` 문서 (Android 관련 주의): https://pub.dev/documentation/intl4x/latest/locale/Locale/system.html
- `test_checker.dart` (테스트 감지와 opt-in 방법): https://raw.githubusercontent.com/dart-lang/i18n/main/pkgs/intl4x/lib/src/test_checker.dart
- `platform_locale_name.dart` (POSIX/Windows/Apple 변환): https://raw.githubusercontent.com/dart-lang/i18n/main/pkgs/intl4x/lib/src/locale/platform_locale_name.dart
- icu4x Dart 패키지 (빌드 모드, 기본 fetch): https://pub.dev/packages/icu4x
- MDN, `Intl.Locale` (웹 백엔드의 로케일 객체): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale
- Flutter 릴리스 매니페스트 (3.50.4, Dart 3.14.4): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
