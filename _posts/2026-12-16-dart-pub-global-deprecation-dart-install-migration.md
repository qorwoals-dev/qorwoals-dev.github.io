---
title: "`dart pub global` is on its way out: moving your Flutter CLI tools to `dart install` and `dart run pkg@`"
tags: [flutter, dart, pub, cli-tools]
---

Most Flutter developers have a few global tools: `melos` for monorepos, `flutterfire` for Firebase setup, maybe `very_good` or `fvm`. For years the way to get them was `dart pub global activate`. On December 14, 2026, a change landed in the pub repository that deprecates the whole `pub global` command group "ahead of planned removal in Dart 4.0". The Dart 3.15 changelog (still marked "Unreleased") now lists it.

The replacements, `dart install` and `dart run <package>@`, are not new. They have been in stable Dart since 3.10 and 3.12, so you can migrate today. They are not drop-in replacements, though. Both compile tools ahead-of-time (AOT) instead of running a JIT snapshot, and that changes what a tool can do at runtime. This post covers the mapping and three things that broke when I tested real and hand-made tools.

## Versions used

| Component | Version |
|---|---|
| Flutter stable | 3.50.3 (Dart 3.14.3) |
| Flutter beta | 3.52.0-0.1.pre (Dart 3.15.0-235.1.beta) |
| pub (from source) | commit `7dff14c0`, "Deprecate `pub global` command (#4964)", run on the beta SDK |
| Tools | `melos` 8.11.0, `flutterfire_cli` 1.5.0, `sqlite3` 3.9.3 |
| OS | Linux x64 |

Important: the deprecation is **not in any released SDK yet**. The 3.15 beta I tested still runs `dart pub global activate` with no warning. To see the warning, I ran pub from source at the deprecation commit. The wording may change before Dart 3.15 ships, and I don't guess a release date.

## Background: three commands, three releases

The new tool commands arrived step by step:

- **Dart 3.10** added `dart install`, `dart installed` and `dart uninstall`. The changelog calls them "the modern way to globally install and run Dart CLI tools", and says they compile tools "to self-contained, native AOT binaries using `dart build cli`".
- **Dart 3.12** added `dart run <package>@<descriptor>`, which runs a package from pub.dev without installing it, "similar to `npx` in Node". The same release gave `dart install` the same `@<descriptor>` syntax.
- **Dart 3.15** (Unreleased) deprecates `dart pub global` and its subcommands, and adds a warning when `pub global activate` meets a package that uses build hooks.

Here is what the deprecated `activate` prints once the change ships. I captured this by running pub at commit `7dff14c0`:

```text
Warning: `dart pub global activate` is deprecated and will be removed in Dart 4.0.
Use `dart install <package>` instead.
Learn more: https://dart.dev/go/pub-global-migration
```

The warning goes to stderr, so scripts that parse stdout keep working. `global list` and `global run` print the same kind of warning, and `--help` marks all four subcommands as "(Deprecated)". `global deactivate` stays silent, so you can clean up old activations without noise. The commit message says the warnings always name `dart`, even when you call them through `flutter pub global`.

One trap for Flutter users: `flutter install` is not the replacement. On Flutter 3.50.3 its help says "Install a Flutter app on an attached device." Use `dart install`. The `dart` in Flutter's `bin/` directory works; that is the one I used.

## How the new commands work

`dart pub global activate` resolves the package into `~/.pub-cache/global_packages/`, builds a JIT snapshot named after the SDK version (for example `melos.dart-3.14.3.snapshot`), and writes a small shell script ("binstub") into `~/.pub-cache/bin`. The binstub runs that snapshot with whatever `dart` is on your `PATH`. If the snapshot is stale, which happens after an SDK upgrade, the VM exits with code 253 and the binstub falls back to `dart pub global run`.

`dart install` builds a real app bundle with `dart build cli`. This is the Linux layout I got for `melos` (`<install>` is `~/.local/state/Dart/install`):

```text
<install>/bin/melos -> <install>/app-bundles/melos/hosted/8.11.0/bundle/bin/melos
<install>/app-bundles/melos/hosted/8.11.0/bundle/bin/melos
<install>/app-bundles/melos/hosted/8.11.0/bundle/lib/libdartaotmelos.so
<install>/app-bundles/melos/hosted/8.11.0/pubspec.lock
<install>/app-bundles/melos/hosted/8.11.0/pubspec.yaml
```

