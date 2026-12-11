---
title: "@RecordUse와 link hook으로 네이티브 코드 tree-shaking하기: Dart 엔드 투 엔드 예제"
tags: [flutter, dart, ffi, build-hooks]
english_post: /blog/dart-recorduse-link-hooks-tree-shake-native-code/
---

Dart AOT 컴파일러는 앱에서 도달하지 않는 Dart 코드를 원래부터 제거해 왔습니다. 네이티브 코드는 사정이 달랐습니다. 어떤 패키지가 함수 300개짜리 C 라이브러리를 함께 배포하면, 앱이 그중 두 개만 호출해도 300개가 전부 들어갔습니다. 이미지 디코더, SQLite, 오디오 엔진처럼 덩치 큰 라이브러리라면 이 비용이 꽤 큽니다.

Dart 3.13(2026년 8월 12일)이 이 빈틈을 메웠습니다. 이제 컴파일러는 어노테이션이 붙은 선언 중 어떤 것이 도달 가능한지 기록할 수 있습니다. 패키지의 **link hook**은 그 기록을 읽어서 네이티브 링커에 남길 심볼을 알려 줍니다. 공식 자료는 부품을 하나씩 설명합니다. `@RecordUse()` 어노테이션, `package:record_use`, `hook/link.dart`, `LinkerOptions.treeshake`가 그것입니다. 하지만 이 부품들이 어떻게 맞물리는지, 하나가 살짝 어긋나면 무슨 일이 생기는지는 잘 드러나지 않습니다.

이 글에서는 작은 FFI 패키지를 처음부터 만들고, C 라이브러리를 tree-shaking한 뒤, 결과를 `nm`으로 확인합니다. 그 과정에서 함정 두 개를 만났습니다. 둘 다 빌드는 멀쩡해 보이고, 그중 하나는 실행하면 크래시가 나는 바이너리를 만듭니다. 두 가지를 모두 보여 드리겠습니다.

## 사용한 버전

아래 내용은 모두 Linux x64에서 빌드하고 실행했습니다.

| 구성 요소 | 버전 |
|---|---|
| Dart SDK | 3.14.3 (stable, 2026-12-08) |
| `hooks` | 2.2.0 |
| `code_assets` | 2.2.0 |
| `native_toolchain_c` | 0.19.6 |
| `record_use` | 1.1.1 |
| `meta` | 1.19.0 |
| `ffi` | 2.2.0 |
| C 컴파일러 | clang 18.1.3 |

hooks 문서에 따르면 link hook과 recorded use 기반 tree-shaking은 Dart 3.13에서 들어왔습니다. 관련 API는 그 뒤로 experimental 딱지를 뗐습니다. `meta` 1.19.0 changelog는 `@RecordUse()`가 "no longer considered experimental"이라고 적고 있고, `hooks` 2.1.0은 `LinkInput.recordedUses`를 정식 API로 올렸으며, `record_use`는 2026년 7월에 1.0.0이 됐습니다.

## 부품들이 맞물리는 방식

움직이는 부품은 세 가지입니다.

1. **`@RecordUse()`**(`package:meta`)는 선언에 표시를 합니다. 전체 프로그램 AOT 컴파일 중에 컴파일러는 그 선언을 향한 도달 가능한 호출을 모두 기록하고, 평가할 수 있는 상수 인자도 함께 남깁니다. 붙일 수 있는 곳은 최상위 함수, static 메서드, getter와 setter, 연산자, extension 멤버, redirecting이 아닌 factory 생성자입니다. `final class`나 `enum`에 붙이면 호출 대신 인스턴스를 기록합니다. 패키지의 `lib/` 디렉터리 안에 있는 선언에만 쓸 수 있습니다.
2. **`hook/build.dart`**는 C 코드를 컴파일합니다. 링크가 활성화돼 있으면 결과물을 앱 번들로 보내지 않고 패키지 자신의 link hook으로 넘깁니다.
3. **`hook/link.dart`**는 번들링 시점에 실행됩니다. `package:record_use`의 `Recordings` 객체인 `input.recordedUses`를 받아서 무엇을 내보낼지 결정합니다.

