---
title: "Hessian 회전: η·λmax가 2를 한참 넘어도 경사하강법이 발산하지 않는 이유"
tags: [ml, optimization, edge-of-stability, llm-training]
english_post: /blog/hessian-rotation-supercritical-sharpness-large-step-gd/
---

최적화 수업에서는 늘 같은 규칙을 배웁니다. 이차(quadratic) 손실에서 학습률 η로 경사하강법(GD)을 돌릴 때, η와 Hessian 최대 고유값의 곱(η·λmax)이 2를 넘으면 발산한다는 규칙입니다. Edge of Stability 연구는 신경망에서 이 규칙을 조금 누그러뜨렸지만, 그래도 η·λmax가 2 *근처*를 맴돈다는 그림은 유지했습니다. 2026년 12월 24일 arXiv에 올라온 *The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization*(Chen, Wen, Wen, Shen, Lyu, Zhu; Tsinghua, ByteDance Seed, Stanford)은 full-batch LLM 학습에서 η·λmax 중앙값이 약 305인데도 loss가 계속 내려간다고 보고합니다. 그리고 그 이유를 데이터 두 개짜리 logistic regression으로 설명하는데, 여기서는 가장 가파른 곡률 방향이 매 스텝 약 75°씩 뒤집힙니다.

이 글에서는 그 설명을 따라가면서 장난감 모델을 vCPU 2개짜리 머신에서 다시 돌려 봅니다. 논문의 예제를 그대로 재현하고, 존재 증명(Theorem 3)을 수치적으로 직접 구성하고, 마지막으로 작은 MLP로 제가 따로 실험한 결과를 붙입니다. 논문의 LLM 결과는 인용만 했고 재현하지 않았습니다. 논문 수치와 제 수치는 끝까지 구분해서 적습니다.

## 배경: 이차 모델이 예측하는 것

이차 손실 L(θ) = ½ (θ − θ*)ᵀ H (θ − θ*)에서 GD 한 스텝은 H의 각 고유벡터 방향 오차에 (1 − η·λi)를 곱합니다. 최상위 고유벡터 방향 성분은 η·λmax < 2이면 줄어들고, 정확히 2이면 영원히 진동하고, 2보다 크면 기하급수적으로 커집니다. H가 변하지 않으니 2를 넘으면 결국 터집니다.

신경망에서는 "H가 고정"이라는 가정이 깨집니다. Cohen et al.(2021)은 **Edge of Stability**를 관찰했습니다. full-batch GD에서 sharpness가 커지다가 η·λmax가 약 2에 닿으면 그 근처에서 요동하고, loss는 단조롭지는 않지만 계속 내려갑니다. Damian et al.(2023)은 이를 *self-stabilization*으로 설명했습니다. 어느 쪽이든 η·λmax는 2 근처에 머뭅니다.

논문은 두 번째 지표로 gradient 방향의 **directional sharpness**도 씁니다.

```text
eta * lambda_dir = eta * (g^T H g) / (g^T g),   g = grad L(theta)
```

GD 스텝이 실제로 겪는 곡률이 바로 이 값입니다.

## 논문이 보고한 내용 (논문 수치)

논문은 이차 모델의 직관이 LLM 학습에서 길잡이가 되지 못하는 지점 네 가지를 꼽습니다.

1. **η·λmax ≫ 2인데 발산하지 않는다.** 고정된 1,024개 시퀀스로 full-batch GD 학습한 130M Llama 계열 모델에서 η·λmax 중앙값이 η = 0.4일 때 약 35, η = 0.8일 때 약 305이고 최댓값은 5,000을 넘습니다. 그래도 loss는 크게 떨어집니다. directional sharpness η·λdir은 두 실행 모두에서 2 근처를 오갑니다. 더 작은 27M 실험에서도 η·λmax 약 3~11 범위에서 같은 차이가 나타납니다.
2. **Hessian projection으로 잔잔한 "river"만 따로 떼어낼 수 없다.** 매 업데이트에서 최상위 Hessian 고유방향을 빼면("River Mode") 130M speedrun의 loss가 30 가까이 치솟습니다. Adam baseline은 같은 시점에 약 2.34입니다. full-batch 27M 설정에서는 스파이크가 나거나(η = 0.1) 아무 가속도 없습니다(η = 0.04). 다음 고유값이 커지면서 directional sharpness가 다시 2로 돌아오기 때문입니다.
3. **가장 가파른 방향으로는 얻을 게 거의 없다.** 130M speedrun에서 최상위 고유벡터 방향으로 움직였을 때 loss 감소는 평균 3.67 × 10⁻⁶으로, gradient 방향 감소량(3.14 × 10⁻³)의 0.12%에 불과합니다.
4. **체크포인트 병합은 학습률 감쇠를 대신하지 못한다.** 저자들은 noisy quadratic에서 균일 평균이 T⁻¹로 수렴하고, linear decay와 WSD는 T^(−1/2), cosine은 T^(−2/3)로 수렴함을 증명합니다. 그런데 520M speedrun에서는 1,000 스텝짜리 linear decay(loss 1.8961)조차 시도한 모든 병합보다 낫습니다. 병합 중 최고 결과는 1.9141입니다.

