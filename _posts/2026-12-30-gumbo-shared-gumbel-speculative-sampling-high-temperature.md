---
title: "Gumbo: speculative sampling with shared Gumbel noise for high-temperature decoding"
tags: [ml, speculative-decoding, llm-inference, sampling]
---

Most production speculative decoders, EAGLE-3 among them, draft greedily. The drafter proposes its top tokens, a dynamic draft tree keeps the most promising branches, and the target model checks them. This works well when the target is nearly deterministic. At temperature 1.0 and above, which is common for RL rollouts, best-of-N and synthetic data generation, acceptance drops quickly. A paper posted to arXiv on December 28, 2026, *Gumbo: Gumbel Optimized High-Temperature Speculative Sampling* (Jonah Yi, Daniel Y. Fu, Yu-Xiang Wang; UC San Diego and Together AI), explains why greedy drafting stalls at high temperature, why the obvious fix (sampled drafts in a dynamic tree) silently breaks the output distribution, and replaces the verifier with a shared-Gumbel coupling that costs O(|V|) per step.

The core of the method is a few lines of NumPy, so this post reimplements it and checks the paper's claims at the level of a single decoding position: losslessness, the exact acceptance formula, the reranking bias, and the high-temperature behavior. The LLM speedups are the paper's numbers. I did not rerun them.

## Background: three ways to verify a draft

Speculative decoding drafts tokens with a cheap model q and verifies them with the target model p in one parallel forward pass. At each position, the verifier must output a token whose distribution is exactly p, while agreeing with the draft as often as possible.

