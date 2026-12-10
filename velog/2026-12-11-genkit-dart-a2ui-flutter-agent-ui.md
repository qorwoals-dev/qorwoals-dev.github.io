---
title: "Flutter에서 에이전트가 그리는 UI: Genkit Dart, A2UI 1.0, a2ui_flutter를 처음부터 끝까지 연결하기"
tags: [flutter, genkit, a2ui, dart]
english_post: /blog/genkit-dart-a2ui-flutter-agent-ui/
---

Flutter 앱의 AI 기능은 아직 대부분 Markdown이 가득한 `Text` 위젯으로 끝납니다. 질문에 답하는 용도라면 괜찮습니다. 하지만 답이 사용자가 *바로 조작해야 하는 것*이라면 얘기가 다릅니다. 예약 가능한 시간 세 개, 비교표, 날짜 선택기가 붙은 폼 같은 경우입니다. 이럴 때는 모델이 쓴 문장을 직접 파싱하거나, 경우마다 화면을 손으로 만들어 두고 모델이 스키마를 지켜 주기를 바라는 수밖에 없었습니다.

11월에 Flutter 팀이 세 번째 방법을 패키지 묶음으로 내놓았습니다. **A2UI 1.0**(2026년 11월 17일 발표)은 에이전트가 문장 대신 카드, 버튼, 폼 같은 *UI surface*를 스트리밍하는 오픈 프로토콜입니다. **`a2ui_flutter`**는 그 surface를 실제 Flutter 위젯으로 렌더링합니다. 서버 쪽에서는 **Genkit Dart**용 미들웨어 **`genkit_a2ui`**가 모델에게 컴포넌트 카탈로그를 알려 주고, 모델 출력을 A2UI 메시지로 컴파일합니다. 11월 24일 Flutter 블로그 글은 이 조각들을 풀스택 데모로 엮어 보여 줬습니다.

이 글에서는 그 스택에서 쓸모 있는 가장 작은 버전을 만듭니다. 도구 하나와 에이전트 하나를 가진 Dart 서버, 그리고 에이전트가 그린 것을 렌더링하고 버튼 입력을 되돌려 보내는 Flutter 클라이언트입니다. 서버와 클라이언트 모두 아래 표의 버전으로 컴파일했고, 클라이언트의 렌더링 경로는 위젯 테스트로 돌려 봤습니다. 다만 실제 Gemini 모델에 연결해 실행하지는 않았습니다(이 부분은 마지막에 다시 설명합니다).

## 이 글에서 쓴 버전

| 구성 요소 | 버전 | 비고 |
|---|---|---|
| Flutter / Dart | 3.50.2 / 3.14.2 (stable, 2026-12-05) | 서버는 Dart 3.14.3으로도 analyze |
| `genkit`, `genkit_shelf` | 1.0.3 | `genkit` 코어는 stable, 에이전트 API는 experimental |
| `genkit_google_genai` | 1.2.0 | Gemini 플러그인, `GEMINI_API_KEY` 사용 |
| `genkit_a2ui` | 0.6.0 | README 상태 표기: "experimental" |
| `a2ui_flutter` / `a2ui_core` | 0.6.0 / 0.10.0 | 클라이언트용, Flutter 3.47 이상·Dart 3.13 이상 필요 |
| `schemantic` / `schemantic_builder` | 1.0.0 / 1.0.0 | 스키마 코드 생성 |

## 배경: 세 계층, 서로 다른 성숙도

이 스택은 계층마다 성숙도가 다릅니다. 시작하기 전에 어느 부분이 어떤 단계인지 알아 두면 좋습니다.

**Genkit Dart 1.0**(2026년 10월 8일)은 Dart로 AI 기능을 만드는 Google의 오픈소스 프레임워크입니다. stable 코어에는 여러 제공자를 하나로 묶는 모델 API, 타입이 지정된 flow, human-in-the-loop 인터럽트를 지원하는 도구, 미들웨어, Dotprompt, OpenTelemetry 내보내기가 들어 있습니다. 다만 발표 글은 상위 수준의 에이전트 API가 아직 stable이 아니라고 분명히 말합니다. `defineAgent`, `remoteAgent`, A2UI 생성형 UI는 `package:genkit/experimental.dart` 뒤에 있습니다. analyzer로도 확인됩니다. 이 라이브러리를 import할 때마다 `experimental_member_use` 경고가 뜹니다.

