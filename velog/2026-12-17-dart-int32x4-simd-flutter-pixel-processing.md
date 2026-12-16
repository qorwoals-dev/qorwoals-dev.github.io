---
title: "Flutter 픽셀 처리에 Dart SIMD 쓰기: 같은 Int32x4 커널이 Dart 3.14에서는 스칼라보다 3배 느리고 3.15에서는 3배 빠르다 (x64 측정)"
tags: [flutter, dart, simd, webassembly]
english_post: /blog/dart-int32x4-simd-flutter-pixel-processing/
---

Dart에는 오래전부터 SIMD 타입이 있었습니다. `Float32x4`, `Int32x4`, `Float64x2`와 이들의 typed-data 리스트입니다. 그런데 정수 연산에는 쓰기가 어려웠습니다. `Int32x4`에는 시프트도, 비교도, `abs`도 없었고 산술 연산이 거의 없었기 때문입니다. 2026년 11월 11일에 발표된 Dart 3.14가 이 상황을 바꿨습니다. 정수 레인 연산이 스무 개 가까이 추가됐고, `dart2wasm`은 이제 모든 SIMD 타입을 WebAssembly의 128비트 `v128` 명령으로 컴파일합니다. 발표 글은 이것이 "up to 4x speedups across native and WebAssembly SIMD benchmarks"를 가져온다고 말합니다.

그러면 `Int32x4`는 Flutter의 픽셀 단위 작업에 잘 맞습니다. 32비트 레인 하나에 RGBA 픽셀 하나가 들어가니, 한 번에 픽셀 네 개를 처리할 수 있습니다. 그래서 작은 크로마키 커널(초록에 가까운 픽셀을 투명하게 만드는 코드)을 세 가지 방식으로 짜서 Dart의 모든 컴파일러로 돌려 봤습니다. 결과는 예상 밖이었습니다. 가장 자연스럽게 짠 SIMD 버전이 **Dart 3.14(현재 Flutter stable)에서는 평범한 스칼라 코드보다 약 3배 느렸고**, Dart 3.15 베타에서는 약 3배 빨랐습니다. 이 글에서는 그 이유를 설명하고, 두 버전 모두에서 빠른 코드를 짜는 방법을 보여 드립니다.

## 버전과 환경

| 구성 요소 | 버전 |
|---|---|
| Dart stable | 3.14.4 (단독 SDK, 2026-12-15 릴리스) |
| Dart beta | 3.15.0-235.1.beta (Flutter 3.52.0-0.1.pre 베타에 들어 있는 Dart) |
| Flutter stable | 3.50.3 (Dart 3.14.3), Flutter 통합 테스트에 사용 |
| JS/Wasm 호스트 | Node.js 24.22.3 (V8) |
| 머신 | Linux x64, 2 vCPU Intel Xeon @ 2.10 GHz (AVX2) |

ARM(휴대폰), 브라우저, 전체 `flutter build`는 테스트하지 않았습니다. 아래 내용은 모두 x64 Linux에서 실행한 결과입니다.

## 배경: 3.14와 3.15에서 바뀐 것

3.14.0 SDK changelog에는 `dart:typed_data`의 `Int32x4`에 다음이 추가됐다고 나와 있습니다.

- 생성자 `Int32x4.splat`, `Int32x4.zero()`
- 비트 연산 `~`와 `andNot`(`this & ~other`)
- 단항 `-`와 `abs`
- 레인별 시프트 `<<`, `>>`(산술), `>>>`(논리)
- 비교 `equal`, `notEqual`, `lessThan`, `lessThanOrEqual`, `greaterThan`, `greaterThanOrEqual`. 레인마다 `-1`(모든 비트가 1) 또는 `0`을 돌려줍니다
- 부호 있는 `min`, `max`
- getter `anyTrue`, `allTrue`

changelog에서 아직 "Unreleased"인 Dart 3.15에는 레인별 `*`가 추가됩니다. 각 곱셈 결과의 하위 32비트만 남기는 연산입니다.

3.14에는 놓치기 쉬운 breaking change가 두 개 있습니다.

- `Float32x4`, `Int32x4`, `Float64x2`의 `toString()`이 이제 레인 값이 아니라 `'V128'`을 돌려줍니다. SIMD 값을 로그로 찍는다면 `[v.x, v.y, v.z, v.w]`를 출력하세요.
- `Float32x4.min`/`max`와 `Float64x2.min`/`max`가 모든 플랫폼에서 IEEE 754를 따릅니다. 레인 하나가 `NaN`이면 결과도 `NaN`이고, `-0.0`이 `+0.0`보다 작은 것으로 취급됩니다.

