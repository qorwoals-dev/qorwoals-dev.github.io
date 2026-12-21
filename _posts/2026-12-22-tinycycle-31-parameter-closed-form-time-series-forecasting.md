---
title: "TinyCycle: a 31-parameter forecaster fitted by least squares, and what it reveals about time-series benchmarks"
tags: [ml, time-series, forecasting, least-squares]
---

Long-term time-series forecasting has a familiar leaderboard: ETTh1, ETTm2, Electricity, Weather, Traffic, horizons of 96 to 720 steps. The models at the top are Transformers, patch models and, recently, pretrained foundation models with millions to billions of parameters. Since DLinear, the field has also known that a single linear layer is a strong baseline.

A paper posted on December 18, 2026 pushes that observation much further. [TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting](https://arxiv.org/abs/2612.30439) by Xiang Ao, Fanda Fan, Qian Chen, Yahui Wei, Boyan Yang, Chunjie Luo and Jianfeng Zhan fits **at most 31 numbers** per forecasting task by solving one small linear system. There is no gradient descent and no GPU. The authors report that it recovers most of the accuracy of mainstream models on 32 benchmark tasks.

The model is the less interesting half of the paper. The other half is a diagnostic that splits forecast error into a part that repeats every cycle and a part that doesn't. It shows that current models get almost all of their skill from the repeating part.

I reimplemented both halves in about 80 lines of NumPy, from the paper's equations. On ETTh1 my numbers land within 0.01 of the paper's at every horizon. Everything labelled "my run" below comes from that reimplementation, not from the authors' code.

## Background: what do forecasting models actually learn?

The standard setup gives a model the last H steps of a multivariate series (here H = 720 hourly values of 7 channels) and asks for the next L steps. Errors are averaged over every forecast origin in the test split, with a stride of one step.

Many of these series are strongly periodic. Electricity load and transformer temperature follow the day, and traffic follows the day and the week. Lightweight models already exploit this: SparseTSF reported competitive results with about 1k parameters, and the paper's lightweight baselines (SparseTSF, TimeBase, MixLinear) all exploit periodicity or low-dimensional structure. The paper's question is sharper: how much of the gap *between* models comes from getting the repeating daily profile right, and how much from predicting departures from it?

## The Structure–Dynamics decomposition

Take any window Z of length L (the true future or a forecast) and a period P, for example P = 24 for hourly data. For each phase p (hour of the day), average all values in the window that fall on phase p, then repeat that 24-value profile across the window. The paper calls this operator Π_P, and its output is the **Structure** S = Π_P Y. It contains the window's mean level and its average daily shape. The remainder R = Y − S is the **Dynamics**: day-to-day changes in level, amplitude and timing.

The same operator is applied to the forecast, which gives Ŝ = Π_P Ŷ and R̂ = Ŷ − Ŝ. Averaging over a partition of time steps is an orthogonal projection, so the two error parts are orthogonal and the MSE splits exactly:

- MSE(Ŷ, Y) = E_S + E_R, with E_S = ‖Ŝ − S‖² / (Lc) and E_R = ‖R̂ − R‖² / (Lc),

where c is the number of channels. The paper also defines a recovery score per component, Rec(Z) = 1 − Σ(Ẑ − Z)² / ΣZ². Predicting zero for that component scores 0 %, and a perfect prediction scores 100 %.

The paper's headline diagnostic covers 14 models on seven datasets. Mean Structure recovery is 81.0 %, 80.7 % and 78.5 % for the first 192, 336 and 720 forecast steps. Mean Dynamics recovery is 8.6 %, 7.5 % and 5.8 %. In all 294 model–dataset–prefix settings, the forecasts put a larger share of their energy into Structure than the ground truth does. In short, models mostly reproduce the repeating profile and predict little of what changes.

## How TinyCycle works

If Structure is what models recover, the paper asks how cheaply it can be modeled directly. TinyCycle cuts the history into Q blocks of one period each, Z₀ (most recent) to Z₋₍Q₋₁₎, and predicts the next block as a weighted sum of the previous ones:

- Z̃_r = w₀ Z̃_{r−1} + w₁ Z̃_{r−2} + … + w_{Q−1} Z̃_{r−Q}

The same Q weights are shared by every channel and every phase. The predicted block is appended to the window, the oldest block is dropped, and the step repeats until the horizon is covered. If the weights sum to 1, a perfectly repeating profile is a fixed point. Under the paper's spectral condition (Appendix B.1), deviations from it decay over the recursion.

Two small corrections sit on top:

- **Boundary correction.** The gap between the last observed value and the average of the same phase over the Q history blocks is carried into the forecast with a decaying gain: b_h = g · d_X · exp(−h / (τP)). It is added to the output only and never fed back into the recursion.
- **Mean correction** (optional, chosen on validation). If the unrolled weights don't sum to 1, the missing part is filled with the input window's mean.

Fitting is closed form. Each training target x_{t,j} is regressed on the values exactly 1, 2, …, Q periods earlier, with each channel scaled by its training standard deviation. An age-weighted penalty pulls the coefficients of *older* cycles toward each other: Ω(w) ∝ Σ a_i a_k (w_i − w_k)² over all pairs i < k, with a_i = ((i + 1)/Q)². The solution is one Q × Q system, (G + λρR_Q) w = b. The gain g then follows from a one-dimensional least-squares fit on multi-step training residuals, clipped to [0, 1]. That makes Q + 1 parameters; Q = ⌊720/P⌋ gives 31 for hourly data with P = 24.

Hyperparameters (period, sharing strength λ, decay τ, mean correction) are chosen on the validation split, with one shared setting for all four horizons. The authors' README says the default grid has 15,040 candidates per dataset and horizon.

## Reimplementing it in NumPy

The core of TinyCycle fits in one file. The recursion is unrolled into a J × Q kernel, so the forecast is one `einsum` over the history blocks.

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

Before using it, I checked two pieces against brute force. `predict` matches a block-by-block Python loop to 6e-17. `w @ sharing_penalty(Q) @ w` equals the double sum of eq. (6), and the mean diagonal of R_Q is 1, as Appendix B.2 states. While reading the authors' published `models/tinycycle.py` and `engine/train.py` I also confirmed the conventions the paper leaves implicit: `w[0]` multiplies the most recent block, and training targets start at index 720.

The driver follows the paper's ETT protocol: 12/4/4 months for train/validation/test, standardization fitted on train only, and stride-1 test origins. My search is smaller than the paper's. I fix P = 24 and Q = 30 and search λ (7 values), τ (5) and mean correction (on/off) with the paper's selection rule, the mean over horizons of each candidate's validation MSE divided by the best one at that horizon.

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

The paper's Table 5 reports, for TinyCycle on ETTh1, 0.353 / 0.393, 0.386 / 0.416, 0.406 / 0.433 and 0.431 / 0.468 (MSE / MAE). My MSE is within 0.008 at every horizon, and my four-horizon average is 0.396 / 0.425 against the paper's 0.394 / 0.427. The validation search switched mean correction off, which matches the paper's ETTh1 configuration (Appendix H.2). The whole search took about 2.5 minutes on two CPU cores. The fitted weights put a third of the mass on yesterday and a fifth on the day before. They sum to 0.935, not 1.

## Where the error actually is

To see the decomposition at work, I scored several models on the same test windows. The baselines are repeating the last day; uniform weights w = 1/Q with a refitted gain (the paper's "fixed uniform coefficients" ablation); TinyCycle without the boundary term; and a direct 720 → L linear map, shared across channels and fitted by ridge regression. The linear map has 69k to 519k parameters, and I fixed its ridge strength at 1 without tuning. Every window length here is a multiple of 24, so Π_P averages over whole days.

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

Four observations from my run:

1. **The split is exact.** E_S + E_R matches the total MSE to about 1e-16 for every model, as eq. (2) promises.
2. **E_R hardly moves.** "Repeat last day" forecasts a perfectly periodic window, so its R̂ is zero and its E_R is just the energy of the true Dynamics (0.176 at L = 96, 0.319 at L = 720). Every other model lands within about 0.01 of that number. TinyCycle's Dynamics recovery stays between −1.2 % and 1.9 %. The linear map, with up to 519k parameters, is *negative* at every horizon, so its departures from the daily profile are, on average, worse than predicting none. Almost all the differences between models live in E_S, which is the paper's central claim, seen here on one dataset.
3. **The boundary term doesn't help on ETTh1.** g = 0 is equal or slightly better at every horizon in my run. The paper reports the same thing: removing boundary correction lowers ETTh1's mean MSE by 0.89 %. Averaged over all 32 tasks, though, removing it raises MSE by 18.40 %, and on Exchange by 110.11 %.
4. **Uniform weights come close.** Averaged over horizons, w = 1/Q gives 0.409 / 0.432 against TinyCycle's 0.396 / 0.425. That matches the paper's ETTh1 ablation (0.411 / 0.434) to within 0.002. Uniform weights are actually better at L = 720 in my run, even though (without the boundary term) they lose clearly on validation. Across all datasets the paper reports that fixed uniform coefficients raise MSE by 13.59 %, with the largest losses on Traffic, Electricity and Weather.

## What the paper claims at full scale

These are the paper's numbers, which I did not reproduce beyond ETTh1:

- Over 32 tasks (8 datasets × 4 horizons), full TinyCycle averages MSE 0.321 and MAE 0.345 with 25.25 parameters per task (Table 24). It has the lowest average MSE and MAE among the lightweight models compared (Figure 5). The authors add that "performance differences remain relative to more complex models".
- On an Intel i5-13490F with four threads, TinyCycle uses 15.7 % of MixLinear's parameters and takes 0.25 % of TimeBase's fitting time (Table 1). For ETTh1 it reports 31 parameters and a 0.049 s fit.
- Ablations (Table 24): removing the recursion raises average MSE by 22.89 % and removing the boundary term by 18.40 %. Learning separate coefficients per channel (4,610.75 parameters on average) changes MSE by only 0.03 %.

## Trade-offs and limitations

- **It needs a period and a long history.** With a 96-step look-back on ETTm data (P = 96), TinyCycle has only 2 parameters, and the paper reports "a noticeable performance degradation" (Appendix E.4). Its strength is turning long look-backs into a few numbers. The authors report gains as the look-back grows toward thousands of steps.
- **Weak periodicity breaks the story.** Exchange rates have almost no daily cycle, so the paper treats them as a counterexample. There, Structure reduces to the window's level.
- **It predicts very little Dynamics, by design.** Holidays, regime changes and one-off spikes are Dynamics. My run suggests the large models on this benchmark don't predict them either, so anyone who needs them should measure Rec(R) instead of trusting aggregate MSE.
- **Validation and test can disagree.** On ETTh1, the fitted weights beat uniform weights by a wide margin on validation (0.706 vs 1.030 MSE at L = 96 in a separate run of mine, both without the boundary term). On test the gap shrinks at long horizons and reverses at L = 720. With only four months of test data, a few hundredths of MSE is within the range of distribution shift.
- **The components are descriptive.** The paper's own limitations section says Structure and Dynamics "do not necessarily correspond to the underlying data-generating mechanisms". It also notes a few datasets where the Structure-over-Dynamics pattern doesn't hold.
- **Reproduction scope.** I reimplemented the method from the equations and ran one dataset with a reduced search (Q fixed at 30, 7 of the paper's 16 λ values). I did not run the authors' pipeline. I found no license file in their repository, so the code above is written from scratch rather than adapted from it.

## Takeaways

- TinyCycle forecasts each future day as a learned weighted sum of the same hour on the last Q days, applied recursively, plus a decaying correction at the boundary. Fitting is one Q × Q linear solve and a scalar least-squares fit, with no gradients.
- My NumPy reimplementation reproduces the paper's ETTh1 results within 0.008 MSE per horizon, with 31 parameters and fits that take well under a second on two cores.
- The Structure–Dynamics split is the part worth reusing. It is exact for MSE, takes a few lines of code, and shows that on ETTh1 every model in my comparison, including a 519k-parameter linear map, recovers at most 2.3 % of the Dynamics.
- For an app developer, the practical lesson is to start from cycle-aware baselines. If a forecaster for daily usage, battery or step counts can't beat a 31-parameter recursion on the same hour of previous days, the extra parameters aren't learning anything the cycle doesn't already give you.

## References

- Ao, Fan, Chen, Wei, Yang, Luo, Zhan. *TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting.* arXiv:2612.30439v1, submitted 2026-12-18 (cs.LG, cs.AI). https://arxiv.org/abs/2612.30439
- TinyCycle official implementation (README, `models/tinycycle.py`, `engine/train.py`, `engine/evaluate.py`, `config.py` read; not executed). https://github.com/Oryxo/TinyCycle
- Zeng, Chen, Zhang, Xu. *Are Transformers Effective for Time Series Forecasting?* (DLinear). arXiv:2205.13504. https://arxiv.org/abs/2205.13504
- Lin, Lin, Wu, Chen, Yang. *SparseTSF: Modeling Long-term Time Series Forecasting with 1k Parameters.* arXiv:2405.00946. https://arxiv.org/abs/2405.00946
- Zhou et al. *Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting* (introduces the ETT datasets). arXiv:2012.07436. https://arxiv.org/abs/2012.07436
- ETDataset (ETT-small/ETTh1.csv), CC BY-ND 4.0. https://github.com/zhouhaoyi/ETDataset
