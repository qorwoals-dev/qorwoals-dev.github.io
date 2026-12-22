---
title: "RoPE의 장거리 감쇠에는 바닥이 있다: 먼 토큰의 어텐션 점수는 0으로 사라지지 않고 약 1/√d 크기로 진동한다"
tags: [ml, transformers, positional-encoding, long-context]
english_post: /blog/rope-long-range-decay-floor-1-over-sqrt-d/
---

RoPE(Rotary Position Embedding)는 Llama, Qwen, Mistral, Gemma 같은 여러 오픈 LLM 계열이 쓰는 위치 인코딩입니다. 노트북이나 휴대폰에서 돌리는 모델 상당수에도 들어 있다는 뜻입니다. RoPE에 대해 자주 반복되는 설명이 하나 있습니다. 토큰 사이 거리가 멀어질수록 쿼리–키 점수가 "감쇠(decay)"하므로 먼 토큰은 덜 중요해진다는 것입니다. 이 주장은 원래 RoFormer 논문에서 나왔고, 컨텍스트 확장이나 긴 컨텍스트 어텐션을 생각하는 방식에 지금도 영향을 줍니다.

2026년 12월 21일 arXiv에 올라온 Or Zilberman, Saharon Rosset(텔아비브 대학교)의 논문 [On the Long-Range Decay of RoPE Inner Products](https://arxiv.org/abs/2612.34444)는 이 직관이 절반만 맞다고 주장합니다. 거리가 커져도 고정된 쿼리와 키의 RoPE 점수는 0으로 가지 않습니다. 0 주변에서 계속 진동하고, 그 전형적인 크기는 헤드 차원 d가 정합니다. 단위 노름 벡터라면 대략 1/√d입니다. 논문은 또 RoFormer가 감쇠의 근거로 든 상한(upper bound)이 거리에 따라 줄어들지 않고 오히려 d와 함께 커진다는 것도 보입니다.

핵심 결과는 CPU에서 10초 정도면 도는 짧은 NumPy 스크립트 두 개로 직접 확인했습니다.

## 배경: RoPE와 원래의 감쇠 논증

RoPE는 d차원 쿼리 q와 키 k를 좌표 두 개씩 d/2개의 쌍으로 나눕니다. 각 쌍을 복소수 하나로 보고, 토큰 위치에 비례하는 각도만큼 회전시킵니다. j번째 쌍의 주파수는 θ_j = base^(−2j/d)(j = 0 … d/2 − 1)이고, 원 논문에서는 base = 10,000입니다. 쿼리가 위치 m, 키가 위치 n에 있으면 어텐션 점수는 거리 Δ = m − n에만 의존합니다.

- S(Δ) = qᵀ R(Δ) k = Re Σ_j h_j · e^(iΔθ_j). 여기서 h_j = q̃_j · conj(k̃_j)이고, q̃_j와 k̃_j는 j번째 쌍으로 만든 복소수입니다.

Δ = 0이면 모든 회전이 항등 변환이므로 S(0) = qᵀk입니다. 문제는 Δ가 클 때 어떻게 되느냐입니다.

RoFormer(Su 외, arXiv:2104.09864)는 아벨 합(Abel summation)으로 이 질문에 답했습니다. 회전의 부분합을 S_j(Δ) = Σ_(c<j) e^(iΔθ_c)라고 쓰면(점수 S(Δ)와 달리 아래 첨자가 붙습니다), 점수는 다음과 같이 위로 묶입니다.

- |S(Δ)| ≤ max_j |h_(j+1) − h_j| · Σ_j |S_(j+1)(Δ)|.

RoFormer는 평균값 (1/(d/2)) Σ |S_j|를 상대 거리에 대해 그려서(Figure 2, 거리 약 250까지) 이 값이 줄어드는 것을 보여 줍니다. 그리고 이를 근거로 RoPE에 "long-term decay" 성질이 있으며, 이는 "means the inner-product will decay when the relative position increase"라고 적습니다.

## 논문이 증명하는 것

논증은 세 단계입니다.

**1. 회전 각도는 토러스를 고르게 채운다.** Δ가 크면 각도 벡터 (Δθ_0, Δθ_1, …) mod 2π는 균일한 무작위 점처럼 행동합니다. base가 10⁴이면 주파수들은 α = 10^(−8/d)의 거듭제곱이고, Lemma 2.2는 그중 처음 k = d / gcd(8, d)개가 유리수체 위에서 선형 독립이며 나머지는 모두 이들의 유리수 배임을 보입니다. d = 128이면 독립인 기본 주파수가 k = 16개입니다. 그러면 크로네커–바일(Kronecker–Weyl) 균등분포 정리에 따라 Δ가 1, 2, 3, …으로 커질 때 Δα mod 2π가 k차원 토러스를 균일하게 채웁니다(Theorem 2.1). 즉 넓은 거리 범위에 걸쳐 평균을 내는 것은 무작위 각도에 대해 평균을 내는 것과 같아집니다.

**2. 고정된 q, k에 대해 점수는 일정한 크기로 진동한다.** Δ를 {1, …, T}에서 균일하게 뽑고 T → ∞로 보내면, Theorem 3.1의 유도는 다음을 줍니다.

- S(Δ)의 평균 → 0,
- S(Δ)²의 평균 → ½ Σ_j |h_j|².

장거리 진동의 크기는 q와 k가 주파수 쌍들에 어떻게 퍼져 있는지에 달려 있고, 거리에 따라 줄어드는 항은 어디에도 없습니다.

**3. 전형적인 벡터라면 바닥은 Θ(1/√d)다.** q와 k를 단위 구면에서 균일하게 뽑으면, 장거리 평균 제곱의 기댓값은 q와 k가 독립일 때 1/d, q = k일 때 2/(d + 2)입니다(식 37). q = k가 최댓값이고, RMS로 보면 독립인 경우보다 약 √2배 큽니다. 원-핫 벡터는 전혀 다릅니다. q = k = e_i이면 주파수 쌍 하나만 살아 있으므로 d가 아무리 커도 진동은 Θ(1)로 남습니다.

논문은 RoFormer의 상한도 직접 분석합니다(Theorem 4.1). 각 부분합 |S_(j+1)(Δ)|의 평균 제곱은 그 부분합에 들어 있는 항의 개수로 수렴하므로, RoFormer Figure 2의 평균값은 √d 차수에 머뭅니다. 무작위 단위 벡터에서 max_j |h_(j+1) − h_j| = Ω(1/d)라는 결과와 합치면, Δ가 클 때 상한 전체는 Ω(√d)입니다. 헤드 차원과 함께 커지고 0에 가까워지지 않으므로 감쇠의 근거가 될 수 없습니다.

상수에 대한 메모: v1 PDF의 정리 서술 (14)는 장거리 2차 모멘트를 Σ|h_j|²로 적지만, 유도 과정((19)–(22))과 뒤의 식 (26)에는 ½이 붙어 있습니다. 원-핫 q = k 경우의 (16)도 값을 1로 적었는데, 각도에 대해 cos²을 평균하면 ½입니다. 아래 시뮬레이션은 ½이 붙은 쪽과 일치합니다. 다만 이 차이는 논문이 말하는 차수(order of magnitude)를 바꾸지 않습니다.

## NumPy로 확인하기

첫 번째 스크립트는 세 가지를 확인합니다. 복소수 합 공식이 교과서적인 "q 회전, k 회전, 내적" 구현과 같은 값을 내야 합니다. 고정된 한 쌍에 대해 먼 거리의 평균은 거의 0이고 평균 제곱은 ½ Σ |h_j|²와 맞아야 합니다. 그리고 무작위 단위 벡터를 많이 뽑았을 때 평균 제곱이 1/d와 2/(d + 2)에 맞아야 합니다.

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

출력 (Python 3.13.18, NumPy 2.5.3, CPU 2코어, 약 9초):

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

처음 두 줄은 이 공식이 명시적인 회전으로 구현한 RoPE와 같다는 것을 확인해 줍니다. 무작위 단위 벡터 하나를 자기 자신과 짝지으면 점수는 S(0) = 1에서 시작합니다. 백만 토큰 떨어진 곳에서는 평균이 0이 되지만 평균 제곱은 0.01336으로, ½ Σ|h_j|² 바닥값 0.01342와 0.5% 이내로 일치합니다. 몬테카를로 열은 d = 32, 128, 512 모두에서 샘플링 오차 범위 안에서 1/d와 2/(d + 2)에 맞습니다.

### 바닥은 어디서부터 시작될까?

논문의 결과는 Δ → ∞ 극한입니다. 실제 모델에서 중요한 것은 점수가 그 극한에 도달하는 거리입니다. 이것은 가장 느린 RoPE 주파수가 정합니다. θ_(d/2−1) = base^(−(d−2)/d)이고, Δ가 그 파장 2π/θ와 비슷해지기 전까지 저주파 쌍은 거의 회전하지 않습니다. 두 번째 스크립트는 q = k, d = 128에서 로그 간격의 거리 구간마다 S(Δ)의 평균과 RMS를 잽니다. RoFormer의 상한 항 (1/(d/2)) Σ |S_j|도 함께 계산합니다. base는 10,000과, Llama 3 보고서가 더 긴 컨텍스트를 지원하려고 채택했다고 밝힌 500,000 두 가지로 돌립니다.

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

출력:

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

이 표를 보면 두 논문 모두 각자의 거리 범위에서는 맞습니다.

- **짧은 거리에서는 감쇠가 실제로 있다.** base 10,000에서 벡터와 자기 자신 사이의 평균 점수는 거리 10 미만에서 0.78이던 것이 거리 100–1,000에서 0.26으로 떨어집니다. 같은 범위에서 RoFormer의 상한 항은 23에서 7로 줄어듭니다. RoFormer Figure 2가 보여 주는 구간이 바로 여기입니다.
- **긴 거리에서는 바닥에서 멈춘다.** 약 1,000 토큰부터는 평균이 0에 가깝지만 RMS는 0.12–0.13 근처에 머뭅니다. 마지막 줄에 출력된 극한값 √(2/(d + 2)) = 0.124와 맞습니다. RoFormer의 상한 항도 0을 향해 계속 내려가지 않고 약 4.8에서 평평해집니다.
- **base를 키우면 바닥이 아니라 전환 지점이 움직인다.** base 500,000에서는 가장 느린 파장이 약 256만 토큰입니다. 평균 점수는 1,000–10,000 토큰 구간에서 여전히 +0.31, 10,000–100,000 구간에서 +0.13입니다. 100,000 토큰부터 같은 바닥(약 0.12)에 도달합니다.
- **상한은 d와 함께 커진다.** 먼 거리에서 상한 항의 평균은 d = 64, 128, 256, 1024일 때 3.44, 4.78, 6.76, 13.33입니다. d가 두 배가 될 때마다 약 √2배씩 커지는데, 이것이 Theorem 4.1의 Ω(√d) 거동입니다.

base가 큰 경우의 결과는 논문이 다루는 실증 연구와 이어집니다. Barbero 외(arXiv:2410.06205)는 Gemma 7B를 분석해서, 모델이 가장 높은 주파수로 위치 기반 어텐션 패턴을 만들고 가장 낮은 주파수를 선호하며, 저주파는 의미(semantic) 정보를 나르는 데 쓰이는 것으로 보인다고 보고했습니다. 위 표는 저주파가 그런 역할을 할 수 있는 이유를 보여 줍니다. 모델이 실제로 보는 컨텍스트 길이 안에서는 저주파 쌍이 거의 회전하지 않으므로, qᵀk에서 그 부분은 거의 그대로 통과하고 감쇠하지 않습니다.

## 실무에서 의미하는 것

- **먼 토큰을 RoPE가 알아서 눌러 줄 거라고 기대하지 말 것.** Δ가 가장 느린 파장을 넘어서면 위치 인자는 먼 점수를 더 이상 아래로 밀지 않습니다. 대신 Σ|h_j|²가 정하는 폭으로 뒤섞을 뿐입니다. 크고 방향이 잘 맞는 키를 가진 먼 토큰은 여전히 높은 점수를 받을 수 있습니다. 모델이 먼 컨텍스트를 볼지 말지는 내장된 감쇠가 아니라 학습된 쿼리와 키가 결정합니다.
- **헤드 차원이 잡음 수준을 정한다.** 무작위 단위 벡터라면 원시 점수의 RMS 바닥은 1/√d와 √(2/(d + 2)) 사이입니다. 헤드가 클수록 정렬된 점수 1에 비해 바닥이 낮아집니다. 실제 모델의 어텐션 로짓에는 1/√d 온도와 학습된 노름도 들어가므로, 로짓 단위의 바닥은 모델마다 다릅니다.
- **컨텍스트 확장 기법도 바닥을 없애지는 못한다.** 논문 5장은 RoPE 각도를 재조정하는 Position Interpolation과 YaRN도 같은 Θ(1/√d) 장거리 거동을 유지한다고 주장합니다. 보간이 각도를 무한히 늘리는 극한에서는 Position Interpolation이 위치 인코딩이 아예 없는 NoPE가 된다는 것도 보이고, 그 경험적 이득의 일부가 이런 약화에서 올 수 있다고 제안합니다. 이는 저자들이 수식에서 끌어낸 해석이며, 논문은 학습된 모델로 이를 실험하지 않았습니다. 제 표가 더하는 구체적인 사실은 하나입니다. 각도를 재조정하면(base를 키우는 것처럼) 바닥이 시작되는 거리가 바뀝니다.
- **진짜 감쇠가 필요하면 명시적으로 넣을 것.** 결론부는 각도들이 유리수 위에서 독립인 RoPE 변형이라면 모두 같은 장거리 거동을 보인다고 지적합니다. 그리고 감쇠를 보장하는 방법으로 주파수별로 명시적인 지수 감쇠를 거는 방식, 예컨대 Sun 외의 length-extrapolatable Transformer(arXiv:2212.10554)를 꼽습니다.

## 한계와 주의점

- **q와 k에 대한 가정이 이상화되어 있다.** 대표 결과인 Θ(1/√d)는 q와 k가 단위 구면에서 균일하고, 서로 독립이거나 동일하다고 가정합니다. 학습된 쿼리와 키는 비등방적이고 특정 주파수 쌍에 에너지가 몰립니다. 그런 경우에는 일반식 ½ Σ|h_j|²를 써야 하며, 이 값은 1/d보다 훨씬 클 수도 작을 수도 있습니다.
- **극한은 거리에 대한 평균이다.** Δ를 {1, …, T}에서 균일하게 두고 T → ∞로 보냅니다. 따라서 결론은 넓은 거리 범위에 대한 평균에 관한 것이지 특정한 Δ 하나에 관한 것이 아닙니다. 실제 base에서 "넓은 범위"가 얼마나 긴지는 위 표가 보여 줍니다.
- **학습된 모델 실험은 없다.** 근거는 증명과 무작위 벡터 시뮬레이션입니다(Figure 1과 2는 최대 10⁶개의 거리, 최대 d = 4,096까지 사용). PI, YaRN, DoPE에 대한 논의는 해석이지 실험이 아닙니다. 시뮬레이션 점수가 가우시안처럼 보이기는 하지만, 저자들은 중심극한정리를 증명하지 않았다고 분명히 밝힙니다.
- **v1 본문은 주의해서 읽어야 한다.** 위에서 짚은 ½ 문제 외에도 증명에 오탈자가 있습니다. 주요 상수는 수치로 확인했지만 부록 7.1의 증명을 다시 유도하지는 않았습니다.

## 정리

- 고정된 q, k에 대한 RoPE 점수는 짧은 거리에서는 실제로 감쇠하지만, 긴 거리에서는 평균 제곱 ½ Σ_j |h_j|²로 0 주변을 진동합니다. 0으로 수렴하지 않습니다.
- 무작위 단위 벡터라면 그 바닥은 1/d(독립)에서 2/(d + 2)(동일) 사이이므로 RMS는 약 1/√d입니다. d = 128, q = k이면 RMS는 0.124로, 거리 0일 때 점수의 약 12%입니다.
- RoFormer의 상한은 긴 거리에서 감쇠하지 않고 √d처럼 커지므로, 애초에 장거리 감쇠의 근거가 아니었습니다.
- 바닥이 시작되는 거리는 가장 느린 RoPE 주파수가 정합니다. d = 128, base 10,000이면 파장이 약 54,000 토큰이고, base 500,000이면 약 260만 토큰입니다.
- 내 모델 config의 헤드 차원과 base를 두 번째 스크립트에 넣어 보면, 그 모델의 감쇠 구간이 어디서 끝나는지 확인할 수 있습니다.

## 참고 자료

- Zilberman, Rosset. *On the Long-Range Decay of RoPE Inner Products.* arXiv:2612.34444v1, 2026-12-21 제출 (stat.ML, cs.LG). https://arxiv.org/abs/2612.34444
- Su, Lu, Pan, Murtadha, Wen, Liu. *RoFormer: Enhanced Transformer with Rotary Position Embedding.* arXiv:2104.09864 (v5; 3.3절, 3.4.3절, Figure 2). https://arxiv.org/abs/2104.09864
- Barbero, Vitvitskyi, Perivolaropoulos, Pascanu, Veličković. *Round and Round We Go! What makes Rotary Positional Encodings useful?* arXiv:2410.06205. https://arxiv.org/abs/2410.06205
- Llama Team, AI @ Meta. *The Llama 3 Herd of Models* (RoPE base frequency 500,000, 3.2절). arXiv:2407.21783. https://arxiv.org/abs/2407.21783
- Sun et al. *A Length-Extrapolatable Transformer.* arXiv:2212.10554. https://arxiv.org/abs/2212.10554
