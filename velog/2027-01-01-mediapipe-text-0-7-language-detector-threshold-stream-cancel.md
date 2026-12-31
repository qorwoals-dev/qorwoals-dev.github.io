---
title: "Flutter에서 mediapipe_text 0.7 쓰기: 언어 감지기의 기본 임계값이 실제로 하는 일, 그리고 취소하면 진짜 멈추는 요약 스트림"
tags: [flutter, mediapipe, on-device-ml, streams]
english_post: /blog/mediapipe-text-0-7-language-detector-threshold-stream-cancel/
---

채팅 메시지, 리뷰, 검색어의 언어를 기기 안에서 알아내는 기능은 작지만 여러 앱에 들어갑니다. 어떤 키보드 힌트를 보여 줄지, "번역" 버튼을 띄울지, 다음에 어떤 모델로 텍스트를 넘길지가 여기서 정해집니다. pub.dev의 인증 퍼블리셔 `google.dev`가 배포하는 `mediapipe_text` 패키지는 Google의 MediaPipe 런타임으로 이 일을 Flutter에서 해 줍니다. 같은 패키지로 200M 파라미터 요약 모델과 교정 모델도 기기에서 돌릴 수 있습니다.

0.7.0은 2026-12-17에 나왔습니다. 그중 앱 코드에 바로 영향을 주는 변경은 두 가지입니다.

- 브라우저에서 `scoreThreshold: 0`(기본값)이 더 이상 모델 자체의 임계값을 덮어쓰지 않습니다. 그래서 이제 언어 감지기는 모든 플랫폼에서 가능성 높은 언어만 돌려줍니다. changelog는 이 변경을 breaking으로 표시합니다.
- `summarizeStream`이나 `proofreadStream` 구독을 취소하면 이제 네이티브 런타임에 생성을 멈추라고 요청합니다. 0.7.0 전에는 취소해도 전달만 멈췄고, 생성은 끝까지 계속됐습니다.

이 글에서는 Linux x64에서 `flutter test`로 0.7.0과 0.6.1을 비교하며 두 변경을 직접 확인합니다. 기본 임계값의 실제 값, 짧은 입력에 대한 감지 결과, 그리고 "새 입력이 들어오면 이전 요약을 버리는" 패턴이 얼마나 빨라지는지를 봅니다.

## 배경

`mediapipe_text`는 Google MediaPipe의 텍스트 태스크를 감싼 패키지입니다. `TextClassifier`, `TextEmbedder`(EmbeddingGemma 포함), `LanguageDetector`, `TextProofreader`, `TextSummarizer`를 제공합니다. Android, iOS, macOS, Linux, Windows에서는 `dart:ffi`로 Google의 네이티브 MediaPipe 라이브러리를 호출합니다. 이 라이브러리는 빌드 훅이 내려받아 번들하므로 플랫폼별 플러그인 설정이 따로 없습니다. 브라우저에서는 Google의 `@mediapipe/tasks-text` JavaScript 런타임을 씁니다. 텍스트 태스크는 모두 CPU에서 돌아갑니다. README에 따르면 이 패키지는 Dart로 다시 구현한 부분이 없습니다. 원문 표현으로 "tokenization, prompts, label order, thresholds, normalization and quantization are Google's."입니다.

태스크마다 자기 isolate에서 돌고, 호출은 들어온 순서대로 큐에 쌓여 하나씩 처리됩니다. 뒤에서 볼 취소 동작과 직접 관련된 성질입니다.

위 두 변경 말고도 0.7.0은 모든 `mediapipe_*` 패키지를 MediaPipe 1.3.0에서 1.4.0으로 올렸고, 토크나이저 메타데이터가 없는 `.tflite` 모델용으로 `TextEmbedderOptions`에 `sentencePieceModelPath`를 추가했습니다.

## 준비

