---
title: "Flutter 3.50 `--web-content-hash`: 오래된 배포 없이 Flutter 웹을 길게 캐시하기"
tags: [flutter, flutter-web, caching, deployment]
english_post: /blog/flutter-web-content-hash-cache-busting/
---

Flutter 웹 앱을 배포해 본 사람이라면 "수정 사항을 배포했는데 사용자에게는 아직 옛 버전이 보인다"는 버그 리포트를 받아 봤을 겁니다. 원인은 거의 항상 HTTP 캐시입니다. Flutter 웹은 빌드할 때마다 같은 파일 이름을 썼습니다. `main.dart.js`, `assets/AssetManifest.bin.json`, `assets/fonts/MaterialIcons-Regular.otf` 같은 이름입니다. 다음 배포가 같은 이름을 다시 쓰니, 서버는 브라우저에게 이 파일들을 오래 보관하라고 할 수가 없습니다. 그래서 대부분의 팀은 캐시 수명을 짧게 잡거나 `no-cache`로 두었고, 페이지를 열 때마다 왕복 요청이 생겼습니다. `index.html`에 `?v=123` 같은 쿼리 문자열을 손으로 붙이는 팀도 있었습니다.

2026년 11월 11일에 나온 Flutter 3.50에는 이 문제를 위한 빌드 플래그 `flutter build web --web-content-hash`가 추가되었습니다. 컴파일된 엔트리포인트와 `assets/` 아래의 모든 파일 이름에 콘텐츠 해시를 넣어 줍니다. 해시가 붙은 파일은 1년 동안 캐시해도 되고, 다시 확인(revalidate)해야 하는 파일은 작은 부트스트랩 파일 두 개뿐입니다. 이 글에서는 이 플래그가 무엇을 하는지, 실제로 앱을 빌드하고 서빙해 보니 어땠는지, 그리고 아직 어디서 발목을 잡을 수 있는지를 정리합니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter (stable) | 3.50.3, framework revision `493b58a7f9`, 2026-12-10 릴리스 |
| Dart (번들) | 3.14.3 |
| `material_ui` | 1.13.0 (`flutter create`가 써 준 `^1.1.0`에서 해석됨) |
| 로딩 테스트용 브라우저 | Google Chrome for Testing 158.0.8127.107, headless, Playwright로 구동 |

모든 빌드는 Linux x64에서 실행했습니다. 아래의 파일 이름, 에러 메시지, 명령 출력은 그 실행 결과를 그대로 옮긴 것입니다. 여러분이 빌드하면 해시 값은 달라집니다.

## 배경: 이 플래그가 대체하는 것

플래그 없이 `flutter build web`을 실행하면 `build/web`에 이런 파일이 생깁니다(`canvaskit/` 디렉터리는 생략).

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

파일 이름만 봐서는 어느 버전인지 알 수 없습니다. Flutter 웹 FAQ가 그 결과를 설명합니다. `Cache-Control`이 1시간이면 배포 후 최대 1시간 동안 브라우저와 CDN이 옛 앱을 내줄 수 있습니다. 그 옛 앱이 이미 바뀐 백엔드 API를 호출할 수도 있습니다. 플래그를 쓰지 않는 빌드에 대해 FAQ가 권하는 방법은 부트스트랩 스크립트 URL에 빌드 ID를 직접 붙이는 것입니다(예: `flutter_bootstrap.js?v=123`). 하지만 이 방법은 파일 하나만 해결합니다. 에셋과 컴파일된 엔트리포인트는 여전히 같은 이름을 씁니다.

3.50.0 릴리스 노트를 보면 이 기능은 `kevmoo`의 여러 PR로 들어왔습니다. 엔트리포인트 해싱, 정적 에셋 해싱, `precache_manifest.json` 출력이 각각 별도 PR입니다. 해시된 매니페스트로 에셋 키를 찾도록 하면서 플래그를 공개한 PR이 하나 더 있고, `sourceMappingURL`을 다시 쓰기 전에 소스 맵을 해싱하도록 고친 PR도 있습니다.

## 동작 방식

### 해시가 들어간 파일 이름

같은 프로젝트를 플래그를 켜고 빌드하면 다음과 같습니다.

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

배포 문서에 따르면 Flutter는 파일 확장자 앞에 "8자로 자른 SHA-256 콘텐츠 해시"를 넣습니다. 확장자가 없는 파일은 뒤에 붙습니다(`NOTICES.HASH`). 직접 확인하기도 쉽습니다.

