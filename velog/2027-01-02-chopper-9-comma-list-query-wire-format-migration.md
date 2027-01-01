---
title: "Flutter에서 Chopper 9로 올리기: 쉼표로 구분한 쿼리 리스트가 실제 요청에서 달라지는 점과 안전한 마이그레이션"
tags: [flutter, chopper, networking, migration]
english_post: /blog/chopper-9-comma-list-query-wire-format-migration/
---

Chopper 9.0.0이 2026년 12월 29일에 `chopper_generator` 9.0.0과 함께 나왔습니다. 릴리스 대부분은 정리 작업입니다. 첫 글자만 대문자인 어노테이션(`@Get`, `@Post`, …)과 `useBrackets` 플래그가 사라졌습니다. 이런 것은 analyzer가 알아서 찾아 줍니다. analyzer가 찾지 못하는 변화는 앱이 실제로 보내는 바이트에 있습니다. `ListFormat.comma`를 쓰고 있다면 쿼리 문자열이 `tag=dart%2Chttp`에서 `tag=dart,http`로 바뀌고, 이 변화가 일어나는 데 Dart 코드는 한 줄도 바뀔 필요가 없습니다. 버전을 올리고 코드를 다시 생성하면, 다음 요청부터 서버와 CDN 캐시, 그리고 요청 서명 로직이 보는 URL이 달라집니다.

이 글에서는 무엇이 바뀌었는지 보고, 두 버전을 나란히 실행해 보고, 쿼리를 파싱하는 흔한 세 가지 방법이 왜 서로 다른 결과를 내는지 설명한 뒤, 업그레이드 체크리스트로 마무리합니다.

## 배경: Chopper와 `ListFormat`

