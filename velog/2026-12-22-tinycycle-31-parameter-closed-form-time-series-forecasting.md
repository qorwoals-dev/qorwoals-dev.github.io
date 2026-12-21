---
title: "TinyCycle: 최소제곱 한 번으로 맞추는 31개 파라미터 예측 모델, 그리고 시계열 벤치마크가 실제로 재는 것"
tags: [ml, time-series, forecasting, least-squares]
english_post: /blog/tinycycle-31-parameter-closed-form-time-series-forecasting/
---

장기 시계열 예측(long-term forecasting)에는 익숙한 리더보드가 있습니다. ETTh1, ETTm2, Electricity, Weather, Traffic 같은 데이터셋에서 96~720 스텝 앞을 예측하는 과제입니다. 상위권에는 Transformer, 패치 기반 모델, 그리고 최근에는 수백만에서 수십억 개의 파라미터를 가진 사전학습 파운데이션 모델이 있습니다. DLinear 이후로는 선형 레이어 하나만으로도 강력한 베이스라인이 된다는 사실도 널리 알려졌습니다.

2026년 12월 18일에 공개된 논문 [TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting](https://arxiv.org/abs/2612.30439)(Xiang Ao, Fanda Fan, Qian Chen, Yahui Wei, Boyan Yang, Chunjie Luo, Jianfeng Zhan)은 이 관찰을 훨씬 더 밀어붙입니다. 예측 과제 하나당 **최대 31개의 숫자**만, 작은 선형 시스템 하나를 풀어서 맞춥니다. 경사하강법도 GPU도 쓰지 않습니다. 저자들은 이 모델이 32개 벤치마크 과제에서 주류 모델 성능의 대부분을 회복한다고 보고합니다.

사실 모델 자체는 논문의 덜 흥미로운 절반입니다. 나머지 절반은 예측 오차를 "주기마다 반복되는 부분"과 "그렇지 않은 부분"으로 나누는 진단 도구입니다. 이 도구로 보면 현재 모델들이 가진 실력은 거의 전부 반복되는 부분에서 나옵니다.

저는 논문의 수식만 보고 두 절반을 NumPy 약 80줄로 다시 구현했습니다. ETTh1에서 제 결과는 모든 예측 길이에서 논문 수치와 0.01 이내로 일치했습니다. 아래에서 "제 실행"이라고 표시한 결과는 모두 이 재구현에서 나온 것이고, 저자들의 코드를 돌린 결과가 아닙니다.

## 배경: 예측 모델은 실제로 무엇을 배우는가?

표준 설정에서는 다변량 시계열의 최근 H 스텝(여기서는 7개 채널의 시간 단위 값 H = 720개)을 주고 다음 L 스텝을 예측하게 합니다. 오차는 테스트 구간의 모든 예측 시점(origin)을 한 스텝 간격으로 옮겨 가며 평균합니다.

이 시계열 중 상당수는 주기성이 강합니다. 전력 부하와 변압기 온도는 하루 주기를, 교통량은 하루와 일주일 주기를 따릅니다. 경량 모델들은 이미 이 점을 활용합니다. SparseTSF는 약 1k개의 파라미터로 경쟁력 있는 결과를 보고했고, 이 논문이 비교한 경량 베이스라인(SparseTSF, TimeBase, MixLinear)은 모두 주기성이나 저차원 구조를 활용합니다. 논문은 더 날카로운 질문을 던집니다. 모델 *사이의* 성능 차이 중 얼마가 반복되는 하루 패턴을 잘 맞춘 데서 오고, 얼마가 그 패턴에서 벗어나는 변화를 맞춘 데서 올까요?

## Structure–Dynamics 분해

길이 L인 아무 윈도우 Z(실제 미래 값이든 예측값이든)와 주기 P를 생각해 봅시다. 시간 단위 데이터라면 P = 24입니다. 각 위상 p(하루 중 몇 시인지)마다 윈도우 안에서 위상 p에 해당하는 값을 모두 평균하고, 이렇게 얻은 24개짜리 프로필을 윈도우 길이만큼 반복합니다. 논문은 이 연산을 Π_P라고 부르고, 그 결과를 **Structure** S = Π_P Y라고 합니다. Structure에는 윈도우의 평균 수준과 평균적인 하루 모양이 담깁니다. 나머지 R = Y − S가 **Dynamics**입니다. 날마다 달라지는 수준, 진폭, 타이밍 변화가 여기에 들어갑니다.

예측값에도 같은 연산을 적용해 Ŝ = Π_P Ŷ, R̂ = Ŷ − Ŝ를 얻습니다. 시간 스텝의 분할(partition) 위에서 평균을 내는 연산은 직교 사영(orthogonal projection)이므로, 두 오차 성분은 서로 직교하고 MSE가 정확히 나뉩니다.

- MSE(Ŷ, Y) = E_S + E_R, 여기서 E_S = ‖Ŝ − S‖² / (Lc), E_R = ‖R̂ − R‖² / (Lc)

c는 채널 수입니다. 논문은 성분별 회복 점수(recovery score)도 정의합니다. Rec(Z) = 1 − Σ(Ẑ − Z)² / ΣZ²입니다. 해당 성분을 0으로 예측하면 0 %, 완벽하게 예측하면 100 %가 됩니다.

논문의 핵심 진단은 7개 데이터셋에서 14개 모델을 대상으로 합니다. 예측의 처음 192, 336, 720 스텝에서 Structure 평균 회복률은 81.0 %, 80.7 %, 78.5 %입니다. Dynamics 평균 회복률은 8.6 %, 7.5 %, 5.8 %에 그칩니다. 또한 294개의 모델–데이터셋–구간 설정 모두에서, 예측값은 실제 값보다 더 큰 비중의 에너지를 Structure에 두었습니다. 한마디로 모델들은 반복되는 프로필을 주로 재현할 뿐, 변하는 부분은 거의 예측하지 못합니다.

## TinyCycle의 동작 방식

모델들이 회복하는 것이 Structure라면, 그것을 직접 모델링하는 데 얼마나 적은 비용이 드는지가 다음 질문입니다. TinyCycle은 과거 구간을 한 주기씩 Q개의 블록 Z₀(가장 최근)부터 Z₋₍Q₋₁₎까지로 자르고, 다음 블록을 이전 블록들의 가중합으로 예측합니다.

- Z̃_r = w₀ Z̃_{r−1} + w₁ Z̃_{r−2} + … + w_{Q−1} Z̃_{r−Q}

이 Q개의 가중치는 모든 채널과 모든 위상이 공유합니다. 예측한 블록을 윈도우 뒤에 붙이고 가장 오래된 블록을 버린 뒤, 예측 길이를 다 채울 때까지 같은 단계를 반복합니다. 가중치의 합이 1이면 완벽히 반복되는 프로필은 고정점이 됩니다. 논문의 스펙트럼 조건(Appendix B.1)을 만족하면 그 프로필에서 벗어난 성분은 재귀가 진행되면서 감쇠합니다.

여기에 작은 보정 두 가지가 더해집니다.

- **경계 보정(boundary correction).** 마지막 관측값과, Q개 과거 블록에서 같은 위상 값의 평균 사이의 차이를 감쇠하는 이득으로 예측에 실어 보냅니다. b_h = g · d_X · exp(−h / (τP))입니다. 이 항은 출력에만 더해지고 재귀에는 다시 들어가지 않습니다.
- **평균 보정(mean correction)** (선택 사항이며 검증 데이터로 결정). 펼친 가중치의 합이 1이 아니면, 모자란 만큼을 입력 윈도우의 평균으로 채웁니다.

학습은 닫힌 형태(closed form)로 끝납니다. 각 학습 타깃 x_{t,j}를 정확히 1, 2, …, Q 주기 앞의 값들로 회귀하며, 각 채널은 학습 구간의 표준편차로 스케일을 맞춥니다. 나이 가중(age-weighted) 페널티가 *오래된* 주기의 계수들을 서로 가깝게 당깁니다. Ω(w) ∝ Σ a_i a_k (w_i − w_k)² (모든 쌍 i < k에 대해), a_i = ((i + 1)/Q)²입니다. 해는 Q × Q 시스템 하나, (G + λρR_Q) w = b를 풀면 나옵니다. 이득 g는 그다음 다중 스텝 학습 잔차에 대한 1차원 최소제곱으로 구하고 [0, 1]로 자릅니다. 그래서 파라미터는 Q + 1개이고, Q = ⌊720/P⌋로 두면 P = 24인 시간 단위 데이터에서 31개가 됩니다.

하이퍼파라미터(주기, 공유 강도 λ, 감쇠 τ, 평균 보정 여부)는 검증 구간에서 고르며, 네 가지 예측 길이 모두에 하나의 설정을 공유합니다. 저자들의 README에 따르면 기본 탐색 그리드는 데이터셋과 예측 길이마다 15,040개 후보입니다.

## NumPy로 다시 구현하기

TinyCycle의 핵심은 파일 하나에 들어갑니다. 재귀를 J × Q 커널로 펼쳐 두면, 예측은 과거 블록들에 대한 `einsum` 한 번이 됩니다.

```python
# tinycycle_np.py -- a NumPy reimplementation of TinyCycle (arXiv:2612.30439), written from
# the paper's equations (3)-(6), (33)-(38). Python 3.13, NumPy 2.5. Not the authors' code.
import numpy as np

def sample_times(start, stop, limit=4096):
    """Evenly spaced training indices in [start, stop), at most `limit` of them."""
    t = np.arange(start, stop)
    if len(t) > limit:
        t = np.unique(t[np.round(np.linspace(0, len(t) - 1, limit)).astype(int)])
    return t

def sharing_penalty(Q):
    """R_Q from eq. (33): w @ R @ w = sum_{i<k} a_i a_k (w_i - w_k)^2 / kappa_Q."""
    if Q == 1:
        return np.zeros((1, 1))
    a = (np.arange(1, Q + 1) / Q) ** 2           # age weights, recent -> old
    D = a.sum() * np.diag(a) - np.outer(a, a)
    return D / max(np.trace(D) / Q, 1e-12)

def fit_weights(train, P, Q, lam, start=720):
    """Eq. (5)/(36): one ridge-like solve of size Q, shared by all channels and phases."""
    t = sample_times(start, len(train))
    s = np.maximum(train.std(0, ddof=1), 1e-4)              # channel scales s_j
    lags = P * np.arange(1, Q + 1)                           # same phase, 1..Q cycles back
    U = train[t[:, None] - lags] / s[None, None, :]          # (time, Q, channels)
    y = train[t] / s
    U = U.transpose(0, 2, 1).reshape(-1, Q)                  # rows: (t, j) pairs
    G, b = U.T @ U, U.T @ y.reshape(-1)
    rho = max(np.trace(G) / Q, 1e-12)
    return np.linalg.solve(G + lam * rho * sharing_penalty(Q), b)

def forecast_kernel(w, L, P):
    """Unroll eq. (3): row r gives the weights of future block r on the Q history blocks."""
    Q = len(w)
    state = list(np.eye(Q))                     # basis: history block i, oldest first
    rows = []
    for _ in range(-(-L // P)):                 # J = ceil(L / P) future blocks
        new = w @ np.stack(state[::-1][:Q])     # w[0] multiplies the most recent block
        rows.append(new)
        state.append(new)
    return np.stack(rows)                       # (J, Q), columns oldest block first

def predict(X, w, g, P, L, tau, center):
    """X: (batch, Q*P, channels) history windows -> (batch, L, channels)."""
    B, H, C = X.shape
    Q = H // P
    K = forecast_kernel(w, L, P)                                  # (J, Q)
    blocks = X.reshape(B, Q, P, C)                                # oldest block first
    out = np.einsum("jq,bqpc->bjpc", K, blocks).reshape(B, -1, C)[:, :L]
    if center:                                                    # eq. (37)
        sums = np.repeat(K.sum(1), P)[:L]
        out = out + (1 - sums)[None, :, None] * X.mean(1, keepdims=True)
    return out + g * boundary_feature(X, P, L, tau)

def boundary_feature(X, P, L, tau):
    """Phi(X) from eq. (4) without the gain g."""
    B, H, C = X.shape
    dX = X[:, -1] - X.reshape(B, H // P, P, C)[:, :, -1].mean(1)  # last value vs its phase mean
    decay = np.exp(-np.arange(1, L + 1) / (tau * P))
    return dX[:, None, :] * decay[None, :, None]

def fit_gain(train, w, P, L, tau, center, start=720):
    """Eq. (38): least-squares gain for the boundary term, clipped to [0, 1]."""
    H = len(w) * P
    t = sample_times(start, len(train) - L + 1)
    X = train[t[:, None] + np.arange(-H, 0)]
    Y = train[t[:, None] + np.arange(L)]
    base = predict(X, w, 0.0, P, L, tau, center)
    phi = boundary_feature(X, P, L, tau)
    den = (phi ** 2).sum()
    return float(np.clip(((Y - base) * phi).sum() / den, 0, 1)) if den > 1e-30 else 0.0

def rolling_mse_mae(data, first, end, H, L, fn, batch=256):
    """Stride-1 rolling evaluation: forecast origins first .. end-L."""
    sse = sae = n = 0.0
    for o in np.array_split(np.arange(first, end - L + 1), max(1, (end - L + 1 - first) // batch)):
        X = data[o[:, None] + np.arange(-H, 0)]
        E = fn(X) - data[o[:, None] + np.arange(L)]
        sse += (E ** 2).sum(); sae += np.abs(E).sum(); n += E.size
    return sse / n, sae / n
```

사용하기 전에 두 부분을 무식한 방법(brute force)과 비교해 확인했습니다. `predict`는 블록을 하나씩 계산하는 Python 루프와 6e-17 이내로 일치합니다. `w @ sharing_penalty(Q) @ w`는 식 (6)의 이중합과 같고, Appendix B.2에 적힌 대로 R_Q의 대각 원소 평균은 1입니다. 저자들이 공개한 `models/tinycycle.py`와 `engine/train.py`를 읽으며 논문에 명시되지 않은 관례도 확인했습니다. `w[0]`이 가장 최근 블록에 곱해지고, 학습 타깃은 인덱스 720부터 시작합니다.

실행 스크립트는 논문의 ETT 프로토콜을 따릅니다. 학습/검증/테스트를 12/4/4개월로 나누고, 표준화는 학습 구간으로만 맞추며, 테스트 시점은 한 스텝 간격으로 옮깁니다. 제 탐색 범위는 논문보다 작습니다. P = 24, Q = 30으로 고정하고 λ(7개 값), τ(5개), 평균 보정(켬/끔)만 탐색했습니다. 선택 규칙은 논문과 같습니다. 각 후보의 검증 MSE를 그 예측 길이의 최고 성능으로 나누고, 예측 길이에 대해 평균합니다.

```python
# run_etth1.py -- fit and evaluate the NumPy TinyCycle on ETTh1 (P = 24, Q = 30).
# Python 3.13, NumPy 2.5.3, pandas 3.0.5. Data: ETDataset ETT-small/ETTh1.csv.
import itertools, time
import numpy as np
import pandas as pd
from tinycycle_np import fit_weights, fit_gain, predict, rolling_mse_mae

raw = pd.read_csv("ETTh1.csv").drop(columns="date").to_numpy(np.float64)
month = 30 * 24
tr_end, va_end, te_end = 12 * month, 16 * month, 20 * month    # 12/4/4 months
mu, sd = raw[:tr_end].mean(0), raw[:tr_end].std(0)             # train-only scaling
data = (raw[:te_end] - mu) / sd
train = data[:tr_end]

P, Q, H = 24, 30, 720
HORIZONS = (96, 192, 336, 720)
LAMBDAS = (0, 0.01, 0.1, 1, 10, 100, 1000)
TAUS = (1, 3, 7, 14, 28)

# 1) validation search: one shared (lambda, tau, center) for all four horizons
val = {}
for lam in LAMBDAS:
    w = fit_weights(train, P, Q, lam)
    for tau, center in itertools.product(TAUS, (0, 1)):
        for L in HORIZONS:
            g = fit_gain(train, w, P, L, tau, center)
            f = lambda X: predict(X, w, g, P, L, tau, center)
            val[lam, tau, center, L] = rolling_mse_mae(data, tr_end, va_end, H, L, f)[0]
best = {L: min(v for k, v in val.items() if k[3] == L) for L in HORIZONS}
score = lambda cfg: np.mean([val[(*cfg, L)] / best[L] for L in HORIZONS])
lam, tau, center = min(itertools.product(LAMBDAS, TAUS, (0, 1)), key=score)
print(f"selected on validation: lambda={lam}, tau={tau}, center={center}")

# 2) final fit on train only, then the test split
t0 = time.perf_counter()
w = fit_weights(train, P, Q, lam)
print(f"cycle-weight fit: {1e3 * (time.perf_counter() - t0):.1f} ms, "
      f"sum(w) = {w.sum():.4f}, w[:3] = {np.round(w[:3], 3)}")
for L in HORIZONS:
    t0 = time.perf_counter()
    g = fit_gain(train, w, P, L, tau, center)
    t_g = time.perf_counter() - t0
    f = lambda X: predict(X, w, g, P, L, tau, center)
    mse, mae = rolling_mse_mae(data, va_end, te_end, H, L, f)
    print(f"L={L:3d}: params={Q + 1}, g={g:.3f} ({1e3 * t_g:.0f} ms), "
          f"test MSE={mse:.3f}, MAE={mae:.3f}")
```

```text
selected on validation: lambda=10, tau=7, center=0
cycle-weight fit: 15.0 ms, sum(w) = 0.9353, w[:3] = [0.335 0.212 0.046]
L= 96: params=31, g=0.250 (214 ms), test MSE=0.351, MAE=0.386
L=192: params=31, g=0.289 (204 ms), test MSE=0.386, MAE=0.411
L=336: params=31, g=0.331 (352 ms), test MSE=0.410, MAE=0.431
L=720: params=31, g=0.351 (609 ms), test MSE=0.439, MAE=0.471
```

논문 Table 5에 실린 ETTh1의 TinyCycle 결과는 0.353 / 0.393, 0.386 / 0.416, 0.406 / 0.433, 0.431 / 0.468(MSE / MAE)입니다. 제 MSE는 모든 예측 길이에서 0.008 이내이고, 네 길이 평균은 0.396 / 0.425로 논문의 0.394 / 0.427과 비슷합니다. 검증 탐색은 평균 보정을 끄는 쪽을 골랐는데, 이는 논문의 ETTh1 설정(Appendix H.2)과 같습니다. 전체 탐색은 CPU 코어 2개에서 약 2분 30초 걸렸습니다. 학습된 가중치는 어제에 3분의 1, 그제에 5분의 1 정도를 두며, 합은 1이 아니라 0.935입니다.

## 오차는 실제로 어디에 있는가

분해가 실제로 어떻게 동작하는지 보려고, 같은 테스트 윈도우에서 여러 모델을 채점했습니다. 베이스라인은 다음과 같습니다. 마지막 하루 반복, 이득을 다시 맞춘 균등 가중치 w = 1/Q(논문의 "fixed uniform coefficients" 절제 실험), 경계 항을 뺀 TinyCycle, 그리고 채널 간에 공유하며 릿지 회귀로 맞춘 720 → L 직접 선형 사상입니다. 선형 사상은 69k~519k개의 파라미터를 가지며, 릿지 강도는 튜닝 없이 1로 고정했습니다. 여기서 모든 윈도우 길이는 24의 배수이므로 Π_P는 하루 단위로 정확히 평균합니다.

```python
# compare.py -- TinyCycle vs. simple baselines on ETTh1, plus the Structure/Dynamics
# split of test MSE (eqs. 1, 2, 7 of the paper). Python 3.13, NumPy 2.5.3, pandas 3.0.5.
import numpy as np
import pandas as pd
from tinycycle_np import fit_weights, fit_gain, predict

raw = pd.read_csv("ETTh1.csv").drop(columns="date").to_numpy(np.float64)
tr_end, va_end, te_end = 12 * 720, 16 * 720, 20 * 720
mu, sd = raw[:tr_end].mean(0), raw[:tr_end].std(0)
data = (raw[:te_end] - mu) / sd
train = data[:tr_end]
P, Q, H = 24, 30, 720
lam, tau, center = 10, 7, 0                      # selected on validation by run_etth1.py

def fit_linear(L, ridge=1.0):
    """Direct 720 -> L least-squares map shared by all channels (a 'Linear' baseline)."""
    t = np.arange(H, tr_end - L + 1)
    X = data[t[:, None] + np.arange(-H, 0)].transpose(0, 2, 1).reshape(-1, H)
    Y = data[t[:, None] + np.arange(L)].transpose(0, 2, 1).reshape(-1, L)
    X1 = np.hstack([X, np.ones((len(X), 1))])
    A = X1.T @ X1
    A[np.diag_indices(H)] += ridge * np.trace(A) / H
    Wb = np.linalg.solve(A, X1.T @ Y)
    return lambda Xw: np.einsum("bhc,hl->blc", Xw, Wb[:-1]) + Wb[-1][None, :, None]

def structure(Z):
    """Pi_P from eq. (1): average each phase across the window's cycles, then repeat."""
    B, L, C = Z.shape
    return np.repeat(Z.reshape(B, L // P, P, C).mean(1, keepdims=True), L // P, 1).reshape(B, L, C)

def evaluate(f, L):
    """Test MSE/MAE over all stride-1 origins, its Structure/Dynamics split, and recovery."""
    sums = np.zeros(6)                         # SE, AE, E_S, E_R, |S|^2, |R|^2
    for o in np.array_split(np.arange(va_end, te_end - L + 1), 40):
        X, Y = data[o[:, None] + np.arange(-H, 0)], data[o[:, None] + np.arange(L)]
        Yh = f(X)
        S, Sh = structure(Y), structure(Yh)
        R, Rh = Y - S, Yh - Sh
        sums += [((Yh - Y) ** 2).sum(), np.abs(Yh - Y).sum(), ((Sh - S) ** 2).sum(),
                 ((Rh - R) ** 2).sum(), (S ** 2).sum(), (R ** 2).sum()]
    n = (te_end - L + 1 - va_end) * L * data.shape[1]
    mse, mae, es, er = sums[:4] / n
    return mse, mae, es, er, 1 - sums[2] / sums[4], 1 - sums[3] / sums[5]

w = fit_weights(train, P, Q, lam)
last_day, uniform = np.r_[1.0, np.zeros(Q - 1)], np.full(Q, 1 / Q)
avg = {}
for L in (96, 192, 336, 720):
    g, g_u = fit_gain(train, w, P, L, tau, center), fit_gain(train, uniform, P, L, tau, 0)
    models = {
        "repeat last day      ": (lambda X: predict(X, last_day, 0, P, L, tau, 0), 0),
        "uniform w = 1/Q      ": (lambda X: predict(X, uniform, g_u, P, L, tau, 0), 1),
        "TinyCycle, g = 0     ": (lambda X: predict(X, w, 0, P, L, tau, center), Q),
        "TinyCycle            ": (lambda X: predict(X, w, g, P, L, tau, center), Q + 1),
        "Linear 720->L, ridge ": (fit_linear(L), (H + 1) * L),
    }
    print(f"--- L = {L}")
    for name, (f, k) in models.items():
        mse, mae, es, er, rec_s, rec_r = evaluate(f, L)
        avg.setdefault(name, []).append((mse, mae))
        print(f"{name} params={k:6d}  MSE={mse:.3f} MAE={mae:.3f} | E_S={es:.3f} E_R={er:.3f}"
              f" gap={abs(mse - es - er):.0e} | Rec(S)={rec_s:5.1%} Rec(R)={rec_r:5.1%}")
print("--- mean over the four horizons")
for name, v in avg.items():
    print(f"{name} MSE={np.mean(v, 0)[0]:.3f} MAE={np.mean(v, 0)[1]:.3f}")
```

```text
--- L = 96
repeat last day       params=     0  MSE=0.512 MAE=0.433 | E_S=0.336 E_R=0.176 gap=8e-17 | Rec(S)=64.0% Rec(R)= 0.0%
uniform w = 1/Q       params=     1  MSE=0.397 MAE=0.423 | E_S=0.221 E_R=0.176 gap=0e+00 | Rec(S)=76.3% Rec(R)= 0.4%
TinyCycle, g = 0      params=    30  MSE=0.350 MAE=0.386 | E_S=0.176 E_R=0.175 gap=8e-17 | Rec(S)=81.2% Rec(R)= 0.9%
TinyCycle             params=    31  MSE=0.351 MAE=0.386 | E_S=0.177 E_R=0.174 gap=6e-17 | Rec(S)=81.0% Rec(R)= 1.1%
Linear 720->L, ridge  params= 69216  MSE=0.369 MAE=0.400 | E_S=0.190 E_R=0.178 gap=2e-16 | Rec(S)=79.6% Rec(R)=-1.3%
--- L = 192
repeat last day       params=     0  MSE=0.581 MAE=0.469 | E_S=0.347 E_R=0.234 gap=1e-16 | Rec(S)=60.4% Rec(R)= 0.0%
uniform w = 1/Q       params=     1  MSE=0.409 MAE=0.429 | E_S=0.175 E_R=0.234 gap=1e-16 | Rec(S)=80.1% Rec(R)= 0.0%
TinyCycle, g = 0      params=    30  MSE=0.384 MAE=0.411 | E_S=0.155 E_R=0.229 gap=6e-17 | Rec(S)=82.4% Rec(R)= 1.9%
TinyCycle             params=    31  MSE=0.386 MAE=0.411 | E_S=0.156 E_R=0.229 gap=1e-16 | Rec(S)=82.2% Rec(R)= 1.9%
Linear 720->L, ridge  params=138432  MSE=0.403 MAE=0.423 | E_S=0.166 E_R=0.237 gap=6e-17 | Rec(S)=81.0% Rec(R)=-1.3%
--- L = 336
repeat last day       params=     0  MSE=0.650 MAE=0.501 | E_S=0.374 E_R=0.276 gap=0e+00 | Rec(S)=55.0% Rec(R)= 0.0%
uniform w = 1/Q       params=     1  MSE=0.410 MAE=0.431 | E_S=0.134 E_R=0.276 gap=3e-16 | Rec(S)=83.9% Rec(R)= 0.0%
TinyCycle, g = 0      params=    30  MSE=0.407 MAE=0.430 | E_S=0.137 E_R=0.270 gap=6e-17 | Rec(S)=83.5% Rec(R)= 2.3%
TinyCycle             params=    31  MSE=0.410 MAE=0.431 | E_S=0.139 E_R=0.271 gap=1e-16 | Rec(S)=83.3% Rec(R)= 1.8%
Linear 720->L, ridge  params=242256  MSE=0.433 MAE=0.446 | E_S=0.153 E_R=0.280 gap=6e-17 | Rec(S)=81.6% Rec(R)=-1.6%
--- L = 720
repeat last day       params=     0  MSE=0.655 MAE=0.514 | E_S=0.337 E_R=0.319 gap=2e-16 | Rec(S)=56.7% Rec(R)= 0.0%
uniform w = 1/Q       params=     1  MSE=0.423 MAE=0.446 | E_S=0.102 E_R=0.321 gap=1e-16 | Rec(S)=86.9% Rec(R)=-0.8%
TinyCycle, g = 0      params=    30  MSE=0.438 MAE=0.471 | E_S=0.119 E_R=0.319 gap=1e-16 | Rec(S)=84.8% Rec(R)=-0.1%
TinyCycle             params=    31  MSE=0.439 MAE=0.471 | E_S=0.116 E_R=0.322 gap=6e-17 | Rec(S)=85.1% Rec(R)=-1.2%
Linear 720->L, ridge  params=519120  MSE=0.486 MAE=0.506 | E_S=0.155 E_R=0.331 gap=0e+00 | Rec(S)=80.1% Rec(R)=-3.8%
--- mean over the four horizons
repeat last day       MSE=0.600 MAE=0.479
uniform w = 1/Q       MSE=0.409 MAE=0.432
TinyCycle, g = 0      MSE=0.395 MAE=0.424
TinyCycle             MSE=0.396 MAE=0.425
Linear 720->L, ridge  MSE=0.423 MAE=0.444
```

제 실행에서 보이는 네 가지:

1. **분해는 정확합니다.** 모든 모델에서 E_S + E_R이 전체 MSE와 약 1e-16 이내로 일치합니다. 식 (2)가 말하는 그대로입니다.
2. **E_R은 거의 움직이지 않습니다.** "마지막 하루 반복"은 완전히 주기적인 윈도우를 예측하므로 R̂이 0이고, E_R은 실제 Dynamics의 에너지 그 자체입니다(L = 96에서 0.176, L = 720에서 0.319). 다른 모든 모델이 이 값에서 0.01 안팎에 머뭅니다. TinyCycle의 Dynamics 회복률은 −1.2 %에서 1.9 % 사이입니다. 최대 519k개 파라미터를 가진 선형 사상은 모든 길이에서 *음수*입니다. 즉 하루 프로필에서 벗어나는 그 모델의 예측은, 평균적으로 아무것도 예측하지 않는 것보다 나쁩니다. 모델 간 차이는 거의 전부 E_S에서 나옵니다. 논문의 핵심 주장을 데이터셋 하나에서 그대로 확인한 셈입니다.
3. **ETTh1에서는 경계 항이 도움이 되지 않습니다.** 제 실행에서는 모든 길이에서 g = 0이 같거나 약간 낫습니다. 논문도 같은 결과를 보고합니다. 경계 보정을 빼면 ETTh1의 평균 MSE가 0.89 % 낮아집니다. 다만 32개 과제 전체 평균으로는 경계 보정을 빼면 MSE가 18.40 % 오르고, Exchange에서는 110.11 % 오릅니다.
4. **균등 가중치도 꽤 가깝습니다.** 길이 평균으로 w = 1/Q는 0.409 / 0.432, TinyCycle은 0.396 / 0.425입니다. 이는 논문의 ETTh1 절제 결과(0.411 / 0.434)와 0.002 이내로 맞습니다. 제 실행에서는 L = 720에서 오히려 균등 가중치가 더 좋습니다. (경계 항 없이 비교하면) 검증에서는 확실히 지는데도 말입니다. 논문은 전체 데이터셋에 걸쳐 고정 균등 계수가 MSE를 13.59 % 높인다고 보고하며, 손실이 가장 큰 곳은 Traffic, Electricity, Weather입니다.

## 전체 규모에서 논문이 주장하는 것

아래는 논문의 수치이며, 저는 ETTh1 외에는 재현하지 않았습니다.

- 32개 과제(데이터셋 8개 × 예측 길이 4개)에서 TinyCycle 전체 모델의 평균은 MSE 0.321, MAE 0.345이고, 과제당 파라미터는 평균 25.25개입니다(Table 24). 비교한 경량 모델 중 평균 MSE와 MAE가 가장 낮습니다(Figure 5). 저자들은 "더 복잡한 모델과는 여전히 성능 차이가 있다(performance differences remain relative to more complex models)"고 덧붙입니다.
- 4개 스레드를 쓴 Intel i5-13490F에서 TinyCycle은 MixLinear 파라미터의 15.7 %를 쓰고, TimeBase 학습 시간의 0.25 %만 걸립니다(Table 1). ETTh1에서는 파라미터 31개, 학습 0.049초로 보고합니다.
- 절제 실험(Table 24): 재귀를 빼면 평균 MSE가 22.89 %, 경계 항을 빼면 18.40 % 오릅니다. 채널마다 계수를 따로 학습하면(평균 4,610.75개 파라미터) MSE 변화는 0.03 %에 불과합니다.

## 트레이드오프와 한계

- **주기와 긴 과거 구간이 필요합니다.** ETTm 데이터(P = 96)에서 과거 구간을 96 스텝으로 제한하면 TinyCycle의 파라미터는 2개뿐이고, 논문은 "눈에 띄는 성능 저하(a noticeable performance degradation)"를 보고합니다(Appendix E.4). 이 모델의 강점은 긴 과거 구간을 몇 개의 숫자로 압축하는 데 있습니다. 저자들은 과거 구간이 수천 스텝까지 길어질수록 성능이 좋아진다고 보고합니다.
- **주기성이 약하면 이야기가 성립하지 않습니다.** 환율(Exchange)에는 하루 주기가 거의 없어서 논문은 이를 반례로 다룹니다. 이 경우 Structure는 윈도우의 수준 정도만 담게 됩니다.
- **설계상 Dynamics는 거의 예측하지 않습니다.** 공휴일, 체제 변화(regime change), 일회성 급등은 Dynamics에 속합니다. 제 실행을 보면 이 벤치마크에서는 큰 모델도 이를 예측하지 못하는 것으로 보입니다. 이런 변화를 예측해야 한다면 전체 MSE만 믿지 말고 Rec(R)을 측정해야 합니다.
- **검증과 테스트 결과가 다를 수 있습니다.** ETTh1에서 학습된 가중치는 검증 구간에서 균등 가중치를 크게 앞섭니다(별도로 돌린 제 실행에서 경계 항 없이 L = 96 기준 MSE 0.706 대 1.030). 하지만 테스트에서는 긴 길이에서 격차가 줄고 L = 720에서는 뒤집힙니다. 테스트 데이터가 4개월뿐이므로 MSE 몇 백분의 일 차이는 분포 변화(distribution shift)로 충분히 생길 수 있는 범위입니다.
- **분해된 성분은 기술적(descriptive)입니다.** 논문의 한계 절은 Structure와 Dynamics가 "실제 데이터 생성 메커니즘과 반드시 대응하지는 않는다(do not necessarily correspond to the underlying data-generating mechanisms)"고 말합니다. Structure가 Dynamics보다 잘 회복되는 경향이 성립하지 않는 데이터셋이 몇 개 있다는 점도 언급합니다.
- **재현 범위.** 저는 수식을 보고 방법을 다시 구현했고, 축소된 탐색(Q를 30으로 고정, 논문의 λ 값 16개 중 7개)으로 데이터셋 하나만 돌렸습니다. 저자들의 파이프라인은 실행하지 않았습니다. 저자 저장소에서 라이선스 파일을 찾지 못했기 때문에, 위 코드는 그 코드를 고친 것이 아니라 처음부터 새로 작성한 것입니다.

## 정리

- TinyCycle은 미래의 하루를 지난 Q일 같은 시각 값들의 학습된 가중합으로 예측하고, 이를 재귀적으로 적용한 뒤 경계에서 감쇠하는 보정을 더합니다. 학습은 Q × Q 선형 시스템 하나와 스칼라 최소제곱 하나로 끝나며, 경사하강이 없습니다.
- 제 NumPy 재구현은 파라미터 31개로 논문의 ETTh1 결과를 예측 길이마다 MSE 0.008 이내로 재현했고, 학습은 코어 2개에서 1초도 걸리지 않았습니다.
- 다시 써먹을 가치가 있는 것은 Structure–Dynamics 분해입니다. MSE에 대해 정확하고, 코드 몇 줄이면 되며, ETTh1에서 519k 파라미터 선형 사상을 포함해 제가 비교한 모든 모델이 Dynamics를 최대 2.3 %밖에 회복하지 못한다는 것을 보여 줍니다.
- 앱 개발자 입장에서의 실용적인 교훈은 주기를 고려한 베이스라인부터 시작하라는 것입니다. 일일 사용량, 배터리, 걸음 수를 예측하는 모델이 이전 날들의 같은 시각을 재귀적으로 섞는 31개 파라미터 모델을 이기지 못한다면, 추가한 파라미터들은 주기가 이미 알려 주는 것 이상을 배우지 못하고 있는 것입니다.

## 참고 자료

- Ao, Fan, Chen, Wei, Yang, Luo, Zhan. *TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting.* arXiv:2612.30439v1, 2026-12-18 제출 (cs.LG, cs.AI). https://arxiv.org/abs/2612.30439
- TinyCycle 공식 구현 (README, `models/tinycycle.py`, `engine/train.py`, `engine/evaluate.py`, `config.py`를 읽었으며 실행하지는 않음). https://github.com/Oryxo/TinyCycle
- Zeng, Chen, Zhang, Xu. *Are Transformers Effective for Time Series Forecasting?* (DLinear). arXiv:2205.13504. https://arxiv.org/abs/2205.13504
- Lin, Lin, Wu, Chen, Yang. *SparseTSF: Modeling Long-term Time Series Forecasting with 1k Parameters.* arXiv:2405.00946. https://arxiv.org/abs/2405.00946
- Zhou et al. *Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting* (ETT 데이터셋을 처음 공개). arXiv:2012.07436. https://arxiv.org/abs/2012.07436
- ETDataset (ETT-small/ETTh1.csv), CC BY-ND 4.0. https://github.com/zhouhaoyi/ETDataset
