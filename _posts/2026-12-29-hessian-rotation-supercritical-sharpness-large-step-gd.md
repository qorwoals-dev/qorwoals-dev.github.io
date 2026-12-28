---
title: "Hessian rotation: how gradient descent keeps going with η·λmax far above 2"
tags: [ml, optimization, edge-of-stability, llm-training]
---

Every optimization course teaches the same rule: on a quadratic, gradient descent with learning rate η diverges once η times the largest Hessian eigenvalue (η·λmax) goes above 2. The Edge-of-Stability literature softened that rule for neural networks, but still pictured η·λmax hovering *around* 2. A paper posted to arXiv on December 24, 2026, *The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization* (Chen, Wen, Wen, Shen, Lyu, Zhu; Tsinghua, ByteDance Seed, Stanford), reports full-batch LLM training where the median η·λmax is about 305 while the loss keeps going down. It then explains the effect with a two-point logistic regression, where the direction of sharpest curvature flips by about 75° at every step.

This post walks through that explanation and reruns the toy model on a 2-vCPU machine: the paper's own worked example, its existence proof (Theorem 3) built numerically, and a small MLP sweep of my own. The paper's LLM results are quoted, not reproduced. I keep the two kinds of numbers apart throughout.

## Background: what the quadratic picture predicts

For a quadratic loss L(θ) = ½ (θ − θ*)ᵀ H (θ − θ*), one GD step multiplies the error along each eigenvector of H by (1 − η·λi). The component along the top eigenvector shrinks if η·λmax < 2, oscillates forever at exactly 2, and grows geometrically above 2. Because H never changes, anything above 2 eventually blows up.

Neural networks break the "fixed H" assumption. Cohen et al. (2021) observed the **Edge of Stability**: under full-batch GD, sharpness rises until η·λmax reaches about 2, then fluctuates near that value while the loss keeps falling, though not monotonically. Damian et al. (2023) explained it as *self-stabilization*. Either way, η·λmax sits around 2.

The paper also uses a second measure, the **directional sharpness** along the gradient:

```text
eta * lambda_dir = eta * (g^T H g) / (g^T g),   g = grad L(theta)
```

This is the curvature the GD step actually sees.

## What the paper reports (their numbers)

The paper lists four places where the quadratic picture fails to guide LLM training:

1. **η·λmax ≫ 2 without divergence.** A 130M Llama-style model trained with full-batch GD on a fixed set of 1,024 sequences reaches a median η·λmax of about 35 at η = 0.4 and about 305 at η = 0.8, with a maximum above 5,000. The loss still drops substantially. Directional sharpness η·λdir keeps oscillating around 2 in both runs. Smaller 27M runs show the same split at η·λmax of roughly 3 to 11.
2. **Hessian projection does not isolate a calm "river".** Removing the top Hessian eigendirection from every update ("River Mode") drives the 130M speedrun loss to nearly 30, against about 2.34 for the Adam baseline. In the full-batch 27M setting it either spikes (η = 0.1) or gives no speedup (η = 0.04), because the next eigenvalue rises and directional sharpness returns to 2.
3. **Little to gain along the sharpest direction.** In the 130M speedrun, moving along the top eigenvector lowers the loss by a mean of 3.67 × 10⁻⁶, which is 0.12% of the gain along the gradient (3.14 × 10⁻³).
4. **Checkpoint merging does not replace learning-rate decay.** On a noisy quadratic, the authors prove that uniform averaging converges at rate T⁻¹, while linear decay and WSD converge at T^(−1/2) and cosine at T^(−2/3). Yet in a 520M speedrun even a 1,000-step linear decay (loss 1.8961) beats every merge they tried, the best of which reaches 1.9141.

Then the measurement that gives the paper its title. Under full-batch GD on the 27M model, the top Hessian eigenvector rotates by an average of **79.2° per step** at η = 0.1 and 62.6° at η = 0.04. At η ≤ 0.01 it barely moves. The 130M Adam speedrun shows 40.6°. Rotation also persists in the top-32 eigenspaces of both the Hessian and the Gauss–Newton matrix.

## The mechanism: two examples taking turns

For logistic loss on examples xi with margins mi = yi·xiᵀθ, the Hessian is

```text
H = (1/n) * sum_i  q_i (1 - q_i) x_i x_i^T,    q_i = sigmoid(-m_i)
```

