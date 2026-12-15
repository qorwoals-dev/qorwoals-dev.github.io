---
title: "`dart pub global`이 사라진다: Flutter CLI 도구를 `dart install`과 `dart run pkg@`로 옮기기"
tags: [flutter, dart, pub, cli-tools]
english_post: /blog/dart-pub-global-deprecation-dart-install-migration/
---

Flutter 개발자라면 전역으로 깔아 둔 도구가 몇 개씩 있을 겁니다. 모노레포용 `melos`, Firebase 설정용 `flutterfire`, 그리고 `very_good`이나 `fvm` 같은 것들입니다. 지금까지는 이런 도구를 `dart pub global activate`로 설치해 왔습니다. 그런데 2026년 12월 14일 pub 저장소에 `pub global` 명령 전체를 deprecated로 만드는 변경이 들어갔습니다. 이유는 "Dart 4.0에서 제거할 예정"이기 때문입니다. 아직 "Unreleased" 상태인 Dart 3.15 changelog에도 이 내용이 올라가 있습니다.

대체 명령인 `dart install`과 `dart run <package>@`는 새로 나온 기능이 아닙니다. 각각 Dart 3.10과 3.12부터 stable에 있었기 때문에 지금 바로 옮길 수 있습니다. 다만 그대로 바꿔 끼우면 되는 수준은 아닙니다. 두 명령 모두 JIT snapshot을 실행하는 대신 도구를 AOT(ahead-of-time)로 컴파일하고, 그래서 도구가 런타임에 할 수 있는 일이 달라집니다. 이 글에서는 명령 대응표와 함께, 실제 도구와 직접 만든 도구로 시험하다 깨진 세 가지를 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3) |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta) |
| pub (소스에서 실행) | 커밋 `7dff14c0`, "Deprecate `pub global` command (#4964)", beta SDK로 실행 |
| 도구 | `melos` 8.11.0, `flutterfire_cli` 1.5.0, `sqlite3` 3.9.3 |
| OS | Linux x64 |

중요한 점: 이 deprecation은 **아직 어떤 SDK 릴리스에도 들어가 있지 않습니다**. 제가 테스트한 3.15 beta에서는 `dart pub global activate`가 아무 경고 없이 동작합니다. 경고를 직접 보려고 deprecation 커밋 시점의 pub을 소스에서 실행했습니다. Dart 3.15 정식 출시 전에 문구가 바뀔 수 있고, 출시일은 추측하지 않겠습니다.

## 배경: 세 번의 릴리스에 걸친 변화

새 도구 명령은 단계적으로 들어왔습니다.

- **Dart 3.10**에서 `dart install`, `dart installed`, `dart uninstall`이 추가됐습니다. changelog는 이를 "Dart CLI 도구를 전역으로 설치하고 실행하는 현대적인 방법"이라고 소개하고, 도구를 "`dart build cli`로 자체 완결된 네이티브 AOT 바이너리로" 컴파일한다고 설명합니다.
- **Dart 3.12**에서 `dart run <package>@<descriptor>`가 추가됐습니다. pub.dev의 패키지를 설치 없이 바로 실행하는 기능으로, changelog 표현으로는 "Node의 `npx`와 비슷"합니다. 같은 릴리스에서 `dart install`도 같은 `@<descriptor>` 문법을 쓰게 됐습니다.
- **Dart 3.15**(Unreleased)는 `dart pub global`과 하위 명령을 deprecated로 만들고, `pub global activate`가 build hook을 쓰는 패키지를 만나면 경고를 내도록 합니다.

변경이 배포되면 deprecated된 `activate`는 아래처럼 출력합니다. 커밋 `7dff14c0`의 pub을 실행해서 얻은 결과입니다.

```text
Warning: `dart pub global activate` is deprecated and will be removed in Dart 4.0.
Use `dart install <package>` instead.
Learn more: https://dart.dev/go/pub-global-migration
```

