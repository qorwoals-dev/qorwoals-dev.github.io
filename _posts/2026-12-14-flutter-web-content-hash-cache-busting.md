---
title: "Flutter 3.50 `--web-content-hash`: long-lived caching for Flutter web without stale deploys"
tags: [flutter, flutter-web, caching, deployment]
---

Anyone who has shipped a Flutter web app has heard this bug report: "I deployed the fix, but users still see the old version." The cause is almost always HTTP caching. Flutter web used to write the same filenames on every build: `main.dart.js`, `assets/AssetManifest.bin.json`, `assets/fonts/MaterialIcons-Regular.otf`. A server can't tell browsers to keep those files for a long time, because the next deploy reuses the names. Most teams fell back to short cache lifetimes or `no-cache`, which means a round trip on every load. Some hand-edited `?v=123` query strings into `index.html`.

Flutter 3.50, released November 11, 2026, adds a build flag for this: `flutter build web --web-content-hash`. It puts a content hash into the filename of every compiled entrypoint and every file under `assets/`. A hashed file can then be cached for a year, and only two small bootstrap files need to be revalidated. This post explains what the flag does, what I saw when I built and served an app with it, and where it can still trip you up.

## Versions used

| Component | Version |
|---|---|
| Flutter (stable) | 3.50.3, framework revision `493b58a7f9`, released 2026-12-10 |
| Dart (bundled) | 3.14.3 |
| `material_ui` | 1.13.0 (from the `^1.1.0` that `flutter create` wrote) |
| Browser for the load test | Google Chrome for Testing 158.0.8127.107, headless, driven by Playwright |

All builds ran on Linux x64. Filenames, error messages and command output below are copied from those runs. Your hashes will be different.

## Background: what the flag replaces

Here is what `flutter build web` writes into `build/web` without the flag (the `canvaskit/` directory is left out):

```text
assets/AssetManifest.bin
assets/AssetManifest.bin.json
assets/FontManifest.json
assets/NOTICES
assets/assets/greeting.txt
assets/assets/images/logo.png
assets/fonts/MaterialIcons-Regular.otf
...
flutter.js
flutter_bootstrap.js
index.html
main.dart.js
version.json
```

The file names say nothing about the version. Flutter's web FAQ explains the result: with a one-hour `Cache-Control`, the browser and the CDN may serve the old app for up to an hour after a deploy. The old app may then call backend APIs that have already changed. For builds without the flag, the FAQ's advice is to add a build ID to the bootstrap script URL yourself, for example `flutter_bootstrap.js?v=123`. That only covers one file. The assets and the compiled entrypoint still keep fixed names.

The 3.50.0 release notes list the feature as a series of pull requests by `kevmoo`. Separate PRs add hashing for entrypoints, hashing for static assets, and the `precache_manifest.json` output. Another resolves asset keys through the hashed manifests and unhides the flag, and a fix hashes source maps before rewriting `sourceMappingURL`.

## How it works

### Hashed filenames

Here is the same project built with the flag:

```bash
flutter build web --web-content-hash
```

```text
assets/AssetManifest.8a0b5992.bin
assets/AssetManifest.bin.7ed2866b.json
assets/FontManifest.f73b8329.json
assets/NOTICES.fa5ef77f
assets/assets/greeting.586622c2.txt
assets/assets/images/logo.3dce9907.png
assets/fonts/MaterialIcons-Regular.0b3e4cb5.otf
...
flutter.js
flutter_bootstrap.js
index.html
main.dart.5e640ee2.js
precache_manifest.json
version.json
```

The deployment docs say Flutter inserts "an eight-character truncated SHA-256 content hash" before the file extension. Extensionless files get it as a suffix (`NOTICES.HASH`). That is easy to check:

```text
$ sha256sum assets/assets/greeting.586622c2.txt main.dart.5e640ee2.js | cut -c1-12
586622c26589
5e640ee28c85
```

The first eight hex digits of each digest match the name. Because the hash comes from the file's bytes, identical files get identical hashes. `logo.png` was a copy of the template's `icons/Icon-192.png`, and both came out as `3dce9907`.

With `--wasm`, the WebAssembly module and its JS support module are hashed too. My build produced `main.dart.23d4cd7a.wasm` and `main.dart.854d2a3e.mjs` alongside the `main.dart.5e640ee2.js` fallback.

### How the app finds renamed files

