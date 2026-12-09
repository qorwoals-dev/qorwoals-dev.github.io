---
title: "Constrained decoding on device: getting guaranteed JSON from a small LLM with LiteRT-LM"
tags: [ml, litert-lm, structured-output, on-device]
---

Once an app puts an on-device LLM behind a real feature, such as turning a note into a task or pulling fields out of a receipt, the output stops being prose for a person. Code parses it. A small model asked to "reply with JSON only" will still sometimes wrap the answer in a Markdown fence, rename your keys, or add a friendly sentence first. Then `json.loads` throws and the feature fails.

*Constrained decoding* (also called structured output or constrained sampling) fixes the syntax half of that problem at the source. Before the model picks each token, the runtime removes every token that would break a grammar, such as a JSON Schema or a regular expression. The output can't be invalid, because invalid tokens are never on the table.

Google's on-device LLM runtime, [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM), exposes this in its C++, Python and Kotlin APIs through the [LLGuidance](https://github.com/guidance-ai/llguidance) library. This post covers how token masking works, using a runnable demo that prints the actual masks, then uses it with LiteRT-LM 0.20.1 and a 0.6B-parameter model on a laptop CPU. It ends with the limits I ran into, including one interaction with "thinking" models that you should know about.

## Background: why prompting alone isn't enough

An LLM generates text one token at a time. At each step the model outputs a *logit* (a score) for every token in its vocabulary, about 150,000 entries for Qwen3. The sampler turns those scores into probabilities and picks one token. Nothing in this loop knows about JSON. A prompt only makes valid JSON *more likely*; it never makes invalid JSON *impossible*.

Constrained decoding adds one step to the loop:

1. Compute the logits as usual.
2. Ask the constraint which tokens are allowed next, given everything generated so far.
3. Set the logits of all disallowed tokens to negative infinity, so their probability becomes zero.
4. Sample from what is left, then tell the constraint which token was chosen so it can advance its state.

The hard part is step 2. The grammar is defined over *characters*, but the model emits *tokens*, which are multi-character chunks like `":"` or `_days`. To build the mask, the engine has to check, for every token in a large vocabulary, whether appending that token's bytes keeps the output a valid prefix of something the grammar accepts. It also has to do this fast, at every decoding step.

## How LLGuidance computes the mask

