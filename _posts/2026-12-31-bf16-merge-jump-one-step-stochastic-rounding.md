---
title: "One BF16 step away: why a 49/51 model merge can silently become 13/87"
tags: [ml, model-merging, bf16, numerics]
---

## Why this matters

Linear checkpoint merging is one of the cheapest tools in LLM post-training. You average a fine-tuned model with its parent to give back part of the fine-tune (the [WiSE-FT](https://arxiv.org/abs/2109.01903) recipe), or you blend a reasoning expert with a safety expert, and you pick the mix by sweeping one number. The unstated assumption is that the result is continuous: asking for 51% instead of 49% should barely change the model.

A paper posted on 29 December 2026, ["One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well"](https://arxiv.org/abs/2612.46812) (Yu et al., Fudan/PKU), shows that this assumption fails once the merge is saved in BF16, the format almost every open checkpoint ships in. Late-stage post-training moves most of the weights it changes by exactly one representable BF16 value. There is nothing between those two values, so round-to-nearest sends all of them to whichever model has the larger share. In the paper's headline experiment, raising a safety model's share from 49% to 51% raises refusals of harmful prompts by 19.6 percentage points in BF16, against 1.6 points in FP32.

I checked the core mechanism on CPU with a real public pair (DeepScaleR-1.5B and its parent). The paper's step statistics reproduce to the first decimal, and so does the jump: a request for 49% parent comes out as 13.2%. Below is the mechanism, the fix (stochastic rounding), the code, and where it matters.

## Background: BF16 has a grid, and post-training barely moves on it

BF16 has 1 sign bit, 8 exponent bits and 7 mantissa bits. Between 1.0 and 2.0 there are only 128 values, so the gap between neighbours there (one ULP, which the paper calls one *step*) is 2^-7. The gap doubles at every power of two. The paper maps every finite BF16 value to an ordered integer (its Eq. 1):

phi(w) = (1 − 2·sign) · (bits & 0x7FFF)

Neighbouring values differ by exactly 1 in phi, even across exponent boundaries. The *step delta* ΔL = phi(W_post) − phi(W_pre) counts how many representable values each weight moved during post-training.

Two facts combine:

1. **Adam-style updates do not scale with the weight.** In the two FP32 releases they examined (DeepScaleR and DeepCoder-14B), the paper reports that the RMS update in the median matrix varies by only about 5% across weights whose magnitudes span 13–17 powers of two.
2. **The BF16 gap does scale with the weight.** The same absolute update spans several steps on a small weight, about one step on a typical weight, and nothing at all on a large one.

Earlier work by [Miahi & Belilovsky](https://arxiv.org/abs/2602.03839) used the same argument to explain why a single RL step changes few BF16 values. The new paper counts the steps between released checkpoints.

The result (paper's Table 1, ten public parent→target pairs up to 32B parameters): post-training changes 21–61% of the weights, and of those, 49–65% move by exactly one step and 76–85% by at most three. That's for late-stage training (RLVR, safety tuning, DPO). Base→instruct updates are much larger: for Qwen2.5-1.5B and 7B only 25.4% and 19.5% of changes are one step.

## How the jump happens

Write the merge with α as the parent's share: M(α) = W_post − α·ΔW. For a weight with |ΔL| = 1, the only BF16 values near M(α) are W_post and W_pre. Round-to-nearest picks W_post for every α < 0.5 and W_pre for every α > 0.5. All the one-step weights switch together at the midpoint (at exactly 0.5, ties go to even and split about evenly).

To see what a checkpoint actually contains, the paper projects it onto the update. This gives the **applied share** (Eq. 2):

α_eff(W) = ⟨W_post − W, ΔW⟩ / ‖ΔW‖²

Without rounding, α_eff = α. With rounding, the jump across 0.5 is at least J1, the fraction of ‖ΔW‖² carried by one-step weights (Eq. 3). For Skywork-OR1-7B the paper reports J1 = 0.703 and an applied share that jumps from 0.14 to 0.86. Between the Skywork and STAR-1 experts it jumps from 0.28 to 0.72. So "49% STAR-1" is really 28%.

The model behaves like what it contains, not like what you asked for. At a 49% request the BF16 merge refuses 75% of harmful prompts. That is close to an FP32 merge at 28% (74%) and far from one at 49% (91%). Re-running FP32 merges at the applied shares cuts the gap to RN-BF16 from 12.1 to 1.4 points over five further shares. Answer length on GSM8K shows the same effect when Skywork is merged with its own parent (24% shorter vs 2% in FP32).

### Why parameter error doesn't warn you

Nearest rounding minimises the distance to the exact merge, so the usual sanity check ("relative L2 error is small") passes. Near α = 0.5, a one-step weight is equally far from both endpoints. Sending it to either one costs the same error but changes the mix. The paper's Proposition 1 makes this precise: the error lower bound depends on the applied share only through a slope (1 − 2α), which vanishes at one half. In my run below, the round-to-nearest merge has a *smaller* L2 error than the unbiased one (41.5% vs 42.5% of ‖ΔW‖), yet it moves the model's predictions about 200 times further from the FP32 merge.

### The fix: STEPMERGE = stochastic rounding

The paper's STEPMERGE keeps every weight correct in expectation. For an FP32 merged value v between neighbours l < h, it rounds up with probability (v − l)/(h − l) and down otherwise. That is classic stochastic rounding ([Gupta et al., 2015](https://arxiv.org/abs/1502.02551)), seeded and applied when saving. E[α_eff] = α, and independent errors cancel across millions of weights. The paper reports that it cuts the mean refusal gap to FP32 from 12 points to one, and the GSM8K answer-length gap from 157 tokens to 37.

## Code

Versions: Python 3.13, `torch==2.16.0+cpu`, `safetensors==0.8.0`. First, the helpers. Stochastic rounding uses the standard bit trick: add 16 random bits below the BF16 mantissa, then truncate. For an FP32 input this rounds up with probability proportional to the distance from the lower neighbour.

```python
# bf16steps.py
import torch

def phi(w):  # BF16 value -> ordered integer (Eq. 1 of the paper)
    b = w.view(torch.int16).to(torch.int32)
    mag = b & 0x7FFF
    return torch.where(b < 0, -mag, mag)

def sr_bf16(v, gen):  # stochastic rounding FP32 -> BF16
    bits = v.contiguous().view(torch.int32)
    r = torch.randint(0, 1 << 16, bits.shape, dtype=torch.int32, generator=gen)
    return ((bits + r) & ~0xFFFF).view(torch.float32).to(torch.bfloat16)

def applied_share(w, pre, post):  # Eq. 2: project the merge onto the update
    dW = post.double() - pre.double()
    return ((post.double() - w.double()) * dW).sum().item() / dW.pow(2).sum().item()
```

A self-contained toy: 4M "parent" weights drawn from N(0, 0.02²), plus a Gaussian update that is either small (like late-stage RL) or large (like base→instruct).

```python
# toy.py
import torch
from bf16steps import phi, sr_bf16, applied_share

g = torch.Generator().manual_seed(0)
pre = (0.02 * torch.randn(4_000_000, generator=g)).to(torch.bfloat16)
for s in (5e-5, 2e-3):  # update size: "late-stage RL" vs "base -> instruct"
    post = (pre.float() + s * torch.randn(pre.shape, generator=g)).to(torch.bfloat16)
    dL = (phi(post) - phi(pre)).abs()
    changed = dL > 0
    print(f"s={s:g}: changed {changed.float().mean():.1%}, "
          f"one step {(dL == 1).sum() / changed.sum():.1%} of changed")
    for a in (0.49, 0.51):  # a = parent share
        v = post.float() - a * (post.float() - pre.float())
        rn = applied_share(v.to(torch.bfloat16), pre, post)
        sr = applied_share(sr_bf16(v, g), pre, post)
        print(f"   request {a:.2f}: nearest -> {rn:.3f}, stochastic -> {sr:.3f}")
```

```text
s=5e-05: changed 47.0%, one step 59.5% of changed
   request 0.49: nearest -> 0.172, stochastic -> 0.490
   request 0.51: nearest -> 0.828, stochastic -> 0.510
s=0.002: changed 98.2%, one step 3.6% of changed
   request 0.49: nearest -> 0.488, stochastic -> 0.490
   request 0.51: nearest -> 0.512, stochastic -> 0.510
```

The small update gives the paper's late-stage picture and a large jump. The large update spreads changes over many steps, and nearest rounding is then harmless.

### On real checkpoints

The same scan, streamed tensor by tensor so it fits in a few GB of RAM:

```python
# scan_pair.py — usage: python scan_pair.py parent.safetensors target-shard1.safetensors [...]
import sys, torch
from safetensors import safe_open
from bf16steps import phi, sr_bf16

parent = safe_open(sys.argv[1], "pt")
target = {k: h for h in (safe_open(p, "pt") for p in sys.argv[2:]) for k in h.keys()}
g = torch.Generator().manual_seed(42)
n = changed = one = le3 = 0
dw2 = j1 = 0.0
num = {(r, a): 0.0 for r in ("nearest", "stochastic") for a in (0.49, 0.51)}
for k in parent.keys():
    P, T = parent.get_slice(k), target[k].get_slice(k)
    rows = P.get_shape()[0]
    for r0 in range(0, rows, 2048):  # chunk rows to keep memory low
        pre = P[r0:r0 + 2048].reshape(-1)
        post = T[r0:r0 + 2048].reshape(-1).to(torch.bfloat16)  # FP32 targets: RN cast
        dL = (phi(post) - phi(pre)).abs()
        dW = post.double() - pre.double()
        n += dL.numel(); changed += int((dL > 0).sum())
        one += int((dL == 1).sum()); le3 += int(((dL > 0) & (dL <= 3)).sum())
        dw2 += dW.pow(2).sum().item(); j1 += dW[dL == 1].pow(2).sum().item()
        for a in (0.49, 0.51):
            v = post.float() - a * (post.float() - pre.float())
            for rule in ("nearest", "stochastic"):
                w = v.to(torch.bfloat16) if rule == "nearest" else sr_bf16(v, g)
                num[rule, a] += ((post.double() - w.double()) * dW).sum().item()

print(f"params {n/1e9:.2f}B, changed {changed/n:.1%}, one step {one/changed:.1%}, "
      f"<=3 steps {le3/changed:.1%}, J1 {j1/dw2:.3f}")
for (rule, a), x in num.items():
    print(f"{rule:>10} merge, parent share {a}: applied share {x/dw2:.3f}")
```

Parent [DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B) (BF16), target [DeepScaleR-1.5B-Preview](https://huggingface.co/agentica-org/DeepScaleR-1.5B-Preview) (an RL fine-tune of it, released in FP32 and cast to BF16 here, as the paper does). This took 87 s on 2 vCPUs:

```text
params 1.78B, changed 22.6%, one step 63.9%, <=3 steps 84.3%, J1 0.713
   nearest merge, parent share 0.49: applied share 0.132
   nearest merge, parent share 0.51: applied share 0.868
stochastic merge, parent share 0.49: applied share 0.490
stochastic merge, parent share 0.51: applied share 0.510
```

The paper's Table 1 row for DeepScaleR is 22.6% changed, 63.9% one step, 84.3% within three steps, and a merge jump of 0.74. Its Appendix A gives J1 = 0.713. All of these match my run (my jump: 0.868 − 0.132 = 0.736). For contrast, Qwen2.5-0.5B → Qwen2.5-0.5B-Instruct (a pair the paper does not list) gives 97.9% changed, 4.2% one step, J1 0.003 and applied shares of 0.485/0.515. That is the base→instruct regime, with no meaningful jump.

Because DeepScaleR ships in FP32, I could also check the "updates don't scale with the weight" premise. I grouped each ≥1M-element matrix by the parent's exponent (groups of ≥1,000 weights). The ratio of the largest to the smallest RMS FP32 update has a size-weighted median of 1.05 across matrices, the same figure the paper reports.

### Does the jump show up in outputs?

I built three merges at a parent share of 0.49 (exact FP32, round-to-nearest BF16, stochastic BF16) plus an FP32 merge at the applied share 0.132. I ran all of them with FP32 forward passes (Transformers 5.27.1, weights built per module on the fly to fit in 7 GB RAM; the script is not shown here). I teacher-forced the first eight GSM8K test questions with their reference solutions (1,413 tokens). Mean KL in nats per token:

| Comparison | KL |
|---|---|
| FP32@0.49 → stochastic BF16@0.49 | 9.9e-6 |
| FP32@0.49 → nearest BF16@0.49 | 2.0e-3 |
| FP32@0.132 → nearest BF16@0.49 | 3.0e-4 |
| FP32@0.49 → DeepScaleR (BF16) / → parent | 7.1e-3 / 6.9e-3 |

Nearest rounding is about 200× further from the requested merge than stochastic rounding. The paper reports a factor of over 1,500 for this pair in its own setup. My text and token count differ, so only the direction should be compared. The KL is also about 28% of the distance from the requested merge to either endpoint. The nearest-rounded model is 7× closer to the FP32 merge at its applied share than to the one requested, which is the paper's "refuses like the mix it contains" claim at the logit level. It does not collapse exactly onto 0.132, because the multi-step weights still sit near 0.49.

## Trade-offs and limits

- **When it bites.** Jumps need many one-step changes: late-stage RL, DPO or safety tuning on top of a shared parent, with a requested share away from exactly 0.5. A plain 50/50 average is fine, because ties-to-even splits roughly evenly (the paper measures α_eff between 0.498 and 0.500 on its main pairs). The paper's survey of 42 public [MergeKit](https://arxiv.org/abs/2403.13257) pairs found 12 with a jump of at least 0.1 in applied share, with a median of 0.03.
- **Stochastic rounding adds noise.** Per weight, it has higher L2 error than nearest rounding (42.5% vs 41.5% at 0.49 in my run). The errors are unbiased and largely cancel in the outputs. Results depend on the seed. The paper reports a seed-to-seed standard deviation of 1.2–1.4 points in GSM8K accuracy, and at a parent share of 0.30 STEPMERGE scored 1.3 points below one FP32 run.
- **Later quantization does not wash it out.** The paper quantizes merges to INT8, FP8 or INT4 afterwards and finds that the applied share moves by at most 0.010.
- **FP16 storage** has 3 more mantissa bits and stays closer to FP32, but needs FP16 kernels. Casting it to BF16 brings the jump back.
- **Scope of the evidence.** The behavioural tests cover reasoning and safety, use DeepSeek-R1-distilled families, and generate only with models up to 8B. TIES/DARE are measured at the weight level only. All refusal, length and score numbers above are the paper's. I reproduced the weight statistics, the applied shares and one logit-level KL comparison.

The same structure also explains the paper's second tool, STEPZIP. A sign patch with one scale per matrix ([BitDelta](https://arxiv.org/abs/2402.10193)-style) is too small to push large weights across their wide gap. On Skywork, the paper says 44% of changed weights fall back to the parent. Lossless coding of ΔL conditioned on the parent's exponent gets 6–16% of the original size, which the paper reports as 21–34% smaller than FM-Delta. The concurrent [ULPack](https://arxiv.org/abs/2610.14184) codec also conditions on the parent exponent and comes close in size. The first 4–8% (directions plus one fitted step count per tensor and exponent) already runs as a BF16 model.

## Takeaways

- In BF16, a merge is not a continuous function of its coefficient. If most changed weights are one step apart, nearest rounding snaps them all to one side.
- Before shipping a merge, compute the applied share (one dot product per tensor, no inference needed) and compare it with the share you requested.
- Save merges with seeded stochastic rounding, or keep them in FP32/FP16 until the final cast. Don't trust relative L2 error as a check: it hides the problem.
- Count the steps (`phi(post) - phi(pre)`) to see which regime a fine-tune is in. Late-stage updates are mostly one step; base→instruct updates are not.

## References

- Yu et al., "One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well" (arXiv:2612.46812, 29 Dec 2026): https://arxiv.org/abs/2612.46812
- Miahi & Belilovsky, "Understanding and Exploiting Weight Update Sparsity for Communication-Efficient Distributed RL": https://arxiv.org/abs/2602.03839
- Gupta et al., "Deep Learning with Limited Numerical Precision" (stochastic rounding): https://arxiv.org/abs/1502.02551
- Liu et al., "BitDelta: Your Fine-Tune May Only Be Worth One Bit": https://arxiv.org/abs/2402.10193
- Ashok, "ULPack: Reference-Conditioned Lossless Compression of Checkpoint Trajectories": https://arxiv.org/abs/2610.14184
- Goddard et al., "Arcee's MergeKit": https://arxiv.org/abs/2403.13257
- Wortsman et al., "Robust fine-tuning of zero-shot models" (WiSE-FT): https://arxiv.org/abs/2109.01903
- DeepScaleR-1.5B-Preview model card: https://huggingface.co/agentica-org/DeepScaleR-1.5B-Preview
- DeepSeek-R1-Distill-Qwen-1.5B: https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B
- Qwen2.5-0.5B-Instruct: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- GSM8K dataset: https://huggingface.co/datasets/openai/gsm8k
