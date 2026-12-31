---
title: "Switch 부하 분산 손실은 전문가 절반이 죽어도 0.06까지 내려간다"
tags: [ml, mixture-of-experts, load-balancing, routing]
english_post: /blog/switch-loss-below-one-dead-experts/
---

## 왜 중요한가

MoE(mixture-of-experts) 모델을 학습할 때는 거의 예외 없이 보조 부하 분산(load-balancing) 손실을 함께 기록합니다. 가장 널리 쓰이는 것은 [Switch Transformers](https://arxiv.org/abs/2101.03961)의 손실이고, 보통은 이렇게 읽습니다. "라우팅이 완벽하게 균형을 이루면 1이고 그게 최솟값이니, 1 근처면 전문가들이 일을 고르게 나눠 갖고 있다."

Switch 논문도 이 손실이 "균등 분포에서 최소가 되므로 균등 라우팅을 유도한다"고 직접 적었습니다. 그런데 2026년 12월 30일에 올라온 논문 ["When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of Switch Routing"](https://arxiv.org/abs/2612.49105)(Liu, Chen, Wu, Chen, Yan, 싱가포르국립대, ICLR 2027 게재 표기)은 이 말이 틀렸다는 것을 증명합니다. 손실은 1보다 훨씬 낮아질 수 있고, 진짜 하한은 전문가의 약 절반이 토큰을 하나도 받지 못할 때 도달합니다. 전문가가 64개면 하한은 약 0.06입니다. 저자들은 Switch Transformer, Qwen 등 공개 체크포인트에서도 쓰이지 않는 전문가와 함께 1 미만의 값을 관측했다고 보고합니다.

아래에서는 논증을 따라가고, 구성을 CPU에서 재현하고, 공개 모델 하나를 직접 측정합니다. 정리(theorem)는 논문의 것이고(논문은 Lean 4로 기계 검증했다고 밝힙니다), 수치 검증과 switch-base-8 측정은 제가 한 것입니다.

## 배경: Switch 손실이 재는 것

N개의 전문가를 가진 top-1 MoE 레이어 하나와 T개 토큰으로 된 배치를 생각해 봅시다. 라우터는 토큰마다 전문가들에 대한 softmax 게이트 p_t를 내고, 그중 argmax로 토큰을 보냅니다. 배치는 두 개의 N차원 벡터로 요약됩니다.

- **hard load** f_i: 실제로 전문가 i에게 보내진 토큰의 비율
- **soft mass** P_i: 전체 토큰에 대한 전문가 i의 게이트 확률 평균

Switch 보조 손실은 다음과 같습니다.

L_sw = N · Σ_i f_i · P_i

미분 가능한 것은 P뿐이므로 손실은 soft 확률을 통해 라우터를 학습시킵니다(Switch Transformers는 계수 α = 10^-2를 씁니다). 균등 라우팅이면 L_sw = 1이고, 모든 토큰을 한 전문가에게 확신을 갖고 보내면 N입니다. 그래서 "손실은 1과 N 사이이고 낮을수록 균형이 좋다"는 통념이 생겼습니다. 이 추론은 은근히 f ≈ P를 가정합니다. 논문은 둘을 떼어 놓으면 손실이 더 내려간다는 것을 보여 줍니다.

## 동작 원리

### 전문가 세 개짜리 반례

논문의 첫 예시는 N = 3이고 토큰이 두 종류입니다. 한 종류는 게이트가 (1/2, 1/2, 0)에 가깝고 전문가 2가 아주 조금 앞섭니다. 다른 종류는 (1/2, 0, 1/2)에 가깝고 전문가 3이 조금 앞섭니다. 그러면

- 전문가 1은 한 번도 이기지 못하므로 f = (0, 1/2, 1/2)
- 전문가 1이 모든 토큰에서 확률의 절반을 받으므로 P → (1/2, 1/4, 1/4)
- L_sw → 3 · (0 · 1/2 + 1/2 · 1/4 + 1/2 · 1/4) = 3/4

전문가 1은 soft mass가 가장 크면서 토큰은 하나도 받지 않습니다. 그 질량에는 f_1 = 0이 곱해지므로, 확률을 이쪽으로 옮길수록 손실이 줄어듭니다.

### 그 뒤에 있는 항등식

u = (1/N, …, 1/N)라고 쓰면 논문은 한 줄짜리 변형을 제시합니다.

L_sw − 1 = N · ⟨f − u, P − u⟩

손실이 1보다 작다는 것은 정확히 hard load와 soft mass가 *반대 방향으로 정렬*되어 있다는 뜻입니다. 확률을 많이 받는 전문가가 토큰은 덜 받는 상태입니다. 이 항등식은 두 번째 사각지대도 보여 줍니다. P가 균등하면 f가 무엇이든 손실은 정확히 1입니다. 논문은 Sigma-MoE-Tiny 보고서를 인용하는데, 그 모델의 첫 레이어는 이런 식으로 1에 다가가면서 가장 적게 쓰이는 전문가가 토큰을 거의 받지 못했습니다.

### 정확한 하한

논문은 최소화를 두 단계로 풉니다.

1. **hard load 고정(정리 3.1).** 전문가 i로 라우팅된 토큰은 모든 j에 대해 p_i ≥ p_j여야 합니다. 이 집합에서 ⟨f, p⟩의 최솟값은 꼭짓점에서 나오므로, 최적 게이트는 i와 가장 덜 쓰이는 전문가들에게 확률을 고르게 나눕니다.
2. **모든 hard load에 대해(정리 4.1).** N ≥ 3이면

inf L_sw = N / M_N, where M_N = ⌊(N + 1)² / 4⌋ = max over k of k(N − k + 1)

이 하한에는 계단형 부하로 다가갑니다. k ≈ N/2개의 활성 전문가가 토큰을 똑같이 나눠 갖고, 나머지 N − k개는 하나도 받지 않으며, 각 토큰의 게이트는 자기 전문가와 모든 죽은 전문가 위의 균등 분포에 가까워집니다. 극한에서 죽은 전문가 하나의 soft mass는 활성 전문가 하나의 k배입니다. 안정성 결과(명제 4.3)는 손실이 하한에 가까운 라우터라면 hard load도 이 "절반이 죽은" 모양에 가까워야 한다고 덧붙입니다.

| 전문가 수 N | 하한 N / M_N |
|---|---|
| 8 | 8/20 = 0.400 |
| 16 | 16/72 = 0.222 |
| 64 | 64/1056 = 0.061 |
| 128 | 128/4160 = 0.031 |
| 256 | 256/16512 = 0.016 |

이 값은 하한(infimum)입니다. 이긴 전문가가 엄밀하게 앞서 있어야 하므로 실제 softmax 게이트는 여기에 다가갈 뿐 도달하지는 못합니다.

### 라우팅 셀 안에서 그래디언트가 하는 일

어떤 토큰도 전문가를 바꾸지 않는 동안 f는 상수이고, 로짓에 대한 그래디언트는 다음과 같습니다(논문 식 15).

∂L_sw / ∂z_t,i = (N / T) · p_t,i · (f_i − ⟨f, p_t⟩)

f_i = 0인 전문가라면 이 값은 모든 토큰에서 음수입니다. 그래서 경사 하강은 그 전문가의 로짓을 모든 곳에서 올리고, 배정이 하나도 바뀌기 전에 손실이 먼저 줄어듭니다. (랜덤 로짓에서 autograd와 비교해 보니 최대 차이는 5e-19였고, 쓰이지 않는 전문가에 대해 500개 토큰 모두에서 음수였습니다.) 대개는 그 뒤 죽은 전문가가 토큰을 이기기 시작해 되살아나는데, 이게 사람들이 기대하는 균형 효과입니다. 하지만 누가 이기는지가 전혀 바뀌지 않아도 손실은 줄어들 수 있습니다.

### Top-k: 손실은 줄고 출력은 그대로

요즘 많은 MoE는 [Mixtral](https://arxiv.org/abs/2401.04088)처럼 상위 k개 전문가로 라우팅하고 선택된 가중치를 다시 정규화합니다. 논문은 f^(k)가 top-k 슬롯을 세는 L_k = N · Σ f_i^(k) P_i를 써서, 균등 라우팅이 여전히 1이 되도록 합니다. 5절은 모델이 계산하는 것을 하나도 바꾸지 않고 L_k를 낮추는 방법을 보여 줍니다. 토큰마다 모든 활성 전문가의 로짓에서 같은 값을 빼되, 쓰이지 않는 전문가의 로짓보다는 위에 있게 합니다. 선택된 집합과 재정규화된 가중치는 그대로인데, 전체 softmax는 쓰이지 않는 전문가 쪽으로 질량을 옮기므로 L_k가 줄어듭니다. 논문 부록 I에서는 마지막 MLP로 전문가를 만든 고정(frozen) Pythia-410M에서 이 방법으로 L_2가 20–26% 줄었고 NLL 변화는 0이었습니다.

## 코드

버전: Python 3.13, `torch==2.16.0+cpu`, `transformers==5.27.1`. 첫 번째 스크립트는 명시적인 로짓으로 논문의 "절반이 죽은" 라우터를 만듭니다.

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

δ → 0이 되면 손실은 N/M_N에 다가가고, 죽은 전문가 하나의 soft mass는 활성 전문가 하나의 k배에 다가갑니다(N = 8에서 1.597 대 0.403). 완벽하게 균형 잡힌 hard load는 정확히 1이므로, 이 라우터보다 N = 8에서 2.5배, N = 64에서 16배 넘게 나쁜 점수를 받습니다.

두 번째 스크립트는 두 전문가가 한 번도 이기지 못하는 랜덤 로짓에 top-2 개입을 적용합니다.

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

s = 0.99에서 손실은 1.333에서 1.031로 23% 떨어지지만, 선택된 전문가는 똑같고 가중치 차이는 3e-16 수준의 반올림 잡음뿐입니다. 움직인 것은 일하지 않는 전문가들에 얹힌 평균 0.228의 확률뿐입니다.

그렇다면 이 손실이 라우터를 전문가를 죽이는 쪽으로 *몰아가는* 걸까요? 그것만으로는 아닙니다. 토큰마다 독립된 로짓 벡터를 두고 Switch 손실만으로 경사 하강을 돌려 보았습니다.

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

자유로운 로짓에 작업 손실이 없으면 이 손실은 실제로 균형을 맞추고, 죽어 있던 전문가 8개도 되살립니다. 하지만 100스텝에서 TV(f, u)가 아직 0.013인데 손실은 이미 1.0000을 가리키고, 1000스텝에서는 hard–soft 상관이 −0.334입니다. 하한은 손실이 무엇을 *허용*하는지를 말할 뿐, 모델이 어떤 라우터를 배울지는 말하지 않습니다. 그건 공유된 라우터 가중치와 예측 손실이 정합니다. 논문 자체의 학습 실험(256개 전문가 top-1 레이어 두 개를 가진 150M 파라미터 causal LM, 6.3절)에서는 α = 0.01일 때 두 MoE 레이어의 Switch 손실이 0.993과 0.984로 끝났고, 한 레이어에서는 전문가 3개가 held-out 토큰을 하나도 받지 못했습니다. α = 0.03에서는 레이어 3의 상관이 −0.461로 끝났습니다.

## 공개 체크포인트에서 보이는 것

실무에서 중요한 측정은 단순합니다. capacity로 잘리기 전의 top-k 선택으로 f를, 전체 softmax로 P를 계산해서 비교하면 됩니다. 논문은 이를 C4 검증 텍스트에서 했습니다(표 1). 그중 몇 가지 수치입니다.

- **Switch-Base-256**, 인코더 레이어 11: L_sw = 0.869, Pearson r(f, P) = −0.401. 전문가 37은 토큰을 하나도 받지 않지만 soft mass는 균등값의 2.12배입니다.
- **Qwen2-57B-A14B**, 레이어 11–16(top-8): L_8이 0.966–0.998이고 모두 음의 상관. 레이어 11에서 전문가 49는 1,048,576개 토큰 중 하나도 받지 않지만 soft mass는 균등값보다 큽니다.
- **DeepSeek-V3 / V3.1**, 레이어 3: L_8 = 0.977 / 0.981, r = −0.158 / −0.131. 바이어스 보조 라우팅을 쓰므로 논문은 이를 관련 있지만 다른 경우로 다룹니다.
- **Marco-Nano**, 레이어 0: 전문가 203은 8,388,608개 top-8 슬롯 중 하나도 받지 않으면서 soft mass는 균등값의 2.14배입니다.

저는 CPU에서 작은 것만 돌릴 수 있어서 google/switch-base-8(희소 레이어당 전문가 8개)을 C4 검증 데이터 첫 400행, 512토큰 절단으로 측정했습니다. 논문이 쓴 span-corrupted 입력이 아니라 일반 텍스트이고, 인코더만 봤습니다. 학습 루프에 옮겨 쓸 만한 부분은 `routing_health` 헬퍼입니다.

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

여기서는 통념이 맞습니다. 모든 희소 인코더 레이어에서 L_sw > 1이고, 죽은 전문가가 없으며, 상관은 양수입니다. 이 현상이 보편적이지는 않다는 뜻이고(논문의 예시에는 라우팅 전문가 64개, 256개짜리 모델이 들어 있습니다), 바로 그래서 손실에서 추론하지 말고 hard load 수치를 직접 기록해야 합니다.

## 트레이드오프와 한계

- **하한은 예측이 아닙니다.** 논문이 측정한 top-1 손실은 하한보다 한참 위에 있습니다. 하한에 가려면 선택된 전문가의 가중치가 약 2/N까지 떨어져야 하는데, 그 가중치가 전문가 출력에 곱해지므로 예측 손실이 이를 막습니다.
- **capacity와 top-k는 기하를 바꿉니다.** 정확한 결과는 capacity 절단 전의 top-1 통계에 대한 것입니다. top-2에 대해 논문은 전문가 약 절반이 쓰이지 않고 극한이 (8 + o(1))/N인 구성을 제시하는데, 이는 정확한 값이 아니라 상한입니다.
- **배치 크기가 영향을 줍니다.** IID 미니배치에서의 기대 손실은 f와 P가 같은 토큰을 공유하기 때문에 모집단 값과 다릅니다(명제 D.2). 이는 [Qiu et al.](https://arxiv.org/abs/2501.11873)이 다룬 micro-batch 대 global-batch 균형 문제와 연결됩니다.
- **바이어스 기반 균형은 다른 메커니즘입니다.** [DeepSeek-V3](https://arxiv.org/abs/2412.19437)는 주로 전문가별 바이어스 업데이트로 균형을 맞춥니다([Wang et al.](https://arxiv.org/abs/2408.15664)). 여기서 L_8 < 1은 바이어스가 들어간 디스패치와 바이어스 없는 점수 사이의 차이를 재는 것이고, 논문에 따르면 바이어스를 빼도 0.981(V3), 0.985(V3.1)로만 올라갑니다.
- **제가 재현하지 않은 것.** switch-base-8을 제외한 모든 체크포인트 수치, Pythia 개입, 학습 실험은 논문의 것입니다. 논문의 코드 저장소는 제 환경에서 접근할 수 없었습니다.

## 실무에서 할 일

논문은 hard load로, 예를 들어 TV(f, u)나 MaxVio(가장 바쁜 전문가가 평균보다 얼마나 더 받는지)로 균형을 판단하고, Switch 손실이 1 아래로 내려가면 점검 신호로 받아들이라고 권합니다. 대체 손실은 토큰을 받지 않는 전문가의 soft mass에 보상을 주면 안 됩니다. 구체적으로는:

1. MoE 레이어마다 죽은 전문가 수, TV(f, u), MaxVio, corr(f, P)를 capacity 절단 전 기준으로 기록합니다.
2. corr(f, P) < 0이거나, f_i = 0이면서 N·P_i > 1인 전문가가 있으면 경고를 띄웁니다. 논문이 보여 준 징후가 바로 이것입니다.
3. Switch 손실이 잘 맞는다면 학습 항으로는 계속 써도 되지만, 그 값을 균형 지표로 쓰는 것은 그만둡니다.

## 정리

- Switch 보조 손실은 균등 라우팅에서 최소가 되지 않습니다. 정확한 하한은 N/⌊(N + 1)²/4⌋ ≈ 4/N이고, 전문가 약 절반이 죽을 때 다가갑니다.
- L_sw − 1 = N⟨f − u, P − u⟩. 1 미만은 soft mass와 hard load가 반대로 정렬되어 있다는 뜻입니다.
- 재정규화를 쓰는 top-k에서는 선택된 전문가와 가중치가 완전히 그대로인 채 손실만 줄어들 수 있습니다.
- 공개 체크포인트에서도 쓰이지 않거나 반대로 상관된 전문가와 함께 L < 1이 관측됩니다(논문 측정). 제 switch-base-8 측정에서는 나타나지 않았으니, 자기 모델은 hard load로 직접 측정하세요.

## 참고 자료

- Liu, Chen, Wu, Chen, Yan. "When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of Switch Routing." arXiv:2612.49105, 2026. https://arxiv.org/abs/2612.49105
- Fedus, Zoph, Shazeer. "Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity." arXiv:2101.03961. https://arxiv.org/abs/2101.03961
- Jiang et al. "Mixtral of Experts." arXiv:2401.04088. https://arxiv.org/abs/2401.04088
- Wang et al. "Auxiliary-Loss-Free Load Balancing Strategy for Mixture-of-Experts." arXiv:2408.15664. https://arxiv.org/abs/2408.15664
- DeepSeek-AI. "DeepSeek-V3 Technical Report." arXiv:2412.19437. https://arxiv.org/abs/2412.19437
- Qiu et al. "Demons in the Detail: On Implementing Load Balancing Loss for Training Specialized Mixture-of-Expert Models." arXiv:2501.11873. https://arxiv.org/abs/2501.11873
- Hu et al. "Sigma-MoE-Tiny Technical Report." arXiv:2512.16248. https://arxiv.org/abs/2512.16248
- google/switch-base-8 model card. https://huggingface.co/google/switch-base-8
- C4 dataset (allenai/c4). https://huggingface.co/datasets/allenai/c4
