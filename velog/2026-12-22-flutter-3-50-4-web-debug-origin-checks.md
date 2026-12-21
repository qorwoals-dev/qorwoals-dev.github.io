---
title: "Flutter 3.50.4가 막은 웹 디버깅 소켓의 cross-site 접근, 그리고 기본 호스트 설정에 남은 빈틈"
tags: [flutter, flutter-web, security, tooling]
english_post: /blog/flutter-3-50-4-web-debug-origin-checks/
---

Flutter 3.50.4가 2026년 12월 21일(UTC) stable 채널에 올라왔습니다. 핫픽스 노트는 대부분 내가 쓰지 않는 GPU나 플랫폼 이야기라 그냥 넘기기 쉽습니다. 그런데 이번 릴리스에는 웹 앱을 `flutter run`으로 띄워 본 사람이라면 모두 해당되는 항목이 하나 있습니다.

> When running local web or VM service debugging tools on any platform, `dwds`, `dds`, `devtools_shared`, and `sse` do not enforce `Host`, `Origin`, and `Sec-Fetch-Site` header validation.

이 한 줄만 봐서는 실제로 무엇이 열려 있었는지, 3.50.4가 무엇을 막았는지, 내 개발 환경이 깨지지는 않을지 알 수 없습니다. 그래서 3.50.3과 3.50.4의 웹 디버그 서버를 각각 띄워 놓고, 악성 웹 페이지, DNS rebinding 공격, 리버스 프록시가 보낼 법한 요청을 직접 보내 봤습니다. 결론부터 말하면, 3.50.3에서는 아무 웹사이트의 페이지나 실행 중인 `flutter run` 웹 세션의 디버그 WebSocket을 열 수 있었습니다. 3.50.4에서는 막힙니다. 다만 `--web-hostname`을 기본값으로 두면 `Host` 검사가 건너뛰어져서 DNS rebinding 형태의 요청은 여전히 통과합니다. 이건 플래그 하나로 해결됩니다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Flutter | 3.50.3, 3.50.4 stable, 릴리스 태그로 clone |
| Dart | 3.14.3 / 3.14.4 (번들), DevTools는 둘 다 2.61.0 |
| dwds | 27.2.1 (3.50.3) / 28.0.0 (3.50.4), 서빙된 bootstrap 스크립트에서 확인 |
| 브라우저 | Chrome for Testing 159.0.8154.112, headless |
| 머신 | Linux x64, 빈 앱으로 `flutter run -d web-server --web-port=8080` |

아래 출력은 모두 이 실행에서 그대로 복사한 것입니다. 실제 폰, `chrome` 디바이스, IDE는 사용하지 않았습니다.

## 배경: 디버그 모드로 웹 앱을 띄우면 무엇이 열리나

웹용 `flutter run`은 로컬 서버를 여러 개 띄웁니다.

- **개발 서버**는 앱을 서빙합니다. `dwds`(Dart Web Debug Service) 패키지 덕분에 페이지에 작은 클라이언트도 주입하는데, 이 클라이언트가 `$dwdsSseHandler` 경로로 도구 쪽에 소켓을 엽니다. 페이지와 `flutter run` 사이의 제어 채널로, 연결 요청, DevTools 실행 요청, hot reload와 hot restart 메시지가 이 채널로 오갑니다.
- **확장 백엔드**는 Dart Debug Chrome 확장 프로그램이 접속하는 `/$debug` 소켓입니다.
- **디버그 서비스 / DDS**는 DevTools가 접속하는 VM service 형태의 엔드포인트입니다. 경로에 비밀 토큰이 들어 있습니다.

브라우저는 어떤 페이지든 `ws://localhost:<port>`로 WebSocket을 열게 해 줍니다. same-origin 정책으로는 막히지 않습니다. 대신 브라우저는 핸드셰이크에 `Origin` 헤더를 붙여 보내고, 그 값을 검사하는 것은 서버의 몫입니다. **DNS rebinding** 공격에서는 공격자의 도메인이 처음에는 공격자 서버로, 그다음에는 `127.0.0.1`로 해석됩니다. 그러면 페이지의 origin과 요청의 `Host` 헤더는 둘 다 공격자 도메인을 가리키는데, 실제 패킷은 내 컴퓨터로 갑니다. GitHub 블로그의 관련 글은 rebinding된 요청에도 공격자의 도메인 이름이 그대로 남아 있으니 `Host` 헤더를 허용 목록과 대조하라고 권합니다.

