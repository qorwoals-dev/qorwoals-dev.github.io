---
title: "Rotated Fourier Surrogate: 양자화 인식 학습에서 STE를 그대로 갈아 끼우는 방법"
tags: [ml, quantization, pytorch, qat]
english_post: /blog/rotated-fourier-surrogate-quantization-aware-training-beyond-ste/
---

모델을 폰에 올리려면 대개 양자화를 하게 된다. 8비트라면 학습 후 양자화(PTQ)로도 보통 충분하다. 4비트 이하로 내려가면 양자화 인식 학습(QAT)을 쓰는 팀이 많다. QAT는 forward 패스 안에 반올림을 넣은 채로 미세조정해서 가중치가 반올림에 적응하게 만드는 방식이다. 그런데 QAT 레시피는 거의 예외 없이 같은 방법으로 반올림을 통과하는 그래디언트를 구한다. 바로 **straight-through estimator(STE)**로, `round(x)`의 도함수를 그냥 1이라고 가정해 버린다.

2026년 11월 30일(v2는 12월 5일) arXiv에 올라온 Meta의 논문 [Quantization Everywhere with Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568)(Tianyi Chen 외)는 이 backward 패스를 조금 바꾸자고 제안한다. 방법 이름은 **RFS**다. forward는 손대지 않고 정확한 반올림을 그대로 쓴다. backward에서는 STE 그래디언트에 반올림 전후 값으로 계산한 계수를 곱한다. 하이퍼파라미터 하나를 0으로 두면 STE로 돌아간다. 논문은 LLM QAT, PTQ, 증류, 이진 신경망, 추천 모델에서 성능이 좋아졌다고 보고한다.

이 글에서는 그 계수를 유도하고, 15줄짜리 `torch.autograd.Function`으로 구현한 다음, 논문의 닫힌 형태 주장들을 수치로 확인하고, CPU에서 작은 실험 두 개를 돌린다. 아래 코드는 모두 Python 3.13, PyTorch 2.15.0(CPU 빌드)에서 실제로 돌렸다. LLM 규모의 수치는 논문에서 가져온 것이고, 직접 재현하지는 않았다.

## 배경: STE가 버리는 것

균등 양자화기는 값을 정수 격자에 매핑한다.

```text
x  = x_original / s          (s = step size / scale)
xq = clip(round(x) + z, qmin, qmax)
```

`round`의 도함수는 거의 모든 곳에서 0이고 계단이 끊기는 지점에서는 정의되지 않는다. 그래서 그대로 역전파하면 신호가 전혀 오지 않는다. STE(Bengio, Léonard, Courville, 2013)는 클리핑 범위 안에서 `∂xq/∂x`를 1로 바꿔 버린다. 간단하고 비용도 거의 없다. 하지만 이러면 backward 패스가 계단을 직선처럼 다룬다. 격자점 위에 정확히 놓인 가중치나, 다음 구간으로 막 넘어가려는 가중치나 같은 그래디언트를 받는다. 논문은 이를 forward-backward 불일치라고 부르고, 4비트 아래에서 더 큰 문제가 된다고 주장한다.

논문의 Table 1과 4절에 따르면 기존 대안들은 한 문제를 풀면 다른 문제가 생긴다.

- **DSQ**는 반올림을 점점 날카로워지는 `tanh` 계단으로 바꾼다. 그래서 forward 패스도 달라진다. 논문은 곡선이 실제 반올림에 가까워질수록 DSQ 그래디언트의 분산이 무한대로 커진다는 것을 증명한다.
- **EWGS**는 양자화 오차와 그래디언트의 부호로 그래디언트 크기를 조정한다. 논문은 이 방식이 그래디언트 노이즈에 비례하는 편향을 만든다는 것을 보인다. 적응형 버전은 Hessian 추정까지 필요하다.
- **FDA-BNN**은 sign 함수를 잘린 푸리에 급수로 근사한다. 이진 신경망용이고, 별도의 노이즈 적응 모듈이 필요하다.

## RFS의 동작 원리

### 계단을 돌린다

`xq = round(x)`를 그리면 계단이 나온다. 좌표평면을 45° 돌려서 새 좌표 `t = (x + xq)/√2`, `f = (xq − x)/√2`를 쓰면, 계단이 주기 `√2`인 연속 **삼각파**가 된다. 연속인 주기 함수는 푸리에 급수가 깔끔하게 나온다. 논문은 이 급수를 적고(Eq. 4), 진폭 `A`를 정확한 값 `2√2/π²`에 고정하지 않고 조절 가능한 감쇠 파라미터로 둔다.