`index.html` and `flutter_bootstrap.js` keep their names; they're the fixed entry points. The flag rewrites the `_flutter.buildConfig` object that the build injects into `flutter_bootstrap.js`. Here it is from the `--wasm` build, with the engine fields trimmed:

```js
_flutter.buildConfig = {
  "builds": [
    {"compileTarget": "dart2wasm", "renderer": "skwasm",
     "mainWasmPath": "main.dart.23d4cd7a.wasm",
     "jsSupportRuntimePath": "main.dart.854d2a3e.mjs"},
    {"compileTarget": "dart2js", "renderer": "canvaskit",
     "mainJsPath": "main.dart.5e640ee2.js"}
  ],
  "assetManifest": "AssetManifest.bin.ac99f8f0.json",
  "fontManifest": "FontManifest.344dc1c5.json",
  "extraAssets": {
    "NOTICES": "NOTICES.fa5ef77f",
    "fonts/MaterialIcons-Regular.otf": "fonts/MaterialIcons-Regular.78473b5d.otf",
    ...
  }
};
```

The loader reads the entrypoint paths from here. The hashed asset manifest maps each logical asset key to its hashed file. So Dart code doesn't change: `Image.asset('assets/images/logo.png')` and `rootBundle.loadString('assets/greeting.txt')` still use the original keys. This is the app I tested:

```dart
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

void main() => runApp(const MaterialApp(home: HomePage()));

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            // Resolved through the asset manifest, so the hashed name is found.
            Image.asset('assets/images/logo.png', width: 96),
            FutureBuilder<String>(
              future: rootBundle.loadString('assets/greeting.txt'),
              builder: (context, snapshot) => Text(snapshot.data ?? '...'),
            ),
          ],
        ),
      ),
    );
  }
}
```

I loaded the hashed build in headless Chrome and logged every response. The app rendered the image and the text. The browser requested `/assets/assets/greeting.6a13a3f3.txt` and `/assets/assets/images/logo.3dce9907.png` and got a 200 for each. No request for an unhashed asset name appeared.

### What changes between deploys

Next, I changed one line in `assets/greeting.txt`, rebuilt, and compared the two `precache_manifest.json` files:

```text
removed ['assets/AssetManifest.8a0b5992.bin', 'assets/AssetManifest.bin.7ed2866b.json', 'assets/assets/greeting.586622c2.txt']
added   ['assets/AssetManifest.6980ef52.bin', 'assets/AssetManifest.bin.ac99f8f0.json', 'assets/assets/greeting.6a13a3f3.txt']
same URL, new hash: ['flutter_bootstrap.js']
```

Only the changed asset and the two asset manifests that point to it got new names. `main.dart.5e640ee2.js` came out byte-identical, and so did `index.html`. In `flutter_bootstrap.js`, only the two manifest filenames changed. A returning visitor revalidates the unhashed files, gets a new `flutter_bootstrap.js`, and fetches only the renamed files the app actually requests. The 1.9 MB compiled app stays in the browser cache. This held for my small app. A Dart code change will of course produce a new entrypoint hash.

### `precache_manifest.json`

The flag also writes a list of every deployable file, sorted by URL:

```json
{
  "version": 1,
  "entries": [
    {
      "url": "assets/assets/greeting.586622c2.txt",
      "hash": "586622c2",
      "size": 9,
      "urlHashed": true
    },
    {
      "url": "flutter_bootstrap.js",
      "hash": "647913b7",
      "size": 14582,
      "urlHashed": false
    }
  ]
}
```

(The real file has 22 entries; two are shown here.) `urlHashed` says whether the hash is in the file name. Unhashed files such as `index.html`, `favicon.png` and the `icons/` still get a `hash`, so a tool can tell when they change. The docs say this file is meant for custom service workers and Workbox pipelines. In those, you pass `revision: entry.urlHashed ? null : entry.hash`, so files with a hashed URL aren't cache-busted a second time with a query parameter. It replaces the deprecated `flutter_service_worker.js` tokens. In my 3.50.3 build, the generated `flutter_service_worker.js` was only a stub that unregisters itself and reloads its clients.

## Serving it: two cache policies

The build ends with a reminder:

```text
Serving tip: Configure your web host to serve "index.html" and "flutter_bootstrap.js"
with "Cache-Control: no-cache" (or revalidation) so browser clients immediately pick up new deployments.
Hashed entrypoint files (*.<hash>.*) can be served with long-term immutable caching (e.g. "Cache-Control: max-age=31536000, immutable").
```

