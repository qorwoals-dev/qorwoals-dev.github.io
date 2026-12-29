---
title: "Gumbo: 공유 Gumbel 노이즈로 높은 temperature에서도 손실 없는 speculative sampling"
tags: [ml, speculative-decoding, llm-inference, sampling]
english_post: /blog/gumbo-shared-gumbel-speculative-sampling-high-temperature/
---

EAGLE-3를 비롯한 대부분의 실서비스용 speculative decoder는 greedy하게 draft를 만듭니다. drafter가 상위 토큰을 제안하고, dynamic draft tree가 유망한 가지만 남기고, target 모델이 이를 검증합니다. target이 거의 결정적일 때는 잘 동작합니다. 그런데 RL rollout, best-of-N, 합성 데이터 생성처럼 temperature 1.0 이상으로 샘플링하는 작업에서는 acceptance가 빠르게 떨어집니다. 2026년 12월 28일 arXiv에 올라온 *Gumbo: Gumbel Optimized High-Temperature Speculative Sampling*(Jonah Yi, Daniel Y. Fu, Yu-Xiang Wang; UC San Diego, Together AI)은 세 가지를 다룹니다. greedy drafting이 높은 temperature에서 왜 막히는지, 가장 쉬운 해법(dynamic tree에 샘플링한 draft를 넣는 것)이 왜 출력 분포를 조용히 망가뜨리는지 설명하고, verifier를 스텝당 O(|V|) 비용의 shared-Gumbel coupling으로 바꿉니다.

방법의 핵심은 NumPy 몇 줄이면 됩니다. 그래서 이 글에서는 직접 구현해서 논문의 주장을 디코딩 위치 하나 단위로 확인합니다. 손실 없음(losslessness), 정확한 acceptance 공식, reranking 편향, 높은 temperature에서의 동작을 차례로 봅니다. LLM 속도 향상 수치는 논문의 숫자이고, 다시 돌려 보지 않았습니다.

## 배경: draft를 검증하는 세 가지 방법

Speculative decoding은 가벼운 모델 q로 토큰을 draft하고, target 모델 p로 한 번의 병렬 forward에서 검증합니다. 각 위치에서 verifier는 분포가 정확히 p인 토큰을 내보내야 하고, 그러면서 draft와 최대한 자주 일치해야 합니다.

- **Speculative sampling**(Leviathan et al.; Chen et al.)은 draft x ~ q를 샘플링하고, 확률 min(1, p(x)/q(x))로 accept합니다. reject되면 잔차 분포 norm(max(0, p − q))에서 다시 샘플링합니다. acceptance 확률은 1 − TV(p, q)이고, draft가 하나인 방식 중에서는 이게 최선입니다. 단, drafter가 실제로 사용한 확률 q(x)가 필요합니다.
- **Greedy drafting**은 q의 상위 k개 토큰을 제안하고, i번째 draft를 그 토큰의 target 확률로 accept합니다. 논문은 acceptance 확률이 target 확률 상위 k개의 합을 넘을 수 없다는 것을 증명합니다(Proposition 1). drafter가 완벽해도(q = p) 이 상한에 걸리고, Proposition 2는 temperature가 올라갈수록 이 상한이 엄격하게 줄어든다는 것을 보입니다.
- **Dynamic draft tree**(EAGLE-2, EAGLE-3)는 후보를 확장한 뒤 draft 확률로 *rerank*해서, 검증할 토큰 수를 고정 예산(논문의 EAGLE-3 실험에서는 60개) 안에 맞춥니다.

논문의 요점은 뒤의 두 방법이 샘플링한 draft와 섞이지 않는다는 것입니다. q에서 비복원으로 k개 토큰을 뽑은 뒤 q 기준으로 정렬하면, 첫 번째 후보는 더 이상 q를 따르지 않습니다(Proposition 3). 그러면 speculative sampling이 엉뚱한 확률로 나누게 됩니다. 올바른 주변분포를 열거로 계산하려면 순서 있는 추출 |V|!/(|V| − k)!가지를 모두 더해야 합니다. 논문은 Vicuna-13B, k = 2에서 이 계산이 draft 하나당 124.140 s 걸린다고 측정했고, Gumbo는 0.173 ms였습니다(Table 1).

## Gumbo의 동작 방식

