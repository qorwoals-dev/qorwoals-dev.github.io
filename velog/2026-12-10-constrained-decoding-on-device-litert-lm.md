---
title: "온디바이스 constrained decoding: LiteRT-LM으로 작은 LLM에서 항상 유효한 JSON 받기"
tags: [ml, litert-lm, structured-output, on-device]
english_post: /blog/constrained-decoding-on-device-litert-lm/
---

메모를 할 일로 바꾸거나 영수증에서 항목을 뽑아내는 식으로, 앱이 온디바이스 LLM을 실제 기능 뒤에 붙이는 순간 출력은 더 이상 사람이 읽는 글이 아니다. 코드가 파싱하는 데이터가 된다. 그런데 작은 모델은 "JSON으로만 답해"라고 해도 가끔 답을 Markdown 펜스로 감싸고, 키 이름을 마음대로 바꾸고, 앞에 친절한 문장을 하나 붙인다. 그러면 `json.loads`가 예외를 던지고 기능이 멈춘다.

*Constrained decoding*(structured output, constrained sampling이라고도 부른다)은 이 문제 중 문법 쪽 절반을 근본에서 막는다. 모델이 토큰을 하나 고르기 직전에, 런타임이 JSON Schema나 정규식 같은 문법을 깨뜨릴 토큰을 전부 후보에서 지운다. 잘못된 토큰은 애초에 선택지에 없으니 출력이 틀릴 수가 없다.