```text
$ sha256sum assets/assets/greeting.586622c2.txt main.dart.5e640ee2.js | cut -c1-12
586622c26589
5e640ee28c85
```

각 다이제스트의 앞 8자리 16진수가 파일 이름과 같습니다. 해시는 파일 바이트에서 계산되므로 내용이 같은 파일은 해시도 같습니다. `logo.png`는 템플릿의 `icons/Icon-192.png`를 복사한 파일이었는데, 둘 다 `3dce9907`이 나왔습니다.

`--wasm`을 함께 쓰면 WebAssembly 모듈과 그 JS 지원 모듈도 해싱됩니다. 제 빌드에서는 JS 폴백인 `main.dart.5e640ee2.js` 옆에 `main.dart.23d4cd7a.wasm`과 `main.dart.854d2a3e.mjs`가 생겼습니다.

### 앱은 바뀐 이름을 어떻게 찾을까

`index.html`과 `flutter_bootstrap.js`는 이름이 그대로입니다. 이 둘이 고정된 진입점이기 때문입니다. 대신 이 플래그는 빌드가 `flutter_bootstrap.js`에 주입하는 `_flutter.buildConfig` 객체를 바꿉니다. 아래는 `--wasm` 빌드에서 가져온 것으로, 엔진 관련 필드는 잘라냈습니다.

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

로더는 여기서 엔트리포인트 경로를 읽습니다. 해시된 에셋 매니페스트는 논리적인 에셋 키를 해시된 파일에 연결합니다. 그래서 Dart 코드는 바꿀 필요가 없습니다. `Image.asset('assets/images/logo.png')`와 `rootBundle.loadString('assets/greeting.txt')`는 원래 키를 그대로 씁니다. 테스트한 앱은 다음과 같습니다.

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

해시된 빌드를 headless Chrome에서 열고 모든 응답을 기록했습니다. 앱은 이미지와 텍스트를 정상적으로 그렸습니다. 브라우저는 `/assets/assets/greeting.6a13a3f3.txt`와 `/assets/assets/images/logo.3dce9907.png`를 요청해 각각 200을 받았고, 해시가 없는 에셋 이름으로 나간 요청은 하나도 없었습니다.

### 배포마다 무엇이 바뀌나

다음으로 `assets/greeting.txt`의 한 줄을 바꾸고 다시 빌드한 뒤, 두 빌드의 `precache_manifest.json`을 비교했습니다.

```text
removed ['assets/AssetManifest.8a0b5992.bin', 'assets/AssetManifest.bin.7ed2866b.json', 'assets/assets/greeting.586622c2.txt']
added   ['assets/AssetManifest.6980ef52.bin', 'assets/AssetManifest.bin.ac99f8f0.json', 'assets/assets/greeting.6a13a3f3.txt']
same URL, new hash: ['flutter_bootstrap.js']
```

이름이 바뀐 파일은 수정한 에셋과, 그 에셋을 가리키는 에셋 매니페스트 두 개뿐이었습니다. `main.dart.5e640ee2.js`와 `index.html`은 바이트 단위로 똑같았습니다. `flutter_bootstrap.js`에서도 매니페스트 파일 이름 두 개만 바뀌었습니다. 다시 방문한 사용자는 해시 없는 파일들을 재확인하고, 새 `flutter_bootstrap.js`를 받고, 앱이 실제로 요청하는 바뀐 파일만 가져옵니다. 1.9MB짜리 컴파일된 앱은 브라우저 캐시에 그대로 남습니다. 이건 제 작은 앱에서 확인한 결과입니다. 당연히 Dart 코드를 바꾸면 엔트리포인트 해시도 새로 나옵니다.

### `precache_manifest.json`

이 플래그는 배포할 모든 파일의 목록도 URL 순으로 정렬해 씁니다.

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

(실제 파일에는 항목이 22개 있고, 여기에는 두 개만 옮겼습니다.) `urlHashed`는 해시가 파일 이름에 들어 있는지를 알려 줍니다. `index.html`, `favicon.png`, `icons/`처럼 해시가 붙지 않은 파일도 `hash` 값은 있어서, 도구가 내용이 바뀌었는지 알 수 있습니다. 문서에 따르면 이 파일은 커스텀 서비스 워커와 Workbox 파이프라인용입니다. 거기서는 `revision: entry.urlHashed ? null : entry.hash`를 넘겨서, URL에 이미 해시가 있는 파일에 쿼리 파라미터로 캐시 무효화를 한 번 더 걸지 않게 합니다. 이 파일은 deprecated된 `flutter_service_worker.js` 토큰을 대체합니다. 제 3.50.3 빌드에서 생성된 `flutter_service_worker.js`는 자기 자신을 등록 해제하고 클라이언트를 새로고침하는 스텁일 뿐이었습니다.