경고는 stderr로 나가기 때문에 stdout을 파싱하는 스크립트는 그대로 동작합니다. `global list`와 `global run`도 비슷한 경고를 내고, `--help`에서는 네 하위 명령 모두에 "(Deprecated)"가 붙습니다. `global deactivate`만 경고를 내지 않아서, 예전 activation을 조용히 정리할 수 있습니다. 커밋 메시지에 따르면 `flutter pub global`로 호출해도 경고 문구에는 항상 `dart`가 나옵니다.

Flutter 사용자가 헷갈리기 쉬운 부분이 하나 있습니다. `flutter install`은 대체 명령이 아닙니다. Flutter 3.50.3의 도움말을 보면 "Install a Flutter app on an attached device.", 즉 연결된 기기에 앱을 설치하는 명령입니다. `dart install`을 쓰세요. Flutter의 `bin/` 디렉터리에 있는 `dart`로도 잘 동작하고, 저도 그걸로 테스트했습니다.

## 새 명령은 어떻게 동작하나

`dart pub global activate`는 패키지를 `~/.pub-cache/global_packages/`에 resolve하고, SDK 버전이 이름에 들어간 JIT snapshot(예: `melos.dart-3.14.3.snapshot`)을 만든 다음, `~/.pub-cache/bin`에 작은 셸 스크립트("binstub")를 씁니다. binstub은 `PATH`에 있는 `dart`로 그 snapshot을 실행합니다. SDK를 업그레이드해서 snapshot이 낡으면 VM이 종료 코드 253으로 끝나고, binstub은 `dart pub global run`으로 대신 실행합니다.

`dart install`은 `dart build cli`로 진짜 앱 번들을 만듭니다. `melos`를 설치했을 때 Linux에서 생긴 구조는 다음과 같습니다(`<install>`은 `~/.local/state/Dart/install`).

```text
<install>/bin/melos -> <install>/app-bundles/melos/hosted/8.11.0/bundle/bin/melos
<install>/app-bundles/melos/hosted/8.11.0/bundle/bin/melos
<install>/app-bundles/melos/hosted/8.11.0/bundle/lib/libdartaotmelos.so
<install>/app-bundles/melos/hosted/8.11.0/pubspec.lock
<install>/app-bundles/melos/hosted/8.11.0/pubspec.yaml
```

`bundle/bin/melos`가 런타임이고, 컴파일된 프로그램은 `bundle/lib/`에 있습니다. 이 번들은 Dart SDK가 전혀 필요 없습니다. 환경 변수를 비운 상태(`env -i`)에서 설치된 `melos --version`은 `8.11.0`을 출력했고, 예전 binstub은 `dart: not found`로 실패했습니다. 그래서 새 방식으로 설치한 도구는 SDK를 업그레이드하거나 Flutter 버전을 바꿔도 계속 동작합니다.

`dart run <package>@`도 같은 구조를 씁니다. dart.dev 문서에 따르면 원격 실행 파일은 AOT로 컴파일되고, "Dart는 이후 실행을 위해 컴파일된 네이티브 실행 파일을 캐시"합니다. 제 환경에서는 그 캐시 위치가 같은 `app-bundles` 디렉터리였습니다. `dart run flutterfire_cli:flutterfire@1.5.0`을 한 번 실행하고 나니 `dart installed -a`에 `flutterfire_cli 1.5.0 (not active)`가 나왔습니다. 컴파일은 됐지만 `PATH`에는 없는 상태라는 뜻입니다.

## 명령별 마이그레이션

3.14.3에서 두 명령 세트의 `--help` 출력을 비교해 만든 대응표입니다.

| 기존 | 새 방식 |
|---|---|
| `dart pub global activate melos 8.11.0` | `dart install melos@8.11.0` |
| `dart pub global activate --source git <url> --git-path p --git-ref r` | `dart install "pkg@{git: {url: <url>, path: p, ref: r}}"` |
| `dart pub global activate --source path .` | `dart install "pkg@{path: $PWD}"` (아래 참고) |
| `dart pub global list` | `dart installed` (비활성 번들까지 보려면 `-a`) |
| `dart pub global deactivate melos` | `dart uninstall melos` |
| `dart pub global run melos:melos` | `dart run melos@8.11.0` |