`bundle/bin/melos` is the runtime, and the compiled program lives in `bundle/lib/`. The bundle doesn't need a Dart SDK at all. With an empty environment (`env -i`), the installed `melos --version` printed `8.11.0`, and the old binstub failed with `dart: not found`. So the new tools survive SDK upgrades and switching Flutter versions.

`dart run <package>@` uses the same machinery. The dart.dev docs say remote executables are compiled AOT and "Dart caches the compiled native executable for subsequent runs". On my machine, that cache is the same `app-bundles` directory. After a `dart run flutterfire_cli:flutterfire@1.5.0`, `dart installed -a` listed `flutterfire_cli 1.5.0 (not active)`: compiled, but not on `PATH`.

## The migration, command by command

Here is the mapping, based on the `--help` output of both command sets on 3.14.3:

| Old | New |
|---|---|
| `dart pub global activate melos 8.11.0` | `dart install melos@8.11.0` |
| `dart pub global activate --source git <url> --git-path p --git-ref r` | `dart install "pkg@{git: {url: <url>, path: p, ref: r}}"` |
| `dart pub global activate --source path .` | `dart install "pkg@{path: $PWD}"` (see below) |
| `dart pub global list` | `dart installed` (add `-a` to see inactive bundles) |
| `dart pub global deactivate melos` | `dart uninstall melos` |
| `dart pub global run melos:melos` | `dart run melos@8.11.0` |

Two `activate` options have no equivalent: `-x/--executable` (put only some executables on `PATH`) and `--no-executables`. `dart install` always installs every executable listed in the package's `executables` section.

New tools go to a new directory, so update your `PATH`. On Linux the docs give:

```bash
export PATH="$HOME/.local/state/Dart/install/bin:$PATH"
```

(macOS uses `~/Library/Application Support/Dart/install/bin`, Windows `%LOCALAPPDATA%\Dart\install\bin`, and `DART_DATA_HOME` overrides all three.) The docs also warn about shadowing: if `~/.pub-cache/bin` comes first on `PATH`, the old `melos` still wins. Put the new directory first, or run `dart pub global deactivate melos`.

The migration I ran for two common Flutter tools:

```bash
dart pub global deactivate melos
dart pub global deactivate flutterfire_cli

dart install melos@8.11.0
dart install flutterfire_cli@1.5.0   # puts `flutterfire` on PATH
dart installed
```

## Gotcha 1: the package name is not always the executable name

`dart run <package>@` runs the executable that has the same name as the package. `flutterfire_cli`'s executable is called `flutterfire`, so you need the `:executable` part. If you leave it out, 3.14.3 and the 3.15 beta both fail with a raw stack trace, not a friendly message (first lines shown, path shortened):

```bash
dart run flutterfire_cli:flutterfire@1.5.0 --version   # prints 1.5.0
dart run flutterfire_cli@1.5.0 --version               # fails
```

```text
ProcessException: No such file or directory
  Command: ~/.local/state/Dart/install/app-bundles/flutterfire_cli/hosted/1.5.0/bundle/bin/flutterfire_cli --version
```

`dart install` doesn't have this problem, because it installs whatever is listed under `executables`.