Gumbo는 Gumbel-max trick에 기반합니다. G_w가 i.i.d. Gumbel(0, 1)이면 argmax_w (log p_w + G_w)는 p에서 뽑은 정확한 샘플이고, log q_w + G_w의 top-k는 q에서 비복원으로 뽑은 k개 토큰의 정확한 샘플입니다(Kool et al.의 Gumbel-top-k trick). Gumbo는 위치마다 노이즈 벡터 G를 **하나만** 뽑아서 양쪽에 같이 씁니다.

```text
drafting:      x_1..x_k = top-k over w of  log q(w) + G_w
verification:  y        = argmax over w of log p(w) + G_w
               accept if y is in {x_1..x_k}; output y either way
```

출력은 y이고, y는 p와 G에만 의존합니다. 그래서 drafter가 무엇을 했든 y ~ p입니다(Proposition 6). verifier는 q를 전혀 보지 않습니다. 이 성질을 *drafter invariance*라고 부르고, draft가 하나인(k = 1) 버전의 coupling은 Daliri et al.에서 나왔습니다. 덕분에 dynamic tree는 정확성을 깨지 않고 원하는 어떤 점수로든 후보를 rerank하거나 가지치기할 수 있습니다. 모든 draft가 reject되어도 잔차 분포에서 다시 샘플링할 필요가 없습니다. y가 이미 올바른 target 샘플이기 때문입니다. Gumbo의 multi-draft verifier는 Kobus와 Gündüz의 "exponential races" 방법과 사실상 같습니다(저자들이 직접 밝힙니다). 이 논문의 기여는 임의의 k에 대한 정확한 acceptance 공식, dynamic draft tree와의 통합, 그리고 새로운 reranking 점수입니다.

세 번째가 그 reranking 점수입니다. EAGLE은 경로를 따라 draft 확률을 곱해서 노드가 accept될 가능성을 추정합니다. Gumbo에서는 acceptance가 실제로 뽑힌 노이즈에 달려 있으므로, 논문은 대신 노이즈가 더해진 logit의 softmax인 `softmax(log q_{T=1} + G·T)`를 경로를 따라 곱합니다. LLaMA-3.1-8B/MT-Bench에서 acceptance 예측 AUC가 0.8395(draft 확률)에서 0.8795로 올랐다고 합니다(논문 수치).

### 정확한 acceptance 확률

Theorem 8은 Gumbel을 exponential race로 바꾸고(E_w = e^(−G_w) ~ Exp(1)), 각 후보 답 i에 대해 E_i = t로 적분합니다. 각 i에 대해, i가 target 경주에서 이기면서 draft 순위에서는 i보다 앞설 수 있는 토큰은 q_j/p_j > q_i/p_i인 j(집합 H_i)뿐입니다. 적분을 전개하면 유한합이 나옵니다(Algorithm 3). |H_i|에 지수적이지만 정확합니다. k = 1이면 Daliri et al.의 닫힌 형태로 줄어듭니다.

```text
A_1(p, q) = sum_i 1 / sum_j max(p_j / p_i, q_j / q_i)
```

이 값은 TV ≤ 1 − A_1 ≤ 2·TV / (1 + TV)를 만족합니다. 즉 draft가 하나일 때 Gumbo는 speculative sampling의 1 − TV보다 accept 빈도가 조금 낮습니다. 그 차이가 drafter invariance의 비용입니다. A_k는 k에 대해 감소하지 않고, k = |V|에서 1이 됩니다.

## 메커니즘 재현

환경: Python 3.13.18, NumPy 2.5.3, vCPU 2개. 논문 수치라고 표시하지 않은 것은 모두 제가 직접 돌린 결과입니다.

아래 네 함수는 Algorithm 1~3과 Corollary 10을 그대로 옮긴 것입니다.