두 가지 모두 VM과 `dart2js`에서 확인했습니다. `print(Int32x4(1, -2, 3, -4))`는 `V128`을 출력합니다. `Float32x4(double.nan, -0.0, 1, 2).min(Float32x4(0, 0.0, 3, 1))`의 결과는 `[NaN, -0.0, 1.0, 1.0]`입니다.

새 멤버에는 `@Since("3.14")`가 붙어 있습니다. 패키지가 아직 `sdk: ^3.13.0`이면 analyzer가 `sdk_version_since` 경고를 냅니다("This API is available since SDK 3.14.0, but constraints '>=3.13.0 <4.0.0' don't guarantee it"). 하한을 `^3.14.0`으로 올리세요.

## 커널

할 일은 이렇습니다. 빈틈없이 채워진 8비트 RGBA 픽셀에서 R, G, B가 모두 키 색상과 `tolerance` 이내로 가까운 픽셀을 투명한 검정(네 바이트 모두 0)으로 만듭니다. 픽셀 전체를 0으로 지우면 alpha가 straight든 premultiplied든 데이터가 유효하게 유지됩니다.

먼저 스칼라 기준 구현입니다.

```dart
import 'dart:typed_data';

/// Clears (sets to transparent black) every pixel whose R, G and B are each
/// within [tolerance] of the key color. [rgba] holds tightly packed 8-bit
/// RGBA pixels. Returns the number of pixels that were cleared.
int chromaKeyScalar(
  Uint8List rgba,
  int keyR,
  int keyG,
  int keyB,
  int tolerance,
) {
  var keyed = 0;
  for (var i = 0; i + 3 < rgba.length; i += 4) {
    if ((rgba[i] - keyR).abs() <= tolerance &&
        (rgba[i + 1] - keyG).abs() <= tolerance &&
        (rgba[i + 2] - keyB).abs() <= tolerance) {
      rgba[i] = rgba[i + 1] = rgba[i + 2] = rgba[i + 3] = 0;
      keyed++;
    }
  }
  return keyed;
}
```

### 픽셀을 레인에 대응시키기

`Uint8List.buffer.asInt32x4List(offset, length)`를 쓰면 같은 바이트를 128비트 벡터로 보는 뷰가 생기므로 복사할 필요가 없습니다. 여기서는 API 문서의 규칙 두 가지가 중요합니다.

- `offsetInBytes`는 16으로 나누어떨어져야 합니다. `toByteData`로 받은 `Uint8List`는 보통 오프셋 0에서 시작하지만, `sublistView`는 그렇지 않을 수 있습니다. 그런 경우 커널은 스칼라 코드로 대신 처리합니다.
- 뷰에는 16바이트 단위로 꽉 찬 묶음만 들어갑니다. 마지막 0~3개 픽셀은 따로 처리해야 합니다.

레인 안의 바이트 순서는 플랫폼의 엔디언을 따릅니다. 리틀 엔디언 호스트(x64, Android와 iOS에서 쓰는 ARM64, WebAssembly 메모리 모두 리틀 엔디언)에서는 `R, G, B, A` 바이트가 32비트 값 `0xAABBGGRR`로 읽힙니다. 그래서 빨강은 `px & 0xFF`, 초록은 `(px >> 8) & 0xFF`, 이런 식입니다.

### 버전 1: 가장 자연스러운 SIMD 코드

3.14 changelog를 읽고 나면 누구나 짤 법한 버전입니다.