`activate`의 옵션 중 두 가지는 대응하는 기능이 없습니다. 일부 실행 파일만 `PATH`에 올리는 `-x/--executable`과 `--no-executables`입니다. `dart install`은 패키지의 `executables` 섹션에 있는 실행 파일을 항상 전부 설치합니다.

설치 위치가 바뀌었으니 `PATH`도 바꿔야 합니다. Linux용으로 문서에 나온 설정은 이렇습니다.

```bash
export PATH="$HOME/.local/state/Dart/install/bin:$PATH"
```

(macOS는 `~/Library/Application Support/Dart/install/bin`, Windows는 `%LOCALAPPDATA%\Dart\install\bin`을 쓰고, `DART_DATA_HOME`을 설정하면 세 경로 모두 그 값으로 바뀝니다.) 문서는 가려짐(shadowing) 문제도 경고합니다. `PATH`에서 `~/.pub-cache/bin`이 앞에 있으면 예전 `melos`가 계속 실행됩니다. 새 디렉터리를 앞에 두거나 `dart pub global deactivate melos`를 실행하세요.

자주 쓰는 Flutter 도구 두 개를 실제로 옮긴 명령입니다.

```bash
dart pub global deactivate melos
dart pub global deactivate flutterfire_cli

dart install melos@8.11.0
dart install flutterfire_cli@1.5.0   # puts `flutterfire` on PATH
dart installed
```

## 함정 1: 패키지 이름과 실행 파일 이름이 다를 수 있다

`dart run <package>@`는 패키지와 이름이 같은 실행 파일을 실행합니다. 그런데 `flutterfire_cli`의 실행 파일 이름은 `flutterfire`라서 `:executable` 부분을 붙여야 합니다. 빠뜨리면 3.14.3과 3.15 beta 모두 친절한 메시지 대신 스택 트레이스를 그대로 뱉으며 실패합니다(앞부분만 싣고 경로는 줄였습니다).

```bash
dart run flutterfire_cli:flutterfire@1.5.0 --version   # prints 1.5.0
dart run flutterfire_cli@1.5.0 --version               # fails
```

```text
ProcessException: No such file or directory
  Command: ~/.local/state/Dart/install/app-bundles/flutterfire_cli/hosted/1.5.0/bundle/bin/flutterfire_cli --version
```

`dart install`에는 이 문제가 없습니다. `executables`에 적힌 이름 그대로 설치하기 때문입니다.

로컬 도구를 다룰 때 걸리는 작은 함정도 있습니다. 3.14.3에서는 **상대 경로** descriptor가 제대로 동작하지 않았습니다. `dart install "my_tool@{path: .}"`과 `{path: ../my_tool}`의 경로가 현재 디렉터리가 아니라 임시로 만들어지는 helper 패키지 기준으로 해석됐습니다. 앞의 것은 `"name" field doesn't match expected name "my_tool"`로, 뒤의 것은 "could not find package"로 실패했습니다. 같은 명령이 3.15 beta에서는 잘 동작했고, `pub global activate --source path .`도 문제가 없었습니다. 관련 changelog 항목은 찾지 못했으니 제 관찰 결과로만 봐 주세요. 3.15가 나올 때까지는 `$PWD` 같은 절대 경로를 넘기는 게 안전합니다.

## 함정 2: AOT에서는 도구가 런타임에 볼 수 있는 것이 달라진다

JIT snapshot은 pub cache 안의 패키지 소스 옆에서 실행됩니다. AOT 번들은 그렇지 않습니다. 패키지에 템플릿 파일을 넣어 두고 읽는 코드 생성 도구가 여기서 자주 깨집니다. 확인하려고 `Isolate.resolvePackageUri`로 자기 템플릿을 찾는 작은 도구를 만들었습니다.

