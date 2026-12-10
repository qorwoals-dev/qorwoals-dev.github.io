---
title: "vLLM 0.34의 suffix decoding: draft 모델 없이 하는 speculative decoding"
tags: [ml, vllm, speculative-decoding, llm-inference]
english_post: /blog/suffix-decoding-vllm-gpu-speculation/
---

LLM 출력에는 반복이 정말 많다. 에이전트는 같은 모양의 JSON으로 같은 도구를 쉰 번씩 호출한다. 코딩 어시스턴트는 이미 프롬프트에 들어 있는 파일을 한 줄만 바꿔서 다시 쓴다. RL 학습에서는 같은 수학 문제에 대한 답을 여덟 개씩 샘플링한다. 그런데 일반적인 디코더는 이 토큰들을 처음 보는 것처럼 매번 forward pass 한 번에 토큰 하나씩 만든다.

*Suffix decoding*은 바로 이 반복을 활용하는 speculative decoding 기법이다. draft 모델도, 추가 가중치도, 학습도 필요 없다. 모델이 지금 쓰고 있는 내용을 이미 본 텍스트에서 찾아서, 그 뒤에 무엇이 이어졌는지를 제안할 뿐이다. vLLM v0.34.0에는 이 기법을 vLLM의 Model Runner V2 안에서 GPU로 돌리도록 새로 만든 구현이 들어갔다. 설계와 벤치마크는 2026년 11월 30일에 올라온 [공식 블로그 글](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)에 정리되어 있다.

이 글에서는 이 기법이 어떻게 동작하는지 설명하고, 노트북에서 바로 돌려 볼 수 있는 작은 순수 Python 구현을 따라가 본다. 그다음 vLLM에서 켜는 방법을 보고, 언제 빨라지고 언제 오히려 느려지는지 정리한다.

## 배경: 1분 만에 보는 speculative decoding

디코딩은 보통 연산량이 아니라 메모리 대역폭에 막힌다. 배치가 작을 때는 요청마다 토큰 하나를 만들려고 매 단계 모델 가중치 전체를 읽어야 하고, GPU의 연산 유닛은 대부분 논다. Speculative decoding은 이 남는 연산을 활용한다.

1. 값싼 *drafter*가 `k`개 토큰을 미리 제안한다.
2. target 모델이 `k`개 위치를 forward pass 한 번으로 모두 검사한다.
3. target이 직접 만들었을 결과와 일치하는 가장 긴 접두사를 채택하고, target이 자기 토큰 하나("bonus" 토큰)를 더 붙인다.

모든 토큰의 최종 결정권은 target 모델에 있으므로 출력은 target의 분포를 따른다. draft가 틀리면 연산만 낭비될 뿐 출력은 바뀌지 않는다. draft가 잘 맞으면 여러 단계가 한 단계로 줄어든다.

보통 drafter로는 작은 모델(별도의 draft LLM이나 EAGLE, MTP 같은 head)을 쓴다. 어떤 텍스트에든 통하지만 추가 가중치와 엔지니어링이 필요하다. 모델이 필요 없는 가장 단순한 drafter는 *n-gram* 매칭, 즉 *prompt lookup*이다. 마지막 몇 토큰을 프롬프트에서 찾아 그 뒤를 복사해 온다. Suffix decoding은 이 아이디어를 일반화한 것이다.

## SuffixDecoding의 아이디어