```dart
/// Same result, four pixels per step, written the "obvious" way with the
/// integer lane operations added in Dart 3.14.
int chromaKeySimd(Uint8List rgba, int keyR, int keyG, int keyB, int tolerance) {
  // Int32x4List views must start on a 16-byte boundary.
  if (rgba.offsetInBytes % 16 != 0) {
    return chromaKeyScalar(rgba, keyR, keyG, keyB, tolerance);
  }
  final vectors = rgba.buffer.asInt32x4List(
    rgba.offsetInBytes,
    rgba.length ~/ 16,
  );

  final byteMask = Int32x4.splat(0xFF);
  final kr = Int32x4.splat(keyR);
  final kg = Int32x4.splat(keyG);
  final kb = Int32x4.splat(keyB);
  final tol = Int32x4.splat(tolerance);

  var keyed = 0;
  for (var i = 0; i < vectors.length; i++) {
    // One pixel per lane. Little-endian: the lane value is 0xAABBGGRR.
    final px = vectors[i];
    final r = px & byteMask;
    final g = (px >>> 8) & byteMask;
    final b = (px >>> 16) & byteMask;

    final match =
        (r - kr).abs().lessThanOrEqual(tol) &
        (g - kg).abs().lessThanOrEqual(tol) &
        (b - kb).abs().lessThanOrEqual(tol);

    if (match.anyTrue) {
      vectors[i] = px.andNot(match); // match is -1 (all ones) or 0 per lane
      keyed += _popCount4(match.signMask);
    }
  }
  return keyed + _tail(rgba, vectors.length, keyR, keyG, keyB, tolerance);
}
```

`match`는 마스크입니다. 일치하는 레인은 `-1`(모든 비트가 1), 나머지는 `0`입니다. `px.andNot(match)`는 일치하는 픽셀만 지우고 나머지는 그대로 둡니다. 픽셀마다 분기할 필요가 없습니다. `signMask`는 네 레인의 부호 비트를 `int` 하나에 모아 주므로, 일치한 픽셀 수는 4비트 popcount로 셀 수 있습니다.

## 측정: 3.14 vs 3.15

아래 벤치마크는 1920×1080 프레임에 픽셀 세 개를 더한 버퍼를 만듭니다(꼬리 처리 코드도 돌게 하려는 것입니다). 픽셀의 약 3분의 1은 초록에 가깝습니다. 먼저 모든 커널의 출력이 스칼라 버전과 바이트 단위로 같은지 확인한 다음, 커널마다 2초 동안 시간을 잽니다. 매 실행마다 8.3 MB짜리 원본 프레임을 작업 버퍼로 다시 복사하는데, 이 복사 시간도 측정값에 들어갑니다.

```dart
import 'dart:typed_data';

import 'package:simd_demo/chroma_key.dart';

typedef Kernel = int Function(Uint8List, int, int, int, int);

/// A 1080p-sized RGBA buffer; about a third of the pixels are near-green.
Uint8List makeFrame(int pixels) {
  final rgba = Uint8List(pixels * 4);
  var seed = 42;
  for (var p = 0; p < pixels; p++) {
    seed = (seed * 1664525 + 1013904223) % 4294967296; // exact in JS too
    final green = seed % 3 == 0;
    rgba[p * 4] = green ? 10 + seed % 20 : seed >> 8 & 0xFF;
    rgba[p * 4 + 1] = green ? 230 + seed % 20 : seed >> 16 & 0xFF;
    rgba[p * 4 + 2] = green ? 15 + seed % 20 : seed >> 24 & 0xFF;
    rgba[p * 4 + 3] = 255;
  }
  return rgba;
}

void main() {
  const pixels = 1920 * 1080 + 3; // +3 exercises the scalar tail
  final source = makeFrame(pixels);
  final kernels = <String, Kernel>{
    'scalar': chromaKeyScalar,
    'simd': chromaKeySimd,
    'simd portable': chromaKeySimdPortable,
  };

  // 1. All kernels must produce byte-identical output.
  final reference = Uint8List.fromList(source);
  final expected = chromaKeyScalar(reference, 20, 240, 25, 16);
  for (final MapEntry(key: name, value: kernel) in kernels.entries) {
    final out = Uint8List.fromList(source);
    final keyed = kernel(out, 20, 240, 25, 16);
    var same = keyed == expected;
    for (var i = 0; i < out.length && same; i++) {
      same = out[i] == reference[i];
    }
    print('$name: keyed $keyed pixels, identical to scalar: $same');
  }

  // 2. Rough timing: as many runs as fit in two seconds.
  for (final MapEntry(key: name, value: kernel) in kernels.entries) {
    final work = Uint8List(source.length);
    final sw = Stopwatch()..start();
    var runs = 0;
    while (sw.elapsedMilliseconds < 2000) {
      work.setAll(0, source);
      kernel(work, 20, 240, 25, 16);
      runs++;
    }
    final ms = sw.elapsedMicroseconds / runs / 1000;
    print('$name: ${ms.toStringAsFixed(1)} ms per frame ($runs runs)');
  }
}
```