LLGuidance is the engine that LiteRT-LM uses for regex, JSON Schema and Lark grammar constraints. Its [README](https://github.com/guidance-ai/llguidance/tree/v1.9.1) describes the approach:

- Grammars are parsed with an **Earley parser** (it supports full context-free grammars) on top of a **lexer built from derivatives of regular expressions**.
- The mask is computed by walking a **prefix tree (trie) of all tokens**. Tokens that share a prefix share work: if `"pri` is already invalid, nothing under it in the trie needs checking.
- The README puts the cost at "approximately 50μs of single-core CPU time for a tokenizer with 128k tokens" for typical JSON-schema grammars. It says a full mask computation for a typical JSON schema takes about 1.5 ms, but an optimization it calls the "slicer" usually applies. On JSON Schema Bench, which it describes as 2.5M tokens and 10k schemas, the README reports an average under 50μs. Fewer than 1% of masks took longer than 1 ms.
- It claims "no significant startup cost". Some other approaches precompute masks for every automaton state ahead of time.

The same README lists integrations in llama.cpp, vLLM, SGLang, Chromium and OpenAI's Structured Outputs (JSON Schema only). LiteRT-LM isn't in that list, but its own [constrained decoding guide](https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md) names LLGuidance as one of its two constraint providers.

### Seeing the masks

Reading about masks is less convincing than printing them. LLGuidance has Python bindings, so the script below builds a matcher for a small JSON Schema, uses Qwen3's Hugging Face tokenizer, and walks through a valid answer token by token, printing how many of the roughly 150k tokens are allowed at each step. It needs no model weights and runs on a CPU.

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

Output:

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

A few things are worth noticing:

- **The Markdown fence is impossible.** At step 0 only one token out of 151,669 is allowed, so the fence that small models like to emit can never start.
- **Most of the structure is forced.** With required keys and compact whitespace, the grammar fixes `{"priority":"` before the model has made a single real choice; `matcher.compute_ff_bytes()` returns exactly those bytes. LLGuidance's [fast-forward notes](https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/fast_forward.md) explain that it converts such forced bytes into tokens carefully. If it forced a token that isn't the *canonical* tokenization, the model would see token sequences it rarely saw in training, and output quality could drop.
- **Token boundaries are where the real work happens.** After `priority`, three tokens are allowed: `"`, `":` and `":"`. All three spell valid continuations. At the value position, 11 tokens are allowed: every token that is a prefix of `low`, `medium` or `high` (`h`, `hi`, `med`, and so on). The trie walk finds these.
- **The model only decides where the grammar leaves room.** That means the enum value, the digits and when to close the object. Everything else is fixed.

## Using it in LiteRT-LM

LiteRT-LM is Google's runtime for running LLMs on phones, desktops and the web, and it reads `.litertlm` model bundles. Constrained decoding is exposed in two ways, according to the [guide](https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md):

1. **Tool calling.** The runtime reads your tool declarations and constrains function-call output to the model's function-calling syntax.
2. **Custom constraints.** You either use LLGuidance (regex, JSON Schema or Lark grammar) or pass your own C++ `Constraint` object. The object implements `Start`, `ComputeNext`, `ComputeMask` and `IsEnded`.

The guide notes that you can only choose one of the two when you create a `Conversation`.

In the Python package (`litert-lm-api`, version 0.20.1 at the time of writing), you enable LLGuidance per conversation and then pass a `ResponseFormat` per message. The example below uses the [`Qwen3-0.6B.litertlm`](https://huggingface.co/litert-community/Qwen3-0.6B) file from the `litert-community` organization on Hugging Face (about 614 MB). I ran it on a CPU.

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

This is what I got. Your output may differ with other hardware, versions or sampler settings.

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

The plain reply is typical small-model behavior. It's wrapped in a fence, and it uses keys I never asked for (`status`, `task`, `date`). The constrained reply parses on the first try and has exactly my three keys, and `priority` is one of the enum values.

Look at the *content*, though. The title starts with a stray `": "` and repeats the whole prompt. Tuesday to Friday is three days, not two. **Constrained decoding guarantees syntax, not correctness.** You still need validation and sensible fallbacks in the app.

Regex constraints work the same way. With the same model, `ResponseFormat.regex("#[0-9a-f]{6}")` returned `#008080` for "a calm ocean blue". `ResponseFormat.regex("(yes|no)")` returned a bare `yes` for "Is 17 a prime number?" (with thinking disabled; see below).

Two details from the 0.20.1 Python source:

- If you pass `response_format` to a conversation created without an LLGuidance `ConstrainedDecodingConfig`, `send_message` raises `ValueError`. The message says `response_format cannot be used unless constrained_decoding_config with LL_GUIDANCE provider is set in create_conversation.`
- When the conversation has tools and automatic tool calling is on, `response_format` is **silently dropped** for normal user turns. It is applied only to turns that answer a tool call (`_resolve_response_format` in `conversation.py`). The Kotlin `Conversation` has the same logic.

### The same thing on Android

The Kotlin API (`com.google.ai.edge.litertlm:litertlm-android`, 0.20.1 on Google Maven) mirrors this. `ConversationConfig` has an `enableResponseFormat` flag ("If true, initializes the constraint provider LLGuidance"), and `sendMessage` takes a `responseFormat` argument. I haven't compiled the snippet below. It's assembled from the 0.20.1 sources (`Config.kt`, `Conversation.kt`, `ResponseFormat.kt`).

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

### What happens on the GPU

Masking a 150k-entry logits vector is cheap on a CPU. On a GPU, though, copying the logits back to the host at every step can stall the pipeline. The LiteRT-LM v0.19.0 release notes in the [LiteRT November release](https://developers.google.com/edge/litert/releases/litert_nov) list "Accelerated Logit Masking: Enables faster constrained decoding on GPUs, with full support for MTP-enabled decoding". MTP is multi-token prediction, a form of speculative decoding. The `LiteRtLogitMaskRunner` header in the 0.20.1 source explains the mechanism with three paths:

- Logits in host memory are masked in place on the CPU.
- Logits on an accelerator are masked in place by a small, lazily compiled LiteRT graph, "avoiding a device-to-host readback stall".
- Anything that can't be expressed as a graph falls back to the host.

## Trade-offs and limitations

**Thinking models need care.** Qwen3 is a reasoning ("thinking") model. With litert-lm-api 0.20.1 and Qwen3-0.6B on CPU, I asked "Is 17 a prime number? Answer yes or no." with `ResponseFormat.regex("(yes|no)")`. The results, each repeated with identical output:

| Thinking setting | Result |
|---|---|
| `enable_thinking=False` | `yes` |
| `thinking_config` omitted | `no`, with no thought channel. It's wrong, and the model never got to reason. |
| `ThinkingConfig(enable_thinking=True)` | It reasoned in the thought channel, but the final text was a full paragraph ending in `**Answer:** Yes.`, so the regex was **not** applied to the answer. |

The runtime source does contain logic to suspend a user constraint while the model is thinking. I didn't trace why these runs behaved this way, so treat this as an observation about one model and version, not documented behavior. The safe pattern for now: turn thinking off for constrained calls, test with your own model, and validate the result anyway.

**Syntax isn't semantics.** As the task example showed, a schema can't stop wrong numbers or garbage inside a string. Keep JSON Schema validation and domain checks (for example, "is the due date in the future?") in your app.

**You can distort the model.** Each mask removes options the model may have preferred, and a tight grammar can push a small model into awkward phrasing, as with the odd title above. Keep schemas as loose as your code allows, and still describe the expected output in the prompt, so the model's own preference and the mask agree as often as possible.

**Schema coverage is a subset.** The LLGuidance README says it supports "a large subset" of JSON Schema, with the details in [docs/json_schema.md](https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/json_schema.md). Check exotic keywords before you rely on them.

**When to use it:** whenever code, not a person, consumes the output. Good fits are form filling, intent classification into a fixed label set, extracting fields, and producing arguments for your own functions. When the output is free-form chat, don't use it.

## Takeaways

- Constrained decoding masks invalid tokens before sampling, so the output always matches your regex, JSON Schema or grammar. Prompting can only make that likely.
- LLGuidance computes masks by walking a token trie with an Earley parser. Its README reports an average cost under 50μs per token on JSON Schema Bench. Forced structure is emitted with canonical tokens.
- In LiteRT-LM 0.20.1, enable it with `ConstrainedDecodingConfig(provider=LL_GUIDANCE)` in Python or `enableResponseFormat = true` in Kotlin, then pass `ResponseFormat.json(...)` or `ResponseFormat.regex(...)` per message.
- Watch the edges: `response_format` is ignored when automatic tool calling is active. With thinking models, test your settings; disabling thinking was the reliable option in my runs.
- A guaranteed parse is not a guaranteed answer. Validate the content.

## References

- LiteRT-LM repository: https://github.com/google-ai-edge/LiteRT-LM
- LiteRT-LM constrained decoding guide (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/docs/api/cpp/constrained-decoding.md
- LiteRT-LM Python API docs: https://ai.google.dev/edge/litert-lm/python
- LiteRT-LM Python source (v0.20.1), `interfaces.py` and `conversation.py`: https://github.com/google-ai-edge/LiteRT-LM/tree/v0.20.1/python/litert_lm
- LiteRT-LM Kotlin source (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/tree/v0.20.1/kotlin/java/com/google/ai/edge/litertlm
- LiteRT-LM logit mask runner (v0.20.1): https://github.com/google-ai-edge/LiteRT-LM/blob/v0.20.1/runtime/components/constrained_decoding/litert_logit_mask_runner.h
- LiteRT November release notes (includes LiteRT-LM v0.19.0–v0.20.0): https://developers.google.com/edge/litert/releases/litert_nov
- LLGuidance README (v1.9.1): https://github.com/guidance-ai/llguidance/tree/v1.9.1
- LLGuidance fast-forward tokens: https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/fast_forward.md
- LLGuidance JSON Schema support: https://github.com/guidance-ai/llguidance/blob/v1.9.1/docs/json_schema.md
- Qwen3-0.6B for LiteRT-LM: https://huggingface.co/litert-community/Qwen3-0.6B
- `litert-lm-api` on PyPI: https://pypi.org/project/litert-lm-api/