### 다시 돌려서 미분한다

푸리에 첫 항만 남기고(논문 기본값 `M = 0`), 곡선을 `(x, xq)` 좌표로 되돌린 뒤 음함수 미분을 하면 RFS가 들어오는 그래디언트에 곱하는 계수가 나온다(Eq. 7).

```text
                1 − √2·π·A·cos(π(x + xq))
g_RFS(x, xq) = ---------------------------        ∂L/∂x ≈ ∂L/∂xq · g_RFS
                1 + √2·π·A·cos(π(x + xq))
```

`A = 0`이면 `g_RFS = 1`이 되어 정확히 STE와 같아진다. 부록에서는 같은 값을 `cos(π(x − xq))`로 쓴다. `xq`가 정수이고 코사인의 주기가 2π이므로 두 식은 같다.

수식만 보면 놓치기 쉬운 성질이 하나 있다. 가장 가까운 정수로 반올림하면 `x − xq`는 항상 `[−0.5, 0.5]` 안에 있으므로 코사인이 음수가 되지 않는다. 그래서 `g_RFS`는 1을 넘지 않는다. 구간 경계에서는 1이고, `x`가 격자점 바로 위에 있을 때 최솟값 `(1 − √2πA)/(1 + √2πA)`가 된다. 결국 실제로 RFS는 **위치에 따라 STE를 감쇠시키는 장치**다. 이미 양자화 레벨 근처에 앉은 가중치는 거의 움직이지 않는다. 결정 경계 근처의 가중치는 STE 그래디언트를 그대로 받는다.

### A 고르기: 조건수 논증

`M = 0`일 때 계수의 최댓값과 최솟값의 비는 `κ = (1 + √2πA)/(1 − √2πA)`다. 이를 `A`에 대해 풀면, `κ ≤ 100`으로 제한할 때 `A ≤ 0.2206`이 된다. 논문 기본값 `κ = 10`이면 `A ≈ 0.184`다. `A`가 `1/(√2π) ≈ 0.225`에 가까워지면 최솟값이 0으로 가서, 실제 반올림처럼 격자점에서 그래디언트가 사라진다. 논문 실험은 여러 값을 쓴다. 기본은 0.184이고, LLaMA QAT에는 0.21, CNN과 BNN에는 0.05, PTQ의 활성값에는 0.05–0.21이다.

### 활성값에는 정규화 버전이 필요하다

가중치 하나의 그래디언트는 그 가중치 자신의 계수만 거친다. 반면 활성값 QAT는 보통 공유 스텝 크기 `s`를 학습하므로, 그 그래디언트는 많은 활성값의 기여를 합친 것이다. 계수가 유별난 이상치 몇 개가 이 합을 좌우할 수 있다. 그래서 논문은 각 계수를 stop-gradient를 건 배치 평균으로 나눠 평균이 1이 되게 한다(Eq. 10). 이 정규화를 빼면 W3A3 MobileNetV2가 PTQ 기준선보다 약 3.5% 떨어졌다고 보고한다.

## 코드: autograd 함수로 만든 RFS

Eq. 7을 직접 구현한 코드다. 논문에서 링크된 공식 코드는 찾지 못했다. 논문은 "최적화된 커널"을 언급하지만, 시연용으로는 PyTorch 기본 elementwise 연산이면 충분하다.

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

양자화기는 일부러 최소한으로 만들었다. 대칭, 채널별이고, 스케일은 max-abs로 정하며 학습하지 않는다. LSQ나 ParetoQ 스타일 같은 실제 QAT 스택이라면 `round` 호출 하나만 바꾸고 나머지는 그대로 두면 된다.

## 이론을 수치로 확인하기

논문에는 닫힌 형태의 주장이 여러 개 있다. `κ = 10`과 `κ = 100`에 대응하는 `A` 값, 그리고 Theorem 4.2의 극한값이다. Theorem 4.2는 `x`가 범위 안에서 균등분포일 때 `A → 1/(√2π)`에서 계수의 평균이 `4/π − 1`, 분산이 `16/(3π) − 16/π²`로 간다고 말한다. 모두 촘촘한 격자에서 확인할 수 있다.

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

출력:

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

모든 숫자가 논문과 일치한다. 분산이 유계라는 점(논문이 말한 대로 약 0.076)은 DSQ에 대한 논문의 핵심 반론이다. DSQ는 날카로워질수록 분산이 발산한다.

## 실험 1: 노이즈가 있는 양자화 이차 함수

