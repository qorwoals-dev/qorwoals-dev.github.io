---
title: "mediapipe_text 0.7 in Flutter: what the language detector's default threshold does, and summary streams that stop when you cancel"
tags: [flutter, mediapipe, on-device-ml, streams]
---

Detecting the language of a chat message, a review or a search query on the device is a small feature that shows up in many apps. It decides which keyboard hint to show, whether to offer "Translate", or which model to send text to next. Google's `mediapipe_text` package, published on pub.dev by the verified publisher `google.dev`, does this in Flutter with Google's MediaPipe runtime. The same package also runs a 200M-parameter summarizer and proofreader on the device.

Version 0.7.0 was published on 2026-12-17. Two changes in it affect app code directly:

- In browsers, `scoreThreshold: 0` (the default) no longer replaces the model's own threshold, so the language detector now returns only the likely languages on every platform. The changelog marks this as breaking.
- Cancelling a `summarizeStream` or `proofreadStream` subscription now asks the native runtime to stop generating. Before 0.7.0, cancelling stopped delivery but generation ran to the end.

This post tests both with `flutter test` on Linux x64, comparing 0.7.0 with 0.6.1: what the default threshold really is, what the detector says about short inputs, and how much faster a "new text replaces the old summary" pattern becomes.

## Background

`mediapipe_text` wraps Google's MediaPipe text tasks: `TextClassifier`, `TextEmbedder` (including EmbeddingGemma), `LanguageDetector`, `TextProofreader` and `TextSummarizer`. On Android, iOS, macOS, Linux and Windows it runs Google's native MediaPipe library through `dart:ffi`. A build hook downloads and bundles that library, so there are no per-platform plugin settings. In browsers it uses Google's `@mediapipe/tasks-text` JavaScript runtime. All text tasks run on the CPU. The README says the package reimplements nothing in Dart: "tokenization, prompts, label order, thresholds, normalization and quantization are Google's."

Each task runs on its own isolate and queues calls in order. This matters for cancellation later.

Besides the two changes above, 0.7.0 moves every `mediapipe_*` package to MediaPipe 1.4.0 (from 1.3.0) and adds `sentencePieceModelPath` to `TextEmbedderOptions` for bare `.tflite` models without tokenizer metadata.

## Setup

Everything below ran with Flutter 3.50.4 stable (Dart 3.14.4) on a 2-vCPU Linux x64 container. There were two projects, one locked to `mediapipe_text` 0.7.0 and one to 0.6.1 (with `mediapipe_core` at the same version). Models are bundled at build time. You list them in the pubspec and run `dart run mediapipe_core:bundle_models`, which downloads each model and checks its SHA-256:

```yaml
dependencies:
  flutter:
    sdk: flutter
  mediapipe_text: 0.7.0

flutter:
  assets:
    - assets/mediapipe/

hooks:
  user_defines:
    mediapipe_text:
      models: [language_detector, summarizer]
```

The language detector model is 315,294 bytes. The summarizer is 117,587,968 bytes, so think about app size before you bundle it.

In an app, `LanguageDetector.create(LanguageDetectorOptions(model: TextModels.languageDetector))` finds the bundled copy through the package's `ModelStore`, which stores models under a path from `path_provider`. Under `flutter test` there is no `path_provider` implementation (the first attempt failed with a `MissingPluginException` for `getApplicationSupportDirectory`). The store has a `@visibleForTesting` override for this, so the tests use the same `model:` code as the app:

```dart
import 'dart:io';

import 'package:flutter_test/flutter_test.dart';
import 'package:mediapipe_text/mediapipe_text.dart';

/// path_provider has no implementation under `flutter test`, so point the
/// model store at a temporary folder. It copies the bundled models there.
void useTemporaryModelCache() {
  TestWidgetsFlutterBinding.ensureInitialized();
  late Directory folder;
  setUpAll(() async {
    folder = await Directory.systemTemp.createTemp('mediapipe_models_');
    ModelStore.debugCacheDirectory = folder.path;
  });
  tearDownAll(() => folder.delete(recursive: true));
}
```

