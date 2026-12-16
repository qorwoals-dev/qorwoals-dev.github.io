---
title: "Dart SIMD for Flutter pixel work: the same Int32x4 kernel is 3x slower than scalar on Dart 3.14 and 3x faster on 3.15 (x64 tests)"
tags: [flutter, dart, simd, webassembly]
---

Dart has had SIMD types for a long time: `Float32x4`, `Int32x4`, `Float64x2` and their typed-data lists. For integer work they were hard to use, because `Int32x4` had almost no arithmetic: no shifts, no comparisons, no `abs`. Dart 3.14 (announced November 11, 2026) changed that. It added nearly twenty integer lane operations, and `dart2wasm` now compiles all SIMD types to WebAssembly's 128-bit `v128` instructions. The announcement says this gives "up to 4x speedups across native and WebAssembly SIMD benchmarks".

That makes `Int32x4` a natural fit for per-pixel work in Flutter: one 32-bit lane holds one RGBA pixel, so you process four pixels per step. I wrote a small chroma-key kernel (make near-green pixels transparent) three ways and ran it on every Dart compiler. The result was a surprise: the obvious SIMD version is **about 3x slower than plain scalar code on Dart 3.14** (today's Flutter stable), and about 3x faster on the Dart 3.15 beta. This post explains why and shows how to write a version that is fast on both.

## Versions and setup

| Component | Version |
|---|---|
| Dart stable | 3.14.4 (standalone SDK, released 2026-12-15) |
| Dart beta | 3.15.0-235.1.beta (the Dart in Flutter 3.52.0-0.1.pre beta) |
| Flutter stable | 3.50.3 (Dart 3.14.3), used for the Flutter integration test |
| JS/Wasm host | Node.js 24.22.3 (V8) |
| Machine | Linux x64, 2 vCPU Intel Xeon @ 2.10 GHz (AVX2) |

I did not test on ARM (phones), in a browser, or with a full `flutter build`. Everything below was run on x64 Linux.

## Background: what changed in 3.14 and 3.15

The SDK changelog for 3.14.0 lists these additions to `Int32x4` in `dart:typed_data`:

- constructors `Int32x4.splat` and `Int32x4.zero()`
- bitwise `~` and `andNot` (`this & ~other`)
- unary `-` and `abs`
- lane-wise shifts `<<`, `>>` (arithmetic) and `>>>` (logical)
- comparisons `equal`, `notEqual`, `lessThan`, `lessThanOrEqual`, `greaterThan`, `greaterThanOrEqual`, which return `-1` (all bits set) or `0` per lane
- signed `min` and `max`
- the getters `anyTrue` and `allTrue`

Dart 3.15 (still "Unreleased" in the changelog) adds a lane-wise `*` that keeps the low 32 bits of each product.

There are two breaking changes in 3.14 that are easy to miss:

- `toString()` on `Float32x4`, `Int32x4` and `Float64x2` now returns `'V128'`, not the lane values. If you log SIMD values, print `[v.x, v.y, v.z, v.w]` instead.
- `Float32x4.min`/`max` and `Float64x2.min`/`max` follow IEEE 754 on every platform: a `NaN` lane gives `NaN`, and `-0.0` is ordered below `+0.0`.

I checked both on the VM and with `dart2js`. `print(Int32x4(1, -2, 3, -4))` prints `V128`. `Float32x4(double.nan, -0.0, 1, 2).min(Float32x4(0, 0.0, 3, 1))` gives `[NaN, -0.0, 1.0, 1.0]`.

The new members carry `@Since("3.14")`. If your package still says `sdk: ^3.13.0`, the analyzer reports `sdk_version_since` ("This API is available since SDK 3.14.0, but constraints '>=3.13.0 <4.0.0' don't guarantee it"). Raise the lower bound to `^3.14.0`.

## The kernel

The task: given tightly packed 8-bit RGBA pixels, set every pixel whose R, G and B are each within `tolerance` of a key color to transparent black (all four bytes zero). Clearing the whole pixel keeps the data valid whether it is straight or premultiplied alpha.

First, the scalar reference:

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

### Mapping pixels to lanes

`Uint8List.buffer.asInt32x4List(offset, length)` gives a view of the same bytes as 128-bit vectors, so you don't need a copy. Two rules from the API docs matter here:

- `offsetInBytes` must be divisible by 16. A `Uint8List` you get from `toByteData` normally starts at offset 0, but a `sublistView` may not. The kernels fall back to scalar code in that case.
- Only whole 16-byte groups are part of the view. The last 0–3 pixels have to be handled separately.

Inside a lane, byte order follows the platform's endianness. On little-endian hosts (x64, ARM64 as used on Android and iOS, and WebAssembly memory are all little-endian) the bytes `R, G, B, A` read as the 32-bit value `0xAABBGGRR`. So red is `px & 0xFF`, green is `(px >> 8) & 0xFF`, and so on.

### Version 1: the obvious SIMD code

This is the version you would write after reading the 3.14 changelog:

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

`match` is a mask: `-1` (all ones) in lanes that match and `0` elsewhere. `px.andNot(match)` clears matching pixels and leaves the others alone, with no branch per pixel. `signMask` packs the four sign bits into an `int`, so counting matches is a 4-bit popcount.

## Measurement: 3.14 vs 3.15

The benchmark below builds a 1920×1080 frame plus three extra pixels (so the tail code runs). About a third of the pixels are near-green. It first checks that every kernel produces byte-identical output to the scalar one, then times each kernel for two seconds. Each timed run also copies the 8.3 MB source frame back into the work buffer, and that copy is included in the time.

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

I compiled it with `dart compile exe`, `dart compile wasm -O2` and `dart compile js -O2`, and ran the Wasm and JS outputs in Node 24:

```bash
dart compile exe bin/bench.dart -o bench && ./bench
dart compile wasm -O2 bin/bench.dart -o out/bench.wasm
node run_wasm.mjs out/bench.mjs out/bench.wasm
dart compile js -O2 bin/bench.dart -o out/bench.js && node out/bench.js
```

`run_wasm.mjs` is a small loader that calls the generated `bench.mjs` (`compile`, then `instantiate`, then `invokeMain`):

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

All kernels matched the scalar output on every target ("identical to scalar: true", 694,061 pixels keyed). Milliseconds per frame, one run each:

| Target | SDK | scalar | SIMD (version 1) | SIMD portable (version 2) |
|---|---|---|---|---|
| AOT (`dart compile exe`) | 3.14.4 | 19.5 | **57.0** | 5.6 |
| AOT | 3.15 beta | 18.5 | 5.8 | 5.5 |
| `dart2wasm -O2`, Node 24 | 3.14.4 | 53.9 | 41.7 | 25.6 |
| `dart2wasm -O2`, Node 24 | 3.15 beta | 51.1 | 26.2 | 26.9 |
| `dart2js -O2`, Node 24 | 3.14.4 | 25.5 | 93.5 | 71.3 |
| `dart2js -O2`, Node 24 | 3.15 beta | 24.4 | 89.0 | 69.8 |

These are single runs on a shared 2-vCPU machine, not a careful benchmark. But the gaps are large and they repeated across runs. With `dart run` (JIT) on Flutter 3.50.3's Dart 3.14.3, I got the same pattern: scalar 25.9 ms, version 1 53.4 ms, portable 4.8 ms.

## Why version 1 is slow on 3.14

The VM implements `Int32x4` in `sdk/lib/_internal/vm/lib/typed_data_patch.dart`. Methods that the compiler turns into SIMD instructions carry a `@pragma("vm:recognized", ...)` annotation. The other methods run as ordinary Dart code: they read the four lanes, compute each one with scalar `int` operations, and allocate a new `Int32x4`. In the 3.14.4 source:

- **Annotated:** `+`, `-`, `&`, `|`, `^`, `~`, `andNot`, `<<`, `>>`, `equal`, `notEqual`, `anyTrue`, `allTrue`, `signMask`, `shuffle`, `select`, and others
- **Not annotated:** `>>>`, unary `-`, `abs`, `lessThan`, `lessThanOrEqual`, `greaterThan`, `greaterThanOrEqual`, `min`, `max`

For example, `abs()` in 3.14.4 is `Int32x4(x.abs(), y.abs(), z.abs(), w.abs())`. Version 1 calls `abs` and `lessThanOrEqual` three times each per vector, and `>>>` twice. Each of those calls costs lane extraction plus an allocation. That is why version 1 is slower than the scalar loop.

In the 3.15.0-235.1.beta source, `>>>`, unary `-`, `abs` and the four ordered comparisons are annotated as well; `min` and `max` still are not. The changelog doesn't mention this change, so I'm describing what the source shows and what I measured, not a documented guarantee.

On Wasm it's the same story with different details. I disassembled both builds with Binaryen's `wasm-dis`. The 3.14.4 output contains no `i32x4.abs` or `i32x4.le_s`, while the 3.15 beta output has both. Both builds already use `i32x4.shr_u`, `i32x4.bitmask`, `v128.andnot` and `v128.any_true`.

## Version 2: SIMD that is fast on 3.14 too

You can avoid all the slow operations with a standard bit trick. Note that `|c - k| <= t` is the same as `0 <= c - k + t <= 2t`. A value is outside that range exactly when `d = c - k + t` is negative or `2t - d` is negative, that is, when either value has its sign bit set. OR all six candidate values together, shift right arithmetically by 31 to spread the sign bit over the whole lane, and invert:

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

Everything in the loop body (`+`, `-`, `&`, `|`, `~`, `>>`, `andNot`, `anyTrue`, `signMask`) is annotated in 3.14.4. Version 2 ran at 5.6 ms on the 3.14.4 AOT build, about 3.5x faster than scalar, and stays fast on 3.15. Using `>>` instead of `>>>` for channel extraction is safe because the result is masked with `0xFF` anyway.

## Using it from Flutter

In a Flutter app the pixels usually come from a `ui.Image`. `Image.toByteData(format: ImageByteFormat.rawRgba)` returns RGBA bytes with premultiplied alpha. `decodeImageFromPixels` with `PixelFormat.rgba8888` turns them back into an image. This is the file I tested with Flutter 3.50.3:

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

Three points about this code:

- **JavaScript builds.** On `dart2js`, `Int32x4` is an ordinary Dart class with four `int` fields (`NativeInt32x4` in the JS runtime). In my runs both SIMD versions were 2.8–3.7x slower than scalar there, so the code checks `kIsWeb && !kIsWasm` and uses scalar code. `kIsWasm` is defined as `bool.fromEnvironment('dart.tool.dart2wasm')`, the same constant the Dart Wasm docs describe, so the branch is resolved at compile time.
- **Isolates.** `compute` copies the bytes to a background isolate on native platforms. On the web it runs the callback on the current event loop, so a large frame still blocks the UI there.
- **Premultiplied alpha.** For fully opaque pixels, the premultiplied and straight values are the same. For semi-transparent pixels, the kernel compares premultiplied colors. If that matters, use `ImageByteFormat.rawStraightRgba` for the comparison.

A widget test with `tester.runAsync` draws a 13×5 image (65 pixels, so the tail path runs), half pure green and half pure red. It checks that exactly the 35 green pixels come back with alpha 0 and the 30 red pixels are still opaque red. It passed on Flutter 3.50.3. I did not run the app on a device or build it for web.

## Trade-offs and limits

- **Check what the SDK version does, not what the API promises.** In 3.14 the new methods exist and are correct on every compiler, but some of them are not SIMD on the VM. If you target Flutter stable today, stick to the operations that are annotated in 3.14.4 or measure first.
- **Wasm is not automatically fast.** With `-O2` the Wasm build was slower than AOT for every version, and the scalar Wasm loop was even slower than `dart2js`. The docs say `-O2` keeps type and bounds checks; `-O3`/`-O4` drop them at the cost of safety. I didn't test those levels.
- **ARM was not measured.** The annotation list is in shared Dart code, so the 3.14 slow path should exist on ARM64 too, but I have no numbers for phones.
- **Only 32-bit lanes.** There are no 8- or 16-bit integer lane types, so byte-level saturating math (brightness, blending) needs unpacking, as with the channel masks here.
- **Standalone Wasm.** Dart 3.14 also makes `dart compile wasm --standalone` produce modules for runtimes such as Wasmtime. Both SDKs compiled the benchmark in standalone mode, with the same SIMD instructions as the JS-hosted builds. I didn't run it, because the module still needs host imports for printing and timing, and the compiler warns that those imports may change between releases.

## Takeaways

1. Dart 3.14 makes `Int32x4` usable for integer pixel work: shifts, comparisons, masks and `anyTrue`/`signMask`. Raise your SDK lower bound to `^3.14.0` to use them without analyzer warnings.
2. On Dart 3.14 VM builds (Flutter 3.50 stable), `abs`, `>>>`, unary `-`, the ordered comparisons, `min` and `max` are not compiled to SIMD. In my test, a kernel that used them was about 3x slower than scalar.
3. Rewriting with `+ - & | ~ >> andNot` made the same kernel about 3.4–3.5x faster than scalar on 3.14 and 3.15 AOT builds (and more under JIT).
4. On the Dart 3.15 beta (Flutter 3.52 beta), the obvious version is fast too, but `min`/`max` are still not annotated.
5. Use scalar code on `dart2js` (`kIsWeb && !kIsWasm`); there `Int32x4` is emulated.
6. Always keep a scalar reference and compare outputs byte for byte. That check is cheap, and it catches endianness and tail bugs.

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