논문 5.1절은 합성 벤치마크를 쓴다. `x* ∈ {−1, +1}^d`일 때 `½(round(x) − x*)ᵀ H (round(x) − x*)`를 최소화하는 문제다. 모든 좌표는 올바른 구간 안에서 시작하고, surrogate를 적용하기 전에 `∂L/∂xq`에 가우시안 노이즈를 더한다. 그래디언트에 노이즈가 섞였을 때 옵티마이저가 양자화된 최적점에 *머무를* 수 있는지를 보는 시험이다. 작은 배치로 하는 QAT 후반부가 딱 이런 모습이다. 논문은 `σ = 3`에서 RFS(`A = 0.184`)가 99.36%, EWGS(`δ = 0.001`)가 94.60%를 복원했다고 보고한다.

논문에는 `H`, 학습률, 스텝 수가 나와 있지 않다. 그래서 아래 실험은 재현이 아니라 비슷하게 다시 만든 것이다. 설정은 `d = 100`, 고윳값을 0.1에서 10까지 로그 간격으로 둔 무작위 회전 행렬, 학습률 0.05의 SGD, 300스텝, 칸마다 20회 시행이다. 논문에 없는 대조군도 하나 넣었다. RFS는 평균적으로 그래디언트를 줄이므로(`A = 0.184`에서 평균 계수 0.357), 학습률에 0.357을 곱한 STE도 같이 돌렸다.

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

출력(CPU에서 약 10초):

```text
mean RFS multiplier at A=0.184: 0.357
sigma |                    STE |            RFS A=0.184 |        STE, lr x 0.357
  0.5 |  97.90% / loss   2.284 |  99.80% / loss   0.171 |  99.55% / loss   0.445
  1.0 |  89.00% / loss   9.543 |  99.85% / loss   0.171 |  98.10% / loss   1.854
  2.0 |  67.95% / loss  17.069 |  99.55% / loss   0.523 |  87.00% / loss   8.921
  3.0 |  52.60% / loss  24.708 |  97.15% / loss   2.271 |  74.25% / loss  13.128
```

STE의 학습률을 낮추면 나아지기는 하지만 차이가 메워지지는 않는다. `σ = 3`에서 RFS는 좌표의 97%를 올바른 구간에 유지하는 반면, 학습률을 맞춘 STE는 74%에 그친다. 이득은 평균 스텝이 작아서가 아니라 감쇠가 *어디에* 걸리느냐에서 온다. 격자점 근처에서는 노이즈가 억눌리므로, 가중치가 한참 떠밀려 가야 비로소 제 세기의 그래디언트를 받는다. 다만 이 벤치마크는 시작점이 이미 최적이라서 바로 이런 성질에 유리하다는 점을 기억해야 한다.

## 실험 2: 작은 MLP의 2·3비트 QAT

다음은 좀 더 현실에 가까운 시험이다. 3층 MLP(32→256→256→10)를 가중치 가짜 양자화를 넣은 채 처음부터 학습한다. 과제는 teacher가 레이블을 붙인 합성 데이터다. Adam(lr 2e-3), 배치 128, 15 에폭, 학습 2만 개와 테스트 1만 개, 행마다 seed 5개를 썼다. "float" 행은 16비트 가짜 양자화로 대신했다.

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

출력(CPU 스레드 2개로 약 5분):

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

`A = 0.184`인 RFS는 STE보다 3비트에서 약 1.6점, 2비트에서 약 0.9점 높다. 3비트에서는 RFS의 모든 실행이 STE의 모든 실행보다 높았다. `A = 0.05`는 둘 사이에 놓이는데, "A가 STE에서부터 연속으로 이어진다"는 관점에서 예상되는 결과다. 주의할 점이 두 가지 있다. 첫째, Adam은 파라미터마다 자기 그래디언트 이력으로 업데이트를 정규화한다. 그래서 그래디언트를 일정하게 줄이는 것만으로는 거의 효과가 없다. 여기서 중요한 것은 RFS가 가중치들 사이에서, 그리고 시간에 따라 거는 *상대적인* 가중치 조정이다. 둘째, 3비트 RFS 모델이 float 기준선보다 높게 나왔다. 작고 과적합되기 쉬운 이 토이 과제에서 양자화 노이즈가 정규화 역할을 했을 가능성이 크다. 3비트 모델이 float보다 낫다는 증거는 아니다. 토이 실험이므로 이득의 크기를 여러분 모델에 대한 예측으로 읽지 말자.