```dart
// bin/asset_tool.dart (package asset_tool, template in lib/templates/hello.txt)
import 'dart:io';
import 'dart:isolate';

Future<void> main() async {
  print('script:     ${Platform.script}');
  print('executable: ${Platform.resolvedExecutable}');
  final uri = await Isolate.resolvePackageUri(
    Uri.parse('package:asset_tool/templates/hello.txt'),
  );
  print('template:   $uri');
  if (uri == null) {
    stderr.writeln('Cannot locate templates/hello.txt');
    exit(1);
  }
  print(File.fromUri(uri).readAsStringSync().trim());
}
```

`dart pub global activate --source path`로 설치하면 템플릿이 출력됩니다. `dart install "asset_tool@{path: ...}"`로 설치하면(`dart run asset_tool@{path: ...}`도 마찬가지) 실패합니다. 아래 출력의 경로는 줄였습니다.

```text
script:     file://~/.local/state/Dart/install/app-bundles/asset_tool/local/bundle/lib/libdartaotasset_tool.so
executable: ~/.local/state/Dart/install/app-bundles/asset_tool/local/bundle/bin/asset_tool
template:   null
Cannot locate templates/hello.txt
```

버그가 아니라 문서에 나와 있는 동작입니다. `Isolate.resolvePackageUri` 문서에는 "소스 파일을 사용할 수 없는" 환경에서는 결과가 실제 위치와 다르거나 "`null`일 수 있다"고 적혀 있습니다. `Platform.script`가 이제 `.so` 파일을 가리킨다는 점도 눈여겨보세요. 스크립트 위치를 기준으로 파일을 찾는 코드도 같이 깨집니다. 3.14.3과 3.15 beta 결과가 같았습니다.

`dart:mirrors`는 더 확실하게 실패합니다. AOT가 지원하지 않기 때문에 `dart install`이 컴파일 단계에서 `Error: Dart library 'dart:mirrors' is not available on this platform.`으로 멈춥니다. 같은 도구가 `pub global activate`에서는 잘 동작합니다.

제가 써 본 해결책은 템플릿을 Dart 코드 안에 넣는 것이었습니다. 빌드할 때 생성하든 손으로 쓰든, 이미 많은 도구가 이렇게 합니다.

```dart
// lib/src/templates.dart
// Generated from templates/hello.txt. Do not edit by hand.
const helloTemplate = 'Hello from a template file';
```

```dart
// bin/asset_tool_fixed.dart
import 'package:asset_tool_fixed/src/templates.dart';

void main() {
  print(helloTemplate);
}
```

이 버전은 `dart install` 후에도 템플릿을 잘 출력했습니다.

## 함정 3: `pub global activate`는 build hook을 실행한 적이 없다

이번에는 반대로 예전 명령 쪽이 문제입니다. `sqlite3` 3.x 같은 패키지는 build hook(`hook/build.dart`)으로 네이티브 라이브러리를 제공합니다. `sqlite3: ^3.9.3`에 의존하면서 `select sqlite_version()` 결과를 출력하는 아주 작은 도구를 만들어 봤습니다.

- `dart install`은 "Running build hooks..."를 출력하고 `libsqlite3.so`를 프로그램 옆에 번들링했고, 도구는 버전을 정상적으로 출력했습니다.
- `dart pub global activate --source path`는 3.14.3과 3.15 beta 모두에서 성공했다고 나왔습니다. 그런데 도구는 첫 쿼리에서 바로 죽었습니다.

```text
Invalid argument(s): Couldn't resolve native function 'sqlite3_initialize' in 'package:sqlite3/src/ffi/libsqlite3.g.dart' : No asset with id 'package:sqlite3/src/ffi/libsqlite3.g.dart' found. No available native assets.
```

다음 pub에는 바로 이 경우를 위한 경고가 들어갑니다. 소스에서 실행한 pub의 `activate`는 이렇게 알려 줍니다.

```text
Warning: The dependency of sql_tool, sqlite3 uses hooks.
`dart pub global activate` does not run hooks, so executables relying on them may fail at runtime.
Use `dart install` instead.
```

전역으로 activate한 도구가 네이티브 코드에서 죽는다면 이것이 원인일 가능성이 큽니다.

## 트레이드오프와 상황별 선택

