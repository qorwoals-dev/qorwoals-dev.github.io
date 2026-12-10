---
title: "Agent-driven UI in Flutter: wiring Genkit Dart, A2UI 1.0 and a2ui_flutter end to end"
tags: [flutter, genkit, a2ui, dart]
---

Most AI features in Flutter apps still end with a `Text` widget full of Markdown. That works for answers. It works badly when the answer is something the user should *act on*: three open reservation slots, a comparison table, a form with a date picker. Then you either parse the model's prose yourself, or you hand-build a screen for every case and hope the model sticks to a schema.

In November the Flutter team shipped a third option as a set of packages. **A2UI 1.0** (announced November 17, 2026) is an open protocol in which an agent streams *UI surfaces* (cards, buttons, forms) instead of prose. **`a2ui_flutter`** renders those surfaces as real Flutter widgets. On the server, the **`genkit_a2ui`** middleware for **Genkit Dart** teaches the model a component catalog and compiles its output into A2UI messages. A November 24 post on the Flutter blog showed how the pieces fit together in a full-stack demo.

This post builds the smallest useful version of that stack: a Dart server with one tool and one agent, and a Flutter client that renders whatever the agent draws and sends button presses back. I compiled both halves against the versions listed below and ran the client's rendering path in a widget test. I did not run them against a live Gemini model (more on that at the end).

## Versions used in this post

| Component | Version | Notes |
|---|---|---|
| Flutter / Dart | 3.50.2 / 3.14.2 (stable, 2026-12-05) | server also analyzed with Dart 3.14.3 |
| `genkit`, `genkit_shelf` | 1.0.3 | `genkit` core is stable; agent APIs are experimental |
| `genkit_google_genai` | 1.2.0 | Gemini plugin, reads `GEMINI_API_KEY` |
| `genkit_a2ui` | 0.6.0 | README status: "experimental" |
| `a2ui_flutter` / `a2ui_core` | 0.6.0 / 0.10.0 | client side; needs Flutter ≥ 3.47, Dart ≥ 3.13 |
| `schemantic` / `schemantic_builder` | 1.0.0 / 1.0.0 | schema code generation |

## Background: three layers, three maturity levels

The parts of this stack are at different stages, so it helps to know which is which before you start.

**Genkit Dart 1.0** (October 8, 2026) is Google's open-source framework for AI features in Dart. Its stable core gives you a single model API across providers, typed flows, tools with human-in-the-loop interrupts, middleware, Dotprompt and OpenTelemetry export. The announcement is clear that the higher-level agent APIs are not stable yet: `defineAgent`, `remoteAgent` and A2UI generative UI live behind `package:genkit/experimental.dart`. The analyzer confirms this. Every import of those libraries produces an `experimental_member_use` warning.

**A2UI** is the wire protocol, and it is at 1.0. A server sends messages such as `createSurface`, `updateComponents` and `deleteSurface`. Each surface references a *catalog*, the set of components the client agrees to render. Version 1.0 added parent and child constraints that the client enforces (`UNALLOWED_PARENT`, `UNALLOWED_CHILD`), lets one surface mix components from several catalogs, and added a compact authoring format called **A2UI Express**. The launch post says Express described five components in 46% fewer characters than minified JSON.

**The Dart packages** are still 0.x and move fast. `a2ui_flutter` (formerly `genui`) published 0.1.0 on November 4 and 0.6.0 on December 1, and each of those releases required a newer `a2ui_core` (`^0.5.0` through `^0.10.0`). `genkit_a2ui` 0.6.0 sits on `a2ui_core` 0.7. That gap shapes the project layout, as you'll see below.

## How it works

The `genkit_a2ui` README describes the whole server integration as "a single model middleware". On every model call inside the agent's tool loop, `a2ui()`:

1. Injects the catalog and the Express contract into the system prompt.
2. Intercepts the model's streamed and final output.
3. Pulls out `<a2ui>` blocks written in Express. For example:

   ```text
   surface("tokyo-weather")
   root = Card(Column([title, refresh]))
   title = Text("## Weather in Tokyo")
   refresh = Button(Text("Refresh"), "primary", Event("refresh", {city: "Tokyo"}))
   ```

4. Compiles each block into A2UI v1.0 JSON with `a2ui_agent` and validates it against the catalog.
5. Emits the result as a Genkit `data` part tagged `application/a2ui+json`, with the message list under `data.messages` and the original Express source in `metadata.a2uiExpress`.

Some behavior that matters in practice:

- **Surface IDs belong to the model.** Rendering an ID again *replaces* that surface, because the middleware puts a `deleteSurface` before every `createSurface`. A block without `root` *updates* a live surface instead. That's why the client has to key surfaces by ID.
- **Parts can be partial.** An update can refer to a surface from an earlier turn, so the client must feed every message, in order, into one `MessageProcessor` per conversation.
- **Self-repair is on by default.** If a block doesn't compile, the middleware makes one follow-up model call with the error (at most 3 per model call and 30 seconds in total). Use `repair: false` while developing if you want to see the model's raw mistakes.
- **Actions come back as data.** A button press is sent as an A2UI `action` message. The middleware turns it into a line the model can read, such as `[UI action "refresh" from refreshBtn on surface tokyo-weather context={"city":"Tokyo"}]`.