아래 결과는 모두 2-vCPU Linux x64 컨테이너에서 Flutter 3.50.4 stable(Dart 3.14.4)로 얻었습니다. 프로젝트는 두 개로, 하나는 `mediapipe_text` 0.7.0, 다른 하나는 0.6.1에 고정했습니다(`mediapipe_core`도 같은 버전). 모델은 빌드할 때 번들합니다. pubspec에 모델 이름을 적고 `dart run mediapipe_core:bundle_models`를 실행하면 모델마다 내려받아 SHA-256을 검사합니다.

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

언어 감지 모델은 315,294바이트입니다. 요약 모델은 117,587,968바이트라서 번들하기 전에 앱 크기를 먼저 따져 봐야 합니다.

앱에서는 `LanguageDetector.create(LanguageDetectorOptions(model: TextModels.languageDetector))`가 패키지의 `ModelStore`를 통해 번들된 모델을 찾습니다. `ModelStore`는 `path_provider`가 알려 주는 경로에 모델을 둡니다. 그런데 `flutter test`에는 `path_provider` 구현이 없습니다. 처음 실행했을 때 `getApplicationSupportDirectory`에 대한 `MissingPluginException`으로 실패했습니다. 이럴 때 쓰라고 store에 `@visibleForTesting` 오버라이드가 있어서, 테스트에서도 앱과 똑같이 `model:`을 쓸 수 있습니다.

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

## 1부: 언어 감지기의 임계값

### "0"의 진짜 의미

`LanguageDetectorOptions.scoreThreshold`의 기본값은 `0`입니다. 보통은 "임계값 없음, 모든 언어 반환"으로 읽게 됩니다. 하지만 네이티브 플랫폼에서는 처음부터 그런 뜻이 아니었습니다. MediaPipe C++에서 분류기 옵션을 변환하는 코드(`v1.4.0` 태그와 `master`가 동일)는 값이 양수일 때만 임계값을 넘깁니다.

```cpp
if (options->score_threshold > 0) {
  options_proto.set_score_threshold(options->score_threshold);
}
```

proto에 임계값이 없으면 분류 후처리 그래프가 모델 메타데이터에 저장된 임계값을 씁니다. `tflite-support`의 메타데이터 리더로 언어 감지 모델을 열어 보면 `ScoreThresholdingOptions`에 `global_score_threshold: 0.3`이 들어 있습니다. 함께 패킹된 `labels.txt`에는 라벨이 111개 있습니다(언어 110개와 `unknown`).

MediaPipe JavaScript API는 다르게 동작합니다. 옵션이 정의되어 있기만 하면 0이어도 임계값을 설정합니다. `mediapipe_core` 0.6.1은 브라우저 런타임에 임계값을 항상 보냈습니다. 그래서 기본 옵션이면 브라우저는 임계값 0으로 모든 언어를 돌려줬고, 네이티브는 0.3을 적용했습니다. 0.7.0의 `classifierSettingsJson`은 0 이하인 임계값을 아예 보내지 않으므로 브라우저도 모델의 0.3으로 돌아갑니다. 덧붙이면 0.6.1 Dart API의 doc comment("every language, no threshold")는 네이티브 플랫폼에서도 틀린 설명이었습니다. 0.7.0은 이 설명을 고쳐서, 양수 임계값은 모델 값을 대체하고 "so a small one lists more languages; zero or less keeps the model's, on every platform."이라고 적었습니다.

### 직접 재 보기

다음 테스트는 입력 몇 개를 네 가지 설정으로 돌립니다.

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

0.7.0에서의 출력입니다. 한국어 줄의 정렬이 어긋난 것은 `padRight`가 화면 폭이 아니라 UTF-16 코드 유닛 수를 세기 때문입니다.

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

0.6.1에서도 같은 테스트가 완전히 같은 줄을 출력했습니다. 네이티브 플랫폼에서는 두 버전 사이에 바뀐 것이 없다는 뜻입니다. 결과에서 알 수 있는 점은 다음과 같습니다.

