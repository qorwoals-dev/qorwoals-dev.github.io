---
title: "Angle-Scheduled Muon: why Muon's steps shrink as the weights grow, and how to schedule them explicitly"
tags: [ml, optimizers, muon, pytorch]
---

Muon has become a common choice for training the matrix weights of transformers, and PyTorch ships it as `torch.optim.Muon`. Its selling point is that every update is orthogonalized, so the learning rate alone fixes how long each step is. A paper posted to arXiv on December 21, 2026, "Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule" (arXiv:2612.34357, Huang et al.; the arXiv comment says it was accepted at ICLR 2027), points out a catch. What changes a network is not how long a step is but how long it is *relative to the weights*. Under Muon the weights keep growing while the steps stay the same length, so the effective step shrinks on its own, even when the learning rate is constant.

The fix the paper proposes, Angle-Scheduled Muon (ASM), is a few lines of code. This post explains the mechanism, implements ASM on top of the same Newton–Schulz step that PyTorch uses, and reproduces the "implicit step decay" on a small character-level transformer on CPU. The paper's headline results are at 127M–300M parameters on GPUs, and I did not reproduce them. They are quoted and attributed below.

## Background: Muon and the angular step

For a weight matrix `W`, Muon keeps a momentum buffer of gradients, orthogonalizes it with a few Newton–Schulz iterations, and steps along the result:

```text
Y_t  = NS(momentum_t)          # singular values pushed toward 1
ΔW_t = -c · η_t · Y_t          # c depends only on the matrix shape
```

Because orthogonalization drives the singular values of `Y` toward 1, `‖Y‖_F` is almost the same at every step for a given shape. So `‖ΔW‖_F` is set by the learning rate `η_t` and the shape. That's the point of Muon: no second-moment estimate decides the step length, the learning rate does.

Now take a linear layer whose output goes into a normalization layer, as in every pre-norm transformer. Scaling `W` by a positive constant doesn't change the normalized output, so a step of fixed length matters less when `W` is large. Earlier work on scale-invariant weights (van Laarhoven 2017; Kosson et al. 2024, "Rotational equilibrium") argues that the quantity that matters is the **angular step**:

```text
r_t = ‖ΔW_t‖_F / ‖W_t‖_F
```

For a small update that is roughly orthogonal to `W`, `r_t` is approximately the angle by which `W` rotates. Under Muon, `r_t` is proportional to `η_t / ‖W_t‖_F`. If the weights grow, the angular step falls.

## How it works

### Implicit step decay

The paper splits the change in Muon's angular step between two steps into three log terms (its Eq. 4): the learning-rate ratio, the ratio of direction norms `‖Y_t+1‖/‖Y_t‖`, and minus the ratio of weight norms. The shape factor `c` cancels. The second term is close to zero because orthogonalization holds `‖Y‖` nearly fixed. The first term is zero during the constant phase of a warmup-stable-decay schedule. That leaves weight growth, which only pushes the angular step down. The authors call this **implicit step decay**: a decay the practitioner never chose, which compounds with the real learning-rate decay once that starts.

They measure it on a 127M GPT-style model trained on FineWeb with learning rate 0.02 and weight decay 0.01. Between steps 500 and 12,800, all inside the constant-learning-rate phase, the global weight norm grows by a factor of 2.501 while the update norm stays flat, and the angular step falls by 59.2% (0.00892 → 0.00364). The decay is not uniform: across the 144 controlled matrices, the decline ranges from 47.0% (an MLP input matrix) to 70.9% (an attention value matrix), with a median of 58.9%.

Two obvious fixes don't fully work, the paper argues. A learning-rate schedule is one scalar for all matrices, so it can't correct matrices that grow at different rates. Weight decay does slow the growth (raising it from 0.01 to 0.1 keeps the angular step from falling), but the level it settles at comes from a balance between decay and updates, not from a choice. In their run it also made the final loss worse: 3.2068 → 3.2192.

### ASM: set the step length from the weight norm

ASM keeps Muon's momentum and orthogonalized direction `Y` and changes only the step length (Eq. 6):

