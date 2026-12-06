---
title: "flutter/material.dart가 deprecated 됐다: material_ui, cupertino_ui 패키지로 옮기기"
tags: [flutter, dart, material, migration]
english_post: /blog/flutter-material-ui-cupertino-ui-migration/
---

Flutter가 존재한 이래 거의 모든 앱의 첫 줄은 이거였다.

```dart
import 'package:flutter/material.dart';
```

Flutter 3.50에서 이 import가 deprecated 됐다. Material과 Cupertino는 이제 pub.dev의 독립 패키지 `material_ui`, `cupertino_ui`로 옮겨 갔고, 프레임워크 안에 있던 사본은 동결됐다. 아직 삭제된 건 아니지만 방향은 분명하다.

이 글에서는 Flutter가 왜 디자인 라이브러리를 분리했는지, 일정이 어떻게 진행됐는지, 그리고 무엇보다 마이그레이션할 때 실제로 무엇이 깨지고 어떻게 고치는지를 정리한다.

## 왜 디자인 시스템을 분리했나

Material과 Cupertino가 SDK에 들어 있으면 시작하기는 쉽지만, 디자인 업데이트가 SDK 릴리스 일정에 묶인다. 공식 [마이그레이션 가이드](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui)가 꼽는 문제는 이렇다.

- 위젯 버그 수정이나 새 컴포넌트가 분기마다 나오는 Flutter SDK 릴리스로만 배포될 수 있었다.
- 일반 Dart 패키지에 비해 기여 속도가 느렸다.
- 엔진과 프레임워크를 올리지 않고는 디자인 라이브러리만 업데이트할 수 없었다.

