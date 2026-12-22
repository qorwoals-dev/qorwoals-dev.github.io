---
title: "RoPE's long-range decay has a floor: far-away attention scores oscillate at about 1/√d instead of fading to zero"
tags: [ml, transformers, positional-encoding, long-context]
---

Rotary Position Embedding (RoPE) is the positional encoding used by many open LLM families, including Llama, Qwen, Mistral and Gemma, so it is also inside many of the models you can run on a laptop or phone. One property is often repeated about it: the query–key score "decays" as tokens get farther apart, so distant tokens matter less. That claim goes back to the original RoFormer paper, and it shapes how people think about context extension and long-context attention.

A paper posted to arXiv on December 21, 2026, [On the Long-Range Decay of RoPE Inner Products](https://arxiv.org/abs/2612.34444) by Or Zilberman and Saharon Rosset (Tel Aviv University), argues that this intuition is only half true. As the distance grows, the RoPE score of a fixed query and key does not go to zero. It keeps oscillating around zero, and its typical size is set by the head dimension d, roughly 1/√d for unit-norm vectors. The paper also shows that the upper bound RoFormer used to argue for decay does not shrink with distance and grows with d.

I checked the main results with two short NumPy scripts that run in about ten seconds on a CPU.

## Background: RoPE and the original decay argument

RoPE splits a d-dimensional query q and key k into d/2 pairs of coordinates. Each pair is treated as a complex number and rotated by an angle proportional to the token's position. Pair j uses the frequency θ_j = base^(−2j/d) for j = 0 … d/2 − 1, with base = 10,000 in the original paper. If the query sits at position m and the key at position n, the attention score depends only on the distance Δ = m − n:

- S(Δ) = qᵀ R(Δ) k = Re Σ_j h_j · e^(iΔθ_j), where h_j = q̃_j · conj(k̃_j) and q̃_j, k̃_j are the complex numbers formed by pair j.

At Δ = 0 every rotation is the identity, so S(0) = qᵀk. The open question is what happens for large Δ.

RoFormer (Su et al., arXiv:2104.09864) answered with an Abel summation. Writing S_j(Δ) = Σ_(c<j) e^(iΔθ_c) for the partial sums of the rotations (subscripted, unlike the score S(Δ)), the score is bounded by

- |S(Δ)| ≤ max_j |h_(j+1) − h_j| · Σ_j |S_(j+1)(Δ)|.

RoFormer then plots the average (1/(d/2)) Σ |S_j| against relative distance (their Figure 2, for distances up to about 250) and observes that it decays. From this it states that RoPE has a "long-term decay" property, which "means the inner-product will decay when the relative position increase".

## What the paper proves

The argument has three steps.

**1. The rotation angles fill a torus.** For large Δ, the vector of angles (Δθ_0, Δθ_1, …) mod 2π behaves like a uniformly random point. With base 10⁴, the frequencies are powers of α = 10^(−8/d), and Lemma 2.2 shows that the first k = d / gcd(8, d) of them are linearly independent over the rationals; all others are rational multiples of these. For d = 128 that gives k = 16 independent base frequencies. The Kronecker–Weyl equidistribution theorem then says that Δα mod 2π fills the k-dimensional torus uniformly as Δ runs over 1, 2, 3, … (Theorem 2.1). So averaging over a long range of distances behaves like averaging over random angles.

**2. For any fixed q and k, the score oscillates with a fixed size.** Averaging over Δ uniformly in {1, …, T} with T → ∞, the derivation in Theorem 3.1 gives

- mean of S(Δ) → 0,
- mean of S(Δ)² → ½ Σ_j |h_j|².

The size of the long-range oscillation depends on how q and k spread over the frequency pairs, and nothing in it shrinks with distance.

**3. For typical vectors the floor is Θ(1/√d).** Taking q and k uniformly random on the unit sphere, the paper computes the expected long-range mean square: 1/d when q and k are independent, and 2/(d + 2) when q = k (equation 37). The case q = k is the maximum, and it is about √2 larger in RMS than the independent case. One-hot vectors behave very differently: for q = k = e_i only a single frequency pair is active, and the oscillation stays Θ(1) no matter how large d is.

The paper also analyses RoFormer's bound directly (Theorem 4.1). The mean square of each partial sum |S_(j+1)(Δ)| tends to the number of terms it contains, so the averaged quantity in RoFormer's Figure 2 stays at order √d. Combined with max_j |h_(j+1) − h_j| = Ω(1/d) for random unit vectors, the bound as a whole is Ω(√d) for large Δ. It grows with the head dimension and never approaches zero, so it cannot certify decay.

A note on constants: in the v1 PDF, the theorem statement (14) writes the long-range second moment as Σ|h_j|², while the derivation ((19)–(22)) and the later formula (26) carry the factor ½. The one-hot q = k value in (16) is likewise listed as 1, where averaging cos² over the angles gives ½. My simulation below matches the version with ½. None of this changes the orders of magnitude the paper reports.

## Checking it in NumPy

The first script checks three things. The complex-sum formula must agree with the textbook "rotate q, rotate k, take the dot product" implementation. For one fixed pair, the far-field mean must be about zero and the mean square must match ½ Σ |h_j|². And over many random unit vectors, the mean square must match 1/d and 2/(d + 2).

```python
# Python 3.13, NumPy 2.5.3 (CPU only)
import numpy as np

def thetas(d, base=10_000.0):
    # theta_j = base^(-2j/d), j = 0 .. d/2-1  (RoFormer / Llama convention)
    return base ** (-2.0 * np.arange(d // 2) / d)

def h_pairs(q, k):
    # h_j = q_pair_j * conj(k_pair_j), pairs = (x[2j], x[2j+1])
    return (q[0::2] + 1j * q[1::2]) * np.conj(k[0::2] + 1j * k[1::2])

def rope_score(q, k, deltas, base=10_000.0):
    # S(delta) = Re sum_j h_j exp(i * delta * theta_j)  ==  q^T R(delta) k
    th = thetas(len(q), base)
    h = h_pairs(q, k)
    return (np.exp(1j * np.outer(deltas, th)) @ h).real

def rotate(x, pos, base=10_000.0):
    # explicit 2x2 rotations of each (x[2j], x[2j+1]) pair by pos * theta_j
    th = thetas(len(x), base) * pos
    c, s = np.cos(th), np.sin(th)
    out = np.empty_like(x)
    out[0::2] = c * x[0::2] - s * x[1::2]
    out[1::2] = s * x[0::2] + c * x[1::2]
    return out

rng = np.random.default_rng(0)
unit = lambda v: v / np.linalg.norm(v)

# 1) The complex-sum form equals "rotate q at position m, rotate k at n, dot".
d = 128
q, k = unit(rng.standard_normal(d)), unit(rng.standard_normal(d))
m, n = 70_000, 12_345
direct = rotate(q, m) @ rotate(k, n)
print("rotate-then-dot :", round(float(direct), 12))
print("complex-sum form:", round(float(rope_score(q, k, [m - n])[0]), 12))

# 2) One fixed (q, k): far away, the mean goes to 0 but the mean square
#    goes to 0.5 * sum |h_j|^2, not to 0.
far = np.arange(10**6, 2 * 10**6)
for name, (a, b) in {"q = k  ": (q, q), "q, k independent": (q, k)}.items():
    s = rope_score(a, b, far)
    floor = 0.5 * np.sum(np.abs(h_pairs(a, b)) ** 2)
    print(f"{name}: S(0)={a @ b:+.4f}  far mean={s.mean():+.5f}  "
          f"far mean-square={np.mean(s**2):.6f}  0.5*sum|h|^2={floor:.6f}")

# 3) Random unit vectors, many pairs: theory says 1/d (independent)
#    and 2/(d+2) (q = k).
print(" d     E[S^2] indep  1/d       E[S^2] q=k  2/(d+2)")
for d in (32, 128, 512):
    pairs, ms_ind, ms_eq = 400, [], []
    for _ in range(pairs):
        q, k = unit(rng.standard_normal(d)), unit(rng.standard_normal(d))
        dl = rng.integers(10**6, 10**7, size=50)
        ms_ind.append(np.mean(rope_score(q, k, dl) ** 2))
        ms_eq.append(np.mean(rope_score(q, q, dl) ** 2))
    print(f"{d:4d}  {np.mean(ms_ind):.6f}      {1/d:.6f}  "
          f"{np.mean(ms_eq):.6f}    {2/(d+2):.6f}")
```

Output (Python 3.13.18, NumPy 2.5.3, 2 CPU cores, about 9 s):

```text
rotate-then-dot : 0.02809887935
complex-sum form: 0.02809887935
q = k  : S(0)=+1.0000  far mean=-0.00011  far mean-square=0.013359  0.5*sum|h|^2=0.013424
q, k independent: S(0)=+0.0027  far mean=+0.00052  far mean-square=0.008060  0.5*sum|h|^2=0.008077
 d     E[S^2] indep  1/d       E[S^2] q=k  2/(d+2)
  32  0.031583      0.031250  0.058406    0.058824
 128  0.007891      0.007812  0.015421    0.015385
 512  0.001961      0.001953  0.003895    0.003891
```

The first two lines confirm that the formula is RoPE as implemented with explicit rotations. For a single random unit vector paired with itself, the score starts at S(0) = 1. A million tokens later it averages to zero but has a mean square of 0.01336, within 0.5% of the ½ Σ|h_j|² floor of 0.01342. The Monte Carlo columns land on 1/d and 2/(d + 2) to within sampling noise for d = 32, 128 and 512.

### Where does the floor start?

The paper's results are limits as Δ → ∞. In a real model what matters is the distance at which the score reaches that limit. The slowest RoPE frequency answers this: θ_(d/2−1) = base^(−(d−2)/d), and until Δ is comparable to its wavelength 2π/θ, the low-frequency pairs have barely rotated. The second script measures, for q = k and d = 128, the mean and RMS of S(Δ) in log-spaced distance windows. It also computes RoFormer's averaged bound term (1/(d/2)) Σ |S_j|. It does this for base 10,000 and for base 500,000, the value the Llama 3 report says it adopted to support longer contexts.

```python
# Python 3.13, NumPy 2.5.3 (CPU only)
import numpy as np

def thetas(d, base):
    return base ** (-2.0 * np.arange(d // 2) / d)

def h_pairs(q, k):
    return (q[0::2] + 1j * q[1::2]) * np.conj(k[0::2] + 1j * k[1::2])

rng = np.random.default_rng(1)
d, n_vec, n_delta = 128, 200, 2000
Q = rng.standard_normal((n_vec, d))
Q /= np.linalg.norm(Q, axis=1, keepdims=True)
H = np.stack([h_pairs(q, q) for q in Q])          # q = k, so S(0) = 1
windows = [(1, 10), (10, 100), (100, 10**3), (10**3, 10**4),
           (10**4, 10**5), (10**5, 10**6), (10**6, 10**7)]

for base in (10_000.0, 500_000.0):
    th = thetas(d, base)
    print(f"base={base:,.0f}  slowest wavelength = {2*np.pi/th[-1]:,.0f} tokens")
    print("  delta window       mean S   RMS S    Su bound/(d/2)")
    for lo, hi in windows:
        dl = rng.integers(lo, hi, size=n_delta)
        E = np.exp(1j * np.outer(dl, th))                 # (n_delta, d/2)
        S = (E @ H.T).real                                 # (n_delta, n_vec)
        partial = np.abs(np.cumsum(E, axis=1))             # |S_1| .. |S_{d/2}|
        su = partial.mean(axis=1).mean()                   # RoFormer Fig. 2 quantity
        print(f"  [{lo:>9,}, {hi:>10,})  {S.mean():+.4f}  {np.sqrt(np.mean(S**2)):.4f}"
              f"   {su:6.2f}")
print(f"theory for delta -> inf: mean 0, RMS sqrt(2/(d+2)) = {np.sqrt(2/(d+2)):.4f}")

# Su et al.'s averaged bound term far away, for growing head size d
print(" d     mean |S_j| over j at delta in [1e6, 1e7)")
for dd in (64, 128, 256, 1024):
    dl = rng.integers(10**6, 10**7, size=n_delta)
    E = np.exp(1j * np.outer(dl, thetas(dd, 10_000.0)))
    print(f"{dd:5d}  {np.abs(np.cumsum(E, axis=1)).mean():.2f}")
```

Output:

```text
base=10,000  slowest wavelength = 54,410 tokens
  delta window       mean S   RMS S    Su bound/(d/2)
  [        1,         10)  +0.7822  0.7893    23.12
  [       10,        100)  +0.5096  0.5207    12.04
  [      100,      1,000)  +0.2649  0.2916     6.68
  [    1,000,     10,000)  +0.0255  0.1289     4.82
  [   10,000,    100,000)  -0.0060  0.1218     4.78
  [  100,000,  1,000,000)  +0.0023  0.1259     4.82
  [1,000,000, 10,000,000)  -0.0015  0.1242     4.69
base=500,000  slowest wavelength = 2,559,196 tokens
  delta window       mean S   RMS S    Su bound/(d/2)
  [        1,         10)  +0.8458  0.8495    24.99
  [       10,        100)  +0.6547  0.6611    16.26
  [      100,      1,000)  +0.4798  0.4912    10.46
  [    1,000,     10,000)  +0.3083  0.3298     6.91
  [   10,000,    100,000)  +0.1313  0.1795     5.14
  [  100,000,  1,000,000)  -0.0213  0.1220     4.72
  [1,000,000, 10,000,000)  +0.0021  0.1238     4.75
theory for delta -> inf: mean 0, RMS sqrt(2/(d+2)) = 0.1240
 d     mean |S_j| over j at delta in [1e6, 1e7)
   64  3.44
  128  4.78
  256  6.76
 1024  13.33
```

The table shows both papers are right, each in its own range of distances.

- **Short range: decay is real.** With base 10,000, the average score of a vector with itself falls from 0.78 at distances below 10 to 0.26 at distances of 100–1,000. RoFormer's bound term falls from 23 to 7 over the same range. This is the regime RoFormer's Figure 2 shows.
- **Long range: it stops at a floor.** From about 1,000 tokens on, the mean is close to zero but the RMS stays near 0.12–0.13. That matches the limit √(2/(d + 2)) = 0.124 printed in the last line. RoFormer's bound term flattens at about 4.8 instead of continuing toward zero.
- **A larger base moves the transition, not the floor.** With base 500,000, the slowest wavelength is about 2.56 million tokens. The mean score is still +0.31 at 1,000–10,000 tokens and +0.13 at 10,000–100,000. From 100,000 tokens on it reaches the same floor of about 0.12.
- **The bound grows with d.** Far away, the averaged bound term is 3.44, 4.78, 6.76 and 13.33 for d = 64, 128, 256 and 1024. Each doubling of d multiplies it by about √2, which is the Ω(√d) behaviour of Theorem 4.1.

The large-base row connects to an empirical study the paper discusses. Barbero et al. (arXiv:2410.06205) analysed Gemma 7B and found it builds positional attention patterns with the highest frequencies and prefers the lowest frequencies, which they suspect carry semantic information. The table shows why low frequencies can do that. Within the context lengths a model actually sees, they hardly rotate, so their part of qᵀk passes through almost unchanged and does not decay.

## What it means in practice

- **Don't rely on RoPE to suppress far-away tokens.** Once Δ is past the slowest wavelength, the positional factor no longer pushes far scores down. It scrambles them, with a spread set by Σ|h_j|². A far token with a large, well-aligned key can still score high. Whether a model attends to distant context is decided by the learned queries and keys, not by a built-in decay.
- **Head dimension sets the noise level.** For random unit vectors, the RMS floor of the raw score is between 1/√d and √(2/(d + 2)). Larger heads give a smaller floor relative to an aligned score of 1. Attention logits in real models also include a 1/√d temperature and learned norms, so the floor in logit units depends on the model.
- **Context-extension tricks don't remove the floor.** Section 5 of the paper argues that Position Interpolation and YaRN, which rescale the RoPE angles, keep the same Θ(1/√d) long-range behaviour. In the limit where interpolation stretches the angles infinitely, the paper shows Position Interpolation turns into no positional encoding at all (NoPE), and it suggests part of its empirical gain may come from that weakening. Those readings are the authors' arguments from the formulas; the paper does not run any trained model to test them. My table adds one concrete point: rescaling the angles (like raising the base) changes the distance at which the floor begins.
- **If you need real decay, add it explicitly.** The conclusion notes that any RoPE variant whose angles are rationally independent has the same long-range behaviour. It points to formulations with explicit exponential decay per frequency, such as the length-extrapolatable Transformer of Sun et al. (arXiv:2212.10554), as the way to get guaranteed decay.

## Limitations and caveats

- **The model of q and k is idealized.** The headline Θ(1/√d) results assume q and k are uniform on the unit sphere, either independent or identical. Trained queries and keys are anisotropic and concentrate energy in particular frequency pairs. For those, the general formula ½ Σ|h_j|² is the result to use, and it can be much larger or smaller than 1/d.
- **The limit averages over distance.** Δ is modelled as uniform on {1, …, T} with T → ∞. Statements are about averages over large ranges of distance, not about any single Δ, and the table above shows how long "large" is with real bases.
- **No trained models are tested.** The evidence is proofs plus simulations with random vectors (Figures 1 and 2 use up to 10⁶ distances and d up to 4,096). The discussion of PI, YaRN and DoPE is interpretation, not experiment. The authors say outright that they do not prove a central limit theorem, although the simulated scores look Gaussian.
- **The v1 text needs care.** Besides the factor ½ noted above, the proofs contain typos. I checked the main constants numerically but did not re-derive the Appendix 7.1 proof.

## Takeaways

- RoPE's score for fixed q and k does decay at short range, but at long range it oscillates around zero with mean square ½ Σ_j |h_j|². It never converges to zero.
- For random unit vectors, that floor is 1/d (independent) to 2/(d + 2) (identical), so RMS is about 1/√d. For d = 128 and q = k, the RMS is 0.124, about 12% of the score at distance 0.
- RoFormer's upper bound does not decay at long range and grows like √d, so it was never evidence for decay at long distances.
- The distance where the floor starts is set by the slowest RoPE frequency. That is about 54,000 tokens of wavelength for d = 128 with base 10,000, and about 2.6 million with base 500,000.
- Plug the head dimension and base from your model's config into the second script to see where its decay regime ends.

## References

- Zilberman, Rosset. *On the Long-Range Decay of RoPE Inner Products.* arXiv:2612.34444v1, submitted 2026-12-21 (stat.ML, cs.LG). https://arxiv.org/abs/2612.34444
- Su, Lu, Pan, Murtadha, Wen, Liu. *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864 (v5; Section 3.3 and 3.4.3, Figure 2). https://arxiv.org/abs/2104.09864
- Barbero, Vitvitskyi, Perivolaropoulos, Pascanu, Veličković. *Round and Round We Go! What makes Rotary Positional Encodings useful?* arXiv:2410.06205. https://arxiv.org/abs/2410.06205
- Llama Team, AI @ Meta. *The Llama 3 Herd of Models* (RoPE base frequency 500,000, Section 3.2). arXiv:2407.21783. https://arxiv.org/abs/2407.21783
- Sun et al. *A Length-Extrapolatable Transformer.* arXiv:2212.10554. https://arxiv.org/abs/2212.10554