- **기본 설정은 111개가 아니라 0~3개 언어를 돌려줍니다.** 컷오프가 0.3이고 확률의 합이 1이므로 통과할 수 있는 언어는 최대 셋이고, 보통은 하나뿐입니다. `brb`는 **빈 리스트**가 나왔습니다. 이런 입력에서 `result.predictions.first` 같은 코드는 `StateError`를 던집니다.
- **양수 임계값은 무엇이든 0.3을 대체합니다.** `0.1`이면 코드 믹싱 문장에서 두 번째 언어(`ko 0.144`)까지 보입니다. `0.01`이면 `ok`의 후보가 13개가 됩니다.
- **allowlist는 점수를 매긴 뒤에 거르기만 하고 재정규화는 하지 않습니다.** `[ko, en]`으로 거르면 `ok`는 `en 0.035`가 됩니다. 믿기 어려운 점수입니다. 확률을 같이 보지 않으면 `Hello…`와 `ok`가 똑같이 "감지된" 것처럼 보입니다.

Google의 Language Detector 문서(2026-12-18 업데이트)에 있는 Flutter 옵션 표에는 모델 내장 임계값이 "is not applied"이고, 약 0.3 미만인 언어는 "can still be dropped, even when scoreThreshold is lower (including the default 0)"라고 적혀 있습니다. 이번 실행 결과와는 맞지 않습니다. `0.01`과 `0.1`에서는 0.3보다 훨씬 낮은 언어도 나왔습니다. 실행 결과와 맞는 설명은 패키지 0.7.0의 doc comment 쪽입니다.

### 짧은 입력은 언어가 아니다

두 번째 실행에서는 짧은 문자열마다 기본 결과와, `scoreThreshold: 1e-9`로 얻은 전체 111개 점수 중 상위 2개를 찍었습니다.

| 입력 | 기본 결과 | 전체 점수 상위 |
|---|---|---|
| `ok` | hu 0.454 | hu 0.454, no 0.095 |
| `123` | km 0.678 | km 0.678, my 0.224 |
| `...` | km 0.678 | km 0.678, my 0.224 |
| `😀` | te 0.405 | te 0.405, km 0.084 |
| `?` | te 0.405 | te 0.405, km 0.084 |
| `2027-01-01` | am 0.522 | am 0.522, da 0.074 |
| `brb` | (빈 결과) | de 0.284, en 0.202 |
| `OMG` | (빈 결과) | ig 0.158, ceb 0.065 |
| `Hola` | es 0.688 | es 0.688, haw 0.055 |
| `thanks` | en 0.705 | en 0.705, hi-Latn 0.072 |
| `감사합니다` | ko 1.000 | ko 1.000, ar 0.000 |

숫자, 문장부호, 이모지에도 크메르어, 텔루구어, 암하라어가 그럴듯한 점수로 나옵니다. `123`과 `...`의 점수가 완전히 같고, `😀`와 `?`도 같습니다. 제 해석으로는 이런 입력에서 모델이 쓸 만한 정보를 얻지 못하는 것 같습니다. 문서에 나온 동작이 아니라 이번 실행에서 관찰한 것입니다. 모델의 0.3 컷오프는 이런 경우를 막아 주지 못합니다. 결과가 UI를 바꾼다면 직접 신뢰도 기준을 두고, 기준에 못 미치면 "알 수 없음"으로 처리하세요.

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

0.7.0 모델로 돌린 테스트에서 `'Danke schön'`은 `de`, `'감사합니다'`는 `ko`가 나왔고, `ok`, `123`, `brb`는 `null`이었습니다. 0.7이라는 기준은 앱이 정하는 값입니다. 이 기준이면 `Hola`(0.688)도 `null`이 되는데, 원하는 결과인지는 앱마다 다릅니다. 기준값은 자기 데이터로 정하세요.

같은 감지기를 웹에서도 쓰고 있었다면, 기본 옵션 기준으로 0.7.0부터 브라우저 결과가 111개 전체에서 네이티브와 같은 짧은 리스트로 바뀝니다. 브라우저 코드에서 `predictions[1]`을 읽거나 리스트 길이가 고정이라고 가정했다면 확인이 필요합니다. 브라우저 경로는 직접 실행하지 못했으므로(한계 참고) 이 부분은 changelog와 소스만 근거로 합니다.

## 2부: 요약 스트림 취소