## 서빙: 두 가지 캐시 정책

빌드가 끝나면 이런 안내가 나옵니다.

```text
Serving tip: Configure your web host to serve "index.html" and "flutter_bootstrap.js"
with "Cache-Control: no-cache" (or revalidation) so browser clients immediately pick up new deployments.
Hashed entrypoint files (*.<hash>.*) can be served with long-term immutable caching (e.g. "Cache-Control: max-age=31536000, immutable").
```

그러니 정책이 두 개 필요합니다. 이름에 해시가 있는 파일에는 `public, max-age=31536000, immutable`을, 나머지에는 `no-cache` 또는 `max-age=0, must-revalidate`를 줍니다. 문서에 두 그룹이 정리되어 있습니다. 해시가 없는 그룹에는 `manifest.json`, `version.json`, `favicon.png`, `icons/**`, 그 밖에 `web/`에서 복사된 파일, `precache_manifest.json`, `canvaskit/**`가 들어갑니다.

`precache_manifest.json`이 이미 각 파일이 어느 그룹인지 알려 주므로, 서버가 파일 이름 패턴으로 추측할 필요가 없습니다. 아래는 로컬에서 이걸 테스트할 때 쓴 작은 `dart:io` 서버입니다.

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

프로덕션 서버가 아니라 테스트용 도구입니다. `dart analyze`는 이슈를 하나도 보고하지 않았습니다. 다음은 이 서버가 `--wasm` 빌드에 대해 내준 헤더입니다(`curl -D -` 출력을 줄인 것).

```text
-- /                                       200  cache-control: no-cache
-- /flutter_bootstrap.js                   200  cache-control: no-cache
-- /main.dart.5e640ee2.js                  200  cache-control: public, max-age=31536000, immutable
-- /main.dart.23d4cd7a.wasm                200  cache-control: public, max-age=31536000, immutable
-- /assets/AssetManifest.bin.ac99f8f0.json 200  cache-control: public, max-age=31536000, immutable
-- /main.dart.js                           404  cache-control: no-cache
```

Chrome은 이 서버를 통해 Wasm 빌드를 실패한 요청 없이 불러왔습니다. 페이지가 cross-origin isolated 상태가 아니어서 Skwasm이 싱글 스레드로 돈다는 경고는 나왔습니다. 해싱과는 관계없는 경고이고, 이를 해결하는 COOP/COEP 헤더는 배포 문서에 나와 있습니다.

Firebase Hosting이라면 웹 FAQ에 완성된 `firebase.json`이 있습니다. `**`와 `404.html`에는 `max-age=0, must-revalidate`를, `assets/**`와 `main.dart.*.+(js|wasm|mjs)`에는 `public, max-age=31536000, immutable`을 겁니다. 직접 작성하기보다 그 파일을 가져다 쓰는 편이 낫습니다.

## 안전장치: 빌드가 거부하는 경우

이 플래그는 빌드 전에 프로젝트를 검사합니다. 시도해 본 실패 사례 세 가지가 모두 재현되었고, 각각 빌드가 명확한 메시지와 함께 멈췄습니다.

`index.html`이 아직 `main.dart.js`를 직접 불러오면, 컴파일이 시작되기도 전에 실패합니다.

```text
Cannot build with "--web-content-hash" because web/index.html contains direct references to "main.dart.js" or the deprecated "FlutterLoader.loadEntrypoint" API.
Modern Flutter Web applications use the templated "flutter_bootstrap.js" loader script which automatically resolves content-hashed entrypoints. Please update web/index.html or run "flutter create . --platforms web" to migrate.
```

커스텀 `web/flutter_bootstrap.js`에 빌드 설정 토큰이 없어도 실패합니다.

```text
Cannot build with "--web-content-hash" because web/flutter_bootstrap.js does not contain the "{{flutter_build_config}}" placeholder required to inject content-hashed entrypoint and manifest filenames.
```

deferred import(`import 'extra.dart' deferred as extra;`와 `loadLibrary()` 호출)가 있으면 컴파일 중에 실패합니다.

