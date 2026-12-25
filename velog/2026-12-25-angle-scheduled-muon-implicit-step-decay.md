---
title: "Angle-Scheduled Muon: 가중치가 커질수록 Muon의 스텝이 작아지는 이유와, 그 스텝을 명시적으로 스케줄링하는 법"
tags: [ml, optimizers, muon, pytorch]
english_post: /blog/angle-scheduled-muon-implicit-step-decay/
---

Muon은 트랜스포머의 행렬 가중치를 학습할 때 흔히 쓰는 옵티마이저가 되었고, PyTorch에도 `torch.optim.Muon`으로 들어 있습니다. Muon의 장점은 모든 업데이트를 직교화하기 때문에 스텝 길이가 학습률만으로 정해진다는 점입니다. 그런데 2026년 12월 21일 arXiv에 올라온 논문 "Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule"(arXiv:2612.34357, Huang 외. arXiv 코멘트에는 ICLR 2027에 채택되었다고 적혀 있습니다)은 여기에 함정이 있다고 지적합니다. 네트워크를 바꾸는 것은 스텝의 길이 자체가 아니라 *가중치에 대한 상대적인* 길이입니다. Muon에서는 스텝 길이가 그대로인 채 가중치가 계속 커지기 때문에, 학습률이 일정해도 실질적인 스텝은 저절로 줄어듭니다.

논문이 제안하는 해법인 Angle-Scheduled Muon(ASM)은 코드 몇 줄이면 됩니다. 이 글에서는 원리를 설명하고, PyTorch와 같은 Newton–Schulz 단계 위에 ASM을 직접 구현한 뒤, 작은 문자 단위 트랜스포머로 CPU에서 "암묵적 스텝 감쇠(implicit step decay)"를 재현해 봅니다. 논문의 핵심 결과는 GPU에서 127M–300M 파라미터 모델로 얻은 것이고, 저는 이를 재현하지 않았습니다. 아래에서는 출처를 밝혀 인용합니다.

## 배경: Muon과 각도 스텝

가중치 행렬 `W`에 대해 Muon은 그래디언트의 모멘텀 버퍼를 유지하고, 이를 Newton–Schulz 반복 몇 번으로 직교화한 뒤 그 방향으로 이동합니다.

```text
Y_t  = NS(momentum_t)          # singular values pushed toward 1
ΔW_t = -c · η_t · Y_t          # c depends only on the matrix shape
```

직교화는 `Y`의 특잇값을 1 쪽으로 밀어 주기 때문에, 같은 모양의 행렬이라면 `‖Y‖_F`는 스텝마다 거의 같습니다. 그래서 `‖ΔW‖_F`는 학습률 `η_t`와 행렬 모양으로 정해집니다. 이것이 Muon의 핵심입니다. 2차 모멘트 추정값이 아니라 학습률이 스텝 길이를 정합니다.

이제 출력이 정규화 층으로 들어가는 선형 층을 생각해 봅시다. 모든 pre-norm 트랜스포머가 이런 구조입니다. `W`에 양수를 곱해도 정규화된 출력은 바뀌지 않으므로, `W`가 클수록 같은 길이의 스텝이 미치는 영향은 작아집니다. 스케일 불변 가중치에 관한 이전 연구(van Laarhoven 2017; Kosson 외 2024, "Rotational equilibrium")는 중요한 양이 **각도 스텝(angular step)**이라고 봅니다.

```text
r_t = ‖ΔW_t‖_F / ‖W_t‖_F
```

`W`와 거의 직교하는 작은 업데이트라면 `r_t`는 `W`가 회전하는 각도와 거의 같습니다. Muon에서 `r_t`는 `η_t / ‖W_t‖_F`에 비례합니다. 가중치가 커지면 각도 스텝은 줄어듭니다.

## 동작 원리

### 암묵적 스텝 감쇠