```python
# gumbo_core.py
import itertools
import numpy as np

def gumbo_draft(q, G, k):
    """Algorithm 1: top-k of log q + G (k tokens without replacement from q)."""
    return np.argsort(-(np.log(q) + G))[:k]

def gumbo_verify(p, drafts, G):
    """Algorithm 2: y = argmax log p + G; accept iff y is among the drafts."""
    y = int(np.argmax(np.log(p) + G))
    return y in drafts, y

def exact_acceptance(p, q, k):
    """Algorithm 3 (Theorem 8): exact P[y in top-k drafts] under shared Gumbels."""
    n, A = len(p), 0.0
    for i in range(n):
        a, b = p / p[i], q / q[i]
        H = [j for j in range(n) if j != i and b[j] > a[j]]
        L = [j for j in range(n) if j != i and b[j] <= a[j]]
        for r in range(min(k - 1, len(H)) + 1):
            for B in itertools.combinations(H, r):
                c0 = a[L].sum() + b[[j for j in H if j not in B]].sum()
                for s in range(len(B) + 1):
                    for C in itertools.combinations(B, s):
                        rest = [j for j in B if j not in C]
                        d = 1 + c0 + b[list(C)].sum() + a[rest].sum()
                        A += (-1) ** len(C) / d
    return A

def a1_closed_form(p, q):
    """Corollary 10 (k = 1, Daliri et al.)."""
    return sum(1 / np.maximum(p / p[i], q / q[i]).sum() for i in range(len(p)))
```

### 확인 1: 손실 없음과 공식

토큰 8개짜리 무작위 target과, 그와 무관한 draft를 씁니다. 일부러 나쁜 drafter를 만든 것입니다.

```python
import numpy as np
from gumbo_core import gumbo_draft, gumbo_verify, exact_acceptance, a1_closed_form

rng = np.random.default_rng(0)
n = 8
p = rng.dirichlet(np.full(n, 0.7))   # "target"
q = rng.dirichlet(np.full(n, 0.7))   # "draft", unrelated to p
print("TV(p, q) =", round(0.5 * np.abs(p - q).sum(), 4))

trials = 200_000
counts = np.zeros(n)
acc = {1: 0, 2: 0, 4: 0}
for _ in range(trials):
    G = rng.gumbel(size=n)            # one shared noise vector per position
    for k in acc:
        ok, y = gumbo_verify(p, gumbo_draft(q, G, k), G)
        acc[k] += ok
    counts[y] += 1

print("max |freq(y) - p| =", round(np.abs(counts / trials - p).max(), 4))
print("k=1 closed form   =", round(a1_closed_form(p, q), 4))
for k in acc:
    print(f"k={k}: Monte Carlo {acc[k] / trials:.4f}  exact {exact_acceptance(p, q, k):.4f}")
print("k=n exact         =", round(exact_acceptance(p, q, n), 4))
print("optimal k=1 (1 - TV) =", round(1 - 0.5 * np.abs(p - q).sum(), 4))
```

```text
TV(p, q) = 0.6384
max |freq(y) - p| = 0.0009
k=1 closed form   = 0.3116
k=1: Monte Carlo 0.3123  exact 0.3116
k=2: Monte Carlo 0.6288  exact 0.6284
k=4: Monte Carlo 0.7502  exact 0.7495
k=n exact         = 1.0
optimal k=1 (1 - TV) = 0.3616
```

20만 번 뽑은 뒤 출력 빈도는 p와 0.0009 이내로 일치하고, Theorem 8 값은 Monte Carlo와 소수 셋째 자리까지 맞습니다. k = 1 결과에서 트레이드오프가 보입니다. speculative sampling이라면 0.362를 accept할 상황에서 Gumbo는 0.312를 accept합니다. 부등식도 성립합니다(0.638 ≤ 0.688 ≤ 0.779). 여기서는 draft를 하나에서 둘로 늘리면 acceptance가 두 배가 됩니다. 두 번째로 높은 Gumbel 점수가 target의 승자와 겹치는 경우가 많기 때문입니다.

### 확인 2: rerank한 샘플링 draft가 틀리는 이유

논문 Appendix D.2의 예시는 q = (0.4, 0.3, 0.2, 0.1), k = 2입니다. target을 draft와 똑같이 두었으므로, 올바른 verifier라면 모두 accept하고 (0.4, 0.3, 0.2, 0.1)을 돌려줘야 합니다.