## Server: one tool, one agent

Create a plain Dart package and add the dependencies:

```bash
dart pub add genkit:^1.0.3 genkit_a2ui:^0.6.0 genkit_google_genai:^1.2.0 \
  genkit_shelf:^1.0.3 schemantic:^1.0.0 shelf:^1.4.3 shelf_router:^1.1.5
dart pub add --dev build_runner schemantic_builder
```

Don't pin `build_runner` to the newest release. `schemantic_builder` 1.0.0 depends on `build ^4.0.4` and `build_runner` 2.17.x needs `build` 5.0.x, so the solver fails. Leaving it unpinned resolved `build_runner` 2.16.2 for me.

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

`bin/server.dart` exposes the agent over HTTP with Shelf:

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

Run `dart run build_runner build` to generate `agent.g.dart`, then `GEMINI_API_KEY=... dart run bin/server.dart`. You can also run it as `genkit start -- dart run bin/server.dart` to get the Genkit Developer UI, which lets you inspect traces and the surfaces the agent produces. `addAgent` mounts `getSnapshot` and `abort` only when the agent supports them. Snapshots need a session store, so a stateless agent gets only its turn route.

## Client: render surfaces, send actions back

The client does **not** depend on `genkit_a2ui`. It needs `genkit` (for `remoteAgent`) and the renderer:

```bash
flutter pub add genkit:^1.0.3 a2ui_flutter:^0.6.0 a2ui_core:^0.10.0 url_launcher:^6.3.3
```

The `genkit_a2ui` README asks you to copy two helpers into your app. `lib/a2ui_helpers.dart` below is a trimmed version. The README's copy also reads the pre-0.5 `envelopes` key and rewrites `@checks`-style keys for clients on `a2ui_core` 0.7. You can drop both with `a2ui_core` ≥ 0.8, which reads both key forms (changelog, #4037), and a 0.6 agent.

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

Two details are easy to miss. First, the client's catalog ID must match the server's. `basicCatalog()` from `a2ui_flutter` uses the same ID as the bundled `'basic'` catalog on the server (`https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`). A `createSurface` with an unknown ID is rejected with an `A2uiCatalogError`, so the surface never appears and nothing shows on screen. Second, `openUrl` must be passed in explicitly, because `a2ui_core` doesn't bundle `url_launcher`.

To check the client without a model, I fed it the messages that `genkit_a2ui` 0.6.0's own `A2uiStreamParser` compiles from an Express block (`Card` → `Column` → `Text` + `Button`). The surface rendered under `a2ui_flutter` 0.6.0 in a widget test. Tapping the button produced an `ActionMessage`, and `a2uiActionToMessage` wrapped it as `{"data":{"messages":[{"version":"1.0","action":{"name":"pickTime","surfaceId":"booking","sourceComponentId":"b1",...,"context":{"time":"7:30 PM"}}}]},"metadata":{"mimeType":"application/a2ui+json"}}`. That is the shape the middleware expects.

## Trade-offs and limitations

- **Keep server and client in separate packages.** Right now `genkit_a2ui` 0.6.0 requires `a2ui_core ^0.7.0` and `a2ui_flutter` 0.6.0 requires `^0.10.0`, so the two can't share a pubspec unless you pin `a2ui_flutter` back to 0.3.0. The README recommends a separate server package for exactly this reason. The JSON contract between the two is what stays stable.
- **Experimental APIs.** `defineAgent`, `InMemorySessionStore`, `remoteAgent` and `addAgent` all trigger `experimental_member_use`. The Genkit A2UI docs say the Agents API may break in minor releases. Pin exact versions and read the changelogs before you upgrade.
- **Material in Flutter 3.50.** The 3.50 `flutter create` template imports `package:material_ui`, but `a2ui_flutter` 0.6.0 still imports the bundled `package:flutter/material.dart`, which is now deprecated. I used the bundled library in the sample so the app and the renderer share one Material library, at the cost of one deprecation hint. Check the `material_ui` migration guide before you mix the two.
- **Generated UI is untrusted input.** The validator checks structure: component names, property types, references. It does not check values such as image URLs or Markdown. Sanitize props in custom components, restrict image origins with a CSP on the web, and keep secrets out of the data model, since bound values can come back in an action's `context`.
- **Use it where the UI is open-ended.** The A2UI launch post says generative UI isn't meant to replace deterministic screens like standard forms and navigation. Reach for it when the right layout depends on what the agent found.
- **Inputs need explicit bindings.** Form inputs don't send their values automatically. The model has to bind each input to a data-model path and echo that path in the submit button's event context. The injected instructions ask for this, but check it when a submit comes back with an empty `context`.

## Takeaways

- With Genkit Dart plus `genkit_a2ui`, adding generative UI to an agent takes one line: register `A2uiPlugin()` and add `a2ui()` to `use`. The model writes compact Express, and the middleware compiles, validates and repairs it into A2UI v1.0 JSON.
- On Flutter, use one `MessageProcessor` per conversation, keep surfaces keyed by ID, and send `ActionMessage`s back as the next turn.
- The protocol is at 1.0. The Dart packages are 0.x and release weekly. Isolate the server and the client, pin versions, and treat the agent APIs as a preview.

## References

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