Flutter 팀의 발표 글 ["Material and Cupertino decoupling are here"](https://flutter.dev/blog/decoupling-material-cupertino)(2026년 9월 9일)는 현실적인 이유를 하나 더 든다. 보안 수정 때문에 Flutter를 올리면 Material의 시각적 변경까지 딸려 와서, 팀들이 몇 주씩 업그레이드를 못 하는 일이 잦았다는 것이다. 게다가 stable 릴리스가 대략 3개월마다 나오다 보니, 마감 직후에 들어간 수정은 16주 가까이 기다려야 할 수도 있었다.

독립 패키지가 된 `material_ui`와 `cupertino_ui`는 자기 일정대로 릴리스할 수 있고(문서에 따르면 주간 릴리스가 계획돼 있다), 시맨틱 버저닝을 따르며, [`flutter/packages`](https://github.com/flutter/packages) 저장소에서 기여를 받는다. 팀은 Material이나 Cupertino의 우선순위를 낮추는 게 *아니라고* 분명히 했다. Material 3 Expressive와 Liquid Glass 작업도 진행 중이다. 또 이번 작업의 일부는 기본 `widgets` 라이브러리의 빈틈을 채워서 다른 디자인 시스템을 만들기 쉽게 하는 것이다.

## 일정

계획이 중간에 조금 바뀌었기 때문에 공식 자료 기준으로 정리하면 이렇다.

| 시점 | 내용 | 출처 |
|---|---|---|
| 2026년 4월 7일 | `flutter/flutter`의 Material/Cupertino 기여 동결 | [코드 동결 글](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze) |
| Flutter 3.44 | SDK 사본 동결 적용 | [마이그레이션 가이드](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) |
| Flutter 3.47 (2026년 8월) | `material_ui`, `cupertino_ui` 1.0 공개, 선택적 마이그레이션 | [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47) |
| Flutter 3.50 (2026년 11월) | 프레임워크 내장 라이브러리 공식 deprecated | [마이그레이션 가이드](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) |
| 미정 | 프레임워크에서 삭제 (날짜 미발표) | [분리 발표 글](https://flutter.dev/blog/decoupling-material-cupertino) |

1.0.0 버전은 동결된 프레임워크 코드와 똑같이 맞춰서 나왔기 때문에, 마이그레이션은 그대로 갈아 끼우는(drop-in) 변경을 목표로 설계됐다. 이 글을 쓰는 시점에 pub.dev의 `material_ui` 문서는 1.11.1 버전이다. 패키지는 이미 동결 코드에서 한참 나아갔다.

참고로 4월 동결 글에는 deprecation이 "3.44 다음 stable 릴리스"에 온다고 적혀 있었다. 현재 마이그레이션 가이드는 공식 deprecation을 3.50으로 명시하고 있으니, 마이그레이션 가이드를 기준으로 보자.

## 1단계: `dart fix`로 자동 마이그레이션

마이그레이션은 대부분 기계적이다. Flutter가 전용 fix 규칙을 제공한다.

```console
$ dart fix --apply --code=migrate_design_widgets
```

이 명령이 import를 바꿔 준다.

```dart
// Before
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';

// After
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:material_ui/material_ui.dart';
```

`dart fix`가 `pubspec.yaml`에 의존성을 추가해 주지 않으면 직접 추가한다.

```console
$ flutter pub add material_ui
$ flutter pub add cupertino_ui   # Cupertino 위젯을 쓸 때만
```

그다음 `dart fix --apply`를 한 번 더 돌려서 import 정렬 같은 나머지 수정까지 반영한다.

클래스 이름은 바뀌지 않는다. `MaterialApp`, `Scaffold`, `ThemeData`, `ColorScheme` 모두 그대로이고, 어느 라이브러리에서 오는지만 바뀐다. 마이그레이션 후의 최소 앱은 import만 빼면 예전과 똑같다.

```dart
import 'package:material_ui/material_ui.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF6750A4)),
      ),
      home: const Scaffold(body: Center(child: Text('Hello, material_ui'))),
    );
  }
}
```

## 2단계: 다국어(localizations) — 실제로 깨지는 부분

앱이 여러 언어를 지원한다면 여기를 주의 깊게 봐야 한다. Material과 Cupertino의 localization delegate가 `flutter_localizations`에서 *빠져나와* 디자인 패키지 *안으로* 들어갔다.

예전 설정:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_localizations/flutter_localizations.dart';

MaterialApp(
  localizationsDelegates: const <LocalizationsDelegate<dynamic>>[
    GlobalCupertinoLocalizations.delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ],
  // ...
);
```

새 설정은 더 짧다.

```dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  // ...
);
```

복수형인 `GlobalMaterialLocalizations.delegates`에는 Material, Cupertino, Widgets delegate가 모두 들어 있다.

마이그레이션 가이드가 짚는 함정은 세 가지다.

**모호한 import.** `dart fix`는 새 import를 추가하지만 `package:flutter_localizations/flutter_localizations.dart`는 지우지 않는다. 이 라이브러리가 자기 버전의(deprecated) `GlobalMaterialLocalizations`, `GlobalCupertinoLocalizations`를 여전히 export하기 때문에 `ambiguous_import` 에러가 난다. import를 지우거나, `GlobalWidgetsLocalizations`가 아직 필요하면 범위를 좁힌다.

```dart
import 'package:flutter_localizations/flutter_localizations.dart'
    show GlobalWidgetsLocalizations;
import 'package:material_ui/material_ui.dart';
```

**Material 위젯을 쓰는 `CupertinoApp`.** `GlobalCupertinoLocalizations.delegates`에는 `MaterialLocalizations` delegate가 없고, `CupertinoApp`은 `MaterialApp`과 달리 기본 delegate를 추가해 주지 않는다. `CupertinoApp` 안에 Material 위젯이 하나라도 있다면 `GlobalMaterialLocalizations.delegates`를 써야 "No MaterialLocalizations found" 에러를 피할 수 있다.

**3.50의 `flutter gen-l10n`.** 생성된 `app_localizations.dart`가 여전히 `flutter_localizations`를 import하고, deprecated delegate로 `AppLocalizations.localizationsDelegates`를 만든다. 영어는 앱이 영어 전용 기본값으로 대체하기 때문에 계속 동작하지만, **영어가 아닌 로케일은 런타임에 실패한다.** 영어로 테스트하면 통과하기 때문에 가장 고약한 함정이다. 수정([flutter/flutter#191072](https://github.com/flutter/flutter/issues/191072))이 stable에 들어올 때까지는 목록을 직접 만들자.

```dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';

MaterialApp(
  localizationsDelegates: const [
    AppLocalizations.delegate,
    ...GlobalMaterialLocalizations.delegates,
  ],
  supportedLocales: AppLocalizations.supportedLocales,
  // ...
);
```

그리고 `l10n.yaml`에 header를 추가해서 생성 파일의 deprecation 경고를 끈다.

```yaml
header: '// ignore_for_file: deprecated_member_use'
```

`gen-l10n` 수정이 포함된 Flutter 릴리스로 올라가면 이 header는 지우면 된다.

## 3단계: 아직 마이그레이션하지 않은 서드파티 패키지

앱은 의존성보다 먼저 마이그레이션할 수 있다. 다만 미묘한 점이 있다. `package:flutter/material.dart`의 타입과 `package:material_ui`의 타입은 이름이 같아도 Dart 컴파일러 입장에서는 *서로 다른 타입*이다.

`Theme.of(context)`나 `MaterialLocalizations.of(context)`처럼 context에서 디자인 상태를 *읽기만* 하는 의존성을 위해 임시 브리지가 제공된다. `MaterialUiCompatibilityBridge`(그리고 `CupertinoUiCompatibilityBridge`)가 테마와 localization 데이터를 주입해서, 마이그레이션 안 된 위젯도 그 값을 찾을 수 있게 해 준다.

```dart
MaterialApp(
  builder: (BuildContext context, Widget? child) {
    // ignore: deprecated_member_use
    return MaterialUiCompatibilityBridge(child: child!);
  },
  home: const HomeScreen(),
);
```

브리지는 전환기 동안만 쓰라고 일부러 deprecated로 만들어졌다. 그래서 `deprecated_member_use` 경고가 뜨고, 의존성이 따라오면 제거해야 한다.

브리지가 **해결하지 못하는** 경우도 있다. 의존성의 *공개 API*가 Material 타입을 받거나 반환하는 경우다. 어떤 패키지가 `package:flutter/material.dart`의 `ColorScheme`이나 `TextTheme`을 파라미터로 요구한다면, `material_ui`의 것을 넘길 수 없다. Dart의 정적 타입 시스템은 둘을 무관한 타입으로 본다. 이런 의존성은 먼저 마이그레이션돼야 한다.

마이그레이션 전에 UI 관련 의존성을 쭉 나열해 두고, 각각의 changelog나 이슈 트래커에서 `material_ui` 지원 여부를 확인해 두는 게 좋다. 위젯만 그리는 패키지는 보통 브리지 뒤에서 문제없이 돌아가고, 생성자가 Material 타입(테마, 컬러 스킴, FAB 위치 등)을 받는 패키지가 발목을 잡는다.

## 패키지를 관리하고 있다면

가이드는 분명하게 말한다. 심볼 이름은 그대로지만 다른 라이브러리에서 오는 것이므로, 패키지를 `material_ui`로 바꾸는 것은 사용자 입장에서 **breaking change**다. 새 major 버전으로 내자.

## 트레이드오프

- **장점:** SDK를 올리지 않고 Material 수정을 받을 수 있고, SDK를 올린다고 화면이 강제로 바뀌지도 않는다. 디자인 패키지 버전을 따로 고정할 수도 있다.
- **단점:** 관리할 의존성이 하나 늘어난다. `material_ui`는 semver를 따르고 주간 릴리스가 계획돼 있어서, 버전을 올리면 앱의 모양이 바뀔 수 있다. 다른 UI 라이브러리처럼 changelog를 읽자.
- **전환 비용:** 생태계가 마이그레이션 중이다. 한동안은 일부 패키지에 브리지가 필요하고, 타입 결합 때문에 아예 막히는 경우도 생길 것이다.
- **아직 급하진 않다:** deprecated는 삭제가 아니다. 마이그레이션 안 된 패키지에 많이 의존하는 앱이라면 기다리는 것도 합리적이다. 다만 지금 브랜치 하나에서 `dart fix`를 돌려 보고 무엇이 깨지는지는 알아 두자.

## 정리

- Flutter 3.50에서 `package:flutter/material.dart`와 `package:flutter/cupertino.dart`가 deprecated 됐고, pub.dev의 `material_ui`, `cupertino_ui`가 그 자리를 대신한다.
- import는 `dart fix --apply --code=migrate_design_widgets`가 처리한다. 클래스 이름은 그대로다.
- 깨지는 곳은 localization이다. 모호한 import, Material 위젯을 쓰는 `CupertinoApp`, 그리고 영어 외 로케일을 조용히 망가뜨리는 `gen-l10n`을 조심하자.
- `MaterialUiCompatibilityBridge`는 context에서 값을 읽는 의존성에는 도움이 되지만, API에 Material 타입이 드러난 의존성은 해결하지 못한다.
- 패키지 작성자는 이번 전환을 major 버전 업으로 다뤄야 한다.

## 참고 자료

- [Migrate to standalone material_ui and cupertino_ui packages](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui) — 공식 breaking change 가이드
- [Material and Cupertino decoupling are here](https://flutter.dev/blog/decoupling-material-cupertino) — Flutter 블로그, 2026년 9월 9일
- [Flutter's Material and Cupertino code freeze](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze) — Flutter 블로그, 2026년 4월 7일
- [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47) — Flutter 블로그, 2026년 8월 12일
- [Flutter 3.50.0 release notes](https://docs.flutter.dev/release/release-notes/release-notes-3.50.0) — "Deprecate design libraries" ([PR 192957](https://github.com/flutter/flutter/pull/192957))
- [material_ui (pub.dev)](https://pub.dev/packages/material_ui), [cupertino_ui (pub.dev)](https://pub.dev/documentation/cupertino_ui)
- [flutter/flutter#191072](https://github.com/flutter/flutter/issues/191072) — `gen-l10n` 이슈