Each example contributes a rank-one term weighted by q(1 − q). That weight is largest for the example with the smallest margin and decays exponentially as its margin grows. So the Hessian is a *mixture* whose weights move with θ, and its top eigenvector points at whichever example is currently hardest.

Theorem 3 uses two unit vectors, x1 = (√(3/8), √(5/8)) and x2 = (√(3/8), −√(5/8)), both labeled +1. They meet at an obtuse angle, x1·x2 = −1/4, so a step that raises one margin lowers the other. With a large learning rate, one step can give the hard example a huge margin and drag the easy example back to a small one. The two examples swap roles, the Hessian's dominant rank-one term switches from x1x1ᵀ to x2x2ᵀ, and the top eigenvector turns by arccos(1/4) ≈ 75.52°.

The theorem states that for any horizon T and threshold K > 2, a large enough η and a suitable θ0 give η·λmax > K at every step t = 0…T, a sign flip of the transverse coordinate at every step, a rotation above 75° at every step, and L(θT) < ½·L(θ0).

## Reproduction 1: the paper's Figure 12 example

Figure 12 of the paper uses η = 84 and θ0 = (4, −3) and labels the rotation between two consecutive eigendirections as 75.40°. The script below is plain NumPy. Environment for every run in this post: Python 3.13.18, NumPy 2.5.3, mpmath 1.3.0, PyTorch 2.16.0+cpu, on a 2-vCPU machine.

```python
import numpy as np

# Two-sample separable logistic regression from Theorem 3 (both labels +1)
X = np.array([[np.sqrt(3 / 8),  np.sqrt(5 / 8)],
              [np.sqrt(3 / 8), -np.sqrt(5 / 8)]])

def q(m):                       # sigmoid(-m): per-example gradient weight
    return 0.5 * (1 - np.tanh(m / 2))

def loss(theta):
    return np.mean(np.logaddexp(0, -X @ theta))

def grad(theta):
    return -(q(X @ theta)[:, None] * X).mean(axis=0)

def hessian(theta):
    w = q(X @ theta) * (1 - q(X @ theta))
    return (w[:, None, None] * np.einsum("ni,nj->nij", X, X)).mean(axis=0)

def top_eig(H):
    vals, vecs = np.linalg.eigh(H)
    return vals[-1], vecs[:, -1]

def directional_sharpness(theta):
    g = grad(theta)
    return g @ hessian(theta) @ g / (g @ g)

def run(eta, theta0, steps):
    theta = np.array(theta0, dtype=float)
    v_prev = None
    print(f"eta={eta}  theta0={tuple(theta0)}")
    print(" t      loss      m1      m2    wbar  eta*lmax  eta*ldir  rot(deg)")
    for t in range(steps + 1):
        lam, v = top_eig(hessian(theta))
        rot = "" if v_prev is None else f"{np.degrees(np.arccos(min(1.0, abs(v @ v_prev)))):8.2f}"
        m = X @ theta
        print(f"{t:2d} {loss(theta):9.3g} {m[0]:7.2f} {m[1]:7.2f} {theta[1]:7.2f}"
              f" {eta * lam:9.3g} {eta * directional_sharpness(theta):9.3g} {rot}")
        v_prev = v
        theta = theta - eta * grad(theta)

print(f"arccos(|x1.x2|) = {np.degrees(np.arccos(abs(X[0] @ X[1]))):.2f} deg")
run(eta=84, theta0=(4, -3), steps=3)
```

```text
arccos(|x1.x2|) = 75.52 deg
eta=84  theta0=(4, -3)
 t      loss      m1      m2    wbar  eta*lmax  eta*ldir  rot(deg)
 0     0.332    0.08    4.82   -3.00      10.5      10.5 
 1      0.32   20.18    0.11   12.69      10.5      10.5    75.07
 2  1.24e-07   15.22   19.95   -2.99  1.03e-05  1.03e-05    75.40
 3  1.24e-07   15.22   19.95   -2.99  1.03e-05  1.03e-05     0.00
```

The 75.40° rotation from step 1 to step 2 matches the figure, and the limit arccos(1/4) = 75.52° matches Eq. (33). η·λmax is about 10.5 at both of the first two steps, the transverse coordinate w̄ flips sign (−3.00 → 12.69 → −2.99), and then both margins are large and the loss is essentially zero. This example shows two crossings, not yet a long supercritical run.