`native_toolchain_c`는 이 작업을 두 hook에 나눠 주는 헬퍼 `CLibrary`를 제공합니다. `build` 메서드는 `input.config.linkingEnabled`를 봅니다. 링크가 켜져 있으면 **static** 아카이브를 컴파일해 `ToLinkHook`으로 넘기고, 꺼져 있으면 **dynamic** 라이브러리를 만들어 번들로 바로 보냅니다. 그다음 `link` 메서드가 전달받은 `LinkerOptions`로 아카이브를 공유 라이브러리로 링크합니다.

hooks 문서는 경계 조건 두 가지를 정해 두었고, link hook은 둘 다 처리해야 합니다.

- `input.recordedUses`가 `null`이면 모든 심볼을 유지합니다(`symbolsToKeep: null`을 넘깁니다).
- 유지할 심볼 집합이 **비어 있으면** `CLibrary.link`는 라이브러리 자체를 건너뛰고, 아무것도 번들되지 않습니다.

## 예제: 함수 세 개짜리 C 라이브러리

패키지 이름은 `hashes`입니다. CRC-32, Adler-32, FNV-1a를 제공하고, 셋 다 C 파일 하나(`src/hashes.c`)에 `hashes_crc32`, `hashes_adler32`, `hashes_fnv1a64`로 구현돼 있습니다.

```yaml
# hashes/pubspec.yaml
name: hashes
description: Tiny FFI package that tree-shakes its C code with @RecordUse.
version: 0.1.0
publish_to: none

environment:
  sdk: ^3.14.0

dependencies:
  code_assets: ^2.2.0
  ffi: ^2.2.0
  hooks: ^2.2.0
  meta: ^1.19.0
  native_toolchain_c: ^0.19.6
  record_use: ^1.1.1
```

hook이 쓰는 의존성은 `dev_dependencies`가 아니라 `dependencies`에 넣어야 합니다. hooks 문서의 요구 사항입니다.

여기서는 바인딩을 손으로 작성했습니다. FFIgen으로 이름 매핑과 함께 생성할 수도 있습니다. 각 `@Native` 함수에는 `@RecordUse()`도 붙입니다.

```dart
// hashes/lib/src/bindings.dart
import 'dart:ffi';

import 'package:meta/meta.dart';

@RecordUse()
@Native<Uint32 Function(Pointer<Uint8>, Size)>(
  symbol: 'hashes_crc32',
  isLeaf: true,
)
external int crc32Native(Pointer<Uint8> data, int length);

@RecordUse()
@Native<Uint32 Function(Pointer<Uint8>, Size)>(
  symbol: 'hashes_adler32',
  isLeaf: true,
)
external int adler32Native(Pointer<Uint8> data, int length);

@RecordUse()
@Native<Uint64 Function(Pointer<Uint8>, Size)>(
  symbol: 'hashes_fnv1a64',
  isLeaf: true,
)
external int fnv1a64Native(Pointer<Uint8> data, int length);

/// Maps each recorded Dart function name to the C symbol it binds.
const nativeSymbols = {
  'crc32Native': 'hashes_crc32',
  'adler32Native': 'hashes_adler32',
  'fnv1a64Native': 'hashes_fnv1a64',
};
```

기록에 남는 것은 C 심볼이 아니라 *Dart* 선언입니다. 그래서 `nativeSymbols` 같은 매핑이 필요합니다. 공식 `stb_image`, `sqlite` 예제도 같은 목적으로 FFIgen이 생성한 `recordUseMapping`을 씁니다.

공개 API는 바이트를 네이티브 메모리로 복사합니다.

```dart
// hashes/lib/hashes.dart
import 'dart:ffi';
import 'dart:typed_data';

import 'package:ffi/ffi.dart';

import 'src/bindings.dart';

int crc32(Uint8List bytes) => _withNative(bytes, (p, n) => crc32Native(p, n));
int adler32(Uint8List bytes) =>
    _withNative(bytes, (p, n) => adler32Native(p, n));
int fnv1a64(Uint8List bytes) =>
    _withNative(bytes, (p, n) => fnv1a64Native(p, n));

/// Copies [bytes] into native memory for the duration of [fn].
int _withNative(Uint8List bytes, int Function(Pointer<Uint8>, int) fn) {
  final p = malloc<Uint8>(bytes.length);
  try {
    p.asTypedList(bytes.length).setAll(0, bytes);
    return fn(p, bytes.length);
  } finally {
    malloc.free(p);
  }
}
```

