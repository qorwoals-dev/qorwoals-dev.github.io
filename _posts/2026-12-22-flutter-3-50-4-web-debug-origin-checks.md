---
title: "Flutter 3.50.4 closes cross-site access to web debugging sockets, but the default host still skips one check"
tags: [flutter, flutter-web, security, tooling]
---

Flutter 3.50.4 reached the stable channel on December 21, 2026 (UTC). Most hotfix notes are about a GPU or a platform you may not use. One item in this release applies to everyone who runs `flutter run` for the web:

> When running local web or VM service debugging tools on any platform, `dwds`, `dds`, `devtools_shared`, and `sse` do not enforce `Host`, `Origin`, and `Sec-Fetch-Site` header validation.

That sentence doesn't tell you what was actually open, what 3.50.4 closes, or whether your setup will break. So I ran the web debug server from 3.50.3 and 3.50.4 next to each other and sent it the kinds of requests a malicious page, a DNS rebinding attack, and a reverse proxy would send. Short version: on 3.50.3, a page on any website could open the debug WebSocket of a running `flutter run` web session. On 3.50.4 it can't. But with the default `--web-hostname`, the `Host` check is skipped, and a DNS-rebinding-style request still gets through. One flag fixes that.

## Versions used

| Component | Version |
|---|---|
| Flutter | 3.50.3 and 3.50.4 stable, cloned at the release tags |
| Dart | 3.14.3 / 3.14.4 (bundled), DevTools 2.61.0 in both |
| dwds | 27.2.1 (3.50.3) / 28.0.0 (3.50.4), read from the served bootstrap script |
| Browser | Chrome for Testing 159.0.8154.112, headless |
| Machine | Linux x64; `flutter run -d web-server --web-port=8080` with an empty app |

All output below was copied from those runs. I didn't use a phone, the `chrome` device, or an IDE.

## Background: what listens when you run a web app in debug mode

`flutter run` for the web starts several local servers:

- **The dev server** serves your app. Thanks to the `dwds` package (Dart Web Debug Service), it also injects a small client into the page. That client opens a socket back to the tool at the path `$dwdsSseHandler`. It is the control channel between the page and `flutter run`: connect requests, DevTools launch requests, hot reload and hot restart traffic.
- **The extension backend** is a socket at `/$debug` for the Dart Debug Chrome extension.
- **The debug service / DDS** is the VM-service-style endpoint that DevTools connects to. It has a secret token in its path.

A browser lets any page open a WebSocket to `ws://localhost:<port>`. The same-origin policy doesn't stop it. What the browser does do is send an `Origin` header with the handshake, and it is up to the server to check it. In a **DNS rebinding** attack, the attacker's domain first resolves to their own server and then to `127.0.0.1`. The page's origin and the request's `Host` header then both name the attacker's domain, but the bytes go to your machine. GitHub's write-up on the topic recommends validating the `Host` header against an allow list, because a rebound request still carries the attacker's name.

## What 3.50.4 changed