`dart compile exe`, `dart compile wasm -O2`, `dart compile js -O2`로 컴파일했고, Wasm과 JS 결과물은 Node 24에서 실행했습니다.

```bash
dart compile exe bin/bench.dart -o bench && ./bench
dart compile wasm -O2 bin/bench.dart -o out/bench.wasm
node run_wasm.mjs out/bench.mjs out/bench.wasm
dart compile js -O2 bin/bench.dart -o out/bench.js && node out/bench.js
```

`run_wasm.mjs`는 생성된 `bench.mjs`를 호출하는 작은 로더입니다(`compile`, `instantiate`, `invokeMain` 순서).

```javascript
// Usage: node run_wasm.mjs <path/to/app.mjs> <path/to/app.wasm>
import { readFile } from 'node:fs/promises';
import { pathToFileURL } from 'node:url';
import { resolve } from 'node:path';

const [mjsPath, wasmPath] = process.argv.slice(2);
const app = await import(pathToFileURL(resolve(mjsPath)).href);
const compiled = await app.compile(await readFile(wasmPath));
const instance = await compiled.instantiate({});
instance.invokeMain();
```

모든 타깃에서 모든 커널이 스칼라 출력과 일치했습니다("identical to scalar: true", 키 처리된 픽셀 694,061개). 프레임당 밀리초이며, 각각 한 번씩 실행한 값입니다.

| 타깃 | SDK | 스칼라 | SIMD (버전 1) | SIMD portable (버전 2) |
|---|---|---|---|---|
| AOT (`dart compile exe`) | 3.14.4 | 19.5 | **57.0** | 5.6 |
| AOT | 3.15 beta | 18.5 | 5.8 | 5.5 |
| `dart2wasm -O2`, Node 24 | 3.14.4 | 53.9 | 41.7 | 25.6 |
| `dart2wasm -O2`, Node 24 | 3.15 beta | 51.1 | 26.2 | 26.9 |
| `dart2js -O2`, Node 24 | 3.14.4 | 25.5 | 93.5 | 71.3 |
| `dart2js -O2`, Node 24 | 3.15 beta | 24.4 | 89.0 | 69.8 |

여러 사람이 함께 쓰는 2 vCPU 머신에서 한 번씩 잰 값이라 정밀한 벤치마크는 아닙니다. 하지만 차이가 크고, 여러 번 돌려도 같은 경향이 나왔습니다. Flutter 3.50.3의 Dart 3.14.3에서 `dart run`(JIT)으로 돌렸을 때도 패턴은 같았습니다. 스칼라 25.9 ms, 버전 1 53.4 ms, portable 4.8 ms였습니다.

## 버전 1이 3.14에서 느린 이유

VM은 `Int32x4`를 `sdk/lib/_internal/vm/lib/typed_data_patch.dart`에 구현합니다. 컴파일러가 SIMD 명령으로 바꾸는 메서드에는 `@pragma("vm:recognized", ...)` 어노테이션이 붙어 있습니다. 나머지 메서드는 평범한 Dart 코드로 실행됩니다. 네 레인을 읽고, 레인마다 스칼라 `int` 연산을 한 뒤, 새 `Int32x4`를 할당합니다. 3.14.4 소스 기준으로는 다음과 같습니다.

- **어노테이션 있음:** `+`, `-`, `&`, `|`, `^`, `~`, `andNot`, `<<`, `>>`, `equal`, `notEqual`, `anyTrue`, `allTrue`, `signMask`, `shuffle`, `select` 등
- **어노테이션 없음:** `>>>`, 단항 `-`, `abs`, `lessThan`, `lessThanOrEqual`, `greaterThan`, `greaterThanOrEqual`, `min`, `max`

예를 들어 3.14.4의 `abs()`는 `Int32x4(x.abs(), y.abs(), z.abs(), w.abs())`입니다. 버전 1은 벡터 하나마다 `abs`와 `lessThanOrEqual`을 세 번씩, `>>>`를 두 번 호출합니다. 호출할 때마다 레인 추출과 할당 비용이 듭니다. 그래서 버전 1이 스칼라 루프보다 느립니다.

