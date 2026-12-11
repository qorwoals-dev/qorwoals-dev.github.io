---
title: "Commitment tuning: 추론 모델 학습에서 SFT와 RL 사이를 잇는 손실 함수 다이얼 하나"
tags: [ml, reinforcement-learning, post-training, loss-functions]
english_post: /blog/commitment-tuning-jq-loss-between-sft-and-rl/
---

추론 모델을 어떻게 학습시키는지 찾아봤다면 표준 레시피를 본 적이 있을 것이다. 먼저 사람이 쓴 풀이로 지도 미세조정(SFT)을 하고, 그다음 검증 가능한 보상으로 강화학습(RLVR, 보통 GRPO)을 한다. 이 레시피는 잘 통하지만 두 가지 전제에 기대고 있다. SFT 단계에 쓸 rationale(단계별 풀이) 주석이 있어야 하고, 모델이 가끔이라도 정답을 맞혀야 RL이 강화할 대상이 생긴다.

2026년 12월 4일 Google Research 블로그에 Chu-Cheng Lin과 Eugene Ie가 쓴 [Commitment tuning: Training reasoning models without annotated rationales](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)라는 글이 올라왔다. 두 사람의 논문 [How Fast Should a Model Commit to Supervision?](https://arxiv.org/abs/2604.25907)(arXiv:2604.25907, 2026년 4월 첫 공개, 12월 9일 v4)을 요약한 글이다. 핵심 아이디어는 수식 한 줄로 끝난다. 파라미터 `q` 하나로 손실 함수를 RL과 최대우도 사이에서 옮길 수 있다는 것이다. 이 다이얼 하나로 왜 SFT가 RL보다 먼저 오는지가 설명되고, 풀이 없이 질문과 정답 쌍만으로도 학습할 수 있게 된다.

이 글에서는 노트북 CPU에서 돌아가는 작은 PyTorch 스크립트 세 개로 손실 함수, 그 그래디언트, cold start 논증을 차례로 따라간다. 스크립트 출력은 직접 돌린 결과이고, 실제 모델에 대한 수치는 모두 논문에서 가져왔다.

## 배경: 서로 무관해 보이는 두 손실

학습 쌍 `(x*, y*)`를 생각해 보자. rationale 없이 질문과 최종 정답만 있다. 추론 모델은 먼저 숨은 rationale `z`(chain of thought)를 샘플링하고, 그다음 답을 낸다. 가능한 모든 rationale에 대해 합친, 정답에 도달할 확률이 *성공 확률*이다.

```text
P = p(y* | x*) = sum over z of p(z | x*) * p(y* | x*, z)
```

논문은 `P` 위에 손실 두 개를 정의한다.

- **Exploitation 손실** `ℓ0 = 1 − P`. 보상이 exact match일 때 이 손실을 줄이는 것은 기대 보상을 키우는 것과 같고, REINFORCE와 GRPO가 최적화하는 목표가 바로 이것이다.
- **Density-estimation 손실** `ℓ1 = −log P`. rationale을 잠재 변수로 둔, 정답의 음의 로그 주변우도(marginal likelihood)다. 논문은 주석된 rationale로 하는 SFT가 이 값의 하한(ELBO)을 최적화한다는 것도 보인다.

즉 "RL"과 "SFT"는 한 축의 양 끝, `1 − P`와 `−log P`에 놓여 있다.

## J_Q 손실 계열

저자들은 두 끝을 잇기 위해 Tsallis q-로그 `ln_q(u) = (u^(1−q) − 1) / (1 − q)`를 쓴다. `q = 1`이면 평범한 `ln u`가 된다. 예제 하나에 대한 손실은 다음과 같다.

```text
ℓq = −ln_q(P) = (1 − P^(1−q)) / (1 − q),     q in [0, 1]
```

`q = 0`이면 `1 − P`(RL)이고, `q = 1`이면 `−log P`(최대우도)다. 이를 데이터셋 전체에 평균한 것이 J_Q 목적 함수다. 논문은 `q`를 *commitment*라고 부른다. 주어진 정답 레이블에 모델이 얼마나 강하게 매달리느냐를 뜻한다.

핵심 결과는 Proposition 2.2다. 연쇄 법칙에 따라 이 계열의 모든 손실은 그래디언트 방향이 같고 크기만 다르다.

```text
∇ℓq = P^(−q) · ∇ℓ0 = P^(1−q) · ∇ℓ1
```

RL과 비교하면 `ℓq`는 예제마다 그래디언트에 `P^(−q)`를 곱한다. 그래서 모델이 지금 가능성이 낮다고 보는 예제일수록 가장 크게 증폭된다. 블로그는 이것을 "Commitment q sets a per-example gradient amplification, the success probability raised to the power −q."라고 표현한다. 즉 q가 예제별 그래디언트 증폭률, 곧 성공 확률의 −q 제곱을 정한다는 뜻이다.

논문에 따르면 전역 learning rate로는 이런 효과를 낼 수 없다. Adam도 마찬가지인데, Adam은 예제별이 아니라 파라미터별로 정규화하기 때문이다. 증폭 폭은 엄청날 수 있다. 논문 Figure 1에 따르면 `P = 1e-9`일 때 `q = 0.75`는 policy gradient를 약 560만 배, `q = 1`은 약 10억 배 키운다.

## RL이 cold start에서 멈추는 이유

이제 예제 하나를 gradient flow(연속 시간 경사 하강)로 따라가 보자. 논문은 `dP/dt = P^(2−q) · ‖s‖²`를 유도한다. 여기서 `s`는 score `∇ log P`다. `P`가 아주 작은 상태에서 시작하면 지수 `2 − q`가 거의 모든 것을 정한다.

- `q = 0`이면 cold start를 벗어나는 데 `Ω(1/p0)` 시간이 걸린다(Theorem 3.1).
- `q = 1`이면 `Θ(log(1/p0))`다(Theorem 3.2).

`p0`는 시작 시점의 성공 확률이다. `p0`가 백만분의 일이라면 RL은 대략 백만 단위의 시간이 필요하고, 최대우도는 14 정도면 된다. 정답을 한 번도 내지 못하는 모델에 GRPO를 돌리면 아무 진전이 없는 이유, 그리고 일반적인 파이프라인에서 SFT가 먼저 오는 이유가 여기 있다.

논문 Appendix D.1의 워밍업 모델로 직접 확인해 볼 수 있다. 이 "모델"은 숫자 하나, `P = sigmoid(θ)`가 전부다. 아래 스크립트는 `ℓq`에 learning rate 1로 평범한 경사 하강을 돌리고, `P`가 0.5에 닿을 때까지 걸린 스텝 수를 센다. 그리고 부록에 나온 1차 근사 예측값, 즉 `p0^−(1−q) / (1−q)`(`q = 1`이면 `log(1/p0)`)과 나란히 출력한다.

```python
# Cold-start escape on the paper's scalar sigmoid model, P(theta) = sigmoid(theta).
# Python 3.10+, PyTorch 2.x (CPU). Plain gradient descent on l_q = -ln_q(P).
import math
import torch


def lq_loss(p, q):
    """Per-example J_Q loss: -ln_q(p) = (1 - p**(1-q)) / (1-q); -log(p) at q=1."""
    if q == 1.0:
        return -torch.log(p)
    return (1 - p ** (1 - q)) / (1 - q)


def steps_to_escape(p0, q, lr=1.0, target=0.5, max_steps=2_000_000):
    theta = torch.tensor(math.log(p0 / (1 - p0)), dtype=torch.float64, requires_grad=True)
    for step in range(max_steps):
        p = torch.sigmoid(theta)
        if p.item() >= target:
            return step
        loss = lq_loss(p, q)
        (grad,) = torch.autograd.grad(loss, theta)
        with torch.no_grad():
            theta -= lr * grad
    return None


def predicted(p0, q):
    """Leading-order escape time from the paper's sigmoid analysis (Appendix D.1)."""
    return math.log(1 / p0) if q == 1.0 else p0 ** -(1 - q) / (1 - q)


qs = [0.0, 0.25, 0.5, 0.75, 1.0]
print("p0      " + "".join(f"q={q:<11}" for q in qs))
for p0 in [1e-2, 1e-3, 1e-4]:
    row = [steps_to_escape(p0, q) for q in qs]
    print(f"{p0:<8g}" + "".join(f"{s:<13}" for s in row))
    print(" ~pred  " + "".join(f"{predicted(p0, q):<13.0f}" for q in qs))
```

Python 3.13, PyTorch 2.15.0(CPU)에서의 출력:

```text
p0      q=0.0        q=0.25       q=0.5        q=0.75       q=1.0        
0.01    110          47           22           11           6            
 ~pred  100          42           20           13           5            
0.001   1016         244          66           21           8            
 ~pred  1000         237          63           22           7            
0.0001  10022        1342         203          39           10           
 ~pred  10000        1333         200          40           9            
```

`p0`가 10배 작아질 때마다 `q = 0` 열은 10배씩 늘지만, `q = 1` 열은 2스텝 정도만 는다. 중간 `q` 값들은 `p0^−(1−q)`가 예측하는 대로 그 사이에 놓인다. 실제 LLM은 이 장난감보다 훨씬 더 차가운 상태에서 시작한다. 논문 추정에 따르면 태스크 프롬프트 없이는 기본 Qwen 3 0.6B가 첫 학습 배치에서 정확한 정답 completion을 낼 확률이 `1e-36`에서 `1e-19` 사이다.

## 대가: q가 높으면 노이즈까지 외운다

`q = 1`이 이렇게 빠르다면 왜 항상 쓰지 않을까? 증폭은 레이블이 맞는지 틀리는지 가리지 않기 때문이다. 모델이 가능성이 낮다고 보는 틀린 레이블도 맞는 레이블과 똑같이 증폭된다. 블로그의 요약은 이렇다. "High q escapes cold start fast but also memorizes noise; low q filters noise but cannot escape cold start." q가 높으면 cold start는 빨리 벗어나지만 노이즈도 외우고, q가 낮으면 노이즈는 걸러 내지만 cold start를 벗어나지 못한다는 것이다.

Theorem 2.1은 범주형 모델에서 이를 정확히 보여 준다. 어떤 입력에 대한 레이블 빈도가 `α_k`라면, J_Q를 최소화하는 분포는 escort distribution `θ_k ∝ α_k^(1/q)`다. `q = 1`이면 `α` 그대로이므로 틀린 레이블도 전부 포함된다. `q`가 작아질수록 확률 질량이 다수 정답 쪽으로 몰린다. 다음 스크립트는 입력 하나에 가능한 레이블 네 개를 두고(80%는 정답, 20%는 노이즈) Adam으로 J_Q를 최소화한 뒤 결과를 공식과 비교한다.

```python
# What does J_Q converge to when 20% of labels are wrong?
# One input, K=4 possible answers; answer 0 is right, answers 1-3 are label noise.
# Python 3.10+, PyTorch 2.x (CPU).
import torch

alpha = torch.tensor([0.80, 0.10, 0.05, 0.05], dtype=torch.float64)  # label frequencies


def lq_loss(p, q):
    if q == 1.0:
        return -torch.log(p)
    return (1 - p ** (1 - q)) / (1 - q)


def fit(q, steps=20_000, lr=0.05):
    logits = torch.zeros(4, dtype=torch.float64, requires_grad=True)
    opt = torch.optim.Adam([logits], lr=lr)
    for _ in range(steps):
        theta = torch.softmax(logits, dim=0)
        loss = (alpha * lq_loss(theta, q)).sum()  # J_Q = E_data[-ln_q P(label)]
        opt.zero_grad()
        loss.backward()
        opt.step()
    return torch.softmax(logits, dim=0).detach()


for q in [1.0, 0.75, 0.5, 0.25]:
    learned = fit(q)
    escort = alpha ** (1 / q) / (alpha ** (1 / q)).sum()  # Theorem 2.1
    print(f"q={q:<5} learned={learned.numpy().round(3)}  escort={escort.numpy().round(3)}"
          f"  mass on noise={1 - learned[0].item():.3f}")
```

```text
q=1.0   learned=[0.8  0.1  0.05 0.05]  escort=[0.8  0.1  0.05 0.05]  mass on noise=0.200
q=0.75  learned=[0.899 0.056 0.022 0.022]  escort=[0.899 0.056 0.022 0.022]  mass on noise=0.101
q=0.5   learned=[0.977 0.015 0.004 0.004]  escort=[0.977 0.015 0.004 0.004]  mass on noise=0.023
q=0.25  learned=[1. 0. 0. 0.]  escort=[1. 0. 0. 0.]  mass on noise=0.000
```

최대우도는 노이즈를 그대로 재현한다. `q = 0.75`만 돼도 노이즈가 절반으로 준다. 논문은 `q`를 샘플링 temperature에 비유하는데, 추론 시점이 아니라 학습 시점에 작동하는 temperature라는 것이다.

기존 파이프라인도 이렇게 설명된다. SFT는 cold start를 벗어나기 위한 딱 잘린 `q = 1` 단계이고, RL은 노이즈 섞인 정답 레이블에 더 매달리지 않도록 멈추는 `q = 0` 단계다. J_Q는 이 딱 잘린 전환을 다이얼로 바꾼다.

## 실제로 학습 가능하게 만들기: GARL

실제 LLM에서는 `P`를 계산할 수 없다. 가능한 모든 rationale에 대한 합이기 때문이다. 논문은 몬테카를로 추정량 두 개를 제시하는데, 주된 것은 **GARL**(Gradient-Amplified RL)이고 GRPO 방식의 학습 루프에 그대로 들어간다.

1. GRPO처럼 모델에서 rationale `z_m`을 `M`개 샘플링한다.
2. 각 rationale 뒤에 정답 `y*`를 teacher forcing해서 가중치 `w_m = p(y* | x*, z_m)`을 얻는다. 어떤 샘플도 스스로는 `y*`를 내지 못하는 상황에서도 이 값은 정확히 0이 되지 않는다.
3. `w_m`의 평균을 `P`의 추정값으로 쓰고, RL 그래디언트에 그 추정값의 `−q` 제곱을 곱한다.

논문의 Algorithm 1은 여기에 RLOO 같은 leave-one-out baseline과, teacher forcing한 정답 토큰에 대한 pathwise 항을 더한다. 또 `w_m`은 여러 토큰 확률의 곱이라 underflow가 나므로 가중치를 로그 공간에서 계산하라고 한다. 아래는 이 알고리즘을 내 나름대로 읽고, 그래디언트가 곧 추정량이 되는 surrogate loss로 옮긴 것이다. 모든 경우를 열거할 수 있을 만큼 작은 장난감 모델에서 정확한 그래디언트와 비교해 검증했다.

```python
# A GARL-style surrogate loss (after Algorithm 1 in arXiv:2604.25907), checked
# against the exact J_Q gradient on a toy model small enough to enumerate.
# Python 3.10+, PyTorch 2.x (CPU).
import math
import torch

torch.manual_seed(0)
K, V, Y_STAR = 6, 50, 7  # 6 possible rationales, 50 possible answers, correct answer id 7

# Toy "model": a policy over rationales z, then an answer distribution given z.
rationale_logits = torch.randn(K, dtype=torch.float64, requires_grad=True)
answer_logits = torch.randn(K, V, dtype=torch.float64, requires_grad=True)
params = [rationale_logits, answer_logits]


def exact_lq(q):
    """-ln_q P with P = sum_z p(z) p(y*|z), computed by enumerating all z."""
    log_p = torch.logsumexp(
        torch.log_softmax(rationale_logits, 0) + torch.log_softmax(answer_logits, 1)[:, Y_STAR], 0)
    p = log_p.exp()
    return -log_p if q == 1.0 else (1 - p ** (1 - q)) / (1 - q)


def garl_surrogate(log_p_z, log_w, q):
    """Surrogate whose gradient is the GARL estimate of grad l_q.

    log_p_z: (M,) log p(z_m | x) of the M sampled rationales (with grad)
    log_w:   (M,) log p(y* | x, z_m), teacher-forced answer log-prob (with grad)
    """
    M = log_w.shape[0]
    lw = log_w.detach()
    log_wbar = torch.logsumexp(lw, 0) - math.log(M)            # log of mean w (estimates P)
    others = lw.unsqueeze(0).expand(M, M).masked_fill(torch.eye(M, dtype=torch.bool), -math.inf)
    log_wbar_loo = torch.logsumexp(others, 1) - math.log(M - 1)  # leave-one-out means
    amp = torch.exp(lw - q * log_wbar)                          # w_m / wbar^q
    c = amp - torch.exp((1 - q) * log_wbar_loo)                 # centered weight (RLOO baseline)
    # score-function term + pathwise term; coefficients are constants (no grad)
    return -(c * log_p_z + amp * log_w).mean()


def garl_grad(q, M=32):
    z = torch.multinomial(torch.softmax(rationale_logits, 0).detach(), M, replacement=True)
    log_p_z = torch.log_softmax(rationale_logits, 0)[z]
    log_w = torch.log_softmax(answer_logits, 1)[z, Y_STAR]
    grads = torch.autograd.grad(garl_surrogate(log_p_z, log_w, q), params)
    return torch.cat([g.flatten() for g in grads])


def flat_grad(loss):
    return torch.cat([g.flatten() for g in torch.autograd.grad(loss, params)])


with torch.no_grad():
    P = exact_lq(1.0).neg().exp().item()
print(f"P(y*|x) = {P:.4f}")
g0 = flat_grad(exact_lq(0.0))
for q in [0.0, 0.75, 1.0]:
    exact = flat_grad(exact_lq(q))
    est = torch.stack([garl_grad(q) for _ in range(2000)]).mean(0)
    cos = torch.nn.functional.cosine_similarity(est, exact, dim=0).item()
    print(f"q={q:<4}  |grad|/|grad at q=0| = {exact.norm() / g0.norm():6.2f}"
          f"  (P^-q = {P ** -q:6.2f})   GARL vs exact: cos={cos:.4f}, "
          f"norm ratio={est.norm() / exact.norm():.3f}")
```

```text
P(y*|x) = 0.0237
q=0.0   |grad|/|grad at q=0| =   1.00  (P^-q =   1.00)   GARL vs exact: cos=1.0000, norm ratio=1.003
q=0.75  |grad|/|grad at q=0| =  16.58  (P^-q =  16.58)   GARL vs exact: cos=0.9999, norm ratio=0.985
q=1.0   |grad|/|grad at q=0| =  42.26  (P^-q =  42.26)   GARL vs exact: cos=0.9997, norm ratio=0.984
```

두 가지가 보인다. 첫째, 정확한 그래디언트의 크기는 Proposition 2.2대로 정확히 `P^(−q)`배 커진다. 둘째, 평균 낸 GARL 추정값은 실제 그래디언트와 방향이 같지만 `q > 0`에서는 크기가 1.5% 정도 작다. 논문의 Theorem 4.1과 부합하는 결과다. GARL은 같은 샘플로 만든 `P` 추정값으로 나누기 때문에 `q / (M · P^q)` 수준의 유한 샘플 편향이 있다. `q = 0`에서는 편향이 정확히 0이다. 내 장난감은 따뜻한 상태(`P ≈ 0.02`)다. 실제 cold start 수준의 `P`에서는 편향과 분산이 모두 커지는데, 논문에서 중간 `q`가 가장 잘 나온 이유 중 하나가 이것이다.

실무 팁 하나. 논문의 실험에서는 Algorithm 1이 업데이트를 `M^q`로도 나눠서 각 advantage를 `[−1, 1]` 범위 안에 묶어 둔다. 위 코드에서는 실제 그래디언트와 바로 비교할 수 있도록 이 부분을 뺐다.

## 실제 모델에서 논문이 보고한 결과

실험은 FinQA, HotPotQA, MuSiQue에서 exact-match 보상으로 진행했고, *태스크 프롬프트는 전혀 쓰지 않았다*. 질문과 정답을 한 줄로 이어 붙인 쌍만 썼다. 아래 수치는 내 것이 아니라 논문(Table 1, Table 2)의 것이다.

- **Cold start:** GRPO는 Qwen 3 0.6B, Qwen 3 8B, Gemma 4 E4B 모두에서 모든 지표가 0이었다. GARL은 모델에 따라 다른 임계값을 넘으면 cold start를 벗어났다. Qwen 3 0.6B는 `q ≥ 0.75`, Qwen 3 8B는 `q ≥ 0.85`였고, Gemma 4 E4B는 FinQA와 HotPotQA에서 `q ≥ 0.5`, MuSiQue에서 `q ≥ 0.75`였다.
- **프롬프트를 쓴 GRPO와 비교:** Qwen 3 0.6B에서 프롬프트 없이 `q = 0.75`로 돌린 GARL은, 프롬프트와 재설계된 보상(reshaped reward)을 쓴 GRPO보다 majority-vote@16이 FinQA, HotPotQA, MuSiQue에서 각각 +1.5, +2.0, +1.6포인트 높았다. pass@1은 비슷한 수준이었다(+0.4, +0.2, −1.4).
- **레이블 노이즈:** FinQA 정답의 20%를 틀린 답으로 바꿨을 때(Qwen 3 0.6B) `q = 1`은 pass@1이 6.3포인트 떨어졌고(21.9 → 15.6), `q = 0.75`는 0.9포인트 떨어졌다(30.5 → 29.6).
- 대부분의 설정에서 가장 좋은 run은 `q = 1`보다 낮은 값이었다.

## 한계와 언제 신경 써야 하는가

저자들은 적용 범위를 솔직하게 밝힌다(논문 Section I).

- 실험 대부분과 여러 seed로 돌린 결과 전부가 Qwen 3 0.6B에서 나왔다. 8B와 Gemma는 seed 하나로만 돌렸고, 모든 run은 검증 데이터로 고른 고정 `q`를 썼다. 저자들이 제안하는 `q` annealing 스케줄은 아직 검증되지 않았다.
- 기본 learning rate에서는 입력에 프롬프트를 붙였을 때나 cold start를 벗어난 뒤에 GARL이 불안정해질 수 있다. learning rate를 낮추면 나아졌지만 완전히 해결되지는 않았다.
- 이 추정량들은 정답 문자열 하나를 teacher forcing한다. 그래서 GRPO와 달리, 여러 정답 형식을 인정해 주는 verifier의 덕을 보지 못한다.
- 이론은 exact-match 지도 학습과, 예제 하나에 대한 단순화된 gradient flow를 다룬다. 일반적인 보상은 아직 열린 문제다.
- 블로그 글이나 논문에서 연결된 공식 코드는 찾지 못했다.

학생이나 앱 개발자라면 추론 모델을 처음부터 학습시킬 일은 아마 없을 것이다. 하지만 작은 모델을 자기 질문-정답 데이터로 미세조정할 일은 생길 수 있다. 고객 문의 티켓, 도메인 퀴즈, 정형화된 정보 추출 같은 경우다. 그럴 때 이 논문이 짚은 문제는 실제로 겪게 된다. 정답은 있는데 풀이 과정은 없고, 기본 모델은 정확한 형식을 거의 맞히지 못해서 평범한 GRPO는 보상을 한 번도 받지 못한다. GARL을 쓰지 않더라도 일반적인 교훈은 남는다. **각 예제가 얼마나 세게 당길지는 손실 함수가 정하고, 드물지만 맞는 예제와 드물지만 틀린 예제는 똑같은 방식으로 당긴다.**

## 정리

- `ℓq = −ln_q(P)`는 RL(`q = 0`, 손실 `1 − P`)과 주변 최대우도(`q = 1`, 손실 `−log P`)를 한 축 위에 올려놓는다. 모든 손실이 같은 그래디언트 방향을 공유하고, 크기만 `P^(−q)`배 달라진다.
- 이 배율이 cold start 탈출 시간을 정한다. RL은 `Ω(1/p0)`, 최대우도는 `Θ(log 1/p0)`다. 틀린 레이블을 얼마나 빨리 외우는지도 같은 배율이 정한다.
- SFT 후 RL은 `q = 1`에서 `q = 0`으로 넘어가는 특수한 경우다. 중간 `q`를 쓰면 한 단계에서 두 역할을 함께 할 수 있다.
- GARL은 이를 teacher forcing한 정답 가중치를 쓰는 GRPO 방식의 추정량으로 바꾼다. `q > 0`이면 유한한 `M`에서 편향이 있고, 내 장난감 실험에서는 약 1.5%로 나타났다.
- 지금까지의 실험 근거는 QA 벤치마크 세 개와 모델 세 개에서 나왔고, 대부분 seed 하나로 돌린 결과다.

## References

- Google Research blog, "Commitment tuning: Training reasoning models without annotated rationales" (Dec 4, 2026): https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/
- Chu-Cheng Lin, Eugene Ie, "How Fast Should a Model Commit to Supervision? Training Reasoning Models on the J_Q Loss Continuum," arXiv:2604.25907: https://arxiv.org/abs/2604.25907
- Zhihong Shao et al., "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models" (introduces GRPO): https://arxiv.org/abs/2402.03300
- PyTorch: https://pytorch.org/