## 3.50.4에서 바뀐 것

수정은 cherry-pick 커밋 하나, `fd76cf9d`("Roll `dwds`, `dds`, `devtools_shared`, and `sse`", #198901)입니다. flutter/flutter#198472를 가져온 커밋이고, 바뀐 파일은 `packages/flutter_tools/pubspec.yaml`과 `pubspec.lock`뿐입니다. 두 태그의 `packages/flutter_tools/lib`를 diff해 봤더니, 소스 변경은 같은 릴리스의 다른 항목인 stdin 멈춤 수정에 해당하는 pub 명령 파일들뿐이었습니다. 보안 수정은 전부 새 패키지 버전 안에 있습니다.

| 패키지 | 3.50.3 | 3.50.4 | pub.dev 배포일 |
|---|---|---|---|
| dwds | 27.2.1 | 28.0.0 | 2026-12-11 |
| dds | 5.4.0 | 6.0.0 | 2026-12-07 |
| devtools_shared | 13.1.0 | 15.0.0 | 2026-12-07 |
| sse | 4.2.0 | 5.0.0 | 2026-12-02 |

각 changelog를 요약하면 다음과 같습니다.

- **dwds 28.0.0**은 `DevHandler`에서 `Host`와 `Origin`을 검증하고, `ExtensionBackend` WebSocket 연결은 `chrome-extension://` origin만 받습니다. 추가로 허용할 origin을 지정하는 선택적 `originCheck` 콜백도 `DebugSettings`에 생겼습니다.
- **sse 5.0.0**은 SSE 연결이나 `POST` 메시지를 받기 전에 `Origin`과 `Sec-Fetch-Site`를 검사하고, 클라이언트 ID를 `Random.secure()`(192비트)로 만듭니다.
- **dds 6.0.0**은 HTTP, WebSocket, SSE 요청에서 `Host`와 `Origin`을 검증합니다. `dart development-service`나 DevTools 서버에 `--disable-service-origin-check`를 넘기면 끌 수 있습니다.
- **devtools_shared 15.0.0**은 `ServerApi.handle`에 `Host`/`Origin`/`Sec-Fetch-Site` 검증을 추가했습니다. 목적은 "cross-site and DNS rebinding requests"를 막는 것이라고 적혀 있습니다.

커밋 메시지에는 영향 범위도 적혀 있습니다. "This impacts local development and debugging workflows rather than shipping production apps." 릴리스 빌드로 배포하는 앱과는 관계가 없다는 뜻입니다.

## dwds 28은 어떻게 판단하나

dwds 28.0.0의 `lib/src/handlers/dev_handler.dart`에 있는 검사 코드를 패키지 소스에서 그대로 가져왔습니다. `DevHandler`는 요청을 소켓 핸들러에 넘기기 전에 이 검사를 먼저 실행합니다.

```dart
bool _isAllowedHost(String host) =>
    _allowsAnyHost ||
    host == _normalizedHostname ||
    _loopbackHosts.contains(host) ||
    InternetAddress.tryParse(host) != null;

bool _isAllowedOrigin(Request request, Uri hostUri) {
  final origin = request.headers['origin'];
  if (origin == null) return true;
  final originUri = Uri.tryParse(origin);
  final normalizedOrigin = origin.toLowerCase();
  if (originUri == null ||
      originUri.host.isEmpty ||
      (!originUri.isScheme('http') && !originUri.isScheme('https')) ||
      normalizedOrigin != originUri.origin) {
    return false;
  }
  // Ignore scheme so TLS-terminating proxies (https Origin, http request)
  // still match.
  return originUri.authority == hostUri.authority ||
      (_loopbackHosts.contains(originUri.host) &&
          _loopbackHosts.contains(hostUri.host)) ||
      (_originCheck?.call(normalizedOrigin) ?? false);
}
```

봐 둘 규칙은 세 가지입니다.

1. `Origin`이 **없는** 요청은 허용됩니다. 브라우저는 WebSocket 핸드셰이크에 항상 `Origin`을 붙이므로, 이 규칙으로 통과하는 건 브라우저가 아닌 클라이언트뿐입니다.
2. loopback origin은 포트와 상관없이 loopback 호스트에 접속할 수 있습니다.
3. 호스트 이름이 `any`(또는 `0.0.0.0`, `::`)이거나 URL encoder가 설정돼 있으면 `_allowsAnyHost`가 true가 되고, 이때 `Host` 검사는 아무것도 걸러 내지 않습니다.

3번이 중요한 이유는 `any`가 Flutter의 기본값이기 때문입니다. flutter_tools의 `WebDevServerConfig`는 `host` 기본값이 `webDevAnyHostDefault = 'any'`이고, 웹 에셋 서버는 이 값일 때 `InternetAddress.anyIPv4`에 바인딩합니다. 앱 주소는 여전히 `http://localhost:8080`으로 출력되고, 문서도 개발 서버가 "`localhost` 도메인에서" 서빙한다고 설명합니다. 하지만 실제 리스닝 소켓 테이블에는 두 버전 모두 `00000000:1F90`, 즉 0.0.0.0:8080이 찍혔습니다.

## 직접 측정하기

사용한 스크립트입니다. 헤더를 바꿔 가며 dev handler에 WebSocket 핸드셰이크를 보내고 상태 코드를 출력합니다. `101`은 연결이 수락된 것이고 `403`은 거부된 것입니다.

```bash
#!/usr/bin/env bash
# Usage: probe.sh <host:port>
# WebSocket handshake to the dwds dev handler with different Host/Origin
# headers. 101 = connection accepted, 403 = rejected.
target="$1"
try() {
  local label="$1"; shift
  local status
  status=$(curl -s --noproxy '*' -m 2 -o /dev/null -w '%{http_code}' \
    -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
    -H 'Sec-WebSocket-Version: 13' \
    -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
    "$@" "http://$target/\$dwdsSseHandler")
  printf '%-46s %s\n' "$label" "$status"
}
try '1 no Origin (non-browser client)'
try '2 same origin (localhost:8080)'   -H 'Origin: http://localhost:8080'
try '3 other loopback port'            -H 'Origin: http://127.0.0.1:3000'
try '4 cross-site page'                -H 'Origin: https://evil.example'
try '5 DNS rebinding'                  -H 'Host: evil.example:8080' \
                                       -H 'Origin: http://evil.example:8080'
try '6 proxy rewrites Host'            -H 'Host: localhost:8080' \
                                       -H 'Origin: https://dev.example.com'
try '7 proxy keeps Host'               -H 'Host: dev.example.com' \
                                       -H 'Origin: https://dev.example.com'
```

dev handler 경로는 브라우저가 앱을 한 번 불러온 뒤에야 생깁니다. 그래서 매번 `flutter run -d web-server --web-port=8080`을 띄우고 headless Chrome으로 앱을 먼저 연 다음 측정했습니다. 결과는 다음과 같습니다.

```text
                                   3.50.3    3.50.4    3.50.4 + --web-hostname localhost
1 no Origin (non-browser client)   101       101       101
2 same origin (localhost:8080)     101       101       101
3 other loopback port              101       101       101
4 cross-site page                  101       403       403
5 DNS rebinding                    101       101       403
6 proxy rewrites Host              101       403       403
7 proxy keeps Host                 101       101       403
```

3.50.4에서도 앱 자신의 페이지는 평소처럼 연결됐습니다(로그에 "Debug service listening on ..."이 찍힘). 일반적인 로컬 개발 흐름은 그대로 동작한다는 뜻입니다.

실제 브라우저도 curl과 똑같이 동작하는지 보려고, 아래 페이지를 별도의 로컬 서버에서 띄우고 headless Chrome으로 `http://evil.test:9999/`에서 열었습니다. `evil.test`는 `--host-resolver-rules`로 `127.0.0.1`에 매핑했습니다.

```html
<!DOCTYPE html>
<title>pending</title>
<script>
  // A page on another site tries to open the Flutter dev handler socket.
  const ws = new WebSocket('ws://localhost:8080/$dwdsSseHandler');
  ws.onopen = () => { document.title = 'OPEN (handshake accepted)'; ws.close(); };
  ws.onerror = () => { document.title = 'ERROR (handshake rejected)'; };
</script>
```

```text
Flutter 3.50.3: "http://evil.test:9999 -> OPEN (handshake accepted)"
Flutter 3.50.4: "http://evil.test:9999 -> ERROR (handshake rejected)"
```

같은 실행에서 나머지 두 엔드포인트도 확인했습니다.

- **확장 백엔드(`/$debug`)**: 3.50.3은 `Origin: https://evil.example`을 받아들였습니다. 3.50.4는 403을 돌려주고, `chrome-extension://...`이나 `Origin`이 없는 요청은 여전히 받습니다. 기본 호스트에서는 이 소켓도 `0.0.0.0`에서 리스닝합니다(bootstrap 스크립트에 `ws://0.0.0.0:<port>/$debug`로 나옴).
- **디버그 서비스 WebSocket(`/<token>/ws`)**: 외부 `Origin`이나 `Host`에 **두 버전 모두** 403을 돌려줬습니다. 각 SDK의 `dart devtools` 서버도 두 버전 모두 그런 헤더를 거부했습니다. 그러니 제가 테스트한 범위에서는, 3.50.4가 막은 빈틈은 웹 전용 dwds 소켓에 있었습니다.

연결된 소켓으로 실행 중인 세션에 실제로 무엇을 할 수 있는지는 테스트하지 않았고, 특정 익스플로잇이 가능하다고 주장하지도 않습니다. 요점은 더 단순합니다. 3.50.3에서는 다른 탭에 열어 둔 아무 페이지나, 내 앱만 쓰라고 만든 채널을 열 수 있었습니다.

## 기본 호스트의 빈틈과 해결 방법

눈여겨볼 것은 5번 행입니다. 3.50.4에서도 `Host`와 `Origin`이 모두 외부 도메인을 가리키는 요청, 즉 DNS rebinding 형태의 요청은 수락됩니다. 기본 호스트 이름 `any`가 `Host` 검사를 꺼 버리기 때문입니다. 호스트 이름을 명시하면 `Host` 검사가 켜지고 서버도 loopback에만 바인딩됩니다. 소켓 테이블에 0.0.0.0 대신 `0100007F:1F90`(127.0.0.1:8080)이 찍혔습니다. 저는 `-d web-server`로 실행했고, `chrome` 디바이스에서도 같은 플래그를 씁니다.

```bash
flutter run -d chrome --web-hostname localhost
```

같은 설정을 프로젝트 루트의 `web_dev_config.yaml`로도 할 수 있습니다. 이 파일은 Flutter 3.38부터 지원되고, 문서에 적힌 우선순위는 명령줄 플래그, 이 파일, 내장 기본값 순입니다.

```yaml
server:
  host: "localhost"
  port: 8080
```

YAML 방식도 3.50.4에서 확인했습니다. 소켓이 127.0.0.1에 바인딩됐고 4~7번 행은 모두 403이었습니다.

한 가지 짚어 둘 점은 공격자가 포트를 알아야 한다는 것입니다. 도움말에 따르면 `--web-port`를 주지 않으면 `flutter run`이 무작위 포트를 고릅니다. 제 테스트는 포트를 고정해 쓰는 프로젝트가 많아서 8080으로 고정했습니다. 무작위 포트는 공격을 어렵게 만들 뿐, 제대로 된 방어는 아닙니다.

## 깨질 수 있는 것

- **`Host`를 바꿔 쓰는 리버스 프록시**(6번 행). 브라우저는 공개 `Origin`을 보내는데 요청은 `localhost:8080`으로 전달하는 일부 클라우드 IDE, 터널, TLS 종단 구성이 여기에 해당합니다. 이제 dev handler에서 403을 받습니다. 공개 `Host`를 그대로 넘기는 프록시(7번 행)는 기본 호스트 `any`에서는 계속 동작하지만, `--web-hostname localhost`를 쓰면 막힙니다.
- **Flutter 수준의 dwds 허용 목록 없음.** dwds 28에는 `originCheck` 훅이 있지만, flutter_tools 3.50.4는 이 값 없이 `DebugSettings`를 만듭니다. `flutter run`에 verbose 전용 플래그 `--disable-service-origin-check`가 있긴 합니다. 3.50.3에도 있던 플래그이고, 도움말에는 "Not recommended"라고 적혀 있습니다. 이 플래그는 VM service 플래그로 엔진에 전달됩니다. 3.50.4에서 이 값을 dwds에 넘기는 코드는 찾지 못했으니 웹 dev handler에는 효과가 없을 것으로 봅니다. 직접 테스트하지는 않았습니다.
- **확장 백엔드에 접속하던 커스텀 브라우저 확장.** 이제 `chrome-extension://` origin만 받습니다.
- **다루지 않은 것**: `chrome` 디바이스(소스상 `WebDevServerConfig` 기본값은 같지만 실행은 `web-server`로만 함), daemon을 통한 IDE 실행(위 코드대로 URL tunneller가 있으면 `Host` 검사가 꺼짐), Windows와 macOS.

## 이번 수정의 한계

- 헤더 검사는 **브라우저**만 막습니다. 1번 행은 모든 구성에서 통과합니다. 기본 호스트 `any`에서는 서버가 모든 IPv4 인터페이스에서 리스닝하므로, 내 컴퓨터의 그 포트에 닿을 수 있는 브라우저 외 클라이언트도 같은 핸드셰이크를 할 수 있습니다. 바인딩 주소와 1번 행 결과에서 나온 추론이고, 다른 컴퓨터에서 직접 시험해 보지는 않았습니다.
- **loopback origin**은 모두 신뢰합니다(3번 행). 같은 컴퓨터에서 도는 다른 로컬 개발 서버는 아군으로 취급됩니다.
- 릴리스 빌드나 배포하는 앱에는 아무 영향이 없습니다.

## 정리

- Flutter로 웹 개발을 한다면 3.50.4로 올리세요. 3.50.3에서는 아무 웹사이트나 웹 디버그 WebSocket을 열 수 있었고, 측정 결과 이 문제는 막혔습니다.
- 네트워크에 개발 서버를 노출할 이유가 없다면 `--web-hostname localhost`(또는 `web_dev_config.yaml`의 `host: "localhost"`)를 추가하세요. DNS rebinding을 막는 `Host` 검사가 켜지고, 서버가 127.0.0.1에만 바인딩됩니다.
- 업그레이드 후 프록시 뒤에서 403이 난다면 프록시가 `Host`를 바꿔 쓰고 있을 가능성이 큽니다. 원래 `Host`를 그대로 전달하도록 바꾸세요. flutter_tools 3.50.4에는 dwds용 origin 허용 목록 설정이 없습니다.
- VM service와 DevTools 서버는 테스트한 두 버전 모두 이미 외부 origin을 거부했습니다. 이번 릴리스는 웹 전용 소켓에 대한 수정입니다.

## 참고 자료

- Flutter CHANGELOG, 3.50.4 섹션: https://github.com/flutter/flutter/blob/3.50.4/CHANGELOG.md
- cherry-pick 커밋 fd76cf9d (#198901), clone 후 `git show`로 확인: https://github.com/flutter/flutter/commit/fd76cf9d64d4d000775c2b805fce37e0f20810ae
- 원본 pull request (커밋에서 참조, 페이지는 열지 못함): https://github.com/flutter/flutter/pull/198472
- Flutter 릴리스 매니페스트 (릴리스 날짜): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- dwds 28.0.0 changelog 및 소스: https://pub.dev/packages/dwds/changelog
- sse 5.0.0 changelog: https://pub.dev/packages/sse/changelog
- dds 6.0.0 changelog: https://pub.dev/packages/dds/changelog
- devtools_shared 15.0.0 changelog: https://pub.dev/packages/devtools_shared/changelog
- Dart 3.14.4 changelog: https://github.com/dart-lang/sdk/blob/3.14.4/CHANGELOG.md
- Web dev config file: https://docs.flutter.dev/platform-integration/web/web-dev-config-file
- DNS rebinding 배경 설명 (GitHub Blog): https://github.blog/security/application-security/dns-rebinding-attacks-explained-the-lookup-is-coming-from-inside-the-house/