3.15.0-235.1.beta 소스에서는 `>>>`, 단항 `-`, `abs`, 네 가지 순서 비교에도 어노테이션이 붙었습니다. `min`과 `max`에는 여전히 없습니다. changelog에는 이 변경이 언급되지 않으므로, 이건 문서로 보장된 내용이 아니라 소스에서 보이는 것과 제가 측정한 결과입니다.

Wasm도 세부만 다를 뿐 같은 이야기입니다. 두 빌드를 Binaryen의 `wasm-dis`로 디스어셈블해 보니, 3.14.4 결과물에는 `i32x4.abs`와 `i32x4.le_s`가 없고 3.15 베타 결과물에는 둘 다 있었습니다. `i32x4.shr_u`, `i32x4.bitmask`, `v128.andnot`, `v128.any_true`는 두 빌드 모두 이미 쓰고 있었습니다.

## 버전 2: 3.14에서도 빠른 SIMD

느린 연산은 잘 알려진 비트 트릭으로 모두 피할 수 있습니다. `|c - k| <= t`는 `0 <= c - k + t <= 2t`와 같습니다. 값이 이 범위를 벗어나는 경우는 `d = c - k + t`가 음수이거나 `2t - d`가 음수일 때, 즉 둘 중 하나의 부호 비트가 1일 때뿐입니다. 여섯 개 후보 값을 모두 OR하고, 31만큼 산술 오른쪽 시프트해서 부호 비트를 레인 전체로 퍼뜨린 다음, 반전하면 됩니다.

```dart
/// Same result again, using only operations that Dart 3.14's VM already
/// compiles to SIMD instructions: + - & | ~ >> andNot anyTrue signMask.
int chromaKeySimdPortable(
  Uint8List rgba,
  int keyR,
  int keyG,
  int keyB,
  int tolerance,
) {
  if (rgba.offsetInBytes % 16 != 0) {
    return chromaKeyScalar(rgba, keyR, keyG, keyB, tolerance);
  }
  final vectors = rgba.buffer.asInt32x4List(
    rgba.offsetInBytes,
    rgba.length ~/ 16,
  );

  final byteMask = Int32x4.splat(0xFF);
  // |c - key| <= tol  <=>  0 <= c - key + tol <= 2 * tol
  final offR = Int32x4.splat(tolerance - keyR);
  final offG = Int32x4.splat(tolerance - keyG);
  final offB = Int32x4.splat(tolerance - keyB);
  final twoTol = Int32x4.splat(2 * tolerance);

  var keyed = 0;
  for (var i = 0; i < vectors.length; i++) {
    final px = vectors[i];
    final dr = (px & byteMask) + offR;
    final dg = ((px >> 8) & byteMask) + offG;
    final db = ((px >> 16) & byteMask) + offB;

    // A lane's sign bit ends up set if any d < 0 or any d > 2 * tol.
    final outside =
        dr | (twoTol - dr) | dg | (twoTol - dg) | db | (twoTol - db);
    final match = ~(outside >> 31); // -1 where the pixel matches, else 0

    if (match.anyTrue) {
      vectors[i] = px.andNot(match);
      keyed += _popCount4(match.signMask);
    }
  }
  return keyed + _tail(rgba, vectors.length, keyR, keyG, keyB, tolerance);
}

/// The last 0-3 pixels that do not fill a whole Int32x4.
int _tail(Uint8List rgba, int vectorCount, int r, int g, int b, int tol) =>
    chromaKeyScalar(
      Uint8List.sublistView(rgba, vectorCount * 16),
      r,
      g,
      b,
      tol,
    );

int _popCount4(int bits) =>
    (bits & 1) + (bits >> 1 & 1) + (bits >> 2 & 1) + (bits >> 3 & 1);
```

루프 본문에서 쓰는 연산(`+`, `-`, `&`, `|`, `~`, `>>`, `andNot`, `anyTrue`, `signMask`)은 3.14.4에서 모두 어노테이션이 붙어 있습니다. 버전 2는 3.14.4 AOT 빌드에서 5.6 ms로 스칼라보다 약 3.5배 빨랐고, 3.15에서도 빠릅니다. 채널을 꺼낼 때 `>>>` 대신 `>>`를 써도 안전합니다. 어차피 결과를 `0xFF`로 마스킹하기 때문입니다.

## Flutter에서 쓰기

