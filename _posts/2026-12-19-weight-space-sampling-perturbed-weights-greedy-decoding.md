---
title: "Weight-space sampling: add noise to an LLM's weights, decode greedily, and get temperature back"
tags: [ml, llm, sampling, decoding]
---

When we want sixteen different answers from a language model, we sample: keep the weights fixed and draw a random token at every step, with a temperature that sets how much the answers vary. A preprint from December 16, 2026 does it the other way around. It draws sixteen *models* near the original, adding small Gaussian noise to the weights, and decodes each one greedily. No random choice is made during decoding at all.

The paper is [Sampling a Language Model by Perturbing Its Weights](https://arxiv.org/abs/2612.27227) by Akshat Gupta, Alexander Lu, Janice May Lin, Marquita Ellis, Leshem Choshen, Gopala Anumanchipalli and Chun-Liang Li (UC Berkeley, IBM Research, Weizmann Institute of Science, Google). Its main claim is that the two procedures behave surprisingly alike, and that the size of the weight noise works like a temperature knob. This post explains why that should be true, rebuilds the paper's next-token experiment on a CPU with a 135M-parameter model, and lists where the analogy stops working.

## Background: two places to put randomness

Ordinary sampling draws the next token v from `softmax(z / T)`, where `z` are the logits and `T` is the temperature. There is a well-known equivalent form, the Gumbel-max trick: add independent Gumbel noise to every logit and take the argmax.

```text
token-space sampling:  v = argmax_u [ z(x)_u + T * G_u ],   G_u ~ Gumbel(0, 1), i.i.d.
```

The paper's *weight-space sampling* (WSS) moves the noise from the logits to the weights. For every parameter tensor `W`:

```text
W~ = W + s * RMS(W) * eps,   RMS(W) = ||W||_F / sqrt(numel(W)),   eps_ij ~ N(0, 1)
```

The noise is scaled by each tensor's own RMS, so `s` is a *relative* strength that means the same thing for a large embedding matrix and a small norm vector. The perturbed model then decodes greedily. With one draw per answer, every token of that answer is fixed before generation starts.

The paper calls the frequency with which each token wins under such perturbations the model's **top-1 distribution**, `q_s(v | x)`. The question is how `q_s` compares with `softmax(z / T)`.

## Why weight noise acts like temperature

Section 3.2 of the paper gives a first-order argument. For a small perturbation `delta = s * eta`, a Taylor expansion of the logits gives:

```text
z(theta + s*eta) ≈ z(theta) + s * J(theta) eta = z(theta) + s * G_w
```

`J` is the Jacobian of the logits with respect to the weights. `G_w = J eta` is a linear combination of Gaussian variables, so it is itself a zero-mean Gaussian vector. Put next to the Gumbel-max form, WSS is approximately "add noise to the logits, scaled by `s`, and take the argmax". So `s` sits exactly where `T` sits. A larger `s` lets lower-ranked tokens win more often, just like a larger `T`.

The same argument shows where the two must differ:

1. **The noise is not i.i.d.** Gumbel noise is independent and identical across tokens. `G_w` has a different variance for each token, and its entries are correlated. So a perturbation can promote a lower-ranked token over a higher one, which temperature scaling never does, because temperature keeps the order of the tokens.
2. **The linearization only holds for small `s`.** At larger strengths, higher-order terms matter and `q_s` drifts away from every temperature curve.
3. **The noise depends on the prompt,** through `J(theta)`. The same `s` therefore corresponds to different temperatures on different prompts.

## What the paper reports

All numbers in this section are quoted from the paper. I did not reproduce them.

- **Next-token match.** On 1,000 factual-recall prompts (LAMA T-REx and PopQA), with 1,000 perturbed models per prompt, the best-fitting temperature rises with `s`. For Qwen3-8B-Base at `s = 0.005`, `T* = 0` fits 87.9 % of prompts. At `s = 0.025`, `T* = 0.3` fits 75.8 %. At `s = 0.15` the most common fit is `T* = 0.8`, but only for 56.1 % of prompts (41.9 % for OLMo-3-7B-Instruct). The leftover divergence grows with `s` and stays above a split-half baseline (first 500 vs last 500 draws). So the gap is not just sampling noise.
- **Multi-token tasks.** With OLMo-3-7B-Instruct and Qwen3-8B on MBPP+, LiveCodeBench and MathArena, each method was compared at its best setting for pass@16 (Table 1). On OLMo the two methods stay within 1.62 points of pass@16 on all three benchmarks. On Qwen3-8B, WSS is ahead on both coding benchmarks (+3.54 on MBPP+, +1.56 on LiveCodeBench) but 6.02 points behind on MathArena, where 28.6 % of WSS generations hit the token limit. That is the usual repetition failure of greedy decoding.
- **Combining both.** Sampling tokens at a moderate temperature *from* a perturbed model adds 1.23–2.34 points of pass@16 on the four coding comparisons. On MathArena it closes most of the gap to plain temperature sampling (Qwen: 36.11 % → 40.97 %, against 43.06 % for temperature alone).
- **Norm layers are enough.** Perturbing only the LayerNorm/RMSNorm weights (less than 0.01 % of the parameters in the models studied) reproduces the full-weight top-1 distributions after `s` is rescaled. On Qwen3-8B: `s_norm = 0.05` matches `s_full = 0.025`, `0.10` matches `0.05`, and `0.15` matches `0.075`, with median JSD between 0.000 and 0.047 nats.

The authors connect this to two other lines of work. The first is evolution strategies, which explore with greedy rollouts of perturbed models, while GRPO explores with sampled tokens. The second is "population serving", which serves perturbed copies of a model and learns from their rewards. Both are arguments in the paper, not things I tested.

## Reproducing the next-token experiment on a CPU

The paper's models are 7–8B. I used [`HuggingFaceTB/SmolLM2-135M`](https://huggingface.co/HuggingFaceTB/SmolLM2-135M) (base model, Apache-2.0, revision `93efa2f`). It has RMSNorm layers like the paper's models, and its input embedding and output head are tied, so perturbing `model.embed_tokens.weight` perturbs both. I didn't find an official code release, so the script below follows the formula in Section 2 of the paper. It perturbs every parameter tensor.

Setup: Python 3.13.18, torch 2.16.0+cpu, transformers 5.27.1, two CPU cores. With 200 draws per setting the script runs in about 19 minutes. Generating the noise for 134.5M weights is most of the ~1 s per draw. The forward pass over 8 prompts takes about 0.1 s. To try it quickly, run `python wss.py 20`.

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

Output of `python wss.py` (200 draws, model-loading progress bars removed):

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

How to read it:

- **`s` works as a temperature knob here too.** The best-fitting temperature rises with `s` on every prompt: `T* = 0` for seven of eight prompts at `s = 0.025`, 0.6–0.8 for six of eight at `s = 0.05`, and 0.6–1.2 for all eight at `s = 0.1`. The share of draws whose top-1 differs from the unperturbed greedy token goes from 1.2 % to 67.1 %. Because the model is different, the `s` values do not carry over from the paper's 7–8B models.
- **The fit gets worse as `s` grows.** The median of the best JSD rises from 0.002 to 0.195 nats. From `s = 0.05` on, it is clearly above the split-half baseline. That is the same pattern as the paper's Figure 3b, but measured on only 8 prompts and 200 draws.
- **The ranking changes.** For "The capital of France is", the token `' a'` wins 13 % of the time at `s = 0.1`, but it is not in the softmax top 4 at any temperature. No temperature can move a token up the ranking. Weight noise can.
- **Norm-only perturbation recovers the full-weight distributions after rescaling.** Here `s_norm = 0.05 / 0.10 / 0.15` best matched `s_full = 0.025 / 0.05 / 0.075`. That is the same factor of two the paper reports for Qwen3-8B. I would not read much into the exact match: the grid is coarse, there are 8 prompts, and the model is different. Also note that the norm weights are 35,136 of 134.5M parameters here, which is **0.026 %**, not "less than 0.01 %". The paper's percentage applies to its larger models.

## Checking the first-order explanation directly

The linearization can be tested without sampling. `torch.func.jvp` computes `J eta` (the logit noise `G_w` per unit of `s`) in one forward-mode pass. The script then compares the true logit change with `s * J eta`. The CPU SDPA attention kernel in torch 2.16 has no forward-mode AD rule, so the model is loaded with eager attention. This takes about a minute.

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

This makes the paper's two caveats concrete:

- **The induced noise is anisotropic and strongly correlated.** The per-token standard deviations differ (26.8 to 42.3), and the noise on `' the'` and `' Paris'` has correlation 0.76. A large part of the noise moves these logits together, and a shift shared by all of them does not change the argmax. What matters is the noise on the *gap*, with a standard deviation of about 22.6 per unit of `s`. At `s = 0.05` that is about 1.1 logits, against a gap of 1.03. That fits `' Paris'` winning 14 % of the time in the sampling run above.
- **The linear model holds up to about `s = 0.05` and then fails abruptly.** Its relative error is 2 %, 5 % and 14 % for `s` up to 0.05. At `s = 0.1` it is 370 %, and the linear model even predicts the wrong top-1. This is one prompt and one draw, so take the exact cut-off as an illustration. Still, the transition falls in the same range where the JSD fit in the first experiment starts to degrade.

## Whole generations

Greedy continuations from four perturbed models, next to four temperature samples. This takes a few seconds.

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

The perturbed models produce different, mostly plausible programs, just as temperature does. Two of the eight are wrong (`return n == n`, and a version that returns `False` for even numbers). With a 135M base model and four samples per method, this only shows that the mechanism works. It is not evidence on quality. The paper's pass@k comparisons are the evidence there.

## Trade-offs and when this is useful

- **Cost per sample.** A full-weight draw means generating noise for every weight and keeping a clean copy to restore from. On my CPU that was about 1 s per draw against 0.1 s for the forward pass. In a server it would also mean a separate set of weights for each request. Norm-only WSS changes about 35k numbers per draw here. That is why the paper calls it a parameter-efficient path toward WSS. My own note, not from the paper: standard batched kernels share one norm weight vector across the batch, so per-request norm weights still need kernel or framework support.
- **Determinism.** With one draw per answer, the noise seed and `s` decide the whole response, and decoding itself is greedy. That is useful when you want to replay a specific variant. It still needs deterministic kernels to reproduce bit for bit.
- **Greedy failure modes come back.** WSS's one large loss in the paper (Qwen3-8B on MathArena) comes with 28.6 % of generations hitting the token limit, which the authors put down to greedy repetition. Adding moderate temperature on top of the perturbation closes most of that gap.
- **`s` must be calibrated for each model.** The useful range of `s` depended on the model in the paper, and it was different again for SmolLM2-135M. The norm-only variant needs its own, larger `s`.
- **It is not a temperature you can dial exactly.** Weight noise reorders tokens and depends on the prompt. If you need a precise distribution (for example for speculative decoding acceptance tests or likelihood-based scoring), token-space sampling is the right tool.

## Takeaways

- You can move the randomness from the decoding step into the weights. To a first order, it becomes correlated Gaussian noise on the logits, and `s` plays the role of `T`.
- On a 135M model on a CPU, the paper's next-token result shows up qualitatively: the best `T` rises with `s`, the fit worsens at larger `s`, tokens get reordered, and norm-only noise matches full-weight noise after rescaling `s` by about 2×.
- The paper's results on multi-token tasks (similar pass@16 on code and math for 7–8B models) are its own reported results. I did not reproduce them.

## References

- Gupta, Lu, Lin, Ellis, Choshen, Anumanchipalli, Li. *Sampling a Language Model by Perturbing Its Weights.* arXiv:2612.27227v1, submitted 2026-12-16. https://arxiv.org/abs/2612.27227
- SmolLM2-135M model card. https://huggingface.co/HuggingFaceTB/SmolLM2-135M
- `torch.func.jvp` documentation. https://docs.pytorch.org/docs/stable/generated/torch.func.jvp.html
- Maddison, Tarlow, Minka. *A\* Sampling* (Gumbel-max background), NeurIPS 2014. https://arxiv.org/abs/1411.0030
- Plappert et al. *Parameter Space Noise for Exploration.* arXiv:1706.01905. https://arxiv.org/abs/1706.01905