논문은 연속한 두 스텝 사이에서 Muon의 각도 스텝이 변하는 양을 세 개의 로그 항으로 나눕니다(식 4). 학습률의 비율, 방향 노름의 비율 `‖Y_t+1‖/‖Y_t‖`, 그리고 가중치 노름 비율에 마이너스를 붙인 항입니다. 모양 계수 `c`는 소거됩니다. 직교화가 `‖Y‖`를 거의 고정하므로 두 번째 항은 0에 가깝습니다. warmup-stable-decay 스케줄의 일정 구간에서는 첫 번째 항도 0입니다. 남는 것은 가중치 증가인데, 이 항은 각도 스텝을 줄이는 방향으로만 작용합니다. 저자들은 이를 **암묵적 스텝 감쇠**라고 부릅니다. 실무자가 정한 적 없는 감쇠이고, 실제 학습률 감쇠가 시작되면 그것과 겹쳐집니다.

저자들은 FineWeb으로 학습한 127M GPT 계열 모델(학습률 0.02, weight decay 0.01)에서 이를 측정했습니다. 학습률이 일정한 구간인 500스텝부터 12,800스텝 사이에, 전체 가중치 노름은 2.501배 커지고 업데이트 노름은 거의 그대로이며, 각도 스텝은 59.2% 줄어듭니다(0.00892 → 0.00364). 감쇠 정도는 행렬마다 다릅니다. 제어 대상 행렬 144개에서 감소폭은 47.0%(MLP 입력 행렬)부터 70.9%(어텐션 value 행렬)까지 퍼져 있고 중앙값은 58.9%입니다.

논문은 쉽게 떠오르는 두 가지 해법이 충분하지 않다고 설명합니다. 학습률 스케줄은 모든 행렬이 공유하는 스칼라 하나라서, 서로 다른 속도로 커지는 행렬들을 동시에 바로잡을 수 없습니다. weight decay는 가중치 증가를 늦추기는 합니다(0.01에서 0.1로 올리면 각도 스텝이 더 이상 떨어지지 않습니다). 하지만 각도 스텝이 자리 잡는 수준은 감쇠와 업데이트 사이의 균형에서 나올 뿐, 우리가 고르는 값이 아닙니다. 해당 실험에서는 최종 손실도 3.2068 → 3.2192로 나빠졌습니다.

### ASM: 스텝 길이를 가중치 노름에서 정한다

ASM은 Muon의 모멘텀과 직교화된 방향 `Y`는 그대로 두고 스텝 길이만 바꿉니다(식 6).

```text
ΔW_t = -θ_t · ‖W_t‖_F · Y_t / ‖Y_t‖_F      =>   ‖ΔW_t‖_F / ‖W_t‖_F = θ_t   (exactly)
```

가중치 노름이 각도 스텝에서 소거되므로, 모든 행렬은 크기와 상관없이 같은 목표 `θ_t`를 따릅니다. `Y`의 노름은 가정하지 않고 실제로 측정하므로, Newton–Schulz 5회가 정확한 직교화가 아니어도 이 등식은 성립합니다. 추가 작업은 행렬마다 Frobenius 노름 두 개와 스칼라 하나입니다. 직교화나 그래디언트 계산이 더 필요하지 않고, 옵티마이저 상태도 늘지 않습니다. `W`나 `Y`가 0이면 업데이트하지 않습니다.

목표 자체는 스케줄로 정합니다(식 8).

```text
θ_t = θ_peak · q(t)/q(t_p) · (t/t_p)^a      for t <  t_p
θ_t = θ_peak · q(t)/q(t_p) · (t/t_p)^(-b)   for t >= t_p
```

`q(t)`는 기존 레시피의 학습률 모양(warmup-stable-decay나 cosine)이므로 warmup과 마지막 annealing은 그대로 유지됩니다. `t_p`는 전환 스텝이고, `a`와 `b`는 그 전의 상승과 그 후의 거듭제곱 감쇠를 조절합니다. 즉 ASM은 감쇠를 없애는 것이 아닙니다. 가중치 증가에서 생기고 행렬마다 다른 감쇠를, 사용자가 고른 감쇠로 바꿉니다. 논문은 127M과 300M 모델에 `θ_peak = 0.016`, `t_p = 2,000`(전체 16,000스텝 중), `a = 0.46`, `b = 1.0` 또는 `1.2`를 씁니다. 다섯 가지 워크로드 모두에서 `a`는 0.46으로 같습니다. 임베딩, 출력 층, 정규화 가중치는 Muon과 마찬가지로 AdamW로 학습합니다. 언어 모델 실험은 decoupled weight decay(λ = 0.01)를 유지하고, 170M과 비전 실험은 대신 각 행렬을 업데이트 전 노름으로 다시 스케일합니다.