```text
Target dart2js failed: Error: "--web-content-hash" does not yet support deferred imports: deferred part files keep unhashed names and can be served stale from the browser cache alongside a new entrypoint. Remove the deferred imports or build without "--web-content-hash".
```

앞의 두 검사는 금방 끝납니다. deferred import 에러는 컴파일 단계가 끝난 뒤, 제 머신에서는 빌드 시작 후 2분쯤 지나서야 나왔습니다.

## 트레이드오프와 한계

- **deferred loading은 안 됩니다.** `deferred as`로 번들을 나누는 앱은 아직 이 플래그를 쓸 수 없습니다. 문서에 따르면 `--enable-wasm-deferred-loading`과도 함께 쓸 수 없습니다.
- **고정된 에셋 URL은 깨집니다.** `build/web/assets/` 아래 파일은 디스크에서 실제로 이름이 바뀝니다. `index.html`의 `<link>`, CSS, JavaScript `fetch`처럼 `assets/...`를 문자 그대로 요청하는 코드는 404를 받습니다. 해시된 빌드에는 `/main.dart.js`도 `/assets/assets/greeting.txt`도 더 이상 없습니다. 에셋은 `rootBundle`이나 에셋 API로 불러오세요.
- **롤아웃 중에 열려 있는 탭.** 릴리스 N을 배포한 뒤에도, 아직 N-1을 실행 중인 탭이 N-1 해시가 붙은 에셋을 뒤늦게 요청할 수 있습니다. 문서는 오버레이 배포를 권합니다. 직전 릴리스의 해시된 `main.dart.*`와 `assets/**` 파일을 적어도 새 파일 옆에 남겨 두고(또는 24~72시간 유예 후 정리), `index.html`과 `flutter_bootstrap.js`는 마지막에 올리라는 것입니다. 버킷을 지우고 통째로 다시 올리는 방식으로 배포하면 이게 깨집니다.
- **SPA rewrite가 404를 가릴 수 있습니다.** 모든 요청을 `index.html`로 보내는 rewrite가 있으면, 없는 해시 파일 요청이 `200 text/html`이 됩니다. 그러면 엔진은 JavaScript나 에셋을 기대한 자리에서 HTML을 받습니다. FAQ의 `firebase.json`처럼 `/assets/**`, `/canvaskit/**`, `/icons/**`, `/main.dart.*`는 rewrite에서 빼세요.
- **CanvasKit은 해싱되지 않습니다.** 기본적으로 엔진의 CanvasKit/Skwasm 파일은 엔진 리비전이 들어간 URL로 `www.gstatic.com`에서 받아 오므로(제 경우 `/flutter-canvaskit/9512202666…/`) 이미 안전합니다. `--no-web-resources-cdn`을 쓰면 로컬의 `canvaskit/**` 사본은 Flutter를 업그레이드해도 이름이 그대로입니다. 이 파일들을 immutable로 서빙하지 마세요.
- **캐시 규칙은 여전히 두 개가 필요합니다.** 이 플래그는 파일 이름만 바꿉니다. `index.html`이나 `flutter_bootstrap.js`가 1시간 동안 캐시되면, 사용자는 그 1시간 동안 여전히 옛 앱을 봅니다.

## 정리

1. Flutter 3.50 이상에서 `flutter build web --web-content-hash`를 쓰면(`--wasm` 여부와 관계없이) 컴파일된 엔트리포인트와 `assets/` 아래 모든 파일 이름에 8자리 SHA-256 해시가 붙습니다. Dart 코드는 같은 에셋 키를 계속 쓰면 됩니다.
2. 해시된 파일은 `public, max-age=31536000, immutable`로, `index.html`, `flutter_bootstrap.js`를 비롯한 해시 없는 파일은 재확인하도록 서빙하세요. 어느 쪽인지는 `precache_manifest.json`의 `urlHashed`가 알려 줍니다.
3. 제 테스트에서는 에셋 하나를 조금 바꿨을 때 그 에셋과 에셋 매니페스트만 이름이 바뀌었습니다. 컴파일된 앱은 캐시에 남았습니다.
4. 켜기 전에 deferred import, 하드코딩된 `assets/` URL, 옛 `index.html` 로더, 404를 삼키는 SPA rewrite가 있는지 확인하세요. 롤아웃은 직전 릴리스의 해시 파일을 남겨 두는 방식으로 계획하세요.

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