논문 제목이 나온 측정은 이것입니다. 27M 모델 full-batch GD에서 최상위 Hessian 고유벡터가 η = 0.1일 때 스텝당 평균 **79.2°**, η = 0.04일 때 62.6° 회전합니다. η ≤ 0.01에서는 거의 움직이지 않습니다. 130M Adam speedrun에서는 40.6°입니다. 회전은 Hessian과 Gauss–Newton 행렬 모두의 top-32 고유공간에서도 이어집니다.

## 메커니즘: 두 예제가 번갈아 주도한다

margin이 mi = yi·xiᵀθ인 예제 xi에 대한 logistic loss의 Hessian은 다음과 같습니다.

```text
H = (1/n) * sum_i  q_i (1 - q_i) x_i x_i^T,    q_i = sigmoid(-m_i)
```

각 예제는 q(1 − q)로 가중된 rank-1 항을 하나씩 더합니다. 이 가중치는 margin이 가장 작은 예제에서 가장 크고, margin이 커지면 지수적으로 줄어듭니다. 그러니 Hessian은 θ에 따라 가중치가 바뀌는 *혼합*이고, 최상위 고유벡터는 그 순간 가장 어려운 예제를 가리킵니다.

Theorem 3는 단위 벡터 두 개 x1 = (√(3/8), √(5/8)), x2 = (√(3/8), −√(5/8))를 쓰고, 둘 다 레이블은 +1입니다. 두 벡터는 둔각을 이루고(x1·x2 = −1/4), 그래서 한쪽 margin을 올리는 스텝은 다른 쪽 margin을 내립니다. 학습률이 크면 한 스텝 만에 어려운 예제의 margin이 아주 커지고, 쉬웠던 예제는 작은 margin으로 끌려 내려옵니다. 두 예제의 역할이 바뀌면 Hessian을 지배하는 rank-1 항이 x1x1ᵀ에서 x2x2ᵀ로 넘어가고, 최상위 고유벡터는 arccos(1/4) ≈ 75.52°만큼 돌아갑니다.

정리의 내용은 이렇습니다. 임의의 horizon T와 임계값 K > 2에 대해, η가 충분히 크고 θ0를 적절히 고르면 t = 0…T의 모든 스텝에서 η·λmax > K이고, 횡방향 좌표의 부호가 매 스텝 바뀌고, 매 스텝 회전이 75°를 넘으며, L(θT) < ½·L(θ0)입니다.

## 재현 1: 논문 Figure 12 예제

논문 Figure 12는 η = 84, θ0 = (4, −3)을 쓰고, 연속한 두 고유방향 사이의 회전을 75.40°로 표시합니다. 아래 스크립트는 순수 NumPy입니다. 이 글의 모든 실행 환경은 Python 3.13.18, NumPy 2.5.3, mpmath 1.3.0, PyTorch 2.16.0+cpu, vCPU 2개 머신입니다.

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

스텝 1→2의 회전 75.40°가 그림과 일치하고, 극한값 arccos(1/4) = 75.52°는 식 (33)과 일치합니다. 처음 두 스텝에서 η·λmax는 약 10.5이고, 횡방향 좌표 w̄의 부호가 바뀌며(−3.00 → 12.69 → −2.99), 그 뒤로는 두 margin이 모두 커져서 loss가 사실상 0이 됩니다. 이 예제가 보여 주는 건 두 번의 교차까지이고, 긴 supercritical 구간은 아직 아닙니다.

## 재현 2: Theorem 3의 궤적 직접 만들기

부록 B의 증명은 θ0를 직접 찾지 않습니다. margin 수열 전체를 미지수로 두고, 정확한 GD margin 업데이트를 2T개의 방정식(B.2)으로 씁니다. 경계 조건 두 개 p0 = (1/4)^T, pT = (1/4)^(T+1)을 고정하고(p는 active 예제의 gradient 가중치), ε = 2/η → 0에서 이 시스템이 명시적인 해(B.5)를 갖는 선형 시스템이 된다는 걸 보입니다. 그다음 음함수 정리로 이 해를 유한한 η까지 끌어올립니다. 저는 같은 절차를 수치적으로 따라갔습니다. 극한 해에서 시작하는 Newton 방법으로 풀고, 80자리 정밀도 산술을 쓰고, 그렇게 얻은 θ0에서 평범한 GD를 돌렸습니다.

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