A smaller trap with local tools: on 3.14.3, a **relative** path descriptor didn't work for me. `dart install "my_tool@{path: .}"` and `{path: ../my_tool}` were resolved against a temporary helper package, not my current directory. The first failed with `"name" field doesn't match expected name "my_tool"`, the second with "could not find package". The same commands worked on the 3.15 beta, and `pub global activate --source path .` handled them fine. I couldn't find a changelog entry for this, so treat it as my observation. Until 3.15 ships, pass an absolute path such as `$PWD`.

## Gotcha 2: AOT changes what a tool can see at runtime

A JIT snapshot runs next to the package sources in the pub cache. An AOT bundle doesn't. Code-generation tools often break here, because they read template files that ship inside the package. To test this, I wrote a small tool that finds its own template with `Isolate.resolvePackageUri`:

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

Activated with `dart pub global activate --source path`, it printed the template. Installed with `dart install "asset_tool@{path: ...}"` (and the same through `dart run asset_tool@{path: ...}`) it failed. I shortened the paths below:

```text
script:     file://~/.local/state/Dart/install/app-bundles/asset_tool/local/bundle/lib/libdartaotasset_tool.so
executable: ~/.local/state/Dart/install/app-bundles/asset_tool/local/bundle/bin/asset_tool
template:   null
Cannot locate templates/hello.txt
```

This is documented behavior, not a bug. The `Isolate.resolvePackageUri` docs say that when "source files are not available", the result may be wrong "or be `null`". Note also that `Platform.script` now points at a `.so` file, so code that finds files relative to the script breaks too. Same result on 3.14.3 and on the 3.15 beta.

`dart:mirrors` is a harder failure. AOT doesn't support it, so `dart install` stops at compile time with `Error: Dart library 'dart:mirrors' is not available on this platform.` The same tool runs fine under `pub global activate`.

One fix that worked for me was to embed the template in Dart code. Many tools already do this, either generated at build time or written by hand:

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

This version printed the template after `dart install`.

## Gotcha 3: `pub global activate` never ran build hooks

This one goes the other way: the old command is the one that's broken. Build hooks (`hook/build.dart`) are how packages such as `sqlite3` 3.x provide native libraries. I made a tiny tool that depends on `sqlite3: ^3.9.3` and prints `select sqlite_version()`.

- `dart install` printed "Running build hooks...", bundled `libsqlite3.so` next to the program, and the tool printed a version.
- `dart pub global activate --source path` reported success on both 3.14.3 and the 3.15 beta. Then the tool crashed on its first query:

```text
Invalid argument(s): Couldn't resolve native function 'sqlite3_initialize' in 'package:sqlite3/src/ffi/libsqlite3.g.dart' : No asset with id 'package:sqlite3/src/ffi/libsqlite3.g.dart' found. No available native assets.
```

The upcoming pub adds a warning for exactly this case. With pub from source, `activate` now says:

```text
Warning: The dependency of sql_tool, sqlite3 uses hooks.
`dart pub global activate` does not run hooks, so executables relying on them may fail at runtime.
Use `dart install` instead.
```

If a tool you activated globally crashes on native code, this is a likely cause.

## Trade-offs and when to use which

- **Install time.** AOT compilation takes longer. On this shared 2-core machine, `dart install melos` took about 8–9 seconds, and `pub global activate` about 2 seconds. These are single runs on my machine, not a benchmark.
- **Disk.** Each install is a full bundle with its own runtime. For `melos` that was about 10 MB. `dart run pkg@` bundles stay on disk too; `dart installed -a` lists them, and `dart uninstall <package>` removes them.
- **No VM flags.** The docs say remote runs don't support VM options or debugging flags such as `--observe` or `--enable-asserts`.
- **Project tools belong in the project.** If a tool works on one repository (code generators, `flutter_launcher_icons`), a `dev_dependencies` entry plus `dart run <package>` keeps its version in `pubspec.lock` for everyone. Use `dart install` for tools you use across projects, and `dart run pkg@<exact version>` for one-off or CI commands. Pin the version in CI, because a bare `pkg@` takes the latest compatible release.

If you maintain a CLI package, test the way your users will soon run it before Dart 4.0 forces the issue:

```bash
dart install "my_tool@{path: $PWD}"
my_tool --help
dart uninstall my_tool
```

## Takeaways

1. `dart pub global` is deprecated in the Dart 3.15 changelog (merged December 14, 2026; not yet in any release), with removal planned for Dart 4.0. `dart install` and `dart run pkg@` already work on Flutter 3.50 stable.
2. The new commands make self-contained AOT bundles in `~/.local/state/Dart/install` on Linux. Add its `bin` to `PATH` and put it ahead of `~/.pub-cache/bin`.
3. Use `dart run package:executable@version` when the names differ, for example `flutterfire_cli:flutterfire`.
4. AOT breaks tools that read package files at runtime or use `dart:mirrors`. Embed resources instead.
5. The new path also fixes a real bug: `pub global activate` never ran build hooks, so tools with native dependencies could install fine and then crash.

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