## Part 1: the language detector's threshold

### What "0" means

`LanguageDetectorOptions.scoreThreshold` defaults to `0`. You might read that as "no threshold, return every language". On native platforms it never meant that. MediaPipe's C++ conversion of the classifier options (identical in the `v1.4.0` tag and on `master`) only forwards the value when it is positive:

```cpp
if (options->score_threshold > 0) {
  options_proto.set_score_threshold(options->score_threshold);
}
```

When the proto has no threshold, the classification post-processing graph uses the threshold stored in the model's metadata. The language detector's metadata, read with the `tflite-support` metadata reader, contains a `ScoreThresholdingOptions` with `global_score_threshold: 0.3`. The packed `labels.txt` has 111 labels (110 languages plus `unknown`).

MediaPipe's JavaScript API works differently. It sets the threshold whenever the option is defined, zero included. `mediapipe_core` 0.6.1 always sent the threshold to the browser runtime, so with default options a browser got a threshold of 0 and every language back, while native platforms applied 0.3. In 0.7.0, `classifierSettingsJson` leaves out a threshold of zero or less, so browsers fall back to the model's 0.3 as well. The 0.6.1 doc comment in the Dart API ("every language, no threshold") was also wrong for native platforms. 0.7.0 rewrote it: a positive threshold replaces the model's, "so a small one lists more languages; zero or less keeps the model's, on every platform."

### Measuring it

This test runs a few inputs through four configurations:

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mediapipe_text/mediapipe_text.dart';

import 'model_cache.dart';

const samples = [
  'Hello, how are you today?',
  '오늘 meeting은 3시에 start합니다',
  'Let me check 회의실 schedule',
  'ok',
  'brb',
];

Future<void> show(String label, LanguageDetectorOptions options) async {
  final detector = await LanguageDetector.create(options);
  try {
    print('--- $label');
    for (final text in samples) {
      final result = await detector.detect(text);
      final shown = [
        for (final p in result.predictions.take(3))
          '${p.languageCode} ${p.probability.toStringAsFixed(3)}',
      ];
      print('${text.padRight(30)} ${result.predictions.length}: $shown');
    }
  } finally {
    await detector.dispose();
  }
}

