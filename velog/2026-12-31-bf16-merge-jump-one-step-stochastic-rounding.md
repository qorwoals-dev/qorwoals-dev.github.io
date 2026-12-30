---
title: "BF16 한 칸 차이: 49/51로 섞은 모델 병합이 조용히 13/87이 되는 이유"
tags: [ml, model-merging, bf16, numerics]
english_post: /blog/bf16-merge-jump-one-step-stochastic-rounding/
---

## 왜 중요한가

선형 체크포인트 병합(merging)은 LLM 후학습에서 가장 값싼 도구 중 하나입니다. 파인튜닝한 모델을 부모 모델과 평균 내서 파인튜닝 효과를 일부 되돌리기도 하고([WiSE-FT](https://arxiv.org/abs/2109.01903) 방식), 추론(reasoning) 전문가 모델과 안전(safety) 전문가 모델을 섞기도 합니다. 비율은 숫자 하나를 바꿔 가며 고르죠. 여기에는 결과가 연속적이라는 가정이 깔려 있습니다. 49% 대신 51%를 요청하면 모델도 거의 바뀌지 않아야 한다는 가정입니다.

2026년 12월 29일 공개된 논문 ["One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well"](https://arxiv.org/abs/2612.46812)(Yu 외, Fudan/PKU)은 병합 결과를 BF16으로 저장하는 순간 이 가정이 깨진다는 것을 보여 줍니다. BF16은 공개 체크포인트 대부분이 배포되는 형식입니다. 후학습 후반 단계는 자신이 바꾸는 가중치 대부분을 표현 가능한 BF16 값으로 정확히 한 칸만 옮깁니다. 그 두 값 사이에는 아무 값도 없으므로, 가장 가까운 값으로 반올림(round-to-nearest)하면 이 가중치 전부가 비율이 더 큰 모델 쪽으로 넘어갑니다. 논문의 대표 실험에서는 안전 모델 비율을 49%에서 51%로 올리자 유해 프롬프트 거절률이 BF16에서 19.6%p 올랐습니다. FP32에서는 1.6%p였습니다.

저는 공개된 실제 모델 쌍(DeepScaleR-1.5B와 그 부모 모델)으로 CPU에서 핵심 메커니즘을 확인했습니다. 논문의 step 통계가 소수점 첫째 자리까지 재현되고, 점프도 재현됩니다. 부모 비율 49%를 요청하면 실제로는 13.2%가 들어갑니다. 아래에서 메커니즘, 해결책(확률적 반올림), 코드, 그리고 이 문제가 실제로 중요한 경우를 정리합니다.

## 배경: BF16에는 격자가 있고, 후학습은 그 위에서 거의 움직이지 않는다

BF16은 부호 1비트, 지수 8비트, 가수 7비트로 이루어집니다. 1.0과 2.0 사이에는 값이 128개뿐이라서, 그 구간에서 이웃한 두 값의 간격(1 ULP, 논문 용어로 한 *step*)은 2^-7입니다. 이 간격은 2의 거듭제곱을 넘을 때마다 두 배가 됩니다. 논문은 유한한 BF16 값을 순서가 보존되는 정수로 매핑합니다(Eq. 1).

phi(w) = (1 − 2·sign) · (bits & 0x7FFF)

이웃한 값은 지수 경계를 넘더라도 phi가 정확히 1 차이 납니다. *step delta* ΔL = phi(W_post) − phi(W_pre)는 각 가중치가 후학습 동안 표현 가능한 값 몇 칸을 이동했는지 셉니다.

두 가지 사실이 맞물립니다.

1. **Adam 계열 업데이트 크기는 가중치 크기에 비례하지 않습니다.** 논문은 FP32로 공개된 두 모델(DeepScaleR, DeepCoder-14B)을 분석했습니다. 중앙값 행렬에서 RMS 업데이트는 크기가 2의 거듭제곱 13~17개에 걸친 가중치들 사이에서 약 5%만 달라진다고 보고합니다.
2. **BF16 간격은 가중치 크기에 비례합니다.** 같은 절대 크기의 업데이트라도 작은 가중치에서는 여러 칸, 보통 가중치에서는 약 한 칸을 움직이고, 큰 가중치는 전혀 움직이지 못합니다.

앞서 [Miahi & Belilovsky](https://arxiv.org/abs/2602.03839)도 같은 논리로 RL 한 스텝이 BF16 값을 몇 개밖에 바꾸지 않는 이유를 설명했습니다. 이번 논문은 공개된 체크포인트 사이의 step 수를 직접 셉니다.

결과는 이렇습니다(논문 Table 1, 최대 32B까지의 공개 부모→타깃 쌍 10개). 후학습은 가중치의 21~61%를 바꾸고, 바뀐 가중치 중 49~65%는 정확히 한 칸, 76~85%는 세 칸 이내로 움직였습니다. 이는 후반 단계 학습(RLVR, 안전 튜닝, DPO)의 이야기입니다. base→instruct 업데이트는 훨씬 큽니다. Qwen2.5-1.5B와 7B에서는 바뀐 가중치 중 한 칸 이동이 25.4%, 19.5%에 그칩니다.

## 점프가 일어나는 원리

부모 모델의 비율을 α로 두면 병합은 M(α) = W_post − α·ΔW입니다. |ΔL| = 1인 가중치라면 M(α) 근처의 BF16 값은 W_post와 W_pre 둘뿐입니다. 가장 가까운 값으로 반올림하면 α < 0.5에서는 항상 W_post, α > 0.5에서는 항상 W_pre가 됩니다. 한 칸짜리 가중치가 중간점에서 한꺼번에 넘어가는 것입니다. 정확히 0.5에서는 ties-to-even 규칙 때문에 대략 반반으로 갈립니다.

체크포인트에 실제로 무엇이 들어 있는지 보려고, 논문은 체크포인트를 업데이트 방향에 사영합니다. 이것이 **적용 비율(applied share)** 입니다(Eq. 2).

α_eff(W) = ⟨W_post − W, ΔW⟩ / ‖ΔW‖²

반올림이 없으면 α_eff = α입니다. 반올림을 하면 0.5를 넘는 순간의 점프 크기는 적어도 J1입니다. J1은 ‖ΔW‖² 가운데 한 칸 이동 가중치가 차지하는 비율입니다(Eq. 3). 논문에 따르면 Skywork-OR1-7B에서 J1 = 0.703이고, 적용 비율은 0.14에서 0.86으로 뜁니다. Skywork와 STAR-1 두 전문가 모델 사이에서는 0.28에서 0.72로 뜁니다. 즉 "STAR-1 49%"는 실제로는 28%입니다.

모델은 요청한 비율이 아니라 실제로 담긴 비율대로 행동합니다. 49%를 요청한 BF16 병합은 유해 프롬프트의 75%를 거절합니다. 이는 28% FP32 병합(74%)과 비슷하고 49% FP32 병합(91%)과는 거리가 멉니다. FP32 병합을 적용 비율에서 다시 돌리면, 추가로 시험한 비율 다섯 개에서 RN-BF16과의 평균 격차가 12.1%p에서 1.4%p로 줄어듭니다. Skywork를 자신의 부모와 병합했을 때 GSM8K 답변 길이에서도 같은 효과가 나타납니다(BF16에서 24% 짧아짐, FP32에서는 2%).

### 파라미터 오차로는 경고가 뜨지 않는 이유

가장 가까운 값으로 반올림하면 정확한 병합과의 거리가 최소가 됩니다. 그래서 "상대 L2 오차가 작다"는 통상적인 점검은 통과합니다. α = 0.5 근처에서 한 칸짜리 가중치는 양 끝점에서 거리가 같습니다. 어느 쪽으로 보내도 오차는 같지만 섞인 비율은 달라집니다. 논문의 Proposition 1은 이를 정식화합니다. 오차 하한은 적용 비율에 (1 − 2α)라는 기울기로만 의존하고, 이 기울기는 0.5에서 0이 됩니다. 아래 제 실험에서도 가장 가까운 값 반올림 병합의 L2 오차가 비편향 병합보다 오히려 *작았지만*(‖ΔW‖ 대비 41.5% 대 42.5%), 모델의 예측은 FP32 병합에서 약 200배 더 멀어졌습니다.

### 해결책: STEPMERGE = 확률적 반올림

논문의 STEPMERGE는 모든 가중치를 기댓값 기준으로 정확하게 유지합니다. 이웃 값 l < h 사이에 있는 FP32 병합 값 v를 확률 (v − l)/(h − l)로 올리고, 나머지 확률로 내립니다. 고전적인 확률적 반올림([Gupta 외, 2015](https://arxiv.org/abs/1502.02551))을 시드를 고정해 저장 시점에 적용하는 것입니다. E[α_eff] = α가 되고, 수백만 개 가중치에 걸쳐 독립적인 오차가 서로 상쇄됩니다. 논문은 이 방법으로 FP32와의 평균 거절률 격차가 12%p에서 1%p로, GSM8K 답변 길이 격차가 157토큰에서 37토큰으로 줄었다고 보고합니다.

## 코드

버전: Python 3.13, `torch==2.16.0+cpu`, `safetensors==0.8.0`. 먼저 헬퍼 함수입니다. 확률적 반올림은 잘 알려진 비트 트릭을 씁니다. BF16 가수 아래 16비트에 난수를 더한 뒤 잘라 내는 방식입니다. FP32 입력이라면 아래쪽 이웃과의 거리에 비례하는 확률로 올림이 됩니다.

```python
# bf16steps.py
import torch

def phi(w):  # BF16 value -> ordered integer (Eq. 1 of the paper)
    b = w.view(torch.int16).to(torch.int32)
    mag = b & 0x7FFF
    return torch.where(b < 0, -mag, mag)

def sr_bf16(v, gen):  # stochastic rounding FP32 -> BF16
    bits = v.contiguous().view(torch.int32)
    r = torch.randint(0, 1 << 16, bits.shape, dtype=torch.int32, generator=gen)
    return ((bits + r) & ~0xFFFF).view(torch.float32).to(torch.bfloat16)

def applied_share(w, pre, post):  # Eq. 2: project the merge onto the update
    dW = post.double() - pre.double()
    return ((post.double() - w.double()) * dW).sum().item() / dW.pow(2).sum().item()
```

외부 파일 없이 돌아가는 장난감 예제입니다. N(0, 0.02²)에서 뽑은 "부모" 가중치 400만 개에 가우시안 업데이트를 더합니다. 업데이트는 작은 것(후반 RL과 비슷)과 큰 것(base→instruct와 비슷) 두 가지입니다.

```python
# toy.py
import torch
from bf16steps import phi, sr_bf16, applied_share

g = torch.Generator().manual_seed(0)
pre = (0.02 * torch.randn(4_000_000, generator=g)).to(torch.bfloat16)
for s in (5e-5, 2e-3):  # update size: "late-stage RL" vs "base -> instruct"
    post = (pre.float() + s * torch.randn(pre.shape, generator=g)).to(torch.bfloat16)
    dL = (phi(post) - phi(pre)).abs()
    changed = dL > 0
    print(f"s={s:g}: changed {changed.float().mean():.1%}, "
          f"one step {(dL == 1).sum() / changed.sum():.1%} of changed")
    for a in (0.49, 0.51):  # a = parent share
        v = post.float() - a * (post.float() - pre.float())
        rn = applied_share(v.to(torch.bfloat16), pre, post)
        sr = applied_share(sr_bf16(v, g), pre, post)
        print(f"   request {a:.2f}: nearest -> {rn:.3f}, stochastic -> {sr:.3f}")
```

```text
s=5e-05: changed 47.0%, one step 59.5% of changed
   request 0.49: nearest -> 0.172, stochastic -> 0.490
   request 0.51: nearest -> 0.828, stochastic -> 0.510
s=0.002: changed 98.2%, one step 3.6% of changed
   request 0.49: nearest -> 0.488, stochastic -> 0.490
   request 0.51: nearest -> 0.512, stochastic -> 0.510
```

작은 업데이트는 논문이 말하는 후반 단계 양상과 큰 점프를 보여 줍니다. 큰 업데이트에서는 변화가 여러 칸에 흩어지므로 가장 가까운 값 반올림이 문제를 일으키지 않습니다.

### 실제 체크포인트에서

같은 스캔을 텐서 단위로 스트리밍해서 몇 GB RAM 안에서 돌아가게 만든 버전입니다.

```python
# scan_pair.py — usage: python scan_pair.py parent.safetensors target-shard1.safetensors [...]
import sys, torch
from safetensors import safe_open
from bf16steps import phi, sr_bf16

parent = safe_open(sys.argv[1], "pt")
target = {k: h for h in (safe_open(p, "pt") for p in sys.argv[2:]) for k in h.keys()}
g = torch.Generator().manual_seed(42)
n = changed = one = le3 = 0
dw2 = j1 = 0.0
num = {(r, a): 0.0 for r in ("nearest", "stochastic") for a in (0.49, 0.51)}
for k in parent.keys():
    P, T = parent.get_slice(k), target[k].get_slice(k)
    rows = P.get_shape()[0]
    for r0 in range(0, rows, 2048):  # chunk rows to keep memory low
        pre = P[r0:r0 + 2048].reshape(-1)
        post = T[r0:r0 + 2048].reshape(-1).to(torch.bfloat16)  # FP32 targets: RN cast
        dL = (phi(post) - phi(pre)).abs()
        dW = post.double() - pre.double()
        n += dL.numel(); changed += int((dL > 0).sum())
        one += int((dL == 1).sum()); le3 += int(((dL > 0) & (dL <= 3)).sum())
        dw2 += dW.pow(2).sum().item(); j1 += dW[dL == 1].pow(2).sum().item()
        for a in (0.49, 0.51):
            v = post.float() - a * (post.float() - pre.float())
            for rule in ("nearest", "stochastic"):
                w = v.to(torch.bfloat16) if rule == "nearest" else sr_bf16(v, g)
                num[rule, a] += ((post.double() - w.double()) * dW).sum().item()

print(f"params {n/1e9:.2f}B, changed {changed/n:.1%}, one step {one/changed:.1%}, "
      f"<=3 steps {le3/changed:.1%}, J1 {j1/dw2:.3f}")
for (rule, a), x in num.items():
    print(f"{rule:>10} merge, parent share {a}: applied share {x/dw2:.3f}")
```

부모는 [DeepSeek-R1-Distill-Qwen-1.5B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B)(BF16), 타깃은 [DeepScaleR-1.5B-Preview](https://huggingface.co/agentica-org/DeepScaleR-1.5B-Preview)입니다. 타깃은 이 부모를 RL로 파인튜닝한 모델로 FP32로 배포되며, 여기서는 논문과 마찬가지로 BF16으로 변환했습니다. vCPU 2개에서 87초 걸렸습니다.

```text
params 1.78B, changed 22.6%, one step 63.9%, <=3 steps 84.3%, J1 0.713
   nearest merge, parent share 0.49: applied share 0.132
   nearest merge, parent share 0.51: applied share 0.868
stochastic merge, parent share 0.49: applied share 0.490
stochastic merge, parent share 0.51: applied share 0.510
```

논문 Table 1의 DeepScaleR 행은 바뀐 가중치 22.6%, 한 칸 63.9%, 세 칸 이내 84.3%, 병합 점프 0.74입니다. Appendix A에는 J1 = 0.713이 나옵니다. 모두 제 결과와 일치합니다(제 점프는 0.868 − 0.132 = 0.736). 비교를 위해 논문에 없는 쌍인 Qwen2.5-0.5B → Qwen2.5-0.5B-Instruct도 돌렸습니다. 바뀐 가중치 97.9%, 한 칸 4.2%, J1 0.003, 적용 비율 0.485/0.515가 나왔습니다. 의미 있는 점프가 없는 base→instruct 영역입니다.

DeepScaleR는 FP32로 배포되므로 "업데이트 크기가 가중치 크기에 비례하지 않는다"는 전제도 직접 확인할 수 있었습니다. 원소가 100만 개 이상인 행렬마다 부모 가중치의 지수로 그룹을 나누고(그룹당 가중치 1,000개 이상), 그룹 간 RMS FP32 업데이트의 최댓값/최솟값 비율을 계산했습니다. 크기 가중 중앙값은 1.05로, 논문이 보고한 값과 같습니다.

### 출력에서도 점프가 보일까?

부모 비율 0.49에서 병합 세 개(정확한 FP32, 가장 가까운 값 반올림 BF16, 확률적 반올림 BF16)를 만들고, 적용 비율 0.132에서도 FP32 병합을 하나 만들었습니다. 모두 FP32 forward로 실행했습니다(Transformers 5.27.1, 7 GB RAM에 맞추려고 모듈 단위로 가중치를 즉석에서 만들었으며, 스크립트는 여기 싣지 않았습니다). GSM8K 테스트 문제 첫 8개와 정답 풀이(1,413토큰)를 teacher forcing으로 넣었습니다. 토큰당 평균 KL(nats)은 다음과 같습니다.

| 비교 | KL |
|---|---|
| FP32@0.49 → 확률적 반올림 BF16@0.49 | 9.9e-6 |
| FP32@0.49 → 가장 가까운 값 반올림 BF16@0.49 | 2.0e-3 |
| FP32@0.132 → 가장 가까운 값 반올림 BF16@0.49 | 3.0e-4 |
| FP32@0.49 → DeepScaleR(BF16) / → 부모 | 7.1e-3 / 6.9e-3 |

가장 가까운 값 반올림은 요청한 병합에서 확률적 반올림보다 약 200배 멀리 떨어져 있습니다. 논문은 이 쌍에 대해 자체 설정에서 1,500배가 넘는다고 보고합니다. 제 텍스트와 토큰 수가 다르므로 방향만 비교해야 합니다. 이 KL은 요청한 병합에서 양 끝점까지 거리의 약 28%에 해당합니다. 가장 가까운 값으로 반올림한 모델은 요청한 비율의 FP32 병합보다 적용 비율의 FP32 병합에 7배 더 가깝습니다. 논문의 "모델은 실제로 담긴 비율대로 거절한다"는 주장을 logit 수준에서 확인한 셈입니다. 다만 0.132에 정확히 겹치지는 않습니다. 여러 칸 이동한 가중치는 여전히 0.49 근처에 있기 때문입니다.

## 트레이드오프와 한계

- **문제가 되는 경우.** 점프가 생기려면 한 칸짜리 변화가 많아야 합니다. 같은 부모 위에서 후반 RL, DPO, 안전 튜닝을 했고, 요청 비율이 정확히 0.5가 아닌 경우입니다. 단순한 50/50 평균은 괜찮습니다. ties-to-even 때문에 대략 반반으로 갈리기 때문입니다(논문의 주요 쌍에서 α_eff는 0.498~0.500). 논문이 조사한 공개 [MergeKit](https://arxiv.org/abs/2403.13257) 쌍 42개 중 12개는 적용 비율 점프가 0.1 이상이었고, 중앙값은 0.03이었습니다.
- **확률적 반올림은 잡음을 더합니다.** 가중치 단위로는 가장 가까운 값 반올림보다 L2 오차가 큽니다(제 실험에서 0.49 기준 42.5% 대 41.5%). 오차가 비편향이라 출력에서는 대부분 상쇄됩니다. 결과는 시드에 따라 달라집니다. 논문은 GSM8K 정확도의 시드 간 표준편차가 1.2~1.4%p라고 보고하며, 부모 비율 0.30에서 STEPMERGE가 FP32 실행 한 번보다 1.3%p 낮았습니다.
- **나중에 양자화해도 사라지지 않습니다.** 논문은 병합 결과를 INT8, FP8, INT4로 추가 양자화해도 적용 비율이 최대 0.010만 변한다고 보고합니다.
- **FP16 저장**은 가수 비트가 3개 더 많아 FP32에 더 가깝지만 FP16 커널이 필요합니다. 이를 다시 BF16으로 캐스팅하면 점프가 돌아옵니다.
- **증거의 범위.** 행동 평가는 추론과 안전에 한정되고, DeepSeek-R1 증류 계열 모델을 쓰며, 생성은 8B 이하 모델로만 했습니다. TIES/DARE는 가중치 수준에서만 측정했습니다. 위의 거절률, 답변 길이, 점수 수치는 모두 논문의 것입니다. 제가 재현한 것은 가중치 통계, 적용 비율, 그리고 logit 수준 KL 비교 하나입니다.

같은 구조로 논문의 두 번째 도구인 STEPZIP도 설명됩니다. 행렬마다 스케일 하나를 쓰는 부호 패치([BitDelta](https://arxiv.org/abs/2402.10193) 방식)는 큰 가중치를 넓은 간격 너머로 밀어내기에 너무 작습니다. 논문에 따르면 Skywork에서 바뀐 가중치의 44%가 부모 값으로 되돌아갑니다. 부모의 지수를 조건으로 ΔL을 무손실 부호화하면 원래 크기의 6~16%가 되고, 논문은 이것이 FM-Delta보다 21~34% 작다고 보고합니다. 동시기에 나온 [ULPack](https://arxiv.org/abs/2610.14184) 코덱도 부모의 지수를 조건으로 쓰며 크기가 비슷합니다. 앞부분 4~8%(방향, 그리고 텐서·지수별로 맞춘 step 수 하나)만으로도 이미 BF16 모델로 실행됩니다.

## 정리

- BF16에서 병합 결과는 병합 계수의 연속 함수가 아닙니다. 바뀐 가중치 대부분이 한 칸 차이라면, 가장 가까운 값 반올림이 그 전부를 한쪽으로 몰아 버립니다.
- 병합 모델을 배포하기 전에 적용 비율을 계산해서 요청한 비율과 비교하세요. 텐서마다 내적 한 번이면 되고, 추론은 필요 없습니다.
- 병합은 시드를 고정한 확률적 반올림으로 저장하거나, 마지막 캐스팅 전까지 FP32/FP16으로 유지하세요. 상대 L2 오차는 이 문제를 숨기므로 점검 기준으로 믿지 마세요.
- 파인튜닝이 어느 영역에 속하는지 보려면 step을 세 보세요(`phi(post) - phi(pre)`). 후반 단계 업데이트는 대부분 한 칸이고, base→instruct 업데이트는 그렇지 않습니다.

## 참고 자료

- Yu 외, "One BF16 Step Away: Why Model Merges Jump and Post-Training Updates Compress Well" (arXiv:2612.46812, 2026년 12월 29일): https://arxiv.org/abs/2612.46812
- Miahi & Belilovsky, "Understanding and Exploiting Weight Update Sparsity for Communication-Efficient Distributed RL": https://arxiv.org/abs/2602.03839
- Gupta 외, "Deep Learning with Limited Numerical Precision" (확률적 반올림): https://arxiv.org/abs/1502.02551
- Liu 외, "BitDelta: Your Fine-Tune May Only Be Worth One Bit": https://arxiv.org/abs/2402.10193
- Ashok, "ULPack: Reference-Conditioned Lossless Compression of Checkpoint Trajectories": https://arxiv.org/abs/2610.14184
- Goddard 외, "Arcee's MergeKit": https://arxiv.org/abs/2403.13257
- Wortsman 외, "Robust fine-tuning of zero-shot models" (WiSE-FT): https://arxiv.org/abs/2109.01903
- DeepScaleR-1.5B-Preview 모델 카드: https://huggingface.co/agentica-org/DeepScaleR-1.5B-Preview
- DeepSeek-R1-Distill-Qwen-1.5B: https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B
- Qwen2.5-0.5B-Instruct: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- GSM8K 데이터셋: https://huggingface.co/datasets/openai/gsm8k
