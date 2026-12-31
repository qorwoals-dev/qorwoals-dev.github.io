---
title: "The Switch load-balancing loss can reach 0.06 with half the experts dead"
tags: [ml, mixture-of-experts, load-balancing, routing]
---

## Why this matters

Almost every mixture-of-experts (MoE) training run logs an auxiliary load-balancing loss. The most common one comes from [Switch Transformers](https://arxiv.org/abs/2101.03961), and the usual reading is: it equals 1 under perfect balance, that is its minimum, so a value near 1 means the experts share the work.

The Switch paper says so directly: the loss "encourages uniform routing since it is minimized under a uniform distribution." A paper posted on 30 December 2026, ["When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of Switch Routing"](https://arxiv.org/abs/2612.49105) (Liu, Chen, Wu, Chen and Yan, National University of Singapore; marked as an ICLR 2027 paper), proves that this is false. The loss can go far below 1. Its true lower limit is reached when about half of the experts receive no tokens at all. With 64 experts the limit is about 0.06. The authors also report values below 1 next to unused experts in released checkpoints from Switch Transformer, Qwen and others.

Below I go through the argument, reproduce the constructions on CPU, and measure one released model myself. The theorems are the paper's (it says they are machine-checked in Lean 4). The checks and the switch-base-8 measurement are mine.

## Background: what the Switch loss measures

Take one top-1 MoE layer with N experts and a batch of T tokens. The router gives each token a softmax gate p_t over the experts and sends the token to its argmax. Two N-vectors summarise the batch:

- **hard load** f_i: the fraction of tokens actually sent to expert i;
- **soft mass** P_i: the average gate probability of expert i over all tokens.

The Switch auxiliary loss is

L_sw = N · Σ_i f_i · P_i

Only P is differentiable, so the loss trains the router through the soft probabilities (Switch Transformers uses coefficient α = 10^-2). Uniform routing gives L_sw = 1, and sending every token to one expert with full confidence gives N. Hence the folklore: the loss lies between 1 and N, and lower means more balanced. That reasoning quietly assumes f ≈ P. The paper shows the loss can be lowered by pulling them apart.

## How it works

### A three-expert counterexample

The paper's first example uses N = 3 and two kinds of tokens. One kind has gate close to (1/2, 1/2, 0), with expert 2 just ahead. The other has gate close to (1/2, 0, 1/2), with expert 3 just ahead. Then

- f = (0, 1/2, 1/2), because expert 1 never wins;
- P → (1/2, 1/4, 1/4), because expert 1 gets half the probability of every token;
- L_sw → 3 · (0 · 1/2 + 1/2 · 1/4 + 1/2 · 1/4) = 3/4.

Expert 1 has the largest soft mass and receives no tokens. Its mass is multiplied by f_1 = 0, so moving probability onto it lowers the loss.

### The identity behind it

Write u = (1/N, …, 1/N). The paper gives a one-line rewrite:

L_sw − 1 = N · ⟨f − u, P − u⟩

The loss is below 1 exactly when hard load and soft mass are *anti-aligned*: experts with more probability get fewer tokens. The identity also shows a second blind spot: if P is uniform, the loss is exactly 1 whatever f is. The paper cites the Sigma-MoE-Tiny report, whose first layer approached 1 this way while its least-loaded expert got almost no tokens.

### The sharp floor

The paper solves the minimisation in two stages.

1. **Fixed hard load (Theorem 3.1).** A token routed to i must have p_i ≥ p_j for all j. The smallest ⟨f, p⟩ over that set is at a vertex, so the best gate spreads probability evenly over i and the least-loaded experts.
2. **Over all hard loads (Theorem 4.1).** For N ≥ 3,

inf L_sw = N / M_N, where M_N = ⌊(N + 1)² / 4⌋ = max over k of k(N − k + 1)

The bound is approached by step loads: k ≈ N/2 active experts share the tokens equally, the other N − k get none, and each token's gate approaches uniform over its own expert plus all dead experts. In the limit each dead expert has k times the soft mass of an active one. A stability result (Proposition 4.3) adds that any router whose loss is close to the floor must have a hard load close to this half-dead shape.

| Experts N | Floor N / M_N |
|---|---|
| 8 | 8/20 = 0.400 |
| 16 | 16/72 = 0.222 |
| 64 | 64/1056 = 0.061 |
| 128 | 128/4160 = 0.031 |
| 256 | 256/16512 = 0.016 |

The floor is an infimum. Real softmax gates only approach it, because the winning expert must stay strictly ahead.

### What the gradient does inside a routing cell

While no token changes its expert, f is constant and the gradient with respect to the logits is (Eq. 15 in the paper)

∂L_sw / ∂z_t,i = (N / T) · p_t,i · (f_i − ⟨f, p_t⟩)

For an expert with f_i = 0 this is negative on every token, so gradient descent raises that expert's logit everywhere and the loss falls before any assignment changes. (I checked the formula against autograd on random logits: largest difference 5e-19, and negative on all 500 tokens for the unused expert.) Often the dead expert then starts winning tokens and is revived, which is the balancing people expect. But the loss can also fall with no change in who wins.

### Top-k: lower loss, identical outputs

Many current MoEs route to the top k experts and renormalise the selected weights, as in [Mixtral](https://arxiv.org/abs/2401.04088). The paper uses L_k = N · Σ f_i^(k) P_i, where f^(k) counts top-k slots, so uniform routing still gives 1. Its Section 5 shows a move that lowers L_k without changing anything the model computes. For each token, subtract the same amount from every active expert's logit, keeping it above every unused expert's logit. The selected set and the renormalised weights stay the same, but the full softmax moves mass onto the unused experts, so L_k falls. In the paper's Appendix I, this cut L_2 by 20–26% in a frozen Pythia-410M with experts built from its last MLP, with zero change in NLL.

## Code

Versions: Python 3.13, `torch==2.16.0+cpu`, `transformers==5.27.1`. The first script builds the paper's half-dead routers from explicit logits.

```python
# switch_floor.py -- the Switch loss can go far below 1 with half the experts dead
import torch

def switch_stats(logits):
    """logits: [T, N] router logits of one top-1 MoE layer over T tokens."""
    T, N = logits.shape
    p = logits.double().softmax(dim=-1)              # soft gate p_t
    f = torch.bincount(p.argmax(-1), minlength=N).double() / T   # hard load
    P = p.mean(dim=0)                                # mean soft mass
    return N * (f * P).sum().item(), f, P

def half_dead_logits(N, k, tokens_per_expert, delta, B=30.0):
    """Sec. 4.1 construction: tokens of active expert i get logit delta at i,
    0 at each of the N-k dead experts and -B at the other active experts."""
    rows = []
    for i in range(k):
        z = torch.full((N,), -B, dtype=torch.float64)
        z[k:] = 0.0
        z[i] = delta
        rows += [z] * tokens_per_expert
    return torch.stack(rows)

if __name__ == "__main__":
    for N in (8, 64):
        M = (N + 1) ** 2 // 4                        # M_N = max_k k(N-k+1)
        k = (N + 1) // 2
        print(f"N={N}: {k} active, {N - k} dead, floor N/M_N = {N}/{M} = {N / M:.4f}")
        for delta in (1.0, 0.1, 0.01):
            L, f, P = switch_stats(half_dead_logits(N, k, 10, delta))
            print(f"  delta={delta:<5} L_sw={L:.4f}  dead={(f == 0).sum().item()}  "
                  f"N*P active={N * P[0].item():.3f}  N*P dead={N * P[-1].item():.3f}")
        z = 10.0 * torch.eye(N, dtype=torch.float64).repeat_interleave(10, dim=0)
        print(f"  perfectly balanced hard load: L_sw={switch_stats(z)[0]:.4f}")
```

```text
N=8: 4 active, 4 dead, floor N/M_N = 8/20 = 0.4000
  delta=1.0   L_sw=0.8092  dead=4  N*P active=0.809  N*P dead=1.191
  delta=0.1   L_sw=0.4330  dead=4  N*P active=0.433  N*P dead=1.567
  delta=0.01  L_sw=0.4032  dead=4  N*P active=0.403  N*P dead=1.597
  perfectly balanced hard load: L_sw=1.0000
N=64: 32 active, 32 dead, floor N/M_N = 64/1056 = 0.0606
  delta=1.0   L_sw=0.1566  dead=32  N*P active=0.157  N*P dead=1.843
  delta=0.1   L_sw=0.0668  dead=32  N*P active=0.067  N*P dead=1.933
  delta=0.01  L_sw=0.0612  dead=32  N*P active=0.061  N*P dead=1.939
  perfectly balanced hard load: L_sw=1.0000
```

As δ → 0 the loss approaches N/M_N, and each dead expert's soft mass approaches k times an active one's (1.597 vs 0.403 for N = 8). A perfectly balanced hard load scores exactly 1, worse than this router by 2.5× at N = 8 and over 16× at N = 64.

The second script applies the top-2 intervention to random logits where two experts never win.

```python
# topk_invariant.py -- lower the top-2 Switch loss without changing any routed output
import torch

def topk_route(z, k=2):
    p = z.softmax(-1)                                    # full softmax over N experts
    w, idx = p.topk(k, dim=-1)
    return p, idx, w / w.sum(-1, keepdim=True)           # renormalized weights

def lk_loss(p, idx, N, k=2):
    f = torch.bincount(idx.reshape(-1), minlength=N).double() / idx.numel()
    return N * (f * p.double().mean(0)).sum().item(), f

torch.manual_seed(0)
T, N = 2048, 8
z = torch.randn(T, N, dtype=torch.float64)
z[:, 6:] -= 6.0                                          # experts 6 and 7 almost never win
p0, idx0, w0 = topk_route(z)
L0, f0 = lk_loss(p0, idx0, N)
used = f0 > 0
print("unused experts:", (~used).nonzero().flatten().tolist())

# Paper's App. I intervention: push every active logit down by s * margin,
# where margin = (lowest selected logit) - (highest unused logit) > 0.
margin = z.gather(1, idx0).min(1).values - z[:, ~used].max(1).values
for s in (0.0, 0.5, 0.9, 0.99):
    zs = z - s * margin[:, None] * used[None, :]
    p, idx, w = topk_route(zs)
    L, f = lk_loss(p, idx, N)
    print(f"s={s:<4}  L2={L:.4f}  same experts={torch.equal(idx, idx0)}  "
          f"max|w-w0|={(w - w0).abs().max().item():.1e}  "
          f"soft mass on unused={p[:, ~used].sum(1).mean().item():.3f}")
```

```text
unused experts: [6, 7]
s=0.0   L2=1.3329  same experts=True  max|w-w0|=0.0e+00  soft mass on unused=0.001
s=0.5   L2=1.3132  same experts=True  max|w-w0|=2.2e-16  soft mass on unused=0.016
s=0.9   L2=1.1396  same experts=True  max|w-w0|=3.3e-16  soft mass on unused=0.146
s=0.99  L2=1.0307  same experts=True  max|w-w0|=3.3e-16  soft mass on unused=0.228
```

At s = 0.99 the loss falls from 1.333 to 1.031 (−23%), with identical experts and weights equal up to 3e-16 rounding noise. Only the 0.228 average probability on idle experts moved.

Does this mean the loss *drives* routers to kill experts? Not by itself. Here is plain gradient descent on the Switch loss alone, with an independent logit vector per token:

```python
# descent.py -- gradient descent on the Switch loss alone, free per-token logits
import torch

def run(z0, steps=3000, lr=50.0):
    z = z0.clone().requires_grad_()
    T, N = z.shape
    opt = torch.optim.SGD([z], lr=lr)
    for step in range(steps + 1):
        p = z.softmax(-1)
        f = torch.bincount(p.argmax(-1), minlength=N).double() / T  # no gradient
        P = p.mean(0)
        if step in (0, 100, 1000, steps):
            Pd = P.detach()
            r = f"{torch.corrcoef(torch.stack([f, Pd]))[0, 1].item():+.3f}" if f.std() > 0 else "n/a"
            print(f"  step {step:4d}  L_sw={N * (f * Pd).sum().item():.4f}  "
                  f"dead={(f == 0).sum().item():2d}  TV(f,u)={0.5 * (f - 1 / N).abs().sum().item():.3f}  "
                  f"corr(f,P)={r}")
        loss = N * (f * P).sum()
        opt.zero_grad(); loss.backward(); opt.step()

torch.manual_seed(0)
T, N = 4096, 16
z = 0.5 * torch.randn(T, N, dtype=torch.float64)
print("random start:"); run(z)
z[:, 8:] -= 3.0
print("start with experts 8-15 unused:"); run(z)
```

```text
random start:
  step    0  L_sw=1.0003  dead= 0  TV(f,u)=0.022  corr(f,P)=+0.651
  step  100  L_sw=1.0000  dead= 0  TV(f,u)=0.013  corr(f,P)=+0.213
  step 1000  L_sw=1.0000  dead= 0  TV(f,u)=0.000  corr(f,P)=-0.334
  step 3000  L_sw=1.0000  dead= 0  TV(f,u)=0.000  corr(f,P)=n/a
start with experts 8-15 unused:
  step    0  L_sw=1.9025  dead= 8  TV(f,u)=0.500  corr(f,P)=+0.999
  step  100  L_sw=1.8987  dead= 8  TV(f,u)=0.500  corr(f,P)=+1.000
  step 1000  L_sw=1.8412  dead= 1  TV(f,u)=0.496  corr(f,P)=+1.000
  step 3000  L_sw=1.1327  dead= 0  TV(f,u)=0.158  corr(f,P)=+0.998
```

With free logits and no task loss, the loss does balance: it even revives eight dead experts. But at step 100 it already reads 1.0000 while TV(f, u) is still 0.013, and at step 1000 the hard–soft correlation is −0.334. The floor says what the loss *permits*, not which router a model will learn; shared router weights and the prediction loss decide that. In the paper's own training runs (a 150M-parameter causal LM with two 256-expert top-1 layers, Section 6.3), α = 0.01 ended with Switch losses of 0.993 and 0.984 while three experts in one layer received no held-out tokens, and at α = 0.03 the layer-3 correlation ended at −0.461.

## What released checkpoints show

The measurement that matters for practitioners is simple: compute f from top-k choices before capacity truncation, P from the full softmax, and compare. The paper does this on C4 validation text (its Table 1). Some of its numbers:

- **Switch-Base-256**, encoder layer 11: L_sw = 0.869, Pearson r(f, P) = −0.401. Expert 37 gets no tokens but has 2.12× the uniform soft mass.
- **Qwen2-57B-A14B**, layers 11–16 (top-8): L_8 from 0.966 to 0.998, all with negative correlation. In layer 11, expert 49 gets none of 1,048,576 tokens while its soft mass is above uniform.
- **DeepSeek-V3 / V3.1**, layer 3: L_8 = 0.977 / 0.981, r = −0.158 / −0.131. These use bias-assisted routing, so the paper treats them as a related but different case.
- **Marco-Nano**, layer 0: expert 203 gets none of 8,388,608 top-8 slots with 2.14× uniform soft mass.

I could only run something small on CPU, so I measured google/switch-base-8 (8 experts per sparse layer) on the first 400 rows of C4 validation, truncated to 512 tokens. This is plain text, not the span-corrupted inputs the paper used, and the encoder only. The helper `routing_health` is the part worth copying into a training loop.

```python
# measure_switch8.py -- routing health of google/switch-base-8's encoder on C4 text
import glob, json, sys, torch
from transformers import AutoTokenizer, SwitchTransformersEncoderModel

def routing_health(logits):
    """Hard-load metrics to log next to the Switch loss. logits: [T, N]."""
    T, N = logits.shape
    p = logits.double().softmax(-1)
    f = torch.bincount(p.argmax(-1), minlength=N).double() / T   # before capacity
    P = p.mean(0)
    j = f.argmin()
    return {
        "L_sw": N * (f * P).sum().item(),
        "dead": int((f == 0).sum()),
        "TV": 0.5 * (f - 1 / N).abs().sum().item(),
        "MaxVio": (N * f.max() - 1).item(),
        "corr_fP": torch.corrcoef(torch.stack([f, P]))[0, 1].item(),
        "min_expert": f"#{j.item()} N*f={N * f[j].item():.3f} N*P={N * P[j].item():.3f}",
    }

if __name__ == "__main__":
    model_dir, data_glob = sys.argv[1], sys.argv[2]
    tok = AutoTokenizer.from_pretrained(model_dir)
    model = SwitchTransformersEncoderModel.from_pretrained(model_dir, dtype=torch.float32).eval()
    texts = [r["row"]["text"] for fn in sorted(glob.glob(data_glob))
             for r in json.load(open(fn))["rows"]]
    captured, keep = {}, None

    def hook(layer):
        def fn(module, inputs, out):
            captured.setdefault(layer, []).append(out.float().reshape(-1, out.shape[-1])[keep])
        return fn

    for i, block in enumerate(model.encoder.block):
        if hasattr(block.layer[-1].mlp, "router"):
            block.layer[-1].mlp.router.classifier.register_forward_hook(hook(i))

    with torch.no_grad():
        for b in range(0, len(texts), 8):
            enc = tok(texts[b:b + 8], truncation=True, max_length=512,
                      padding=True, return_tensors="pt")
            keep = enc["attention_mask"].reshape(-1).bool()       # skip padding
            model(**enc)

    for i, chunks in sorted(captured.items()):
        z = torch.cat(chunks)
        h = routing_health(z)
        print(f"layer {i:2d} T={z.shape[0]}  L_sw={h['L_sw']:.4f}  dead={h['dead']}  "
              f"TV={h['TV']:.3f}  MaxVio={h['MaxVio']:.2f}  corr={h['corr_fP']:+.3f}  "
              f"least-used {h['min_expert']}")
```

```text
layer  1 T=115366  L_sw=1.0122  dead=0  TV=0.038  MaxVio=0.11  corr=+0.517  least-used #1 N*f=0.717 N*P=0.827
layer  3 T=115366  L_sw=1.0353  dead=0  TV=0.052  MaxVio=0.18  corr=+0.800  least-used #7 N*f=0.597 N*P=0.524
layer  5 T=115366  L_sw=1.0398  dead=0  TV=0.063  MaxVio=0.32  corr=+0.917  least-used #5 N*f=0.802 N*P=0.800
layer  7 T=115366  L_sw=1.0983  dead=0  TV=0.123  MaxVio=0.46  corr=+0.958  least-used #4 N*f=0.516 N*P=0.623
layer  9 T=115366  L_sw=1.4063  dead=0  TV=0.221  MaxVio=1.60  corr=+1.000  least-used #2 N*f=0.458 N*P=0.462
layer 11 T=115366  L_sw=1.0862  dead=0  TV=0.116  MaxVio=0.57  corr=+1.000  least-used #1 N*f=0.568 N*P=0.568
```

Here the folklore holds: every sparse encoder layer has L_sw > 1, no dead experts, and positive correlation. The effect isn't universal (the paper's examples include models with 64 and 256 routed experts), which is exactly why the hard-load numbers should be logged rather than inferred from the loss.

## Trade-offs and limitations

- **The floor is not a prediction.** The paper's measured top-1 losses stay far above it. Reaching it needs the selected expert's weight to fall to about 2/N, which the prediction loss resists because that weight scales the expert's output.
- **Capacity and top-k change the geometry.** The sharp results are for raw top-1 statistics before capacity truncation. For top-2 the paper gives a construction with limit (8 + o(1))/N and about half the experts unused, an upper bound rather than a sharp value.
- **Batch size matters.** The expected loss over IID mini-batches differs from the population value because f and P share tokens (Proposition D.2), which ties into the micro- vs global-batch balancing question in [Qiu et al.](https://arxiv.org/abs/2501.11873).
- **Bias-based balancing is a different mechanism.** [DeepSeek-V3](https://arxiv.org/abs/2412.19437) balances mainly with per-expert bias updates ([Wang et al.](https://arxiv.org/abs/2408.15664)). Its L_8 < 1 measures the gap between biased dispatch and unbiased scores, and the paper reports that removing the bias raises it only to 0.981 (V3) and 0.985 (V3.1).
- **What I did not reproduce.** All checkpoint numbers except switch-base-8, the Pythia intervention and the training runs are the paper's. Its code repository was not reachable from my environment.

## What to do in practice

The paper recommends judging balance from the hard loads, with TV(f, u) or MaxVio (the busiest expert's excess load over the mean), and treating a Switch loss below 1 as a reason to check. A replacement loss should not reward soft mass on experts that get no tokens. Concretely:

1. Log, per MoE layer: dead-expert count, TV(f, u), MaxVio, and corr(f, P), computed before capacity drops.
2. Alert on corr(f, P) < 0 or on any expert with f_i = 0 and N·P_i > 1. Those are the paper's signatures.
3. Keep the Switch loss as a training term if it works for you, but stop using its value as the balance metric.

## Takeaways

- The Switch auxiliary loss is not minimised by uniform routing. Its sharp infimum is N/⌊(N + 1)²/4⌋ ≈ 4/N, reached as about half the experts go dead.
- L_sw − 1 = N⟨f − u, P − u⟩. Below 1 means soft mass and hard load are anti-aligned.
- Under top-k with renormalisation the loss can fall while the selected experts and their weights stay exactly the same.
- Released checkpoints show L < 1 next to unused or anti-correlated experts (paper's measurements). My switch-base-8 check showed none of it, so measure your own model, from the hard loads.

## References

- Liu, Chen, Wu, Chen, Yan. "When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of Switch Routing." arXiv:2612.49105, 2026. https://arxiv.org/abs/2612.49105
- Fedus, Zoph, Shazeer. "Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity." arXiv:2101.03961. https://arxiv.org/abs/2101.03961
- Jiang et al. "Mixtral of Experts." arXiv:2401.04088. https://arxiv.org/abs/2401.04088
- Wang et al. "Auxiliary-Loss-Free Load Balancing Strategy for Mixture-of-Experts." arXiv:2408.15664. https://arxiv.org/abs/2408.15664
- DeepSeek-AI. "DeepSeek-V3 Technical Report." arXiv:2412.19437. https://arxiv.org/abs/2412.19437
- Qiu et al. "Demons in the Detail: On Implementing Load Balancing Loss for Training Specialized Mixture-of-Expert Models." arXiv:2501.11873. https://arxiv.org/abs/2501.11873
- Hu et al. "Sigma-MoE-Tiny Technical Report." arXiv:2512.16248. https://arxiv.org/abs/2512.16248
- google/switch-base-8 model card. https://huggingface.co/google/switch-base-8
- C4 dataset (allenai/c4). https://huggingface.co/datasets/allenai/c4
