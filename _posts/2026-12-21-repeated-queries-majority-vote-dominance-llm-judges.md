---
title: "Majority-voting an LLM judge can make it worse: what 'never worse than one sample' really costs"
tags: [ml, llm-as-a-judge, self-consistency, test-time-compute]
---

If a small local model is your judge, sampling it several times and taking the majority verdict feels like a free reliability upgrade. Self-consistency made this standard practice, and on a local GPU a few extra samples are cheap.

The catch is a single assumption. Majority voting improves accuracy on a question only if the model gives the right answer *more often than not on that question*. A judge that is 60 % accurate on average can still be wrong 70 % of the time on a specific item, and voting pushes that item toward 0 % accuracy.

A paper from December 17, 2026, [When can repeated queries dominate a single query?](https://arxiv.org/abs/2612.29194) by Yuxuan Han, Zhongyuan Lyu, Xiaocong Xu and Zhengyuan Zhou, takes that failure seriously. It asks what an aggregation rule must look like if it is *guaranteed* never to be worse than using one sample per question, when all you know is that the model beats chance on average. The answer is exact, surprising, and expensive.

Below I reimplement the paper's optimal rule, reproduce several of its exact numbers, and run Qwen2.5-0.5B-Instruct on 200 Korean yes/no questions. The paper is pure theory with no LLM experiments, so the Korean run is entirely my own.

## Background: when voting helps and when it hurts

Condorcet's jury theorem is the classical reason voting works. If each of K independent answers is correct with the same probability p > 1/2, the majority is correct with a probability that goes to 1 as K grows. If p < 1/2, it goes to 0.

Real evaluation sets mix both kinds of question. The paper's Example 1 is the smallest case that shows the problem. A model says "yes" with probability 0.9 on question 1 and 0.7 on question 2.

- If both correct answers are "yes", one sample per question is 80 % accurate on average, and majority voting drives accuracy toward 100 %.
- If the correct answers are "yes" and "no", one sample is still 60 % accurate, better than chance. But majority voting drives question 2 toward 0 %, and average accuracy falls toward 50 %.

The model's answers look identical in both cases, so without labels you can't tell which world you are in. Chen et al. (2024) found that the accuracy of majority voting can first rise and then fall as the number of LLM calls grows, because easy and hard questions move in opposite directions. Liu (2026) classifies exactly when adding votes helps, hurts, or changes direction for binary majority voting. Bahuguna (2026) reports that majority voting lowers per-problem accuracy on 56.6 % of GPQA Diamond problems for Qwen2.5-7B.

## The model: dominance without labels

The paper codes answers as +1/−1. For question i, the model's answers have an unknown mean μᵢ (μᵢ = 2·P(yes) − 1). The true outcomes may be fixed or random, with mean θᵢ. The only assumption is **average competence**: the sum of μᵢθᵢ over all questions is positive, which is the same as saying one sample per question beats chance on average. This one-sample procedure is the *baseline*.

A procedure **dominates** the baseline if its expected accuracy is at least the baseline's for *every* μ and θ that satisfy average competence. That is a worst-case guarantee over outcomes you never see.

The first result (Proposition 2.5) is a clean characterization. A procedure dominates exactly when, for every μ ≠ 0, its expected prediction vector is

- ψ(μ) = c(μ) · μ, with 1 ≤ c(μ) ≤ 1 / max|μᵢ|.

In words: a safe procedure can only **scale every question's margin over chance by the same factor**. Any non-uniform push is a direction that some admissible θ would punish. Majority voting fails this test because it amplifies confident questions much more than uncertain ones.

The upper limit 1 / max|μᵢ| is reached when the question with the largest margin is pushed to certainty. The paper calls this the oracle; no real procedure reaches it, even with unlimited queries (Proposition 2.6).

Two more structural facts matter in practice (Proposition 2.7 and Proposition 4.1):

- With any finite query budget, c(μ) − 1 must contain the factor Q(μ) = ∏(1 − μⱼ²). If **any single question** has deterministic answers (|μⱼ| = 1), no dominating procedure can improve on the baseline for **any** question in the collection.
- With a total budget of B queries across n questions, no improvement is possible when B ≤ 2n (Proposition 4.1). The first strict gain appears at B = 2n + 1.

## The optimal rule for a fixed number of samples

Suppose every question is sampled K times, with K odd. Let uᵢ be the number of "yes" answers and mᵢ = min(uᵢ, K − uᵢ) the number of minority answers. The paper defines a per-question bound

- D_K(m) = 2·(C(K,0) + … + C(K,m)) / C(K,m) − 1,

which grows with m: D_K(0) = 1 for a unanimous question, and split votes allow more amplification. The expected value of a K-sample majority vote is exactly μ · E[D_K(u)], so D_K is the amplification that majority voting produces on one question.

**Algorithm 1** (Theorem 3.1) takes the smallest minority count m\* over *all* questions and amplifies every question by D_K(m\*). It then adds an exact correction term (equation 3.7) so that the expected amplification is the same for every question. The output is a *score* fᵢ in [−1, 1], and the rule predicts "yes" with probability (1 + fᵢ)/2. Its common factor is c\*(μ) = E[minⱼ D_K(uⱼ)], and the theorem says no dominating procedure with these caps has a larger factor at any μ.

Three consequences are not obvious:

1. **One unanimous question switches the rule off.** If any question gets K identical answers, m\* = 0 and D_K(0) = 1. Every question then reverts to a single random sample.
2. **The score can favour the minority answer.** At K = 11, if one question splits 7–4 and another 6–5, the 6–5 question gets score −31/1155. The rule picks the minority answer with probability 51.34 %. That is the price of keeping the amplification identical across questions.
3. **The obvious estimator breaks the guarantee.** Plugging in sample means (predict x̄ᵢ / max|x̄ⱼ|) converges to the oracle as K → ∞, but at K = 5 it already fails to dominate. The paper gives a μ and θ where the baseline's risk is 0.498 and the plug-in's is 0.4991747106.

## Reimplementing Algorithm 1

The equal-caps formula (3.7) translates directly into code. I used exact fractions so that the paper's rational numbers can be compared digit for digit.

```python
# vote.py -- majority vote vs. the dominating rule of Han et al. (arXiv:2612.29194)
# Python 3.13, NumPy 2.x; exact rational arithmetic via fractions.
from fractions import Fraction as F
from math import comb
import itertools
import numpy as np

def D(K, u):
    """Single-question bound D_K(u), eq. (3.5); K odd. Symmetric in u <-> K-u."""
    m = min(u, K - u)
    return F(2 * sum(comb(K, w) for w in range(m + 1)), comb(K, m)) - 1

def scores(u, K):
    """Algorithm 1 with equal odd caps K, eq. (3.7).
    u[i] = number of 'yes' answers out of K for question i.
    Returns f[i] = E[prediction_i | counts]; predict 'yes' w.p. (1 + f[i]) / 2."""
    xbar = [F(2 * ui - K, K) for ui in u]
    m = [min(ui, K - ui) for ui in u]
    ms = min(m)
    Ds = D(K, ms)
    xmax = max(abs(x) for x in xbar)
    f = []
    for x, mi in zip(xbar, m):
        sign = 1 if x > 0 else -1
        corr = sign * (-1) ** (mi - ms) * F(comb(K, ms), comb(K, mi)) * (1 - Ds * xmax)
        f.append(Ds * x + corr)
    return f

def predict(u, K, rng):
    """Draw the +1/-1 predictions of Algorithm 1 from the counts u."""
    f = np.array([float(v) for v in scores(u, K)])
    return np.where(rng.random(len(u)) < (1 + f) / 2, 1, -1)
```

First, the Figure 2 entries quoted above:

```python
from vote import D, scores
from fractions import Fraction as F
print("D_5:", [str(D(5, u)) for u in range(3)])
# Figure 2 cells: (row question = smaller margin, column = larger margin), n = 2
for K, row, col in [(5, 3, 4), (7, 4, 5), (11, 6, 7)]:
    f_row = scores([row, col], K)[0]
    print(f"K={K:2d} split {row}-{K-row} vs {col}-{K-col}: f = {f_row} = {float(f_row):+.4f}, "
          f"P(yes) = {float((1 + f_row) / 2):.4%}")
```

```text
D_5: ['1', '7/5', '11/5']
K= 5 split 3-2 vs 4-1: f = 1/5 = +0.2000, P(yes) = 60.0000%
K= 7 split 4-3 vs 5-2: f = 11/105 = +0.1048, P(yes) = 55.2381%
K=11 split 6-5 vs 7-4: f = -31/1155 = -0.0268, P(yes) = 48.6580%
```

All three scores match the paper's Figure 2, and 1 − 48.6580 % = 51.34 % is its minority probability.

Next, exact expectations over every count vector, in rational arithmetic:

```python
# Exact expectations over all count vectors u ~ Bin(K, p_i), p_i = (1 + mu_i) / 2.
import itertools
from fractions import Fraction as F
from math import comb
from vote import D, scores

def pmf(K, p, u):
    return comb(K, u) * p**u * (1 - p)**(K - u)

def mean_prediction(mu, K, rule):
    p = [(1 + m) / 2 for m in mu]
    psi = [F(0)] * len(mu)
    for u in itertools.product(range(K + 1), repeat=len(mu)):
        w = 1
        for pi, ui in zip(p, u):
            w *= pmf(K, pi, ui)
        for i, fi in enumerate(rule(list(u), K)):
            psi[i] += w * fi
    return psi

def plug_in(u, K):
    x = [F(2 * ui - K, K) for ui in u]
    return [xi / max(abs(v) for v in x) for xi in x]

def majority(u, K):
    return [F(1 if 2 * ui > K else -1) for ui in u]

# 1) Appendix A.2: plug-in rule, K = 5, mu = (4/5, 2/5)
mu = [F(4, 5), F(2, 5)]
psi = mean_prediction(mu, 5, plug_in)
print("plug-in psi       :", [str(v) for v in psi])
print("plug-in psi/mu    :", [float(a / b) for a, b in zip(psi, mu)])
theta = [F(51, 100), F(-1)]
R0 = F(1, 2) - sum(m * t for m, t in zip(mu, theta)) / 4
Rp = F(1, 2) - sum(s * t for s, t in zip(psi, theta)) / 4
print("R0 =", R0, "=", float(R0), "| R_plug-in =", Rp, "=", float(Rp))

# 2) Algorithm 1: common factor for every question
for mu, K in [([F(4, 5), F(2, 5)], 5), ([F(9, 10), F(-3, 10), F(1, 2)], 7), ([F(3, 5), F(-3, 5)], 11)]:
    psi = mean_prediction(mu, K, scores)
    print(f"K={K}, mu={[str(m) for m in mu]}: psi/mu =", [float(a / b) for a, b in zip(psi, mu)])

# 3) plain majority and majority-or-random (majority on the questions with the
#    largest margin, one random response elsewhere: conditional mean = sample mean)
mu = [F(4, 5), F(2, 5)]
print("majority K=5: psi/mu =", [float(a / b) for a, b in zip(mean_prediction(mu, 5, majority), mu)])

# majority-or-random
def maj_or_rand(u, K):
    x = [F(2 * ui - K, K) for ui in u]
    top = max(abs(v) for v in x)
    return [F(1 if xi > 0 else -1) if abs(xi) == top else xi for xi in x]

for K in (5, 7):
    psi = mean_prediction(mu, K, maj_or_rand)
    print(f"majority-or-random K={K}: psi/mu =", [float(a / b) for a, b in zip(psi, mu)])
```

```text
plug-in psi       : ['11686447/12500000', '11837647/25000000']
plug-in psi/mu    : [1.1686447, 1.1837647]
R0 = 249/500 = 0.498 | R_plug-in = 2495873553/5000000000 = 0.4991747106
K=5, mu=['4/5', '2/5']: psi/mu = [1.1644489, 1.1644489]
K=7, mu=['9/10', '-3/10', '1/2']: psi/mu = [1.0801500694881379, 1.0801500694881379, 1.0801500694881379]
K=11, mu=['3/5', '-3/5']: psi/mu = [1.3416770057998644, 1.3416770057998644]
majority K=5: psi/mu = [1.2286, 1.6846]
majority-or-random K=5: psi/mu = [1.1644489, 1.1644489]
majority-or-random K=7: psi/mu = [1.1879554348, 1.1604042244]
```

- The plug-in rule's expected predictions and both risks are **exactly** the values in the paper's Appendix A.2. Its two factors (1.1686 and 1.1838) differ, so it is not a common scaling.
- Algorithm 1 gives one shared factor in all three cases, including three questions with mixed signs.
- Plain majority voting scales the two questions by 1.23 and 1.68: the unequal push a worst-case θ punishes.
- "Majority on the largest-margin question, one random sample elsewhere" coincides with Algorithm 1 at K = 5 but not at K = 7, as the paper states.

Finally, Example 1 across sample counts (the setting of the paper's Figure 1), with exact binomial sums:

```python
# fig1.py -- Example 1 of the paper: two questions, P(yes) = 0.9 and 0.7.
from math import comb
from vote import D

p = [0.9, 0.7]
mu = [2 * q - 1 for q in p]                      # 0.8, 0.4

def pmf(K, q, u):
    return comb(K, u) * q**u * (1 - q)**(K - u)

def maj_yes(K, q):                               # P(majority of K says yes)
    return sum(pmf(K, q, u) for u in range(K // 2 + 1, K + 1))

def c_star(K):                                   # E[min(D_K(u1), D_K(u2))], eq. (3.10)
    return sum(pmf(K, p[0], a) * pmf(K, p[1], b) * float(min(D(K, a), D(K, b)))
               for a in range(K + 1) for b in range(K + 1))

print(" K | yes/yes: majority  Alg.1 | yes/no: majority  Alg.1")
for K in (1, 3, 5, 11, 25, 51, 101):
    c = c_star(K)
    a_maj = (maj_yes(K, p[0]) + maj_yes(K, p[1])) / 2
    b_maj = (maj_yes(K, p[0]) + 1 - maj_yes(K, p[1])) / 2
    a_alg = 0.5 + c * (mu[0] + mu[1]) / 4        # accuracy = 1/2 + theta.psi / (2n)
    b_alg = 0.5 + c * (mu[0] - mu[1]) / 4
    print(f"{K:3d} |        {a_maj:.4f}  {a_alg:.4f} |       {b_maj:.4f}  {b_alg:.4f}")
print("oracle |               %.4f |               %.4f" %
      (0.5 + (mu[0] + mu[1]) / (4 * 0.8), 0.5 + (mu[0] - mu[1]) / (4 * 0.8)))
```

```text
 K | yes/yes: majority  Alg.1 | yes/no: majority  Alg.1
  1 |        0.8000  0.8000 |       0.6000  0.6000
  3 |        0.8780  0.8340 |       0.5940  0.6113
  5 |        0.9142  0.8493 |       0.5773  0.6164
 11 |        0.9607  0.8657 |       0.5390  0.6219
 25 |        0.9913  0.8733 |       0.5087  0.6244
 51 |        0.9993  0.8749 |       0.5007  0.6250
101 |        1.0000  0.8750 |       0.5000  0.6250
oracle |               0.8750 |               0.6250
```

In the "yes/no" world, majority voting slides from 0.60 toward 0.50 while Algorithm 1 climbs toward the oracle value of 0.625. In the "yes/yes" world it tops out at 0.875 while majority voting reaches 1.000. That gap is the price of insurance against the world where voting backfires.

## A real small model: 200 Korean yes/no questions

To see what the guarantee is worth on a real model, I ran Qwen2.5-0.5B-Instruct on 200 questions from KoBEST BoolQ (Korean passage + yes/no question). This is not a judge benchmark, but it has the same structure as a binary pass/fail verdict. I did not sample. For each question I read the exact first-token probability of `Yes` versus `No` at temperature 1, so per-question accuracy and all expectations below are exact. On average, 99.2 % of the next-token probability mass fell on these two tokens; I renormalized over them.

```python
# judge_probs.py -- exact P(Yes) of a small model on KoBEST BoolQ (Korean yes/no).
# torch 2.16.0+cpu, transformers 5.27.1, datasets 5.2.0
import json
import torch
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen2.5-0.5B-Instruct"
N = 200
torch.set_num_threads(2)

tok = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).eval()
yes_id, no_id = tok.encode("Yes")[0], tok.encode("No")[0]

ds = load_dataset("skt/kobest_v1", "boolq", split="test").shuffle(seed=0).select(range(N))
rows = []
for ex in ds:
    msgs = [{"role": "user", "content":
             f"다음 글을 읽고 질문에 답하세요.\n\n글: {ex['paragraph']}\n\n"
             f"질문: {ex['question']}\n\nYes 또는 No로만 답하세요."}]
    ids = tok.apply_chat_template(msgs, add_generation_prompt=True, return_tensors="pt", return_dict=True)
    with torch.no_grad():
        logits = model(**ids).logits[0, -1]
    probs = torch.softmax(logits, dim=-1)           # temperature 1
    p_yes, p_no = probs[yes_id].item(), probs[no_id].item()
    rows.append({"p_yes": p_yes / (p_yes + p_no),   # renormalised over {Yes, No}
                 "mass": p_yes + p_no, "label": ex["label"]})

json.dump(rows, open("judge_probs.json", "w"))
print("Yes/No token ids:", yes_id, no_id)
print("mean probability mass on {Yes, No}:", sum(r["mass"] for r in rows) / N)
```

This took 7 min 24 s on 2 CPU cores. The analysis computes exact accuracies; for Algorithm 1 it evaluates c\*(μ) = E[minⱼ D_K(uⱼ)] from the distribution of the smallest minority count, and a Monte Carlo run of `predict()` on five questions checks that closed form.

```python
# analyze.py -- exact expected accuracy of single query, majority of K, and Algorithm 1.
import json
from math import comb
import numpy as np
from vote import D, predict

rows = json.load(open("judge_probs.json"))
p = np.array([r["p_yes"] for r in rows])             # P(answer = Yes)
y = np.array([1 if r["label"] == 1 else -1 for r in rows])
mu = 2 * p - 1                                        # response mean in {-1, +1} coding
n = len(rows)
pc = np.where(y == 1, p, 1 - p)                       # P(a single answer is correct)

def maj_correct(q, K):                                # P(majority of K answers is correct)
    return sum(comb(K, j) * q**j * (1 - q)**(K - j) for j in range(K // 2 + 1, K + 1))

def c_star(mu, K):                                    # eq. (3.10): E[min_j D_K(u_j)]
    pp = (1 + mu) / 2
    # P(m_j >= m) for minority count m_j = min(u_j, K - u_j)
    def tail(m):
        return np.array([sum(comb(K, u) * q**u * (1 - q)**(K - u)
                             for u in range(m, K - m + 1)) for q in pp])
    c = 0.0
    for m in range(K // 2 + 1):
        p_ge = np.prod(tail(m))
        p_ge_next = np.prod(tail(m + 1)) if m < K // 2 else 0.0
        c += float(D(K, m)) * (p_ge - p_ge_next)
    return c

print(f"n = {n}, items where one answer is right more often than not: {(pc > 0.5).sum()}")
print(f"single answer      : {pc.mean():.4f}")
for K in (3, 5, 9, 25):
    print(f"majority of K={K:<3}: {np.mean([maj_correct(q, K) for q in pc]):.4f}")
for K in (3, 5, 9, 25):
    c = c_star(mu, K)
    no_unanimous = np.prod(1 - p**K - (1 - p)**K)
    print(f"Algorithm 1, K={K:<3}: {0.5 + c * (y @ mu) / (2 * n):.4f}  (c* = {c:.8f}, "
          f"P(no question unanimous) = {no_unanimous:.1e})")
print(f"oracle bound       : {0.5 + (y @ mu) / (2 * n * np.abs(mu).max()):.4f}  (max|mu| = {np.abs(mu).max():.4f})")

for name, mask in [("right more often than not", pc > 0.5), ("wrong more often than not", pc < 0.5)]:
    print(f"  {name}: n={mask.sum()}, single={pc[mask].mean():.4f}, "
          f"majority K=25={np.mean([maj_correct(q, 25) for q in pc[mask]]):.4f}, "
          f"true answer Yes={(y[mask] == 1).sum()}")
print(f"expected share of Yes answers {p.mean():.3f}, share of Yes labels {(y == 1).mean():.3f}")

# Monte Carlo check of the closed form on 5 items, K = 5
rng = np.random.default_rng(0)
sub = slice(0, 5)
c = c_star(mu[sub], 5)
acc = []
for _ in range(100_000):
    u = rng.binomial(5, p[sub])
    acc.append(np.mean(predict(list(u), 5, rng) == y[sub]))
print(f"5 items, K=5: closed form {0.5 + c * (y[sub] @ mu[sub]) / 10:.4f}, "
      f"simulated {np.mean(acc):.4f}, single answer {pc[sub].mean():.4f}")
```

```text
n = 200, items where one answer is right more often than not: 128
single answer      : 0.5789
majority of K=3  : 0.5998
majority of K=5  : 0.6104
majority of K=9  : 0.6213
majority of K=25 : 0.6354
Algorithm 1, K=3  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 8.2e-68)
Algorithm 1, K=5  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 1.2e-40)
Algorithm 1, K=9  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 7.1e-22)
Algorithm 1, K=25 : 0.5789  (c* = 1.00000004, P(no question unanimous) = 5.4e-07)
oracle bound       : 0.5796  (max|mu| = 0.9914)
  right more often than not: n=128, single=0.7425, majority K=25=0.9282, true answer Yes=52
  wrong more often than not: n=72, single=0.2880, majority K=25=0.1149, true answer Yes=62
expected share of Yes answers 0.362, share of Yes labels 0.570
5 items, K=5: closed form 0.6510, simulated 0.6513, single answer 0.6329
```

Three things stand out.

**On this data, plain majority voting helped.** Accuracy rose from 57.9 % to 63.5 % at K = 25. But it did so by trading two groups against each other. On the 128 questions where the model is right more often than not, voting lifted accuracy from 74.3 % to 92.8 %. On the other 72, it dropped from 28.8 % to 11.5 %. The net was positive because the first group was larger and more confident. Nothing in the unlabeled samples guarantees that. The losing group is also not random: 62 of the 72 questions have the true answer "Yes", and the model says "Yes" 36 % of the time against 57 % of the labels. Voting turns that bias into confident errors.

**Algorithm 1 gave exactly the baseline.** c\* is 1.00000000 for K up to 9 and 1.00000004 at K = 25. One unanimous question turns the rule off, and with 200 questions the chance that none is unanimous is about 10⁻⁴⁰ at K = 5 and 5 × 10⁻⁷ at K = 25. The paper bounds the gain as shrinking exponentially in n (Remark 3.2); here it is gone.

**Even the oracle could not help.** The most confident question has |μ| = 0.9914, so the best possible common factor is 1/0.9914 ≈ 1.0087, and the oracle accuracy is 57.96 %, only 0.07 points above one sample. Any procedure that must be safe under every admissible outcome is limited by the model's single most confident question.

The five-question Monte Carlo check (100,000 repetitions) gave 0.6513 against the closed-form 0.6510. On five questions the rule does help: 0.6329 → 0.6510.

## Trade-offs and when this matters

- **The guarantee is worst case over unseen outcomes.** That is the right model when you truly have no labels and no reason to trust per-item competence. It is very pessimistic when you do have labels for a calibration slice. On a labeled slice you can simply measure single-sample and majority accuracy, as I did above.
- **It is about binary questions with independent samples.** The paper lists multi-class answers and dependent queries (earlier answers fed into later prompts) as open extensions. A judge that outputs a 1–10 score, or one that sees its previous verdict, falls outside the theory.
- **Small collections benefit, large ones don't.** For a total budget the paper also gives a two-stage procedure (Algorithm 3) that spends most queries on the two most consistent questions. In its three-question study it lags equal allocation at B = 100 and 300 and overtakes it by B = 1000 only when the third question is well separated.
- **It does not say "stop voting".** It says what voting assumes: that the judge is right more often than not *on each item*.
- **My Korean run is one model, one prompt, 200 items, exact probabilities rather than sampled text.** Real sampled outputs can include tokens other than Yes/No (0.8 % of the probability mass here), and a different prompt or a larger model would change the per-item split.

## Takeaways

- A rule that must never do worse than one sample per question, knowing only that the model beats chance on average, can only scale every question's margin by the same factor. Majority voting does not, so it carries no such guarantee.
- The optimal rule for odd K is closed-form and cheap. I reproduced its Figure 2 scores (11/105, −31/1155, 51.34 %) and the plug-in counterexample (risk 0.498 vs 0.4991747106) exactly.
- One near-deterministic answer removes almost all of the guaranteed gain. On 200 Korean yes/no questions with Qwen2.5-0.5B-Instruct, the safe rule equalled the baseline (57.9 %). Majority voting reached 63.5 % by trading a 74 → 93 % gain on 128 questions against a 29 → 11 % loss on 72.
- For LLM-as-a-judge work, the practical lesson is to keep a labeled slice and measure single-sample against majority accuracy *per item group* before trusting voting. Agreement between samples can't tell you whether voting is fixing errors or locking them in.

## References

- Han, Lyu, Xu, Zhou. *When can repeated queries dominate a single query?* arXiv:2612.29194v1, submitted 2026-12-17 (stat.ML, cs.LG). https://arxiv.org/abs/2612.29194
- Wang et al. *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171
- Chen et al. *Are More LLM Calls All You Need? Towards Scaling Laws of Compound Inference Systems.* arXiv:2403.02419. https://arxiv.org/abs/2403.02419
- Liu. *When Can Voting Help, Hurt, or Change Course? Exact Structure of Binary Test-Time Aggregation.* arXiv:2605.05592. https://arxiv.org/abs/2605.05592
- Bahuguna. *When Self-Consistency Backfires: Majority Vote Hurts the Majority of Hard Science Problems for Small LLMs.* arXiv:2608.11403. https://arxiv.org/abs/2608.11403
- KoBEST (BoolQ subset) on Hugging Face, CC BY-SA 4.0. https://huggingface.co/datasets/skt/kobest_v1
- Qwen2.5-0.5B-Instruct model card. https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