## Reproduction 2: building Theorem 3's trajectory

The proof in Appendix B doesn't search for θ0 directly. It treats the whole margin sequence as unknown, writes the exact GD margin update as 2T equations (B.2), fixes the two boundary conditions p0 = (1/4)^T and pT = (1/4)^(T+1) (p is the gradient weight of the active example), and shows that as ε = 2/η → 0 the system becomes linear with an explicit solution (B.5). The implicit function theorem then lifts that solution to finite η. I followed the same recipe numerically: Newton's method from the limiting solution, 80-digit arithmetic, then plain GD from the resulting θ0.

```python
import sys
import numpy as np
from mpmath import mp, mpf, matrix, log, exp, sqrt, acos, degrees, eigsy, findroot

mp.dps = 80                                   # 80 significant digits
T, eta = int(sys.argv[1]), mpf(sys.argv[2])
c, eps = mpf(1) / 4, 2 / eta                  # c = |x1 . x2|, eps = 2 / eta
x1 = matrix([sqrt(mpf(3) / 8), sqrt(mpf(5) / 8)])
x2 = matrix([sqrt(mpf(3) / 8), -sqrt(mpf(5) / 8)])

def q(m):                                     # per-example gradient weight sigmoid(-m)
    return 1 / (1 + exp(m))

# Boundary conditions from the proof (App. B): p_0 = c^T and p_T = c^(T+1)
p0, pT = c ** T, c ** (T + 1)

def system(*z):
    # Unknowns R_0..R_T and p_1..p_(T-1); the 2T equations are (B.2)
    R, p = list(z[:T + 1]), [p0] + list(z[T + 1:]) + [pT]
    eqs = []
    for t in range(T):
        eqs.append(R[t + 1] - (eps * log((1 - p[t]) / p[t]) + p[t] - c * q(R[t] / eps)))
        eqs.append(eps * log((1 - p[t + 1]) / p[t + 1]) - (R[t] + q(R[t] / eps) - c * p[t]))
    return eqs

# Newton's method started from the eps -> 0 limit (B.5): R_t = c^(T+1-t), p_t = c^(T-t)
start = [c ** (T + 1 - t) for t in range(T + 1)] + [c ** (T - t) for t in range(1, T)]
R0 = findroot(system, start)[0]
m0 = [log((1 - p0) / p0), R0 / eps]          # sample 1 starts as the hard (active) example

# theta0 from the two initial margins, then plain GD in 80-digit arithmetic
A = matrix([[x1[0], x1[1]], [x2[0], x2[1]]])
theta = mp.lu_solve(A, matrix(m0))
print(f"T={T} eta={mp.nstr(eta, 3)} theta0=({mp.nstr(theta[0], 12)}, {mp.nstr(theta[1], 12)})")
print(" t       loss        m1        m2  eta*lmax  rotation")
prev, losses = None, []
for t in range(T + 1):
    m = [(x1.T * theta)[0], (x2.T * theta)[0]]
    losses.append((log(1 + exp(-m[0])) + log(1 + exp(-m[1]))) / 2)
    w = [q(mi) * (1 - q(mi)) for mi in m]
    Hm = (w[0] * x1 * x1.T + w[1] * x2 * x2.T) / 2
    evals, evecs = eigsy(Hm)
    v = evecs[:, 1] if evals[1] >= evals[0] else evecs[:, 0]
    rot = "" if prev is None else mp.nstr(degrees(acos(abs((v.T * prev)[0]))), 5)
    print(f"{t:2d} {mp.nstr(losses[-1], 6):>10} {mp.nstr(m[0], 6):>9} {mp.nstr(m[1], 6):>9}"
          f" {mp.nstr(eta * max(evals), 6):>9}  {rot}")
    prev = v
    theta = theta + eta / 2 * (q(m[0]) * x1 + q(m[1]) * x2)
print("L(T)/L(0) =", mp.nstr(losses[-1] / losses[0], 6))

# Replay the same theta0 with float64 GD
X = np.array([[float(x1[0]), float(x1[1])], [float(x2[0]), float(x2[1])]])
th = np.linalg.solve(X, np.array([float(m0[0]), float(m0[1])]))
for t in range(T + 1):
    m = X @ th
    print(f"float64 t={t} margins={np.array2string(m, precision=4)}")
    th = th + float(eta) / 2 * ((0.5 * (1 - np.tanh(m / 2)))[:, None] * X).sum(axis=0)
```