The fix is one cherry-pick, commit `fd76cf9d` ("Roll `dwds`, `dds`, `devtools_shared`, and `sse`", #198901), which picks up flutter/flutter#198472. It only touches `packages/flutter_tools/pubspec.yaml` and `pubspec.lock`. I diffed `packages/flutter_tools/lib` between the two tags: the only source changes are in the pub-command files for the stdin hang fix, which is a separate item in the same release. The security fix is entirely in the new package versions:

| Package | 3.50.3 | 3.50.4 | Published on pub.dev |
|---|---|---|---|
| dwds | 27.2.1 | 28.0.0 | 2026-12-11 |
| dds | 5.4.0 | 6.0.0 | 2026-12-07 |
| devtools_shared | 13.1.0 | 15.0.0 | 2026-12-07 |
| sse | 4.2.0 | 5.0.0 | 2026-12-02 |

Their changelogs, in brief:

- **dwds 28.0.0** validates `Host` and `Origin` in `DevHandler` and limits `ExtensionBackend` WebSocket connections to `chrome-extension://` origins. It also adds an optional `originCheck` callback to `DebugSettings` for extra allowed origins.
- **sse 5.0.0** checks `Origin` and `Sec-Fetch-Site` before accepting SSE connections or `POST` messages, and generates client IDs with `Random.secure()` (192 bits).
- **dds 6.0.0** validates `Host` and `Origin` on HTTP, WebSocket and SSE requests. You can opt out by passing `--disable-service-origin-check` to `dart development-service` or the DevTools server.
- **devtools_shared 15.0.0** adds `Host`/`Origin`/`Sec-Fetch-Site` validation to `ServerApi.handle` "to prevent cross-site and DNS rebinding requests".

The commit message also says who it affects: "This impacts local development and debugging workflows rather than shipping production apps." Release builds of your app are not affected.

## How dwds 28 decides

This is the check in `lib/src/handlers/dev_handler.dart` of dwds 28.0.0, copied from the package source. `DevHandler` runs it before handing a request to the socket handler:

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

There are three rules to note:

1. A request **without** `Origin` is allowed. Browsers always send one on WebSocket handshakes, so this only lets non-browser clients through.
2. Any loopback origin may talk to a loopback host, whatever the port.
3. `_allowsAnyHost` is true when the hostname is `any` (or `0.0.0.0`, `::`), or when a URL encoder is set. In those cases the `Host` check does nothing.

Rule 3 matters because `any` is Flutter's default. In flutter_tools, `WebDevServerConfig` defaults `host` to `webDevAnyHostDefault = 'any'`, and the web asset server binds `InternetAddress.anyIPv4` for it. The app URL still prints as `http://localhost:8080`, and the docs describe the dev server as serving "in the `localhost` domain". But the listening socket table showed `00000000:1F90`, which is 0.0.0.0:8080, on both versions.

## Measuring it

This is the script I used. It performs a WebSocket handshake against the dev handler with different headers and prints the status: `101` means the connection was accepted, `403` means it was rejected.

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

The dev handler path only exists after a browser has loaded the app, so for each run I started `flutter run -d web-server --web-port=8080` and opened the app in headless Chrome first. Results:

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

The same app on 3.50.4 still connected normally from its own page ("Debug service listening on ..." appeared in the log), so the local workflow keeps working.

To make sure a real browser behaves like curl, I served this page from a second local server and opened it in headless Chrome as `http://evil.test:9999/`, with `evil.test` mapped to `127.0.0.1` by `--host-resolver-rules`:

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

I probed the other two endpoints in the same runs:

- **Extension backend (`/$debug`)**: on 3.50.3 it accepted `Origin: https://evil.example`. On 3.50.4 it returned 403, and still accepted `chrome-extension://...` and requests with no `Origin`. With the default host it also listens on `0.0.0.0` (`ws://0.0.0.0:<port>/$debug` in the bootstrap script).
- **Debug service WebSocket (`/<token>/ws`)**: it returned 403 for a foreign `Origin` or `Host` on **both** versions. The `dart devtools` server from each SDK also rejected those headers on both. So, for what I tested, the gap that 3.50.4 closes was in the web-specific dwds sockets.

I did not test what a connected socket could actually do to a running session, and I'm not claiming a specific exploit. The point is simpler: on 3.50.3, a page you had open in another tab could open a channel that is meant only for your own app.

## The default host gap, and the fix

Row 5 is the one to note. Even on 3.50.4, a request where `Host` and `Origin` both name a foreign domain (the shape of a DNS-rebinding request) is accepted, because the default hostname `any` turns off the `Host` check. Passing a concrete hostname turns it on and also binds the server to loopback only. The socket table showed `0100007F:1F90` (127.0.0.1:8080) instead of 0.0.0.0. I ran it with `-d web-server`; the flag is the same for the `chrome` device:

```bash
flutter run -d chrome --web-hostname localhost
```

The same setting works from `web_dev_config.yaml` in the project root, which Flutter has supported since 3.38. The documented precedence is command-line flags first, then this file, then built-in defaults:

```yaml
server:
  host: "localhost"
  port: 8080
```

I checked the YAML variant on 3.50.4: the socket was bound to 127.0.0.1 and rows 4 to 7 all returned 403.

A caveat: an attacker needs to know the port. The help text says `flutter run` picks a random port unless you pass `--web-port`. My tests used a fixed 8080 because many projects pin one. A random port makes the attack harder, but it isn't real protection.

## What might break

- **Reverse proxies that rewrite `Host`** (row 6). This includes some cloud IDEs, tunnels and TLS-terminating setups that forward to `localhost:8080` while the browser sends its public `Origin`. They now get 403 on the dev handler. A proxy that keeps the public `Host` (row 7) still works with the default `any` host, but not if you set `--web-hostname localhost`.
- **No flutter-level allow list for dwds.** dwds 28 has an `originCheck` hook, but flutter_tools 3.50.4 builds `DebugSettings` without one. `flutter run` does have a verbose-only `--disable-service-origin-check` flag. It exists in 3.50.3 too, and its help text calls it "Not recommended". It is forwarded to the engine as a VM service flag. I found no code in 3.50.4 that passes it to dwds, so I don't expect it to help with the web dev handler. I did not test this.
- **Custom browser extensions** that talked to the extension backend. Only `chrome-extension://` origins are accepted now.
- **What I didn't cover**: the `chrome` device (same `WebDevServerConfig` default in source, but I only ran `web-server`), IDE launches through the daemon (a URL tunneller also turns off the `Host` check, per the code above), Windows and macOS.

## Trade-offs and limits of the fix

- Header checks only stop **browsers**. Row 1 passes in every configuration. With the default `any` host, the server listens on all IPv4 interfaces, so a non-browser client that can reach your machine on that port gets the same handshake. That follows from the bind address and row 1; I didn't test it from a second machine.
- All **loopback origins** are trusted (row 3). Another local dev server running on your machine counts as friendly.
- Nothing here affects release builds or the app you ship.

## Takeaways

- Upgrade to 3.50.4 if you do web development with Flutter. On 3.50.3, any website could open the web debug WebSocket, and the measurements show that this is closed.
- Add `--web-hostname localhost` (or `host: "localhost"` in `web_dev_config.yaml`) unless you really need the dev server on your network. It turns on the `Host` check against DNS rebinding and binds to 127.0.0.1.
- If you get 403s behind a proxy after upgrading, the proxy is probably rewriting `Host`. Make it forward the original `Host`. flutter_tools 3.50.4 doesn't offer an origin allow list for dwds.
- The VM service and DevTools server already rejected foreign origins in both versions I tested. This release was about the web-specific sockets.

## References

- Flutter CHANGELOG, 3.50.4 section: https://github.com/flutter/flutter/blob/3.50.4/CHANGELOG.md
- Cherry-pick commit fd76cf9d (#198901), read with `git show` from a clone: https://github.com/flutter/flutter/commit/fd76cf9d64d4d000775c2b805fce37e0f20810ae
- Upstream pull request (referenced by the commit; page not opened): https://github.com/flutter/flutter/pull/198472
- Flutter release manifest (release dates): https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json
- dwds 28.0.0 changelog and source: https://pub.dev/packages/dwds/changelog
- sse 5.0.0 changelog: https://pub.dev/packages/sse/changelog
- dds 6.0.0 changelog: https://pub.dev/packages/dds/changelog
- devtools_shared 15.0.0 changelog: https://pub.dev/packages/devtools_shared/changelog
- Dart 3.14.4 changelog: https://github.com/dart-lang/sdk/blob/3.14.4/CHANGELOG.md
- Web dev config file: https://docs.flutter.dev/platform-integration/web/web-dev-config-file
- DNS rebinding background (GitHub Blog): https://github.blog/security/application-security/dns-rebinding-attacks-explained-the-lookup-is-coming-from-inside-the-house/