Flutter 앱에서 픽셀은 보통 `ui.Image`에서 나옵니다. `Image.toByteData(format: ImageByteFormat.rawRgba)`는 premultiplied alpha인 RGBA 바이트를 돌려줍니다. `decodeImageFromPixels`에 `PixelFormat.rgba8888`을 넘기면 다시 이미지로 만들 수 있습니다. Flutter 3.50.3에서 테스트한 파일은 다음과 같습니다.

```dart
import 'dart:async';
import 'dart:ui' as ui;

import 'package:flutter/foundation.dart';

import 'chroma_key.dart';

/// Returns a copy of [image] with near-green pixels made transparent.
Future<ui.Image> keyOutGreen(ui.Image image, {int tolerance = 16}) async {
  final data = await image.toByteData(format: ui.ImageByteFormat.rawRgba);
  final rgba = data!.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes);

  // compute() runs on a background isolate on native platforms
  // (and on the same thread on the web).
  final keyed = await compute(_keyOut, (rgba, tolerance));

  final completer = Completer<ui.Image>();
  ui.decodeImageFromPixels(
    keyed,
    image.width,
    image.height,
    ui.PixelFormat.rgba8888,
    completer.complete,
  );
  return completer.future;
}

Uint8List _keyOut((Uint8List, int) args) {
  final (rgba, tolerance) = args;
  if (kIsWeb && !kIsWasm) {
    // dart2js has no SIMD: Int32x4 is an ordinary object there.
    chromaKeyScalar(rgba, 0, 255, 0, tolerance);
  } else {
    chromaKeySimdPortable(rgba, 0, 255, 0, tolerance);
  }
  return rgba;
}
```

이 코드에서 짚을 점이 세 가지 있습니다.

- **JavaScript 빌드.** `dart2js`에서 `Int32x4`는 `int` 필드 네 개를 가진 평범한 Dart 클래스입니다(JS 런타임의 `NativeInt32x4`). 제 측정에서 두 SIMD 버전 모두 스칼라보다 2.8~3.7배 느렸습니다. 그래서 코드는 `kIsWeb && !kIsWasm`을 확인하고 스칼라 코드를 씁니다. `kIsWasm`은 `bool.fromEnvironment('dart.tool.dart2wasm')`로 정의되어 있습니다. Dart Wasm 문서에 나오는 바로 그 상수이므로 이 분기는 컴파일 시점에 결정됩니다.
- **Isolate.** 네이티브 플랫폼에서 `compute`는 바이트를 백그라운드 isolate로 복사합니다. 웹에서는 콜백을 현재 이벤트 루프에서 실행하므로, 큰 프레임은 웹에서 여전히 UI를 막습니다.
- **Premultiplied alpha.** 완전히 불투명한 픽셀은 premultiplied 값과 straight 값이 같습니다. 반투명 픽셀에 대해서는 커널이 premultiplied 색상을 비교하게 됩니다. 이 차이가 중요하다면 비교에는 `ImageByteFormat.rawStraightRgba`를 쓰세요.

`tester.runAsync`를 쓰는 위젯 테스트도 만들었습니다. 13×5 이미지(픽셀 65개라서 꼬리 처리 경로도 탑니다)를 반은 순수한 초록, 반은 순수한 빨강으로 그립니다. 그리고 초록 픽셀 35개만 alpha 0으로 돌아오고, 빨강 픽셀 30개는 불투명한 빨강으로 남는지 확인합니다. Flutter 3.50.3에서 통과했습니다. 실제 기기에서 앱을 실행하거나 웹으로 빌드하지는 않았습니다.

## 트레이드오프와 한계