```text
$ python3 construct.py 3 1e4
T=3 eta=1.0e+4 theta0=(21.5073985427, -11.4188623199)
 t       loss        m1        m2  eta*lmax  rotation
 0 0.00787418   4.14313   22.1979   76.9043  
 1   0.033587   82.2681   2.66669   303.734  75.522
 2   0.148914   1.05863   327.505    956.14  75.522
 3 0.00195695   1288.91   5.54126    19.455  75.522
L(T)/L(0) = 0.248527
float64 t=0 margins=[ 4.1431 22.1979]
float64 t=1 margins=[82.2681  2.6667]
float64 t=2 margins=[  1.0586 327.5047]
float64 t=3 margins=[1288.9124    5.5413]
$ python3 construct.py 5 1e6
T=5 eta=1.0e+6 theta0=(109.848462677, -76.3217938018)
 t       loss        m1        m2  eta*lmax  rotation
 0 0.00048852   6.93049   127.606   487.804  
 1 0.00196817   495.212   5.53553   1956.59  75.522
 2 0.00793113   4.13587   1969.84   7744.73  75.522
 3  0.0325215   7872.69   2.70001   29503.6  75.522
 4   0.145073   1.08879   31489.1   94209.9  75.522
 5 0.000122085  125924.0   8.31752   122.041  75.522
L(T)/L(0) = 0.249908
float64 t=0 margins=[  6.9305 127.6058]
float64 t=1 margins=[495.2117   5.5355]
float64 t=2 margins=[   4.1359 1969.839 ]
float64 t=3 margins=[7.8727e+03 2.7000e+00]
float64 t=4 margins=[1.0882e+00 3.1489e+04]
float64 t=5 margins=[ 1.2598e+05 -5.4892e+00]
```

Everything in the theorem shows up. η·λmax stays far above 2 at every step (77 to 956 for T = 3; up to about 94,000 for T = 5). The hard example alternates (m1 < m2, then m1 > m2, and so on). Every rotation is 75.522°. The endpoint loss ratio is 0.248527 for T = 3 and 0.249908 for T = 5, which equals the proof's limit −log(1 − c^(T+1)) / −log(1 − c^T) with c = 1/4 to six digits (I computed 0.248527 and 0.249908).

Two things the theorem allows but a quick read can miss:

- **The loss is not monotone.** For T = 3 it rises from 0.0079 to 0.149 before falling to 0.0020. "More than halving the loss" is an endpoint statement, which fits the non-monotone Edge-of-Stability phase of Theorem 2.
- **The trajectory is a knife-edge.** Replaying the same θ0 in float64 follows the 80-digit run for T = 3, but for T = 5 the last step lands at margin −5.49 instead of +8.32. Each swap cancels a margin in the tens of thousands down to a single-digit number, and float64 can't carry that cancellation. Theorem 3 is an existence result for exact arithmetic with very large η (10⁴ and 10⁶ here), not a recipe for training.

## Reproduction 3: a small MLP under full-batch GD (my experiment)

To check whether the rotation pattern appears beyond the two-point model, I trained a 195-parameter tanh MLP (8 → 16 → 3) with full-batch GD and cross-entropy on 512 Gaussian points with random labels. The script computes the exact Hessian with `torch.func.hessian` at each of the last 300 of 2,000 steps. On PyTorch 2.16 that call prints a `FutureWarning` about `torch.jit.script` from inside `torch/_decomp`, so I ran it with `-W ignore`.