정리에 적힌 내용이 모두 나타납니다. η·λmax는 모든 스텝에서 2를 크게 넘고(T = 3에서 77~956, T = 5에서 최대 약 94,000), 어려운 예제가 번갈아 바뀌며(m1 < m2, 다음엔 m1 > m2, …), 회전은 매번 75.522°입니다. 끝점 loss 비율은 T = 3에서 0.248527, T = 5에서 0.249908입니다. 이는 증명의 극한값 −log(1 − c^(T+1)) / −log(1 − c^T)(c = 1/4)와 여섯 자리까지 같습니다(직접 계산하면 0.248527, 0.249908).

정리가 허용하지만 대충 읽으면 놓치기 쉬운 점이 두 가지 있습니다.

- **loss가 단조롭게 줄지 않습니다.** T = 3에서 loss는 0.0079에서 0.149까지 올라갔다가 0.0020으로 떨어집니다. "loss를 절반 넘게 줄인다"는 끝점 기준의 진술이고, Theorem 2의 비단조 Edge-of-Stability 단계와 맞아떨어집니다.
- **궤적이 칼날 위에 있습니다.** 같은 θ0를 float64로 다시 돌리면 T = 3에서는 80자리 결과를 그대로 따라가지만, T = 5에서는 마지막 스텝 margin이 +8.32가 아니라 −5.49가 됩니다. 매번 역할이 바뀔 때마다 수만 단위의 margin이 한 자릿수로 상쇄되는데, float64로는 이 상쇄를 감당하지 못합니다. Theorem 3는 아주 큰 η(여기서는 10⁴, 10⁶)와 정확한 산술을 전제로 한 존재 결과이지, 학습 레시피가 아닙니다.

## 재현 3: full-batch GD로 학습한 작은 MLP (직접 실험)

회전 패턴이 두 점짜리 모델 밖에서도 나타나는지 보려고, 파라미터 195개짜리 tanh MLP(8 → 16 → 3)를 랜덤 레이블이 붙은 가우시안 점 512개에 대해 cross-entropy와 full-batch GD로 학습했습니다. 2,000 스텝 중 마지막 300 스텝마다 `torch.func.hessian`으로 정확한 Hessian을 계산합니다. PyTorch 2.16에서는 이 호출이 `torch/_decomp` 내부에서 `torch.jit.script` 관련 `FutureWarning`을 출력해서 `-W ignore`로 실행했습니다.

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

표는 이렇게 읽었습니다.

- **η = 0.5**는 이차 모델 영역입니다. η·λmax ≈ 1.17이고, 고유벡터와 gradient 방향이 모두 고정돼 있습니다(0.0°, 0.1°). 논문이 곡률 정보를 활용할 만큼 안정적이라고 말하는 구간입니다.
- **η = 2와 4**는 전형적인 Edge of Stability입니다. η·λmax 중앙값이 1.97, 2.00이고, 스텝의 절반이 2를 넘고, 연속한 gradient가 거의 반대 방향(약 177°)입니다. 그런데도 최상위 고유벡터는 스텝마다 67°~72° 돌아갑니다.
- **η = 6**은 측정한 300 스텝 내내 2를 넘는데(중앙값 2.12) loss는 0.6681에서 0.6635로 계속 내려갑니다. gradient 방향은 179° 벌어지고, 고유벡터는 스텝마다 62° 회전합니다.
- **η = 8**은 너무 큽니다. loss가 시작값보다 높고 계속 오릅니다. η·λmax가 크다는 사실만으로는 아무것도 말해 주지 않습니다.

가장 중요한 건 rot(t, t+2) 열입니다. rot(t, t+1)이 클 때 이 값은 사실상 0°입니다. 최상위 고유벡터가 아무 데로나 떠도는 게 아니라, 거의 고정된 두 방향 사이를 주기 2로 오가고 있다는 뜻입니다. 앞에서 본 두 예제의 역할 교대와 같은 구조입니다. 다만 특정한 두 예제가 이 현상을 일으킨다는 것까지 보인 건 아니고, 기하 구조가 닮았다는 것만 확인했습니다. 또 제 실험에서 2를 넘는 정도(2.12)는 논문의 305와 비교도 안 됩니다. 효과의 크기가 아니라 모양을 보여 주는 장난감 실험입니다.

결과는 데이터 샘플링에도 민감합니다. 랜덤 레이블을 다르게 뽑던 이전 버전 스크립트에서는 η = 2, 4가 2 아래에 머물며 회전도 약 0.1°였고, 교대 현상은 η = 6에서야 나타났습니다(η·λmax 중앙값 2.43, 회전 81°). 임계 학습률은 달라졌지만 두 실행 모두 패턴은 같았습니다. 임계값 아래에서는 고유벡터가 고정돼 있고, 위에서는 매 스텝 뒤집힙니다.