### 논문이 보고한 결과

이 절의 숫자는 모두 논문에서 가져온 것이고(표기된 경우 세 시드 평균), 저는 재현하지 않았습니다.

- **최종 손실.** FineWeb 검증 손실이 127M에서 3.2017(Muon) → 3.1728(ASM), 300M에서 3.0086 → 2.8725로 내려갑니다. CIFAR-100에서는 ResNet-50 top-1이 77.72% → 81.26%, ViT-S가 71.30% → 73.03%입니다(표 1). 비교 대상에는 AdamW, NorMuon, AdaMuon, COSMOS, DynMuon, AngularMuown이 포함됩니다.
- **단순히 스텝이 커져서가 아니다.** 127M에서 2×2 대조 실험(표 3)을 해 보면, 행렬별 제어와 ASM 스케줄 모양이 각각 손실을 낮추고 두 효과는 거의 더해집니다. Muon의 업데이트를 1.5배 키우는 것은 거의 도움이 되지 않습니다(3.1954 대 3.1976). 부록 D.5에서는 Muon에서 측정한 행렬별 각도 스텝을 ASM 방식으로 그대로 재생하면 Muon과 같은 결과(3.1977)가 나옵니다. 즉 명시적으로 제어한다는 사실 자체가 아니라, 선택한 스케줄이 효과를 냅니다.
- **학습률에 덜 민감하다.** 스텝 길이는 `θ_t`가 정하므로 명목 학습률은 weight decay에만 영향을 줍니다. 학습률 0.005, 0.01, 0.02에서 ASM의 최종 손실 차이는 0.0036이고, Muon은 0.0200입니다(표 9).
- **비용.** 스텝당 시간 중앙값은 127M에서 2.46%, 300M에서 0.88% 늘고, 최대 메모리는 같습니다(표 5). 170M 레시피에서 ASM은 Muon의 최종 검증 손실에 벽시계 시간으로 27.8% 빨리 도달합니다. 다만 이 목표치는 학습이 끝난 뒤 Muon 곡선에서 고른 것이고, 전체 예산으로 보면 ASM이 조금 더 오래 걸렸습니다(764.5분 대 747.8분).

본문 표와 부록 ablation은 서로 다른 실행 결과라는 점에 주의하세요. 127M의 Muon은 표 1에서 3.2017, 표 3에서 3.1976입니다. 숫자는 같은 표 안에서만 비교해야 합니다.

## 코드: PyTorch 2.16으로 구현한 ASM과 CPU 재현

환경: Python 3.13.18, `torch==2.16.0+cpu`(PyPI 공개 2026년 12월 17일), NumPy 설치, 다른 작업과 함께 쓰는 vCPU 2개. 논문 코드는 아직 공개되지 않았으므로("upon acceptance"), 아래 옵티마이저는 식 6과 식 8을 제가 직접 구현한 것입니다. 모멘텀(Nesterov를 쓰는 EMA)과 bf16 5차 Newton–Schulz 반복은 2.16의 `torch.optim.Muon`과 똑같이 했습니다. `theta_fn=None`이면 기본 `"original"` 모양 보정 `sqrt(max(1, m/n))`을 쓰는 일반 Muon으로 동작합니다.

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

Newton–Schulz를 직접 작성한 이유는, 이 CPU에서 제가 재 보니 비공개 함수 `torch.optim._muon._zeropower_via_newtonschulz`가 128×128 행렬 하나에 약 45ms 걸렸고 위 버전은 약 2ms였기 때문입니다. Muon 경로가 내장 옵티마이저와 같은지 확인하려고, 같은 가중치와 그래디언트로 둘을 세 스텝씩 돌려 비교했습니다.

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

작은 차이는 연산 순서가 달라서 생기는 bf16 반올림 차이입니다. 방향은 0.03% 이내로 같습니다.