`TextSummarizer.summarizeStream`은 모델이 생성하는 대로 청크를 내보냅니다. 구독은 하나만 허용되고, listen해야 스트림이 시작됩니다. 0.6.1에서는 취소해도 전달만 멈추고 Google 쪽 생성은 끝까지 진행됐습니다. 한 태스크의 호출은 하나씩 처리되므로 다음 호출은 그 뒤에서 기다려야 했습니다. 0.7.0에서는 `cancelStream()`이 네이티브 핸들에 `MpTextSummarizerCancel`을 호출합니다.

다음 테스트는 먼저 한 번 요약해서 기준 시간을 재고, 그다음 스트림을 시작해 첫 청크가 오면 취소합니다.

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

버전마다 세 번씩 실행한 결과입니다(전체 요약은 매번 533자).

| | 전체 `summarize()` | 첫 청크 | `await subscription.cancel()` |
|---|---|---|---|
| 0.7.0 | 1,154–2,966 ms | 123–170 ms | **6–19 ms** |
| 0.6.1 | 1,223–1,397 ms | 103–129 ms | **929–1,193 ms** |

0.6.1에서는 `cancel()`이 남은 요약을 다 만드는 만큼 걸렸습니다. 생성이 끝날 때까지 기다렸기 때문입니다. 0.7.0에서는 거의 바로 반환됐습니다. 따로 돌린 두 번의 실행에서 취소 직후 호출한 `summarize()`도 178–212 ms 만에 정상적으로 끝났으니, 취소 뒤에도 태스크를 계속 쓸 수 있습니다.

### 효과가 큰 패턴: 새 입력이 오면 다시 시작하기

새 입력이 이전 요청을 대체하는 경우에 이 변경이 가장 크게 체감됩니다. 사용자가 고치고 있는 초안을 요약하거나, 방금 스크롤해서 보고 있는 항목을 요약하는 경우가 그렇습니다.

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

테스트에서는 요약 하나를 시작해 첫 청크를 받은 뒤, 조금 더 긴 텍스트로 `restart`를 호출하고 새 요약의 첫 텍스트가 나오기까지 걸린 시간을 쟀습니다.

| | `restart()` 반환 | 새 요약의 첫 텍스트 |
|---|---|---|
| 0.7.0 | 6–10 ms | 101–187 ms |
| 0.6.1 | 923–1,165 ms | 1,055–1,304 ms |

0.6.1에서는 버려진 요약 하나마다 사용자가 생성 한 번만큼을 기다려야 했습니다. 0.7.0에서는 그 비용이 거의 없습니다. `TextProofreader.proofreadStream`도 같은 변경을 받았지만, 측정은 요약 모델로만 했습니다. 취소는 `State`나 컨트롤러의 `dispose()`에서도 중요합니다. 취소하지 않으면 사용자가 화면을 떠난 뒤에도 CPU 작업 비용은 계속 나갑니다.

## 스레드 수에 대한 메모

0.6.0(2026-12-04)은 모든 태스크 옵션에 `cpuNumThreads`를 추가했고, Text Embedder와 Text Classifier의 스레드 수를 패키지가 직접 고르기 시작했습니다. 0.6.1(2026-12-10)은 옵션이 null이면 다시 Google 기본값을 따르도록 되돌렸습니다. changelog에 따르면 Text Embedder와 Text Classifier는 macOS, Linux, Windows에서 스레드 하나, Android와 iOS에서는 코어 수의 절반(1~4)을 씁니다. Language Detector, Proofreader, Summarizer는 처음부터 Google 기본값을 썼습니다. 0.7.0도 0.6.1의 동작을 유지합니다. 0.6.0에서 데스크톱 성능을 쟀다면 다시 재 보세요. `mediapipe_core` 소스의 주석에는 스레드를 늘리면 언어 감지기의 작은 모델이 오히려 느려졌다고 적혀 있습니다. 스레드 수 벤치마크는 이번에 하지 않았습니다.

## 한계

