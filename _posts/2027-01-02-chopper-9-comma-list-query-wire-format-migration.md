---
title: "Chopper 9 in Flutter: comma-separated query lists change on the wire, and how to migrate safely"
tags: [flutter, chopper, networking, migration]
---

Chopper 9.0.0 came out on December 29, 2026, together with `chopper_generator` 9.0.0. Most of the release is cleanup: the title-case annotations (`@Get`, `@Post`, …) and the `useBrackets` flag are gone. The analyzer finds those for you. The change it cannot find is in the bytes your app sends. If you use `ListFormat.comma`, the query string changes from `tag=dart%2Chttp` to `tag=dart,http`, and no Dart code has to change for that to happen. You bump the version, regenerate, and the next request looks different to your server, your CDN cache and any request signing you do.

This post shows what changed, runs both versions side by side, explains why three common ways of parsing the query give three different answers, and ends with a checklist for the upgrade.

## Background: Chopper and `ListFormat`

[Chopper](https://pub.dev/packages/chopper) is a Retrofit-style HTTP client generator for Dart and Flutter. It is a Flutter Favorite package. You write an abstract service class with annotations, `build_runner` generates the implementation, and Chopper sends the requests through `package:http`.

When a `@Query` parameter is a `List`, Chopper has to decide how to write it into the URL. The `listFormat` option on the method annotation picks one of four formats (from the 9.0.0 doc comment on `Method.listFormat`):

- `ListFormat.repeat` (the default): `foo=123&foo=456`
- `ListFormat.brackets`: `foo[]=123&foo[]=456`
- `ListFormat.indices`: `foo[0]=123&foo[1]=456`
- `ListFormat.comma`: `foo=123,456`

Chopper does not build the query string itself. Its `mapToQuery` function calls `encode` from [`qs_dart`](https://pub.dev/packages/qs_dart), a Dart port of the Node.js `qs` library. That is where the change comes from. Chopper 9.0.0 requires `qs_dart: ^3.0.0`, and `qs_dart` 3.0.0 (published December 27, 2026) changed how `ListFormat.comma` is encoded to match Node `qs` 6.17.2.

## What changed in 9.0.0

The [chopper changelog](https://pub.dev/packages/chopper/changelog) lists three breaking changes:

1. `ListFormat.comma` now sends `tag=dart,http` instead of `tag=dart%2Chttp`. A comma inside an item stays encoded as `%2C`. The default format (`repeat`) does not change.
2. `useBrackets: true` is removed. Use `listFormat: ListFormat.brackets`.
3. `@Get`, `@Post`, `@Put`, `@Delete`, `@Patch`, `@Head` and `@Options` are removed. Use `@GET`, `@POST` and so on. The lowercase shorthands such as `@get` still work.

The `qs_dart` 3.0.0 changelog describes the new encoding precisely: "each item is encoded on its own and the separator is a literal `,`". In 2.x the library joined the items first and then percent-encoded the joined string, so the separator and any comma inside an item both became `%2C`.

## Running both versions

I made two small Dart projects, one locked to `chopper` 8.7.2 / `qs_dart` 2.0.2 and one to `chopper` 9.0.0 / `qs_dart` 3.0.0 (Dart 3.14.5, Linux x64, `http` 1.7.0, `build_runner` 2.17.2). The 9.0.0 pubspec:

```yaml
name: chopper9_demo
publish_to: none
environment:
  sdk: ^3.9.0
dependencies:
  chopper: 9.0.0
  http: ^1.6.0
  qs_dart: ^3.0.0
dev_dependencies:
  test: ^1.34.0
  build_runner: ^2.10.4
  chopper_generator: 9.0.0
```

The service below is the 9.0.0 version. The 8.7.2 project has the same file without `byTagsJoined` (used later in a test). It only uses the uppercase `@GET`, which already exists in 8.7.2:

```dart
import 'package:chopper/chopper.dart';

part 'search_service.chopper.dart';

@ChopperApi(baseUrl: '/v1')
abstract class SearchService extends ChopperService {
  static SearchService create([ChopperClient? client]) =>
      _$SearchService(client);

  @GET(path: '/search', listFormat: ListFormat.comma)
  Future<Response<String>> byTagsComma(@Query('tag') List<String> tags);

  @GET(path: '/search', listFormat: ListFormat.brackets)
  Future<Response<String>> byTagsBrackets(@Query('tag') List<String> tags);

  @GET(path: '/search')
  Future<Response<String>> byTagsDefault(@Query('tag') List<String> tags);

  /// Sends one pre-joined string, so the commas are percent-encoded
  /// (the Chopper 8 wire format for comma lists).
  @GET(path: '/search')
  Future<Response<String>> byTagsJoined(@Query('tag') String joinedTags);
}
```

A small program sends each request through a `MockClient` from `package:http/testing.dart` that returns the URL it received, so we see exactly what would go over the network:

```dart
import 'package:chopper/chopper.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:chopper9_demo/search_service.dart';

Future<void> main() async {
  // MockClient stands in for the network and echoes the URL it received.
  final mock = MockClient(
    (http.Request r) async => http.Response(r.url.toString(), 200),
  );
  final client = ChopperClient(
    baseUrl: Uri.parse('https://api.example.com'),
    client: mock,
    services: [SearchService.create()],
  );
  final api = client.getService<SearchService>();

  for (final tags in [
    ['dart', 'http'],
    ['a,b', 'c'],
    ['a', 'b', 'c'],
  ]) {
    final comma = await api.byTagsComma(tags);
    print('comma    ${show(tags)} -> ${comma.body}');
  }
  print('brackets [dart, http] -> ${(await api.byTagsBrackets(['dart', 'http'])).body}');
  print('default  [dart, http] -> ${(await api.byTagsDefault(['dart', 'http'])).body}');
  client.dispose();
}

String show(List<String> l) => '[${l.map((s) => "'$s'").join(', ')}]';
```

Output (the `brackets` and `default` lines were identical on 8.7.2, so only the comma lines are shown for it):

```text
# chopper 8.7.2 (qs_dart 2.0.2)
comma    ['dart', 'http'] -> https://api.example.com/v1/search?tag=dart%2Chttp
comma    ['a,b', 'c'] -> https://api.example.com/v1/search?tag=a%2Cb%2Cc
comma    ['a', 'b', 'c'] -> https://api.example.com/v1/search?tag=a%2Cb%2Cc
# chopper 9.0.0 (qs_dart 3.0.0)
comma    ['dart', 'http'] -> https://api.example.com/v1/search?tag=dart,http
comma    ['a,b', 'c'] -> https://api.example.com/v1/search?tag=a%2Cb,c
comma    ['a', 'b', 'c'] -> https://api.example.com/v1/search?tag=a,b,c
brackets [dart, http] -> https://api.example.com/v1/search?tag%5B%5D=dart&tag%5B%5D=http
default  [dart, http] -> https://api.example.com/v1/search?tag=dart&tag=http
```

Three things stand out.

First, the generated code did not change between versions for these methods (I diffed the two `.chopper.dart` files). Both generators emit `listFormat: ListFormat.comma` into the request. The difference is entirely in the runtime encoder, so "I regenerated and nothing changed in the `.chopper.dart` diff" does not mean nothing changed on the wire.

Second, in 8.7.2 the lists `['a,b', 'c']` and `['a', 'b', 'c']` produce the same URL, `tag=a%2Cb%2Cc`. The information about which comma was a separator was lost on the client, and no server could recover it. In 9.0.0 they are different URLs: `tag=a%2Cb,c` and `tag=a,b,c`.

Third, `brackets` and `repeat` are unchanged, so if you never used `ListFormat.comma` the wire format of your app does not change.

Dart's `Uri` keeps the literal comma as it is. A comma is in the `sub-delims` set of [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-2.2), and it is allowed unencoded in a query.

## Why the server might see something different

Is `tag=dart%2Chttp` the same as `tag=dart,http`? RFC 3986 section 6.2.2.2 says no: "URIs that differ in the replacement of a reserved character with its corresponding percent-encoded octet are not equivalent." In practice it depends on how the server parses the value. Here are three common strategies, written in Dart so they can be run:

```dart
import 'package:qs_dart/qs_dart.dart' as qs;

/// Strategy A: decode the whole value first, then split on ','.
List<String> decodeThenSplit(String query) =>
    Uri.splitQueryString(query)['tag']!.split(',');

/// Strategy B: split the raw value on ',', then percent-decode each item.
List<String> splitThenDecode(String query) {
  final raw = query
      .split('&')
      .firstWhere((p) => p.startsWith('tag='))
      .substring('tag='.length);
  return raw.split(',').map(Uri.decodeQueryComponent).toList();
}

/// Strategy C: qs_dart (a port of Node's qs) with comma parsing on.
Object? qsComma(String query) =>
    qs.QS.decode(query, const qs.DecodeOptions(comma: true))['tag'];

void main() {
  // What Chopper 8.7.2 and 9.0.0 send for ['dart', 'http'] and ['a,b', 'c'].
  const wires = [
    'tag=dart%2Chttp', // 8.7.2
    'tag=dart,http', // 9.0.0
    'tag=a%2Cb%2Cc', // 8.7.2
    'tag=a%2Cb,c', // 9.0.0
  ];
  for (final q in wires) {
    print(q);
    print('  A decode->split: ${show(decodeThenSplit(q))}');
    print('  B split->decode: ${show(splitThenDecode(q))}');
    print('  C qs comma:true: ${show(qsComma(q))}');
  }
}

String show(Object? v) => v is List
    ? '[${v.map((e) => "'$e'").join(', ')}]'
    : "'$v' (${v.runtimeType})";
```

Output for the four strings the two Chopper versions send:

```text
tag=dart%2Chttp
  A decode->split: ['dart', 'http']
  B split->decode: ['dart,http']
  C qs comma:true: 'dart,http' (String)
tag=dart,http
  A decode->split: ['dart', 'http']
  B split->decode: ['dart', 'http']
  C qs comma:true: ['dart', 'http']
tag=a%2Cb%2Cc
  A decode->split: ['a', 'b', 'c']
  B split->decode: ['a,b,c']
  C qs comma:true: 'a,b,c' (String)
tag=a%2Cb,c
  A decode->split: ['a', 'b', 'c']
  B split->decode: ['a,b', 'c']
  C qs comma:true: ['a,b', 'c']
```

Read it column by column:

- **Strategy A (decode, then split)** is what you get from `Uri.splitQueryString` followed by `split(',')`. Many hand-written handlers do this. It returns the same list for 8.7.2 and 9.0.0, so for this kind of server the upgrade changes nothing. It also cannot tell `'a,b'` apart from `'a'` and `'b'`, in either version.
- **Strategy B (split, then decode)** respects the difference between a literal comma and `%2C`. With 8.7.2 it received one item, `'dart,http'`, because every comma arrived encoded. With 9.0.0 it receives two items. This is the approach Chopper's own documentation recommends if the server must keep commas inside items: "split the raw value on commas before percent-decoding each item."
- **Strategy C (`qs` with `comma: true`)** behaves like B, and returns a plain `String` when there is no literal comma. The `qs_dart` migration guide says this directly: with 2.x output, `a=b%2Cc` "is the string `'b,c'`" while `a=b,c` is a list. If your backend is a Node service using `qs` with `comma: true`, or any parser of this kind, Chopper 8 comma lists were arriving as a single string, and after the upgrade the same field arrives as an array. A handler that did `value.split(',')` on a string may now get a list, and a handler that checked for a list may suddenly start working.

So the upgrade is harmless for strategy A, a fix for B and C, and a type change for anything that worked around the old behaviour. You need to know which strategy your backend uses. The test output above is the quickest way to check: send both strings to a staging server and compare.

## Other places the raw URL matters

Even when the server parses both forms the same way, the raw string is different, and some systems compare raw strings:

- **Request signing.** If an interceptor computes an HMAC or hash over the URL or query, the signature will change. That is fine if the server recomputes it from the same raw string, but it breaks if the server canonicalises the query differently from the client.
- **Caches.** CDN and HTTP cache keys are usually the raw URL. After the upgrade, cached entries under the `%2C` key are not hit by the new requests. This costs a cold cache once; it does not return wrong data.
- **Tests and mocks.** Tests that compare `request.url.toString()` to a fixed string, or mock servers that match exact URLs, will fail after the upgrade. This is the good kind of failure: it tells you where the wire format is pinned.

## Pinning the wire format in a test

Because the change is invisible in Dart code, a small test that asserts the query string is the cheapest protection. This one passes on 9.0.0:

```dart
import 'package:chopper/chopper.dart';
import 'package:chopper9_demo/search_service.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:test/test.dart';

void main() {
  late List<Uri> sent;
  late ChopperClient client;
  late SearchService api;

  setUp(() {
    sent = [];
    client = ChopperClient(
      baseUrl: Uri.parse('https://api.example.com'),
      client: MockClient((r) async {
        sent.add(r.url);
        return http.Response('ok', 200);
      }),
      services: [SearchService.create()],
    );
    api = client.getService<SearchService>();
  });

  tearDown(() => client.dispose());

  test('comma list: separators are literal, item commas stay encoded', () async {
    await api.byTagsComma(['a,b', 'c']);
    expect(sent.single.query, 'tag=a%2Cb,c');
  });

  test('pre-joined string reproduces the Chopper 8 wire format', () async {
    await api.byTagsJoined(['dart', 'http'].join(','));
    expect(sent.single.query, 'tag=dart%2Chttp');
  });
}
```

```text
+2: All tests passed!
```

The second test shows the escape hatch. The `qs_dart` changelog says "There is no switch for the old output." If a backend really needs `tag=dart%2Chttp`, join the list yourself and send a single `String` with the default format. The default `repeat` format encodes values with `encodeValuesOnly`, so the commas inside the string become `%2C`, which is byte for byte what 8.7.2 sent for a comma list. Use this only as a temporary bridge: it brings back the ambiguity for items that contain commas.

## The compile-time part of the migration

The rest of the migration is mechanical and the compiler catches it. On 8.7.2 the old annotation only gives an info-level `deprecated_member_use` hint. On 9.0.0, `dart analyze` reports these two errors (the second one appears after fixing the first):

```text
error - legacy_service.dart:4:4 - The name 'Get' isn't a class. Try correcting the name to match an existing class. - creation_with_non_type
error - legacy_service2.dart:4:25 - The named parameter 'useBrackets' isn't defined. Try correcting the name to an existing named parameter's name, or defining a named parameter with the name 'useBrackets'. - undefined_named_parameter
```

The fix:

```dart
// Chopper 8 style, no longer compiles on 9.0.0
@Get(path: '/search', useBrackets: true)
Future<Response<String>> byTags(@Query('tag') List<String> tags);

// Chopper 9
@GET(path: '/search', listFormat: ListFormat.brackets)
Future<Response<String>> byTags(@Query('tag') List<String> tags);
```

The [upgrade guide](https://raw.githubusercontent.com/lejard-h/chopper/master/getting-started.md) lists the steps in order:

1. Upgrade `chopper` and `chopper_generator` to `^9.0.0` (and `chopper_built_value` to `^3.5.0` if you use it).
2. Replace the title-case annotations with uppercase ones.
3. Replace `useBrackets: true` with `listFormat: ListFormat.brackets` in annotations, `Request` and `copyWith`. If both options were set, keep the existing `listFormat`.
4. Run `dart pub get` and `dart run build_runner build`.
5. Check comma-separated query parameters if your server, URL signatures or tests depend on the exact query string.

Step 5 is the one this post is about, and it is the only step the tools do not do for you. `useBrackets` also existed on the `Request` constructor and `copyWith` in 8.x, so search interceptors as well as service classes.

## Trade-offs and limits

- **The new format is more correct but less compatible.** It follows RFC 3986's distinction between delimiters and data, and it is what Node `qs` does. But a backend that splits on `%2C` in the raw string (unusual, but possible if it was written against Chopper 8 output) will break.
- **`qs_dart` 3.0.0 changed more than commas.** Its changelog also lists decode-side changes (`allowDots` splitting, merging of repeated keys, numeric entities) and a change to what a custom `encoder` receives with `ListFormat.comma`. Chopper only calls `encode`, with fixed options, so the decode changes do not affect Chopper requests. They do matter if your app also uses `qs_dart` directly, for example to parse deep links.
- **What I did not test.** I ran everything with the Dart VM and `MockClient` on Linux. I did not send the requests to real Node, Spring or ASP.NET servers, so the strategy A/B/C table describes parsing strategies, not specific frameworks. I did not test Flutter web or a custom `encoder` callback.

## Takeaways

- Upgrading to Chopper 9.0.0 changes the bytes of every `ListFormat.comma` query: literal commas as separators, `%2C` only inside items. The generated code does not show it.
- Servers that decode and then split see no difference. Servers that split first (including `qs` with `comma: true`) now receive a list where they used to receive a single string.
- Pin the query string in a test with `MockClient` before and after the upgrade, and check signatures and caches that key on the raw URL.
- If you must keep the old wire format for a while, send a pre-joined `String` with the default format.
- The `@Get` → `@GET` and `useBrackets` → `listFormat` changes are compile errors, so the analyzer will walk you through them.

## References

- https://pub.dev/packages/chopper/changelog — 9.0.0 breaking changes (comma encoding, `useBrackets`, annotations), qs_dart 3.0.0 dependency.
- https://pub.dev/packages/chopper_generator/changelog — generator 9.0.0: only `listFormat` is generated; runtime sends literal commas.
- https://raw.githubusercontent.com/lejard-h/chopper/master/getting-started.md — "Upgrading from Chopper 8" steps.
- https://raw.githubusercontent.com/lejard-h/chopper/master/requests.md — "Comma-separated lists in Chopper 9": before/after table and the split-before-decode advice.
- https://pub.dev/packages/qs_dart/changelog — 3.0.0 comma encoding change, migration guide, "no switch for the old output", other decode changes.
- https://pub.dev/packages/chopper — package overview.
- https://www.rfc-editor.org/rfc/rfc3986#section-2.2 — reserved characters, `sub-delims`, and (section 6.2.2.2) non-equivalence of encoded reserved characters.
- https://api.dart.dev/dart-core/Uri/splitQueryString.html — `Uri.splitQueryString` used in strategy A.
- https://pub.dev/documentation/http/latest/testing/MockClient-class.html — `MockClient` used to capture requests.