```text
ΔW_t = -θ_t · ‖W_t‖_F · Y_t / ‖Y_t‖_F      =>   ‖ΔW_t‖_F / ‖W_t‖_F = θ_t   (exactly)
```

The weight norm cancels out of the angular step, so every matrix follows the same target `θ_t` regardless of its scale. The norm of `Y` is measured, not assumed, so the identity holds even though five Newton–Schulz steps don't orthogonalize exactly. The extra work is two Frobenius norms and one scalar per matrix. There are no extra orthogonalizations, no extra gradient evaluations and no new optimizer state. If `W` or `Y` is zero, no update is applied.

The target itself is scheduled (Eq. 8):

```text
θ_t = θ_peak · q(t)/q(t_p) · (t/t_p)^a      for t <  t_p
θ_t = θ_peak · q(t)/q(t_p) · (t/t_p)^(-b)   for t >= t_p
```

`q(t)` is the learning-rate shape of the existing recipe (warmup-stable-decay or cosine), so warmup and the final anneal are kept. `t_p` is a transition step, and `a` and `b` control a rise before it and a power-law decay after it. In other words, ASM doesn't remove decay. It replaces a decay that comes from weight growth, and differs per matrix, with one the user chooses. For the 127M and 300M models the paper uses `θ_peak = 0.016`, `t_p = 2,000` (of 16,000 steps), `a = 0.46`, and `b = 1.0` or `1.2`. Across all five workloads `a` stays at 0.46. Embeddings, the output layer and normalization weights stay on AdamW, as with Muon. The language-model runs keep decoupled weight decay (λ = 0.01). The 170M and vision runs instead rescale each matrix back to its pre-update norm.

### What the paper reports

All numbers in this section are from the paper (three-seed means where stated); I have not reproduced them.

- **Final loss.** Validation loss on FineWeb goes from 3.2017 (Muon) to 3.1728 (ASM) at 127M and from 3.0086 to 2.8725 at 300M. On CIFAR-100, ResNet-50 top-1 goes from 77.72% to 81.26% and ViT-S from 71.30% to 73.03% (Table 1). Baselines include AdamW, NorMuon, AdaMuon, COSMOS, DynMuon and AngularMuown.
- **It isn't just bigger steps.** In a 2×2 control at 127M (Table 3), per-matrix control and the ASM schedule shape each lower the loss, and the two gains roughly add up. Making Muon's updates 1.5× larger barely helps (3.1954 vs. 3.1976). In Appendix D.5, replaying Muon's own measured per-matrix angular steps through the ASM mechanism reproduces Muon (3.1977). So explicit control alone isn't what helps; the chosen schedule is.
- **Less sensitive to the learning rate.** Since `θ_t` sets the step length, the nominal learning rate only affects weight decay. Across learning rates 0.005, 0.01 and 0.02, ASM's final loss varies by 0.0036, compared with 0.0200 for Muon (Table 9).
- **Cost.** Median step time goes up 2.46% at 127M and 0.88% at 300M, with the same peak memory (Table 5). On the 170M recipe, ASM reaches Muon's final validation loss in 27.8% less wall-clock time. That target was picked from Muon's curve after training, and for the full budget ASM took slightly longer (764.5 vs. 747.8 minutes).

Note that the main tables and the appendix ablations use different runs. Muon at 127M is 3.2017 in Table 1 and 3.1976 in Table 3, so compare numbers only within the same table.

## Code: ASM in PyTorch 2.16, and a CPU reproduction

Setup: Python 3.13.18, `torch==2.16.0+cpu` (released on PyPI on December 17, 2026), NumPy installed, 2 vCPUs shared with other jobs. The paper's code is not released yet ("upon acceptance"), so the optimizer below is my own implementation of Eq. 6 and Eq. 8. Momentum (an EMA with Nesterov) and the bf16 quintic Newton–Schulz iteration copy what `torch.optim.Muon` does in 2.16. With `theta_fn=None` the class falls back to plain Muon with the default `"original"` shape adjustment `sqrt(max(1, m/n))`.

