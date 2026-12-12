---
title: "Rotated Fourier Surrogate: a drop-in replacement for STE in quantization-aware training"
tags: [ml, quantization, pytorch, qat]
---

If you ship a model to a phone, you will probably quantize it. At 8 bits, post-training quantization usually works fine. At 4 bits and below, many teams use quantization-aware training (QAT), which fine-tunes the model with the rounding inside the forward pass so the weights can adapt to it. Almost every QAT recipe gets gradients through that rounding the same way, with the **straight-through estimator (STE)**. STE pretends that `round(x)` has derivative 1.

A paper from Meta posted to arXiv on November 30, 2026 (v2 on December 5) proposes a small change to that backward pass: [Quantization Everywhere with Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568) (Tianyi Chen et al.). The method, **RFS**, leaves the forward pass alone. It still uses exact rounding. In the backward pass, it multiplies the STE gradient by a factor computed from the value before and after rounding. Set the one hyperparameter to zero and you get STE back. The paper reports gains in LLM QAT, post-training quantization, distillation, binary networks and recommendation models.

This post derives the multiplier, implements it as a 15-line `torch.autograd.Function`, checks the paper's closed-form claims numerically, and runs two small CPU experiments. All code below was run with PyTorch 2.15.0 (CPU build) on Python 3.13. The LLM-scale numbers come from the paper. I did not reproduce them.

## Background: what STE throws away

A uniform quantizer maps a value to an integer grid:

```text
x  = x_original / s          (s = step size / scale)
xq = clip(round(x) + z, qmin, qmax)
```

The derivative of `round` is zero almost everywhere and undefined at the jumps, so backpropagation through it gives no signal at all. STE (Bengio, Léonard and Courville, 2013) replaces `∂xq/∂x` with 1 inside the clipping range. It is simple and cheap. But the backward pass now treats the staircase as a straight line. A weight sitting exactly on a grid point gets the same gradient as one that is about to cross into the next bin. The paper calls this the forward-backward mismatch, and it argues that it hurts more below 4 bits.

Earlier fixes trade one problem for another, according to the paper's Table 1 and Section 4:

- **DSQ** swaps rounding for a sharpening `tanh` staircase. That changes the forward pass too, and the paper proves its gradient variance goes to infinity as the curve approaches true rounding.
- **EWGS** rescales the gradient using the quantization error and the gradient's sign. The paper shows this adds a bias proportional to gradient noise. Its adaptive variant also needs Hessian estimates.
- **FDA-BNN** uses a truncated Fourier series of the sign function. It is made for binary networks and needs an extra noise-adaptation module.

## How RFS works

### Rotate the staircase

Plot `xq = round(x)` and you get a staircase. Rotate the plane by 45°, using new coordinates `t = (x + xq)/√2` and `f = (xq − x)/√2`. The staircase becomes a continuous **triangle wave** with period `√2`. A continuous periodic function has a well-behaved Fourier series. The paper writes it down (Eq. 4) and treats the amplitude `A` as a tunable damping parameter rather than the exact value `2√2/π²`.

### Rotate back and differentiate