실험 모델은 pre-norm 트랜스포머 4블록입니다(폭 128, 헤드 4개, 블록마다 q/k/v/o와 MLP 행렬 2개가 따로 있어 Muon이 제어하는 행렬은 24개). Project Gutenberg의 *오만과 편견*을 문자 단위로 학습합니다. 2,000스텝 동안 warmup-stable-decay 모양을 씁니다. 40스텝 warmup 후 1,600스텝까지 일정하고, 그 뒤 0까지 선형으로 줄어듭니다. Muon은 논문의 127M 설정(lr 0.02, weight decay 0.01)을, ASM은 논문의 127M 스케줄(`θ_peak = 0.016`, `a = 0.46`, `b = 1.0`)을 그대로 쓰고, `t_p`는 논문의 학습 길이 실험처럼 `T/8`로 둡니다. 행렬이 아닌 파라미터는 AdamW 1e-3입니다. 스크립트는 50스텝마다 행렬별 `‖W‖`, `‖ΔW‖`, 각도 스텝을 기록하며, 논문처럼 `ΔW`에서 weight decay는 뺍니다.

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

실행마다 약 5–8분 걸렸습니다. Muon과 ASM을 시드 0, 1, 2로 돌렸고, 피크를 절반으로 줄인 ASM(`θ_peak = 0.008`)을 시드 0, 1로 추가로 돌렸습니다. 기록은 짧은 스크립트로 요약합니다.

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

결과를 읽는 법:

- **원리는 작은 규모에서도 재현됩니다.** 100스텝과 1,600스텝 사이에는 학습률이 일정한데도 Muon의 각도 스텝이 63.4% 줄어듭니다. 가중치 노름은 2.80배 커지고 업데이트 노름은 3%만 변합니다. 논문은 127M에서 2.501배 증가와 함께 −59.2%를 보고했습니다. 시드 1과 2도 같은 양상입니다(−63.2%, −63.3%, 증가 2.78배, 2.80배). 감소폭은 행렬마다 51.7%에서 68.1%까지 다르고, 이것이 학습률 배수 하나로는 고칠 수 없는 고르지 않은 감쇠입니다.
- **ASM은 목표를 정확히 맞춥니다.** 기록한 모든 스텝, 모든 행렬에서 측정한 각도 스텝은 `θ_t`와 상대 오차 2×10⁻⁵ 이내로 같습니다. 식 7을 수치로 확인한 셈입니다. 예상하지 못한 부수 효과도 있었습니다. ASM에서는 전체 가중치 노름이 105 근처에서 멈추는데, Muon의 213의 절반쯤입니다. 제 해석으로는 `t_p` 이후 목표가 계속 줄어서 업데이트가 weight decay를 더는 앞지르지 못하기 때문인데, 더 검증하지는 않았습니다.
- **손실 차이는 잡음 범위 안입니다.** 세 시드 평균 최종 검증 손실은 ASM 1.4339, Muon 1.4374입니다. ASM은 시드 0과 1에서 낮고 시드 2에서 높으며, 시드 간 편차(약 0.03)가 둘의 차이보다 훨씬 큽니다. `θ_peak`를 0.008로 절반 줄이면 확실히 나빠집니다(1.4975, 1.5053). 스케줄 모양을 논문에서 가져왔더라도 진폭은 중요하다는 뜻입니다. 작은 행렬 24개짜리 모델로 소설 한 권을 여섯 번쯤 도는 학습은 논문 환경과 거리가 멀어서, 이 결과는 논문의 손실 개선을 확인하지도 반박하지도 않습니다.

## 트레이드오프와 한계