```python
# asm.py - Angle-Scheduled Muon (arXiv:2612.34357, Eq. 6 and Eq. 8)
# Tested with torch 2.16.0 (CPU). Momentum and Newton-Schulz follow torch.optim.Muon.
import torch


def newton_schulz(g, steps=5, eps=1e-7):
    a, b, c = 3.4445, -4.7750, 2.0315        # same coefficients as torch.optim.Muon
    x = g.to(torch.bfloat16)
    if g.size(0) > g.size(1):
        x = x.T
    x = x / x.norm().clamp(min=eps)
    for _ in range(steps):
        gram = x @ x.T
        x = a * x + (b * gram + c * gram @ gram) @ x
    if g.size(0) > g.size(1):
        x = x.T
    return x.to(g.dtype)


def asm_target(t, theta_peak, t_p, a, b, q):
    """Eq. 8: theta_t = theta_peak * q(t)/q(t_p) * (t/t_p)^a  or  (t/t_p)^-b."""
    shape = (t / t_p) ** a if t < t_p else (t / t_p) ** (-b)
    return theta_peak * q(t) / q(t_p) * shape


class AngleScheduledMuon(torch.optim.Optimizer):
    def __init__(self, params, theta_fn=None, lr=0.02, weight_decay=0.01,
                 momentum=0.95, nesterov=True):
        defaults = dict(lr=lr, weight_decay=weight_decay,
                        momentum=momentum, nesterov=nesterov)
        super().__init__(params, defaults)
        self.theta_fn = theta_fn       # step -> target angular step; None = plain Muon
        self.t = 0

    @torch.no_grad()
    def step(self):
        self.t += 1
        theta = self.theta_fn(self.t) if self.theta_fn else None
        for group in self.param_groups:
            for p in group["params"]:
                if p.grad is None:
                    continue
                buf = self.state[p].setdefault("momentum_buffer", torch.zeros_like(p))
                buf.lerp_(p.grad, 1 - group["momentum"])
                h = p.grad.lerp(buf, group["momentum"]) if group["nesterov"] else buf
                y = newton_schulz(h)
                w_norm, y_norm = p.norm(), y.norm()
                # decoupled weight decay, as in the paper's 127M/300M recipe (Eq. 9)
                p.mul_(1 - group["lr"] * group["weight_decay"])
                if theta is None:
                    # Muon, Eq. 2: length fixed by lr and shape ("original" adjustment)
                    m, n = p.shape
                    p.add_(y, alpha=-group["lr"] * max(1.0, m / n) ** 0.5)
                elif w_norm > 0 and y_norm > 0:
                    # ASM, Eq. 6: length = theta * ||W_t||, measured before the step
                    p.add_(y, alpha=-(theta * w_norm / y_norm).item())
```

I wrote my own Newton–Schulz because, in my measurement on this CPU, the private `torch.optim._muon._zeropower_via_newtonschulz` took about 45 ms per 128×128 matrix, against about 2 ms for the version above. To make sure the Muon path matches the built-in optimizer, I ran both for three steps on the same weights and gradients:

```python
# check_vs_torch.py - AngleScheduledMuon(theta_fn=None) vs torch.optim.Muon
import torch
from asm import AngleScheduledMuon

torch.manual_seed(0)
w0 = [torch.randn(128, 128) * 0.05, torch.randn(512, 128) * 0.05]
grads = [[torch.randn_like(w) for w in w0] for _ in range(3)]

def run(make_opt):
    ps = [w.clone().requires_grad_() for w in w0]
    opt = make_opt(ps)
    for g in grads:                     # three steps, so momentum is exercised
        for p, gi in zip(ps, g):
            p.grad = gi.clone()
        opt.step()
    return [p.detach() for p in ps]

ref = run(lambda ps: torch.optim.Muon(ps, lr=0.02, weight_decay=0.01))
ours = run(lambda ps: AngleScheduledMuon(ps, None, lr=0.02, weight_decay=0.01))
for r, o, w in zip(ref, ours, w0):
    d_ref, d_our = r - w, o - w
    cos = (d_ref * d_our).sum() / (d_ref.norm() * d_our.norm())
    print(tuple(w.shape), f"cos={cos:.5f}",
          f"|dW| torch={d_ref.norm():.5f} ours={d_our.norm():.5f}")
```