[SuffixDecoding](https://arxiv.org/abs/2411.04975)(Oliaro, Jia, Campos, Qiao, NeurIPS 2025 spotlight)은 에이전트 워크로드를 겨냥해 설계됐다. 초록에 따르면 에이전트 프레임워크는 "반복적인 추론 요청을 보내는 경우가 많고", 그 결과 다른 speculator가 제대로 활용하지 못하는 "길고 매우 예측 가능한 시퀀스"가 생긴다. 논문은 프롬프트와 이전 출력을 suffix tree에 캐시해 두고, 채택될 가능성이 높으면 토큰을 많이, 낮으면 적게 추측한다. SWE-Bench, Text-to-SQL 같은 에이전트 벤치마크에서 저자들은 최대 5.3배 속도 향상을 보고했다. 레퍼런스 코드는 Snowflake의 [Arctic Inference](https://github.com/snowflakedb/ArcticInference)에 있다.

[vLLM 문서](https://docs.vllm.ai/en/latest/features/speculative_decoding/suffix/)는 n-gram 매칭과의 차이를 두 가지로 꼽는다.

- 요청 자신의 프롬프트와 출력뿐 **아니라** 이전 요청들의 응답에서도 매칭한다.
- 과거의 여러 등장 위치가 서로 다른 다음 토큰을 가리킬 때, 빈도를 세서 가장 그럴듯한 이어짐을 고른다.

## vLLM이 GPU용으로 다시 만든 이유

v0.33.0까지 vLLM의 `method="suffix"`는 모든 요청에 대해 매 단계 CPU에서 Arctic Inference의 suffix tree를 호출했다. 그러려면 매 단계 마지막으로 샘플링된 토큰이 호스트에 있어야 한다. 블로그 글에 따르면 그래서 이 기능은 예전 V1 model runner에서, async scheduling을 끈 상태로만 동작했다. Model Runner V2는 CPU 스케줄링과 GPU 실행을 겹치고, 디코드 루프에서 GPU를 기다리지 않는다. CPU drafter가 끼어들 자리가 없다. v0.34.0에서 V1이 제거되면서 drafter도 GPU로 옮겨야 했다.

v0.34.0의 speculator는 `vllm/v1/worker/gpu/spec_decode/suffix/speculator.py`에 있는 Triton 커널들이다. 디코드 단계마다 요청별로 정확히 `k`개의 draft 토큰을 두 가지 출처에서 만들고, 더 길게 매칭된 쪽을 쓴다.

**1. 요청 자신의 히스토리.** 커널이 요청 토큰의 가장 긴 suffix가 앞쪽 프롬프트나 출력에 나왔던 위치를 `suffix_decoding_max_tree_depth`(기본값 24) 토큰까지 찾는다. 여러 곳이면 가장 최근 위치를 고르고, 그 뒤에 이어졌던 토큰을 draft로 쓴다.

**2. 끝난 응답들의 corpus.** 요청이 끝나면 그 응답과 프롬프트의 마지막 세 토큰을 GPU 링 버퍼(기본 1M 토큰, 오래된 응답부터 덮어씀)에 붙인다. 프롬프트 세 토큰을 같이 저장하는 덕분에 응답의 *첫* 토큰들도 draft할 수 있다. 모든 위치는 직전 2토큰과 직전 4토큰을 키로 하는 해시 테이블 두 개에 인덱싱된다. 버킷마다 최근 문서 하나당 하나씩, 슬롯 8개를 둔다.

corpus에서 draft할 때는 요청의 마지막 2토큰과 마지막 4토큰을 해시해서 최대 16개의 후보 위치를 얻는다. 해시는 진입점일 뿐이다. 후보마다 요청과 거꾸로 비교해 실제 매칭 길이를 구하므로, 해시 충돌이나 이미 덮어쓴 항목은 길이 0이 되어 빠진다. 그다음 후보들이 **투표**한다. 매칭 길이 `L`마다, `L` 토큰 이상 일치한 후보들이 다음 토큰을 한 위치씩 다수결로 정한다. 투표 비율의 합이 가장 큰 체인이 이긴다.

성능에 영향을 주는 엔지니어링 선택도 몇 가지 있다.

- **고정 폭 draft.** draft는 항상 `k`개 토큰이다. 빈 슬롯은 마지막으로 샘플링된 토큰으로 채워서, CUDA graph와 async scheduling을 위해 텐서 shape을 고정한다.
- **호스트 동기화 없음.** draft 제안은 커널 몇 번 실행으로 끝난다. 블로그는 요청 1~256개 배치에서 GPU 시간 11~34µs라고 보고한다. 다만 drafter가 아직 CUDA graph를 쓰지 않아서, 실제로는 커널 실행 오버헤드 때문에 4K 컨텍스트에서 단계당 약 90µs가 든다.
- **suffix tree 대신 해시 인덱스.** 정확한 자료구조를 GPU에서 쓰려면 재구축이나 CPU 조율이 필요하다. 저자들은 이 선택의 비용을 재려고 요청 21,299개를 재생했다. 해시 인덱스는 단계당 평균 1.937 토큰, 정확한 탐색은 1.956 토큰이었다. 채택률을 1% 정도 포기한 셈이다.
- **작은 메모리 비용.** 기본값에서 corpus와 인덱스는 36MB를 쓴다. 요청별 토큰 히스토리로 `max_num_seqs × max_model_len × 4` 바이트가 추가된다.
- **통신 없이 모든 tensor-parallel rank가 같은 상태 유지.** rank들은 끝난 요청을 정렬된 순서로 받아들이고, 인덱스 갱신은 순서와 무관한 `atomic_max` 연산이다.

## 직접 돌려 보는 장난감 버전

실제 커널은 읽기 어려우니, 같은 아이디어를 순수 Python으로 작게 만들어 봤다. 토큰 대신 단어를 쓰고, "target 모델"은 미리 정해 둔 greedy 출력으로 대신해서 검증은 접두사 비교만 한다. 핵심 요소는 그대로 넣었다. 요청 자신의 히스토리에 대한 최장 suffix 매칭, 직전 2토큰과 4토큰으로 인덱싱하고 거꾸로 확장하는 corpus, 빈도 투표, 응답과 함께 저장하는 프롬프트 세 토큰이다.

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

Python 3.13에서의 출력:

```text
Seoul    tokens=21 steps=21 tokens/step=1.00
Busan    tokens=21 steps=5 tokens/step=4.20
Incheon  tokens=21 steps=5 tokens/step=4.20
Daegu    tokens=21 steps=5 tokens/step=4.20
edit     tokens=21 steps=6 tokens/step=3.50
```

첫 번째 도구 호출은 복사해 올 데가 없으니 단계마다 토큰 하나씩이다. 두 번째 호출부터는 corpus에 거의 같은 답이 들어 있다. 함께 저장한 프롬프트 문맥(`answer in JSON`) 덕분에 첫머리의 `{ "tool":`까지 draft된다. draft가 끊기는 곳은 도시 이름이 달라지는 부분뿐이다. `edit` 케이스는 빈 corpus로 돌린다. 고칠 JSON이 프롬프트에 들어 있으니 요청 자신의 히스토리가 draft를 만들어 낸다. 코드 편집에서 일어나는 패턴이 바로 이것이다.

물론 실제로는 이렇게 좋은 숫자가 나오지 않는다. 실제 토크나이저는 JSON을 더 잘게 쪼개고, 실제 모델은 이렇게 똑같이 반복하지 않는다. vLLM 블로그는 여러 워크로드를 섞어 재생했을 때 단계당 4.2가 아니라 1.937 토큰을 측정했다. 그래도 원리는 같다.

## vLLM에서 사용하기

아래는 v0.34.0 소스와 문서를 기준으로 했고, 옵션은 12월 8일에 나온 v0.35.0에서도 바뀌지 않았다. NVIDIA GPU가 필요해서 직접 실행하지는 않았다. draft 모델이나 추가 패키지는 필요 없다.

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

서버로 띄울 때 블로그는 adaptive verification을 켜고, Hopper 이전 GPU에서는 Triton attention 백엔드를 쓰라고 권한다. `--per-request-spec-decode-metrics` 플래그(문서에 experimental로 표시되어 있다)를 주면 응답마다 `mean_acceptance_length` 같은 채택 통계가 붙는다. 내 워크로드가 충분히 반복적인지 확인할 때 쓸 수 있다.

```bash
vllm serve Qwen/Qwen3-8B \
  --speculative-config '{"method": "suffix", "enable_adaptive_verification": true}' \
  --attention-backend TRITON_ATTN \
  --per-request-spec-decode-metrics summary
```

`SpeculativeConfig`(`vllm/config/speculative.py`)의 관련 키는 다음과 같다.

| 키 | 기본값 | 의미 |
|---|---|---|
| `num_speculative_tokens` | 8 (`min(8, max_tree_depth)`) | draft 길이. adaptive verification이 줄이지 않는 한 모든 슬롯을 검증한다 |
| `enable_adaptive_verification` | `false` | 비용 대비 가치가 있는 슬롯만 검증 |
| `suffix_decoding_max_tree_depth` | 24 | 최대 매칭 길이 |
| `suffix_decoding_corpus_tokens` | 1,048,576 | 요청 간 corpus 크기. `0`이면 각 요청 자신의 히스토리만 사용 |

예전 옵션인 `suffix_decoding_max_spec_factor`와 `suffix_decoding_min_token_prob`는 여전히 받아 주지만, 문서에는 deprecated이며 아무 효과가 없다고 되어 있다.

## 트레이드오프와 언제 쓸지

**adaptive verification 없이는 부하가 높을 때 오히려 느려진다.** 요청마다 슬롯 8개를 검증하는 데는 연산이 들고, 배치가 커지면 GPU는 더 이상 메모리 병목 상태가 아니다. NVIDIA L4에서 Qwen2.5-7B로 동시 요청 64개일 때 offline throughput은 기본 설정 suffix decoding이 초당 390.8 토큰, speculation 없이는 684.0 토큰이었다. adaptive verification을 켜면 806.8 토큰이었다. adaptive verification은 슬롯별 채택률을 온라인으로 학습해서 검증할 가치가 있는 슬롯만 검증한다. 대신 full CUDA graph가 필요하고(`--enforce-eager` 불가), 가변 길이 디코드 배치를 재생할 수 있는 attention 백엔드(Hopper의 FlashAttention 3 또는 `TRITON_ATTN`)가 필요하며, LoRA와 pipeline parallelism은 지원하지 않는다.

**이득은 반복의 정도에 달려 있다.** 블로그의 워크로드 표(동시 요청 32개, adaptive verification 사용)를 보면 경향이 보인다. RL rollout(GSM8K 프롬프트당 샘플 8개)은 speculation 없을 때보다 1.47배였고, 멀티턴 채팅은 1.14배, RAG/요약은 1.16배였다. 동시 요청이 많은 자유 형식 채팅이라면 블로그는 adaptive verification이나 다른 speculator를 권한다.

**corpus는 공유된다.** 모든 요청의 응답이 `cache_salt`나 LoRA adapter와 상관없이 하나의 corpus에 들어간다. 출력은 바뀌지 않지만 채택률, 따라서 디코딩 속도는 다른 요청이 무엇을 생성했는지에 좌우된다. 요청끼리 서로 영향을 주면 안 되는 환경이라면 `suffix_decoding_corpus_tokens: 0`으로 설정하자.

**seed를 고정한 샘플링도 재현되지 않는다.** corpus나 adaptive verification을 켜면 draft와 검증 슬롯 수가 다른 요청에 따라 달라지기 때문이다.

**첫 토큰까지의 시간(TTFT)이 늘어난다.** 요청 하나일 때 TTFT 중앙값이 speculation 없이 73ms, suffix decoding으로 126ms였다. 디코드 한 단계 정도의 차이다. 블로그는 다른 MRV2 speculative 방식에도 같은 비용이 있다고 설명한다.

**끝난 응답만 인덱싱한다.** Arctic Inference는 생성 중인 응답도 인덱싱했다. 동시에 들어온 여러 요청이 거의 같은 출력을 낼 때는 이쪽이 유리하다.

**벤치마크 범위가 좁다.** 공개된 숫자는 L4 GPU에서 Qwen2.5 모델 두 개로 한 번씩만 돌린 결과다. 실제로 의존하기 전에 자기 워크로드에서 측정해 보자.

## 정리

- Suffix decoding은 현재 suffix를 요청 자신의 텍스트, 그리고 과거 응답들과 매칭해서 draft를 만든다. draft 모델은 없고 target 모델이 여전히 모든 토큰을 검증하므로, 출력은 target 모델의 분포를 따른다.
- vLLM 0.34에서는 전부 GPU에서 돈다. 요청 자신의 히스토리 매칭, 끝난 응답을 담는 해시 인덱스 기반 1M 토큰 링 버퍼, 빈도 투표, 그리고 CUDA graph와 async scheduling에 맞춘 고정 폭 draft로 이루어져 있다.
- `speculative_config={"method": "suffix"}`로 켜고, 동시 요청이 몇 개를 넘는다면 `enable_adaptive_verification`도 함께 켜자.
- 반복이 많은 워크로드에 잘 맞는다. 에이전트 도구 호출, 코드 편집, 템플릿 JSON, RL rollout이 대표적이다. 출력이 거의 반복되지 않는다면 모델 기반 drafter를 쓰자.

## 참고 자료

- vLLM blog, "Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2" (2026-11-30): https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2
- Blog post Markdown source: https://github.com/vllm-project/vllm-project.github.io/blob/main/_posts/2026-11-30-suffix-decoding-mrv2.md
- vLLM suffix decoding docs: https://docs.vllm.ai/en/latest/features/speculative_decoding/suffix/
- vLLM adaptive verification docs: https://docs.vllm.ai/en/latest/features/speculative_decoding/adaptive_verification/
- vLLM implementation PR #60339: https://github.com/vllm-project/vllm/pull/60339
- vLLM on PyPI (0.34.0 and 0.35.0 source distributions): https://pypi.org/project/vllm/
- Oliaro et al., "SuffixDecoding: Extreme Speculative Decoding for Emerging AI Applications", arXiv:2411.04975: https://arxiv.org/abs/2411.04975
- Snowflake Arctic Inference: https://github.com/snowflakedb/ArcticInference