**A2UI**는 와이어 프로토콜이고 1.0입니다. 서버는 `createSurface`, `updateComponents`, `deleteSurface` 같은 메시지를 보냅니다. 각 surface는 클라이언트가 렌더링하기로 약속한 컴포넌트 집합인 *카탈로그*를 참조합니다. 1.0에서 추가된 것은 세 가지입니다. 클라이언트가 강제하는 부모·자식 제약(`UNALLOWED_PARENT`, `UNALLOWED_CHILD`), 한 surface에서 여러 카탈로그의 컴포넌트를 섞어 쓰는 기능, 그리고 **A2UI Express**라는 간결한 작성 형식입니다. 출시 글에 따르면 Express로 컴포넌트 다섯 개를 표현하면 minified JSON보다 글자 수가 46% 적었습니다.

**Dart 패키지**는 아직 0.x이고 변화가 빠릅니다. `a2ui_flutter`(구 `genui`)는 11월 4일에 0.1.0, 12월 1일에 0.6.0을 냈고, 그 사이 릴리스마다 더 새로운 `a2ui_core`(`^0.5.0`부터 `^0.10.0`까지)를 요구했습니다. `genkit_a2ui` 0.6.0은 `a2ui_core` 0.7 위에 있습니다. 아래에서 보겠지만 이 차이가 프로젝트 구조를 결정합니다.

## 동작 방식

`genkit_a2ui` README는 서버 쪽 통합 전체를 "모델 미들웨어 하나"라고 설명합니다. 에이전트의 도구 루프 안에서 모델을 호출할 때마다 `a2ui()`가 하는 일은 다음과 같습니다.

1. 카탈로그와 Express 규칙을 시스템 프롬프트에 주입합니다.
2. 모델의 스트리밍 출력과 최종 출력을 가로챕니다.
3. Express로 작성된 `<a2ui>` 블록을 뽑아냅니다. 예를 들면 이런 형태입니다.

   ```text
   surface("tokyo-weather")
   root = Card(Column([title, refresh]))
   title = Text("## Weather in Tokyo")
   refresh = Button(Text("Refresh"), "primary", Event("refresh", {city: "Tokyo"}))
   ```

4. 각 블록을 `a2ui_agent`로 A2UI v1.0 JSON으로 컴파일하고 카탈로그 기준으로 검증합니다.
5. 결과를 `application/a2ui+json` 태그가 붙은 Genkit `data` 파트로 내보냅니다. 메시지 목록은 `data.messages`에, 원본 Express 소스는 `metadata.a2uiExpress`에 들어갑니다.

실제로 쓸 때 중요한 동작은 다음과 같습니다.

- **surface ID는 모델이 정합니다.** 같은 ID로 다시 렌더링하면 그 surface가 *교체*됩니다. 미들웨어가 모든 `createSurface` 앞에 `deleteSurface`를 붙이기 때문입니다. `root`가 없는 블록은 살아 있는 surface를 *업데이트*합니다. 그래서 클라이언트는 surface를 ID로 관리해야 합니다.
- **파트는 부분적일 수 있습니다.** 업데이트가 이전 턴의 surface를 가리킬 수 있으므로, 클라이언트는 대화 하나당 `MessageProcessor` 하나에 모든 메시지를 순서대로 넣어야 합니다.
- **자가 수정이 기본으로 켜져 있습니다.** 블록이 컴파일되지 않으면 미들웨어가 오류를 담아 모델을 한 번 더 호출합니다(모델 호출당 최대 3회, 전체 30초). 개발 중에 모델이 실제로 어떤 실수를 하는지 보고 싶다면 `repair: false`를 쓰세요.
- **액션은 데이터로 돌아옵니다.** 버튼을 누르면 A2UI `action` 메시지가 전송됩니다. 미들웨어는 이를 `[UI action "refresh" from refreshBtn on surface tokyo-weather context={"city":"Tokyo"}]` 같이 모델이 읽을 수 있는 한 줄로 바꿉니다.