```text
(128, 128) cos=0.99977 |dW| torch=0.43757 ours=0.43839
(512, 128) cos=0.99977 |dW| torch=0.90267 ours=0.90641
```

The small gap comes from bf16 rounding in a different order of operations. The direction is the same to within 0.03%.

The experiment is a 4-block pre-norm transformer (width 128, 4 heads, separate q/k/v/o and two MLP matrices per block, so 24 Muon-controlled matrices) trained on characters of *Pride and Prejudice* from Project Gutenberg. It uses 2,000 steps with a warmup-stable-decay shape: 40 warmup steps, constant until step 1,600, then linear decay to zero. Muon gets the paper's 127M settings (lr 0.02, weight decay 0.01). ASM gets the paper's 127M schedule unchanged (`θ_peak = 0.016`, `a = 0.46`, `b = 1.0`), with `t_p = T/8` as in the paper's training-length experiment. Non-matrix parameters use AdamW at 1e-3. Every 50 steps the script logs `‖W‖`, `‖ΔW‖` and the angular step of each matrix, with weight decay excluded from `ΔW` as in the paper.

```python
# train.py - tiny char-level GPT, Muon vs ASM, logging angular steps
# usage: python train.py muon|asm SEED [theta_peak]
import math, sys, time, torch
import torch.nn as nn
import torch.nn.functional as F
from asm import AngleScheduledMuon, asm_target

opt_name, seed = sys.argv[1], int(sys.argv[2])
theta_peak = float(sys.argv[3]) if len(sys.argv) > 3 else 0.016
torch.manual_seed(seed)
torch.set_num_threads(2)
T, WARM, DECAY_AT, LR, WD = 2000, 40, 1600, 0.02, 0.01
D, L, H, CTX, B = 128, 4, 4, 64, 32

text = open("pg1342.txt", encoding="utf-8").read()
chars = sorted(set(text))
data = torch.tensor([chars.index(c) for c in text])
n = int(0.9 * len(data))
train_data, val_data = data[:n], data[n:]

def batch(src, gen):
    ix = torch.randint(len(src) - CTX - 1, (B,), generator=gen)
    x = torch.stack([src[i:i + CTX] for i in ix])
    y = torch.stack([src[i + 1:i + CTX + 1] for i in ix])
    return x, y

class Block(nn.Module):
    def __init__(self):
        super().__init__()
        self.n1, self.n2 = nn.RMSNorm(D), nn.RMSNorm(D)
        self.q, self.k, self.v, self.o = (nn.Linear(D, D, bias=False) for _ in range(4))
        self.fc1 = nn.Linear(D, 4 * D, bias=False)
        self.fc2 = nn.Linear(4 * D, D, bias=False)

    def forward(self, x):
        b, t, _ = x.shape
        h = self.n1(x)
        q, k, v = (m(h).view(b, t, H, D // H).transpose(1, 2) for m in (self.q, self.k, self.v))
        a = F.scaled_dot_product_attention(q, k, v, is_causal=True)
        x = x + self.o(a.transpose(1, 2).reshape(b, t, D))
        return x + self.fc2(F.gelu(self.fc1(self.n2(x))))

class GPT(nn.Module):
    def __init__(self, vocab):
        super().__init__()
        self.tok = nn.Embedding(vocab, D)
        self.pos = nn.Embedding(CTX, D)
        self.blocks = nn.Sequential(*[Block() for _ in range(L)])
        self.norm = nn.RMSNorm(D)
        self.head = nn.Linear(D, vocab, bias=False)

    def forward(self, x):
        h = self.tok(x) + self.pos(torch.arange(x.size(1)))
        return self.head(self.norm(self.blocks(h)))

model = GPT(len(chars))
hidden = [(name, p) for name, p in model.named_parameters()
          if p.ndim == 2 and name.startswith("blocks")]
other = [p for name, p in model.named_parameters()
         if not (p.ndim == 2 and name.startswith("blocks"))]

def q(t):  # warmup-stable-decay shape, also used as ASM's q(t)
    if t <= WARM:
        return t / WARM
    if t <= DECAY_AT:
        return 1.0
    return max(0.0, (T - t) / (T - DECAY_AT))

mats = [p for _, p in hidden]
theta_fn = None                      # None = plain Muon
if opt_name == "asm":
    theta_fn = lambda t: asm_target(t, theta_peak, t_p=T // 8, a=0.46, b=1.0, q=q)
opt = AngleScheduledMuon(mats, theta_fn, lr=LR, weight_decay=WD)
aux = torch.optim.AdamW(other, lr=1e-3, weight_decay=0.0)
scheds = [torch.optim.lr_scheduler.LambdaLR(o, lambda s: q(s + 1)) for o in (opt, aux)]

gen = torch.Generator().manual_seed(seed)
log, t0 = [], time.time()
for t in range(1, T + 1):
    x, y = batch(train_data, gen)
    loss = F.cross_entropy(model(x).flatten(0, 1), y.flatten())
    opt.zero_grad(); aux.zero_grad(); loss.backward()
    lr_now = opt.param_groups[0]["lr"]
    before = [p.detach().clone() for p in mats] if t % 50 == 0 or t == 1 else None
    opt.step(); aux.step()
    for s in scheds:
        s.step()
    if before is not None:
        # update without decoupled weight decay, as in the paper's Eq. 3
        dW = [p.detach() - (1 - lr_now * WD) * w for p, w in zip(mats, before)]
        r = [d.norm().item() / w.norm().item() for d, w in zip(dW, before)]
        wn = math.sqrt(sum(w.norm().item() ** 2 for w in before))
        dn = math.sqrt(sum(d.norm().item() ** 2 for d in dW))
        log.append((t, loss.item(), wn, dn, dn / wn, r))

with torch.no_grad():
    vgen = torch.Generator().manual_seed(1234)
    model.eval()
    val = sum(F.cross_entropy(model(x).flatten(0, 1), y.flatten()).item()
              for x, y in (batch(val_data, vgen) for _ in range(50))) / 50

torch.save(dict(log=log, names=[nm for nm, _ in hidden], val=val), f"run_{opt_name}_{seed}_{theta_peak}.pt")
print(f"{opt_name} seed={seed} theta_peak={theta_peak} val_loss={val:.4f} time={time.time() - t0:.0f}s")
```