왜 `bytes.address`를 넘겨서 복사를 생략하지 않았을까요? 그게 두 번째 함정이고, 아래에서 다룹니다.

### 공유 C 라이브러리 명세와 build hook

```dart
// hashes/lib/src/c_library.dart
import 'package:native_toolchain_c/native_toolchain_c.dart';

/// Shared by hook/build.dart and hook/link.dart.
final cLibrary = CLibrary(
  name: 'hashes',
  assetName: 'src/bindings.dart',
  sources: ['src/hashes.c'],
  // One section per function, so --gc-sections can drop unused ones.
  flags: ['-ffunction-sections', '-fdata-sections'],
);
```

```dart
// hashes/hook/build.dart
import 'package:code_assets/code_assets.dart';
import 'package:hooks/hooks.dart';
import 'package:hashes/src/c_library.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    if (input.config.buildCodeAssets) {
      // Routes the object code to our own link hook when linking is enabled,
      // otherwise bundles a dynamic library directly.
      await cLibrary.build(input: input, output: output);
    }
  });
}
```

`assetName`이 중요합니다. asset ID가 `@Native` 선언이 들어 있는 라이브러리인 `package:hashes/src/bindings.dart`가 되어야 런타임이 선언을 찾을 수 있습니다. `flags` 줄이 첫 번째 함정입니다. 결과를 본 뒤에 설명하겠습니다.

### link hook

```dart
// hashes/hook/link.dart
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';
import 'package:hashes/src/bindings.dart';
import 'package:hashes/src/c_library.dart';

const _bindingsUri = 'package:hashes/src/bindings.dart';

void main(List<String> args) async {
  await link(args, (input, output) async {
    final uses = input.recordedUses;

    Set<String>? symbols; // null = keep everything
    if (uses != null) {
      symbols = {};
      for (final definition in uses.calls.keys) {
        if (definition.library.uri != _bindingsUri) continue;
        final symbol = nativeSymbols[definition.name];
        if (symbol == null) {
          // Fail the build instead of silently dropping a needed symbol.
          throw StateError(
            'No native symbol mapped for recorded call ${definition.name}',
          );
        }
        symbols.add(symbol);
      }
    }
    print('hashes link hook: keeping ${symbols ?? 'all symbols'}');

    await cLibrary.link(
      input: input,
      output: output,
      linkerOptions: LinkerOptions.treeshake(symbolsToKeep: symbols),
    );
  });
}
```

공식 예제는 `recordUseMapping[e.name]!`를 씁니다. 모르는 이름이 오면 이것도 실패하긴 하지만, 맥락 없는 null check 에러로 끝납니다. 위 hook은 `uses.calls`의 키가 모두 `library`를 가진 `Definition`이라는 점을 이용해 라이브러리 URI로 거르고, 실패할 때는 어떤 선언이 문제인지 메시지에 적어서 확실하게 빌드를 멈춥니다.

### 앱

```dart
// app/bin/app.dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:hashes/hashes.dart';

void main(List<String> args) {
  final bytes = Uint8List.fromList(utf8.encode('The quick brown fox'));
  print('crc32 = 0x${crc32(bytes).toRadixString(16)}');
  if (args.contains('--fnv')) {
    print('fnv1a64 = 0x${fnv1a64(bytes).toUnsigned(64).toRadixString(16)}');
  }
}
```

앱의 `pubspec.yaml`은 `hashes`를 path 의존성으로 추가하기만 합니다.

## 결과

`dart run bin/app.dart`는 JIT 모드로 실행됩니다. build hook 입력에는 `"linking_enabled": false`가 들어 있었고, 그래서 `CLibrary.build`는 함수 세 개가 모두 들어간 dynamic 라이브러리를 만들었으며 link hook은 실행되지 않았습니다.

```text
$ nm -D --defined-only <jit build>/libhashes.so
00000000000011c0 T hashes_adler32
0000000000001100 T hashes_crc32
00000000000012b0 T hashes_fnv1a64
```

