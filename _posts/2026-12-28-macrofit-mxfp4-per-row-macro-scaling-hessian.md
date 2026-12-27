---
title: "MacroFit: choosing MXFP4 macro scales by output error, reproduced on Qwen3-0.6B"
tags: [ml, quantization, mxfp4, llm-inference]
---

MXFP4 is a 4-bit format that accelerators such as AMD's Instinct MI355X multiply natively: 32 tiny E2M1 numbers share one power-of-two scale. That power-of-two restriction wastes resolution, so people bolt on a second, finer "macro" factor. A paper posted to arXiv on December 24, 2026, *MacroFit: Hardware-Efficient Macro Scaling for MXFP4 Quantization* (Zhao et al., AMD), makes one narrow but useful point: if you share that factor across a whole output row, which is the cheap layout for the GEMM kernel, you should pick it by the error it causes at the layer *output*, using the full activation Gram matrix, not by how well it reconstructs the weights.

This post explains the mechanism, checks the paper's worked counterexample exactly, and then runs all five selection rules on every linear layer of Qwen3-0.6B on a 2-vCPU machine. The paper's numbers and mine are kept apart throughout.

## Background: why MXFP4 needs a second scale

In the OCP Microscaling (MX) format, an MXFP4 block holds 32 values. Each value is E2M1: sign, two exponent bits, one mantissa bit, so the magnitudes are 0, 0.5, 1, 1.5, 2, 3, 4 and 6. The shared block scale is E8M0: an 8-bit exponent with no mantissa, so it can only be a power of two. The paper uses the "even-rounded" scale rule from AMD Quark (the one vLLM's MXFP4 path calls). Writing the block's absolute maximum as `a = m * 2^e` with `m` in [1, 2), the scale is `2^(e-2)` when `m < 7/4` and `2^(e-1)` otherwise, so the largest element lands somewhere in [3.5, 7) before E2M1 rounding and saturation at 6.

Because the scale can only move by factors of two, the E2M1 grid often sits badly relative to the actual values. Macro Block Scaling (MBS, Chhugani et al.) adds a higher-precision factor `c` from the grid `{1, 1 + 1/16, ..., 1 + 15/16}`: quantize `c * w`, then divide by `c` on the way out. Multiplying by `c` slides the values relative to the power-of-two grid; the paper notes that doubling `c` gives the same reconstruction away from exponent limits, so 16 points in [1, 2) cover the useful range. MBS chooses `c` to minimize the squared weight reconstruction error.

The catch is granularity. If the factor changes every 128 input columns, the kernel has to rescale partial dot products inside the reduction loop. If one factor covers an entire output row, its reciprocal is applied once to the finished dot product in the epilogue. The paper measures this on an MI355X: in a vLLM serving run of Qwen3-8B (128 concurrent requests, 8K in / 1K out), per-row scaling cost 0.44% output throughput versus plain MXFP4 round-to-nearest, while 128-column scaling cost 6.03%. In their kernel microbenchmark, per-row was 1.03x the baseline latency and 128-column 1.45x.

## How MacroFit picks the factor

For one output row `w_r` and candidate `c`, the weight error is `dw_r(c) = Q(c * w_r) / c - w_r`. Given the quantized calibration inputs `X_hat` (tokens by input channels), the output error that this weight error causes is

```text
|| dw_r(c) X_hat^T ||^2  =  dw_r(c) H dw_r(c)^T,      H = X_hat^T X_hat
```

`H` is the uncentered Gram matrix of the quantized activations (the paper calls it the empirical activation Hessian). MBS is the special case `H = I`. MacroFit scores all 16 candidates with the dense `H` and takes the minimizer per row. Because the layer's total error is a sum of independent per-row terms, the per-row choices are the exact minimum over all rows for that calibration set; no approximation or inverse is needed, and singular `H` is fine.

Why the dense matrix and not something cheaper? Split the row into the 32-wide MXFP4 groups. The score decomposes into within-group terms `e_k^T H_kk e_k` plus cross-group terms `2 e_k^T H_kl e_l`. A diagonal or block-diagonal score keeps only the first part. But a shared row factor moves every group's rounding at once, so the errors in different groups can add up or cancel in the dot product, and only the cross terms see that. Sharing one factor per row is what makes the joint search tractable: there are 16 candidates regardless of row width, instead of 16 to the power of the number of groups.

The paper compares five rules on the same 16 candidates: RTN (no factor, which is `c = 1`), MBS (weight error), Diagonal (`H_ii` only), Block-32 (one 32x32 block per MXFP4 group) and Dense (MacroFit).

## Reproducing it: the quantizer

Environment for everything below: Python 3.13.18, `torch==2.16.0+cpu`, `transformers==5.27.1`, 2 shared vCPUs, no GPU. The fake quantizer follows the paper's Appendix B. E2M1 midpoints are rounded away from zero, which matches the two tie cases the paper spells out (3.5 rounds to 4; the Triton kernel rounds 5 to 6).

```python
import torch

E2M1 = torch.tensor([0.0, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 6.0])
CANDIDATES = [1 + j / 16 for j in range(16)]  # the MBS/MacroFit grid {1 + j/16}


def e8m0_even_scale(amax):
    # amax = m * 2**e with m in [1, 2): scale = 2**(e-2) if m < 7/4 else 2**(e-1)
    f, E = torch.frexp(amax)              # amax = f * 2**E, f in [0.5, 1)
    m, e = 2 * f, E - 1
    exp = torch.where(m < 1.75, e - 2, e - 1)
    return torch.where(amax > 0, torch.ldexp(torch.ones_like(amax), exp),
                       torch.ones_like(amax))


def round_e2m1(u):
    # nearest E2M1 level, midpoints rounded away from zero, saturate at 6
    a = u.abs().clamp(max=6.0)
    mids = (E2M1[1:] + E2M1[:-1]) / 2     # 0.25, 0.75, ..., 5.0
    idx = torch.bucketize(a, mids.to(a.dtype), right=True)
    return torch.sign(u) * E2M1.to(a.dtype)[idx]


def mxfp4(x, group=32):
    """Fake-quantize the last dim in groups of 32: E2M1 values, E8M0 scale."""
    g = x.reshape(*x.shape[:-1], -1, group)
    s = e8m0_even_scale(g.abs().amax(-1, keepdim=True))
    return (round_e2m1(g / s) * s).reshape(x.shape)


def candidate_errors(W):
    """dW[k] = Q(c_k * W) / c_k - W for every candidate c_k, shape (16, m, d)."""
    return torch.stack([mxfp4(c * W) / c - W for c in CANDIDATES])
```

## Check 1: the paper's counterexample, exactly

Appendix C proves that no rule looking only at the diagonal blocks of `H` can always find the Dense winner. The construction is a 64-wide row, `w = [1 (x32), 15/8 (x32)]`, and two Gram matrices that differ only in the sign of the off-diagonal block, `[[4I, +-3I], [+-3I, 4I]]`. The paper tabulates the normalized Dense losses at candidates `k = 17, 25, 26` (where `c = k/16`) as exact fractions. Running the quantizer above:

```python
# Appendix C, Proposition 1 of arXiv:2612.40738, checked numerically (B = 32).
from fractions import Fraction
import torch
from mxfp4 import candidate_errors

torch.set_default_dtype(torch.float64)
B = 32
w = torch.cat([torch.ones(B), torch.full((B,), 15 / 8)])[None]   # 1 x 64 weight row
I = torch.eye(B)
H = {"H+": torch.cat([torch.cat([4 * I, 3 * I], 1), torch.cat([3 * I, 4 * I], 1)]),
     "H-": torch.cat([torch.cat([4 * I, -3 * I], 1), torch.cat([-3 * I, 4 * I], 1)])}

dW = candidate_errors(w)[:, 0]                       # (16 candidates, 64)
frac = lambda v: str(Fraction(v).limit_denominator(100_000))
for name, Hs in H.items():
    dense = torch.einsum("ki,ij,kj->k", dW, Hs, dW)
    bd = Hs * torch.block_diag(torch.ones(B, B), torch.ones(B, B))
    block = torch.einsum("ki,ij,kj->k", dW, bd, dW)
    k = lambda v: 16 + int(v.argmin())               # candidate c = k / 16
    print(f"{name}: block-diagonal picks k={k(block)}, dense picks k={k(dense)}; "
          f"dense loss/(4B) at k=17,25,26 = "
          + ", ".join(frac(dense[j - 16].item() / (4 * B)) for j in (17, 25, 26)))
```

```text
H+: block-diagonal picks k=17, dense picks k=25; dense loss/(4B) at k=17,25,26 = 53/18496, 37/40000, 109/10816
H-: block-diagonal picks k=17, dense picks k=26; dense loss/(4B) at k=17,25,26 = 77/18496, 253/40000, 37/10816
```

All six fractions match the paper's table, and so do the choices: block-diagonal scoring picks `k = 17` for both matrices, while Dense picks 25 for `H+` and 26 for `H-`. The two winners produce the same MXFP4 codes; only the final `1/c` differs, which flips the sign of the second half's error so that it cancels against the first half under one correlation sign and not the other. I also compared the quantized values of both halves for all 16 candidates against the paper's `(a_k, b_k)` table, including the 5-to-6 tie at `k = 20` (check not shown); they match, so the quantizer follows the paper's rounding rules on these inputs.

## The selection rule as a function

```python
import torch
from mxfp4 import mxfp4, CANDIDATES


def select_row_factors(W, H, rule="dense"):
    """Pick one macro factor per output row of W (m x d).

    H is the Gram X_hat^T X_hat of quantized calibration inputs (d x d).
    rule: "mbs" (weight SSE), "diag", "block32", or "dense" (MacroFit).
    """
    if rule == "diag":
        H = torch.diag(torch.diag(H))
    elif rule == "block32":
        mask = torch.block_diag(*[torch.ones(32, 32, dtype=H.dtype)] * (H.shape[0] // 32))
        H = H * mask
    scores = []
    for c in CANDIDATES:
        dW = mxfp4(c * W) / c - W                      # whole-row error under c
        scores.append((dW ** 2).sum(1) if rule == "mbs"
                      else ((dW @ H) * dW).sum(1))      # dW_r H dW_r^T per row
    idx = torch.stack(scores).argmin(0)                 # first minimizer on ties
    c = torch.tensor(CANDIDATES, dtype=W.dtype)[idx][:, None]
    return c[:, 0], mxfp4(c * W) / c                    # factors, dequantized weights
```

## Check 2: every linear layer of Qwen3-0.6B

The paper's experiments use Qwen3-8B, Gemma-4-12B and Qwen3.5-35B-A3B on GPUs. I ran the same five rules on Qwen3-0.6B (FP32 on CPU), layer by layer:

- Calibration: 16 windows of 512 tokens from the WikiText-2 train split (8,192 tokens). The paper uses 128 Pile texts of up to 512 tokens.
- Activations: each projection's input comes from the unquantized model, then gets plain MXFP4 round-to-nearest, and `H = X_hat^T X_hat`. The paper's default instead feeds inputs from an MBS-quantized model and uses a per-token activation macro factor; its Table 14 shows plain RTN activations as an ablation.
- Held-out: 8 different 512-token windows from the WikiText-2 test split, for the weight-induced error `E_weight` and the complete W4A4 error `||X_hat W_hat^T - X W^T||^2`.
- All 196 projections (q, k, v, o, gate, up, down in 28 blocks), 344,064 rows. Embeddings and the LM head stay unquantized.

The scoring loop in my calibration script is the same computation as `select_row_factors`; re-running the function on layer 0's `q_proj` reproduced the script's picks for all four rules on 100% of rows. Here is the summary over all layers (QSNR is `10 log10(signal / error)` in dB, averaged over layers; `E_weight %` is pooled held-out weight-induced error as a percentage of the reference output energy):

```text
196 projections, 344,064 rows
method    weight QSNR  E_weight %  W4A4 QSNR (layer means; E_weight pooled)
rtn            18.911      0.7998     16.493
mbs            19.244      0.7047     16.675
diag           19.068      0.5749     16.960
block32        19.048      0.5198     17.048
dense          19.011      0.4630     17.242
dense vs mbs: higher weight error in 196/196 layers, lower W4A4 output error in 196/196
dense vs mbs     : changed 87.49% of rows; on changed rows dense wins held-out 85.18%, pooled SSE reduction 37.15%
dense vs diag    : changed 79.75% of rows; on changed rows dense wins held-out 79.34%, pooled SSE reduction 23.37%
dense vs block32 : changed 76.45% of rows; on changed rows dense wins held-out 76.50%, pooled SSE reduction 14.41%
```

The pattern the paper describes shows up clearly at this scale:

- MBS has the best weight QSNR, as it must, since that is what it optimizes. Dense has a *lower* weight QSNR than MBS in every one of the 196 layers, and a *higher* held-out complete W4A4 output QSNR in every one of them. The paper reports the same split on Qwen3-8B for its Block-128 variant: weight QSNR down in all 252 layers, W4A4 output QSNR up in 247.
- The rules get monotonically better at the output as they keep more of `H`: RTN, MBS, Diagonal, Block-32, Dense. Adding only the cross-group terms (Block-32 to Dense) cuts pooled held-out `E_weight` by another 11%, from 0.5198% to 0.4630% of the output energy.
- Dense and Block-32 pick different factors on 76.45% of rows. The paper's number for Qwen3-8B is 75.43%. On the changed rows, Dense has lower held-out weight-induced error on 76.50% (paper: 70.53%) and a pooled reduction of 14.41% (paper: 21.83%). Different model, data and activation path, so only the direction and rough size should be compared.

Local errors are not the end metric, so I also measured token-level perplexity on 16 further WikiText-2 test windows (8,176 predicted tokens), W4A4 with every projection's weights and inputs in MXFP4. The FP32 and RTN lines come from one run and the other four from a second run of the same script; the times are per method on the shared CPUs:

```text
fp32        ppl 27.244
rtn         ppl 44.647  (88s)
mbs         ppl 43.327  (92s)
diag        ppl 39.721  (87s)
block32     ppl 40.913  (86s)
dense       ppl 37.201  (84s)
```

Dense recovers about 43% of the perplexity gap between RTN and full precision, against 8% for MBS. Block-32 is worse than Diagonal here even though its local error is lower, a reminder that layer-local gains do not translate one-to-one; the paper also finds non-monotonic end-to-end results across its Hessian variants and calibration splits. These are single runs with a single calibration split on a small model under fairly harsh W4A4 settings, so treat them as a sanity check of the direction, not as a benchmark.

## What the paper reports at scale

From the paper (its numbers, not mine): in the main per-row W4A4 comparison, MacroFit lowers WikiText-2 word perplexity versus MBS from 13.82 to 13.31 on Qwen3-8B, 12.39 to 10.93 on Gemma-4-12B and 8.46 to 8.36 on Qwen3.5-35B-A3B, and raises the six-task mean accuracy on all three (67.12 to 67.61, 61.20 to 61.79, 74.67 to 75.51). The authors are careful about the accuracy side: the paired 95% bootstrap intervals for the six-task gains on Qwen3-8B and Gemma-4-12B include zero, and across four Qwen3-8B calibration splits Dense beats Diagonal on mean accuracy in only two, even though the layer-level output QSNR gain is nearly identical (+0.206 to +0.208 dB) on all four. With 16-value MXFP4 groups and one factor per 128 columns, MacroFit's six-task mean comes within 0.44 points of NVFP4 RTN.

## Trade-offs and limits

- **It optimizes the weight-induced error, not the full W4A4 error.** The paper's "Full" objective also scores the interaction between weight and activation errors and gets lower complete W4A4 error; end-to-end perplexity favored Dense on Qwen3-8B and Full on Gemma-4-12B. Neither is a clear winner.
- **Calibration cost scales with `d^2`.** Dense needs a `d x d` Gram per projection input. That is cheap for a 0.6B model (my whole calibration took about 20 minutes on 2 vCPUs in float64, forward passes included), but the paper's Qwen3-8B run held 33.8 GiB of FP32 Grams, and Dense accumulation plus search took 284.9 s versus 261.6 s for Diagonal. Routed MoE experts often see fewer calibration tokens than their input width, so their Grams are singular; the score still works, but it is fit on little data.
- **Per-row is a layout choice.** Finer sharing (32 to 256 columns) generally gives better quality in the paper's Table 1, though not strictly monotonically, and it costs kernel time. MacroFit is about getting the most out of the cheap layout.
- **It composes rather than competes.** The factor is chosen before any GPTQ-style weight update, and the paper shows it can precede GPTQ or a SoScale-style search, though those combinations were not run with matched activation paths.
- **My reproduction is narrow.** One small model, one calibration split, no task accuracy, unquantized upstream activations, and plain RTN for activations instead of the paper's per-token activation factor.

## Takeaways

- With one macro factor per output row, there are only 16 candidates, so you can afford to score each one by its true output error under the dense activation Gram matrix.
- Weight reconstruction error is the wrong target: on Qwen3-0.6B, the Dense choice had worse weight QSNR and better output QSNR in all 196 layers.
- The cross-group terms matter. Keeping only the 32x32 diagonal blocks changes the decision on about three quarters of rows, both in the paper and in this reproduction.
- Inference cost is unchanged from per-row MBS, so it is an easy upgrade to a per-row MXFP4 pipeline. Still check end-to-end metrics: local error and perplexity did not move in lockstep in the paper or in my run.

## References

- Zhao et al., "MacroFit: Hardware-Efficient Macro Scaling for MXFP4 Quantization" (arXiv:2612.40738, v1, December 24, 2026): https://arxiv.org/abs/2612.40738
- Chhugani et al., "Unveiling the Potential of Quantization with MXFP4: Strategies for Quantization Error Reduction" (Macro Block Scaling): https://arxiv.org/abs/2603.08713
- OCP Microscaling Formats (MX) Specification v1.0: https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf
- Rouhani et al., "Microscaling Data Formats for Deep Learning": https://arxiv.org/abs/2310.10537
- vLLM v0.9.1 MXFP4 utilities (even-rounded E8M0 scale via AMD Quark): https://raw.githubusercontent.com/vllm-project/vllm/v0.9.1/vllm/model_executor/layers/quantization/utils/mxfp4_utils.py
- Frantar et al., "GPTQ": https://arxiv.org/abs/2210.17323
- Zhao et al., "SoScale: Second-Order Scale Search for FP4 Quantization": https://arxiv.org/abs/2611.16426
- Qwen3-0.6B model card: https://huggingface.co/Qwen/Qwen3-0.6B
- WikiText dataset: https://huggingface.co/datasets/Salesforce/wikitext