```python
import itertools
import numpy as np

q = np.array([0.4, 0.3, 0.2, 0.1])   # the paper's Figure 7 draft distribution
k = 2

# Exact law of the first candidate after drawing k tokens without replacement
# from q and reranking them by q (what a dynamic draft tree does).
first = np.zeros(len(q))
for seq in itertools.permutations(range(len(q)), k):
    prob, left = 1.0, 1.0
    for t in seq:
        prob *= q[t] / left
        left -= q[t]
    first[max(seq, key=lambda t: q[t])] += prob
print("first candidate after rerank:", first.round(4))

# Naive verification: standard speculative sampling that still believes the
# candidate came from q. Exact output law, with the target p equal to q.
p = q.copy()
out = np.zeros(len(q))
resid = np.maximum(p - q, 0)
for x, r in enumerate(first):
    a = min(1.0, p[x] / q[x])
    out[x] += r * a
    if a < 1:
        out += r * (1 - a) * resid / resid.sum()
print("naive output law            :", out.round(4), " target:", p)
print("TV(output, target)          :", round(0.5 * np.abs(out - p).sum(), 4))
```

```text
first candidate after rerank: [0.7159 0.2369 0.0472 0.    ]
naive output law            : [0.7159 0.2369 0.0472 0.    ]  target: [0.4 0.3 0.2 0.1]
TV(output, target)          : 0.3159
```

첫 줄은 논문의 손계산(≈ 0.716, 0.237, 0.047, 0)과 일치합니다. drafter가 *완벽해도* 단순한 파이프라인은 첫 후보를 항상 accept하므로 rerank된 분포를 그대로 내보냅니다. 가장 확률이 낮은 토큰은 아예 나올 수 없고, 출력은 TV 거리 0.32만큼 어긋납니다. 이 예시에서는 rerank된 tree에서 단순하게 temperature 샘플링을 하면 분포가 조용히 뾰족해집니다. Gumbo의 verifier는 순서도 q도 보지 않으므로, 같은 reranking을 해도 비용이 없습니다.

### 확인 3: temperature sweep

토큰 1,000개짜리 더 큰 합성 예제입니다. target logit은 Gaussian이고, drafter는 target logit에 표준편차 1의 노이즈를 더한 값을 봅니다. 각 T에서 같은 logit에 temperature를 적용합니다.

```python
import numpy as np

rng = np.random.default_rng(1)
V = 1000
z_target = 3.0 * rng.standard_normal(V)          # synthetic target logits
z_draft = z_target + 1.0 * rng.standard_normal(V)  # a decent but imperfect drafter

def softmax(z):
    e = np.exp(z - z.max())
    return e / e.sum()

trials = 20_000
print(" T    H(p)  | greedy k=1  k=4 | gumbo k=1  k=4 | SpS k=1 (1-TV)")
for T in [0.25, 0.5, 1.0, 1.5, 2.0]:
    p, q = softmax(z_target / T), softmax(z_draft / T)
    H = -(p * np.log(p)).sum()
    top = np.argsort(-q)                      # greedy drafts: top-k of q
    greedy = [p[top[:k]].sum() for k in (1, 4)]  # Algorithm 9 accepts w.p. sum p
    G = rng.gumbel(size=(trials, V))          # shared noise, one row per trial
    y = np.argmax(np.log(p) + G, axis=1)      # Gumbo verification
    scores = np.log(q) + G
    gumbo = []
    for k in (1, 4):
        drafts = np.argpartition(-scores, k - 1, axis=1)[:, :k]  # Gumbo drafting
        gumbo.append((drafts == y[:, None]).any(axis=1).mean())
    sps = 1 - 0.5 * np.abs(p - q).sum()
    print(f"{T:4.2f} {H:5.2f}  |   {greedy[0]:.3f}  {greedy[1]:.3f} |   "
          f"{gumbo[0]:.3f}  {gumbo[1]:.3f} |   {sps:.3f}")
```

```text
 T    H(p)  | greedy k=1  k=4 | gumbo k=1  k=4 | SpS k=1 (1-TV)
0.25  0.00  |   1.000  1.000 |   1.000  1.000 |   1.000
0.50  0.17  |   0.971  0.990 |   0.974  0.998 |   0.977
1.00  2.01  |   0.630  0.731 |   0.764  0.963 |   0.819
1.50  4.47  |   0.241  0.328 |   0.706  0.951 |   0.768
2.00  5.63  |   0.095  0.150 |   0.746  0.972 |   0.802
```