void main() {
  useTemporaryModelCache();

  test('what scoreThreshold does', () async {
    const model = TextModels.languageDetector;
    await show('default', LanguageDetectorOptions(model: model));
    await show(
      'scoreThreshold: 0.1',
      LanguageDetectorOptions(model: model, scoreThreshold: 0.1),
    );
    await show(
      'scoreThreshold: 0.01',
      LanguageDetectorOptions(model: model, scoreThreshold: 0.01),
    );
    await show(
      'scoreThreshold: 0.01, categoryAllowlist: [ko, en]',
      LanguageDetectorOptions(
        model: model,
        scoreThreshold: 0.01,
        categoryAllowlist: ['ko', 'en'],
      ),
    );
  });
}
```

Output on 0.7.0 (the Korean lines are misaligned only because `padRight` counts UTF-16 code units, not display width):

```text
--- default
Hello, how are you today?      1: [en 1.000]
오늘 meeting은 3시에 start합니다       1: [ko 0.998]
Let me check 회의실 schedule      1: [en 0.814]
ok                             1: [hu 0.454]
brb                            0: []
--- scoreThreshold: 0.1
Hello, how are you today?      1: [en 1.000]
오늘 meeting은 3시에 start합니다       1: [ko 0.998]
Let me check 회의실 schedule      2: [en 0.814, ko 0.144]
ok                             1: [hu 0.454]
brb                            2: [de 0.284, en 0.202]
--- scoreThreshold: 0.01
Hello, how are you today?      1: [en 1.000]
오늘 meeting은 3시에 start합니다       1: [ko 0.998]
Let me check 회의실 schedule      3: [en 0.814, ko 0.144, de 0.015]
ok                             13: [hu 0.454, no 0.095, sv 0.067]
brb                            17: [de 0.284, en 0.202, sl 0.050]
--- scoreThreshold: 0.01, categoryAllowlist: [ko, en]
Hello, how are you today?      1: [en 1.000]
오늘 meeting은 3시에 start합니다       1: [ko 0.998]
Let me check 회의실 schedule      2: [en 0.814, ko 0.144]
ok                             1: [en 0.035]
brb                            1: [en 0.202]
```

The same test on 0.6.1 printed identical lines, so on native platforms nothing changed between the two versions. What it shows:

- **The default returns zero to three languages, not 111.** With a 0.3 cut-off and probabilities that add up to 1, at most three languages can pass. Often only one does. `brb` returned an **empty list**. Code like `result.predictions.first` throws a `StateError` on input like that.
- **Any positive threshold replaces the 0.3.** With `0.1`, the code-mixed sentence shows its second language (`ko 0.144`). With `0.01`, `ok` gets 13 candidates.
- **The allowlist filters after scoring and does not renormalize.** With `[ko, en]`, `ok` becomes `en 0.035`, a score far below anything you would trust. `Hello…` and `ok` look equally "detected" unless you also check the probability.

Google's language detector page (last updated 2026-12-18) has a Flutter options table that says the model's built-in threshold "is not applied" and that languages below about 0.3 "can still be dropped, even when scoreThreshold is lower (including the default 0)". That does not match these runs: with `0.01` and `0.1`, languages well below 0.3 are returned. The package's own 0.7.0 doc comments describe what the runs show.

### Short inputs are not language

A second run printed the default result and the top two of all 111 scores (with `scoreThreshold: 1e-9`) for short strings:

| Input | Default result | Top of all scores |
|---|---|---|
| `ok` | hu 0.454 | hu 0.454, no 0.095 |
| `123` | km 0.678 | km 0.678, my 0.224 |
| `...` | km 0.678 | km 0.678, my 0.224 |
| `😀` | te 0.405 | te 0.405, km 0.084 |
| `?` | te 0.405 | te 0.405, km 0.084 |
| `2027-01-01` | am 0.522 | am 0.522, da 0.074 |
| `brb` | (empty) | de 0.284, en 0.202 |
| `OMG` | (empty) | ig 0.158, ceb 0.065 |
| `Hola` | es 0.688 | es 0.688, haw 0.055 |
| `thanks` | en 0.705 | en 0.705, hi-Latn 0.072 |
| `감사합니다` | ko 1.000 | ko 1.000, ar 0.000 |

Digits, punctuation and an emoji get confident-looking scores for Khmer, Telugu or Amharic. `123` and `...` give exactly the same numbers, and so do `😀` and `?`. My reading is that the model has nothing useful to work with in these inputs. This is an observation from these runs, not documented behaviour. The model's 0.3 cut-off does not protect you here. If the result drives UI, add your own confidence rule and fall back to "unknown":

```dart
import 'package:mediapipe_text/mediapipe_text.dart';

/// The language of [text], or null when the detector is not confident.
/// 0.7 is this app's own cut-off, not a MediaPipe default.
Future<String?> likelyLanguage(LanguageDetector detector, String text) async {
  final predictions = (await detector.detect(text)).predictions;
  if (predictions.isEmpty) return null; // nothing reached the model's 0.3
  final top = predictions.first;
  return top.probability >= 0.7 ? top.languageCode : null;
}
```

A test with the 0.7.0 model confirms `'Danke schön'` → `de`, `'감사합니다'` → `ko`, and `null` for `ok`, `123` and `brb`. The 0.7 cut-off is an app decision. With it, `Hola` (0.688) also becomes `null`, which may or may not be what you want. Pick the cut-off from your own data.

If you ship the same detector on the web, 0.7.0 changes what it returns in browsers when you used the defaults: from all 111 languages to the same short list as native. Any browser code that read `predictions[1]` or relied on a fixed-length list needs checking. I did not run the browser path (see Limitations), so this part comes from the changelog and source only.

## Part 2: cancelling a summary stream

`TextSummarizer.summarizeStream` emits chunks as the model generates them. One subscription is allowed, and the stream starts on listen. In 0.6.1, cancelling stopped delivery, but Google's generation ran to the end. Because calls on a task run one at a time, the next call waited behind it. In 0.7.0, `cancelStream()` calls `MpTextSummarizerCancel` on the native handle.

This test summarizes once to get a baseline, then starts a stream and cancels it after the first chunk:

```dart
import 'dart:async';