[Chopper](https://pub.dev/packages/chopper)는 Dart와 Flutter용 Retrofit 스타일 HTTP 클라이언트 생성기이고, Flutter Favorite 패키지입니다. 어노테이션을 붙인 추상 서비스 클래스를 작성하면 `build_runner`가 구현을 생성하고, Chopper는 `package:http`를 통해 요청을 보냅니다.

`@Query` 파라미터가 `List`이면 Chopper는 이것을 URL에 어떻게 쓸지 정해야 합니다. 메서드 어노테이션의 `listFormat` 옵션이 네 가지 형식 중 하나를 고릅니다(9.0.0의 `Method.listFormat` 문서 주석 기준).

- `ListFormat.repeat`(기본값): `foo=123&foo=456`
- `ListFormat.brackets`: `foo[]=123&foo[]=456`
- `ListFormat.indices`: `foo[0]=123&foo[1]=456`
- `ListFormat.comma`: `foo=123,456`

Chopper는 쿼리 문자열을 직접 만들지 않습니다. `mapToQuery` 함수가 Node.js `qs` 라이브러리를 Dart로 옮긴 [`qs_dart`](https://pub.dev/packages/qs_dart)의 `encode`를 호출합니다. 변화는 바로 여기서 옵니다. Chopper 9.0.0은 `qs_dart: ^3.0.0`을 요구하고, `qs_dart` 3.0.0(2026년 12월 27일 배포)은 Node `qs` 6.17.2에 맞추기 위해 `ListFormat.comma` 인코딩 방식을 바꿨습니다.

## 9.0.0에서 바뀐 점

[chopper 변경 로그](https://pub.dev/packages/chopper/changelog)에는 세 가지 breaking change가 있습니다.

1. `ListFormat.comma`가 `tag=dart%2Chttp` 대신 `tag=dart,http`를 보냅니다. 항목 안에 들어 있는 쉼표는 계속 `%2C`로 인코딩됩니다. 기본 형식(`repeat`)은 바뀌지 않습니다.
2. `useBrackets: true`가 제거되었습니다. `listFormat: ListFormat.brackets`를 쓰면 됩니다.
3. `@Get`, `@Post`, `@Put`, `@Delete`, `@Patch`, `@Head`, `@Options`가 제거되었습니다. `@GET`, `@POST` 등을 씁니다. `@get` 같은 소문자 축약형은 그대로 동작합니다.

`qs_dart` 3.0.0 변경 로그는 새 인코딩을 정확히 설명합니다. "each item is encoded on its own and the separator is a literal `,`", 즉 항목마다 따로 인코딩하고 구분자는 그대로의 쉼표를 씁니다. 2.x에서는 항목을 먼저 이어 붙인 다음 그 문자열 전체를 퍼센트 인코딩했기 때문에, 구분자 쉼표와 항목 안의 쉼표가 모두 `%2C`가 되었습니다.

## 두 버전을 실행해 보기

작은 Dart 프로젝트를 두 개 만들었습니다. 하나는 `chopper` 8.7.2 / `qs_dart` 2.0.2, 다른 하나는 `chopper` 9.0.0 / `qs_dart` 3.0.0으로 고정했습니다(Dart 3.14.5, Linux x64, `http` 1.7.0, `build_runner` 2.17.2). 9.0.0 쪽 pubspec입니다.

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

아래 서비스는 9.0.0 버전입니다. 8.7.2 프로젝트에도 같은 파일이 있고, 뒤에서 테스트에 쓰는 `byTagsJoined`만 빠져 있습니다. 대문자 `@GET`만 쓰는데, 이 어노테이션은 8.7.2에도 이미 있습니다.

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

작은 프로그램이 `package:http/testing.dart`의 `MockClient`를 통해 요청을 보내고, `MockClient`는 받은 URL을 그대로 돌려줍니다. 그래서 네트워크로 나갈 내용을 정확히 볼 수 있습니다.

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

출력입니다(8.7.2에서도 `brackets`와 `default` 줄은 똑같았기 때문에 8.7.2는 comma 줄만 보여 줍니다).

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

눈에 띄는 점이 세 가지 있습니다.

첫째, 이 메서드들의 생성 코드는 두 버전에서 달라지지 않았습니다(두 `.chopper.dart` 파일을 diff로 확인했습니다). 두 생성기 모두 요청에 `listFormat: ListFormat.comma`를 넣습니다. 차이는 전부 런타임 인코더에 있습니다. 그래서 "다시 생성했는데 `.chopper.dart` diff에 변화가 없다"는 것이 실제 요청에 변화가 없다는 뜻은 아닙니다.

둘째, 8.7.2에서는 `['a,b', 'c']`와 `['a', 'b', 'c']`가 같은 URL `tag=a%2Cb%2Cc`를 만듭니다. 어느 쉼표가 구분자였는지에 대한 정보가 클라이언트에서 이미 사라졌고, 어떤 서버도 그것을 되살릴 수 없습니다. 9.0.0에서는 `tag=a%2Cb,c`와 `tag=a,b,c`로 서로 다른 URL이 됩니다.

셋째, `brackets`와 `repeat`는 그대로입니다. `ListFormat.comma`를 쓴 적이 없다면 앱의 요청 형식은 바뀌지 않습니다.

Dart의 `Uri`는 그대로의 쉼표를 바꾸지 않고 유지합니다. 쉼표는 [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-2.2)의 `sub-delims` 집합에 속하고, 쿼리 안에서 인코딩하지 않고 쓸 수 있습니다.

## 서버가 다르게 볼 수 있는 이유

`tag=dart%2Chttp`와 `tag=dart,http`는 같을까요? RFC 3986 6.2.2.2절은 아니라고 말합니다. "URIs that differ in the replacement of a reserved character with its corresponding percent-encoded octet are not equivalent." 실제로는 서버가 값을 어떻게 파싱하는지에 달려 있습니다. 흔한 전략 세 가지를 실행할 수 있도록 Dart로 적어 보았습니다.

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

두 Chopper 버전이 보내는 네 문자열에 대한 출력입니다.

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

전략별로 읽어 보겠습니다.

- **전략 A(먼저 디코딩, 그다음 분리)** 는 `Uri.splitQueryString` 뒤에 `split(',')`을 하는 방식입니다. 직접 작성한 핸들러에서 흔히 보입니다. 8.7.2와 9.0.0에서 같은 리스트를 돌려주므로, 이런 서버에는 업그레이드가 아무 영향을 주지 않습니다. 대신 어느 버전에서도 `'a,b'`와 `'a'`, `'b'`를 구별하지 못합니다.
- **전략 B(먼저 분리, 그다음 디코딩)** 는 그대로의 쉼표와 `%2C`의 차이를 존중합니다. 8.7.2에서는 모든 쉼표가 인코딩되어 도착했기 때문에 `'dart,http'` 한 항목만 받았습니다. 9.0.0에서는 두 항목을 받습니다. 서버가 항목 안의 쉼표를 지켜야 할 때 Chopper 문서가 권하는 방법이 이것입니다. "split the raw value on commas before percent-decoding each item."
- **전략 C(`comma: true`를 켠 `qs`)** 는 B처럼 동작하고, 그대로의 쉼표가 없으면 그냥 `String`을 돌려줍니다. `qs_dart` 마이그레이션 가이드도 같은 내용을 적고 있습니다. 2.x 출력인 `a=b%2Cc`는 "the string `'b,c'`"이고 `a=b,c`는 리스트입니다. 백엔드가 `comma: true`로 `qs`를 쓰는 Node 서비스이거나 이런 종류의 파서라면, Chopper 8의 comma 리스트는 문자열 하나로 도착하고 있었고, 업그레이드 후에는 같은 필드가 배열로 도착합니다. 문자열에 `value.split(',')`을 하던 핸들러는 이제 리스트를 받을 수 있고, 리스트인지 확인하던 핸들러는 갑자기 제대로 동작하기 시작할 수도 있습니다.

정리하면 이 업그레이드는 전략 A에는 무해하고, B와 C에는 버그 수정이며, 예전 동작을 우회하던 코드에는 타입 변화입니다. 백엔드가 어떤 전략을 쓰는지 알아야 합니다. 가장 빠른 확인 방법은 위의 두 문자열을 스테이징 서버에 보내서 결과를 비교하는 것입니다.

## 원본 URL이 중요한 다른 곳

서버가 두 형식을 똑같이 파싱하더라도 원본 문자열은 다르고, 원본 문자열을 비교하는 시스템도 있습니다.

- **요청 서명.** 인터셉터가 URL이나 쿼리에 대해 HMAC이나 해시를 계산한다면 서명이 바뀝니다. 서버가 같은 원본 문자열로 다시 계산하면 문제없지만, 서버가 클라이언트와 다른 방식으로 쿼리를 정규화하면 깨집니다.
- **캐시.** CDN과 HTTP 캐시 키는 보통 원본 URL입니다. 업그레이드 후에는 `%2C` 키로 저장된 항목을 새 요청이 찾지 못합니다. 한 번 캐시가 비는 비용이 들 뿐, 잘못된 데이터를 돌려주지는 않습니다.
- **테스트와 목(mock).** `request.url.toString()`을 고정 문자열과 비교하는 테스트나 정확한 URL로 매칭하는 목 서버는 업그레이드 후 실패합니다. 이건 좋은 실패입니다. 요청 형식이 어디에 고정되어 있는지 알려 주니까요.

## 테스트로 요청 형식 고정하기

이 변화는 Dart 코드에서 보이지 않으므로, 쿼리 문자열을 단언하는 작은 테스트가 가장 싼 안전장치입니다. 아래 테스트는 9.0.0에서 통과합니다.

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

두 번째 테스트는 비상구를 보여 줍니다. `qs_dart` 변경 로그는 "There is no switch for the old output."이라고 말합니다. 백엔드가 정말로 `tag=dart%2Chttp`를 필요로 한다면, 리스트를 직접 이어 붙여서 기본 형식의 `String` 하나로 보내면 됩니다. 기본 `repeat` 형식은 `encodeValuesOnly`로 값을 인코딩하므로 문자열 안의 쉼표가 `%2C`가 되고, 이는 8.7.2가 comma 리스트로 보내던 것과 바이트 단위로 같습니다. 다만 항목 안에 쉼표가 있을 때의 모호함이 다시 생기므로 임시 다리로만 쓰세요.

## 마이그레이션의 컴파일 타임 부분

나머지 마이그레이션은 기계적이고 컴파일러가 잡아 줍니다. 8.7.2에서는 옛 어노테이션에 info 수준의 `deprecated_member_use` 힌트만 나옵니다. 9.0.0에서는 `dart analyze`가 다음 두 에러를 보고합니다(두 번째는 첫 번째를 고친 뒤에 나타납니다).

```text
error - legacy_service.dart:4:4 - The name 'Get' isn't a class. Try correcting the name to match an existing class. - creation_with_non_type
error - legacy_service2.dart:4:25 - The named parameter 'useBrackets' isn't defined. Try correcting the name to an existing named parameter's name, or defining a named parameter with the name 'useBrackets'. - undefined_named_parameter
```

고친 모습입니다.

```dart
// Chopper 8 style, no longer compiles on 9.0.0
@Get(path: '/search', useBrackets: true)
Future<Response<String>> byTags(@Query('tag') List<String> tags);

// Chopper 9
@GET(path: '/search', listFormat: ListFormat.brackets)
Future<Response<String>> byTags(@Query('tag') List<String> tags);
```

[업그레이드 가이드](https://raw.githubusercontent.com/lejard-h/chopper/master/getting-started.md)는 단계를 순서대로 정리합니다.

1. `chopper`와 `chopper_generator`를 `^9.0.0`으로 올립니다(`chopper_built_value`를 쓴다면 `^3.5.0`으로).
2. 첫 글자만 대문자인 어노테이션을 전부 대문자 어노테이션으로 바꿉니다.
3. 어노테이션, `Request`, `copyWith`에서 `useBrackets: true`를 `listFormat: ListFormat.brackets`로 바꿉니다. 두 옵션을 모두 지정했다면 기존 `listFormat`을 남깁니다.
4. `dart pub get`과 `dart run build_runner build`를 실행합니다.
5. 서버, URL 서명, 테스트가 정확한 쿼리 문자열에 의존한다면 쉼표로 구분한 쿼리 파라미터를 확인합니다.

5단계가 이 글의 주제이고, 도구가 대신해 주지 않는 유일한 단계입니다. 8.x에서는 `useBrackets`가 `Request` 생성자와 `copyWith`에도 있었으니, 서비스 클래스뿐 아니라 인터셉터도 검색해 보세요.

## 트레이드오프와 한계

- **새 형식은 더 정확하지만 호환성은 떨어집니다.** RFC 3986의 구분자와 데이터 구별을 따르고, Node `qs`가 하는 방식과 같습니다. 하지만 원본 문자열에서 `%2C`로 분리하는 백엔드(흔하지 않지만 Chopper 8 출력에 맞춰 작성했다면 있을 수 있음)는 깨집니다.
- **`qs_dart` 3.0.0은 쉼표 말고도 많이 바뀌었습니다.** 변경 로그에는 디코딩 쪽 변화(`allowDots` 분리, 반복 키 병합, 숫자 엔티티)와, `ListFormat.comma`에서 사용자 정의 `encoder`가 받는 값의 변화도 있습니다. Chopper는 고정된 옵션으로 `encode`만 호출하므로 디코딩 쪽 변화는 Chopper 요청에 영향을 주지 않습니다. 하지만 앱이 딥 링크 파싱 등에 `qs_dart`를 직접 쓴다면 중요합니다.
- **테스트하지 않은 것.** 모든 실행은 Linux에서 Dart VM과 `MockClient`로 했습니다. 실제 Node, Spring, ASP.NET 서버로 요청을 보내지는 않았으므로, 전략 A/B/C 표는 특정 프레임워크가 아니라 파싱 전략을 설명합니다. Flutter 웹과 사용자 정의 `encoder` 콜백도 테스트하지 않았습니다.

## 정리

- Chopper 9.0.0으로 올리면 모든 `ListFormat.comma` 쿼리의 바이트가 바뀝니다. 구분자는 그대로의 쉼표, `%2C`는 항목 안에서만 씁니다. 생성 코드에는 드러나지 않습니다.
- 디코딩한 뒤 분리하는 서버는 차이를 보지 못합니다. 먼저 분리하는 서버(`comma: true`를 켠 `qs` 포함)는 예전에 문자열 하나를 받던 자리에서 이제 리스트를 받습니다.
- 업그레이드 전후로 `MockClient` 테스트에 쿼리 문자열을 고정하고, 원본 URL을 키로 쓰는 서명과 캐시를 확인하세요.
- 옛 요청 형식을 당분간 유지해야 한다면 미리 이어 붙인 `String`을 기본 형식으로 보내세요.
- `@Get` → `@GET`, `useBrackets` → `listFormat` 변경은 컴파일 에러이므로 analyzer가 하나씩 안내해 줍니다.

## 참고 자료

- https://pub.dev/packages/chopper/changelog — 9.0.0 breaking change(쉼표 인코딩, `useBrackets`, 어노테이션), qs_dart 3.0.0 의존성.
- https://pub.dev/packages/chopper_generator/changelog — generator 9.0.0: `listFormat`만 생성, 런타임이 그대로의 쉼표를 보냄.
- https://raw.githubusercontent.com/lejard-h/chopper/master/getting-started.md — "Upgrading from Chopper 8" 단계.
- https://raw.githubusercontent.com/lejard-h/chopper/master/requests.md — "Comma-separated lists in Chopper 9": 전후 비교 표와 디코딩 전에 분리하라는 조언.
- https://pub.dev/packages/qs_dart/changelog — 3.0.0 쉼표 인코딩 변경, 마이그레이션 가이드, "no switch for the old output", 기타 디코딩 변경.
- https://pub.dev/packages/chopper — 패키지 개요.
- https://www.rfc-editor.org/rfc/rfc3986#section-2.2 — 예약 문자, `sub-delims`, 그리고 (6.2.2.2절) 인코딩된 예약 문자의 비동등성.
- https://api.dart.dev/dart-core/Uri/splitQueryString.html — 전략 A에서 쓴 `Uri.splitQueryString`.
- https://pub.dev/documentation/http/latest/testing/MockClient-class.html — 요청을 잡는 데 쓴 `MockClient`.