낮은 temperature에서는 target이 거의 one-hot이라 세 방법이 모두 같습니다. 엔트로피가 커지면 greedy acceptance는 draft가 네 개여도 무너집니다(T = 1.5에서 0.328). Proposition 1과 2가 예측한 그대로입니다. draft 하나, T ≥ 1에서 Gumbo는 단일 draft speculative sampling보다 약 0.05~0.06 낮습니다. 역시 drafter invariance의 비용입니다. draft 네 개에서는 0.95 이상을 유지합니다. SpS 열은 단일 draft 기준점일 뿐입니다. multi-draft speculative sampling은 제안된 draft 각각의 정확한 확률이 필요한데 rerank된 tree는 그 값을 주지 않으므로 표에 넣지 않았습니다. 그리고 위치별 acceptance가 곧 acceptance length는 아닙니다. 실제 이득은 tree 구조에 달려 있고, 그 수치는 논문에만 있습니다.

### 확인 4: 최적에 얼마나 가까운가

Appendix B.5는 Dirichlet(0.7) 쌍에서 A_K를 두 기준과 비교합니다. 하나는 같은 비복원 draft에 대한 최선의 coupling(max-flow/min-cut 문제, Theorem 12)이고, 다른 하나는 i.i.d. draft에 대한 최선의 coupling(SpecTr 방식, Theorem 14)입니다. Algorithm 4와 5를 옮겨서(스크립트는 생략) |V| = 8, 200쌍으로 돌렸고, 모든 K를 같은 쌍에서 평가했습니다.

| K | Gumbo A_K | 비복원 최적 | i.i.d. 최적 | Gumbo가 i.i.d. 최적을 이긴 비율 |
|---|---|---|---|---|
| 1 | 0.396 | 0.458 | 0.458 | 0% |
| 2 | 0.570 | 0.628 | 0.587 | 25% |
| 4 | 0.772 | 0.823 | 0.706 | 80.5% |
| 6 | 0.904 | 0.933 | 0.766 | 86% |
| 8 | 1.000 | 1.000 | 0.805 | 90% |

논문의 정성적 그림과 맞습니다. 작은 K에서는 최적과 약 0.05~0.06 차이가 나고 K = |V|에서 사라지며, K = 3부터는 비복원 샘플링이 최선의 i.i.d. 방식을 앞섭니다. 논문의 n = 8 표에는 K = 7에서 값이 내려가는 구간이 있는데(K = 6의 0.9323에 비해 0.9188), A_K는 K에 대해 단조이므로 고정된 쌍 집합에서는 나올 수 없는 결과입니다. 제 추측으로는 K마다 새 무작위 쌍을 썼을 것입니다(Figure 3 캡션에 k 값마다 30회 시행이라고 적혀 있습니다). 같은 쌍으로 계산한 제 평균은 단조입니다.

## 논문이 보고한 대규모 결과 (논문 수치)

- **설정:** EAGLE-3 drafter는 그대로; 검증 토큰 60개, 노드당 자식 10개, 깊이 8; Vicuna-13B, LLaMA-3.1-8B, LLaMA-3.3-70B, DeepSeek-R1-Distill-LLaMA-8B를 MT-Bench, HumanEval, GSM8K, Alpaca, CNN/DM에서; B200 GPU에서 셀마다 16회 실행.
- **T = 1.0:** EAGLE-3 대비 최대 +20.5% 속도 향상(LLaMA-3.1-8B, MT-Bench: 2.98× vs 2.47×), 20개 설정 중 13개에서 우세. 예외는 LLaMA-3.3-70B(평균 4.30× vs 4.53×)입니다. 저자들은 target이 훨씬 뾰족하고(최대 확률의 중앙값 1.000), 같은 엔트로피에서 draft-target TV가 더 크기 때문이라고 분석합니다.
- **T = 0.5:** 모델별 평균 속도 향상이 EAGLE-3와 0.10× 이내.
- **T = 1.5:** EAGLE-3는 네 모델 중 세 모델에서 autoregressive보다 느려지지만(예: LLaMA-3.1-8B 평균 0.70×), Gumbo는 1.12×~2.69×를 유지합니다.
- **Ablation:** T = 1.0에서는 이득 대부분이 tree의 Gumbel 점수 calibration에서, T = 1.5에서는 대부분이 shared-Gumbel 샘플링 자체에서 나옵니다.
- **오버헤드:** H100의 LLaMA-3.1-8B 기준으로 노이즈 생성과 인덱싱이 decode 스텝의 약 1.2%, 메모리 약 6.6 MiB입니다.
- **SGLang:** batch 1, 2, 4에서 Gumbo가 EAGLE-3보다 빠르지만, 둘 *다* 일반 autoregressive decoding보다 느립니다. 저자들은 tree-attention 오버헤드 때문이라고 봅니다. autoregressive로 되돌아가는 throughput gate가 batch 8~32에서 손실을 줄여 주지만 없애지는 못합니다.