- **API가 약속하는 것이 아니라, 쓰는 SDK 버전이 실제로 하는 일을 확인하세요.** 3.14에서 새 메서드들은 존재하고 모든 컴파일러에서 정확하게 동작하지만, 일부는 VM에서 SIMD로 처리되지 않습니다. 지금 Flutter stable을 대상으로 한다면 3.14.4에서 어노테이션이 붙은 연산만 쓰거나, 먼저 측정해 보세요.
- **Wasm이라고 자동으로 빠르지는 않습니다.** `-O2`에서 Wasm 빌드는 모든 버전에서 AOT보다 느렸고, 스칼라 Wasm 루프는 `dart2js`보다도 느렸습니다. 문서에 따르면 `-O2`는 타입 검사와 범위 검사를 유지합니다. `-O3`/`-O4`는 안전성을 포기하는 대신 이 검사를 뺍니다. 이 레벨들은 테스트하지 않았습니다.
- **ARM은 측정하지 않았습니다.** 어노테이션 목록은 플랫폼 공통 Dart 코드에 있으므로 3.14의 느린 경로는 ARM64에도 있을 것입니다. 하지만 휴대폰에서 잰 수치는 없습니다.
- **32비트 레인만 있습니다.** 8비트나 16비트 정수 레인 타입이 없어서, 바이트 단위 포화 연산(밝기 조절, 블렌딩)을 하려면 여기의 채널 마스크처럼 값을 풀어야 합니다.
- **Standalone Wasm.** Dart 3.14에서는 `dart compile wasm --standalone`으로 Wasmtime 같은 런타임용 모듈도 만들 수 있습니다. 두 SDK 모두 벤치마크를 standalone 모드로 컴파일했고, JS 호스트용 빌드와 같은 SIMD 명령이 나왔습니다. 실행은 하지 않았습니다. 이 모듈은 출력과 시간 측정을 위해 여전히 호스트 import가 필요하고, 컴파일러도 그 import가 릴리스마다 바뀔 수 있다고 경고하기 때문입니다.

## 정리

1. Dart 3.14부터 `Int32x4`를 정수 픽셀 처리에 쓸 수 있습니다. 시프트, 비교, 마스크, `anyTrue`/`signMask`가 생겼습니다. analyzer 경고 없이 쓰려면 SDK 하한을 `^3.14.0`으로 올리세요.
2. Dart 3.14 VM 빌드(Flutter 3.50 stable)에서는 `abs`, `>>>`, 단항 `-`, 순서 비교, `min`, `max`가 SIMD로 컴파일되지 않습니다. 제 테스트에서 이 연산을 쓴 커널은 스칼라보다 약 3배 느렸습니다.
3. `+ - & | ~ >> andNot`만으로 다시 짜자 같은 커널이 3.14와 3.15 AOT 빌드에서 스칼라보다 약 3.4~3.5배 빨라졌습니다(JIT에서는 차이가 더 컸습니다).
4. Dart 3.15 베타(Flutter 3.52 beta)에서는 자연스러운 버전도 빠릅니다. 다만 `min`/`max`에는 여전히 어노테이션이 없습니다.
5. `dart2js`에서는 `Int32x4`가 에뮬레이션되므로 스칼라 코드를 쓰세요(`kIsWeb && !kIsWasm`).
6. 스칼라 기준 구현을 항상 남겨 두고 출력을 바이트 단위로 비교하세요. 비용은 적고, 엔디언 버그와 꼬리 처리 버그를 잡아 줍니다.

## References

- Announcing Dart 3.14 (Nov 11, 2026), "Hardware 128-bit WebAssembly SIMD" and standalone Wasm sections: https://dart.dev/blog/announcing-dart-3-14
- Dart SDK CHANGELOG, 3.14.0 (`dart:typed_data`, dart2wasm) and 3.15.0 (`Int32x4` `*`) sections: https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md
- Dart 3.14.4 patch release notes (stable branch CHANGELOG): https://github.com/dart-lang/sdk/blob/stable/CHANGELOG.md
- `Int32x4` API reference: https://api.dart.dev/dart-typed_data/Int32x4-class.html
- VM `Int32x4` implementation at 3.14.4: https://github.com/dart-lang/sdk/blob/3.14.4/sdk/lib/_internal/vm/lib/typed_data_patch.dart
- VM `Int32x4` implementation at 3.15.0-235.1.beta: https://github.com/dart-lang/sdk/blob/3.15.0-235.1.beta/sdk/lib/_internal/vm/lib/typed_data_patch.dart
- Dart WebAssembly docs (v128 SIMD, `-O` levels, `--standalone`, `dart.tool.dart2wasm`): https://dart.dev/web/wasm
- dart2wasm standalone mode notes: https://github.com/dart-lang/sdk/blob/main/pkg/dart2wasm/docs/standalone.md
- `kIsWasm`: https://api.flutter.dev/flutter/foundation/kIsWasm-constant.html
- `ImageByteFormat`: https://api.flutter.dev/flutter/dart-ui/ImageByteFormat.html
- `decodeImageFromPixels`: https://api.flutter.dev/flutter/dart-ui/decodeImageFromPixels.html
- `compute`: https://api.flutter.dev/flutter/foundation/compute.html
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
