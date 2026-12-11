---
title: "Tree-shaking native code with @RecordUse and link hooks: an end-to-end Dart example"
tags: [flutter, dart, ffi, build-hooks]
---

Dart's AOT compiler has always removed Dart code your app never reaches. Native code was another story. If a package bundled a C library with 300 functions and your app called two of them, all 300 shipped. Image decoders, SQLite, and audio engines are big, so that cost adds up.

Dart 3.13 (August 12, 2026) closed that gap. The compiler can now record which annotated declarations are reachable. A package's **link hook** reads that record and tells the native linker which symbols to keep. The official material describes the parts one at a time: the `@RecordUse()` annotation, `package:record_use`, `hook/link.dart`, and `LinkerOptions.treeshake`. It is less clear how they fit together, or what goes wrong when one piece is slightly off.

This post builds a small FFI package from scratch, tree-shakes its C library, and checks the result with `nm`. I hit two traps along the way. Both produce a build that looks fine, and one of them produces a binary that crashes. I'll show both.

## Versions used

Everything below was built and run on Linux x64:

| Component | Version |
|---|---|
| Dart SDK | 3.14.3 (stable, 2026-12-08) |
| `hooks` | 2.2.0 |
| `code_assets` | 2.2.0 |
| `native_toolchain_c` | 0.19.6 |
| `record_use` | 1.1.1 |
| `meta` | 1.19.0 |
| `ffi` | 2.2.0 |
| C compiler | clang 18.1.3 |

Link hooks and recorded-use tree-shaking arrived in Dart 3.13, according to the hooks documentation. The APIs have since left experimental status: `meta` 1.19.0 says `@RecordUse()` is "no longer considered experimental", `hooks` 2.1.0 graduated `LinkInput.recordedUses`, and `record_use` reached 1.0.0 in July 2026.

## How the pieces fit

There are three moving parts:

1. **`@RecordUse()`** (from `package:meta`) marks a declaration. During whole-program AOT compilation, the compiler records every reachable call to that declaration, plus the constant arguments it can evaluate. You can put it on top-level functions, static methods, getters and setters, operators, extension members, and non-redirecting factory constructors. On a `final class` or `enum`, it records instances instead. It is only allowed on declarations in a package's `lib/` directory.
2. **`hook/build.dart`** compiles the C code. When linking is enabled, it doesn't send the result to the app bundle. It routes the result to the package's own link hook.
3. **`hook/link.dart`** runs at bundling time. It gets `input.recordedUses`, a `Recordings` object from `package:record_use`, and decides what to emit.

`native_toolchain_c` provides `CLibrary`, a helper that splits the work between the two hooks. Its `build` method looks at `input.config.linkingEnabled`. If linking is on, it compiles a **static** archive and routes it with `ToLinkHook`. If linking is off, it produces a **dynamic** library and sends it straight to the bundle. Its `link` method then links the archive into a shared library with the `LinkerOptions` you pass.

The hooks docs specify two edge cases, and the link hook must handle both:

- If `input.recordedUses` is `null`, keep all symbols (pass `symbolsToKeep: null`).
- If the set of symbols to keep is **empty**, `CLibrary.link` skips the library entirely, and nothing is bundled.

## The example: a three-function C library

The package is called `hashes`. It exposes CRC-32, Adler-32 and FNV-1a, all implemented in one C file, `src/hashes.c`, as `hashes_crc32`, `hashes_adler32` and `hashes_fnv1a64`.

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

Hook dependencies go under `dependencies`, not `dev_dependencies`. The hooks docs require this.

The bindings are written by hand here. FFIgen can generate them, together with a name mapping. Each `@Native` function also carries `@RecordUse()`:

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

The recordings identify *Dart* declarations, not C symbols, so you need a mapping like `nativeSymbols`. The official `stb_image` and `sqlite` examples use an FFIgen-generated `recordUseMapping` for the same purpose.

The public API copies the bytes into native memory:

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

Why not pass `bytes.address` and skip the copy? That is the second trap, covered below.

### The shared C library spec and the build hook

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

`assetName` matters. The asset ID becomes `package:hashes/src/bindings.dart`, which is the library that holds the `@Native` declarations, so the runtime can resolve them. The `flags` line is the first trap. I'll explain it after the results.

### The link hook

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

The official examples use `recordUseMapping[e.name]!`. That also fails on an unknown name, but with a bare null-check error. This hook filters by library URI, because every key in `uses.calls` is a `Definition` with a `library`. It then fails loudly with a message that names the definition.

### The app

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

The app's `pubspec.yaml` just adds `hashes` as a path dependency.

## Results

`dart run bin/app.dart` runs in JIT mode. The build hook's input had `"linking_enabled": false`, so `CLibrary.build` produced a dynamic library with all three functions and no link hook ran:

```text
$ nm -D --defined-only <jit build>/libhashes.so
00000000000011c0 T hashes_adler32
0000000000001100 T hashes_crc32
00000000000012b0 T hashes_fnv1a64
```