```python
import sys
import torch
from torch.func import functional_call, hessian

torch.set_default_dtype(torch.float64)
torch.manual_seed(0)

# Fixed dataset for full-batch GD: 512 Gaussian points with random 3-class labels
N, D, H, C = 512, 8, 16, 3
X = torch.randn(N, D)
y = torch.randint(0, C, (N,))

def make_model():
    torch.manual_seed(1)               # same initialization for every learning rate
    return torch.nn.Sequential(torch.nn.Linear(D, H), torch.nn.Tanh(), torch.nn.Linear(H, C))

model = make_model()
names = [n for n, _ in model.named_parameters()]
shapes = [p.shape for p in model.parameters()]
sizes = [p.numel() for p in model.parameters()]

def loss_fn(flat):
    params = {n: t.view(s) for n, t, s in zip(names, flat.split(sizes), shapes)}
    return torch.nn.functional.cross_entropy(functional_call(model, params, (X,)), y)

def angle(a, b, unsigned=True):
    cos = (a @ b) / (a.norm() * b.norm())
    cos = cos.abs() if unsigned else cos
    return torch.rad2deg(torch.arccos(cos.clamp(-1, 1))).item()

def train(eta, steps, window):
    flat = torch.cat([p.detach().reshape(-1) for p in make_model().parameters()])
    stats, hist = [], []                # hist keeps (top eigenvector, gradient) per step
    for t in range(steps):
        flat = flat.detach().requires_grad_(True)
        loss = loss_fn(flat)
        g, = torch.autograd.grad(loss, flat)
        if t == 0:
            loss0 = loss.item()
        if t >= steps - window:
            Hm = hessian(loss_fn)(flat.detach())   # exact 195 x 195 Hessian
            evals, evecs = torch.linalg.eigh(Hm)
            v = evecs[:, -1]
            row = {"loss": loss.item(), "lmax": eta * evals[-1].item(),
                   "ldir": eta * (g @ Hm @ g / (g @ g)).item()}
            if hist:
                row["rot1"] = angle(v, hist[-1][0])
                row["grad"] = angle(g, hist[-1][1], unsigned=False)
            if len(hist) >= 2:
                row["rot2"] = angle(v, hist[-2][0])
            stats.append(row)
            hist.append((v, g))
        flat = flat - eta * g
    return loss0, stats

def mean(stats, key):
    vals = torch.tensor([s[key] for s in stats if key in s])
    return vals.mean().item()

if __name__ == "__main__":
    steps, window = 2000, 300
    print(f"torch {torch.__version__}, params={sum(sizes)}, last {window} of {steps} full-batch GD steps")
    print(" eta   L(0)  L(1700) L(1999)  med eta*lmax  med eta*ldir  >2   rot(t,t+1)  rot(t,t+2)  grad angle")
    for eta in [float(e) for e in sys.argv[1].split(",")]:
        loss0, s = train(eta, steps, window)
        lmax = torch.tensor([r["lmax"] for r in s])
        ldir = torch.tensor([r["ldir"] for r in s])
        print(f"{eta:4.1f} {loss0:6.3f} {s[0]['loss']:7.4f} {s[-1]['loss']:7.4f}"
              f" {lmax.median():13.2f} {ldir.median():13.2f} {100 * (lmax > 2).double().mean():3.0f}%"
              f" {mean(s, 'rot1'):10.1f} {mean(s, 'rot2'):11.1f} {mean(s, 'grad'):11.1f}")
```

```text
$ python3 -W ignore mlp_rotation.py 0.5,2,4,6,8
torch 2.16.0+cpu, params=195, last 300 of 2000 full-batch GD steps
 eta   L(0)  L(1700) L(1999)  med eta*lmax  med eta*ldir  >2   rot(t,t+1)  rot(t,t+2)  grad angle
 0.5  1.116  0.6507  0.6357          1.17          0.00   0%        0.0         0.0         0.1
 2.0  1.116  0.5627  0.5492          1.97          1.83  50%       71.9         0.1       177.2
 4.0  1.116  0.5437  0.5349          2.00          1.92  50%       66.8         0.0       176.6
 6.0  1.116  0.6681  0.6635          2.12          1.65 100%       62.4         0.0       179.1
 8.0  1.116  1.2201  1.2359          2.67          1.60 100%       80.2         3.1       178.3
```

How I read the table:

- **η = 0.5** is the quadratic regime. η·λmax ≈ 1.17, and both the eigenvector and the gradient direction are fixed (0.0° and 0.1°). This is where the paper says curvature information is stable enough to exploit.
- **η = 2 and 4** sit at the classic Edge of Stability. The median η·λmax is 1.97 and 2.00, half the steps are above 2, and consecutive gradients are nearly antiparallel (about 177°). The top eigenvector still turns 67° to 72° per step.
- **η = 6** stays above 2 at all 300 measured steps (median 2.12) while the loss still falls, from 0.6681 to 0.6635. Gradient directions are 179° apart and the eigenvector turns 62° per step.
- **η = 8** is too large. The loss is above its starting value and rising, so a high η·λmax by itself means nothing.