- **새 하이퍼파라미터.** ASM은 `θ_peak`, `t_p`, `a`, `b`를 추가합니다. 논문은 언어 모델 값이 127M과 300M 사이에서 거의 바뀌지 않았고 `a = 0.46`이 모든 워크로드에서 통했다며, 주로 `b`를 튜닝하라고 제안합니다. 대신 명목 학습률의 영향은 훨씬 작아집니다. 제 `θ_peak = 0.008` 실행은 진폭을 아무렇게나 정할 수는 없다는 것을 보여 줍니다.
- **weight decay는 여전히 중요합니다.** 논문의 민감도 실험에서 ASM에 weight decay 0, 0.01, 0.1을 주면 손실이 3.1806, 3.1798, 3.5613이었습니다. 명시적 각도 제어는 스텝을 가중치 증가와 분리해 주지만, 적절한 정규화는 여전히 필요합니다.
- **근거의 범위.** 저자들도 한계를 밝힙니다. 언어 모델은 300M 파라미터까지, 비전은 CIFAR-100뿐이고, 방법마다 튜닝 예산이 다릅니다. 코드도 아직 공개되지 않아서 위와 같은 구현은 식에서 재구성한 것입니다.
- **대규모 구현에서의 세부 사항(제 추론이며 테스트하지 않음).** ASM은 행렬 *전체*의 Frobenius 노름이 필요합니다. FSDP나 텐서 병렬로 샤딩되어 있으면 그 노름은 샤드들의 합이므로 rank 간 reduction이 필요합니다. 다만 일반 Muon도 Newton–Schulz에 전체 행렬이 필요하므로 추가 비용은 작을 것입니다. 제 코드의 `.item()` 호출은 GPU에서 행렬마다 호스트 동기화를 일으킵니다. 실서비스용이라면 스케일을 텐서로 유지해야 합니다.
- **목표와 Muon 자체 스텝의 비교.** 논문 스케줄을 쓰면 ASM의 각도 스텝은 Muon보다 크게 시작해서 작게 끝납니다. 제 실험에서도 1,600스텝의 목표는 0.0025, Muon은 0.0058입니다. 그러니 ASM은 단순히 스텝을 키우는 것이 아니라, 스텝 크기를 학습 후반에서 중반으로 옮기는 것입니다. 논문 부록 D.5의 대조 실험은 이 재배치가 개선의 원천이라고 시사합니다.

## 정리

- Muon에서는 업데이트 노름이 고정된 채 가중치 노름이 커지므로, 학습률이 일정해도 각도 스텝 `‖ΔW‖/‖W‖`가 줄어듭니다. 논문은 127M에서 −59.2%를 측정했고, 제 0.8M 파라미터 CPU 실험에서는 −63.4%였으며 행렬마다 정도가 달랐습니다.
- ASM(arXiv:2612.34357)은 각 업데이트 길이를 `θ_t · ‖W_t‖`로 정해서 모든 행렬이 하나의 정해진 각도 스케줄을 따르게 합니다. 비용은 행렬마다 노름 두 개와 스칼라 하나이고 상태는 늘지 않습니다.
- 논문은 127M과 300M, CIFAR-100에서 Muon과 여러 Muon 변형보다 낮은 손실을 보고하며, 스텝 시간 오버헤드는 약 1–2.5%입니다. 제 작은 실험에서는 원리와 목표를 정확히 맞추는 성질은 재현됐지만, 손실 개선은 시드 잡음 범위 안이었습니다.
- Muon으로 학습한다면 행렬별로 `‖W‖`와 `‖ΔW‖`를 기록해 보세요. 비용이 거의 없고, 가중치가 실제로 따르는 스케줄을 보여 줍니다.

## 참고 자료

- Huang et al., "Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule", arXiv:2612.34357 (submitted December 21, 2026): https://arxiv.org/abs/2612.34357 (PDF: https://arxiv.org/pdf/2612.34357)
- PyTorch `torch.optim.Muon` documentation (2.16): https://docs.pytorch.org/docs/2.16/generated/torch.optim.Muon.html
- PyTorch 2.16.0 on PyPI (uploaded December 17, 2026): https://pypi.org/project/torch/2.16.0/
- Keller Jordan, "Muon: An optimizer for hidden layers in neural networks" (source of the Newton–Schulz coefficients): https://kellerjordan.github.io/posts/muon/
- Liu et al., "Muon is Scalable for LLM Training", arXiv:2502.16982: https://arxiv.org/abs/2502.16982
- Kosson, Messmer and Jaggi, "Rotational Equilibrium: How Weight Decay Balances Learning Across Neural Networks", arXiv:2305.17212: https://arxiv.org/abs/2305.17212
- Project Gutenberg, *Pride and Prejudice* (training text): https://www.gutenberg.org/ebooks/1342