- **Speculative sampling** (Leviathan et al.; Chen et al.) samples the draft x ~ q, accepts it with probability min(1, p(x)/q(x)), and otherwise samples from the residual norm(max(0, p − q)). Its acceptance probability is 1 − TV(p, q), the best any single-draft scheme can do. It needs q(x), the probability the drafter actually used.
- **Greedy drafting** proposes the top-k tokens of q and accepts draft i with the target's probability of that token. The paper proves (Proposition 1) that the acceptance probability is at most the sum of the k largest target probabilities. Even a perfect drafter (q = p) is capped there, and Proposition 2 shows the cap shrinks strictly as temperature rises.
- **Dynamic draft trees** (EAGLE-2, EAGLE-3) expand and then *rerank* candidates by draft probability, keeping a fixed budget of tokens to verify (60 in the paper's EAGLE-3 runs).

The paper's point is that the last two don't mix with sampled drafts. If you draw k tokens without replacement from q and then sort them by q, the first candidate no longer follows q (Proposition 3). Speculative sampling then divides by the wrong probability. Computing the correct marginal by enumeration sums over |V|!/(|V| − k)! ordered draws. The paper times this at 124.140 s per draft for Vicuna-13B with k = 2, against 0.173 ms for Gumbo (Table 1).

## How Gumbo works

Gumbo builds on the Gumbel-max trick: if G_w are i.i.d. Gumbel(0, 1), then argmax_w (log p_w + G_w) is an exact sample from p, and the top-k of log q_w + G_w is an exact sample of k tokens drawn without replacement from q (Kool et al., the Gumbel-top-k trick). Gumbo draws **one** noise vector G per position and uses it on both sides:

```text
drafting:      x_1..x_k = top-k over w of  log q(w) + G_w
verification:  y        = argmax over w of log p(w) + G_w
               accept if y is in {x_1..x_k}; output y either way
```

The output is y, and y depends only on p and G. So y ~ p no matter what the drafter did (Proposition 6). The verifier never looks at q. This property is called *drafter invariance*, and the single-draft (k = 1) version of the coupling comes from Daliri et al. Because of that, a dynamic tree can rerank or prune candidates by any score it likes without breaking correctness. When every draft is rejected there is no residual distribution to sample from: y is already a valid target sample. Gumbo's multi-draft verifier is essentially the "exponential races" method of Kobus and Gündüz (the authors say so). Their contributions are an exact acceptance formula for any k, the integration with dynamic draft trees, and a new reranking score.

That reranking score is the third piece. EAGLE estimates how likely a node is to be accepted by multiplying draft probabilities along its path. Under Gumbo, acceptance depends on the realized noise, so the paper instead multiplies `softmax(log q_{T=1} + G·T)` along the path, the softmax of the noisy logits. This raised the AUC for predicting acceptance from 0.8395 (draft probability) to 0.8795 on LLaMA-3.1-8B/MT-Bench (paper's numbers).

### The exact acceptance rate

Theorem 8 turns the Gumbels into exponential races (E_w = e^(−G_w) ~ Exp(1)) and integrates over E_i = t for each candidate answer i. For each i, only tokens j with q_j/p_j > q_i/p_i (the set H_i) can rank ahead of i in the draft while i still wins the target race. Expanding the integral gives a finite sum (Algorithm 3), exponential in |H_i| but exact. For k = 1 it reduces to Daliri et al.'s closed form

```text
A_1(p, q) = sum_i 1 / sum_j max(p_j / p_i, q_j / q_i)
```

which satisfies TV ≤ 1 − A_1 ≤ 2·TV / (1 + TV). For a single draft, then, Gumbo accepts somewhat less often than speculative sampling's 1 − TV. That gap is the cost of drafter invariance. A_k is nondecreasing in k and reaches 1 at k = |V|.

## Reproducing the mechanism

Environment: Python 3.13.18, NumPy 2.5.3, 2 vCPUs. Everything below is my own run unless marked as the paper's.

The four functions below are Algorithms 1 to 3 and Corollary 10, transcribed directly:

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

### Check 1: losslessness and the formula

A random 8-token target and an unrelated draft, so the drafter is bad on purpose:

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

The output frequencies match p to within 0.0009 after 200,000 draws, and the Theorem 8 values agree with Monte Carlo to the third decimal. The k = 1 numbers show the trade-off: Gumbo accepts 0.312 where speculative sampling would accept 0.362. The bounds hold (0.638 ≤ 0.688 ≤ 0.779). Going from one draft to two doubles acceptance here, because the second-best Gumbel score often lands on the target's winner.

### Check 2: why reranked sampled drafts are wrong

The paper's Appendix D.2 example uses q = (0.4, 0.3, 0.2, 0.1) and k = 2. I set the target equal to the draft, so a correct verifier should accept everything and return (0.4, 0.3, 0.2, 0.1):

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

The first row matches the paper's hand calculation (≈ 0.716, 0.237, 0.047, 0). With a *perfect* drafter, the naive pipeline accepts every first candidate and so outputs the reranked law: the least likely token can never appear, and the output is off by a TV distance of 0.32. In this example, naive temperature sampling in a reranked tree quietly sharpens the distribution. Gumbo's verifier ignores the order and q, so the same reranking costs nothing.

### Check 3: temperature sweep

A larger synthetic case with 1,000 tokens. The target logits are Gaussian, and the drafter sees the target logits plus unit noise. The same logits are tempered at each T:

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

At low temperature all three agree, because the target is nearly one-hot. As entropy rises, greedy acceptance collapses even with four drafts (0.328 at T = 1.5), as Propositions 1 and 2 predict. With one draft and T ≥ 1, Gumbo trails single-draft speculative sampling by about 0.05 to 0.06, the price of drafter invariance again. With four drafts it stays above 0.95. The SpS column is only a single-draft reference point. Multi-draft speculative sampling needs the exact probability of each proposed draft, which a reranked tree doesn't provide, so it isn't in the table. Note that per-position acceptance is not acceptance length. Real gains depend on the tree, and those numbers come only from the paper.

### Check 4: how close to optimal?

Appendix B.5 compares A_K with the best possible coupling for the same without-replacement drafts (a max-flow/min-cut problem, Theorem 12), and with the best coupling for i.i.d. drafts (SpecTr-style, Theorem 14), on Dirichlet(0.7) pairs. I transcribed Algorithms 4 and 5 (script not shown) and ran 200 pairs with |V| = 8, evaluating every K on the same pairs:

| K | Gumbo A_K | optimal w/o replacement | optimal i.i.d. | Gumbo beats i.i.d. optimum |
|---|---|---|---|---|
| 1 | 0.396 | 0.458 | 0.458 | 0% |
| 2 | 0.570 | 0.628 | 0.587 | 25% |
| 4 | 0.772 | 0.823 | 0.706 | 80.5% |
| 6 | 0.904 | 0.933 | 0.766 | 86% |
| 8 | 1.000 | 1.000 | 0.805 | 90% |

This matches the paper's qualitative picture: a gap of about 0.05 to 0.06 to the optimum at small K that closes at K = |V|, and a crossover where sampling without replacement beats the best i.i.d. scheme from K = 3 onward. The paper's own n = 8 table has a dip at K = 7 (0.9188 against 0.9323 at K = 6), which is impossible on a fixed set of pairs because A_K is monotone in K. My guess is that each K used fresh random pairs (the Figure 3 caption mentions 30 trials per value of k). My averages, computed on shared pairs, are monotone.

## What the paper reports at scale (their numbers)

- **Setup:** EAGLE-3 drafters unchanged; 60 verified tokens, 10 children per node, depth 8; Vicuna-13B, LLaMA-3.1-8B, LLaMA-3.3-70B, DeepSeek-R1-Distill-LLaMA-8B on MT-Bench, HumanEval, GSM8K, Alpaca and CNN/DM; 16 runs per cell on B200 GPUs.
- **T = 1.0:** up to +20.5% speedup over EAGLE-3 (LLaMA-3.1-8B, MT-Bench: 2.98× vs 2.47×), better in 13 of 20 settings. LLaMA-3.3-70B is the exception (mean 4.30× vs 4.53×). The authors trace it to a much sharper target, with median max-probability 1.000, and worse draft-target TV at matched entropy.
- **T = 0.5:** per-model mean speedups within 0.10× of EAGLE-3.
- **T = 1.5:** EAGLE-3 falls below autoregressive speed on three of four models (e.g. 0.70× mean for LLaMA-3.1-8B), while Gumbo stays at 1.12× to 2.69×.
- **Ablation:** at T = 1.0 most of the gain comes from the Gumbel-score calibration of the tree. At T = 1.5, most of it comes from the shared-Gumbel sampling itself.
- **Overhead:** generating and indexing the noise takes about 1.2% of a decode step and about 6.6 MiB of memory for LLaMA-3.1-8B on an H100.
- **SGLang:** Gumbo beats EAGLE-3 at batch sizes 1, 2 and 4, but *neither* beats plain autoregressive decoding there, which the authors attribute to tree-attention overhead. A throughput gate that falls back to autoregressive decoding limits the loss at batch 8 to 32 but does not remove it.

## Trade-offs and when to use it

- **Single drafts lose a little.** For k = 1, the shared-Gumbel coupling is strictly worse than speculative sampling whenever p ≠ q. Use Gumbo where you need multiple drafts or reranking, which is exactly the dynamic-tree setting.
- **Low temperature gains little.** Near T = 0.5 or for very confident targets, greedy trees are already close, and Gumbo can be slightly worse (LLaMA-3.3-70B at T = 1.0).
- **The noise has to be shared.** Drafting and verification must read the same Gumbel vector for the same position and depth. The paper allocates one buffer sized by batch, speculative depth and vocabulary. If the drafter and target vocabularies differ, a draft-to-target ID map is needed (the paper includes one).
- **Systems costs dominate at batch > 1.** The algorithm is cheap, but the tree-attention kernels in today's serving stacks are not. The SGLang results are a warning against expecting wins at production batch sizes yet.
- **Not independently reproduced here:** every speedup, acceptance-length and AUC figure above comes from the paper. No code release is linked from the paper.

## Takeaways

- Greedy drafting caps acceptance at the target's top-k mass, which collapses with temperature even for a perfect drafter.
- Sampling drafts and then reranking them by draft probability changes their distribution. Standard speculative sampling on top of that is no longer lossless. In the paper's 4-token example, the output distribution moves by TV 0.32.
- Gumbo shares one Gumbel vector between drafter and verifier. The output is a Gumbel-max sample from p no matter which drafts were proposed, so any reranking is safe, verification is O(|V|), and acceptance has an exact formula that I matched by simulation.
- The price is a smaller acceptance rate for a single draft (0.312 vs 0.362 in my example). With several drafts, Gumbo pulls ahead of greedy as temperature rises.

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