The rot(t, t+2) column matters most. It is essentially 0° whenever rot(t, t+1) is large. The top eigenvector is not wandering. It alternates between two nearly fixed directions in a period-2 orbit, which is the same structure as the two-example swap above. I have not shown that two specific examples drive it, only that the geometry looks the same. Also, my supercritical margin (2.12) is nowhere near the paper's 305. This is a toy that shows the shape of the effect, not its size.

The result is also sensitive to the data draw. In an earlier version of the script that drew different random labels, η = 2 and 4 stayed below 2 with about 0.1° rotation, and the alternation only appeared at η = 6 (median η·λmax 2.43, 81° rotation). The threshold moves, but the pattern holds in both runs: below it the eigenvector is fixed, and above it the eigenvector flips every step.

## What this means in practice

- **Don't use η·λmax alone as a stability alarm.** If you log sharpness through Lanczos or power iteration, log directional sharpness too. In the paper and in my MLP, directional sharpness stayed near or below 2 while η·λmax didn't.
- **Be wary of curvature estimated at one step and applied at the next.** The authors conjecture a dilemma for second-order optimizers. At small η the eigendirections are stable but small-η training is slow, and at large η the eigendirections change within a single step. Hessian projection, which assumes the sharp subspace stays put, failed in their runs. This is offered as a conjecture, not a proof that second-order methods can't win.
- **Keep learning-rate decay for now.** Their merging results argue against replacing it with checkpoint averaging.

## Limitations and what I did not reproduce

- None of the LLM experiments (130M, 27M, 520M models; Lanczos on full models) were rerun. All LLM numbers above are the paper's.
- The authors themselves say they have not shown that the logistic-regression mechanism is what drives rotation in LLMs, and that their analysis does not predict loss curves quantitatively.
- My MLP runs are single-seed, one architecture, random labels, and a 300-step window. They support "rotation grows with η and comes from period-2 alternation" in that setup only.
- I did not reproduce the noisy-quadratic rates (Theorem 1), the River/Valley projection runs, or the merging comparison.

## Takeaways

- On a quadratic, η·λmax > 2 means divergence. On a loss whose Hessian is a data-dependent mixture, it doesn't have to, because the sharp direction can move away before the instability builds up.
- Two logistic-regression examples at a 104.5° angle are enough to sustain arbitrarily large η·λmax for any fixed number of steps while halving the loss, with the top eigenvector turning 75.5° every step. The construction is exact but numerically delicate.
- The paper measures 79.2° average per-step rotation in full-batch training of a 27M LLM at η = 0.1. A 195-parameter MLP on a CPU shows the same qualitative pattern: no rotation at small η, period-2 flips past the Edge of Stability.

## References

- Chen, Wen, Wen, Shen, Lyu, Zhu. *The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization*, arXiv:2612.40275 (Dec 24, 2026): https://arxiv.org/abs/2612.40275
- Cohen et al. *Gradient Descent on Neural Networks Typically Occurs at the Edge of Stability*, ICLR 2021: https://arxiv.org/abs/2103.00065
- Damian, Nichani, Lee. *Self-Stabilization: The Implicit Bias of Gradient Descent at the Edge of Stability*, ICLR 2023: https://arxiv.org/abs/2209.15594
- Wu, Braverman, Lee. *Implicit Bias of Gradient Descent for Logistic Regression at the Edge of Stability*, NeurIPS 2023: https://arxiv.org/abs/2305.11788
- Wu, Bartlett, Telgarsky, Yu. *Large Stepsize Gradient Descent for Logistic Loss: Non-Monotonicity of the Loss Improves Optimization Efficiency*, COLT 2024: https://proceedings.mlr.press/v247/wu24b.html
- Wen et al. *Understanding Warmup-Stable-Decay Learning Rates: A River Valley Loss Landscape View*, ICLR 2025: https://openreview.net/forum?id=m51BgoqvbP
- PyTorch `torch.func.hessian`: https://docs.pytorch.org/docs/stable/generated/torch.func.hessian.html
- mpmath `findroot`: https://mpmath.org/doc/current/calculus/optimization.html