So you need two policies. Files with a hashed name get `public, max-age=31536000, immutable`. Everything else gets `no-cache` or `max-age=0, must-revalidate`. The docs list both groups. The unhashed group includes `manifest.json`, `version.json`, `favicon.png`, `icons/**`, anything else copied from `web/`, `precache_manifest.json` and `canvaskit/**`.

`precache_manifest.json` already says which group each file belongs to, so a server doesn't need to guess from filename patterns. Here is a small `dart:io` server I used to test this locally:

```dart
// Serves build/web with Cache-Control headers derived from
// precache_manifest.json. Run: dart run tool/serve_web.dart
import 'dart:convert';
import 'dart:io';

const immutable = 'public, max-age=31536000, immutable';
const revalidate = 'no-cache';

Future<void> main() async {
  final root = Directory('build/web');
  final manifest = jsonDecode(
    await File('${root.path}/precache_manifest.json').readAsString(),
  ) as Map<String, dynamic>;

  // Only files whose *name* carries the hash may be cached forever.
  final hashedUrls = {
    for (final e in manifest['entries'] as List)
      if (e['urlHashed'] == true) e['url'] as String,
  };

  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 8080);
  stdout.writeln(
    'Serving ${root.path} on http://localhost:8080 '
    '(${hashedUrls.length} immutable files)',
  );

  await for (final req in server) {
    var path = Uri.decodeComponent(req.uri.path)
        .replaceFirst(RegExp('^/+'), '');
    if (path.isEmpty) path = 'index.html';
    final file = File('${root.path}/$path');

    if (path.contains('..') || !await file.exists()) {
      // A real 404 (not index.html) so a missing hashed file is visible.
      req.response
        ..statusCode = HttpStatus.notFound
        ..headers.set(HttpHeaders.cacheControlHeader, revalidate);
      await req.response.close();
      continue;
    }

    req.response.headers
      ..contentType = _contentType(path)
      ..set(
        HttpHeaders.cacheControlHeader,
        hashedUrls.contains(path) ? immutable : revalidate,
      );
    await req.response.addStream(file.openRead());
    await req.response.close();
  }
}

ContentType _contentType(String path) => switch (path.split('.').last) {
  'html' => ContentType.html,
  'js' || 'mjs' => ContentType('text', 'javascript', charset: 'utf-8'),
  'json' => ContentType.json,
  'wasm' => ContentType('application', 'wasm'),
  'png' => ContentType('image', 'png'),
  _ => ContentType.binary,
};
```

It's a test harness, not a production server. `dart analyze` reported no issues with it. Here are the headers it served for the `--wasm` build (abridged `curl -D -` output):

```text
-- /                                       200  cache-control: no-cache
-- /flutter_bootstrap.js                   200  cache-control: no-cache
-- /main.dart.5e640ee2.js                  200  cache-control: public, max-age=31536000, immutable
-- /main.dart.23d4cd7a.wasm                200  cache-control: public, max-age=31536000, immutable
-- /assets/AssetManifest.bin.ac99f8f0.json 200  cache-control: public, max-age=31536000, immutable
-- /main.dart.js                           404  cache-control: no-cache
```

Chrome loaded the Wasm build through this server with no failed requests. It warned that Skwasm would run single-threaded, because the page wasn't cross-origin isolated. That has nothing to do with hashing; the deployment docs cover the COOP/COEP headers that fix it.

On Firebase Hosting, the web FAQ has a complete `firebase.json`. It sets `max-age=0, must-revalidate` on `**` and `404.html`, and `public, max-age=31536000, immutable` on `assets/**` and `main.dart.*.+(js|wasm|mjs)`. Copy that one rather than writing your own.

## Guardrails: when the build refuses

The flag checks your project before it builds. I triggered all three failures I tried, and each one stopped the build with a clear message.

An `index.html` that still loads `main.dart.js` directly fails before compiling starts:

```text
Cannot build with "--web-content-hash" because web/index.html contains direct references to "main.dart.js" or the deprecated "FlutterLoader.loadEntrypoint" API.
Modern Flutter Web applications use the templated "flutter_bootstrap.js" loader script which automatically resolves content-hashed entrypoints. Please update web/index.html or run "flutter create . --platforms web" to migrate.
```