## 서버: 도구 하나, 에이전트 하나

일반 Dart 패키지를 만들고 의존성을 추가합니다.

```bash
dart pub add genkit:^1.0.3 genkit_a2ui:^0.6.0 genkit_google_genai:^1.2.0 \
  genkit_shelf:^1.0.3 schemantic:^1.0.0 shelf:^1.4.3 shelf_router:^1.1.5
dart pub add --dev build_runner schemantic_builder
```

`build_runner`를 최신 릴리스로 고정하지 마세요. `schemantic_builder` 1.0.0은 `build ^4.0.4`에 의존하고 `build_runner` 2.17.x는 `build` 5.0.x를 요구해서 버전 해석이 실패합니다. 버전을 지정하지 않았더니 `build_runner` 2.16.2로 해석됐습니다.

`lib/agent.dart`:

```dart
import 'package:genkit/experimental.dart'; // defineAgent, InMemorySessionStore
import 'package:genkit/genkit.dart';
import 'package:genkit_a2ui/a2ui.dart';
import 'package:genkit_google_genai/genkit_google_genai.dart';
import 'package:schemantic/schemantic.dart';

part 'agent.g.dart';

@Schema()
abstract class $SlotQuery {
  @Field(description: 'Reservation date, e.g. 2026-12-24.')
  String get date;

  @Field(description: 'Number of guests.')
  int get partySize;
}

@Schema()
abstract class $SlotList {
  String get date;
  List<String> get slots;
}

// A2uiPlugin must be registered: Dart resolves a2ui() by name from the registry.
final ai = Genkit(plugins: [googleAI(), A2uiPlugin()]);

final findSlots = ai.defineTool(
  name: 'findSlots',
  description: 'Lists open reservation times for a date and party size.',
  inputSchema: SlotQuery.$schema,
  outputSchema: SlotList.$schema,
  fn: (input, _) async {
    // Replace with a real lookup. Fixed data keeps the example deterministic.
    final slots = input.partySize > 6
        ? const ['5:30 PM']
        : const ['6:00 PM', '7:30 PM', '8:00 PM'];
    return .response(SlotList(date: input.date, slots: slots));
  },
);

final bookingAgent = ai.defineAgent(
  name: 'bookingAgent',
  model: googleAI.gemini('gemini-flash-latest'),
  system:
      'You take restaurant reservations. Call findSlots before offering times. '
      'Render the open times as a surface with id "booking" and one Button per '
      'time. When the user picks a time, replace the "booking" surface with a '
      'short confirmation card.',
  tools: [findSlots],
  use: [a2ui(validate: 'warn')], // bundled v1.0 'basic' catalog
  store: InMemorySessionStore(),
);
```

`bin/server.dart`는 Shelf로 에이전트를 HTTP에 노출합니다.

```dart
import 'package:bistro_server/agent.dart';
import 'package:genkit/experimental_io.dart'; // GenkitRouter.addAgent
import 'package:genkit/io.dart';
import 'package:genkit_shelf/genkit_shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';

Future<void> main() async {
  // POST /api/bookingAgent (+ /getSnapshot and /abort, because the agent
  // has a session store).
  final genkit = GenkitRouter()..addAgent(bookingAgent);

  final app = Router()
    ..mount(
      '/api/',
      genkit.asShelfHandler(
        cors: const CorsOptions(
          allowedHeaders: ['Content-Type', 'Accept', 'X-Genkit-Stream-Id'],
        ),
      ),
    );

  await io.serve(app.call, 'localhost', 8080);
  print('Listening on http://localhost:8080/api/bookingAgent');
}
```

`dart run build_runner build`로 `agent.g.dart`를 생성한 뒤 `GEMINI_API_KEY=... dart run bin/server.dart`로 실행합니다. `genkit start -- dart run bin/server.dart`로 실행하면 Genkit Developer UI도 함께 뜨는데, 여기서 트레이스와 에이전트가 만든 surface를 살펴볼 수 있습니다. `addAgent`는 에이전트가 지원할 때만 `getSnapshot`과 `abort` 경로를 마운트합니다. 스냅샷에는 세션 스토어가 필요하므로, stateless 에이전트에는 턴 경로만 생깁니다.