## 실무에서의 의미

- **η·λmax 하나만 안정성 경보로 쓰지 마세요.** Lanczos나 power iteration으로 sharpness를 기록한다면 directional sharpness도 같이 기록하세요. 논문과 제 MLP 모두에서 η·λmax는 2를 넘었지만 directional sharpness는 2 근처나 그 아래에 머물렀습니다.
- **한 스텝에서 추정한 곡률을 다음 스텝에 적용하는 방식은 조심하세요.** 저자들은 2차 최적화기에 딜레마가 있다고 추측합니다. 작은 η에서는 고유방향이 안정적이지만 학습이 느리고, 큰 η에서는 고유방향이 한 스텝 안에 바뀝니다. sharp 부분공간이 제자리에 있다고 가정하는 Hessian projection은 그들의 실험에서 실패했습니다. 다만 이건 추측이지, 2차 방법이 이길 수 없다는 증명은 아닙니다.
- **학습률 감쇠는 당분간 유지하세요.** 병합 실험 결과는 감쇠를 체크포인트 평균으로 바꾸는 데 반대하는 근거가 됩니다.

## 한계와 재현하지 않은 것

- LLM 실험(130M, 27M, 520M 모델과 전체 모델에 대한 Lanczos)은 하나도 다시 돌리지 않았습니다. 위의 LLM 수치는 모두 논문 값입니다.
- 저자들 스스로도 logistic regression의 메커니즘이 LLM의 회전을 일으킨다는 것까지는 보이지 못했고, 분석이 loss 곡선을 정량적으로 예측하지는 못한다고 밝힙니다.
- 제 MLP 실험은 시드 하나, 아키텍처 하나, 랜덤 레이블, 300 스텝 구간입니다. "η가 커지면 회전이 커지고, 그 회전은 주기 2 교대에서 나온다"는 주장을 그 설정 안에서만 뒷받침합니다.
- noisy quadratic 수렴 속도(Theorem 1), River/Valley projection 실험, 병합 비교는 재현하지 않았습니다.

## 정리

- 이차 손실에서 η·λmax > 2는 곧 발산입니다. 하지만 Hessian이 데이터에 따라 바뀌는 혼합이라면 꼭 그렇지 않습니다. 불안정성이 쌓이기 전에 sharp 방향이 다른 곳으로 옮겨 갈 수 있기 때문입니다.
- 104.5° 각도로 놓인 logistic regression 예제 두 개만으로, 정해진 스텝 수 동안 η·λmax를 임의로 크게 유지하면서 loss를 절반 넘게 줄일 수 있습니다. 이때 최상위 고유벡터는 매 스텝 75.5°씩 돌아갑니다. 구성 자체는 정확하지만 수치적으로는 매우 예민합니다.
- 논문은 27M LLM full-batch 학습(η = 0.1)에서 스텝당 평균 79.2° 회전을 측정했습니다. CPU에서 돌린 파라미터 195개 MLP에서도 같은 정성적 패턴이 보입니다. 작은 η에서는 회전이 없고, Edge of Stability를 넘으면 주기 2로 뒤집힙니다.

## References

- Chen, Wen, Wen, Shen, Lyu, Zhu. *The Limits of Quadratic Intuition: Hessian Rotation in Large-Step LLM Optimization*, arXiv:2612.40275 (Dec 24, 2026): https://arxiv.org/abs/2612.40275
- Cohen et al. *Gradient Descent on Neural Networks Typically Occurs at the Edge of Stability*, ICLR 2021: https://arxiv.org/abs/2103.00065
- Damian, Nichani, Lee. *Self-Stabilization: The Implicit Bias of Gradient Descent at the Edge of Stability*, ICLR 2023: https://arxiv.org/abs/2209.15594
- Wu, Braverman, Lee. *Implicit Bias of Gradient Descent for Logistic Regression at the Edge of Stability*, NeurIPS 2023: https://arxiv.org/abs/2305.11788
- Wu, Bartlett, Telgarsky, Yu. *Large Stepsize Gradient Descent for Logistic Loss: Non-Monotonicity of the Loss Improves Optimization Efficiency*, COLT 2024: https://proceedings.mlr.press/v247/wu24b.html
- Wen et al. *Understanding Warmup-Stable-Decay Learning Rates: A River Valley Loss Landscape View*, ICLR 2025: https://openreview.net/forum?id=m51BgoqvbP
- PyTorch `torch.func.hessian`: https://docs.pytorch.org/docs/stable/generated/torch.func.hessian.html
- mpmath `findroot`: https://mpmath.org/doc/current/calculus/optimization.html
