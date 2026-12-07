---
title: "dart migrate: Dart·Flutter 프로젝트의 언어 버전을 한 단계씩 안전하게 올리기"
tags: [flutter, dart, tooling, migration]
english_post: /blog/dart-migrate-sdk-language-version-upgrades/
---

Flutter SDK를 올리는 건 명령어 한 줄이다. 그런데 내 *코드*를 새 Dart 언어 버전으로 올리는 건 전혀 다른 일이고, 얼마 전까지는 수작업이었다. `pubspec.yaml`의 SDK 제약을 고치고, `dart pub get`을 돌리고, analyzer가 새로 뱉는 에러를 고치고, 놓친 동작 변화가 없기를 빈다.

2026년 11월 11일에 나온 Dart 3.14에는 이 일을 위한 전용 도구가 생겼다. **`dart migrate`**다. 패키지의 최소 SDK 제약을 올리고, 새 언어 버전이 요구하는 코드 수정을 정해진 순서대로, dry run부터 적용해 준다. Flutter를 쓴다면 같은 날 나온 Flutter 3.50.0이 Dart 3.14.0을 포함하고 있으니 이미 쓸 수 있다.

이 글에서는 이런 도구가 왜 필요한지, 단계별로 어떻게 동작하는지, 실제 프로젝트에 어떻게 녹이는지 정리한다.

## SDK 제약은 단순한 버전 숫자가 아니다

Dart에서는 `pubspec.yaml`의 `environment.sdk` **하한**이 패키지의 *언어 버전*을 정한다. `sdk: ^3.12.0`인 패키지는 Dart 3.14 SDK에서 돌려도 Dart 3.12 언어 규칙으로 컴파일된다. 덕분에 새 SDK가 나와도 pub.dev의 모든 패키지가 그날 바로 깨지지 않고 언어가 발전할 수 있다.

반대로 말하면, 새 언어 기능과 그에 딸린 breaking change는 *내가* 그 하한을 올릴 때 비로소 내 코드에 들어온다. 이 단계가 왜 아플 수 있는지 보여 주는 좋은 예가 Dart 3.13이다.