## 클라이언트: surface 렌더링과 액션 전송

클라이언트는 `genkit_a2ui`에 의존하지 **않습니다**. `remoteAgent`를 위한 `genkit`과 렌더러만 있으면 됩니다.

```bash
flutter pub add genkit:^1.0.3 a2ui_flutter:^0.6.0 a2ui_core:^0.10.0 url_launcher:^6.3.3
```

`genkit_a2ui` README는 헬퍼 두 개를 앱에 복사해 넣으라고 안내합니다. 아래 `lib/a2ui_helpers.dart`는 그걸 줄인 버전입니다. README 원본은 0.5 이전의 `envelopes` 키도 읽고, `a2ui_core` 0.7 클라이언트를 위해 `@checks` 형태의 키를 바꿔 쓰는 코드도 들어 있습니다. 두 형태의 키를 모두 읽는 `a2ui_core` 0.8 이상(changelog, #4037)과 0.6 에이전트를 함께 쓴다면 둘 다 빼도 됩니다.

```dart
import 'package:a2ui_core/a2ui_core.dart'
    show ActionMessage, RendererToAgentMessagePayload;
import 'package:genkit/client.dart';

const a2uiMimeType = 'application/a2ui+json';

/// A2UI messages carried by a streamed chunk's parts.
Iterable<Map<String, dynamic>> a2uiMessagesFrom(List<Part>? parts) sync* {
  for (final part in parts ?? const <Part>[]) {
    if (part.metadata?['mimeType'] != a2uiMimeType) continue;
    if (part.data?['messages'] case final List messages) {
      yield* messages.whereType<Map>().map((m) => m.cast<String, dynamic>());
    }
  }
}

/// Wraps a surface action (e.g. a button press) as the next user turn.
Message a2uiActionToMessage(ActionMessage action) => Message(
  role: .user,
  content: [
    DataPart(
      data: RendererToAgentMessagePayload.of(action).toJson(),
      metadata: {'mimeType': a2uiMimeType},
    ),
  ],
);
```

`lib/main.dart`:

```dart
import 'package:a2ui_core/a2ui_core.dart';
import 'package:a2ui_flutter/a2ui_flutter.dart';
import 'package:a2ui_flutter/basic_catalog.dart';
import 'package:flutter/material.dart'; // a2ui_flutter 0.6.0 builds on this library
import 'package:genkit/experimental_client.dart';
import 'package:url_launcher/url_launcher.dart';

import 'a2ui_helpers.dart';

void main() => runApp(const MaterialApp(home: BookingPage()));

class BookingPage extends StatefulWidget {
  const BookingPage({super.key});

  @override
  State<BookingPage> createState() => _BookingPageState();
}

class _BookingPageState extends State<BookingPage> {
  final _agent = remoteAgent(url: 'http://localhost:8080/api/bookingAgent');
  late final AgentChat _chat = _agent.chat();

  // One processor per conversation: later parts may only update a surface
  // that an earlier part created.
  late final _processor = MessageProcessor<ComponentImplementation>(
    catalogs: [basicCatalog(openUrl: (uri) => launchUrl(uri))],
    unifiedOutbound: true,
    outboundListener: _onRendererMessage,
    onError: (error) => debugPrint('A2UI renderer error: ${error.message}'),
  );

  final _surfaceIds = <String>[]; // keyed by id, in order of first appearance
  final _input = TextEditingController();
  String _prose = '';
  bool _busy = false;

  @override
  void initState() {
    super.initState();
    _processor.model.onSurfaceCreated.subscribe((surface) {
      if (!mounted) return;
      setState(() {
        // Re-rendering an id replaces the surface in place.
        if (!_surfaceIds.contains(surface.id)) _surfaceIds.add(surface.id);
      });
    });
    _processor.model.onSurfaceDeleted.subscribe((_) {
      if (mounted) setState(() {});
    });
  }

  Future<void> _runTurn(AgentTurn turn) async {
    setState(() => _busy = true);
    try {
      await for (final chunk in turn.stream) {
        if (chunk.text.isNotEmpty) setState(() => _prose += chunk.text);
        for (final m in a2uiMessagesFrom(chunk.raw.modelChunk?.content)) {
          try {
            _processor.processMessages([m]);
          } on Object catch (e) {
            debugPrint('Skipping A2UI message: $e'); // keep the turn going
          }
        }
      }
      await turn.response;
    } finally {
      if (mounted) setState(() => _busy = false);
    }
  }

  // Button presses and form submits arrive here as typed ActionMessages.
  Future<void> _onRendererMessage(RendererToAgentMessage message) async {
    if (message is! ActionMessage || _busy) return;
    await _runTurn(_chat.sendStream(message: a2uiActionToMessage(message)));
  }

  void _send() {
    final text = _input.text.trim();
    if (text.isEmpty || _busy) return;
    _input.clear();
    setState(() => _prose = '');
    _runTurn(_chat.sendStream(text: text));
  }

  @override
  Widget build(BuildContext context) {
    final surfaces = [
      for (final id in _surfaceIds)
        if (_processor.model.getSurface(id) case final surface?)
          A2uiSurface(key: ObjectKey(surface), surface: surface),
    ];
    return Scaffold(
      appBar: AppBar(title: const Text('Booking agent')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          if (_prose.isNotEmpty) Text(_prose),
          ...surfaces,
        ],
      ),
      bottomNavigationBar: Padding(
        padding: const EdgeInsets.all(12),
        child: TextField(
          controller: _input,
          enabled: !_busy,
          onSubmitted: (_) => _send(),
          decoration: const InputDecoration(hintText: 'Table for 4 tomorrow?'),
        ),
      ),
    );
  }

  @override
  void dispose() {
    _processor.dispose();
    _agent.close();
    _input.dispose();
    super.dispose();
  }
}
```

놓치기 쉬운 부분이 두 가지 있습니다. 첫째, 클라이언트의 카탈로그 ID가 서버와 같아야 합니다. `a2ui_flutter`의 `basicCatalog()`는 서버의 기본 `'basic'` 카탈로그와 같은 ID(`https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`)를 씁니다. 모르는 ID로 온 `createSurface`는 `A2uiCatalogError`로 거부되므로 surface가 나타나지 않고 화면에는 아무것도 보이지 않습니다. 둘째, `a2ui_core`가 `url_launcher`를 포함하지 않으므로 `openUrl`을 직접 넘겨야 합니다.

모델 없이 클라이언트를 검증하려고, `genkit_a2ui` 0.6.0의 `A2uiStreamParser`가 Express 블록(`Card` → `Column` → `Text` + `Button`)에서 컴파일한 메시지를 그대로 클라이언트에 넣어 봤습니다. 위젯 테스트에서 `a2ui_flutter` 0.6.0이 surface를 렌더링했습니다. 버튼을 탭하면 `ActionMessage`가 나왔고, `a2uiActionToMessage`가 이를 `{"data":{"messages":[{"version":"1.0","action":{"name":"pickTime","surfaceId":"booking","sourceComponentId":"b1",...,"context":{"time":"7:30 PM"}}}]},"metadata":{"mimeType":"application/a2ui+json"}}` 형태로 감쌌습니다. 미들웨어가 기대하는 바로 그 형태입니다.

## 트레이드오프와 한계

- **서버와 클라이언트는 별도 패키지로 두세요.** 지금은 `genkit_a2ui` 0.6.0이 `a2ui_core ^0.7.0`을, `a2ui_flutter` 0.6.0이 `^0.10.0`을 요구합니다. 그래서 `a2ui_flutter`를 0.3.0으로 내려 고정하지 않는 한 한 pubspec에 같이 둘 수 없습니다. README가 서버 패키지를 따로 두라고 권하는 것도 이 때문입니다. 두 쪽 사이에서 안정적으로 유지되는 것은 JSON 계약입니다.
- **experimental API입니다.** `defineAgent`, `InMemorySessionStore`, `remoteAgent`, `addAgent`는 모두 `experimental_member_use` 경고를 냅니다. Genkit의 A2UI 문서는 Agents API가 마이너 릴리스에서도 깨질 수 있다고 밝힙니다. 버전을 정확히 고정하고, 올리기 전에 changelog를 읽으세요.
- **Flutter 3.50의 Material.** 3.50의 `flutter create` 템플릿은 `package:material_ui`를 import합니다. 그런데 `a2ui_flutter` 0.6.0은 아직 이제 deprecated된 번들 `package:flutter/material.dart`를 씁니다. 예제에서는 앱과 렌더러가 같은 Material 라이브러리를 쓰도록 번들 라이브러리를 썼고, 그 대가로 deprecation 안내가 하나 뜹니다. 둘을 섞기 전에 `material_ui` 마이그레이션 가이드를 확인하세요.
- **생성된 UI는 신뢰할 수 없는 입력입니다.** 검증기는 컴포넌트 이름, 속성 타입, 참조 같은 구조만 확인합니다. 이미지 URL이나 Markdown 같은 값은 확인하지 않습니다. 커스텀 컴포넌트에서는 prop을 정제하고, 웹에서는 CSP로 이미지 출처를 제한하세요. 바인딩된 값은 액션의 `context`로 되돌아올 수 있으니 데이터 모델에 비밀 값을 넣으면 안 됩니다.
- **UI가 열린 형태일 때 쓰세요.** A2UI 출시 글은 생성형 UI가 표준 폼이나 내비게이션 같은 정해진 화면을 대체하려는 것이 아니라고 말합니다. 에이전트가 찾은 결과에 따라 알맞은 레이아웃이 달라질 때 쓰는 도구입니다.
- **입력값은 명시적으로 바인딩해야 합니다.** 폼 입력은 값을 자동으로 보내지 않습니다. 모델이 각 입력을 데이터 모델 경로에 바인딩하고, 제출 버튼의 이벤트 context에 그 경로를 다시 넣어야 합니다. 주입되는 지침이 이렇게 하라고 요청하긴 하지만, 제출 결과의 `context`가 비어 있다면 이 부분부터 확인하세요.

## 정리

- Genkit Dart와 `genkit_a2ui`가 있으면 에이전트에 생성형 UI를 붙이는 일은 한 줄로 끝납니다. `A2uiPlugin()`을 등록하고 `use`에 `a2ui()`를 넣으면 됩니다. 모델은 간결한 Express를 쓰고, 미들웨어가 이를 컴파일·검증·수정해 A2UI v1.0 JSON으로 바꿉니다.
- Flutter에서는 대화당 `MessageProcessor`를 하나 두고, surface를 ID로 관리하고, `ActionMessage`를 다음 턴으로 보냅니다.
- 프로토콜은 1.0이지만 Dart 패키지는 0.x이고 매주 릴리스됩니다. 서버와 클라이언트를 분리하고, 버전을 고정하고, 에이전트 API는 프리뷰로 취급하세요.

## 참고 자료

- Flutter blog, "Announcing A2UI 1.0 and a2ui_flutter" (Nov 17, 2026): https://flutter.dev/blog/a2ui-launch
- Flutter blog, "Build full-stack agentic UI with Dart, Flutter, and Genkit" (Nov 24, 2026): https://flutter.dev/blog/full-stack-agentic-ui-genkit-dart-a2ui
- Flutter blog, "Announcing Genkit Dart 1.0" (Oct 8, 2026): https://flutter.dev/blog/announcing-genkit-dart-1-0
- `genkit_a2ui` 0.6.0 README and API docs: https://pub.dev/packages/genkit_a2ui and https://pub.dev/documentation/genkit_a2ui/0.6.0/
- `a2ui_flutter` on pub.dev: https://pub.dev/packages/a2ui_flutter
- `a2ui_core` on pub.dev (changelog): https://pub.dev/packages/a2ui_core
- `genkit` and `genkit_shelf` on pub.dev: https://pub.dev/packages/genkit and https://pub.dev/packages/genkit_shelf
- Genkit docs, Generative UI (A2UI): https://genkit.dev/docs/agents/a2ui/
- A2UI specification: https://a2ui.org/
- Genkit Dart repository and `testapps/a2ui` sample: https://github.com/genkit-ai/genkit-dart