- **모든 실행은 Linux x64(2 vCPU)의 `flutter test`에서 했습니다.** Android, iOS, 브라우저에서는 돌리지 않았습니다. 휴대폰에서는 시간이 달라집니다. 봐야 할 것은 절대 수치가 아니라 버전 간 차이입니다.
- **브라우저 임계값 변경은 실행으로 확인하지 못했습니다.** `flutter test --platform chrome`(웹 플러그인을 직접 등록)으로 Chrome에서 돌려 봤지만 이 샌드박스에서는 3분 테스트 타임아웃에 걸렸고, 어디서 멈췄는지는 찾지 못했습니다. 브라우저 동작은 changelog, 0.6.1과 0.7.0의 `classifierSettingsJson` 소스, MediaPipe의 `classifier_options.ts`를 근거로 했습니다.
- **`modelPath`를 쓰면 파일 이름이 중요합니다.** 테스트를 `ModelStore`로 바꾸기 전에는 요약 모델을 번들된 파일 이름, 즉 확장자 없는 SHA-256 이름으로 넘겼습니다. 그러자 `create`가 `TaskException(13): Failed to create engine.`으로 실패했습니다. 같은 파일을 `summarizer.litertlm`이라는 이름으로 넘기니 동작했습니다. model store는 "the model's original name (MediaPipe can depend on its extension)"을 유지하므로 `model:`을 쓰면 이 문제를 피할 수 있습니다. 런타임은 모델 옆에 `.xnnpack_cache` 파일도 만들었는데, 이 위치는 `cacheDirectory`로 바꿀 수 있습니다.
- **Proofreader와 Summarizer는 브라우저에서 쓸 수 없고**, `queryTextSummarizerCapabilities()`도 그렇게 알려 줍니다.

## 정리

- `scoreThreshold: 0`은 네이티브 플랫폼에서 "모델의 임계값을 쓴다"(언어 감지기는 0.3)는 뜻이고, 0.7.0부터는 브라우저에서도 그렇습니다. 결과는 0~3개라고 보고, 빈 리스트를 처리하세요.
- 코드 믹싱 텍스트에서 두 번째 언어까지 보고 싶다면 0.1 정도의 작은 양수 임계값을 주세요. allowlist는 점수를 재정규화하지 않습니다.
- 아주 짧거나 글자가 아닌 입력에서는 감지 결과를 믿지 말고, 직접 신뢰도 기준을 두세요.
- 요약이나 교정 스트림을 취소하는 코드가 있다면 0.7.0으로 올리세요. 이번 실행에서 취소 시간이 약 1초에서 약 10 ms로 줄었고, 다음 요청이 아무도 읽지 않을 요약을 기다리지 않게 됐습니다.
- 0.6.x의 긴 예측 리스트를 전제로 한 브라우저 코드가 있는지 확인하세요.

## 참고 자료

- mediapipe_text changelog (0.7.0, 0.6.1, 0.6.0): https://pub.dev/packages/mediapipe_text/changelog
- mediapipe_text 패키지 페이지와 README: https://pub.dev/packages/mediapipe_text
- mediapipe_core 패키지 (ModelStore, 분류기 설정, bundle_models): https://pub.dev/packages/mediapipe_core
- MediaPipe Language Detector 가이드 (옵션 표, 110개 언어, 315 KB 모델): https://developers.google.com/edge/mediapipe/solutions/text/language_detector
- MediaPipe v1.4.0 `classifier_options.cc` (임계값이 0보다 클 때만 전달): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/cc/components/processors/classifier_options.cc
- MediaPipe v1.4.0 `classification_postprocessing_graph.cc` (설정된 임계값이 없으면 메타데이터 임계값 사용): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/cc/components/processors/classification_postprocessing_graph.cc
- MediaPipe v1.4.0 웹 `classifier_options.ts` (값이 정의되어 있으면 항상 임계값 설정): https://raw.githubusercontent.com/google-ai-edge/mediapipe/v1.4.0/mediapipe/tasks/web/components/processors/classifier_options.ts
- 언어 감지 모델 저장소 (패키지는 고정 리비전을 사용): https://huggingface.co/litert-community/MediaPipe-LanguageDetector
