---
title: "가중치 공간 샘플링: LLM 가중치에 노이즈를 넣고 greedy로 디코딩하면 temperature가 돌아온다"
tags: [ml, llm, sampling, decoding]
english_post: /blog/weight-space-sampling-perturbed-weights-greedy-decoding/
---

언어 모델에서 서로 다른 답 열여섯 개를 얻고 싶으면 보통 샘플링을 합니다. 가중치는 고정해 두고, 매 스텝 temperature에 따라 토큰을 무작위로 뽑습니다. temperature가 답이 얼마나 달라질지를 정합니다. 2026년 12월 16일에 올라온 프리프린트는 이것을 거꾸로 합니다. 원래 모델 주변에서 *모델*을 열여섯 개 뽑고(가중치에 작은 가우시안 노이즈를 더해서), 각각을 greedy로 디코딩합니다. 디코딩 중에는 무작위 선택이 전혀 없습니다.

논문은 [Sampling a Language Model by Perturbing Its Weights](https://arxiv.org/abs/2612.27227)이고, 저자는 Akshat Gupta, Alexander Lu, Janice May Lin, Marquita Ellis, Leshem Choshen, Gopala Anumanchipalli, Chun-Liang Li(UC Berkeley, IBM Research, Weizmann Institute of Science, Google)입니다. 핵심 주장은 두 방식이 놀랄 만큼 비슷하게 동작하고, 가중치 노이즈의 크기가 temperature 손잡이처럼 작동한다는 것입니다. 이 글에서는 왜 그래야 하는지 설명하고, 논문의 다음 토큰 실험을 CPU에서 135M 파라미터 모델로 다시 만들어 보고, 이 비유가 어디서 깨지는지 정리합니다.

## 배경: 무작위성을 넣을 수 있는 두 자리

보통의 샘플링은 다음 토큰 v를 `softmax(z / T)`에서 뽑습니다. `z`는 logit, `T`는 temperature입니다. 잘 알려진 동치 형태가 있는데, Gumbel-max trick입니다. 모든 logit에 서로 독립인 Gumbel 노이즈를 더하고 argmax를 고르는 것입니다.

```text
token-space sampling:  v = argmax_u [ z(x)_u + T * G_u ],   G_u ~ Gumbel(0, 1), i.i.d.
```

논문의 *가중치 공간 샘플링*(weight-space sampling, WSS)은 노이즈를 logit에서 가중치로 옮깁니다. 모든 파라미터 텐서 `W`에 대해:

```text
W~ = W + s * RMS(W) * eps,   RMS(W) = ||W||_F / sqrt(numel(W)),   eps_ij ~ N(0, 1)
```

노이즈는 텐서마다 자기 RMS로 스케일됩니다. 그래서 `s`는 *상대* 강도이고, 큰 임베딩 행렬에도 작은 norm 벡터에도 같은 의미를 가집니다. 이렇게 흔든 모델로 greedy 디코딩을 합니다. 답 하나당 한 번 뽑으면, 그 답의 모든 토큰은 생성을 시작하기 전에 이미 정해집니다.

논문은 이런 섭동 아래에서 각 토큰이 1등을 하는 빈도를 모델의 **top-1 분포** `q_s(v | x)`라고 부릅니다. 질문은 `q_s`가 `softmax(z / T)`와 얼마나 닮았느냐입니다.

## 가중치 노이즈가 temperature처럼 동작하는 이유

논문 3.2절은 1차 근사로 설명합니다. 작은 섭동 `delta = s * eta`에 대해 logit을 테일러 전개하면 이렇습니다.

```text
z(theta + s*eta) ≈ z(theta) + s * J(theta) eta = z(theta) + s * G_w
```

`J`는 가중치에 대한 logit의 Jacobian입니다. `G_w = J eta`는 가우시안 변수들의 선형 결합이므로 그 자체로 평균 0인 가우시안 벡터입니다. Gumbel-max 형태와 나란히 놓으면, WSS는 대략 "logit에 `s`배 한 노이즈를 더하고 argmax를 고르는 것"입니다. `s`가 정확히 `T` 자리에 있습니다. `T`가 커질 때처럼 `s`가 커지면 순위가 낮은 토큰이 더 자주 이깁니다.

같은 논리로 둘이 어디서 달라질 수밖에 없는지도 보입니다.

1. **노이즈가 i.i.d.가 아닙니다.** Gumbel 노이즈는 토큰마다 독립이고 분포가 같습니다. `G_w`는 토큰마다 분산이 다르고, 성분끼리 상관되어 있습니다. 그래서 섭동은 순위가 낮은 토큰을 높은 토큰 위로 올릴 수 있습니다. temperature는 토큰 순서를 유지하므로 이런 일이 절대 없습니다.
2. **선형 근사는 `s`가 작을 때만 맞습니다.** 강도가 커지면 고차 항이 중요해지고, `q_s`는 어떤 temperature 곡선에서도 멀어집니다.
3. **노이즈는 `J(theta)`를 통해 프롬프트에 따라 달라집니다.** 그래서 같은 `s`라도 프롬프트마다 대응하는 temperature가 다릅니다.

## 논문이 보고한 결과

이 절의 숫자는 모두 논문에서 인용한 것이고, 제가 재현하지 않았습니다.

- **다음 토큰 분포 일치.** 사실 회상 프롬프트 1,000개(LAMA T-REx, PopQA)에 대해 프롬프트당 섭동 모델 1,000개를 뽑았더니, 가장 잘 맞는 temperature가 `s`와 함께 올라갔습니다. Qwen3-8B-Base에서 `s = 0.005`일 때 87.9 %의 프롬프트가 `T* = 0`에 가장 잘 맞았습니다. `s = 0.025`에서는 75.8 %가 `T* = 0.3`에 맞았습니다. `s = 0.15`에서 가장 흔한 값은 `T* = 0.8`이지만 그 비율은 56.1 %뿐이었습니다(OLMo-3-7B-Instruct는 41.9 %). 남는 divergence는 `s`와 함께 커지고 split-half 기준선(처음 500회 대 마지막 500회)보다 높게 유지됩니다. 즉 이 차이는 단순한 샘플링 노이즈가 아닙니다.
- **여러 토큰 과제.** OLMo-3-7B-Instruct와 Qwen3-8B로 MBPP+, LiveCodeBench, MathArena에서 각 방식을 pass@16이 가장 좋은 설정끼리 비교했습니다(Table 1). OLMo에서는 세 벤치마크 모두 pass@16 차이가 1.62 포인트 이내였습니다. Qwen3-8B에서는 WSS가 코딩 벤치마크 둘에서 앞섰지만(MBPP+ +3.54, LiveCodeBench +1.56), MathArena에서는 6.02 포인트 뒤졌습니다. MathArena에서는 WSS 생성의 28.6 %가 토큰 한도에 걸렸는데, greedy 디코딩의 전형적인 반복 문제입니다.
- **둘을 합치기.** 섭동된 모델에서 적당한 temperature로 토큰을 샘플링하면 코딩 비교 네 개에서 pass@16이 1.23–2.34 포인트 올랐습니다. MathArena에서는 temperature만 쓴 경우와의 차이를 대부분 메웠습니다(Qwen: 36.11 % → 40.97 %, temperature만 쓰면 43.06 %).
- **norm 층만으로 충분.** LayerNorm/RMSNorm 가중치만 흔들어도(연구한 모델에서 파라미터의 0.01 % 미만) `s`를 다시 맞추면 전체 가중치를 흔든 top-1 분포를 재현합니다. Qwen3-8B에서 `s_norm = 0.05`는 `s_full = 0.025`, `0.10`은 `0.05`, `0.15`는 `0.075`에 대응했고, median JSD는 0.000–0.047 nats였습니다.

저자들은 이 결과를 다른 두 연구 흐름과 연결합니다. 하나는 evolution strategies입니다. 이 방법은 섭동된 모델의 greedy rollout으로 탐색하고, GRPO는 토큰 샘플링으로 탐색합니다. 다른 하나는 모델의 섭동된 사본들을 서빙하고 그 보상으로 학습하는 "population serving"입니다. 둘 다 논문의 논증이고, 제가 시험한 것은 아닙니다.

## CPU에서 다음 토큰 실험 재현하기

논문의 모델은 7–8B입니다. 저는 [`HuggingFaceTB/SmolLM2-135M`](https://huggingface.co/HuggingFaceTB/SmolLM2-135M)(base 모델, Apache-2.0, revision `93efa2f`)을 썼습니다. 논문의 모델처럼 RMSNorm 층이 있고, 입력 임베딩과 출력 head가 묶여(tied) 있어서 `model.embed_tokens.weight`를 흔들면 둘 다 흔들립니다. 공식 코드 공개는 찾지 못해서, 아래 스크립트는 논문 2절의 식을 그대로 따라 모든 파라미터 텐서를 흔듭니다.

환경: Python 3.13.18, torch 2.16.0+cpu, transformers 5.27.1, CPU 코어 2개. 설정당 200회 뽑으면 스크립트 전체가 약 19분 걸립니다. 1회당 약 1초 중 대부분은 134.5M개 가중치에 대한 노이즈 생성이고, 프롬프트 8개의 forward는 약 0.1초입니다. 빨리 돌려 보려면 `python wss.py 20`을 실행하세요.

```python
# Weight-space sampling on CPU with SmolLM2-135M.
# Perturb every weight tensor W by s * RMS(W) * N(0, 1), take the perturbed
# model's top-1 next token, and compare the resulting frequencies with the
# original model's softmax at different temperatures.
import sys, time, statistics
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

torch.manual_seed(0)
MODEL = "HuggingFaceTB/SmolLM2-135M"
DRAWS = int(sys.argv[1]) if len(sys.argv) > 1 else 200
TEMPS = [0.0, 0.3, 0.6, 0.8, 1.0, 1.2, 1.5]
PROMPTS = [
    "The capital of France is",
    "The Eiffel Tower is located in the city of",
    "Albert Einstein was born in the country of",
    "The chemical symbol for gold is",
    "The largest planet in the solar system is",
    "The Python programming language was created by",
    "The author of the novel Nineteen Eighty-Four is",
    "Mount Everest is located on the border between Nepal and",
]

tok = AutoTokenizer.from_pretrained(MODEL)
tok.pad_token = tok.eos_token
tok.padding_side = "right"  # pads come after the prompt, so causal attention ignores them
model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).eval()
batch = tok(PROMPTS, return_tensors="pt", padding=True)
last = batch.attention_mask.sum(1) - 1  # index of each prompt's last real token

params = dict(model.named_parameters())
originals = {n: p.detach().clone() for n, p in params.items()}
rms = {n: p.detach().pow(2).mean().sqrt() for n, p in params.items()}
norm_names = [n for n in params if "norm" in n]


@torch.inference_mode()
def next_logits():
    out = model(**batch).logits  # [prompts, seq, vocab]
    return out[torch.arange(len(PROMPTS)), last]


@torch.inference_mode()
def perturb(s, names, gen):
    for n in names:
        noise = torch.randn(params[n].shape, generator=gen)
        params[n].copy_(originals[n] + s * rms[n] * noise)


@torch.inference_mode()
def restore(names):
    for n in names:
        params[n].copy_(originals[n])


def sample_top1(s, names, draws, seed):
    """winners[d, i] = top-1 token of perturbed model d for prompt i."""
    gen = torch.Generator().manual_seed(seed)
    winners = []
    for _ in range(draws):
        perturb(s, names, gen)
        winners.append(next_logits().argmax(-1))
    restore(names)
    return torch.stack(winners)


def frequencies(winners):
    """q[i, v] = fraction of perturbed models that put token v first for prompt i."""
    q = torch.zeros(len(PROMPTS), model.config.vocab_size)
    for i in range(len(PROMPTS)):
        q[i] += torch.bincount(winners[:, i], minlength=q.shape[1]).float()
    return q / len(winners)


def jsd(p, q):
    """Jensen-Shannon divergence in nats, over the full vocabulary."""
    m = 0.5 * (p + q)
    def kl(a, b):
        mask = a > 0
        return (a[mask] * (a[mask] / b[mask]).log()).sum().item()
    return 0.5 * kl(p, m) + 0.5 * kl(q, m)


base = next_logits()
greedy = base.argmax(-1)


def temp_dist(T):
    if T == 0:
        return torch.nn.functional.one_hot(greedy, base.shape[-1]).float()
    return torch.softmax(base / T, dim=-1)


p_T = {T: temp_dist(T) for T in TEMPS}

print(f"torch {torch.__version__}, {DRAWS} draws per setting, {len(PROMPTS)} prompts")
print(f"{sum(p.numel() for p in params.values()):,} parameters, "
      f"{sum(params[n].numel() for n in norm_names):,} in norm layers")

for i, prompt in enumerate(PROMPTS):
    print(f"  [{i}] {prompt!r} -> greedy {tok.decode([int(greedy[i])])!r} "
          f"(p={float(p_T[1.0][i, greedy[i]]):.2f})")

print("\n== Full-weight perturbation ==")
print("   s  | best T per prompt          | median min-JSD | split-half JSD | top-1 != greedy")
full = {}
for s in [0.01, 0.025, 0.05, 0.075, 0.1]:
    t0 = time.time()
    winners = sample_top1(s, list(params), DRAWS, seed=1)
    full[s] = frequencies(winners)
    # sampling-noise baseline: first half of the draws vs second half
    first, second = frequencies(winners[: DRAWS // 2]), frequencies(winners[DRAWS // 2:])
    best_T, best_j, split = [], [], []
    for i in range(len(PROMPTS)):
        j = {T: jsd(full[s][i], p_T[T][i]) for T in TEMPS}
        T_star = min(j, key=j.get)
        best_T.append(T_star)
        best_j.append(j[T_star])
        split.append(jsd(first[i], second[i]))
    changed = 1 - full[s][torch.arange(len(PROMPTS)), greedy].mean().item()
    print(f"{s:5.3f} | {' '.join(f'{t:.1f}' for t in best_T)} | "
          f"{statistics.median(best_j):14.3f} | {statistics.median(split):14.3f} | "
          f"{changed:6.1%}   ({time.time() - t0:.0f}s)")

i = 0
print(f"\nPrompt: {PROMPTS[i]!r}")
for s in [0.05, 0.1]:
    top = full[s][i].topk(4)
    shown = ", ".join(f"{tok.decode([int(v)])!r} {float(p):.2f}" for p, v in zip(*top))
    print(f"  top-1 freq, s={s}: {shown}")
for T in [0.6, 1.0]:
    top = p_T[T][i].topk(4)
    shown = ", ".join(f"{tok.decode([int(v)])!r} {float(p):.2f}" for p, v in zip(*top))
    print(f"  softmax,   T={T}: {shown}")

print("\n== Norm-layer-only perturbation ==")
print("s_norm | closest s_full (median JSD) | top-1 != greedy")
for s_norm in [0.025, 0.05, 0.1, 0.15, 0.2]:
    q = frequencies(sample_top1(s_norm, norm_names, DRAWS, seed=3))
    med = {s: statistics.median(jsd(q[i], full[s][i]) for i in range(len(PROMPTS)))
           for s in full}
    s_best = min(med, key=med.get)
    changed = 1 - q[torch.arange(len(PROMPTS)), greedy].mean().item()
    print(f"{s_norm:6.3f} | {s_best:5.3f} ({med[s_best]:.3f})               | {changed:6.1%}")
```

`python wss.py`의 출력(200회, 모델 로딩 진행 막대는 제거):

```text
torch 2.16.0+cpu, 200 draws per setting, 8 prompts
134,515,008 parameters, 35,136 in norm layers
  [0] 'The capital of France is' -> greedy ' the' (p=0.26)
  [1] 'The Eiffel Tower is located in the city of' -> greedy ' Paris' (p=0.88)
  [2] 'Albert Einstein was born in the country of' -> greedy ' his' (p=0.70)
  [3] 'The chemical symbol for gold is' -> greedy ' Au' (p=0.80)
  [4] 'The largest planet in the solar system is' -> greedy ' Jupiter' (p=0.53)
  [5] 'The Python programming language was created by' -> greedy ' Guid' (p=0.72)
  [6] 'The author of the novel Nineteen Eighty-Four is' -> greedy ' a' (p=0.12)
  [7] 'Mount Everest is located on the border between Nepal and' -> greedy ' India' (p=0.33)

== Full-weight perturbation ==
   s  | best T per prompt          | median min-JSD | split-half JSD | top-1 != greedy
0.010 | 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 |          0.000 |          0.000 |   1.2%   (179s)
0.025 | 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.6 |          0.002 |          0.000 |   6.4%   (178s)
0.050 | 0.6 0.0 0.6 0.8 0.6 0.8 0.0 0.6 |          0.031 |          0.011 |  19.4%   (182s)
0.075 | 0.6 0.8 0.8 1.0 0.8 0.8 0.6 0.8 |          0.086 |          0.039 |  42.8%   (180s)
0.100 | 0.6 1.0 1.0 1.2 1.0 1.0 0.6 1.0 |          0.195 |          0.077 |  67.1%   (180s)

Prompt: 'The capital of France is'
  top-1 freq, s=0.05: ' the' 0.80, ' Paris' 0.14, ' located' 0.04, ' situated' 0.01
  top-1 freq, s=0.1: ' the' 0.52, ' a' 0.13, ' Paris' 0.12, ' located' 0.08
  softmax,   T=0.6: ' the' 0.67, ' Paris' 0.12, ' located' 0.08, ' called' 0.03
  softmax,   T=1.0: ' the' 0.26, ' Paris' 0.09, ' located' 0.07, ' called' 0.04

== Norm-layer-only perturbation ==
s_norm | closest s_full (median JSD) | top-1 != greedy
 0.025 | 0.010 (0.000)               |   2.1%
 0.050 | 0.025 (0.003)               |   6.9%
 0.100 | 0.050 (0.019)               |  28.8%
 0.150 | 0.075 (0.068)               |  61.9%
 0.200 | 0.100 (0.121)               |  81.8%
```

읽는 법:

- **여기서도 `s`가 temperature 손잡이처럼 동작합니다.** 모든 프롬프트에서 가장 잘 맞는 temperature가 `s`와 함께 올라갑니다. `s = 0.025`에서는 8개 중 7개가 `T* = 0`, `s = 0.05`에서는 8개 중 6개가 0.6–0.8, `s = 0.1`에서는 8개 모두 0.6–1.2입니다. top-1이 섭동 전 greedy 토큰과 다른 비율은 1.2 %에서 67.1 %로 늘어납니다. 모델이 다르므로 `s` 값 자체는 논문의 7–8B 모델에서 그대로 옮겨 오지 않습니다.
- **`s`가 커질수록 일치도가 나빠집니다.** 가장 좋은 JSD의 median이 0.002에서 0.195 nats로 오릅니다. `s = 0.05`부터는 split-half 기준선보다 분명히 높습니다. 논문 Figure 3b와 같은 패턴이지만, 프롬프트 8개와 200회로 측정한 것입니다.
- **순위가 바뀝니다.** "The capital of France is"에서 `s = 0.1`일 때 `' a'`가 13 %의 확률로 이기지만, 어떤 temperature에서도 softmax 상위 4개에 들지 않습니다. temperature로는 토큰을 순위에서 끌어올릴 수 없지만, 가중치 노이즈로는 가능합니다.
- **norm만 흔들어도 `s`를 다시 맞추면 전체 가중치 분포가 재현됩니다.** 여기서는 `s_norm = 0.05 / 0.10 / 0.15`가 `s_full = 0.025 / 0.05 / 0.075`에 가장 잘 맞았습니다. 논문이 Qwen3-8B에서 보고한 것과 같은 2배 비율입니다. 다만 격자가 거칠고, 프롬프트가 8개뿐이고, 모델도 다르므로 정확히 일치한 데에 큰 의미를 두지는 않겠습니다. 또 여기서 norm 가중치는 134.5M 중 35,136개로 **0.026 %**이지 "0.01 % 미만"이 아닙니다. 논문의 비율은 더 큰 모델 기준입니다.

## 1차 근사 설명을 직접 확인하기

선형 근사는 샘플링 없이도 확인할 수 있습니다. `torch.func.jvp`는 forward-mode 한 번으로 `J eta`(`s` 1단위당 logit 노이즈 `G_w`)를 계산합니다. 스크립트는 그다음 실제 logit 변화와 `s * J eta`를 비교합니다. torch 2.16의 CPU SDPA attention 커널에는 forward-mode AD 규칙이 없어서 eager attention으로 모델을 불러옵니다. 1분 정도 걸립니다.

```python
# Is weight noise really "noise on the logits"? Compare the true change in the
# logits, z(theta + s*eta) - z(theta), with the first-order prediction s * J(theta) eta,
# computed with a Jacobian-vector product (torch.func.jvp).
import torch
from torch.func import functional_call, jvp
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "HuggingFaceTB/SmolLM2-135M"
tok = AutoTokenizer.from_pretrained(MODEL)
# eager attention: the CPU SDPA kernel has no forward-mode AD (jvp) rule
model = AutoModelForCausalLM.from_pretrained(
    MODEL, dtype=torch.float32, attn_implementation="eager").eval()
ids = tok("The capital of France is", return_tensors="pt").input_ids
theta = {n: p.detach() for n, p in model.named_parameters()}
rms = {n: p.pow(2).mean().sqrt() for n, p in theta.items()}


def logits(params):
    return functional_call(model, params, (ids,)).logits[0, -1]


def draw_eta(gen):
    return {n: rms[n] * torch.randn(p.shape, generator=gen) for n, p in theta.items()}


gen = torch.Generator().manual_seed(0)
z0 = logits(theta).detach()
top = z0.topk(4).indices
names = [tok.decode([int(v)]) for v in top]

# 1) Shape of the induced logit noise G_w = J eta, over 32 independent eta draws.
samples = []
for _ in range(32):
    _, g_w = jvp(logits, (theta,), (draw_eta(gen),))
    samples.append(g_w[top])
G = torch.stack(samples)  # [draws, 4 tokens]
print("logit gaps to the top token:", [round(float(z0[top[0]] - z0[v]), 2) for v in top])
print("std of G_w per token:       ", [round(float(x), 2) for x in G.std(0)], names)
print("corr(G_w[top1], G_w[top2]): ", round(float(torch.corrcoef(G[:, :2].T)[0, 1]), 2))
# What decides a flip is the noise on the *gap* between the top token and a rival.
print("std of G_w[top1] - G_w[k]:  ", [round(float(x), 2) for x in (G[:, :1] - G).std(0)])

# 2) Where the first-order picture breaks: true logit change vs s * J eta.
eta = draw_eta(gen)
_, g_w = jvp(logits, (theta,), (eta,))
print("\n   s  | rel. error of linear model | top-1 (true) | top-1 (linear)")
with torch.no_grad():
    for s in [0.01, 0.025, 0.05, 0.1, 0.2]:
        z_true = logits({n: theta[n] + s * eta[n] for n in theta})
        z_lin = z0 + s * g_w
        err = (z_true - z_lin).norm() / (z_true - z0).norm()
        print(f"{s:5.3f} | {float(err):26.2f} | {tok.decode([int(z_true.argmax())])!r:>12} "
              f"| {tok.decode([int(z_lin.argmax())])!r:>14}")
```

```text
logit gaps to the top token: [0.0, 1.03, 1.28, 1.79]
std of G_w per token:        [34.77, 26.78, 42.33, 34.85] [' the', ' Paris', ' located', ' called']
corr(G_w[top1], G_w[top2]):  0.76
std of G_w[top1] - G_w[k]:   [0.0, 22.56, 20.2, 17.25]

   s  | rel. error of linear model | top-1 (true) | top-1 (linear)
0.010 |                       0.02 |       ' the' |         ' the'
0.025 |                       0.05 |       ' the' |         ' the'
0.050 |                       0.14 |       ' the' |         ' the'
0.100 |                       3.70 |       ' the' |       ' Paris'
0.200 |                       3.46 | '\n\n               ' |         ' Nan'
```

논문이 단 두 가지 단서가 구체적으로 보입니다.

- **유도된 노이즈는 비등방적이고 상관이 강합니다.** 토큰별 표준편차가 다르고(26.8–42.3), `' the'`와 `' Paris'`의 노이즈 상관은 0.76입니다. 노이즈의 상당 부분은 이 logit들을 함께 움직이고, 모두에게 똑같이 더해진 이동은 argmax를 바꾸지 않습니다. 중요한 것은 *차이(gap)*에 걸리는 노이즈로, `s` 1단위당 표준편차가 약 22.6입니다. `s = 0.05`에서는 약 1.1 logit이고, 실제 gap은 1.03입니다. 위의 샘플링 실행에서 `' Paris'`가 14 %의 확률로 이긴 것과 맞아떨어집니다.
- **선형 모델은 `s = 0.05` 정도까지 맞다가 갑자기 무너집니다.** 상대 오차가 `s` 0.05까지는 2 %, 5 %, 14 %입니다. `s = 0.1`에서는 370 %이고, 선형 모델은 top-1까지 틀리게 예측합니다. 프롬프트 하나, 노이즈 한 번이므로 정확한 경계값은 예시로만 보세요. 그래도 이 전환 구간은 첫 실험에서 JSD 일치도가 나빠지기 시작하는 구간과 겹칩니다.

## 전체 생성

섭동된 모델 네 개의 greedy 이어쓰기와 temperature 샘플 네 개를 나란히 봅니다. 몇 초면 끝납니다.

```python
# Multi-token: greedy continuations from four perturbed copies of the model
# (one weight draw per continuation), next to four temperature samples.
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "HuggingFaceTB/SmolLM2-135M"
tok = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).eval()
ids = tok("def is_even(n):", return_tensors="pt").input_ids
params = dict(model.named_parameters())
originals = {n: p.detach().clone() for n, p in params.items()}
norm_names = [n for n in params if "norm" in n]


def generate(**kw):
    out = model.generate(ids, max_new_tokens=16, pad_token_id=tok.eos_token_id, **kw)
    return repr(tok.decode(out[0, ids.shape[1]:]))


@torch.inference_mode()
def perturbed_greedy(s, names, seed):
    gen = torch.Generator().manual_seed(seed)
    for n in names:  # draw one nearby model ...
        p = originals[n]
        params[n].copy_(p + s * p.pow(2).mean().sqrt() * torch.randn(p.shape, generator=gen))
    text = generate(do_sample=False)  # ... and decode it greedily
    for n in names:
        params[n].copy_(originals[n])
    return text


print("greedy:        ", generate(do_sample=False))
torch.manual_seed(0)
for k in range(4):
    print(f"T=0.8   #{k}:    ", generate(do_sample=True, temperature=0.8, top_k=0, top_p=1.0))
for k in range(4):
    print(f"s=0.05  #{k}:    ", perturbed_greedy(0.05, list(params), seed=k))
for k in range(4):
    print(f"s_norm=0.1 #{k}: ", perturbed_greedy(0.1, norm_names, seed=k))
```

```text
greedy:         '\n    if n % 2 == 0:\n        return True\n    else:'
T=0.8   #0:     ' # check if the number is even or not\n    return n%2 == '
T=0.8   #1:     '\n        return n % 2 == 0\n\ndef find_odd('
T=0.8   #2:     '\n    if n%2==0:\n        return True\n\n    for i in range'
T=0.8   #3:     '\n\treturn n % 2 == 0\n\n\n# This function calculates'
s=0.05  #0:     '\n    return n % 2 == 0\n\ndef is_prime('
s=0.05  #1:     '\n    return n == n\n\ndef is_even(n):\n    return'
s=0.05  #2:     '\n        return n % 2 == 0\n\n    # is_odd(n'
s=0.05  #3:     '\n    return n % 2 == 0\n\nprint(is_even'
s_norm=0.1 #0:  '\n    """\n    Returns: True if the number is even\n    """\n    return n'
s_norm=0.1 #1:  '\n    if n % 2 == 0:\n        return True\n    else:'
s_norm=0.1 #2:  '\n    if n % 2:\n        return False\n    else:\n        return True'
s_norm=0.1 #3:  '\n    if n % 2 == 0:\n        return False\n    else:'
```

섭동된 모델들은 temperature처럼 서로 다르고 대체로 그럴듯한 프로그램을 냅니다. 여덟 개 중 두 개는 틀렸습니다(`return n == n`, 그리고 짝수에 `False`를 돌려주는 버전). 135M base 모델에 방식당 샘플 네 개이므로, 이것은 메커니즘이 동작한다는 것만 보여 줄 뿐 품질에 대한 증거는 아닙니다. 품질에 대한 증거는 논문의 pass@k 비교입니다.

## 트레이드오프와 쓸모 있는 경우

- **샘플당 비용.** 전체 가중치를 한 번 뽑으려면 모든 가중치에 대한 노이즈를 만들고, 되돌리기 위해 깨끗한 사본을 들고 있어야 합니다. 제 CPU에서는 forward 0.1초에 비해 한 번 뽑는 데 약 1초가 걸렸습니다. 서버라면 요청마다 별도의 가중치 세트가 필요하다는 뜻이기도 합니다. norm만 흔드는 WSS는 여기서 한 번에 약 3만 5천 개의 숫자만 바꿉니다. 논문이 이것을 WSS를 위한 파라미터 효율적인 방법이라고 부르는 이유입니다. 논문이 아닌 제 의견을 덧붙이면, 일반적인 배치 커널은 배치 전체가 norm 가중치 벡터 하나를 공유하므로 요청별 norm 가중치에는 여전히 커널이나 프레임워크 지원이 필요합니다.
- **결정성.** 답 하나당 한 번 뽑는다면, 노이즈 seed와 `s`가 응답 전체를 결정하고 디코딩 자체는 greedy입니다. 특정 변형을 다시 재생하고 싶을 때 유용합니다. 비트 단위로 재현하려면 여전히 결정적인 커널이 필요합니다.
- **greedy의 실패 양상이 돌아옵니다.** 논문에서 WSS가 크게 진 유일한 경우(MathArena의 Qwen3-8B)에는 생성의 28.6 %가 토큰 한도에 걸렸고, 저자들은 이를 greedy 반복 탓으로 봅니다. 섭동 위에 적당한 temperature를 얹으면 그 차이가 대부분 메워집니다.
- **`s`는 모델마다 보정해야 합니다.** 쓸모 있는 `s` 범위는 논문에서도 모델에 따라 달랐고, SmolLM2-135M에서는 또 달랐습니다. norm만 흔드는 변형에는 그에 맞는 더 큰 `s`가 필요합니다.
- **정확히 맞출 수 있는 temperature가 아닙니다.** 가중치 노이즈는 토큰 순서를 바꾸고 프롬프트에 따라 달라집니다. 정확한 분포가 필요하다면(예를 들어 speculative decoding의 수락 판정이나 likelihood 기반 점수), 토큰 공간 샘플링이 맞는 도구입니다.

## 정리

- 무작위성을 디코딩 단계에서 가중치로 옮길 수 있습니다. 1차 근사에서는 logit에 걸리는 상관된 가우시안 노이즈가 되고, `s`가 `T`의 역할을 합니다.
- CPU에서 135M 모델로 돌려 보니 논문의 다음 토큰 결과가 정성적으로 나타났습니다. 가장 잘 맞는 `T`가 `s`와 함께 올라가고, `s`가 커지면 일치도가 나빠지고, 토큰 순서가 바뀌고, norm만 흔든 노이즈가 `s`를 약 2배로 다시 맞추면 전체 가중치 노이즈와 맞았습니다.
- 여러 토큰 과제 결과(7–8B 모델에서 코드와 수학의 비슷한 pass@16)는 논문이 보고한 결과이고, 제가 재현하지 않았습니다.

## 참고 자료

- Gupta, Lu, Lin, Ellis, Choshen, Anumanchipalli, Li. *Sampling a Language Model by Perturbing Its Weights.* arXiv:2612.27227v1, 2026-12-16 제출. https://arxiv.org/abs/2612.27227
- SmolLM2-135M 모델 카드. https://huggingface.co/HuggingFaceTB/SmolLM2-135M
- `torch.func.jvp` 문서. https://docs.pytorch.org/docs/stable/generated/torch.func.jvp.html
- Maddison, Tarlow, Minka. *A\* Sampling* (Gumbel-max 배경), NeurIPS 2014. https://arxiv.org/abs/1411.0030
- Plappert et al. *Parameter Space Noise for Exploration.* arXiv:1706.01905. https://arxiv.org/abs/1706.01905