`dart build cli` sets `linking_enabled: true`, compiles AOT, and runs the link hooks. The recorded uses file the SDK passed to the hook listed exactly two definitions, `crc32Native` and `fnv1a64Native`. The hook printed `keeping {hashes_crc32, hashes_fnv1a64}`. `native_toolchain_c` then linked with `-Wl,-u,<symbol>` for each kept symbol, plus `--gc-sections`, `--strip-debug`, and a generated `--version-script`. The bundled library:

```text
$ nm build/cli/linux_x64/bundle/lib/libhashes.so | grep hashes_
0000000000001100 T hashes_crc32
00000000000011c0 T hashes_fnv1a64
$ ./build/cli/linux_x64/bundle/bin/app --fnv
crc32 = 0xb74574de
fnv1a64 = 0x2374316b9b449782
```

`hashes_fnv1a64` was kept even though it only runs when `--fnv` is passed. Recording follows **static reachability**, not runtime behavior. If a call is in reachable code, it counts. In a second app that only tore off the Dart wrapper (`hashes.crc32`) and never called it, `crc32Native` was still recorded, because the wrapper's body is reachable.

## Trap 1: `--gc-sections` needs one section per function

My first build used `CLibrary` without the `flags` line, which is how the official `sqlite`, `stb_image` and `mini_audio` examples declare it. The link hook got the right symbol set, but look at the bundled library:

```text
$ nm build/cli/linux_x64/bundle/lib/libhashes.so | grep hashes_
00000000000011c0 t hashes_adler32
0000000000001100 T hashes_crc32
00000000000012b0 T hashes_fnv1a64
```

`hashes_adler32` is still there. It is a lowercase `t` (local, not exported), at the same address it had before. The version script hid the symbol, but the code was not removed. `--gc-sections` throws away *sections*, and clang put all three functions into one `.text` section, so nothing could be collected. `size` reported 1,741 text bytes in the unlinked library and 1,692 in this "tree-shaken" one.

With `-ffunction-sections -fdata-sections`, each function gets its own section. In the same build, `hashes_adler32` disappeared from the symbol table, and text dropped to 1,424 bytes. That is a toy library, so the absolute numbers are meaningless. What matters is that unused code is actually gone. I only checked this with clang on Linux. Other platforms use other linkers, which I did not test, so check your own targets with `nm` or `size` rather than assuming.

## Trap 2: a different recorded name breaks the mapping silently

My first version of `hashes.dart` avoided the `malloc` copy by passing typed-data addresses straight to the leaf calls: `crc32Native(bytes.address, bytes.length)`. It analyzed cleanly and worked under `dart run`. The AOT build also succeeded. Running the binary did not:

```text
Invalid argument(s): Couldn't resolve native function 'hashes_crc32' in
'package:hashes/src/bindings.dart' : No asset with id
'package:hashes/src/bindings.dart' found.
```

The recorded uses file explained why. With `.address` arguments, the definitions were recorded as `#crc32Native#T` and `#fnv1a64Native#T`, compiler-generated names, instead of `crc32Native` and `fnv1a64Native`. My first link hook used `.nonNulls` to ignore names it didn't recognize. It ended up with an empty set, and `CLibrary.link` printed "Skipping linking as no symbols are to be kept" and bundled no library at all.

I didn't find this behavior documented, so treat it as an observation on Dart 3.14.3, not a specification. The defensive lesson holds either way. **A link hook should never silently ignore a recorded definition from its own bindings library.** The hook above throws, so this case becomes a build error instead of a runtime crash. You can still use `.address` if you also map the generated name, but I chose to avoid it.

## Trade-offs and when to use it

- **Who benefits:** authors of packages that wrap large native libraries, where apps typically use a small slice of the API. For a small library like this one, a dynamic library with every symbol is simpler.
- **Debug vs. release:** JIT runs get the full dynamic library, and link hooks don't run there. Your tree-shaking logic only runs in AOT builds, so test those in CI and run the binary, not just the build.
- **Static reachability is conservative.** Code behind a runtime flag is kept. Dynamic dispatch through tear-offs still counts as a use.
- **Flutter:** the Dart 3.13 announcement presents this for both Dart and Flutter apps. I verified only `dart build cli` here. I did not test a `flutter build`.
- **Beyond native code:** `@RecordUse()` also records constant arguments and `final class`/`enum` instances. The `record_use` README shows how a link hook could use them to keep only the translations or assets an app references. That is the same mechanism with a different payload.

## Takeaways

1. Put `@RecordUse()` on every `@Native` binding, build with `CLibrary`, and pass the recorded symbols to `LinkerOptions.treeshake` in `hook/link.dart`. Remember that `null` means keep everything and an empty set means bundle nothing.
2. Compile with `-ffunction-sections -fdata-sections` (at least with clang on Linux). Otherwise "tree-shaken" symbols may only be hidden, not removed. Verify with `nm` and `size`.
3. Make the link hook fail on unmapped recordings from your bindings library. A silent skip produces a binary that builds fine and then crashes on its first FFI call.
4. Test the AOT artifact itself. `dart run` never exercises any of this.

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