`dart build cli`는 `linking_enabled: true`로 설정하고, AOT 컴파일을 한 뒤 link hook을 실행합니다. SDK가 hook에 넘긴 recorded uses 파일에는 정확히 두 선언, `crc32Native`와 `fnv1a64Native`만 있었습니다. hook은 `keeping {hashes_crc32, hashes_fnv1a64}`를 출력했습니다. 이어서 `native_toolchain_c`가 유지할 심볼마다 `-Wl,-u,<symbol>`을 붙이고 `--gc-sections`, `--strip-debug`, 생성한 `--version-script`와 함께 링크했습니다. 번들된 라이브러리는 다음과 같습니다.

```text
$ nm build/cli/linux_x64/bundle/lib/libhashes.so | grep hashes_
0000000000001100 T hashes_crc32
00000000000011c0 T hashes_fnv1a64
$ ./build/cli/linux_x64/bundle/bin/app --fnv
crc32 = 0xb74574de
fnv1a64 = 0x2374316b9b449782
```

`hashes_fnv1a64`는 `--fnv`를 넘길 때만 실행되는데도 남았습니다. 기록은 런타임 동작이 아니라 **정적 도달 가능성**을 따릅니다. 호출이 도달 가능한 코드 안에 있으면 사용으로 칩니다. Dart 래퍼(`hashes.crc32`)를 tear-off만 하고 호출은 하지 않는 두 번째 앱에서도 `crc32Native`는 기록됐습니다. 래퍼의 본문에 도달할 수 있기 때문입니다.

## 함정 1: `--gc-sections`는 함수마다 섹션이 따로 있어야 동작한다

첫 빌드에서는 `flags` 줄 없이 `CLibrary`를 썼습니다. 공식 `sqlite`, `stb_image`, `mini_audio` 예제가 선언하는 방식 그대로입니다. link hook은 올바른 심볼 집합을 받았는데, 번들된 라이브러리를 보면 이렇습니다.

```text
$ nm build/cli/linux_x64/bundle/lib/libhashes.so | grep hashes_
00000000000011c0 t hashes_adler32
0000000000001100 T hashes_crc32
00000000000012b0 T hashes_fnv1a64
```

`hashes_adler32`가 아직 있습니다. 소문자 `t`(export되지 않은 local 심볼)이고, 주소도 이전과 같습니다. version script가 심볼을 숨기기만 했고 코드는 지워지지 않은 것입니다. `--gc-sections`는 *섹션* 단위로 버리는데, clang이 세 함수를 모두 `.text` 섹션 하나에 넣었기 때문에 걷어낼 것이 없었습니다. `size`로 보면 링크 전 라이브러리의 text가 1,741바이트, 이 "tree-shaking된" 라이브러리가 1,692바이트였습니다.

`-ffunction-sections -fdata-sections`를 주면 함수마다 자기 섹션을 갖습니다. 같은 빌드에서 `hashes_adler32`는 심볼 테이블에서 사라졌고 text는 1,424바이트로 줄었습니다. 장난감 라이브러리라 절대적인 숫자에는 의미가 없습니다. 중요한 건 안 쓰는 코드가 실제로 사라졌다는 점입니다. 저는 Linux의 clang으로만 확인했습니다. 다른 플랫폼은 다른 링커를 쓰고 그쪽은 테스트하지 않았으니, 짐작하지 말고 대상 플랫폼마다 `nm`이나 `size`로 직접 확인하세요.

## 함정 2: 기록된 이름이 달라지면 매핑이 조용히 깨진다

`hashes.dart`의 첫 버전은 `malloc` 복사를 피하려고 typed data 주소를 leaf 호출에 바로 넘겼습니다. `crc32Native(bytes.address, bytes.length)` 같은 식입니다. analyze는 깨끗했고 `dart run`에서도 잘 동작했습니다. AOT 빌드도 성공했습니다. 그런데 바이너리를 실행하자 이렇게 됐습니다.

```text
Invalid argument(s): Couldn't resolve native function 'hashes_crc32' in
'package:hashes/src/bindings.dart' : No asset with id
'package:hashes/src/bindings.dart' found.
```

recorded uses 파일을 보니 이유가 나왔습니다. `.address` 인자를 쓰자 선언이 `crc32Native`, `fnv1a64Native`가 아니라 컴파일러가 생성한 이름인 `#crc32Native#T`, `#fnv1a64Native#T`로 기록됐습니다. 첫 번째 link hook은 `.nonNulls`로 모르는 이름을 무시하게 돼 있었습니다. 그 결과 빈 집합이 됐고, `CLibrary.link`는 "Skipping linking as no symbols are to be kept"를 출력한 뒤 라이브러리를 아예 번들하지 않았습니다.