A custom `web/flutter_bootstrap.js` without the build-config token also fails:

```text
Cannot build with "--web-content-hash" because web/flutter_bootstrap.js does not contain the "{{flutter_build_config}}" placeholder required to inject content-hashed entrypoint and manifest filenames.
```

A deferred import (`import 'extra.dart' deferred as extra;` plus a `loadLibrary()` call) fails during compilation:

```text
Target dart2js failed: Error: "--web-content-hash" does not yet support deferred imports: deferred part files keep unhashed names and can be served stale from the browser cache alongside a new entrypoint. Remove the deferred imports or build without "--web-content-hash".
```

The first two checks are fast. The deferred-import error came only after the compile step, about two minutes into the build on my machine.

## Trade-offs and limitations

- **No deferred loading.** Apps that use `deferred as` to split their bundle can't use the flag yet. The docs also say `--enable-wasm-deferred-loading` is incompatible with it.
- **Fixed asset URLs break.** Files under `build/web/assets/` really are renamed on disk. Anything that requests `assets/...` by a literal path (a `<link>` in `index.html`, CSS, a JavaScript `fetch`) gets a 404. In the hashed build, `/main.dart.js` and `/assets/assets/greeting.txt` no longer exist. Load assets through `rootBundle` or the asset APIs.
- **Open tabs during a rollout.** A tab that is still running release N-1 may lazily request an asset with N-1's hash after you deploy N. The docs recommend overlay deployments: keep at least the previous release's hashed `main.dart.*` and `assets/**` files next to the new ones (or prune them after a 24–72 hour grace window), and upload `index.html` and `flutter_bootstrap.js` last. If you deploy by deleting the bucket and re-uploading, this breaks.
- **SPA rewrites can hide 404s.** A catch-all rewrite to `index.html` turns a missing hashed file into `200 text/html`. The engine then gets HTML where it expected JavaScript or an asset. Exclude `/assets/**`, `/canvaskit/**`, `/icons/**` and `/main.dart.*` from the rewrite, as the FAQ's `firebase.json` does.
- **CanvasKit isn't hashed.** By default the engine's CanvasKit/Skwasm files come from `www.gstatic.com` under a URL that includes the engine revision (I saw `/flutter-canvaskit/9512202666…/`), so that is already safe. With `--no-web-resources-cdn`, the local `canvaskit/**` copy keeps the same names across Flutter upgrades. Don't serve it as immutable.
- **You still need two cache rules.** The flag only renames files. If `index.html` or `flutter_bootstrap.js` gets cached for an hour, users still get the old app for that hour.

## Takeaways

1. On Flutter 3.50+, `flutter build web --web-content-hash` (with or without `--wasm`) gives compiled entrypoints and everything under `assets/` an 8-character SHA-256 hash in their names. Your Dart code keeps using the same asset keys.
2. Serve hashed files as `public, max-age=31536000, immutable`. Serve `index.html`, `flutter_bootstrap.js` and other unhashed files with revalidation. `precache_manifest.json` (`urlHashed`) tells you which is which.
3. After a small asset change, only that asset and the asset manifests got new names in my test. The compiled app stayed cached.
4. Before you turn it on, check for deferred imports, hard-coded `assets/` URLs, an old `index.html` loader, and SPA rewrites that swallow 404s. Plan a rollout that keeps the previous release's hashed files around.

## References

- What's new in Flutter 3.50 (Built-in web content hashing): https://flutter.dev/blog/whats-new-in-flutter-3-50
- Build and release a web app, "Web content hashing": https://docs.flutter.dev/deployment/web#web-content-hashing
- Flutter web FAQ (cache headers, `firebase.json` example): https://docs.flutter.dev/platform-integration/web/faq
- Flutter 3.50.0 release notes: https://docs.flutter.dev/release/release-notes/release-notes-3.50.0
- flutter/flutter#190153, entrypoint hashing: https://github.com/flutter/flutter/pull/190153
- flutter/flutter#191919, static asset hashing: https://github.com/flutter/flutter/pull/191919
- flutter/flutter#192953, `precache_manifest.json`: https://github.com/flutter/flutter/pull/192953
- flutter/flutter#193040, hashed manifest resolution and unhiding the flag: https://github.com/flutter/flutter/pull/193040
- flutter/flutter#193614, source map hashing fix: https://github.com/flutter/flutter/pull/193614
- Flutter SDK releases (Linux JSON): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
