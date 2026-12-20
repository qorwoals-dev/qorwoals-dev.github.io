---
title: "LLM 심판을 다수결로 돌리면 오히려 나빠질 수 있다: '한 번 샘플링보다 절대 나쁘지 않다'는 보장의 대가"
tags: [ml, llm-as-a-judge, self-consistency, test-time-compute]
english_post: /blog/repeated-queries-majority-vote-dominance-llm-judges/
---

작은 로컬 모델을 심판(judge)으로 쓰고 있다면, 같은 질문을 여러 번 샘플링해서 다수결로 판정하는 것은 공짜로 신뢰도를 올리는 방법처럼 보입니다. self-consistency 이후로 거의 표준이 된 방식이고, 로컬 GPU에서는 샘플 몇 개를 더 뽑는 비용도 크지 않습니다.

문제는 가정 하나에 있습니다. 다수결이 어떤 문항의 정확도를 올려 주려면, 모델이 *바로 그 문항에서* 정답을 더 자주 말해야 합니다. 평균 정확도가 60 %인 심판도 특정 문항에서는 70 %의 확률로 틀릴 수 있고, 다수결은 그 문항의 정확도를 0 % 쪽으로 밀어 버립니다.

2026년 12월 17일에 공개된 논문 [When can repeated queries dominate a single query?](https://arxiv.org/abs/2612.29194)(Yuxuan Han, Zhongyuan Lyu, Xiaocong Xu, Zhengyuan Zhou)는 이 실패를 정면으로 다룹니다. 모델이 "평균적으로 찍기보다 낫다"는 것만 알 때, 문항당 한 번 샘플링하는 것보다 *절대 나빠지지 않는다*는 보장을 가진 집계 규칙은 어떤 모양이어야 하는지 묻습니다. 답은 정확하고, 의외이며, 비쌉니다.

아래에서는 논문의 최적 규칙을 직접 구현하고, 논문에 나온 정확한 수치 몇 개를 재현한 뒤, Qwen2.5-0.5B-Instruct로 한국어 예/아니오 문항 200개를 돌려 봅니다. 논문은 LLM 실험이 없는 순수 이론 논문이므로, 한국어 실험은 전부 제가 따로 한 것입니다.

## 배경: 다수결이 도움이 될 때와 해가 될 때

다수결이 통하는 고전적인 근거는 콩도르세 배심원 정리입니다. 서로 독립인 K개의 답이 각각 같은 확률 p > 1/2로 맞는다면, K가 커질수록 다수결이 맞을 확률은 1로 갑니다. p < 1/2이면 0으로 갑니다.

실제 평가 세트에는 두 종류의 문항이 섞여 있습니다. 논문의 Example 1이 이 문제를 보여 주는 가장 작은 예입니다. 모델이 1번 문항에는 0.9, 2번 문항에는 0.7의 확률로 "예"라고 답한다고 합시다.

- 두 정답이 모두 "예"라면 문항당 한 번 샘플링의 평균 정확도는 80 %이고, 다수결은 정확도를 100 % 쪽으로 끌어올립니다.
- 정답이 "예"와 "아니오"라면 한 번 샘플링의 정확도는 여전히 60 %로 찍기보다 낫습니다. 그런데 다수결은 2번 문항을 0 %로 몰아가고, 평균 정확도는 50 %로 떨어집니다.

두 경우 모델의 답변 분포는 똑같으므로, 레이블 없이는 지금 어느 쪽 세계에 있는지 알 수 없습니다. Chen et al.(2024)은 LLM 호출 횟수를 늘리면 다수결 정확도가 올라갔다가 다시 떨어질 수 있다고 보고했습니다. 쉬운 문항과 어려운 문항이 반대 방향으로 움직이기 때문입니다. Liu(2026)는 이진 다수결에서 표를 늘리는 것이 언제 도움이 되고, 언제 해가 되고, 언제 방향이 바뀌는지를 정확히 분류합니다. Bahuguna(2026)는 Qwen2.5-7B에서 다수결이 GPQA Diamond 문제의 56.6 %에서 문제별 정확도를 낮춘다고 보고합니다.

## 모델: 레이블 없이 정의하는 '지배'

논문은 답을 +1/−1로 표기합니다. 문항 i에서 모델 답변의 평균은 알 수 없는 값 μᵢ입니다(μᵢ = 2·P(예) − 1). 실제 정답은 고정되어 있을 수도, 무작위일 수도 있으며 평균은 θᵢ입니다. 유일한 가정은 **평균적 유능성**입니다. 모든 문항에 대한 μᵢθᵢ의 합이 양수라는 뜻이고, 이는 문항당 한 번 샘플링이 평균적으로 찍기보다 낫다는 말과 같습니다. 이 한 번 샘플링 절차를 *기준선*이라고 부릅니다.

어떤 절차가 평균적 유능성을 만족하는 *모든* μ와 θ에서 기대 정확도가 기준선 이상이면, 그 절차는 기준선을 **지배(dominate)**한다고 합니다. 보이지 않는 정답에 대한 최악의 경우 보장입니다.

첫 번째 결과(Proposition 2.5)는 깔끔한 특성화입니다. 어떤 절차가 기준선을 지배할 필요충분조건은, 모든 μ ≠ 0에 대해 기대 예측 벡터가 다음 형태인 것입니다.

- ψ(μ) = c(μ) · μ, 단 1 ≤ c(μ) ≤ 1 / max|μᵢ|.

말로 풀면, 안전한 절차는 **모든 문항의 '찍기 대비 우위'를 같은 배율로만 키울 수 있습니다**. 문항마다 다르게 밀어 주면, 그 방향을 벌주는 θ가 반드시 존재합니다. 다수결은 확신이 강한 문항을 불확실한 문항보다 훨씬 더 키우기 때문에 이 조건을 통과하지 못합니다.

상한 1 / max|μᵢ|는 우위가 가장 큰 문항을 확실한 답으로 밀어붙였을 때 도달합니다. 논문은 이를 오라클이라고 부르며, 쿼리를 무제한으로 써도 실제 절차로는 도달할 수 없음을 보입니다(Proposition 2.6).

실무에서 중요한 구조적 사실이 두 가지 더 있습니다(Proposition 2.7, Proposition 4.1).

- 쿼리 예산이 유한하면 c(μ) − 1은 반드시 Q(μ) = ∏(1 − μⱼ²)라는 인수를 포함합니다. 즉 **단 하나의 문항이라도** 답이 결정적이면(|μⱼ| = 1), 어떤 지배 절차도 컬렉션의 **어느 문항에서도** 기준선을 개선할 수 없습니다.
- n개 문항에 총 B번의 쿼리를 쓸 때, B ≤ 2n이면 개선이 불가능합니다(Proposition 4.1). 엄밀한 개선은 B = 2n + 1에서 처음 가능해집니다.

## 샘플 수가 고정되었을 때의 최적 규칙

모든 문항을 K번(홀수) 샘플링한다고 합시다. uᵢ는 "예" 답의 개수, mᵢ = min(uᵢ, K − uᵢ)는 소수 의견의 개수입니다. 논문은 문항별 한계값을 다음과 같이 정의합니다.

- D_K(m) = 2·(C(K,0) + … + C(K,m)) / C(K,m) − 1

이 값은 m이 클수록 커집니다. 만장일치 문항은 D_K(0) = 1이고, 표가 갈릴수록 더 크게 증폭할 수 있습니다. K번 다수결의 기댓값은 정확히 μ · E[D_K(u)]이므로, D_K는 다수결이 한 문항에서 만들어 내는 증폭률이라고 볼 수 있습니다.

**Algorithm 1**(Theorem 3.1)은 *모든* 문항에 걸친 최소 소수 의견 수 m\*를 구하고, 모든 문항을 D_K(m\*)만큼 증폭합니다. 그리고 기대 증폭률이 모든 문항에서 같아지도록 정확한 보정항(식 3.7)을 더합니다. 출력은 [−1, 1] 범위의 *점수* fᵢ이고, 규칙은 (1 + fᵢ)/2의 확률로 "예"를 예측합니다. 공통 배율은 c\*(μ) = E[minⱼ D_K(uⱼ)]이며, 정리에 따르면 같은 샘플 수 제한 안에서 이보다 큰 배율을 갖는 지배 절차는 어떤 μ에서도 없습니다.

직관적이지 않은 결과가 세 가지 있습니다.

1. **만장일치 문항 하나가 규칙을 꺼 버립니다.** 어느 문항이든 K개의 답이 모두 같으면 m\* = 0, D_K(0) = 1이 되고, 모든 문항이 무작위 샘플 하나로 되돌아갑니다.
2. **점수가 소수 의견 쪽을 고를 수도 있습니다.** K = 11에서 한 문항이 7–4, 다른 문항이 6–5로 갈리면 6–5 문항의 점수는 −31/1155가 됩니다. 규칙은 51.34 %의 확률로 소수 의견을 고릅니다. 문항 간 증폭률을 똑같이 유지하기 위한 대가입니다.
3. **당연해 보이는 추정량은 보장을 깹니다.** 표본 평균을 그대로 넣는 플러그인 규칙(x̄ᵢ / max|x̄ⱼ| 예측)은 K → ∞에서 오라클로 수렴하지만, K = 5에서 이미 지배에 실패합니다. 논문은 기준선의 위험이 0.498이고 플러그인의 위험이 0.4991747106인 μ와 θ를 제시합니다.

## Algorithm 1 다시 구현하기

같은 샘플 수 공식(3.7)은 거의 그대로 코드로 옮겨집니다. 논문의 유리수 값과 자릿수까지 비교할 수 있도록 정확한 분수 연산을 썼습니다.

```python
# vote.py -- majority vote vs. the dominating rule of Han et al. (arXiv:2612.29194)
# Python 3.13, NumPy 2.x; exact rational arithmetic via fractions.
from fractions import Fraction as F
from math import comb
import itertools
import numpy as np

def D(K, u):
    """Single-question bound D_K(u), eq. (3.5); K odd. Symmetric in u <-> K-u."""
    m = min(u, K - u)
    return F(2 * sum(comb(K, w) for w in range(m + 1)), comb(K, m)) - 1

def scores(u, K):
    """Algorithm 1 with equal odd caps K, eq. (3.7).
    u[i] = number of 'yes' answers out of K for question i.
    Returns f[i] = E[prediction_i | counts]; predict 'yes' w.p. (1 + f[i]) / 2."""
    xbar = [F(2 * ui - K, K) for ui in u]
    m = [min(ui, K - ui) for ui in u]
    ms = min(m)
    Ds = D(K, ms)
    xmax = max(abs(x) for x in xbar)
    f = []
    for x, mi in zip(xbar, m):
        sign = 1 if x > 0 else -1
        corr = sign * (-1) ** (mi - ms) * F(comb(K, ms), comb(K, mi)) * (1 - Ds * xmax)
        f.append(Ds * x + corr)
    return f

def predict(u, K, rng):
    """Draw the +1/-1 predictions of Algorithm 1 from the counts u."""
    f = np.array([float(v) for v in scores(u, K)])
    return np.where(rng.random(len(u)) < (1 + f) / 2, 1, -1)
```

먼저 위에서 인용한 Figure 2의 값들입니다.

```python
from vote import D, scores
from fractions import Fraction as F
print("D_5:", [str(D(5, u)) for u in range(3)])
# Figure 2 cells: (row question = smaller margin, column = larger margin), n = 2
for K, row, col in [(5, 3, 4), (7, 4, 5), (11, 6, 7)]:
    f_row = scores([row, col], K)[0]
    print(f"K={K:2d} split {row}-{K-row} vs {col}-{K-col}: f = {f_row} = {float(f_row):+.4f}, "
          f"P(yes) = {float((1 + f_row) / 2):.4%}")
```

```text
D_5: ['1', '7/5', '11/5']
K= 5 split 3-2 vs 4-1: f = 1/5 = +0.2000, P(yes) = 60.0000%
K= 7 split 4-3 vs 5-2: f = 11/105 = +0.1048, P(yes) = 55.2381%
K=11 split 6-5 vs 7-4: f = -31/1155 = -0.0268, P(yes) = 48.6580%
```

세 점수 모두 논문의 Figure 2와 일치하고, 1 − 48.6580 % = 51.34 %도 논문의 소수 의견 확률과 같습니다.

다음은 모든 카운트 벡터에 대한 정확한 기댓값을 유리수로 계산한 것입니다.

```python
# Exact expectations over all count vectors u ~ Bin(K, p_i), p_i = (1 + mu_i) / 2.
import itertools
from fractions import Fraction as F
from math import comb
from vote import D, scores

def pmf(K, p, u):
    return comb(K, u) * p**u * (1 - p)**(K - u)

def mean_prediction(mu, K, rule):
    p = [(1 + m) / 2 for m in mu]
    psi = [F(0)] * len(mu)
    for u in itertools.product(range(K + 1), repeat=len(mu)):
        w = 1
        for pi, ui in zip(p, u):
            w *= pmf(K, pi, ui)
        for i, fi in enumerate(rule(list(u), K)):
            psi[i] += w * fi
    return psi

def plug_in(u, K):
    x = [F(2 * ui - K, K) for ui in u]
    return [xi / max(abs(v) for v in x) for xi in x]

def majority(u, K):
    return [F(1 if 2 * ui > K else -1) for ui in u]

# 1) Appendix A.2: plug-in rule, K = 5, mu = (4/5, 2/5)
mu = [F(4, 5), F(2, 5)]
psi = mean_prediction(mu, 5, plug_in)
print("plug-in psi       :", [str(v) for v in psi])
print("plug-in psi/mu    :", [float(a / b) for a, b in zip(psi, mu)])
theta = [F(51, 100), F(-1)]
R0 = F(1, 2) - sum(m * t for m, t in zip(mu, theta)) / 4
Rp = F(1, 2) - sum(s * t for s, t in zip(psi, theta)) / 4
print("R0 =", R0, "=", float(R0), "| R_plug-in =", Rp, "=", float(Rp))

# 2) Algorithm 1: common factor for every question
for mu, K in [([F(4, 5), F(2, 5)], 5), ([F(9, 10), F(-3, 10), F(1, 2)], 7), ([F(3, 5), F(-3, 5)], 11)]:
    psi = mean_prediction(mu, K, scores)
    print(f"K={K}, mu={[str(m) for m in mu]}: psi/mu =", [float(a / b) for a, b in zip(psi, mu)])

# 3) plain majority and majority-or-random (majority on the questions with the
#    largest margin, one random response elsewhere: conditional mean = sample mean)
mu = [F(4, 5), F(2, 5)]
print("majority K=5: psi/mu =", [float(a / b) for a, b in zip(mean_prediction(mu, 5, majority), mu)])

# majority-or-random
def maj_or_rand(u, K):
    x = [F(2 * ui - K, K) for ui in u]
    top = max(abs(v) for v in x)
    return [F(1 if xi > 0 else -1) if abs(xi) == top else xi for xi in x]

for K in (5, 7):
    psi = mean_prediction(mu, K, maj_or_rand)
    print(f"majority-or-random K={K}: psi/mu =", [float(a / b) for a, b in zip(psi, mu)])
```

```text
plug-in psi       : ['11686447/12500000', '11837647/25000000']
plug-in psi/mu    : [1.1686447, 1.1837647]
R0 = 249/500 = 0.498 | R_plug-in = 2495873553/5000000000 = 0.4991747106
K=5, mu=['4/5', '2/5']: psi/mu = [1.1644489, 1.1644489]
K=7, mu=['9/10', '-3/10', '1/2']: psi/mu = [1.0801500694881379, 1.0801500694881379, 1.0801500694881379]
K=11, mu=['3/5', '-3/5']: psi/mu = [1.3416770057998644, 1.3416770057998644]
majority K=5: psi/mu = [1.2286, 1.6846]
majority-or-random K=5: psi/mu = [1.1644489, 1.1644489]
majority-or-random K=7: psi/mu = [1.1879554348, 1.1604042244]
```

- 플러그인 규칙의 기대 예측값과 두 위험값은 논문 Appendix A.2의 값과 **정확히** 같습니다. 두 배율(1.1686과 1.1838)이 다르므로 공통 배율이 아닙니다.
- Algorithm 1은 부호가 섞인 세 문항 경우를 포함해 세 경우 모두에서 하나의 공통 배율을 줍니다.
- 일반 다수결은 두 문항을 각각 1.23배, 1.68배로 키웁니다. 최악의 θ가 벌주는 바로 그 불균등한 밀어주기입니다.
- "우위가 가장 큰 문항은 다수결, 나머지는 무작위 샘플 하나" 규칙은 K = 5에서는 Algorithm 1과 같지만 K = 7에서는 다릅니다. 논문의 서술과 같습니다.

마지막으로 Example 1을 샘플 수에 따라 계산했습니다(논문 Figure 1의 설정). 정확한 이항 합으로 구했습니다.

```python
# fig1.py -- Example 1 of the paper: two questions, P(yes) = 0.9 and 0.7.
from math import comb
from vote import D

p = [0.9, 0.7]
mu = [2 * q - 1 for q in p]                      # 0.8, 0.4

def pmf(K, q, u):
    return comb(K, u) * q**u * (1 - q)**(K - u)

def maj_yes(K, q):                               # P(majority of K says yes)
    return sum(pmf(K, q, u) for u in range(K // 2 + 1, K + 1))

def c_star(K):                                   # E[min(D_K(u1), D_K(u2))], eq. (3.10)
    return sum(pmf(K, p[0], a) * pmf(K, p[1], b) * float(min(D(K, a), D(K, b)))
               for a in range(K + 1) for b in range(K + 1))

print(" K | yes/yes: majority  Alg.1 | yes/no: majority  Alg.1")
for K in (1, 3, 5, 11, 25, 51, 101):
    c = c_star(K)
    a_maj = (maj_yes(K, p[0]) + maj_yes(K, p[1])) / 2
    b_maj = (maj_yes(K, p[0]) + 1 - maj_yes(K, p[1])) / 2
    a_alg = 0.5 + c * (mu[0] + mu[1]) / 4        # accuracy = 1/2 + theta.psi / (2n)
    b_alg = 0.5 + c * (mu[0] - mu[1]) / 4
    print(f"{K:3d} |        {a_maj:.4f}  {a_alg:.4f} |       {b_maj:.4f}  {b_alg:.4f}")
print("oracle |               %.4f |               %.4f" %
      (0.5 + (mu[0] + mu[1]) / (4 * 0.8), 0.5 + (mu[0] - mu[1]) / (4 * 0.8)))
```

```text
 K | yes/yes: majority  Alg.1 | yes/no: majority  Alg.1
  1 |        0.8000  0.8000 |       0.6000  0.6000
  3 |        0.8780  0.8340 |       0.5940  0.6113
  5 |        0.9142  0.8493 |       0.5773  0.6164
 11 |        0.9607  0.8657 |       0.5390  0.6219
 25 |        0.9913  0.8733 |       0.5087  0.6244
 51 |        0.9993  0.8749 |       0.5007  0.6250
101 |        1.0000  0.8750 |       0.5000  0.6250
oracle |               0.8750 |               0.6250
```

"예/아니오" 세계에서 다수결은 0.60에서 0.50으로 미끄러지고, Algorithm 1은 오라클 값 0.625로 올라갑니다. "예/예" 세계에서는 Algorithm 1이 0.875에서 멈추는 반면 다수결은 1.000에 도달합니다. 이 차이가 다수결이 역효과를 내는 세계에 대비한 보험료입니다.

## 실제 작은 모델: 한국어 예/아니오 문항 200개

이 보장이 실제 모델에서 얼마의 가치가 있는지 보려고, KoBEST BoolQ(한국어 지문 + 예/아니오 질문) 200문항에 Qwen2.5-0.5B-Instruct를 돌렸습니다. 심판 벤치마크는 아니지만, 이진 합격/불합격 판정과 구조가 같습니다. 샘플링은 하지 않았습니다. 각 문항에서 온도 1일 때 첫 토큰이 `Yes`일 확률과 `No`일 확률을 정확히 읽었으므로, 문항별 정확도와 아래의 모든 기댓값은 정확한 값입니다. 다음 토큰 확률 질량의 평균 99.2 %가 이 두 토큰에 있었고, 둘 사이에서 다시 정규화했습니다.

```python
# judge_probs.py -- exact P(Yes) of a small model on KoBEST BoolQ (Korean yes/no).
# torch 2.16.0+cpu, transformers 5.27.1, datasets 5.2.0
import json
import torch
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen2.5-0.5B-Instruct"
N = 200
torch.set_num_threads(2)

tok = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).eval()
yes_id, no_id = tok.encode("Yes")[0], tok.encode("No")[0]

ds = load_dataset("skt/kobest_v1", "boolq", split="test").shuffle(seed=0).select(range(N))
rows = []
for ex in ds:
    msgs = [{"role": "user", "content":
             f"다음 글을 읽고 질문에 답하세요.\n\n글: {ex['paragraph']}\n\n"
             f"질문: {ex['question']}\n\nYes 또는 No로만 답하세요."}]
    ids = tok.apply_chat_template(msgs, add_generation_prompt=True, return_tensors="pt", return_dict=True)
    with torch.no_grad():
        logits = model(**ids).logits[0, -1]
    probs = torch.softmax(logits, dim=-1)           # temperature 1
    p_yes, p_no = probs[yes_id].item(), probs[no_id].item()
    rows.append({"p_yes": p_yes / (p_yes + p_no),   # renormalised over {Yes, No}
                 "mass": p_yes + p_no, "label": ex["label"]})

json.dump(rows, open("judge_probs.json", "w"))
print("Yes/No token ids:", yes_id, no_id)
print("mean probability mass on {Yes, No}:", sum(r["mass"] for r in rows) / N)
```

2코어 CPU에서 7분 24초 걸렸습니다. 분석 스크립트는 정확한 정확도를 계산합니다. Algorithm 1에 대해서는 최소 소수 의견 수의 분포로 c\*(μ) = E[minⱼ D_K(uⱼ)]를 구하고, 다섯 문항에 대한 `predict()` 몬테카를로 실행으로 이 닫힌 형태를 검증합니다.

```python
# analyze.py -- exact expected accuracy of single query, majority of K, and Algorithm 1.
import json
from math import comb
import numpy as np
from vote import D, predict

rows = json.load(open("judge_probs.json"))
p = np.array([r["p_yes"] for r in rows])             # P(answer = Yes)
y = np.array([1 if r["label"] == 1 else -1 for r in rows])
mu = 2 * p - 1                                        # response mean in {-1, +1} coding
n = len(rows)
pc = np.where(y == 1, p, 1 - p)                       # P(a single answer is correct)

def maj_correct(q, K):                                # P(majority of K answers is correct)
    return sum(comb(K, j) * q**j * (1 - q)**(K - j) for j in range(K // 2 + 1, K + 1))

def c_star(mu, K):                                    # eq. (3.10): E[min_j D_K(u_j)]
    pp = (1 + mu) / 2
    # P(m_j >= m) for minority count m_j = min(u_j, K - u_j)
    def tail(m):
        return np.array([sum(comb(K, u) * q**u * (1 - q)**(K - u)
                             for u in range(m, K - m + 1)) for q in pp])
    c = 0.0
    for m in range(K // 2 + 1):
        p_ge = np.prod(tail(m))
        p_ge_next = np.prod(tail(m + 1)) if m < K // 2 else 0.0
        c += float(D(K, m)) * (p_ge - p_ge_next)
    return c

print(f"n = {n}, items where one answer is right more often than not: {(pc > 0.5).sum()}")
print(f"single answer      : {pc.mean():.4f}")
for K in (3, 5, 9, 25):
    print(f"majority of K={K:<3}: {np.mean([maj_correct(q, K) for q in pc]):.4f}")
for K in (3, 5, 9, 25):
    c = c_star(mu, K)
    no_unanimous = np.prod(1 - p**K - (1 - p)**K)
    print(f"Algorithm 1, K={K:<3}: {0.5 + c * (y @ mu) / (2 * n):.4f}  (c* = {c:.8f}, "
          f"P(no question unanimous) = {no_unanimous:.1e})")
print(f"oracle bound       : {0.5 + (y @ mu) / (2 * n * np.abs(mu).max()):.4f}  (max|mu| = {np.abs(mu).max():.4f})")

for name, mask in [("right more often than not", pc > 0.5), ("wrong more often than not", pc < 0.5)]:
    print(f"  {name}: n={mask.sum()}, single={pc[mask].mean():.4f}, "
          f"majority K=25={np.mean([maj_correct(q, 25) for q in pc[mask]]):.4f}, "
          f"true answer Yes={(y[mask] == 1).sum()}")
print(f"expected share of Yes answers {p.mean():.3f}, share of Yes labels {(y == 1).mean():.3f}")

# Monte Carlo check of the closed form on 5 items, K = 5
rng = np.random.default_rng(0)
sub = slice(0, 5)
c = c_star(mu[sub], 5)
acc = []
for _ in range(100_000):
    u = rng.binomial(5, p[sub])
    acc.append(np.mean(predict(list(u), 5, rng) == y[sub]))
print(f"5 items, K=5: closed form {0.5 + c * (y[sub] @ mu[sub]) / 10:.4f}, "
      f"simulated {np.mean(acc):.4f}, single answer {pc[sub].mean():.4f}")
```

```text
n = 200, items where one answer is right more often than not: 128
single answer      : 0.5789
majority of K=3  : 0.5998
majority of K=5  : 0.6104
majority of K=9  : 0.6213
majority of K=25 : 0.6354
Algorithm 1, K=3  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 8.2e-68)
Algorithm 1, K=5  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 1.2e-40)
Algorithm 1, K=9  : 0.5789  (c* = 1.00000000, P(no question unanimous) = 7.1e-22)
Algorithm 1, K=25 : 0.5789  (c* = 1.00000004, P(no question unanimous) = 5.4e-07)
oracle bound       : 0.5796  (max|mu| = 0.9914)
  right more often than not: n=128, single=0.7425, majority K=25=0.9282, true answer Yes=52
  wrong more often than not: n=72, single=0.2880, majority K=25=0.1149, true answer Yes=62
expected share of Yes answers 0.362, share of Yes labels 0.570
5 items, K=5: closed form 0.6510, simulated 0.6513, single answer 0.6329
```

눈에 띄는 점이 세 가지입니다.

**이 데이터에서는 일반 다수결이 도움이 됐습니다.** K = 25에서 정확도가 57.9 %에서 63.5 %로 올랐습니다. 하지만 두 그룹을 맞바꾼 결과입니다. 모델이 더 자주 맞히는 128문항에서는 다수결이 정확도를 74.3 %에서 92.8 %로 올렸고, 나머지 72문항에서는 28.8 %에서 11.5 %로 떨어뜨렸습니다. 첫 그룹이 더 크고 확신도 강했기 때문에 순효과가 양수였을 뿐, 레이블 없는 샘플만으로는 이를 보장할 수 없습니다. 손해 본 그룹도 무작위가 아닙니다. 72문항 중 62문항은 정답이 "예"이고, 모델은 레이블의 57 %에 비해 36 %만 "예"라고 답합니다. 다수결은 이 편향을 확신에 찬 오답으로 바꿉니다.

**Algorithm 1은 기준선과 정확히 같았습니다.** c\*는 K = 9까지 1.00000000, K = 25에서 1.00000004입니다. 만장일치 문항 하나가 규칙을 꺼 버리는데, 200문항 중 만장일치가 하나도 없을 확률은 K = 5에서 약 10⁻⁴⁰, K = 25에서 5 × 10⁻⁷입니다. 논문은 이득이 문항 수 n에 대해 지수적으로 줄어든다고 상한을 줍니다(Remark 3.2). 여기서는 이득이 사실상 사라졌습니다.

**오라클조차 도움이 안 됐습니다.** 가장 확신이 강한 문항의 |μ|가 0.9914이므로 가능한 최대 공통 배율은 1/0.9914 ≈ 1.0087이고, 오라클 정확도는 57.96 %로 한 번 샘플링보다 0.07 %p 높을 뿐입니다. 허용되는 모든 정답에서 안전해야 하는 절차는, 모델이 가장 확신하는 단 한 문항에 의해 한계가 정해집니다.

다섯 문항 몬테카를로 검증(100,000회 반복)은 닫힌 형태 0.6510에 대해 0.6513을 냈습니다. 다섯 문항에서는 규칙이 실제로 도움이 됩니다: 0.6329 → 0.6510.

## 트레이드오프와 적용 범위

- **보장은 보이지 않는 정답에 대한 최악의 경우 기준입니다.** 레이블이 전혀 없고 문항별 유능성을 믿을 근거도 없을 때는 맞는 모델입니다. 캘리브레이션용 레이블이 일부라도 있다면 매우 비관적입니다. 레이블이 있는 부분 집합에서는 위에서처럼 한 번 샘플링과 다수결의 정확도를 그냥 측정하면 됩니다.
- **독립 샘플을 쓰는 이진 문항에 대한 이론입니다.** 논문은 다중 클래스 답변과 의존적인 쿼리(앞선 답변을 다음 프롬프트에 넣는 경우)를 열린 확장으로 남깁니다. 1–10점 점수를 내는 심판이나 자신의 이전 판정을 보는 심판은 이론 범위 밖입니다.
- **작은 컬렉션은 이득을 보지만, 큰 컬렉션은 그렇지 않습니다.** 총 예산에 대해서는 가장 일관된 두 문항에 쿼리 대부분을 쓰는 2단계 절차(Algorithm 3)도 제시됩니다. 논문의 세 문항 수치 실험에서 이 절차는 B = 100과 300에서는 균등 배분보다 뒤지고, 세 번째 문항이 충분히 떨어져 있을 때만 B = 1000에서 앞섭니다.
- **"투표를 그만두라"는 말이 아닙니다.** 투표가 무엇을 가정하는지 알려 줄 뿐입니다. 심판이 *각 문항에서* 더 자주 맞힌다는 가정입니다.
- **제 한국어 실험은 모델 하나, 프롬프트 하나, 200문항이며, 샘플링한 텍스트가 아니라 정확한 확률을 썼습니다.** 실제 샘플에는 Yes/No 이외의 토큰도 나올 수 있고(여기서는 확률 질량의 0.8 %), 프롬프트나 모델 크기가 바뀌면 문항별 분포도 달라집니다.

## 정리

- 모델이 평균적으로 찍기보다 낫다는 것만 알 때 한 번 샘플링보다 절대 나빠지지 않아야 하는 규칙은, 모든 문항의 우위를 같은 배율로만 키울 수 있습니다. 다수결은 그렇지 않으므로 그런 보장이 없습니다.
- 홀수 K에 대한 최적 규칙은 닫힌 형태이고 계산이 가볍습니다. 논문 Figure 2의 점수(11/105, −31/1155, 51.34 %)와 플러그인 반례(위험 0.498 대 0.4991747106)를 정확히 재현했습니다.
- 거의 결정적인 답 하나가 보장된 이득을 거의 전부 없앱니다. Qwen2.5-0.5B-Instruct로 한국어 예/아니오 200문항을 돌렸을 때 안전한 규칙은 기준선(57.9 %)과 같았습니다. 다수결은 63.5 %에 도달했지만, 128문항에서 74 → 93 % 이득과 72문항에서 29 → 11 % 손실을 맞바꾼 결과입니다.
- LLM-as-a-Judge 작업에서의 실천적 교훈은, 레이블이 있는 부분 집합을 남겨 두고 다수결을 믿기 전에 *문항 그룹별로* 한 번 샘플링과 다수결 정확도를 측정하라는 것입니다. 샘플 간 일치도만으로는 다수결이 오류를 고치고 있는지 굳히고 있는지 알 수 없습니다.

## 참고 자료

- Han, Lyu, Xu, Zhou. *When can repeated queries dominate a single query?* arXiv:2612.29194v1, 2026-12-17 제출 (stat.ML, cs.LG). https://arxiv.org/abs/2612.29194
- Wang et al. *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171
- Chen et al. *Are More LLM Calls All You Need? Towards Scaling Laws of Compound Inference Systems.* arXiv:2403.02419. https://arxiv.org/abs/2403.02419
- Liu. *When Can Voting Help, Hurt, or Change Course? Exact Structure of Binary Test-Time Aggregation.* arXiv:2605.05592. https://arxiv.org/abs/2605.05592
- Bahuguna. *When Self-Consistency Backfires: Majority Vote Hurts the Majority of Hard Science Problems for Small LLMs.* arXiv:2608.11403. https://arxiv.org/abs/2608.11403
- KoBEST (BoolQ 부분 집합), Hugging Face, CC BY-SA 4.0. https://huggingface.co/datasets/skt/kobest_v1
- Qwen2.5-0.5B-Instruct 모델 카드. https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