Each run took about 5–8 minutes. I ran Muon and ASM with seeds 0, 1 and 2, plus ASM with half the peak (`θ_peak = 0.008`) for seeds 0 and 1. A short script summarizes the logs:

```python
# analyze.py - summarize the logged angular steps
import statistics, sys, torch
from asm import asm_target

def q(t, T=2000, WARM=40, DECAY_AT=1600):
    return t / WARM if t <= WARM else 1.0 if t <= DECAY_AT else max(0.0, (T - t) / (T - DECAY_AT))

def load(name):
    return torch.load(name, weights_only=False)

muon = load("run_muon_0_0.016.pt")
rows = {t: (wn, dn, r, per) for t, _, wn, dn, r, per in muon["log"]}
t0, t1 = 100, 1600                       # inside the constant-LR phase
print(f"Muon, global: |W| x{rows[t1][0] / rows[t0][0]:.2f}, "
      f"|dW| x{rows[t1][1] / rows[t0][1]:.2f}, "
      f"angular step {rows[t0][2]:.4f} -> {rows[t1][2]:.4f} "
      f"({100 * (rows[t1][2] / rows[t0][2] - 1):+.1f}%)")
for t in (100, 250, 500, 1000, 1600, 1800, 1950):
    print(f"  step {t:4d}  lr x{q(t):.2f}  |W|={rows[t][0]:6.2f}  r={rows[t][2]:.4f}")
drops = sorted((100 * (1 - b / a), n) for a, b, n in
               zip(rows[t0][3], rows[t1][3], muon["names"]))
print(f"per-matrix decline {t0}->{t1}: min {drops[0][0]:.1f}% ({drops[0][1]}), "
      f"median {statistics.median(d for d, _ in drops):.1f}%, "
      f"max {drops[-1][0]:.1f}% ({drops[-1][1]})")

asm = load("run_asm_0_0.016.pt")
err = max(abs(r - asm_target(t, 0.016, 250, 0.46, 1.0, q)) / asm_target(t, 0.016, 250, 0.46, 1.0, q)
          for t, _, _, _, _, per in asm["log"] for r in per if t < 2000)
print(f"ASM: max relative gap between measured and target angular step: {err:.2e}")
for t in (100, 250, 500, 1000, 1600, 1800):
    a_row = [x for x in asm["log"] if x[0] == t][0]
    print(f"  step {t:4d}  target={asm_target(t, 0.016, 250, 0.46, 1.0, q):.4f}  "
          f"measured={a_row[4]:.4f}  |W|={a_row[2]:6.2f}")

print("final validation loss (50 batches):")
for name in sys.argv[1:]:
    print(f"  {name:24s} {load(name)['val']:.4f}")
```