Google의 온디바이스 LLM 런타임인 [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM)은 이 기능을 [LLGuidance](https://github.com/guidance-ai/llguidance) 라이브러리를 통해 C++, Python, Kotlin API로 제공한다. 이 글에서는 토큰 마스킹이 어떻게 동작하는지 실제 마스크를 출력하는 데모로 살펴보고, LiteRT-LM 0.20.1과 0.6B 파라미터 모델을 노트북 CPU에서 돌려 직접 써 본다. 마지막에는 직접 부딪힌 한계를 정리하는데, 그중에는 "thinking" 모델과 관련해 꼭 알아 둘 상호작용도 하나 있다.

## 배경: 프롬프트만으로는 부족한 이유

LLM은 토큰을 하나씩 생성한다. 매 단계마다 모델은 어휘(vocabulary)의 모든 토큰에 대해 *logit*(점수)을 내놓는다. Qwen3라면 약 15만 개다. 샘플러는 이 점수를 확률로 바꿔 토큰 하나를 고른다. 이 루프 어디에도 JSON을 아는 부분은 없다. 프롬프트는 유효한 JSON이 나올 *가능성*을 높일 뿐, 잘못된 JSON을 *불가능하게* 만들지는 못한다.

Constrained decoding은 이 루프에 한 단계를 추가한다.

1. 평소처럼 logit을 계산한다.
2. 지금까지 생성한 내용을 기준으로, 다음에 어떤 토큰이 허용되는지 제약(constraint)에 묻는다.
3. 허용되지 않는 토큰의 logit을 음의 무한대로 만들어 확률을 0으로 만든다.
4. 남은 토큰 중에서 샘플링하고, 어떤 토큰이 선택됐는지 제약에 알려 상태를 한 칸 전진시킨다.

어려운 건 2단계다. 문법은 *문자* 단위로 정의되지만, 모델은 `":"`나 `_days` 같은 여러 글자짜리 *토큰*을 내놓는다. 마스크를 만들려면 큰 어휘의 모든 토큰에 대해, 그 토큰의 바이트를 이어 붙여도 출력이 여전히 문법이 받아들이는 문자열의 유효한 접두사인지 확인해야 한다. 그것도 디코딩 단계마다 빠르게 해야 한다.

## LLGuidance가 마스크를 계산하는 방법

LLGuidance는 LiteRT-LM이 정규식, JSON Schema, Lark 문법 제약에 쓰는 엔진이다. [README](https://github.com/guidance-ai/llguidance/tree/v1.9.1)에 따르면 접근 방식은 이렇다.

- 문법은 **Earley 파서**로 파싱한다. 그래서 완전한 문맥 자유 문법을 지원한다. 그 아래에는 **정규식의 도함수(derivatives of regular expressions)로 만든 렉서**가 있다.
- 마스크는 **전체 토큰으로 만든 prefix tree(trie)**를 순회하며 계산한다. 접두사가 같은 토큰끼리는 작업을 공유한다. `"pri`가 이미 무효라면 trie에서 그 아래에 있는 토큰은 볼 필요도 없다.
- README는 일반적인 JSON 스키마 문법 기준으로 비용을 "128k 토큰 토크나이저에서 단일 코어 CPU 시간 약 50μs"로 제시한다. 전형적인 JSON 스키마에서 마스크를 전부 계산하면 약 1.5ms가 걸리지만, 보통은 "slicer"라는 최적화가 적용된다고 한다. README가 2.5M 토큰, 1만 개 스키마로 설명하는 JSON Schema Bench에서 평균은 50μs 미만이었고, 1ms를 넘는 마스크는 1% 미만이었다.
- "의미 있는 시작 비용이 없다"고도 주장한다. 다른 일부 방식은 오토마톤의 모든 상태에 대한 마스크를 미리 계산해 둔다.

같은 README에는 llama.cpp, vLLM, SGLang, Chromium, 그리고 OpenAI Structured Outputs(JSON Schema 한정) 통합이 나열되어 있다. LiteRT-LM은 그 목록에 없지만, LiteRT-LM의 [constrained decoding 가이드](https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md)는 LLGuidance를 두 가지 constraint provider 중 하나로 명시한다.

### 마스크를 직접 들여다보기

마스크는 글로 읽는 것보다 직접 출력해 보는 편이 훨씬 와닿는다. LLGuidance에는 Python 바인딩이 있다. 아래 스크립트는 작은 JSON Schema로 matcher를 만들고, Qwen3의 Hugging Face 토크나이저를 써서 유효한 답을 토큰 단위로 따라가며 단계마다 약 15만 개 토큰 중 몇 개가 허용되는지 출력한다. 모델 가중치가 필요 없고 CPU에서 돈다.

```python
# Tested with Python 3.13, llguidance 1.9.1, transformers 5.27.0, numpy
# pip install llguidance==1.9.1 transformers==5.27.0 numpy
import numpy as np
import llguidance
import llguidance.hf
from llguidance.numpy import allocate_token_bitmask, fill_next_token_bitmask
from transformers import AutoTokenizer

hf_tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-0.6B")
tokenizer = llguidance.hf.from_tokenizer(hf_tok)

schema = {
    "type": "object",
    "properties": {
        "priority": {"type": "string", "enum": ["low", "medium", "high"]},
        "due_in_days": {"type": "integer", "minimum": 0},
    },
    "required": ["priority", "due_in_days"],
    "additionalProperties": False,
}
grammar = llguidance.LLMatcher.grammar_from_json_schema(
    schema, defaults={"whitespace_flexible": False}
)
matcher = llguidance.LLMatcher(tokenizer, grammar)
assert not matcher.is_error(), matcher.get_error()

vocab = tokenizer.vocab_size
bitmask = allocate_token_bitmask(1, vocab)

def allowed_ids():
    fill_next_token_bitmask(matcher, bitmask)
    bits = np.unpackbits(bitmask.view(np.uint8), bitorder="little")[:vocab]
    return np.flatnonzero(bits)

# Step 0: what may the model emit first?
first = allowed_ids()
fence = hf_tok.encode("```")[0]
print(f"vocab={vocab}, allowed at step 0={len(first)}, '```' allowed? {fence in first}")

# Walk a valid answer token by token.
answer = '{"priority":"high","due_in_days":3}'
for tid in hf_tok.encode(answer):
    ids = allowed_ids()
    print(f"{hf_tok.decode([tid])!r:>14}  allowed={len(ids):>6}  ok={tid in ids}")
    assert matcher.consume_token(tid)

print("accepting:", matcher.is_accepting())
```

출력:

```text
vocab=151669, allowed at step 0=1, '```' allowed? False
          '{"'  allowed=     1  ok=True
    'priority'  allowed=     1  ok=True
         '":"'  allowed=     3  ok=True
        'high'  allowed=    11  ok=True
         '","'  allowed=     1  ok=True
         'due'  allowed=     1  ok=True
         '_in'  allowed=     1  ok=True
       '_days'  allowed=     1  ok=True
          '":'  allowed=     1  ok=True
           '3'  allowed=    10  ok=True
           '}'  allowed=    11  ok=True
accepting: True
```

눈여겨볼 점이 몇 가지 있다.

- **Markdown 펜스는 아예 불가능하다.** 0단계에서 151,669개 중 허용되는 토큰은 딱 하나다. 작은 모델이 즐겨 내놓는 펜스는 시작조차 못 한다.
- **구조 대부분이 강제된다.** 필수 키와 공백 없는 형식이면, 모델이 실제로 뭔가를 고르기도 전에 문법이 `{"priority":"`를 확정한다. `matcher.compute_ff_bytes()`도 정확히 이 바이트를 돌려준다. LLGuidance의 [fast-forward 문서](https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/fast_forward.md)는 이렇게 강제된 바이트를 토큰으로 바꿀 때 조심한다고 설명한다. *정규(canonical)* 토큰화가 아닌 토큰을 강제하면 모델이 학습 때 거의 보지 못한 토큰 열을 보게 되고, 출력 품질이 떨어질 수 있기 때문이다.
- **진짜 일은 토큰 경계에서 일어난다.** `priority` 다음에는 `"`, `":`, `":"` 세 토큰이 허용된다. 셋 다 유효한 이어쓰기다. 값 자리에서는 11개가 허용되는데, `low`, `medium`, `high`의 접두사가 되는 모든 토큰(`h`, `hi`, `med` 등)이다. 이런 토큰을 찾아내는 게 trie 순회다.
- **모델은 문법이 여지를 남긴 곳에서만 결정한다.** enum 값, 숫자, 객체를 언제 닫을지 정도다. 나머지는 모두 고정이다.

## LiteRT-LM에서 사용하기

LiteRT-LM은 휴대폰, 데스크톱, 웹에서 LLM을 돌리는 Google의 런타임이고, `.litertlm` 모델 번들을 읽는다. [가이드](https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md)에 따르면 constrained decoding은 두 가지 방식으로 제공된다.

1. **Tool calling.** 런타임이 tool 선언을 읽고, 함수 호출 출력을 모델의 function-calling 문법에 맞게 제약한다.
2. **커스텀 제약.** LLGuidance(정규식, JSON Schema, Lark 문법)를 쓰거나, `Start`, `ComputeNext`, `ComputeMask`, `IsEnded`를 구현한 C++ `Constraint` 객체를 직접 넘긴다.

가이드에 따르면 `Conversation`을 만들 때 둘 중 하나만 고를 수 있다.

이 글을 쓰는 시점의 Python 패키지(`litert-lm-api` 0.20.1)에서는 대화 단위로 LLGuidance를 켜고, 메시지마다 `ResponseFormat`을 넘긴다. 아래 예제는 Hugging Face `litert-community` 조직의 [`Qwen3-0.6B.litertlm`](https://huggingface.co/litert-community/Qwen3-0.6B) 파일(약 614MB)을 쓰고, CPU에서 실행했다.

```python
# Tested with Python 3.13, litert-lm-api 0.20.1, CPU backend
# pip install litert-lm-api==0.20.1
# Model: Qwen3-0.6B.litertlm from huggingface.co/litert-community/Qwen3-0.6B
import json
import litert_lm

litert_lm.set_min_log_severity(litert_lm.LogSeverity.ERROR)

TASK_SCHEMA = {
    "type": "object",
    "properties": {
        "title": {"type": "string"},
        "priority": {"type": "string", "enum": ["low", "medium", "high"]},
        "due_in_days": {"type": "integer", "minimum": 0},
    },
    "required": ["title", "priority", "due_in_days"],
    "additionalProperties": False,
}

PROMPT = (
    "Turn this into a task: 'Finish the Flutter demo for the client by "
    "Friday, it is urgent.' Today is Tuesday."
)

constrained = litert_lm.ConstrainedDecodingConfig(
    enable=True,
    provider=litert_lm.LiteRtLmConstraintProviderType.LL_GUIDANCE,
)
no_thinking = litert_lm.ThinkingConfig(enable_thinking=False)

with litert_lm.Engine("Qwen3-0.6B.litertlm") as engine:
    # 1) Plain prompting: ask nicely for JSON.
    with engine.create_conversation(thinking_config=no_thinking) as conv:
        reply = conv.send_message(PROMPT + " Reply with JSON only.")
        print("plain:      ", reply["content"][0]["text"])

    # 2) Constrained decoding: the schema is enforced token by token.
    with engine.create_conversation(
        constrained_decoding_config=constrained,
        thinking_config=no_thinking,
    ) as conv:
        reply = conv.send_message(
            PROMPT,
            response_format=litert_lm.ResponseFormat.json(TASK_SCHEMA),
        )
        text = reply["content"][0]["text"]
        print("constrained:", text)
        task = json.loads(text)  # parses: the syntax is guaranteed
        print(task["priority"], task["due_in_days"])
```

내 환경에서 나온 결과는 아래와 같다. 하드웨어, 버전, 샘플러 설정이 다르면 출력도 달라질 수 있다.

````text
plain:       ```json
{
  "status": "urgent",
  "task": "Finish the Flutter demo for the client by Friday",
  "date": "Tuesday"
}
```
constrained: {"title":": Finish the Flutter demo for the client by Friday, it is urgent. Today is Tuesday.","priority":"high","due_in_days":2}
high 2
````

평범하게 요청한 답은 작은 모델의 전형적인 모습이다. 펜스로 감싸져 있고, 요청하지도 않은 키(`status`, `task`, `date`)를 쓴다. 제약을 건 답은 한 번에 파싱되고, 정확히 세 개의 키를 가지며, `priority`도 enum 값 중 하나다.

하지만 *내용*을 보자. title은 엉뚱한 `": "`로 시작하고 프롬프트를 통째로 반복한다. 화요일에서 금요일까지는 이틀이 아니라 사흘이다. **Constrained decoding이 보장하는 건 문법이지 정답이 아니다.** 앱에서는 여전히 검증과 적절한 대체 처리가 필요하다.

정규식 제약도 같은 방식으로 동작한다. 같은 모델에서 `ResponseFormat.regex("#[0-9a-f]{6}")`는 "a calm ocean blue"에 대해 `#008080`을 돌려줬다. `ResponseFormat.regex("(yes|no)")`는 "Is 17 a prime number?"에 군더더기 없이 `yes`라고 답했다(thinking을 끈 상태. 아래 참고).

0.20.1 Python 소스에서 확인한 세부 사항이 두 가지 있다.

- LLGuidance `ConstrainedDecodingConfig` 없이 만든 대화에 `response_format`을 넘기면 `send_message`가 `ValueError`를 던진다. 메시지는 `response_format cannot be used unless constrained_decoding_config with LL_GUIDANCE provider is set in create_conversation.`이다.
- 대화에 tool이 있고 automatic tool calling이 켜져 있으면, 일반 사용자 턴에서는 `response_format`이 **아무 경고 없이 무시된다**. tool 호출에 대한 응답 턴에만 적용된다(`conversation.py`의 `_resolve_response_format`). Kotlin `Conversation`에도 같은 로직이 있다.

### Android에서도 마찬가지

Kotlin API(`com.google.ai.edge.litertlm:litertlm-android`, Google Maven에 0.20.1이 있다)도 구조가 같다. `ConversationConfig`에 `enableResponseFormat` 플래그("If true, initializes the constraint provider LLGuidance")가 있고, `sendMessage`가 `responseFormat` 인자를 받는다. 아래 스니펫은 컴파일하지 않았다. 0.20.1 소스(`Config.kt`, `Conversation.kt`, `ResponseFormat.kt`)를 보고 조합한 것이다.

```kotlin
// litertlm-android 0.20.1 — not compiled; based on the 0.20.1 sources
val conversation = engine.createConversation(
    ConversationConfig(
        enableResponseFormat = true,
        thinkingConfig = ThinkingConfig(enableThinking = false),
    )
)
val reply = conversation.sendMessage(
    "Turn this into a task: 'Finish the Flutter demo by Friday.'",
    responseFormat = ResponseFormat.json(taskSchemaJson), // or ResponseFormat.regex("...")
)
val json = reply.toString() // Message.toString() returns its text contents
```

### GPU에서는 어떻게 되나

15만 개짜리 logit 벡터를 마스킹하는 건 CPU에서는 가볍다. 하지만 GPU에서는 매 단계 logit을 호스트로 복사해 오는 것만으로 파이프라인이 멈출 수 있다. [LiteRT November release](https://developers.google.com/edge/litert/releases/litert_nov)에 실린 LiteRT-LM v0.19.0 릴리스 노트에는 "Accelerated Logit Masking: Enables faster constrained decoding on GPUs, with full support for MTP-enabled decoding"이라는 항목이 있다. MTP는 multi-token prediction으로, speculative decoding의 한 형태다. 0.20.1 소스의 `LiteRtLogitMaskRunner` 헤더는 이 메커니즘을 세 가지 경로로 설명한다.

- 호스트 메모리에 있는 logit은 CPU에서 제자리(in place)로 마스킹한다.
- 가속기 위의 logit은 지연 컴파일되는 작은 LiteRT 그래프로 제자리에서 마스킹해 "device-to-host readback stall"을 피한다.
- 그래프로 표현할 수 없는 경우는 호스트로 돌아간다.

## 트레이드오프와 한계

**Thinking 모델은 조심해야 한다.** Qwen3는 추론("thinking") 모델이다. litert-lm-api 0.20.1과 Qwen3-0.6B로 CPU에서 "Is 17 a prime number? Answer yes or no."를 `ResponseFormat.regex("(yes|no)")`와 함께 물어봤다. 결과는 아래와 같고, 각 설정을 반복 실행했을 때 출력이 매번 같았다.

| Thinking 설정 | 결과 |
|---|---|
| `enable_thinking=False` | `yes` |
| `thinking_config` 생략 | thought 채널 없이 `no`. 틀렸고, 모델은 추론할 기회조차 없었다. |
| `ThinkingConfig(enable_thinking=True)` | thought 채널에서 추론은 했지만, 최종 텍스트가 `**Answer:** Yes.`로 끝나는 긴 문단이었다. 즉 답에 정규식이 **적용되지 않았다**. |

런타임 소스에는 모델이 thinking하는 동안 사용자 제약을 잠시 멈추는 로직이 분명히 있다. 이 실행들이 왜 이렇게 동작했는지는 추적하지 못했으니, 문서화된 동작이 아니라 특정 모델과 버전에서 관찰한 결과로 받아들이길 바란다. 지금으로서 안전한 패턴은 이렇다. 제약을 거는 호출에서는 thinking을 끄고, 자기 모델로 직접 테스트하고, 그래도 결과는 검증한다.

**문법은 의미가 아니다.** 할 일 예제에서 봤듯이 스키마는 틀린 숫자나 문자열 안의 엉터리 내용을 막지 못한다. JSON Schema 검증과 도메인 검사(예: "마감일이 미래인가?")는 앱에 그대로 둬야 한다.

**모델을 왜곡할 수 있다.** 마스크는 모델이 선호했을 수도 있는 선택지를 매번 지운다. 문법이 너무 빡빡하면 위의 이상한 title처럼 작은 모델이 어색한 표현으로 밀려날 수 있다. 스키마는 코드가 허용하는 한 느슨하게 잡고, 프롬프트에도 기대하는 출력을 설명해서 모델 자신의 선호와 마스크가 최대한 자주 일치하게 하자.

**스키마 지원은 부분집합이다.** LLGuidance README는 JSON Schema의 "a large subset"을 지원한다고 밝히고, 자세한 내용은 [docs/json_schema.md](https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/json_schema.md)에 있다. 특이한 키워드에 의존하기 전에 확인하자.

**언제 쓰나:** 사람이 아니라 코드가 출력을 소비할 때다. 폼 채우기, 정해진 라벨로 의도 분류하기, 필드 추출, 내 함수에 넘길 인자 만들기 등이 잘 맞는다. 자유로운 대화가 출력이라면 쓰지 말자.

## 정리

- Constrained decoding은 샘플링 전에 잘못된 토큰을 마스킹하므로, 출력이 항상 정규식, JSON Schema, 문법과 일치한다. 프롬프트는 그럴 가능성을 높일 뿐이다.
- LLGuidance는 Earley 파서와 함께 토큰 trie를 순회해 마스크를 계산한다. README에 따르면 JSON Schema Bench에서 토큰당 평균 비용은 50μs 미만이다. 강제되는 구조는 정규 토큰으로 내보낸다.
- LiteRT-LM 0.20.1에서는 Python이면 `ConstrainedDecodingConfig(provider=LL_GUIDANCE)`, Kotlin이면 `enableResponseFormat = true`로 켜고, 메시지마다 `ResponseFormat.json(...)`이나 `ResponseFormat.regex(...)`를 넘긴다.
- 경계 조건에 주의하자. automatic tool calling이 켜져 있으면 `response_format`은 무시된다. thinking 모델은 설정별로 테스트해야 하고, 내 실행에서는 thinking을 끄는 쪽이 확실했다.
- 파싱이 보장된다고 답이 보장되는 건 아니다. 내용은 반드시 검증하자.

## 참고 자료

- LiteRT-LM repository: https://github.com/google-ai-edge/LiteRT-LM
- LiteRT-LM constrained decoding guide (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md
- LiteRT-LM Python API docs: https://ai.google.dev/edge/litert-lm/python
- LiteRT-LM Python source (v0.20.1), `interfaces.py` and `conversation.py`: https://github.com/google-ai-edge/LiteRT-LM/tree/v0.20.1/python/litert_lm
- LiteRT-LM Kotlin source (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/tree/v0.20.1/kotlin/java/com/google/ai/edge/litertlm
- LiteRT-LM logit mask runner (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/runtime/components/constrained_decoding/litert_logit_mask_runner.h
- LiteRT November release notes (LiteRT-LM v0.19.0–v0.20.0 포함): https://developers.google.com/edge/litert/releases/litert_nov
- LLGuidance README (v1.9.1): https://github.com/guidance-ai/llguidance/tree/v1.9.1
- LLGuidance fast-forward tokens: https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/fast_forward.md
- LLGuidance JSON Schema support: https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/json_schema.md
- Qwen3-0.6B for LiteRT-LM: https://huggingface.co/litert-community/Qwen3-0.6B
- `litert-lm-api` on PyPI: https://pypi.org/project/litert-lm-api/
