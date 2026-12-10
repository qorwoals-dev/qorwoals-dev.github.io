---
title: "Suffix decoding in vLLM 0.34: speculative decoding without a draft model"
tags: [ml, vllm, speculative-decoding, llm-inference]
---

LLM output repeats itself a lot. An agent calls the same tool with the same JSON shape fifty times. A coding assistant rewrites a file that is already in the prompt, with one line changed. An RL job samples eight answers to the same math question. Yet a plain decoder generates each of those tokens with a full forward pass, as if it had never seen them.

*Suffix decoding* is a speculative decoding method that uses this repetition. It needs no draft model, no extra weights and no training: it looks up what the model is writing in text it has already seen, and proposes what came next. vLLM v0.34.0 shipped a rewrite of it that runs on the GPU inside vLLM's Model Runner V2. The [announcement post](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2) (November 30, 2026) covers the design and benchmarks.

This post explains how the method works, walks through a small pure-Python version you can run on any laptop, shows how to turn it on in vLLM, and covers when it helps and when it makes things slower.

## Background: speculative decoding in one minute

Decoding is usually limited by memory bandwidth, not compute. At small batch sizes, each step reads all the model weights to produce one token per request, and most of the GPU's arithmetic units sit idle. Speculative decoding uses that spare compute:

1. A cheap *drafter* proposes `k` tokens ahead.
2. The target model checks all `k` positions in one forward pass.
3. The longest prefix that matches what the target would have produced is accepted, and the target adds one more token of its own (the "bonus" token).

The target model has the final say on every token, so the output follows the target's distribution. A bad draft wastes compute but does not change the output. A good draft turns several steps into one.

The usual drafter is a small model (a separate draft LLM, or a head such as EAGLE or MTP). That works on any text, but it needs extra weights and engineering. The simplest model-free drafter is *n-gram* or *prompt lookup* matching, which copies continuations of the last few tokens from the prompt. Suffix decoding generalizes this idea.

## The SuffixDecoding idea