```text
Muon, global: |W| x2.80, |dW| x1.03, angular step 0.0158 -> 0.0058 (-63.4%)
  step  100  lr x1.00  |W|= 75.95  r=0.0158
  step  250  lr x1.00  |W|=104.80  r=0.0117
  step  500  lr x1.00  |W|=136.44  r=0.0090
  step 1000  lr x1.00  |W|=178.75  r=0.0069
  step 1600  lr x1.00  |W|=212.86  r=0.0058
  step 1800  lr x0.50  |W|=217.58  r=0.0028
  step 1950  lr x0.12  |W|=217.52  r=0.0007
per-matrix decline 100->1600: min 51.7% (blocks.3.k.weight), median 62.2%, max 68.1% (blocks.2.fc2.weight)
ASM: max relative gap between measured and target angular step: 1.92e-05
  step  100  target=0.0105  measured=0.0105  |W|= 43.75
  step  250  target=0.0160  measured=0.0160  |W|= 64.99
  step  500  target=0.0080  measured=0.0080  |W|= 95.23
  step 1000  target=0.0040  measured=0.0040  |W|=108.28
  step 1600  target=0.0025  measured=0.0025  |W|=105.82
  step 1800  target=0.0011  measured=0.0011  |W|=104.11
final validation loss (50 batches):
  run_muon_0_0.016.pt      1.4377
  run_muon_1_0.016.pt      1.4521
  run_muon_2_0.016.pt      1.4224
  run_asm_0_0.016.pt       1.4314
  run_asm_1_0.016.pt       1.4432
  run_asm_2_0.016.pt       1.4272
  run_asm_0_0.008.pt       1.4975
  run_asm_1_0.008.pt       1.5053
```

How to read this:

- **The mechanism reproduces at toy scale.** Between steps 100 and 1,600 the learning rate is constant, yet Muon's angular step falls by 63.4%. The weight norm grows 2.80× while the update norm changes by only 3%. The paper reports −59.2% with 2.501× growth at 127M. Seeds 1 and 2 give the same picture (−63.2% and −63.3%, with 2.78× and 2.80× growth). The decline differs per matrix, from 51.7% to 68.1%, which is the uneven decay that a single learning-rate multiplier can't fix.
- **ASM hits its target exactly.** For every matrix at every logged step, the measured angular step is within 2×10⁻⁵ (relative) of `θ_t`, which is Eq. 7 checked numerically. One side effect I didn't expect: under ASM the global weight norm levels off near 105, about half of Muon's 213. My reading is that after `t_p` the target keeps falling, so the updates stop outpacing weight decay; I didn't test this further.
- **The loss difference is within noise.** The mean final validation loss over three seeds is 1.4339 for ASM and 1.4374 for Muon. ASM is lower for seeds 0 and 1 and higher for seed 2, and the seed-to-seed spread (about 0.03) is much larger than the gap. Halving `θ_peak` to 0.008 is clearly worse (1.4975 and 1.5053), so the amplitude matters even though the schedule shape was copied from the paper. A model with 24 small matrices trained for six passes over one novel is far from the paper's setting, so this neither confirms nor refutes the paper's loss improvements.