- **설치 시간.** AOT 컴파일은 더 오래 걸립니다. 다른 작업과 함께 쓰는 2코어 머신에서 `dart install melos`는 8~9초쯤, `pub global activate`는 2초쯤 걸렸습니다. 제 머신에서 한 번씩 잰 값이고 벤치마크는 아닙니다.
- **디스크.** 설치할 때마다 런타임을 포함한 번들이 통째로 생깁니다. `melos`는 약 10 MB였습니다. `dart run pkg@`로 만든 번들도 디스크에 남습니다. `dart installed -a`로 확인하고 `dart uninstall <package>`로 지울 수 있습니다.
- **VM 플래그 없음.** 문서에 따르면 원격 실행에서는 `--observe`나 `--enable-asserts` 같은 VM 옵션과 디버깅 플래그를 쓸 수 없습니다.
- **프로젝트 도구는 프로젝트 안에.** 코드 생성기나 `flutter_launcher_icons`처럼 한 저장소에서만 쓰는 도구라면 `dev_dependencies`에 넣고 `dart run <package>`로 실행하세요. 그러면 버전이 `pubspec.lock`에 고정돼 팀 전체가 같은 버전을 씁니다. 여러 프로젝트에서 쓰는 도구는 `dart install`로, 일회성 명령이나 CI에서는 `dart run pkg@<정확한 버전>`으로 실행하는 것을 권합니다. CI에서는 버전을 꼭 고정하세요. 버전 없이 `pkg@`만 쓰면 호환되는 최신 릴리스를 가져옵니다.

CLI 패키지를 관리하고 있다면, Dart 4.0 때문에 어쩔 수 없이 바꾸게 되기 전에 사용자가 곧 쓰게 될 방식으로 직접 시험해 보세요.

```bash
dart install "my_tool@{path: $PWD}"
my_tool --help
dart uninstall my_tool
```

## 정리

1. `dart pub global`은 Dart 3.15 changelog에서 deprecated로 표시됐고(2026년 12월 14일 머지, 아직 릴리스 전), Dart 4.0에서 제거될 예정입니다. `dart install`과 `dart run pkg@`는 Flutter 3.50 stable에서 이미 동작합니다.
2. 새 명령은 Linux 기준 `~/.local/state/Dart/install`에 자체 완결된 AOT 번들을 만듭니다. 그 `bin`을 `PATH`에 추가하고, `~/.pub-cache/bin`보다 앞에 두세요.
3. 패키지 이름과 실행 파일 이름이 다르면 `flutterfire_cli:flutterfire`처럼 `dart run package:executable@version` 형태로 실행하세요.
4. AOT에서는 런타임에 패키지 파일을 읽거나 `dart:mirrors`를 쓰는 도구가 깨집니다. 리소스는 코드에 넣으세요.
5. 새 방식은 실제 버그도 하나 고칩니다. `pub global activate`는 build hook을 실행하지 않아서, 네이티브 의존성이 있는 도구가 설치는 잘 돼 놓고 실행하면 죽을 수 있었습니다.

## References

- Dart SDK CHANGELOG (3.15.0 Pub section; 3.14.0, 3.12.0 and 3.10.0 Dart CLI sections): https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md
- pub: "Deprecate `pub global` command" (#4964): https://github.com/dart-lang/pub/pull/4964
- pub: "Warn when `pub global activate` encounters hooks" (#4979): https://github.com/dart-lang/pub/pull/4979
- `dart install` documentation (target of dart.dev/go/pub-global-migration): https://dart.dev/tools/dart-install
- `dart run` documentation, "Run an executable from a remote package": https://dart.dev/tools/dart-run
- `Isolate.resolvePackageUri` API docs: https://api.dart.dev/dart-isolate/Isolate/resolvePackageUri.html
- Package descriptors: https://dart.dev/to/package-descriptors
- `melos`: https://pub.dev/packages/melos
- `flutterfire_cli`: https://pub.dev/packages/flutterfire_cli
- `sqlite3`: https://pub.dev/packages/sqlite3
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