import 'package:flutter_test/flutter_test.dart';
import 'package:mediapipe_text/mediapipe_text.dart';

import 'model_cache.dart';

const article =
    'The city council voted on Tuesday to extend the night bus network to '
    'three new districts starting in March. Officials said ridership on the '
    'existing night routes grew by a third last year, mostly among shift '
    'workers and students. The extension will cost about four million '
    'dollars a year, paid for by a small increase in parking fees downtown. '
    'Some council members argued the money should go to daytime routes, '
    'which are more crowded, but the measure passed by seven votes to two. '
    'The transit agency will publish the new timetables in February and '
    'plans to review the routes again after six months of service.';

void main() {
  useTemporaryModelCache();

  test('cancel a summary stream after the first chunk', () async {
    final task = await TextSummarizer.create(
      TextSummarizerOptions(model: TextModels.summarizer),
    );
    try {
      final full = Stopwatch()..start();
      final summary = (await task.summarize(article)).summary ?? '';
      print('full summary: ${full.elapsedMilliseconds} ms, '
          '${summary.length} chars');

      final firstChunk = Completer<void>();
      final stream = Stopwatch()..start();
      final subscription = task.summarizeStream(article).listen((update) {
        if (update.chunk != null && !firstChunk.isCompleted) {
          firstChunk.complete();
        }
      });
      await firstChunk.future;
      print('first chunk: ${stream.elapsedMilliseconds} ms');

      final cancel = Stopwatch()..start();
      await subscription.cancel();
      print('cancel() returned after ${cancel.elapsedMilliseconds} ms');
    } finally {
      await task.dispose();
    }
  }, timeout: const Timeout(Duration(minutes: 5)));
}
```

Three runs per version (the full summary was 533 characters each time):

| | full `summarize()` | first chunk | `await subscription.cancel()` |
|---|---|---|---|
| 0.7.0 | 1,154–2,966 ms | 123–170 ms | **6–19 ms** |
| 0.6.1 | 1,223–1,397 ms | 103–129 ms | **929–1,193 ms** |

On 0.6.1, `cancel()` took about as long as the rest of the summary, because it waited for generation to finish. On 0.7.0 it returned almost at once, and a `summarize()` call right after a cancel completed normally in 178–212 ms in two separate runs, so the task stays usable.

### The pattern that benefits: restart on new input

This matters most when every new input replaces the previous request. Examples are summarizing a draft as the user edits it, or summarizing the item the user just scrolled to:

```dart
import 'dart:async';

import 'package:mediapipe_text/mediapipe_text.dart';

/// Keeps one summary stream running: a new request cancels the old one.
class LiveSummary {
  LiveSummary(this._task);

  final TextSummarizer _task;
  StreamSubscription<TextSummarizerUpdate>? _current;

  /// Starts summarizing [text]; [onText] receives the summary so far.
  Future<void> restart(String text, void Function(String) onText) async {
    await _current?.cancel(); // 0.7.0: asks MediaPipe to stop generating
    final buffer = StringBuffer();
    _current = _task.summarizeStream(text).listen((update) {
      if (update.chunk case final chunk?) {
        buffer.write(chunk);
        onText(buffer.toString());
      }
    });
  }