## Trade-offs and limitations

- **New hyperparameters.** ASM adds `θ_peak`, `t_p`, `a` and `b`. The paper reports that the language-model values barely changed between 127M and 300M and that `a = 0.46` worked on every workload, and it suggests tuning mainly `b`. In exchange, the nominal learning rate matters much less. My `θ_peak = 0.008` run shows that the amplitude can't be set at random.
- **Weight decay still matters.** With ASM, weight decay 0, 0.01 and 0.1 gave losses of 3.1806, 3.1798 and 3.5613 in the paper's sensitivity runs. Explicit angular control separates the step from weight growth, but you still need sensible regularization.
- **Evidence scope.** The authors list the limits themselves: language models up to 300M parameters, CIFAR-100 for vision, and tuning budgets that differ between methods. The code isn't released yet, so implementations like the one above are reconstructions from the equations.
- **Implementation details at scale (my reasoning, not tested).** ASM needs the Frobenius norm of the *whole* matrix. With FSDP or tensor-parallel sharding, that norm is a sum over shards, so it needs a reduction across ranks; plain Muon already needs the full matrix for Newton–Schulz, so the extra cost should be small. The `.item()` call in my sketch forces a host sync per matrix on a GPU. A production version would keep the scale as a tensor.
- **How the target compares with Muon's own step.** With the paper's schedule, ASM's angular step starts above Muon's and ends below it. In my run the target at step 1,600 is 0.0025 against Muon's 0.0058. So ASM doesn't just give bigger steps. It moves step size from late in training to the middle, and the paper's Appendix D.5 controls suggest that this reshaping is where the gain comes from.

## Takeaways

- Under Muon, update norms stay fixed while weight norms grow, so the angular step `‖ΔW‖/‖W‖` falls even at a constant learning rate. The paper measured −59.2% at 127M; my 0.8M-parameter CPU run shows −63.4%, unevenly across matrices.
- ASM (arXiv:2612.34357) sets each update's length to `θ_t · ‖W_t‖`, so every matrix follows one chosen angular schedule. It costs two norms and a scalar per matrix and adds no state.
- The paper reports lower loss than Muon and several Muon variants at 127M and 300M and on CIFAR-100, with about 1–2.5% step-time overhead. In my toy run, the mechanism and the exact-target property reproduced, but the loss gain was within seed noise.
- If you train with Muon, log `‖W‖` and `‖ΔW‖` per matrix. It's cheap, and it shows the schedule your weights actually follow.

## References

- Huang et al., "Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule", arXiv:2612.34357 (submitted December 21, 2026): https://arxiv.org/abs/2612.34357 (PDF: https://arxiv.org/pdf/2612.34357)
- PyTorch `torch.optim.Muon` documentation (2.16): https://docs.pytorch.org/docs/2.16/generated/torch.optim.Muon.html
- PyTorch 2.16.0 on PyPI (uploaded December 17, 2026): https://pypi.org/project/torch/2.16.0/
- Keller Jordan, "Muon: An optimizer for hidden layers in neural networks" (source of the Newton–Schulz coefficients): https://kellerjordan.github.io/posts/muon/
- Liu et al., "Muon is Scalable for LLM Training", arXiv:2502.16982: https://arxiv.org/abs/2502.16982
- Kosson, Messmer and Jaggi, "Rotational Equilibrium: How Weight Decay Balances Learning Across Neural Networks", arXiv:2305.17212: https://arxiv.org/abs/2305.17212
- Project Gutenberg, *Pride and Prejudice* (training text): https://www.gutenberg.org/ebooks/1342