## 논문이 보고한 대규모 결과

아래는 모두 논문의 수치이고, 여기서 재현하지는 않았다.

- **LLM QAT(ParetoQ 위, 가중치 전용 INT):** LLaMA-3.2-1B 3비트에서 8개 과제의 seed 평균이 58.80 ± 0.63(ParetoQ)에서 59.93 ± 0.14(RFS)로 올랐다. 논문은 최고 점수보다 2–3비트에서 실행 간 분산이 줄고 학습 붕괴가 적다는 점을 더 강조한다. Table 2의 일부 ∆ 값이 표에 적힌 점수 차이와 맞지 않아서, 여기서는 원래 값만 인용한다.
- **DeepSeek-R1-14B의 NVFP4 W4A4KV4 QAT(ReQAT):** 가중치와 활성값 모두에 RFS를 쓰면 AIME-2025가 17/30에서 20/30으로, MATH-500이 94.0%에서 96.2%로 올랐다. 표본 수가 작다.
- **PTQ:** SpinQuant에 활성값 RFS를 붙이면 W4A4 LLaMA-2-7B의 WikiText-2 perplexity가 5.93에서 5.69로 내려갔다.
- **비용:** LLaMA 1B–13B에서 backward 시간과 메모리가 STE와 비슷하다고 보고한다. DSQ와 EWGS는 더 느리고, EWGS의 Hessian 기반 backward는 최대 메모리를 약 3배 쓴다.

## 트레이드오프와 쓸 만한 경우

- **하이퍼파라미터가 하나 늘어난다.** 논문 자체 실험도 설정에 따라 `A`를 0.01에서 0.21까지 쓴다. 가중치는 0.184에서 시작해 조건이 좋은 범위 안에서 탐색하자. 활성값에는 정규화 버전과 더 작은 `A`를 쓰자.
- **backward 패스만 바뀐다.** 내보낸 모델, 커널, 추론 런타임은 그대로다. 그래서 기존 QAT 파이프라인에서 시험해 보는 비용이 작다.
- **어려운 영역이 아니면 이득이 크지 않다.** ImageNet ResNet에서는 논문 스스로도 RFS가 EWGS와 거의 비슷하다고 밝힌다. 가장 큰 효과는 2–3비트와 학습 안정성에서 보고됐다.
- **찾아본 범위에서는 아직 참조 구현이 없다.** 나온 지 얼마 안 된 논문이고 동료 심사도 거치지 않았다. 표의 몇몇 값이 서로 맞지 않으니 정확한 차이 수치는 조심해서 보자.

## 정리

- STE는 backward 패스에서 반올림을 항등함수로 취급한다. RFS는 그 그래디언트에 `(1 − c·cos π(x+xq))/(1 + c·cos π(x+xq))`(`c = √2πA`)를 곱하고, `A = 0`이면 STE가 된다.
- 한 반올림 구간 안에서 계수는 격자점의 `(1−c)/(1+c)`부터 구간 경계의 1까지 변한다. 그래서 RFS는 양자화 레벨 위에 앉은 가중치의 그래디언트를 가장 많이 줄인다.
- 논문의 상수들(κ = 10일 때 `A ≈ 0.184`, κ ≤ 100일 때 `A ≤ 0.2206`, 극한 평균 `4/π − 1`, 극한 분산 약 0.076)은 수치로 모두 맞았다.
- 내 CPU 토이 실험에서 RFS는 그래디언트 노이즈 아래에서 양자화된 최적점을 STE보다 훨씬 잘 지켰고, 학습률을 맞춘 STE와 비교해도 그랬다. 작은 MLP의 2–3비트 QAT에서도 STE보다 약 1–1.6점 높았다.
- 이미 QAT를 돌리고 있다면, RFS를 시험하는 데는 `autograd.Function` 하나만 바꾸면 된다.

## References

- Tianyi Chen et al. (Meta), "Quantization Everywhere with Rotated Fourier Surrogate," arXiv:2612.00568 (v1 Nov 30, 2026; v2 Dec 5, 2026): https://arxiv.org/abs/2612.00568
- Yoshua Bengio, Nicholas Léonard, Aaron Courville, "Estimating or Propagating Gradients Through Stochastic Neurons for Conditional Computation" (STE), arXiv:1308.3432: https://arxiv.org/abs/1308.3432
- Hacker News discussion of the paper (Dec 2, 2026): https://news.ycombinator.com/item?id=50736518
- PyTorch, custom autograd functions: https://pytorch.org/docs/stable/notes/extending.html