[SuffixDecoding](https://arxiv.org/abs/2411.04975) (Oliaro, Jia, Campos and Qiao; NeurIPS 2025 spotlight) was designed for agent workloads. The abstract puts it this way: agentic frameworks "typically submit repetitive inference requests", which produce "long and highly predictable sequences" that other speculators don't fully exploit. The paper caches prompts and previous outputs in suffix trees and speculates more tokens when acceptance is likely, fewer when it isn't. On agentic benchmarks such as SWE-Bench and Text-to-SQL, the authors report speedups of up to 5.3×. The reference code lives in Snowflake's [Arctic Inference](https://github.com/snowflakedb/ArcticInference).

Compared with n-gram matching, the [vLLM docs](https://docs.vllm.ai/en/latest/features/speculative_decoding/suffix/) list two differences:

- It matches against the request's own prompt and output **and** against responses to previous requests.
- It uses frequency counts to choose the most likely continuation when several earlier occurrences disagree.

## Why vLLM rewrote it for the GPU

Until v0.33.0, `method="suffix"` in vLLM called Arctic Inference's suffix tree on the CPU, for every request at every step. That requires the latest sampled tokens to be on the host each step. According to the post, it therefore only ran on the old V1 model runner, with async scheduling turned off. Model Runner V2 overlaps CPU scheduling with GPU execution and never waits on the GPU in the decode loop, so a CPU drafter doesn't fit. With V1 removed in v0.34.0, the drafter had to move to the GPU.

The v0.34.0 speculator is a set of Triton kernels in `vllm/v1/worker/gpu/spec_decode/suffix/speculator.py`. Each decode step, it produces exactly `k` draft tokens per request from two sources and keeps the one with the longer match:

**1. The request's own history.** A kernel finds the longest suffix of the request's tokens that appeared earlier in its prompt or output, up to `suffix_decoding_max_tree_depth` tokens (default 24), and prefers the newest occurrence. The draft is whatever followed that occurrence.

**2. A corpus of finished responses.** When a request finishes, its response, plus its last three prompt tokens, is appended to a GPU ring buffer (1M tokens by default; the oldest responses are overwritten first). The three prompt tokens let the drafter predict a response's *first* tokens too. Every position is indexed in two hash tables, keyed on the 2 and the 4 tokens before it. Each bucket keeps 8 slots, one per recent document.

To draft from the corpus, the speculator hashes the request's last 2 and last 4 tokens, which yields up to 16 candidate positions. The hash is only an entry point. Each candidate is compared backwards against the request to get its real match length, so hash collisions and stale entries get length 0 and drop out. Then the candidates **vote**: for each match length `L`, candidates matching at least `L` tokens pick the next token by majority, one position at a time. The chain with the highest total vote share wins.

Some engineering choices matter for performance:

- **Fixed-width drafts.** The draft always has `k` tokens. Empty slots are filled with the last sampled token, so tensor shapes stay static for CUDA graphs and async scheduling.
- **No host sync.** Proposing a draft is a few kernel launches. The post reports 11–34 µs of GPU time for batches of 1–256 requests. Because the drafter doesn't yet use CUDA graphs, launch overhead brings this to about 90 µs per step at 4K context in practice.
- **A hash index, not a suffix tree.** An exact structure would need rebuilds or CPU coordination on the GPU. The authors replayed 21,299 requests to measure the cost of this choice. The hash index averaged 1.937 tokens per step, compared with 1.956 for an exact search, so it gives up about 1% of acceptance.
- **Small memory cost.** The corpus and index take 36 MB at the defaults. Per-request token history adds `max_num_seqs × max_model_len × 4` bytes.
- **Identical state on all tensor-parallel ranks without communication.** Ranks ingest finished requests in sorted order, and index updates are order-independent `atomic_max` operations.

## A toy version you can run

The real kernels are hard to read, so here is a small model of the same idea in plain Python. Words stand in for tokens, and the "target model" is replaced by a known greedy output, so verification is just prefix matching. It keeps the core pieces: longest-suffix matching on the request's own history, a corpus indexed by the previous 2 and 4 tokens with backward extension, a frequency vote, and three prompt tokens stored with each response.

```python
# Toy suffix speculation. Drafts come from earlier text, not a draft model.
# Pure Python 3.10+, no dependencies. Words stand in for tokens.
from collections import Counter, defaultdict

K = 8          # num_speculative_tokens
MAX_DEPTH = 24 # suffix_decoding_max_tree_depth


def match_len(seq, end, hist, max_depth=MAX_DEPTH):
    """How many tokens before seq[end] equal the tail of hist."""
    n = 0
    while n < max_depth and n < end and n < len(hist) and seq[end - 1 - n] == hist[-1 - n]:
        n += 1
    return n


def draft_own(hist, k=K):
    """Longest suffix of hist that occurred earlier in hist; newest wins."""
    best_len, best_pos = 0, None
    for end in range(len(hist) - 1, 0, -1):  # newest occurrence first
        n = match_len(hist, end, hist)
        if n > best_len:
            best_len, best_pos = n, end
    if best_pos is None:
        return 0, []
    return best_len, hist[best_pos:best_pos + k]


class Corpus:
    """Finished responses, indexed by the 2 and 4 tokens before each position."""

    def __init__(self):
        self.docs, self.index = [], defaultdict(list)

    def add(self, prompt, response):
        doc = prompt[-3:] + response  # keep 3 prompt tokens of context
        d = len(self.docs)
        self.docs.append(doc)
        for pos in range(2, len(doc)):
            for w in (2, 4):
                if pos >= w:
                    self.index[tuple(doc[pos - w:pos])].append((d, pos))

    def draft(self, hist, k=K):
        cands = {c for w in (2, 4) for c in self.index.get(tuple(hist[-w:]), [])}
        scored = [(match_len(self.docs[d], p, hist), d, p) for d, p in cands]
        scored = [s for s in scored if s[0] > 0]
        best = (0.0, 0, [])
        for L in sorted({s[0] for s in scored}):
            group = [(d, p) for n, d, p in scored if n >= L]
            chain, score = [], 0.0
            for i in range(k):  # frequency vote, token by token
                votes = Counter(self.docs[d][p + i] for d, p in group
                                if p + i < len(self.docs[d]))
                if not votes:
                    break
                tok, cnt = votes.most_common(1)[0]
                score += cnt / len(group)
                chain.append(tok)
                group = [(d, p) for d, p in group
                         if p + i < len(self.docs[d]) and self.docs[d][p + i] == tok]
            if (score, L) > best[:2]:
                best = (score, L, chain)
        return best[1], best[2]


def generate(prompt, target, corpus, k=K):
    """Emit `target` (the model's greedy output) with draft-and-verify steps."""
    out, steps = [], 0
    while len(out) < len(target):
        hist = prompt + out
        own_len, own = draft_own(hist, k)
        cor_len, cor = corpus.draft(hist, k)
        draft = cor if cor_len > own_len else own
        accepted = 0  # greedy verification: keep the matching prefix
        while accepted < len(draft) and len(out) + accepted < len(target) \
                and draft[accepted] == target[len(out) + accepted]:
            accepted += 1
        out += target[len(out):len(out) + accepted + 1]  # +1 bonus token
        steps += 1
    corpus.add(prompt, target)
    return steps


corpus = Corpus()
for city in ["Seoul", "Busan", "Incheon", "Daegu"]:
    prompt = f"call weather tool for {city} and answer in JSON".split()
    target = ('{ "tool": "get_weather" , "args": { "city": "%s" , '
              '"unit": "celsius" } , "reason": "user asked for the '
              'current weather" }' % city).split()
    steps = generate(prompt, target, corpus)
    print(f"{city:8s} tokens={len(target)} steps={steps} "
          f"tokens/step={len(target) / steps:.2f}")

# Self-refinement: the prompt already contains the text to be edited, so
# the request's own history supplies the drafts even with an empty corpus.
old = target
new = [w.replace("celsius", "fahrenheit") for w in old]
steps = generate("fix the unit in this call :".split() + old, new, Corpus())
print(f"{'edit':8s} tokens={len(new)} steps={steps} "
      f"tokens/step={len(new) / steps:.2f}")
```

Output with Python 3.13:

```text
Seoul    tokens=21 steps=21 tokens/step=1.00
Busan    tokens=21 steps=5 tokens/step=4.20
Incheon  tokens=21 steps=5 tokens/step=4.20
Daegu    tokens=21 steps=5 tokens/step=4.20
edit     tokens=21 steps=6 tokens/step=3.50
```

The first tool call has nothing to copy from, so every step yields one token. From the second call on, the corpus already holds an almost identical answer. Thanks to the stored prompt context (`answer in JSON`), even the opening `{ "tool":` is drafted. Drafts break only where the city name differs. The `edit` case uses an empty corpus. The JSON being edited is in the prompt, so the request's own history does the work. This is the code-editing pattern.

These numbers are much better than you should expect in practice. Real tokenizers split JSON into more pieces, and real models don't repeat themselves exactly. The vLLM post measured 1.937 tokens per step across a mixed replay, not 4.2. The mechanism is the same, though.

## Using it in vLLM

The following is based on the v0.34.0 source and docs; the options are unchanged in v0.35.0 (released December 8). I didn't run it, because it needs an NVIDIA GPU. No draft model or extra package is required:

```python
# vLLM 0.34.0 / 0.35.0, NVIDIA GPU (not run for this post)
from vllm import LLM, SamplingParams

llm = LLM(
    model="Qwen/Qwen3-8B",
    speculative_config={
        "method": "suffix",
        "num_speculative_tokens": 8,           # default when omitted
        "enable_adaptive_verification": True,  # recommended under load
    },
)
outputs = llm.generate(["..."], SamplingParams(temperature=0, max_tokens=512))
```

For a server, the post recommends adaptive verification with the Triton attention backend on pre-Hopper GPUs. The `--per-request-spec-decode-metrics` flag (marked experimental in the docs) adds acceptance statistics such as `mean_acceptance_length` to each response, so you can check whether your workload repeats enough:

```bash
vllm serve Qwen/Qwen3-8B \
  --speculative-config '{"method": "suffix", "enable_adaptive_verification": true}' \
  --attention-backend TRITON_ATTN \
  --per-request-spec-decode-metrics summary
```

The relevant keys in `SpeculativeConfig` (`vllm/config/speculative.py`):

| Key | Default | Meaning |
|---|---|---|
| `num_speculative_tokens` | 8 (`min(8, max_tree_depth)`) | Draft length; every slot is verified unless adaptive verification trims it |
| `enable_adaptive_verification` | `false` | Verify only the slots worth their cost |
| `suffix_decoding_max_tree_depth` | 24 | Maximum match length |
| `suffix_decoding_corpus_tokens` | 1,048,576 | Cross-request corpus size; `0` uses only each request's own history |

The older `suffix_decoding_max_spec_factor` and `suffix_decoding_min_token_prob` options are still accepted, but the docs mark them as deprecated with no effect.

## Trade-offs and when to use it

**It slows things down at high load unless you use adaptive verification.** Verifying 8 slots per request costs compute, and once the batch is large the GPU is no longer memory-bound. On an NVIDIA L4 with Qwen2.5-7B, offline throughput at 64 concurrent requests was 390.8 tokens/s with suffix decoding at defaults, against 684.0 with no speculation. With adaptive verification it was 806.8. Adaptive verification learns per-slot acceptance online and verifies only the slots worth it. It requires full CUDA graphs (so no `--enforce-eager`), an attention backend that can replay variable-length decode batches (FlashAttention 3 on Hopper, or `TRITON_ATTN`), and no LoRA or pipeline parallelism.

**The gain depends on repetition.** The workload table in the post, at concurrency 32 with adaptive verification, shows the pattern: RL rollouts (8 samples per GSM8K prompt) reached 1.47× over no speculation, while multi-turn chat reached 1.14× and RAG/summarization 1.16×. For open-ended chat at high concurrency, the post suggests adaptive verification or another speculator.

**The corpus is shared.** Responses from all requests go into one corpus, whatever their `cache_salt` or LoRA adapter. Outputs don't change, but acceptance, and so decode speed, depends on what other requests generated. If requests must not influence each other, set `suffix_decoding_corpus_tokens: 0`.

**Seeded sampling isn't reproducible** with the corpus or adaptive verification enabled, because drafts and the number of verified slots depend on other requests.

**Time to first token goes up.** At one request, median TTFT was 126 ms against 73 ms without speculation, about one decode step. The post says other MRV2 speculative methods share this cost.

**Only finished responses are indexed.** Arctic Inference also indexed responses still being generated, which helps when many concurrent requests produce near-identical output.

**Limited benchmark scope.** The published numbers come from single runs on L4 GPUs with two Qwen2.5 models. Measure on your own workload before you rely on them.

## Takeaways

- Suffix decoding drafts by matching the current suffix against the request's own text and against past responses. No draft model is involved, and the target model still verifies every token, so the output follows the target model's distribution.
- In vLLM 0.34, it runs fully on the GPU: own-history matching, a hash-indexed 1M-token ring buffer of finished responses, a frequency vote, and fixed-width drafts that work with CUDA graphs and async scheduling.
- Enable it with `speculative_config={"method": "suffix"}`, and add `enable_adaptive_verification` for anything beyond a few concurrent requests.
- It fits repetitive workloads well: agent tool calls, code edits, templated JSON and RL rollouts. If your outputs rarely repeat, use a model-based drafter.

## References

- vLLM blog, "Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2" (2026-11-30): https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2
- Blog post Markdown source: https://github.com/vllm-project/vllm-project.github.io/blob/main/_posts/2026-11-30-suffix-decoding-mrv2.md
- vLLM suffix decoding docs: https://docs.vllm.ai/en/latest/features/speculative_decoding/suffix/
- vLLM adaptive verification docs: https://docs.vllm.ai/en/latest/features/speculative_decoding/adaptive_verification/
- vLLM implementation PR #60339: https://github.com/vllm-project/vllm/pull/60339
- vLLM on PyPI (0.34.0 and 0.35.0 source distributions): https://pypi.org/project/vllm/
- Oliaro et al., "SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications", arXiv:2411.04975: https://arxiv.org/abs/2411.04975
- Snowflake Arctic Inference: https://github.com/snowflakedb/ArcticInference
