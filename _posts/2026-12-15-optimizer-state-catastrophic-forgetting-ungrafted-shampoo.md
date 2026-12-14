---
title: "Your optimizer remembers: summed Shampoo statistics as protection against catastrophic forgetting"
tags: [ml, optimizers, continual-learning, fine-tuning]
---

Fine-tune a model on task A, then on task B, and it usually gets worse at A. This is **catastrophic forgetting**, and you run into it as soon as a model is trained more than once: a classifier that gets new categories every release, a personalization model updated on fresh user data, a small LLM fine-tuned on one dataset after another. The usual fixes add something to training: replay old examples, penalize changes to important weights (EWC, SI), or project updates away from old directions.

A paper posted to arXiv on December 10, 2026, [Optimizer State as Implicit Protection Against Catastrophic Forgetting](https://arxiv.org/abs/2612.16785) (Golestaneh, Lucey, Saratchandran, Adelaide University), looks somewhere else: **at the state the optimizer already keeps**. Its claim is that Shampoo in its *original* 2018 form protects old tasks surprisingly well, without replay or penalties. That form sums its gradient statistics forever and applies the preconditioned step without rescaling it. The authors call it **Ungrafted Shampoo**. The two changes later added for faster training, exponential moving averages and "grafting", weaken that protection.

This post explains the mechanism, checks two of the paper's mathematical claims numerically, and reruns a small version of its Split Fashion-MNIST experiment on CPU with my own ~50-line implementation. The paper's numbers are quoted from the PDF (v1). My numbers are labeled as mine.

## Background: what an optimizer remembers

Plain SGD has no state: the step is `-lr * grad`. Adaptive optimizers keep statistics of past gradients:

- **AdamW** keeps per-element moving averages of the gradient and of the squared gradient. With the default `beta2 = 0.999`, the second-moment estimate forgets old information on a time scale of roughly 1/(1 − 0.999) = 1,000 steps.
- **AdaGrad** *sums* squared gradients instead, so nothing is forgotten, but the state is only a diagonal.
- **Shampoo** ([Gupta, Koren, Singer, 2018](https://arxiv.org/abs/1802.09568)) keeps two full matrices per weight matrix `W` (shape m×n). The left factor `L` (m×m) sums `G Gᵀ` and the right factor `R` (n×n) sums `Gᵀ G`. The update is

```text
L_t = εI + Σ_{s≤t} G_s G_sᵀ        R_t = εI + Σ_{s≤t} G_sᵀ G_s
ΔW_t = −η · L_t^(−1/4) · G_t · R_t^(−1/4)
```

Production Shampoo, such as Meta's [Distributed Shampoo](https://arxiv.org/abs/2309.06497), usually changes two things to train single tasks faster. The sums become exponential moving averages (EMA), and the step is **grafted**: rescaled to the norm of an Adam step ([Agarwal et al., 2020](https://arxiv.org/abs/2002.11803)). The paper calls that configuration *Grafted Shampoo*.

**Muon** is related to Shampoo. If the statistics contain only the current gradient and ε = 0, the Shampoo direction `(GGᵀ)^(−1/4) G (GᵀG)^(−1/4)` equals `polar(G) = U Vᵀ`, the orthogonalized gradient that Muon uses (the paper's Eq. 9). So Muon is roughly "Shampoo without memory", which makes it a good control for asking what the memory itself adds.

## How the protection works

The paper analyzes one shared weight matrix. Every per-sample gradient of a linear layer is rank one: `G = δ aᵀ`, the backpropagated error times the input activation. So `L` collects output-side directions `δ δᵀ` and `R` collects input-side directions `a aᵀ`.

An old task's output on input `x_old` changes, to first order, by `⟨ΔW, J_old⟩`, where `J_old` is the Jacobian of that output with respect to `W`. It has the same rank-one shape, `δ_old a(x_old)ᵀ`. Directions the old task used a lot are exactly the directions that piled up energy in `L` and `R` while it was trained.

**Theorem 1** makes this precise. Write `L = Q_L diag(λ) Q_Lᵀ` and `R = Q_R diag(γ) Q_Rᵀ`, and rotate `G` and `J` into those eigenbases (written `G̃` and `J̃`). Then the interference of a step with any fixed matrix `J` is

```text
⟨ΔW_t, J⟩ = −η Σ_ij  G̃_ij J̃_ij / (λ_i γ_j)^p
|⟨ΔW_t, J⟩| ≤ η ‖G_t‖_F · κ_t(J),    κ_t(J) = ‖L_t^(−p) J R_t^(−p)‖_F
```

and, under sum accumulation, `κ_t(J) ≤ κ_s(J)` for every `s ≤ t`. Each mode is damped by its accumulated energy, and **the protection of an old direction can never weaken as more gradients are added**. With an EMA, that guarantee is gone: a direction that later gradients do not refresh keeps only a fraction `β2^k` of its energy after `k` steps. With β2 = 0.999 that is about 37% after roughly 1,000 steps, the paper's own example. The old task's Jacobian also drifts during later training. The paper handles that with a separate drift bound (Corollary 1).

Does this freeze learning? No. The paper gives a lower bound on first-order progress (Proposition 4). Directions with little accumulated energy, which is where a *new* task's gradients often point, stay cheap. Learning slows down only along the heavily used directions.

The paper also splits the preconditioned gradient into two **channels**:

```text
L^(−p) G R^(−p) = (τ_L τ_R)^(−p) · L̄^(−p) G R̄^(−p),     τ_L = tr(L)/m,  τ_R = tr(R)/n
                  └── scale ──┘   └──── geometry ────┘
```

The **scale** channel shrinks every step as the traces grow. The **geometry** channel weights directions by their history. Grafting throws away the scale. An EMA weakens both, because a bias-corrected average does not grow with the number of steps.

## Checking the math on CPU

Both claims are easy to test with NumPy. The script below checks Eq. 9 (memoryless Shampoo = Muon's direction) and tracks `κ_t(J)` for a random "old-task" matrix while a new task with different gradients trains, using both sum and EMA accumulation:

```python
import numpy as np
rng = np.random.default_rng(0)

def mpow(M, p, eps=0.0):
    lam, Q = np.linalg.eigh(M)
    lam = np.where(lam > 1e-12, lam, np.inf if p < 0 else 0.0)  # pseudo-inverse on the support
    return (Q * lam**p) @ Q.T

# (1) Memoryless Shampoo with p = 1/4 is Muon's direction: polar(G) = U V^T
G = rng.standard_normal((64, 32))
U, S, Vt = np.linalg.svd(G, full_matrices=False)
shampoo_dir = mpow(G @ G.T, -0.25) @ G @ mpow(G.T @ G, -0.25)
print("memoryless Shampoo vs polar(G): max abs diff =", np.abs(shampoo_dir - U @ Vt).max())

# (2) kappa_t(J) = ||L_t^{-p} J R_t^{-p}||_F under sum vs EMA accumulation
m, n, eps, p = 32, 16, 1e-6, 0.25
J = rng.standard_normal((m, 3)) @ rng.standard_normal((3, n))   # "old-task" directions
oldG = lambda: rng.standard_normal((m, 3)) @ np.diag([3, 2, 1]) @ rng.standard_normal((3, n)) * 0.3
newG = lambda: rng.standard_normal((m, n)) * 0.1                # a new task with different gradients
def kappas(beta2, steps_old=200, steps_new=2000):
    L, R, out = np.zeros((m, m)), np.zeros((n, n)), []
    for t in range(steps_old + steps_new):
        g = oldG() if t < steps_old else newG()
        if beta2 == 1.0:
            L += g @ g.T; R += g.T @ g
        else:
            L = beta2 * L + (1 - beta2) * g @ g.T; R = beta2 * R + (1 - beta2) * g.T @ g
        if t >= steps_old - 1:
            out.append(np.linalg.norm(mpow(L + eps * np.eye(m), -p) @ J @ mpow(R + eps * np.eye(n), -p)))
    return np.array(out)
for b2 in (1.0, 0.999):
    k = kappas(b2)
    print(f"beta2={b2}: kappa at end of old task={k[0]:.3f}, after new task={k[-1]:.3f}, "
          f"ever increased={bool((np.diff(k) > 1e-9).any())}")
```

```text
memoryless Shampoo vs polar(G): max abs diff = 1.7208456881689926e-15
beta2=1.0: kappa at end of old task=0.529, after new task=0.506, ever increased=False
beta2=0.999: kappa at end of old task=18.230, after new task=42.808, ever increased=True
```

With the sum, κ never goes up in 2,000 new-task steps. With the EMA it starts about 34× higher, because there is no cumulative scale, and it more than doubles while the new task trains. That is the protection decaying. This is a toy check of the algebra. It says nothing about accuracy.

## What the paper measured

Setup: **task-incremental** learning. Tasks arrive in sequence and each task has its own linear head. Old heads are frozen, and accuracy on an old task is measured through its own head. Learning rates were picked on Task 1 only. Ungrafted Shampoo is reported at its stable rate with the *most* forgetting and the baselines at their rate with the *least*, which favors the baselines. Forgetting `F` is the average drop of each earlier task from its best accuracy to its final accuracy (three seeds).

| Setting (paper) | Ungrafted Shampoo | Grafted Shampoo | Muon | AdamW |
|---|---|---|---|---|
| MLP, Split Fashion-MNIST (Table 1) | 1.4 | 19.6 | 10.6 | 24.9 |
| MLP, Split CIFAR-10 (Fig. 3) | 1.3 | 18.4 | 11.1 | 22.1 |
| ResNet-18, Split CIFAR-100, 20 tasks (Table 2) | 31.1 | 51.4 | 56.1 | 53.9 |
| Pretrained GPT-2, 5 text datasets (Table 16) | 13.9 | 15.3 | 21.7 | 29.9 |

Other results worth knowing:

- **Learning quality is mostly matched.** On the CIFAR-10 MLP, accuracy on each task right after learning it is 84.9–85.5% for all four optimizers. The ResNet-18 is the exception: Ungrafted Shampoo learns new tasks worse (66.9% vs 78.9% for Muon at the rates compared). At a *matched* learning accuracy it still forgets less (31.1% vs 42.4% for Muon at lr 1e-4).
- **Against continual-learning methods** (CIFAR-10 MLP, all three on AdamW, Table 6): EWC forgets 3.0% with 80.8% final accuracy, SI 1.0% with 81.0%, and experience replay 6.7% with 79.5%. Ungrafted Shampoo forgets 1.3% with 84.5% final accuracy, with no extra mechanism.
- **Ablations (Table 3).** Replacing the factors by `(tr/dim)·I` at each task boundary (*isotropic reset*: keep the scale, drop the geometry) raises Fashion-MNIST forgetting from 1.4% to 17.6%. Switching to EMA (β2 = 0.9999) raises it from 1.0% to 7.5% at lr 2e-3. EMA *geometry* with the *summed scale* brings it back to 2.3%. On the ResNet-18, EMA goes from 24.6% to 41.0%, and the summed-scale hybrid returns to 24.4%. Both channels matter, and the scale carries much of the effect.
- **AdaGrad also sums**, but it keeps only a diagonal. It forgets 11.0% ± 10.9% on Fashion-MNIST, so a summed state alone is not enough. The matrix structure matters too.

## A small rerun on CPU

The paper ran on an RTX 4090 with Meta's Distributed Shampoo and links no code. I reimplemented Ungrafted Shampoo from the paper's equations, using the paper's hyperparameters: no momentum, ε = 1e-6, inverse roots refreshed every 50 steps from step 500, and exponent 1/4 for matrices. 1-D biases get the 1/2 exponent, which is Distributed Shampoo's default. Python 3.13 and PyTorch 2.15.0 (CPU):

```python
import torch


def inv_root(M, p, eps):
    # (M + eps*I)^(-p) for a symmetric PSD matrix, via eigendecomposition
    lam, Q = torch.linalg.eigh(M + eps * torch.eye(M.shape[0], dtype=M.dtype))
    return (Q * lam.clamp_min(eps).pow(-p)) @ Q.T


class UngraftedShampoo(torch.optim.Optimizer):
    """Original-form Shampoo (Gupta et al., 2018): summed statistics, no grafting,
    no momentum. beta2=1.0 sums; beta2<1 gives a bias-corrected EMA (for ablations)."""

    def __init__(self, params, lr=0.05, eps=1e-6, beta2=1.0,
                 precondition_frequency=50, start_preconditioning_step=500):
        super().__init__(params, dict(lr=lr, eps=eps, beta2=beta2,
                                      freq=precondition_frequency,
                                      start=start_preconditioning_step))

    @torch.no_grad()
    def step(self):
        for g in self.param_groups:
            for p in g["params"]:
                if p.grad is None:
                    continue
                G = p.grad.double()
                G2 = G if G.ndim == 2 else G.reshape(-1, 1)
                s = self.state[p]
                if not s:
                    m, n = G2.shape
                    s["step"] = 0
                    s["L"] = torch.zeros(m, m, dtype=torch.float64)
                    s["R"] = torch.zeros(n, n, dtype=torch.float64)
                    s["Li"] = torch.eye(m, dtype=torch.float64)   # identity until first refresh
                    s["Ri"] = torch.eye(n, dtype=torch.float64)
                s["step"] += 1
                b2 = g["beta2"]
                w = 1.0 if b2 == 1.0 else 1.0 - b2
                s["L"].mul_(b2).add_(G2 @ G2.T, alpha=w)
                if G.ndim == 2:
                    s["R"].mul_(b2).add_(G2.T @ G2, alpha=w)
                t = s["step"]
                if t >= g["start"] and t % g["freq"] == 0:
                    bc = 1.0 if b2 == 1.0 else 1.0 - b2 ** t
                    p_exp = 0.25 if G.ndim == 2 else 0.5   # 1/(2*order), as in Distributed Shampoo
                    s["Li"] = inv_root(s["L"] / bc, p_exp, g["eps"])
                    if G.ndim == 2:
                        s["Ri"] = inv_root(s["R"] / bc, p_exp, g["eps"])
                D = s["Li"] @ G2 @ s["Ri"] if G.ndim == 2 else s["Li"] @ G2
                p.add_(D.reshape(p.shape).to(p.dtype), alpha=-g["lr"])


def isotropic_reset(opt):
    """Ablation from the paper: at a task boundary replace each 2-D factor by
    (tr(F)/dim) * I, keeping the scale but dropping the geometry."""
    for st in opt.state.values():
        for k in ("L", "R"):
            F = st[k]
            if st["R"].shape[0] > 1:  # 2-D weights only
                st[k] = torch.eye(F.shape[0], dtype=F.dtype) * (torch.trace(F) / F.shape[0])
```

It is a drop-in `torch.optim.Optimizer`: `opt = UngraftedShampoo(model.parameters(), lr=0.01)`. To carry the protection across tasks, **keep the same optimizer object, or its `state_dict()`, from one task to the next**. A fresh optimizer starts with empty statistics.

The harness follows the paper's MLP setup: a 784-256-256-256 ReLU MLP, five tasks of class pairs (0,1)…(8,9), one 2-way head per task, and seeds 10, 50 and 100. The data is Fashion-MNIST from the Hugging Face `zalando-datasets/fashion_mnist` parquet files, with pixels scaled to [0, 1]. The paper does not state the MLP's epochs or batch size, so I used **5 epochs, batch 128** (470 steps per task). The baselines are PyTorch's `AdamW` (no weight decay) and `torch.optim.Muon` (momentum 0.95, Nesterov, 5 Newton–Schulz steps, the `"original"` LR adjustment) on the hidden matrices, with AdamW at lr 1e-4 for the rest, as in the paper. Results, mean ± s.d. over three seeds:

```text
optimizer (lr)                      forgetting F   final acc   learning acc
Ungrafted Shampoo (0.01)             1.0 ± 0.4      97.6        98.4
  + isotropic reset (0.01)           3.8 ± 2.1      94.9        97.8
Ungrafted Shampoo (2e-3)             2.6 ± 0.9      94.4        96.3
  EMA statistics, beta2=0.9999 (2e-3) 10.3 ± 4.4     89.8        98.0
AdamW (3e-5)                        18.8 ± 5.6      83.8        98.9
AdamW (1e-3)                        12.1 ± 6.8      89.5        99.1
Muon (0.01)                         24.0 ± 2.5      80.2        99.4
```

The headline result reproduces: summed, ungrafted Shampoo forgets about 1% while AdamW and Muon forget 12–24%, at similar learning accuracy. The EMA ablation goes the same way as the paper's (2.6% → 10.3%). The isotropic reset also hurts, though less than in the paper (3.8% vs their 17.6%, at a different learning rate). Two results **do not** match. In my runs, Muon forgets more than AdamW, while the paper has the reverse. And the paper's lr 0.05 diverged on 2 of 3 seeds for me, and EMA at lr 0.01 diverged on all three. Seed-to-seed spread for the baselines is large (AdamW at 1e-3 ranges from 4.5% to 17.6%). Treat this as a sanity check, not a replication.

One implementation detail matters. My optimizer counts steps **per parameter**, so a freshly added task head runs plain SGD until it has seen 500 of its own gradients. I also tried Distributed Shampoo (commit `2837ffc`, Oct 23, 2026) with the paper's settings (`betas=(0.0, 1.0)`, `epsilon=1e-6`, `grafting_config=None`). Its step counter is global, so the Task 2 head's preconditioner was first computed after only ~30 gradients, and the loss went to NaN about 15 steps after that refresh, even at lr 0.01. The paper says it used this library but not which version, so its code or settings may differ from what I ran. If you try summed Shampoo with heads or adapters added mid-training, watch the first refresh.

## Trade-offs and limitations

- **Task-incremental only.** Each task has its own head and the evaluation knows which task it is. Class-incremental learning (one shared head, no task ID) is harder, and the paper does not test it.
- **Plasticity is not free.** The summed scale keeps shrinking the steps. In the paper's ResNet-18 run, the new-task accuracy dropped by 12 points. In my lr 2e-3 run, learning accuracy fell to 96.3% vs 98–99% for the others. Long task sequences will feel this more.
- **Cost.** Each m×n weight needs an m×m and an n×n factor plus periodic eigendecompositions. The paper notes that the scale channel can be tracked from gradient norms at almost no cost, and that the geometry is the expensive part. For LLM-sized embedding matrices you must block the factors. The paper splits GPT-2's embedding into blocks of at most 3,072 rows.
- **Stability.** Summed statistics with ε = 1e-6 and no grafting can blow up (see above), and the stable learning-rate window was narrow in my runs.
- **The pretrained case is closer.** On GPT-2, Grafted Shampoo (15.3%) is close to Ungrafted (13.9%). The big gaps appear in training from scratch. The paper does not test modern LLM scale or LoRA adapters.
- **Not reproduced by me:** the ViT, ResNet-18 and GPT-2 results, the EWC/SI/ER comparison, and the proofs, which I read but did not check line by line.

## Takeaways

- Optimizer state is part of what a model remembers. **EMA-based optimizers such as AdamW forget their own history on the time scale of 1/(1 − β2) steps.** Summed Shampoo statistics never forget, and Theorem 1 shows that this damps updates along directions old tasks relied on.
- Both the matrix **geometry** and the cumulative **scale** of the state contribute. Diagonal AdaGrad sums too, but protects much less.
- In practice: if you fine-tune the same model in stages, decide deliberately whether to carry the optimizer state across stages. With Shampoo-style optimizers, the summed, ungrafted form is the one that protects. Check plasticity and stability before you trust it.
- My CPU rerun reproduced the core effect (≈1% vs 12–24% forgetting) on Split Fashion-MNIST, but not every detail of the paper.

## References

- Golestaneh, Lucey, Saratchandran. *Optimizer State as Implicit Protection Against Catastrophic Forgetting.* arXiv:2612.16785, Dec 10, 2026. https://arxiv.org/abs/2612.16785
- Gupta, Koren, Singer. *Shampoo: Preconditioned Stochastic Tensor Optimization.* arXiv:1802.09568. https://arxiv.org/abs/1802.09568
- Shi et al. *A Distributed Data-Parallel PyTorch Implementation of the Distributed Shampoo Optimizer for Training Neural Networks At-Scale.* arXiv:2309.06497. https://arxiv.org/abs/2309.06497
- Agarwal, Anil, Hazan, Koren, Zhang. *Disentangling Adaptive Gradient Methods from Learning Rates* (grafting). arXiv:2002.11803. https://arxiv.org/abs/2002.11803
- Distributed Shampoo source code (facebookresearch/optimizers). https://github.com/facebookresearch/optimizers
- PyTorch `torch.optim.Muon` documentation (2.15). https://docs.pytorch.org/docs/2.15/generated/torch.optim.Muon.html
- Fashion-MNIST on Hugging Face. https://huggingface.co/datasets/zalando-datasets/fashion_mnist