## 트레이드오프와 쓸 곳

- **draft가 하나면 조금 손해입니다.** k = 1에서 shared-Gumbel coupling은 p ≠ q이면 항상 speculative sampling보다 나쁩니다. draft가 여러 개이거나 reranking이 필요할 때, 즉 dynamic tree 환경에서 쓰는 방법입니다.
- **낮은 temperature에서는 이득이 작습니다.** T = 0.5 근처나 target이 매우 확신에 찬 경우에는 greedy tree도 이미 충분히 좋고, Gumbo가 약간 더 나쁠 수도 있습니다(T = 1.0의 LLaMA-3.3-70B).
- **노이즈를 반드시 공유해야 합니다.** drafting과 verification이 같은 위치, 같은 깊이에서 같은 Gumbel 벡터를 읽어야 합니다. 논문은 batch, speculative 깊이, vocabulary 크기로 정한 버퍼 하나를 할당합니다. drafter와 target의 vocabulary가 다르면 draft-to-target ID 매핑이 필요합니다(논문 구현에 포함되어 있습니다).
- **batch > 1에서는 시스템 비용이 지배적입니다.** 알고리즘 자체는 싸지만, 현재 서빙 스택의 tree-attention kernel은 그렇지 않습니다. SGLang 결과를 보면, 실서비스 batch 크기에서 당장 이득을 기대하기는 어렵습니다.
- **여기서 독립적으로 재현하지 않은 것:** 위의 속도 향상, acceptance length, AUC 수치는 모두 논문에서 왔습니다. 논문에는 코드 공개 링크가 없습니다.

## 정리

- greedy drafting의 acceptance는 target의 상위 k 확률 질량에 묶여 있고, drafter가 완벽해도 temperature가 오르면 무너집니다.
- draft를 샘플링한 뒤 draft 확률로 rerank하면 분포가 바뀝니다. 그 위에서 표준 speculative sampling을 돌리면 더 이상 손실 없는 방법이 아닙니다. 논문의 토큰 4개 예시에서는 출력 분포가 TV 0.32만큼 어긋납니다.
- Gumbo는 drafter와 verifier가 Gumbel 벡터 하나를 공유합니다. 어떤 draft가 제안되든 출력은 p에서 뽑은 Gumbel-max 샘플이므로 어떤 reranking도 안전하고, 검증은 O(|V|)이며, acceptance에는 정확한 공식이 있습니다. 그 공식을 시뮬레이션으로 확인했습니다.
- 대가는 draft 하나일 때의 낮은 acceptance입니다(제 예시에서 0.312 vs 0.362). draft가 여러 개면 temperature가 오를수록 Gumbo가 greedy를 크게 앞섭니다.

## References

- Yi, Fu, Wang. *Gumbo: Gumbel Optimized High-Temperature Speculative Sampling*, arXiv:2612.44440 (Dec 28, 2026): https://arxiv.org/abs/2612.44440
- Daliri, Musco, Suresh. *Coupling without Communication and Drafter-Invariant Speculative Decoding*: https://arxiv.org/abs/2408.07978
- Kobus, Gündüz. *Speculative Sampling via Exponential Races*, Findings of ACL 2025: https://arxiv.org/abs/2504.15475
- Kool, van Hoof, Welling. *Stochastic Beams and Where to Find Them: The Gumbel-Top-k Trick for Sampling Sequences Without Replacement*, ICML 2019: https://arxiv.org/abs/1903.06059
- Chen et al. *Accelerating Large Language Model Decoding with Speculative Sampling*: https://arxiv.org/abs/2302.01318
- Leviathan, Kalman, Matias. *Fast Inference from Transformers via Speculative Decoding*, ICML 2023: https://arxiv.org/abs/2211.17192
- Sun et al. *SpecTr: Fast Speculative Decoding via Optimal Transport*, NeurIPS 2023: https://arxiv.org/abs/2310.15141
- Li, Wei, Zhang, Zhang. *EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees*, EMNLP 2024: https://arxiv.org/abs/2406.16858
- Li, Wei, Zhang, Zhang. *EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test*: https://arxiv.org/abs/2503.01840