Keep only the first Fourier term (the paper's default, `M = 0`), map the curve back to `(x, xq)` coordinates, and differentiate implicitly. You get the multiplier that RFS applies to the incoming gradient (Eq. 7):

```text
                1 − √2·π·A·cos(π(x + xq))
g_RFS(x, xq) = ---------------------------        ∂L/∂x ≈ ∂L/∂xq · g_RFS
                1 + √2·π·A·cos(π(x + xq))
```

With `A = 0`, `g_RFS = 1`, which is exactly STE. The appendix writes the same quantity with `cos(π(x − xq))` instead. The two forms agree because `xq` is an integer and cosine has period 2π.

One property is easy to miss when you only look at the formula. With round-to-nearest, `x − xq` always lies in `[−0.5, 0.5]`, so the cosine is never negative. That makes `g_RFS` at most 1. It equals 1 at the bin edges and reaches its minimum `(1 − √2πA)/(1 + √2πA)` when `x` sits exactly on a grid point. In practice, then, RFS is **a position-dependent damping of STE**. It barely moves weights that already sit near a quantization level. Weights close to a decision boundary keep the full STE gradient.

### Choosing A: a condition-number argument

The ratio between the largest and smallest multiplier is `κ = (1 + √2πA)/(1 − √2πA)` for `M = 0`. Solve for `A`, and capping `κ ≤ 100` gives `A ≤ 0.2206`. The paper's default `κ = 10` gives `A ≈ 0.184`. As `A` approaches `1/(√2π) ≈ 0.225`, the minimum goes to zero and the gradient vanishes at grid points, just as true rounding does. The paper's experiments use a range of values: 0.184 by default, 0.21 for LLaMA QAT, 0.05 for CNNs and BNNs, and 0.05–0.21 for activations in PTQ.

### Activations need a normalized version

The gradient for a weight passes through only that weight's own multiplier. For activations, QAT usually learns a shared step size `s`, so its gradient sums contributions from many activations. A few outliers with unusual multipliers could dominate that sum. The paper divides each multiplier by the stop-gradient batch mean (Eq. 10) so the average is 1. It reports that without this step, MobileNetV2 at W3A3 lost about 3.5% against its PTQ baseline.

## Code: RFS as an autograd function

This is my implementation of Eq. 7. I could not find official code linked from the paper. The paper mentions an "optimized kernel", but plain PyTorch elementwise ops are enough for a demonstration.

```python
# rfs.py -- Rotated Fourier Surrogate (first order, M = 0) for PyTorch.
# Written from Eq. 7 of arXiv:2612.00568v2; not the authors' code.
import math
import torch


def rfs_multiplier(x: torch.Tensor, xq: torch.Tensor, A: float) -> torch.Tensor:
    """g_RFS = (1 - sqrt(2)*pi*A*cos(pi*(x + xq))) / (1 + sqrt(2)*pi*A*cos(pi*(x + xq)))."""
    c = math.sqrt(2) * math.pi * A
    cos = torch.cos(math.pi * (x + xq))
    return (1 - c * cos) / (1 + c * cos)


class RoundRFS(torch.autograd.Function):
    """Forward: exact round-to-nearest. Backward: grad * g_RFS (A = 0 gives STE)."""

    @staticmethod
    def forward(ctx, x, A):
        xq = torch.round(x)
        ctx.save_for_backward(x, xq)
        ctx.A = A
        return xq

    @staticmethod
    def backward(ctx, grad_out):
        x, xq = ctx.saved_tensors
        if ctx.A == 0.0:
            return grad_out, None                      # plain STE
        return grad_out * rfs_multiplier(x, xq, ctx.A), None


def fake_quant_weight(w: torch.Tensor, bits: int, A: float) -> torch.Tensor:
    """Symmetric per-output-channel fake quantization with a fixed max-abs scale."""
    qmax = 2 ** (bits - 1) - 1
    qmin = -(2 ** (bits - 1))
    s = (w.detach().abs().amax(dim=1, keepdim=True) / qmax).clamp_min(1e-8)
    x = torch.clamp(w / s, qmin - 0.5, qmax + 0.5)   # clip: zero grad outside the range
    return RoundRFS.apply(x, A).clamp(qmin, qmax) * s


def amplitude_for_condition_number(kappa: float) -> float:
    """A = (kappa - 1) / ((kappa + 1) * sqrt(2) * pi) for M = 0 (B_0 = 1)."""
    return (kappa - 1) / ((kappa + 1) * math.sqrt(2) * math.pi)
```

The quantizer is deliberately minimal: symmetric, per-channel, with a max-abs scale that is not learned. In a real QAT stack such as LSQ- or ParetoQ-style recipes, you would replace only the `round` call and keep everything else.

## Checking the theory numerically

The paper makes several closed-form claims: the `A` values for `κ = 10` and `κ = 100`, and in Theorem 4.2 the limits of the multiplier's mean (`4/π − 1`) and variance (`16/(3π) − 16/π²`) as `A → 1/(√2π)`, for `x` uniform over the range. All of them can be checked on a dense grid:

```python
# check_theory.py -- numerically checks the closed-form claims in Sections 3.2 and 4.2.
import math
import torch
from rfs import rfs_multiplier, amplitude_for_condition_number, RoundRFS

torch.set_default_dtype(torch.float64)
print(f"A for kappa=10 : {amplitude_for_condition_number(10):.4f}")
print(f"A for kappa=100: {amplitude_for_condition_number(100):.4f}")

x = torch.linspace(-3, 3, 600_001)
xq = torch.round(x)
A = 0.184
g = rfs_multiplier(x, xq, A)
print(f"A=0.184: g in [{g.min():.4f}, {g.max():.4f}], max/min = {g.max() / g.min():.2f}")
print("g at x = 0, 0.25, 0.49:",
      [round(v, 4) for v in rfs_multiplier(torch.tensor([0., .25, .49]), torch.tensor([0., 0., 0.]), A).tolist()])

# cos(pi(x + xq)) == cos(pi(x - xq)) because xq is an integer (Eq. 7 vs. Eq. 31 in the appendix)
diff = (torch.cos(math.pi * (x + xq)) - torch.cos(math.pi * (x - xq))).abs().max()
print(f"max |cos(pi(x+xq)) - cos(pi(x-xq))| = {diff:.1e}")

# Theorem 4.2 limits as A -> 1/(sqrt(2) pi)
A_lim = 1 / (math.sqrt(2) * math.pi) * (1 - 1e-9)
g = rfs_multiplier(x, xq, A_lim)
print(f"E[g]   = {g.mean():.4f}   (4/pi - 1         = {4 / math.pi - 1:.4f})")
print(f"Var[g] = {g.var():.4f}   (16/(3pi) - 16/pi^2 = {16 / (3 * math.pi) - 16 / math.pi ** 2:.4f})")

# A = 0 is exactly STE
xr = torch.randn(5, requires_grad=True)
RoundRFS.apply(xr, 0.0).sum().backward()
print("A=0 grads:", xr.grad.tolist())
```

Output:

```text
A for kappa=10 : 0.1842
A for kappa=100: 0.2206
A=0.184: g in [0.1004, 1.0000], max/min = 9.96
g at x = 0, 0.25, 0.49: [0.1004, 0.2674, 0.9499]
max |cos(pi(x+xq)) - cos(pi(x-xq))| = 3.8e-15
E[g]   = 0.2732   (4/pi - 1         = 0.2732)
Var[g] = 0.0765   (16/(3pi) - 16/pi^2 = 0.0765)
A=0 grads: [1.0, 1.0, 1.0, 1.0, 1.0]
```

Every number matches the paper. The bounded variance (≈ 0.076, as the paper states) is the paper's main argument against DSQ, whose variance diverges as it sharpens.

## Experiment 1: the noisy quantized quadratic

Section 5.1 of the paper uses a synthetic benchmark: minimize `½(round(x) − x*)ᵀ H (round(x) − x*)` where `x* ∈ {−1, +1}^d`. Every coordinate starts inside its correct bin, and Gaussian noise is added to `∂L/∂xq` before the surrogate is applied. It is a test of whether the optimizer can *stay* at a quantized optimum when gradients are noisy, which is what late-stage QAT on small batches looks like. The paper reports, for `σ = 3`, 99.36% recovery for RFS (`A = 0.184`) versus 94.60% for EWGS (`δ = 0.001`).

The paper does not give `H`, the learning rate or the step count, so this is a re-creation, not a reproduction. I used `d = 100`, a random rotation with eigenvalues log-spaced from 0.1 to 10, SGD with learning rate 0.05, 300 steps, and 20 trials per cell. I also added a control the paper doesn't have. RFS shrinks gradients on average (mean multiplier 0.357 at `A = 0.184`), so I also ran STE with its learning rate multiplied by 0.357.

```python
# quadratic.py -- a small re-creation of the controlled benchmark in Section 5.1 (Eq. 12).
# H, learning rate, step count and seeds are my choices; the paper does not list them.
import math
import torch
from rfs import RoundRFS, rfs_multiplier

torch.manual_seed(0)
d, steps, lr, trials = 100, 300, 0.05, 20
Q, _ = torch.linalg.qr(torch.randn(d, d))
H = Q @ torch.diag(torch.logspace(-1, 1, d)) @ Q.T     # SPD, eigenvalues 0.1 .. 10, coupled


def run(A: float, sigma: float, lr: float, seed: int) -> tuple[float, float]:
    g = torch.Generator().manual_seed(seed)
    x_star = torch.randint(0, 2, (d,), generator=g).float() * 2 - 1
    x = (x_star + torch.rand(d, generator=g) - 0.5).requires_grad_()   # start inside the right bins
    for _ in range(steps):
        xq = RoundRFS.apply(x, A)
        # noise is added to dL/dxq *before* the surrogate, as in the paper
        noise = sigma * torch.randn(d, generator=g)
        xq.register_hook(lambda grad, n=noise: grad + n)
        loss = 0.5 * (xq - x_star) @ H @ (xq - x_star)
        x.grad = None
        loss.backward()
        with torch.no_grad():
            x -= lr * x.grad
    with torch.no_grad():
        xq = torch.round(x)
        recovery = (xq == x_star).float().mean().item()
        qloss = (0.5 * (xq - x_star) @ H @ (xq - x_star)).item()
    return recovery, qloss


A = 0.184
u = torch.rand(1_000_000) * 4 - 2
mean_g = rfs_multiplier(u, torch.round(u), A).mean().item()
print(f"mean RFS multiplier at A={A}: {mean_g:.3f}")
configs = [("STE", 0.0, lr), ("RFS A=0.184", A, lr), (f"STE, lr x {mean_g:.3f}", 0.0, lr * mean_g)]
print(f"{'sigma':>5} | " + " | ".join(f"{n:>22}" for n, _, _ in configs))
for sigma in [0.5, 1.0, 2.0, 3.0]:
    cells = []
    for name, a, eta in configs:
        res = [run(a, sigma, eta, s) for s in range(trials)]
        rec = sum(r for r, _ in res) / trials
        ql = sum(q for _, q in res) / trials
        cells.append(f"{100 * rec:6.2f}% / loss {ql:7.3f}")
    print(f"{sigma:>5} | " + " | ".join(f"{c:>22}" for c in cells))
```

Output (about 10 seconds on CPU):

```text
mean RFS multiplier at A=0.184: 0.357
sigma |                    STE |            RFS A=0.184 |        STE, lr x 0.357
  0.5 |  97.90% / loss   2.284 |  99.80% / loss   0.171 |  99.55% / loss   0.445
  1.0 |  89.00% / loss   9.543 |  99.85% / loss   0.171 |  98.10% / loss   1.854
  2.0 |  67.95% / loss  17.069 |  99.55% / loss   0.523 |  87.00% / loss   8.921
  3.0 |  52.60% / loss  24.708 |  97.15% / loss   2.271 |  74.25% / loss  13.128
```

Lowering STE's learning rate helps, but it does not close the gap. At `σ = 3`, RFS keeps 97% of coordinates in the right bin, while learning-rate-matched STE keeps 74%. The benefit comes from *where* the damping is applied, not just from a smaller average step. Noise near a grid point is suppressed, so a weight has to drift a long way before it gets full-strength kicks. Keep in mind that this benchmark rewards exactly that behavior, because the starting point is already optimal.

## Experiment 2: 2- and 3-bit QAT of a small MLP

Next is a closer-to-real test: a 3-layer MLP (32→256→256→10) trained from scratch with fake-quantized weights on a synthetic teacher-labeled task. It uses Adam (lr 2e-3), batch 128, 15 epochs, 20k training and 10k test samples, and 5 seeds per row. The "float" row uses 16-bit fake quantization as a stand-in.

```python
# qat_mlp.py -- low-bit weight-only QAT of a small MLP with STE vs. RFS on CPU.
import statistics
import torch
import torch.nn as nn
import torch.nn.functional as F
from rfs import fake_quant_weight


class QLinear(nn.Linear):
    def __init__(self, i, o, bits, A):
        super().__init__(i, o)
        self.bits, self.A = bits, A

    def forward(self, x):
        return F.linear(x, fake_quant_weight(self.weight, self.bits, self.A), self.bias)


def make_data(seed=1234, n_train=20_000, n_test=10_000, dim=32, classes=10):
    g = torch.Generator().manual_seed(seed)
    teacher = [torch.randn(dim, 128, generator=g), torch.randn(128, classes, generator=g)]
    def sample(n):
        x = torch.randn(n, dim, generator=g)
        y = (torch.tanh(x @ teacher[0] / dim ** 0.5) @ teacher[1]).argmax(1)
        return x, y
    return sample(n_train), sample(n_test)


def train(bits, A, seed, data, epochs=15, lr=2e-3):
    (xtr, ytr), (xte, yte) = data
    torch.manual_seed(seed)
    model = nn.Sequential(QLinear(32, 256, bits, A), nn.ReLU(),
                          QLinear(256, 256, bits, A), nn.ReLU(),
                          QLinear(256, 10, bits, A))
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    for _ in range(epochs):
        perm = torch.randperm(len(xtr))
        for i in range(0, len(xtr), 128):
            idx = perm[i:i + 128]
            loss = F.cross_entropy(model(xtr[idx]), ytr[idx])
            opt.zero_grad()
            loss.backward()
            opt.step()
    with torch.no_grad():
        return (model(xte).argmax(1) == yte).float().mean().item() * 100


if __name__ == "__main__":
    torch.set_num_threads(2)
    data = make_data()
    seeds = range(5)
    print(f"torch {torch.__version__}")
    for bits in [32, 3, 2]:
        settings = [("float", 0.0)] if bits == 32 else [("STE", 0.0), ("RFS A=0.05", 0.05), ("RFS A=0.184", 0.184)]
        for name, A in settings:
            if bits == 32:
                accs = [train(16, 0.0, s, data) for s in seeds]   # 16-bit fake quant ~ float
            else:
                accs = [train(bits, A, s, data) for s in seeds]
            print(f"W{bits:<2} {name:<12} test acc {statistics.mean(accs):6.2f} +/- {statistics.stdev(accs):4.2f}  "
                  f"(runs: {', '.join(f'{a:.1f}' for a in accs)})")
```

Output (about 5 minutes on 2 CPU threads):

```text
torch 2.15.0+cpu
W32 float        test acc  75.12 +/- 0.46  (runs: 75.3, 74.8, 74.9, 74.8, 75.9)
W3  STE          test acc  74.30 +/- 0.49  (runs: 73.7, 74.8, 73.8, 74.6, 74.6)
W3  RFS A=0.05   test acc  74.79 +/- 0.42  (runs: 74.8, 74.4, 74.3, 75.1, 75.3)
W3  RFS A=0.184  test acc  75.88 +/- 0.17  (runs: 75.9, 75.9, 76.0, 75.6, 76.0)
W2  STE          test acc  72.95 +/- 0.47  (runs: 73.3, 72.3, 72.8, 73.5, 72.8)
W2  RFS A=0.05   test acc  73.09 +/- 0.51  (runs: 72.4, 73.3, 73.1, 72.9, 73.8)
W2  RFS A=0.184  test acc  73.87 +/- 0.42  (runs: 73.8, 73.7, 74.1, 74.5, 73.4)
```

With `A = 0.184`, RFS beats STE by about 1.6 points at 3 bits and 0.9 points at 2 bits, and every RFS run at 3 bits beats every STE run. `A = 0.05` lands between the two, as the "A interpolates from STE" view predicts. Two caveats. First, Adam normalizes each parameter's update by its own gradient history, so a uniform shrink of the gradient would do almost nothing here. What matters is RFS's *relative* reweighting across weights and over time. Second, the 3-bit RFS model beats the float baseline. That most likely means quantization noise is acting as a regularizer on this small, overfitting-prone toy task. It is not evidence that 3-bit models beat float ones. This is a toy. Don't read the size of the gain as a forecast for your model.

## What the paper reports at scale

The headline numbers, all from the paper and not reproduced here:

- **LLM QAT (on top of ParetoQ, weight-only INT):** on LLaMA-3.2-1B at 3 bits, the eight-task mean over seeds rises from 58.80 ± 0.63 (ParetoQ) to 59.93 ± 0.14 (RFS). The paper emphasizes lower run-to-run variance and fewer training collapses at 2–3 bits more than peak scores. Some ∆ entries in Table 2 don't match the differences between the printed scores, so I quote raw values only.
- **NVFP4 W4A4KV4 QAT of DeepSeek-R1-14B (ReQAT):** AIME-2025 goes from 17/30 to 20/30 with RFS on weights and activations, and MATH-500 from 94.0% to 96.2%. The sample sizes are small.
- **PTQ:** activation RFS on SpinQuant lowers LLaMA-2-7B WikiText-2 perplexity from 5.93 to 5.69 at W4A4.
- **Cost:** on LLaMA 1B–13B, backward time and memory are reported as close to STE. DSQ and EWGS are slower, and EWGS's Hessian-based backward uses roughly 3× the peak memory.

## Trade-offs and when to use it

- **It's one more hyperparameter.** The paper's own runs use `A` from 0.01 to 0.21 depending on the setting. Start at 0.184 for weights and sweep within the well-conditioned range. For activations, use the normalized variant and a smaller `A`.
- **It only changes the backward pass.** Your exported model, kernels and inference runtime stay the same, which makes RFS cheap to try in an existing QAT pipeline.
- **The gains are modest outside the hard regime.** On ImageNet ResNets, the paper itself finds RFS roughly tied with EWGS. The biggest reported effects are at 2–3 bits and in training stability.
- **There is no reference implementation yet**, as far as I could find. The paper is new and has not been peer reviewed. Several table entries look inconsistent, so treat the exact deltas with care.

## Takeaways

- STE treats rounding as the identity in the backward pass. RFS multiplies that gradient by `(1 − c·cos π(x+xq))/(1 + c·cos π(x+xq))`, where `c = √2πA`, and becomes STE at `A = 0`.
- Within a rounding bin, the multiplier ranges from `(1−c)/(1+c)` at the grid point to 1 at the bin edge. So RFS damps the gradient most for weights sitting on a quantization level.
- The paper's constants (`A ≈ 0.184` for κ = 10, `A ≤ 0.2206` for κ ≤ 100, limiting mean `4/π − 1`, limiting variance ≈ 0.076) all check out numerically.
- In my CPU toys, RFS held quantized optima under gradient noise far better than STE, even learning-rate-matched STE. It also gave about 1–1.6 points over STE in 2–3-bit QAT of a small MLP.
- If you already run QAT, trying RFS means replacing one `autograd.Function`.

## References

- Tianyi Chen et al. (Meta), "Quantization Everywhere with Rotated Fourier Surrogate," arXiv:2612.00568 (v1 Nov 30, 2026; v2 Dec 5, 2026): https://arxiv.org/abs/2612.00568
- Yoshua Bengio, Nicholas Léonard, Aaron Courville, "Estimating or Propagating Gradients Through Stochastic Neurons for Conditional Computation" (STE), arXiv:1308.3432: https://arxiv.org/abs/1308.3432
- Hacker News discussion of the paper (Dec 2, 2026): https://news.ycombinator.com/item?id=50736518
- PyTorch, custom autograd functions: https://pytorch.org/docs/stable/notes/extending.html