이 동작이 문서화된 곳은 찾지 못했습니다. 명세가 아니라 Dart 3.14.3에서 관찰한 결과로 받아들여 주세요. 그래도 방어적으로 얻을 교훈은 그대로입니다. **link hook은 자기 바인딩 라이브러리에서 기록된 선언을 절대 조용히 무시하면 안 됩니다.** 위 hook은 예외를 던지기 때문에, 이 상황이 런타임 크래시가 아니라 빌드 에러가 됩니다. 생성된 이름까지 매핑하면 `.address`를 계속 쓸 수도 있지만, 저는 쓰지 않는 쪽을 택했습니다.

## 트레이드오프와 쓸 만한 경우

- **누가 이득을 보나:** 큰 네이티브 라이브러리를 감싸는 패키지 작성자입니다. 앱이 보통 API의 일부만 쓰는 경우에 효과가 큽니다. 이 예제처럼 작은 라이브러리라면 모든 심볼이 든 dynamic 라이브러리가 더 단순합니다.
- **디버그 vs. 릴리스:** JIT 실행은 전체 dynamic 라이브러리를 받고, link hook은 거기서 실행되지 않습니다. tree-shaking 로직은 AOT 빌드에서만 돌아가니 CI에서 AOT 빌드를 테스트하고, 빌드만 하지 말고 바이너리까지 실행해 보세요.
- **정적 도달 가능성은 보수적입니다.** 런타임 플래그 뒤에 있는 코드도 남습니다. tear-off를 통한 동적 호출도 사용으로 칩니다.
- **Flutter:** Dart 3.13 발표 글은 이 기능을 Dart 앱과 Flutter 앱 모두를 위한 것으로 소개합니다. 여기서는 `dart build cli`만 검증했고, `flutter build`는 테스트하지 않았습니다.
- **네이티브 코드 너머:** `@RecordUse()`는 상수 인자와 `final class`/`enum` 인스턴스도 기록합니다. `record_use` README는 link hook이 이를 이용해 앱이 참조하는 번역이나 에셋만 남기는 방법을 보여 줍니다. 같은 메커니즘에 실어 나르는 내용만 다릅니다.

## 정리

1. 모든 `@Native` 바인딩에 `@RecordUse()`를 붙이고, `CLibrary`로 빌드한 뒤, `hook/link.dart`에서 기록된 심볼을 `LinkerOptions.treeshake`에 넘기세요. `null`은 전부 유지, 빈 집합은 아무것도 번들하지 않는다는 뜻임을 기억하세요.
2. `-ffunction-sections -fdata-sections`로 컴파일하세요(적어도 Linux의 clang에서는). 그러지 않으면 "tree-shaking된" 심볼이 지워지지 않고 숨겨지기만 할 수 있습니다. `nm`과 `size`로 확인하세요.
3. 바인딩 라이브러리에서 기록됐는데 매핑이 없는 선언이 있으면 link hook이 실패하게 만드세요. 조용히 건너뛰면 빌드는 잘 되다가 첫 FFI 호출에서 크래시가 나는 바이너리가 나옵니다.
4. AOT 결과물 자체를 테스트하세요. `dart run`은 이 경로를 한 번도 거치지 않습니다.

## References

- Announcing Dart 3.13 (Aug 12, 2026): https://dart.dev/blog/announcing-dart-3-13
- Hooks documentation (link hooks, recorded uses, tree-shaking): https://dart.dev/tools/hooks
- `record_use` package: https://pub.dev/packages/record_use
- `record_use` source and examples index: https://github.com/dart-lang/native/tree/main/pkgs/record_use
- `hooks` package changelog: https://pub.dev/packages/hooks/changelog
- `native_toolchain_c` package: https://pub.dev/packages/native_toolchain_c
- `meta` package changelog: https://pub.dev/packages/meta/changelog
- Official `stb_image` link-hook example: https://github.com/dart-lang/native/tree/main/pkgs/code_assets/example/stb_image
- Official `sqlite` link-hook example: https://github.com/dart-lang/native/tree/main/pkgs/code_assets/example/sqlite
