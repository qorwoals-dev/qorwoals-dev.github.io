---
title: "Commitment tuning: one loss knob between SFT and RL for reasoning models"
tags: [ml, reinforcement-learning, post-training, loss-functions]
---

If you have read about how reasoning models are trained, you have seen the standard recipe: first supervised fine-tuning (SFT) on worked solutions written by people, then reinforcement learning with verifiable rewards (RLVR), usually GRPO. The recipe works, but it rests on two assumptions. You need annotated rationales (the step-by-step solutions) for the SFT stage. And the model must already get the right answer now and then, or RL has nothing to reinforce.

On December 4, 2026, Google Research published a post called [Commitment tuning: Training reasoning models without annotated rationales](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/), by Chu-Cheng Lin and Eugene Ie. It summarizes their paper [How Fast Should a Model Commit to Supervision?](https://arxiv.org/abs/2604.25907) (arXiv:2604.25907, first posted April 2026, v4 on December 9, 2026). The idea fits in one line of math: a single parameter `q` slides the loss between RL and maximum likelihood. That one knob explains why SFT comes before RL, and it lets you train from bare question-answer pairs.

This post walks through the loss, its gradient and the cold-start argument, using three small PyTorch scripts that run on a laptop CPU. The results the scripts print are mine. Numbers about real models come from the paper.

## Background: two losses that look unrelated

Take a training pair `(x*, y*)`: a question and its correct final answer, with no rationale. A reasoning model first samples a hidden rationale `z` (a chain of thought), then an answer. The probability that it ends up at the right answer, summed over all rationales, is the *success probability*:

```text
P = p(y* | x*) = sum over z of p(z | x*) * p(y* | x*, z)
```

The paper defines two losses on `P`:

- **Exploitation loss** `ℓ0 = 1 − P`. With an exact-match reward, minimizing it is the same as maximizing expected reward, which is what REINFORCE and GRPO optimize.
- **Density-estimation loss** `ℓ1 = −log P`. This is the negative log marginal likelihood of the answer, with the rationale as a latent variable. The paper shows that SFT on annotated rationales optimizes a lower bound (an ELBO) on the same quantity.

So "RL" and "SFT" sit on two ends of one axis: `1 − P` and `−log P`.

## The J_Q family

To connect the two ends, the authors use the Tsallis q-logarithm, `ln_q(u) = (u^(1−q) − 1) / (1 − q)`, which becomes the ordinary `ln u` at `q = 1`. The per-example loss is

```text
ℓq = −ln_q(P) = (1 − P^(1−q)) / (1 − q),     q in [0, 1]
```

At `q = 0` this is `1 − P` (RL). At `q = 1` it is `−log P` (maximum likelihood). The dataset average is the J_Q objective. The paper calls `q` the *commitment*: how strongly the model commits to the supervision it is given.

The key result is Proposition 2.2. By the chain rule, every member of the family has the same gradient direction and differs only in scale:

```text
∇ℓq = P^(−q) · ∇ℓ0 = P^(1−q) · ∇ℓ1
```

Compared with RL, `ℓq` multiplies each example's gradient by `P^(−q)`, so the examples the model currently finds unlikely get the biggest boost. The blog puts it as "Commitment q sets a per-example gradient amplification, the success probability raised to the power −q."

A global learning rate can't do this, the paper notes, and neither can Adam, which normalizes per parameter rather than per example. The amplification can be huge. The paper's Figure 1 notes that at `P = 1e-9`, `q = 0.75` amplifies the policy gradient about 5.6 million times and `q = 1` about a billion times.

## Why RL stalls at cold start

Now follow a single example under gradient flow (continuous-time gradient descent). The paper derives `dP/dt = P^(2−q) · ‖s‖²`, where `s` is the score `∇ log P`. When `P` starts tiny, the exponent `2 − q` decides almost everything:

- At `q = 0`, the time to escape cold start is `Ω(1/p0)` (Theorem 3.1).
- At `q = 1`, it is `Θ(log(1/p0))` (Theorem 3.2).

Here `p0` is the starting success probability. If `p0` is one in a million, RL needs on the order of a million units of time and maximum likelihood about 14. This is why GRPO on a model that never produces the right answer gets nowhere, and why SFT goes first in the usual pipeline.

You can check this on the paper's warm-up model from Appendix D.1, where the whole "model" is one number: `P = sigmoid(θ)`. The script below runs plain gradient descent (learning rate 1) on `ℓq` and counts the steps until `P` reaches 0.5. It prints them next to the leading-order prediction from the appendix, `p0^−(1−q) / (1−q)`, or `log(1/p0)` at `q = 1`.

```python
# Cold-start escape on the paper's scalar sigmoid model, P(theta) = sigmoid(theta).
# Python 3.10+, PyTorch 2.x (CPU). Plain gradient descent on l_q = -ln_q(P).
import math
import torch


def lq_loss(p, q):
    """Per-example J_Q loss: -ln_q(p) = (1 - p**(1-q)) / (1-q); -log(p) at q=1."""
    if q == 1.0:
        return -torch.log(p)
    return (1 - p ** (1 - q)) / (1 - q)


def steps_to_escape(p0, q, lr=1.0, target=0.5, max_steps=2_000_000):
    theta = torch.tensor(math.log(p0 / (1 - p0)), dtype=torch.float64, requires_grad=True)
    for step in range(max_steps):
        p = torch.sigmoid(theta)
        if p.item() >= target:
            return step
        loss = lq_loss(p, q)
        (grad,) = torch.autograd.grad(loss, theta)
        with torch.no_grad():
            theta -= lr * grad
    return None


def predicted(p0, q):
    """Leading-order escape time from the paper's sigmoid analysis (Appendix D.1)."""
    return math.log(1 / p0) if q == 1.0 else p0 ** -(1 - q) / (1 - q)


qs = [0.0, 0.25, 0.5, 0.75, 1.0]
print("p0      " + "".join(f"q={q:<11}" for q in qs))
for p0 in [1e-2, 1e-3, 1e-4]:
    row = [steps_to_escape(p0, q) for q in qs]
    print(f"{p0:<8g}" + "".join(f"{s:<13}" for s in row))
    print(" ~pred  " + "".join(f"{predicted(p0, q):<13.0f}" for q in qs))
```

Output with Python 3.13 and PyTorch 2.15.0 (CPU):

```text
p0      q=0.0        q=0.25       q=0.5        q=0.75       q=1.0        
0.01    110          47           22           11           6            
 ~pred  100          42           20           13           5            
0.001   1016         244          66           21           8            
 ~pred  1000         237          63           22           7            
0.0001  10022        1342         203          39           10           
 ~pred  10000        1333         200          40           9            
```

Each time `p0` drops by 10×, the `q = 0` column grows by 10×, while the `q = 1` column grows by about 2 steps. The middle values of `q` fall in between, as `p0^−(1−q)` predicts. Real LLMs are far colder than this toy. The paper estimates that, without task prompts, the base Qwen 3 0.6B gives the exact correct completion with probability between `1e-36` and `1e-19` on the first training batch.

## The price: high q memorizes noise

If `q = 1` is so fast, why not always use it? Because the amplification doesn't care whether a label is right. A wrong label the model finds unlikely gets the same boost as a right one. The blog's summary: "High q escapes cold start fast but also memorizes noise; low q filters noise but cannot escape cold start."

Theorem 2.1 makes this precise for a categorical model. If the labels for an input have frequencies `α_k`, the J_Q minimizer is the escort distribution `θ_k ∝ α_k^(1/q)`. At `q = 1` that is `α` itself, every wrong label included. As `q` falls, mass concentrates on the majority answer. The next script gives one input four possible labels, 80% correct and 20% noise, minimizes J_Q with Adam, and compares the result with the formula:

```python
# What does J_Q converge to when 20% of labels are wrong?
# One input, K=4 possible answers; answer 0 is right, answers 1-3 are label noise.
# Python 3.10+, PyTorch 2.x (CPU).
import torch

alpha = torch.tensor([0.80, 0.10, 0.05, 0.05], dtype=torch.float64)  # label frequencies


def lq_loss(p, q):
    if q == 1.0:
        return -torch.log(p)
    return (1 - p ** (1 - q)) / (1 - q)


def fit(q, steps=20_000, lr=0.05):
    logits = torch.zeros(4, dtype=torch.float64, requires_grad=True)
    opt = torch.optim.Adam([logits], lr=lr)
    for _ in range(steps):
        theta = torch.softmax(logits, dim=0)
        loss = (alpha * lq_loss(theta, q)).sum()  # J_Q = E_data[-ln_q P(label)]
        opt.zero_grad()
        loss.backward()
        opt.step()
    return torch.softmax(logits, dim=0).detach()


for q in [1.0, 0.75, 0.5, 0.25]:
    learned = fit(q)
    escort = alpha ** (1 / q) / (alpha ** (1 / q)).sum()  # Theorem 2.1
    print(f"q={q:<5} learned={learned.numpy().round(3)}  escort={escort.numpy().round(3)}"
          f"  mass on noise={1 - learned[0].item():.3f}")
```

```text
q=1.0   learned=[0.8  0.1  0.05 0.05]  escort=[0.8  0.1  0.05 0.05]  mass on noise=0.200
q=0.75  learned=[0.899 0.056 0.022 0.022]  escort=[0.899 0.056 0.022 0.022]  mass on noise=0.101
q=0.5   learned=[0.977 0.015 0.004 0.004]  escort=[0.977 0.015 0.004 0.004]  mass on noise=0.023
q=0.25  learned=[1. 0. 0. 0.]  escort=[1. 0. 0. 0.]  mass on noise=0.000
```

Maximum likelihood reproduces the noise exactly. `q = 0.75` already halves it. The paper compares `q` to sampling temperature, but applied at training time.

This also explains the classic pipeline. SFT is a hard `q = 1` phase that escapes cold start. RL is a `q = 0` phase that stops committing to noisy supervision. J_Q replaces the hard switch with a dial.

## Making it trainable: GARL

On a real LLM you can't compute `P`, because it is a sum over every possible rationale. The paper gives two Monte Carlo estimators. The main one is **GARL** (Gradient-Amplified RL), and it fits into a GRPO-style loop:

1. Sample `M` rationales `z_m` from the model, as in GRPO.
2. For each one, teacher-force the canonical answer `y*` after the rationale. That gives a weight `w_m = p(y* | x*, z_m)`, which is never exactly zero, even when no sample would have produced `y*` on its own.
3. Use the mean of the `w_m` as an estimate of `P`, and scale the RL gradient by that estimate to the power `−q`.

Algorithm 1 in the paper adds a leave-one-out baseline (as in RLOO) and a pathwise term for the teacher-forced answer tokens. It also says to compute the weights in log space, because `w_m` is a product of many token probabilities and underflows. Below is my reading of it as a surrogate loss whose gradient is the estimator, checked against the exact gradient on a toy model small enough to enumerate:

```python
# A GARL-style surrogate loss (after Algorithm 1 in arXiv:2604.25907), checked
# against the exact J_Q gradient on a toy model small enough to enumerate.
# Python 3.10+, PyTorch 2.x (CPU).
import math
import torch

torch.manual_seed(0)
K, V, Y_STAR = 6, 50, 7  # 6 possible rationales, 50 possible answers, correct answer id 7

# Toy "model": a policy over rationales z, then an answer distribution given z.
rationale_logits = torch.randn(K, dtype=torch.float64, requires_grad=True)
answer_logits = torch.randn(K, V, dtype=torch.float64, requires_grad=True)
params = [rationale_logits, answer_logits]


def exact_lq(q):
    """-ln_q P with P = sum_z p(z) p(y*|z), computed by enumerating all z."""
    log_p = torch.logsumexp(
        torch.log_softmax(rationale_logits, 0) + torch.log_softmax(answer_logits, 1)[:, Y_STAR], 0)
    p = log_p.exp()
    return -log_p if q == 1.0 else (1 - p ** (1 - q)) / (1 - q)


def garl_surrogate(log_p_z, log_w, q):
    """Surrogate whose gradient is the GARL estimate of grad l_q.

    log_p_z: (M,) log p(z_m | x) of the M sampled rationales (with grad)
    log_w:   (M,) log p(y* | x, z_m), teacher-forced answer log-prob (with grad)
    """
    M = log_w.shape[0]
    lw = log_w.detach()
    log_wbar = torch.logsumexp(lw, 0) - math.log(M)            # log of mean w (estimates P)
    others = lw.unsqueeze(0).expand(M, M).masked_fill(torch.eye(M, dtype=torch.bool), -math.inf)
    log_wbar_loo = torch.logsumexp(others, 1) - math.log(M - 1)  # leave-one-out means
    amp = torch.exp(lw - q * log_wbar)                          # w_m / wbar^q
    c = amp - torch.exp((1 - q) * log_wbar_loo)                 # centered weight (RLOO baseline)
    # score-function term + pathwise term; coefficients are constants (no grad)
    return -(c * log_p_z + amp * log_w).mean()


def garl_grad(q, M=32):
    z = torch.multinomial(torch.softmax(rationale_logits, 0).detach(), M, replacement=True)
    log_p_z = torch.log_softmax(rationale_logits, 0)[z]
    log_w = torch.log_softmax(answer_logits, 1)[z, Y_STAR]
    grads = torch.autograd.grad(garl_surrogate(log_p_z, log_w, q), params)
    return torch.cat([g.flatten() for g in grads])


def flat_grad(loss):
    return torch.cat([g.flatten() for g in torch.autograd.grad(loss, params)])


with torch.no_grad():
    P = exact_lq(1.0).neg().exp().item()
print(f"P(y*|x) = {P:.4f}")
g0 = flat_grad(exact_lq(0.0))
for q in [0.0, 0.75, 1.0]:
    exact = flat_grad(exact_lq(q))
    est = torch.stack([garl_grad(q) for _ in range(2000)]).mean(0)
    cos = torch.nn.functional.cosine_similarity(est, exact, dim=0).item()
    print(f"q={q:<4}  |grad|/|grad at q=0| = {exact.norm() / g0.norm():6.2f}"
          f"  (P^-q = {P ** -q:6.2f})   GARL vs exact: cos={cos:.4f}, "
          f"norm ratio={est.norm() / exact.norm():.3f}")
```

```text
P(y*|x) = 0.0237
q=0.0   |grad|/|grad at q=0| =   1.00  (P^-q =   1.00)   GARL vs exact: cos=1.0000, norm ratio=1.003
q=0.75  |grad|/|grad at q=0| =  16.58  (P^-q =  16.58)   GARL vs exact: cos=0.9999, norm ratio=0.985
q=1.0   |grad|/|grad at q=0| =  42.26  (P^-q =  42.26)   GARL vs exact: cos=0.9997, norm ratio=0.984
```

Two things show up. First, the exact gradient norms grow by exactly `P^(−q)`, as Proposition 2.2 says. Second, the averaged GARL estimate points the same way as the true gradient, but at `q > 0` it comes out about 1.5% short. That is consistent with the paper's Theorem 4.1. GARL divides by an estimate of `P` built from the same samples, so it has a finite-sample bias of order `q / (M · P^q)`. At `q = 0` the bias is exactly zero. My toy is warm (`P ≈ 0.02`). At real cold-start values of `P`, the bias and the variance grow, which is one reason the paper finds intermediate `q` works best.

One practical note: in its experiments, the paper's Algorithm 1 also divides the update by `M^q`, which keeps each advantage within `[−1, 1]`. I left that out above so the estimate can be compared directly with the true gradient.

## What the paper reports on real models

The experiments train on FinQA, HotPotQA and MuSiQue with an exact-match reward and *no task prompt at all*: just the linearized question and answer pairs. These numbers are the paper's (Table 1 and Table 2), not mine:

- **Cold start:** GRPO scored 0 on every metric for Qwen 3 0.6B, Qwen 3 8B and Gemma 4 E4B. GARL escaped above a threshold that depends on the model: `q ≥ 0.75` for Qwen 3 0.6B, `q ≥ 0.85` for Qwen 3 8B, and for Gemma 4 E4B `q ≥ 0.5` on FinQA and HotPotQA but `q ≥ 0.75` on MuSiQue.
- **Against prompted GRPO:** on Qwen 3 0.6B, unprompted GARL at `q = 0.75` led GRPO with prompts and a reshaped reward by +1.5, +2.0 and +1.6 points of majority-vote@16 on FinQA, HotPotQA and MuSiQue. It was roughly level on pass@1 (+0.4, +0.2, −1.4).
- **Label noise:** with 20% of FinQA answers swapped for wrong ones (Qwen 3 0.6B), `q = 1` lost 6.3 points of pass@1 (21.9 → 15.6). `q = 0.75` lost 0.9 (30.5 → 29.6).
- In most settings the best run sat below `q = 1`.

## Limitations and when to care

The authors are candid about the scope (Section I of the paper):

- Most experiments, and all multi-seed results, use Qwen 3 0.6B. The 8B and Gemma runs are single-seed, and every run uses a fixed `q` chosen on validation data. The annealed-`q` schedules they suggest are untested.
- GARL can become unstable at their default learning rate once inputs are prompted or after it escapes cold start. A lower rate helped but didn't fully fix it.
- The estimators teacher-force one canonical answer string. Unlike GRPO, they don't benefit from a verifier that accepts several correct formats.
- The theory covers exact-match supervision and a stylized single-example gradient flow. General rewards are an open question.
- I could not find official code linked from the post or the paper.

As a student or app developer, you probably won't train a reasoning model from scratch. You might fine-tune a small one on your own question-answer data, though: support tickets, a domain quiz, structured extraction. In that situation the problem this paper names is real. You have answers but no worked rationales, and the base model almost never gets the exact format right, so plain GRPO sees zero reward. The general lesson applies even if you never use GARL. **The loss decides how hard each example pulls, and rare-but-correct and rare-but-wrong examples pull the same way.**

## Takeaways

- `ℓq = −ln_q(P)` puts RL (`q = 0`, loss `1 − P`) and marginal maximum likelihood (`q = 1`, loss `−log P`) on one axis. All members share one gradient direction, scaled by `P^(−q)`.
- That scale factor sets cold-start escape time: `Ω(1/p0)` for RL versus `Θ(log 1/p0)` for maximum likelihood. It also sets how fast wrong labels get memorized.
- SFT-then-RL is the special case of switching from `q = 1` to `q = 0`. An intermediate `q` can do both jobs in one stage.
- GARL turns this into a GRPO-style estimator with teacher-forced answer weights. It is biased at finite `M` when `q > 0`, which my toy reproduces at about 1.5%.
- The empirical evidence so far comes from three QA benchmarks and three models, mostly single-seed.

## References

- Google Research blog, "Commitment tuning: Training reasoning models without annotated rationales" (Dec 4, 2026): https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/
- Chu-Cheng Lin, Eugene Ie, "How Fast Should a Model Commit to Supervision? Training Reasoning Models on the J_Q Loss Continuum," arXiv:2604.25907: https://arxiv.org/abs/2604.25907
- Zhihong Shao et al., "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models" (introduces GRPO): https://arxiv.org/abs/2402.03300
- PyTorch: https://pytorch.org/