Dart 3.13에서 [primary constructor](https://dart.dev/language/primary-constructors)가 stable이 됐다.

```dart
// Dart 3.13+: fields and constructor declared in the class header.
class Point(var int x, var int y);
```

이 문법을 위해 파라미터의 `final`과 `var`는 이제 primary constructor의 **선언 파라미터(declaring parameter) 전용**이 됐다. 그 밖의 곳 — 최상위 함수, 메서드, 클로저, 클래스 본문 안 생성자 — 의 파라미터에 쓰면, 패키지 언어 버전이 3.13 이상일 때 컴파일 에러(`extraneous_modifier`)가 난다.

```dart
// Valid: primary constructor declaring parameter.
class Point(final int x, final int y);

// Compile-time error at language version 3.13+:
void printValue(final int x) => print(x);
```

모든 파라미터에 `final`을 붙이는 걸 스타일 규칙으로 삼은 팀도 있었다. 그런 팀이라면 `sdk: ^3.12.0`을 `^3.13.0`으로 올리는 순간 잘 돌던 코드베이스가 에러 수백 개로 바뀐다. 고치는 방법은 기계적이지만(modifier 삭제), 제약을 올리기 *전*이나 *동시에* 해야 하고 순서를 틀리기 쉽다. `dart migrate`가 풀려는 게 바로 이 순서 문제다.

## `dart migrate`가 하는 일

[공식 문서](https://dart.dev/tools/dart-migrate)는 네 단계를 순서대로 실행한다고 설명한다.

1. **의존성 검사.** `pubspec.yaml`의 의존성이 목표 SDK를 지원하는지 확인한다. 지원하지 않는 게 있으면 멈추고, 먼저 업데이트해야 할 패키지 이름을 알려 준다.
2. **`prepare` 단계.** 목표 언어 버전에서 깨지거나 동작이 바뀌는 코드에 자동 수정을 적용한다. `pubspec.yaml`을 건드리기 *전에*.
3. **`bump` 단계.** `environment.sdk`의 하한을 올리고 새 언어 버전으로 프로젝트를 다시 분석한다.
4. **`cleanup` 단계 (선택).** 목표 버전의 새 기능을 쓰도록 코드를 고친다. 기본으로는 적용하지 않고, 요약에 목록만 보여 주므로 원하면 직접 켜면 된다.

실무에서 중요한 디테일이 두 가지 있다.

- 이 도구는 관련 마이그레이션 lint와 quick fix를 **`analysis_options.yaml`에서 켜 두지 않았더라도** 실행한다. 켜 둔 lint만 고치고 SDK 제약은 절대 건드리지 않는 `dart fix`와의 가장 큰 차이다.
- 어느 단계든 실패하면 소스 파일과 `pubspec.yaml`을 **그대로 둔** 채, 호환되지 않는 의존성이나 에러가 있는 파일 요약을 출력한다.

기본 동작은 **마이너 버전 하나씩** 올리는 것(예: `^3.12.0` → `^3.13.0`)이고, `prepare,bump`를 실행한다.

## 따라 해 보기

공식 문서의 예제다. 언어 버전 3.12인 패키지가 있다.

```yaml
# pubspec.yaml
name: my_pkg
environment:
  sdk: ^3.12.0
```

```dart
// lib/greeter.dart
class EmptyNameException implements Exception {}

void greet(final String greeting, final String name) {
  if (name.isEmpty) {
    throw EmptyNameException();
  }
  print('$greeting, $name!');
}
```

먼저 미리 보기. `--dry-run`(또는 `-n`)은 아무것도 바꾸지 않는다.

```console
$ dart migrate --dry-run
```

문서에 나온 출력은 이렇다.

```text
my_pkg:
  3.12.0 -> 3.13.0:
    Preparatory changes:
      2 changes would be made in 1 file.

      my_pkg/lib/greeter.dart
        avoid_final_parameters • 2 changes

    SDK constraint:
      Would bump ^3.12.0 -> ^3.13.0

Optional cleanup fixes can modernize your code further:

  my_pkg: 1 change in 1 file
    empty_container_bodies • 1 change

To preview them, apply this migration, run 'dart pub get', and then run 'dart migrate --dry-run --step=cleanup' on the same packages.

To apply the proposed changes, run:
  dart migrate --apply
```

요약은 *필수*(에러가 될 `final` 두 개)와 *선택*(새 `;` 문법을 쓸 수 있는 빈 클래스 본문)을 나눠 보여 준다. cleanup까지 전부 적용하려면:

```console
$ dart migrate --apply --step=all
```

결과는 이렇다.

```yaml
# pubspec.yaml
name: my_pkg
environment:
  sdk: ^3.13.0
```

```dart
// lib/greeter.dart
class EmptyNameException implements Exception;

void greet(String greeting, String name) {
  if (name.isEmpty) {
    throw EmptyNameException();
  }
  print('$greeting, $name!');
}
```

파라미터의 `final`이 사라졌고(`prepare` 단계, `avoid_final_parameters` 수정), 제약이 올라갔고(`bump`), 빈 `{}` 본문이 `;`로 바뀌었다(`cleanup`, `empty_container_bodies`). Dart 3.13부터 class, mixin class, extension, extension type의 빈 본문은 `;`로 쓸 수 있다.

## 실제로 쓰게 될 옵션

| 옵션 | 의미 |
|---|---|
| `-n`, `--dry-run` | 미리 보기. 아무것도 수정하지 않음. |
| `--apply` | `pubspec.yaml`과 소스 파일에 변경 사항을 씀. |
| `--target-sdk=X.Y.Z` | 특정 버전까지 마이그레이션. 여러 마이너 버전을 건너뛰더라도 내부적으로는 한 버전씩 올라간다. 설치된 SDK보다 높을 수는 없다. |
| `--step=...` | `prepare`, `bump`, `cleanup`, `all`. 하나 또는 쉼표로 구분한 목록. 기본값 `prepare,bump`. |
| 경로 | `dart migrate --apply my_app packages/my_pkg`처럼 여러 프로젝트를 한 번에. 경로가 없으면 현재 디렉터리. |

큰 코드베이스에서 이 도구를 쓸 만하게 만드는 건 `--step` 옵션이다. 마이그레이션을 리뷰하기 좋은 PR 단위로 나눌 수 있다.

```console
# PR 1: only the fixes that are safe on the current language version.
$ dart migrate --apply --step=prepare

# PR 2: bump the constraint and adopt the new syntax.
$ dart migrate --apply --step=bump,cleanup
```

안전장치도 있다. 필수 `prepare` 수정이 남아 있는데 `--step=bump`를 실행하면, 도구는 `pubspec.yaml`을 **업데이트하지 않고** 멈춘다. 실수로 깨진 상태로 버전을 올릴 수 없다.

## Flutter 앱에서 쓰기

`dart migrate`는 설치된 SDK를 올려 주지 않는다. 프로젝트만 바꾼다. Flutter 앱이라면 순서는 이렇다.

```console
$ flutter upgrade          # get Flutter 3.50.x, which bundles Dart 3.14.x
$ git status               # make sure your working tree is clean
$ dart migrate --dry-run   # read the summary
$ dart migrate --apply
$ flutter pub get
$ flutter analyze && flutter test
```

"작업 트리를 깨끗하게" 단계는 장식이 아니다. 문서는 `dart migrate`가 **커밋하지 않은 변경 사항을 확인하지 않는다**고 분명히 적고 있다. 먼저 커밋하거나 stash 해 두면 `git diff`로 도구가 한 일을 정확히 볼 수 있다.

돌리기 전에 알아 둘 것들:

- **Dart 3.0 이상만.** 최소 SDK 제약이 3.0 미만인 프로젝트는 지원하지 않는다.
- **Pub workspace는 아직 미지원.** 문서는 workspace를 지원하지 않는다고 하고, 3.14.3 changelog 항목에는 `dart migrate`가 이제 멤버 파일을 고치는 대신 pub workspace 루트를 거부한다고 적혀 있다. 모노레포라면 패키지 경로를 하나씩 직접 넘기자.
- **의존성이 먼저다.** 의존하는 패키지가 목표 SDK를 지원하지 않으면 의존성 검사에서 멈춘다. 그 패키지를 업데이트하거나(혹은 메인테이너를 기다리거나) 한 뒤 다시 시도하자.
- **기본이 마이너 버전 하나인 데는 이유가 있다.** 언어 버전마다 필수 수정이 따로 있을 수 있다. `--target-sdk`를 쓸 때도 도구가 한 버전씩 밟아 가기 때문에 각 수정이 맞는 맥락에서 적용된다.

## `dart migrate` vs. `dart fix`

둘은 겹치는 부분이 있으니 구분을 분명히 해 두자.

- **`dart migrate`**는 SDK 제약과 언어 버전을 바꾸고, lint 설정과 상관없이 버전별 필수·권장 마이그레이션을 적용한다.
- **`dart fix`**는 analyzer 진단, *내가* 켠 lint, 그리고 [data-driven fix](https://dart.dev/tools/pub/data-driven-fixes)를 통한 오래된 패키지 API 사용을 고친다. SDK 제약은 절대 바꾸지 않는다.

언어 버전을 올릴 때는 `dart migrate`, 평소와 data-driven fix를 제공하는 패키지를 올린 뒤에는 `dart fix`. 이렇게 나눠 쓰면 무난하다.

## 한계와 트레이드오프

- **새 도구다.** Dart 3.14가 이 도구가 들어간 첫 릴리스이고, changelog에는 벌써 패치 릴리스의 수정이 보인다. dry-run 출력을 읽자. CI에서 `--apply`를 무작정 돌리지는 말자.
- **Dart 팀이 자동화한 것만 다룬다.** 정적으로 잡을 수 없는 동작 변화는 결국 테스트가 잡아야 한다. 도구가 마이그레이션하지 못한 파일은 알려 주지만, "컴파일된다"와 "똑같이 동작한다"는 다른 얘기다.
- **cleanup은 취향이 들어간다.** 선택 수정은 코드를 새 관용구(예: `;` 본문)로 바꾼다. 팀의 스타일 결정이라 기본으로 꺼져 있는 것이다.
- **언어 버전이 많이 뒤처져 있다면**, 여러 버전을 한 번에 올리면 diff가 거대해진다. `--target-sdk`로 한 버전씩, `--step=prepare`와 `--step=bump,cleanup`을 별도 커밋으로 나누면 리뷰가 훨씬 수월하다.

## 정리

- 패키지의 언어 버전은 `environment.sdk`의 하한이다. 새 언어 기능과 breaking change는 그 하한을 올릴 때만 들어온다.
- Dart 3.14(Flutter 3.50에도 포함)는 의존성 검사 → `prepare` → `bump` → 선택적 `cleanup`을 실행하는 `dart migrate`를 추가했다.
- 항상 `--dry-run`부터, 깨끗한 git 트리에서 시작하고, `prepare`와 `bump,cleanup`을 별도 커밋으로 나누는 걸 고려하자.
- 파라미터의 `final`/`var`를 primary constructor 전용으로 바꾼 Dart 3.13 규칙이 바로 이 도구가 자동으로 고쳐 주는 종류의 breaking change다.
- 언어 버전 업그레이드는 `dart migrate`, 나머지는 `dart fix`.

*참고: 위 명령어와 출력은 공식 `dart migrate` 문서에서 가져왔으며, 이 글을 위해 다시 실행해 보지는 않았다.*

## 참고 자료

- `dart migrate` documentation: https://dart.dev/tools/dart-migrate
- Announcing Dart 3.14 (Nov 11, 2026): https://dart.dev/blog/announcing-dart-3-14
- Announcing Dart 3.13 (Aug 12, 2026): https://dart.dev/blog/announcing-dart-3-13
- Primary constructors (parameter modifier restrictions, empty bodies): https://dart.dev/language/primary-constructors
- Dart SDK changelog: https://dart.googlesource.com/sdk/+/stable/CHANGELOG.md
- Dart "What's new" page: https://dart.dev/guides/whats-new
- Flutter release archive data (Flutter 3.50.0 ↔ Dart 3.14.0): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- Data-driven fixes: https://dart.dev/tools/pub/data-driven-fixes