  Future<void> close() async {
    await _current?.cancel();
    _current = null;
  }
}
```

A test started one summary, waited for its first chunk, then called `restart` with a slightly longer text and measured how long the new summary took to produce its first text:

| | `restart()` returned | new summary's first text |
|---|---|---|
| 0.7.0 | 6–10 ms | 101–187 ms |
| 0.6.1 | 923–1,165 ms | 1,055–1,304 ms |

With 0.6.1, every abandoned summary cost the user roughly a full generation. With 0.7.0 the cost is close to zero. The same applies to `TextProofreader.proofreadStream`, which got the same change, but I only measured the summarizer. Cancelling also matters in `dispose()` of a `State` or controller. Without it, a user who leaves the screen still pays for the CPU work.

## A note on thread counts

0.6.0 (2026-12-04) added `cpuNumThreads` to every task's options and started choosing a thread count itself for Text Embedder and Text Classifier. 0.6.1 (2026-12-10) went back to Google's default when the option is null. According to the changelog, that means one thread on macOS, Linux and Windows for Text Embedder and Text Classifier, and half the cores (1 to 4) on Android and iOS. Language Detector, Proofreader and Summarizer always used Google's default. 0.7.0 keeps the 0.6.1 behaviour. If you measured desktop performance on 0.6.0, measure again. Comments in `mediapipe_core`'s source say more threads made the language detector's tiny model slower. I did not benchmark thread counts here.

## Limitations

- **Everything ran under `flutter test` on Linux x64** (2 vCPUs). Nothing ran on Android, iOS or in a browser. Timings will differ on phones. The comparison between versions is the point, not the absolute numbers.
- **The browser threshold change was not executed.** A Chrome run under `flutter test --platform chrome` (with the web plugin registered by hand) hit the 3-minute test timeout in this sandbox, and I did not find out where it stalled. The browser behaviour comes from the changelog, the 0.6.1 and 0.7.0 `classifierSettingsJson` source, and MediaPipe's `classifier_options.ts`.
- **A `modelPath` needs the right file name.** Before switching the tests to `ModelStore`, I passed the summarizer by its bundled file name, which is its SHA-256 with no extension. `create` failed with `TaskException(13): Failed to create engine.` The same bytes named `summarizer.litertlm` worked. The model store keeps "the model's original name (MediaPipe can depend on its extension)", so `model:` avoids this. The runtime also wrote an `.xnnpack_cache` file next to the model, which `cacheDirectory` controls.
- **Proofreader and Summarizer are not available in browsers**, and `queryTextSummarizerCapabilities()` reports that.

## Takeaways

- `scoreThreshold: 0` means "use the model's threshold" (0.3 for the language detector) on native platforms, and from 0.7.0 in browsers too. Expect zero to three results, and handle the empty list.
- Pass a small positive threshold, such as 0.1, when you want secondary languages in code-mixed text. An allowlist does not renormalize scores.
- Don't trust the detector on very short or non-letter input. Add your own confidence rule.
- Upgrade to 0.7.0 if you cancel summary or proofread streams. In these runs, cancel went from about a second to about 10 ms, and the next request no longer waits for a summary nobody will read.
- Check browser code that expected the long prediction list from 0.6.x.

## References

- mediapipe_text changelog (0.7.0, 0.6.1, 0.6.0): https://pub.dev/packages/mediapipe_text/changelog
- mediapipe_text package page and README: https://pub.dev/packages/mediapipe_text
- mediapipe_core package (ModelStore, classifier settings, bundle_models): https://pub.dev/packages/mediapipe_core
- MediaPipe Language Detector guide (options tables, 110 languages, 315 KB model): https://developers.google.com/edge/mediapipe/solutions/text/language_detector
- MediaPipe `classifier_options.cc` at v1.4.0 (threshold forwarded only when > 0): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/cc/components/processors/classifier_options.cc
- MediaPipe `classification_postprocessing_graph.cc` at v1.4.0 (metadata threshold unless one is set): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/cc/components/processors/classification_postprocessing_graph.cc
- MediaPipe web `classifier_options.ts` at v1.4.0 (threshold set whenever defined): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/web/components/processors/classifier_options.ts
- Language detector model repository (the package pins a fixed revision): https://huggingface.co/litert-community/MediaPipe-LanguageDetector
