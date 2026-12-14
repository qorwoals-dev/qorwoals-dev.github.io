---
title: "옵티마이저는 기억한다: 누적된 Shampoo 통계가 파국적 망각을 막는 방식"
tags: [ml, optimizers, continual-learning, fine-tuning]
english_post: /blog/optimizer-state-catastrophic-forgetting-ungrafted-shampoo/
---

모델을 작업 A로 파인튜닝한 다음 작업 B로 다시 파인튜닝하면, 보통 A 성능이 떨어집니다. 이것을 **파국적 망각(catastrophic forgetting)**이라고 부릅니다. 모델을 한 번 넘게 학습시키는 순간 마주치는 문제입니다. 릴리스마다 새 카테고리가 추가되는 분류기, 새로 들어온 사용자 데이터로 갱신하는 개인화 모델, 데이터셋을 하나씩 바꿔 가며 파인튜닝하는 작은 LLM이 모두 해당합니다. 흔한 해결책은 학습에 무언가를 더하는 것입니다. 예전 데이터를 다시 보여 주거나(replay), 중요한 가중치가 바뀌지 않도록 페널티를 주거나(EWC, SI), 업데이트를 예전 방향과 겹치지 않게 사영(projection)합니다.

2026년 12월 10일 arXiv에 올라온 애들레이드 대학교 연구진(Golestaneh, Lucey, Saratchandran)의 논문 [Optimizer State as Implicit Protection Against Catastrophic Forgetting](https://arxiv.org/abs/2612.16785)은 다른 곳을 봅니다. **옵티마이저가 이미 들고 있는 상태(state)**입니다. 논문의 주장은 이렇습니다. 2018년 *원래* 형태의 Shampoo는 replay나 페널티 없이도 예전 작업을 놀라울 만큼 잘 지킵니다. 이 형태는 그래디언트 통계를 지우지 않고 계속 더하고, 전처리(preconditioning)한 스텝을 다른 크기로 맞추지 않고 그대로 적용합니다. 저자들은 이것을 **Ungrafted Shampoo**라고 부릅니다. 나중에 학습 속도를 위해 추가된 두 가지 변경, 즉 지수 이동 평균(EMA)과 "grafting"은 이 보호 효과를 약하게 만듭니다.

이 글에서는 메커니즘을 설명하고, 논문의 수학적 주장 두 가지를 수치로 확인하고, Split Fashion-MNIST 실험의 축소판을 제가 직접 짠 50줄 남짓한 구현으로 CPU에서 다시 돌려 봅니다. 논문의 수치는 PDF(v1)에서 인용했고, 제가 측정한 수치는 따로 표시했습니다.

## 배경: 옵티마이저가 기억하는 것

일반 SGD에는 상태가 없습니다. 스텝은 그냥 `-lr * grad`입니다. 적응형 옵티마이저는 과거 그래디언트의 통계를 들고 다닙니다.

- **AdamW**는 원소별로 그래디언트와 그래디언트 제곱의 이동 평균을 유지합니다. 기본값 `beta2 = 0.999`라면 2차 모멘트 추정치는 대략 1/(1 − 0.999) = 1,000 스텝 규모로 예전 정보를 잊습니다.
- **AdaGrad**는 제곱 그래디언트를 평균 내지 않고 *더하기만* 하므로 잊는 것이 없습니다. 다만 상태가 대각 성분뿐입니다.
- **Shampoo**([Gupta, Koren, Singer, 2018](https://arxiv.org/abs/1802.09568))는 가중치 행렬 `W`(m×n) 하나마다 행렬 두 개를 통째로 유지합니다. 왼쪽 인자 `L`(m×m)에는 `G Gᵀ`를, 오른쪽 인자 `R`(n×n)에는 `Gᵀ G`를 누적합니다. 업데이트는 다음과 같습니다.

```text
L_t = εI + Σ_{s≤t} G_s G_sᵀ        R_t = εI + Σ_{s≤t} G_sᵀ G_s
ΔW_t = −η · L_t^(−1/4) · G_t · R_t^(−1/4)
```

Meta의 [Distributed Shampoo](https://arxiv.org/abs/2309.06497) 같은 실전용 Shampoo는 단일 작업을 더 빨리 학습시키려고 보통 두 가지를 바꿉니다. 합(sum)을 지수 이동 평균(EMA)으로 바꾸고, 스텝을 **graft**합니다. 즉 스텝 크기를 Adam 스텝의 노름에 맞춰 다시 조정합니다([Agarwal 외, 2020](https://arxiv.org/abs/2002.11803)). 논문은 이 구성을 *Grafted Shampoo*라고 부릅니다.

**Muon**은 Shampoo와 가까운 관계입니다. 통계에 현재 그래디언트만 들어 있고 ε = 0이면, Shampoo의 방향 `(GGᵀ)^(−1/4) G (GᵀG)^(−1/4)`는 `polar(G) = U Vᵀ`와 같습니다. Muon이 쓰는 바로 그 직교화된 그래디언트입니다(논문 식 9). 그래서 Muon은 대략 "기억이 없는 Shampoo"이고, 기억 자체가 무엇을 더하는지 따져 보기에 좋은 대조군이 됩니다.

## 보호가 작동하는 방식

논문은 공유 가중치 행렬 하나를 분석합니다. 선형 층의 샘플별 그래디언트는 항상 랭크 1입니다. `G = δ aᵀ`, 즉 역전파된 오차와 입력 활성값의 외적입니다. 그래서 `L`에는 출력 쪽 방향 `δ δᵀ`가, `R`에는 입력 쪽 방향 `a aᵀ`가 쌓입니다.

입력 `x_old`에 대한 예전 작업의 출력은 1차 근사로 `⟨ΔW, J_old⟩`만큼 바뀝니다. 여기서 `J_old`는 그 출력을 `W`로 미분한 야코비안이고, 모양이 똑같이 랭크 1인 `δ_old a(x_old)ᵀ`입니다. 예전 작업이 많이 쓴 방향은 바로 그 작업을 학습하는 동안 `L`과 `R`에 에너지가 많이 쌓인 방향입니다.

**정리 1(Theorem 1)**이 이것을 정확하게 만듭니다. `L = Q_L diag(λ) Q_Lᵀ`, `R = Q_R diag(γ) Q_Rᵀ`로 쓰고 `G`와 `J`를 이 고유기저로 회전한 것을 `G̃`, `J̃`라고 하면, 임의의 고정된 행렬 `J`에 대해 한 스텝이 일으키는 간섭은 다음과 같습니다.

```text
⟨ΔW_t, J⟩ = −η Σ_ij  G̃_ij J̃_ij / (λ_i γ_j)^p
|⟨ΔW_t, J⟩| ≤ η ‖G_t‖_F · κ_t(J),    κ_t(J) = ‖L_t^(−p) J R_t^(−p)‖_F
```

그리고 합으로 누적할 때는 모든 `s ≤ t`에 대해 `κ_t(J) ≤ κ_s(J)`가 성립합니다. 각 모드는 누적된 에너지만큼 감쇠되고, **그래디언트가 더 쌓여도 예전 방향에 대한 보호는 절대 약해지지 않습니다**. EMA에서는 이 보장이 사라집니다. 나중 그래디언트가 다시 채워 주지 않는 방향은 `k` 스텝 뒤 에너지의 `β2^k`만 남습니다. 논문이 든 예로, β2 = 0.999이면 약 1,000 스텝 뒤에 37% 정도만 남습니다. 예전 작업의 야코비안도 이후 학습 중에 조금씩 바뀌는데, 논문은 이것을 별도의 drift 상한(Corollary 1)으로 다룹니다.

그럼 학습이 멈춰 버릴까요? 아닙니다. 논문은 1차 진전량의 하한(Proposition 4)을 제시합니다. 누적 에너지가 적은 방향, 즉 *새* 작업의 그래디언트가 흔히 향하는 방향은 계속 싸게 움직일 수 있습니다. 많이 쓰인 방향에서만 학습이 느려집니다.

논문은 전처리된 그래디언트를 두 **채널**로 나누기도 합니다.

```text
L^(−p) G R^(−p) = (τ_L τ_R)^(−p) · L̄^(−p) G R̄^(−p),     τ_L = tr(L)/m,  τ_R = tr(R)/n
                  └── scale ──┘   └──── geometry ────┘
```

**scale** 채널은 트레이스가 커질수록 모든 스텝을 줄입니다. **geometry** 채널은 방향마다 이력에 따라 가중치를 줍니다. grafting은 scale을 버립니다. EMA는 둘 다 약하게 만듭니다. 바이어스 보정된 평균은 스텝 수가 늘어도 커지지 않기 때문입니다.

## CPU에서 수식 확인하기

두 주장 모두 NumPy로 쉽게 확인할 수 있습니다. 아래 스크립트는 식 9(기억 없는 Shampoo = Muon의 방향)를 확인하고, 그래디언트가 다른 새 작업을 학습하는 동안 임의의 "예전 작업" 행렬에 대한 `κ_t(J)`를 합 누적과 EMA 누적 두 방식으로 추적합니다.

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

합 누적에서는 새 작업을 2,000 스텝 학습하는 동안 κ가 한 번도 올라가지 않습니다. EMA에서는 누적 scale이 없으니 처음부터 약 34배 높게 시작하고, 새 작업을 학습하는 동안 두 배 넘게 커집니다. 보호가 사라져 가는 모습입니다. 어디까지나 대수를 확인하는 장난감 실험이고, 정확도에 대해서는 아무것도 말해 주지 않습니다.

## 논문이 측정한 것

설정은 **task-incremental** 학습입니다. 작업이 차례로 들어오고, 작업마다 별도의 선형 헤드가 있습니다. 예전 헤드는 고정되고, 예전 작업의 정확도는 그 작업의 헤드로 측정합니다. 학습률은 Task 1만 보고 골랐습니다. Ungrafted Shampoo는 안정적인 학습률 중 망각이 *가장 큰* 값으로, 비교 대상은 망각이 *가장 작은* 값으로 보고했으므로 비교 대상에게 유리한 방식입니다. 망각 `F`는 각 이전 작업이 최고 정확도에서 최종 정확도까지 떨어진 폭의 평균입니다(시드 3개).

| 설정 (논문) | Ungrafted Shampoo | Grafted Shampoo | Muon | AdamW |
|---|---|---|---|---|
| MLP, Split Fashion-MNIST (Table 1) | 1.4 | 19.6 | 10.6 | 24.9 |
| MLP, Split CIFAR-10 (Fig. 3) | 1.3 | 18.4 | 11.1 | 22.1 |
| ResNet-18, Split CIFAR-100, 20개 작업 (Table 2) | 31.1 | 51.4 | 56.1 | 53.9 |
| 사전학습 GPT-2, 텍스트 데이터셋 5개 (Table 16) | 13.9 | 15.3 | 21.7 | 29.9 |

그 밖에 알아 둘 만한 결과입니다.

- **학습 품질은 대체로 비슷합니다.** CIFAR-10 MLP에서 각 작업을 막 학습한 직후의 정확도는 네 옵티마이저 모두 84.9–85.5%입니다. 예외는 ResNet-18입니다. 여기서는 Ungrafted Shampoo가 새 작업을 더 못 배웁니다(비교한 학습률에서 66.9%, Muon은 78.9%). 하지만 학습 정확도를 *맞춘* 상태에서도 망각은 더 적습니다(31.1%, lr 1e-4의 Muon은 42.4%).
- **지속 학습(continual learning) 기법과 비교** (CIFAR-10 MLP, 셋 다 AdamW 위에서, Table 6): EWC는 망각 3.0%에 최종 정확도 80.8%, SI는 1.0%에 81.0%, experience replay는 6.7%에 79.5%입니다. Ungrafted Shampoo는 별도 장치 없이 망각 1.3%, 최종 정확도 84.5%입니다.
- **Ablation (Table 3).** 작업이 바뀔 때마다 인자를 `(tr/dim)·I`로 바꾸면(*isotropic reset*: scale은 남기고 geometry는 버림) Fashion-MNIST 망각이 1.4%에서 17.6%로 오릅니다. EMA(β2 = 0.9999)로 바꾸면 lr 2e-3에서 1.0%가 7.5%로 오릅니다. EMA의 *geometry*에 합의 *scale*을 붙이면 2.3%로 돌아옵니다. ResNet-18에서는 EMA가 24.6%에서 41.0%로 오르고, 합의 scale을 붙인 하이브리드는 24.4%로 돌아옵니다. 두 채널 모두 중요하고, 효과의 상당 부분은 scale이 담당합니다.
- **AdaGrad도 합으로 누적**하지만 대각 성분만 유지합니다. Fashion-MNIST에서 망각이 11.0% ± 10.9%이므로, 합으로 누적한다는 것만으로는 부족합니다. 행렬 구조도 중요합니다.

## CPU에서 작게 다시 돌려 보기

논문은 RTX 4090에서 Meta의 Distributed Shampoo로 실험했고, 공개 코드 링크는 없습니다. 저는 논문의 수식을 보고 Ungrafted Shampoo를 다시 구현했고, 하이퍼파라미터는 논문 값을 따랐습니다. 모멘텀 없음, ε = 1e-6, 역루트(inverse root)는 500 스텝부터 50 스텝마다 갱신, 행렬의 지수는 1/4입니다. 1차원 바이어스는 Distributed Shampoo의 기본값인 지수 1/2을 씁니다. 환경은 Python 3.13, PyTorch 2.15.0(CPU)입니다.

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

그대로 끼워 쓸 수 있는 `torch.optim.Optimizer`입니다: `opt = UngraftedShampoo(model.parameters(), lr=0.01)`. 보호 효과를 작업 사이로 이어 가려면 **작업이 바뀌어도 같은 옵티마이저 객체(또는 그 `state_dict()`)를 계속 써야 합니다**. 옵티마이저를 새로 만들면 통계가 빈 상태에서 시작합니다.

실험 하네스는 논문의 MLP 설정을 따랐습니다. 784-256-256-256 ReLU MLP, 클래스 쌍 (0,1)…(8,9)로 만든 작업 5개, 작업마다 2-way 헤드 하나, 시드 10, 50, 100입니다. 데이터는 Hugging Face `zalando-datasets/fashion_mnist`의 parquet 파일에서 받은 Fashion-MNIST이고, 픽셀은 [0, 1]로 스케일했습니다. 논문에는 MLP의 epoch 수와 배치 크기가 나와 있지 않아서 **5 epoch, 배치 128**(작업당 470 스텝)로 정했습니다. 비교 대상은 PyTorch의 `AdamW`(weight decay 없음)와 `torch.optim.Muon`(모멘텀 0.95, Nesterov, Newton–Schulz 5회, `"original"` LR 조정)입니다. Muon은 은닉 행렬에만 쓰고 나머지 파라미터는 논문처럼 lr 1e-4의 AdamW로 학습했습니다. 결과는 시드 3개의 평균 ± 표준편차입니다.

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

핵심 결과는 재현됩니다. 합으로 누적하고 graft하지 않은 Shampoo는 망각이 약 1%이고, AdamW와 Muon은 12–24%입니다. 학습 정확도는 비슷합니다. EMA ablation도 논문과 같은 방향입니다(2.6% → 10.3%). isotropic reset도 망각을 늘리지만, 논문보다는 덜합니다(3.8%, 논문은 17.6%이고 학습률도 다름). 맞지 **않는** 결과도 두 가지 있습니다. 제 실험에서는 Muon이 AdamW보다 더 많이 잊었는데, 논문에서는 반대입니다. 그리고 논문의 lr 0.05는 제 환경에서 시드 3개 중 2개가 발산했고, lr 0.01의 EMA는 3개 모두 발산했습니다. 비교 대상들은 시드에 따른 편차도 큽니다(lr 1e-3의 AdamW는 4.5%부터 17.6%까지). 재현이 아니라 sanity check 정도로 받아들여 주세요.

구현 세부 사항 하나가 중요합니다. 제 옵티마이저는 스텝을 **파라미터별로** 셉니다. 그래서 새로 추가된 작업 헤드는 자기 그래디언트를 500개 볼 때까지 그냥 SGD로 움직입니다. 논문 설정(`betas=(0.0, 1.0)`, `epsilon=1e-6`, `grafting_config=None`)으로 Distributed Shampoo(커밋 `2837ffc`, 2026년 10월 23일)도 돌려 봤습니다. 이 라이브러리는 스텝 카운터가 전역이라서, Task 2 헤드의 전처리 행렬이 그래디언트를 겨우 30개쯤 본 상태에서 처음 계산됐습니다. 그 갱신 후 약 15 스텝 만에 loss가 NaN이 됐고, lr 0.01에서도 마찬가지였습니다. 논문은 이 라이브러리를 썼다고 밝히지만 버전은 적지 않았으므로, 논문의 코드나 설정은 제가 돌린 것과 다를 수 있습니다. 학습 도중에 헤드나 어댑터를 추가하면서 합 누적 Shampoo를 쓴다면, 첫 갱신 시점을 주의해서 보세요.

## 트레이드오프와 한계

- **task-incremental 설정만 다룹니다.** 작업마다 헤드가 따로 있고, 평가할 때 어떤 작업인지 압니다. class-incremental 학습(공유 헤드 하나, 작업 ID 없음)은 더 어렵고, 논문은 이를 실험하지 않았습니다.
- **가소성(plasticity)에는 대가가 있습니다.** 누적 scale 때문에 스텝이 계속 작아집니다. 논문의 ResNet-18 실험에서는 새 작업 정확도가 12포인트 떨어졌습니다. 제 lr 2e-3 실험에서도 학습 정확도가 96.3%로, 다른 설정의 98–99%보다 낮았습니다. 작업 시퀀스가 길수록 이 문제가 더 크게 느껴질 것입니다.
- **비용.** m×n 가중치마다 m×m, n×n 인자와 주기적인 고유값 분해가 필요합니다. 논문은 scale 채널은 그래디언트 노름만으로 거의 공짜로 추적할 수 있고, 비싼 쪽은 geometry라고 설명합니다. LLM 크기의 임베딩 행렬이라면 인자를 블록으로 나눠야 합니다. 논문은 GPT-2 임베딩을 최대 3,072행 단위 블록으로 나눴습니다.
- **안정성.** ε = 1e-6에 grafting 없는 합 누적 통계는 폭주할 수 있고(위 내용 참고), 제 실험에서는 안정적인 학습률 범위가 좁았습니다.
- **사전학습 모델에서는 차이가 작습니다.** GPT-2에서는 Grafted Shampoo(15.3%)가 Ungrafted(13.9%)와 비슷합니다. 큰 차이는 처음부터 학습할 때 나타납니다. 논문은 요즘 LLM 규모나 LoRA 어댑터는 실험하지 않았습니다.
- **제가 재현하지 않은 것:** ViT, ResNet-18, GPT-2 결과, EWC/SI/ER 비교, 그리고 증명입니다. 증명은 읽었지만 한 줄씩 검증하지는 않았습니다.

## 정리

- 옵티마이저 상태도 모델이 기억하는 것의 일부입니다. **AdamW 같은 EMA 기반 옵티마이저는 1/(1 − β2) 스텝 규모로 자기 이력을 잊습니다.** 합으로 누적한 Shampoo 통계는 잊지 않으며, 정리 1은 이것이 예전 작업이 의존하던 방향의 업데이트를 감쇠시킨다는 것을 보여 줍니다.
- 상태의 행렬 **geometry**와 누적 **scale** 모두 기여합니다. 대각 AdaGrad도 합으로 누적하지만 보호 효과는 훨씬 작습니다.
- 실무적으로는, 같은 모델을 여러 단계에 걸쳐 파인튜닝한다면 단계 사이에 옵티마이저 상태를 이어 갈지 의식적으로 결정하세요. Shampoo 계열이라면 보호 효과가 있는 것은 합으로 누적하고 graft하지 않은 형태입니다. 믿기 전에 가소성과 안정성을 꼭 확인하세요.
- 제 CPU 재실험은 Split Fashion-MNIST에서 핵심 효과(망각 ≈1% 대 12–24%)를 재현했지만, 논문의 모든 세부 결과를 재현하지는 못했습니다.

## 참고 자료

- Golestaneh, Lucey, Saratchandran. *Optimizer State as Implicit Protection Against Catastrophic Forgetting.* arXiv:2612.16785, Dec 10, 2026. https://arxiv.org/abs/2612.16785
- Gupta, Koren, Singer. *Shampoo: Preconditioned Stochastic Tensor Optimization.* arXiv:1802.09568. https://arxiv.org/abs/1802.09568
- Shi et al. *A Distributed Data-Parallel PyTorch Implementation of the Distributed Shampoo Optimizer for Training Neural Networks At-Scale.* arXiv:2309.06497. https://arxiv.org/abs/2309.06497
- Agarwal, Anil, Hazan, Koren, Zhang. *Disentangling Adaptive Gradient Methods from Learning Rates* (grafting). arXiv:2002.11803. https://arxiv.org/abs/2002.11803
- Distributed Shampoo source code (facebookresearch/optimizers). https://github.com/facebookresearch/optimizers
- PyTorch `torch.optim.Muon` documentation (2.15). https://docs.pytorch.org/docs/2.15/generated/torch.optim.Muon.html
- Fashion-MNIST on Hugging Face. https://huggingface.co/datasets/zalando-datasets/fashion_mnist
