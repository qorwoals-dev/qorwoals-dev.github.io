---
title: "MacroFit: MXFP4 매크로 스케일을 출력 오차로 고르기, Qwen3-0.6B에서 직접 재현해 보기"
tags: [ml, quantization, mxfp4, llm-inference]
english_post: /blog/macrofit-mxfp4-per-row-macro-scaling-hessian/
---

MXFP4는 AMD Instinct MI355X 같은 가속기가 하드웨어로 바로 곱할 수 있는 4비트 포맷입니다. 작은 E2M1 숫자 32개가 2의 거듭제곱 스케일 하나를 공유하는 구조인데, 스케일이 2의 거듭제곱으로만 움직이다 보니 해상도가 낭비됩니다. 그래서 그 위에 더 촘촘한 "매크로" 계수를 하나 더 얹는 방법들이 나왔습니다. 2026년 12월 24일 arXiv에 올라온 *MacroFit: Hardware-Efficient Macro Scaling for MXFP4 Quantization*(Zhao 외, AMD)은 범위가 좁지만 쓸모 있는 주장을 합니다. GEMM 커널 입장에서 가장 싼 배치, 즉 출력 행 하나 전체가 매크로 계수 하나를 공유하는 배치를 쓴다면, 그 계수는 가중치를 얼마나 잘 복원하느냐가 아니라 레이어 *출력*에 얼마나 오차를 만드느냐로 골라야 하고, 이때 활성값 Gram 행렬 전체를 써야 한다는 것입니다.

이 글에서는 동작 원리를 설명하고, 논문에 실린 반례를 정확히 재현한 다음, 2-vCPU 머신에서 Qwen3-0.6B의 모든 선형 레이어에 다섯 가지 선택 규칙을 돌려 봅니다. 논문이 보고한 수치와 제가 직접 잰 수치는 끝까지 구분해서 적습니다.

## 배경: MXFP4에 왜 스케일이 하나 더 필요한가

OCP Microscaling(MX) 포맷에서 MXFP4 블록 하나는 값 32개를 담습니다. 각 값은 E2M1(부호, 지수 2비트, 가수 1비트)이라 크기는 0, 0.5, 1, 1.5, 2, 3, 4, 6 중 하나입니다. 블록이 공유하는 스케일은 E8M0, 즉 가수 없이 8비트 지수만 있어서 2의 거듭제곱만 표현할 수 있습니다. 논문은 AMD Quark의 "even-rounded" 스케일 규칙(vLLM의 MXFP4 경로가 호출하는 바로 그 함수)을 씁니다. 블록의 절댓값 최대치를 `a = m * 2^e`(`m`은 [1, 2) 구간)로 쓰면, `m < 7/4`일 때 스케일은 `2^(e-2)`, 아니면 `2^(e-1)`입니다. 그래서 가장 큰 원소는 E2M1 반올림과 6에서의 포화 전에 [3.5, 7) 사이에 놓입니다.

스케일이 두 배 단위로만 움직이니 E2M1 격자가 실제 값과 어긋나게 놓이는 경우가 많습니다. Macro Block Scaling(MBS, Chhugani 외)은 `{1, 1 + 1/16, ..., 1 + 15/16}` 격자에서 고른 더 정밀한 계수 `c`를 추가합니다. `c * w`를 양자화하고 나올 때 `c`로 나눠 주는 방식입니다. `c`를 곱하면 값들이 2의 거듭제곱 격자에 대해 미끄러지듯 위치가 바뀝니다. 논문은 지수 한계에서 멀리 떨어져 있다면 `c`를 두 배로 해도 복원 결과가 같다고 지적하므로, [1, 2) 안의 16개 점이면 쓸모 있는 범위를 다 덮습니다. MBS는 가중치 복원 제곱 오차가 가장 작은 `c`를 고릅니다.

문제는 공유 단위입니다. 계수가 입력 열 128개마다 바뀌면 커널이 리덕션 루프 안에서 부분 내적을 매번 다시 스케일해야 합니다. 출력 행 전체가 계수 하나를 공유하면 완성된 내적에 에필로그에서 역수를 한 번만 곱하면 됩니다. 논문은 이를 MI355X에서 측정했습니다. Qwen3-8B를 vLLM으로 서빙(동시 요청 128개, 입력 8K / 출력 1K)했을 때, 행 단위 스케일링은 일반 MXFP4 round-to-nearest 대비 출력 처리량을 0.44% 깎았고 128열 단위 스케일링은 6.03%를 깎았습니다. 커널 마이크로벤치마크에서는 행 단위가 기준 지연 시간의 1.03배, 128열 단위가 1.45배였습니다.

## MacroFit이 계수를 고르는 방법

출력 행 `w_r`과 후보 `c`에 대해 가중치 오차는 `dw_r(c) = Q(c * w_r) / c - w_r`입니다. 양자화된 캘리브레이션 입력 `X_hat`(토큰 × 입력 채널)이 주어지면, 이 가중치 오차가 출력에 만드는 오차는 다음과 같습니다.

```text
|| dw_r(c) X_hat^T ||^2  =  dw_r(c) H dw_r(c)^T,      H = X_hat^T X_hat
```

`H`는 양자화된 활성값의 (중심화하지 않은) Gram 행렬이고, 논문은 이를 경험적 활성 헤시안이라고 부릅니다. MBS는 `H = I`인 특수한 경우입니다. MacroFit은 16개 후보를 전부 dense `H`로 점수 매기고 행마다 최솟값을 고릅니다. 레이어 전체 오차는 행별로 독립인 항들의 합이므로, 행 단위 선택이 곧 해당 캘리브레이션 데이터에서 모든 행에 대한 정확한 최솟값입니다. 근사나 역행렬이 필요 없고, `H`가 특이 행렬이어도 문제없습니다.

왜 더 싼 근사 대신 dense 행렬을 쓸까요? 행을 32개씩의 MXFP4 그룹으로 나누면 점수는 그룹 내부 항 `e_k^T H_kk e_k`와 그룹 간 항 `2 e_k^T H_kl e_l`로 분해됩니다. 대각이나 블록 대각 점수는 앞쪽만 남깁니다. 그런데 행 전체가 공유하는 계수는 모든 그룹의 반올림을 한꺼번에 움직이므로, 서로 다른 그룹의 오차가 내적 안에서 더해지기도 하고 상쇄되기도 합니다. 이걸 볼 수 있는 건 그룹 간 항뿐입니다. 그리고 행 하나가 계수 하나를 공유한다는 제약 덕분에 결합 탐색이 감당할 만해집니다. 그룹 수의 16제곱이 아니라 행 폭과 무관하게 후보 16개만 보면 되기 때문입니다.

논문은 같은 16개 후보 위에서 다섯 규칙을 비교합니다. RTN(계수 없음, 즉 `c = 1`), MBS(가중치 오차), Diagonal(`H_ii`만), Block-32(MXFP4 그룹마다 32x32 블록 하나), Dense(MacroFit)입니다.

## 재현: 양자화기

아래 모든 실험 환경은 Python 3.13.18, `torch==2.16.0+cpu`, `transformers==5.27.1`, 공유 vCPU 2개, GPU 없음입니다. 가짜 양자화기는 논문 부록 B를 따릅니다. E2M1 중간점은 0에서 먼 쪽으로 반올림하는데, 논문이 명시한 두 동점 사례(3.5는 4로, Triton 커널은 5를 6으로)와 일치합니다.

```python
import torch

E2M1 = torch.tensor([0.0, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 6.0])
CANDIDATES = [1 + j / 16 for j in range(16)]  # the MBS/MacroFit grid {1 + j/16}


def e8m0_even_scale(amax):
    # amax = m * 2**e with m in [1, 2): scale = 2**(e-2) if m < 7/4 else 2**(e-1)
    f, E = torch.frexp(amax)              # amax = f * 2**E, f in [0.5, 1)
    m, e = 2 * f, E - 1
    exp = torch.where(m < 1.75, e - 2, e - 1)
    return torch.where(amax > 0, torch.ldexp(torch.ones_like(amax), exp),
                       torch.ones_like(amax))


def round_e2m1(u):
    # nearest E2M1 level, midpoints rounded away from zero, saturate at 6
    a = u.abs().clamp(max=6.0)
    mids = (E2M1[1:] + E2M1[:-1]) / 2     # 0.25, 0.75, ..., 5.0
    idx = torch.bucketize(a, mids.to(a.dtype), right=True)
    return torch.sign(u) * E2M1.to(a.dtype)[idx]


def mxfp4(x, group=32):
    """Fake-quantize the last dim in groups of 32: E2M1 values, E8M0 scale."""
    g = x.reshape(*x.shape[:-1], -1, group)
    s = e8m0_even_scale(g.abs().amax(-1, keepdim=True))
    return (round_e2m1(g / s) * s).reshape(x.shape)


def candidate_errors(W):
    """dW[k] = Q(c_k * W) / c_k - W for every candidate c_k, shape (16, m, d)."""
    return torch.stack([mxfp4(c * W) / c - W for c in CANDIDATES])
```

## 검증 1: 논문의 반례를 정확히

부록 C는 `H`의 대각 블록만 보는 규칙으로는 Dense가 고르는 답을 항상 찾을 수 없다는 것을 증명합니다. 구성은 폭 64인 행 `w = [1 (x32), 15/8 (x32)]`와, 비대각 블록의 부호만 다른 두 Gram 행렬 `[[4I, +-3I], [+-3I, 4I]]`입니다. 논문은 후보 `k = 17, 25, 26`(`c = k/16`)에서의 정규화된 Dense 손실을 정확한 분수로 표에 실었습니다. 위 양자화기로 돌려 보면:

```python
# Appendix C, Proposition 1 of arXiv:2612.40738, checked numerically (B = 32).
from fractions import Fraction
import torch
from mxfp4 import candidate_errors

torch.set_default_dtype(torch.float64)
B = 32
w = torch.cat([torch.ones(B), torch.full((B,), 15 / 8)])[None]   # 1 x 64 weight row
I = torch.eye(B)
H = {"H+": torch.cat([torch.cat([4 * I, 3 * I], 1), torch.cat([3 * I, 4 * I], 1)]),
     "H-": torch.cat([torch.cat([4 * I, -3 * I], 1), torch.cat([-3 * I, 4 * I], 1)])}

dW = candidate_errors(w)[:, 0]                       # (16 candidates, 64)
frac = lambda v: str(Fraction(v).limit_denominator(100_000))
for name, Hs in H.items():
    dense = torch.einsum("ki,ij,kj->k", dW, Hs, dW)
    bd = Hs * torch.block_diag(torch.ones(B, B), torch.ones(B, B))
    block = torch.einsum("ki,ij,kj->k", dW, bd, dW)
    k = lambda v: 16 + int(v.argmin())               # candidate c = k / 16
    print(f"{name}: block-diagonal picks k={k(block)}, dense picks k={k(dense)}; "
          f"dense loss/(4B) at k=17,25,26 = "
          + ", ".join(frac(dense[j - 16].item() / (4 * B)) for j in (17, 25, 26)))
```

```text
H+: block-diagonal picks k=17, dense picks k=25; dense loss/(4B) at k=17,25,26 = 53/18496, 37/40000, 109/10816
H-: block-diagonal picks k=17, dense picks k=26; dense loss/(4B) at k=17,25,26 = 77/18496, 253/40000, 37/10816
```

여섯 개 분수가 모두 논문의 표와 같고, 선택 결과도 같습니다. 블록 대각 점수는 두 행렬 모두에서 `k = 17`을 고르고, Dense는 `H+`에서 25, `H-`에서 26을 고릅니다. 두 승자는 똑같은 MXFP4 코드를 만들고 마지막 `1/c`만 다릅니다. 그 차이가 뒤쪽 절반 오차의 부호를 뒤집어서, 한쪽 상관 부호에서는 앞쪽 절반 오차와 상쇄되고 다른 쪽에서는 상쇄되지 않는 것입니다. 16개 후보 전부에 대해 양쪽 절반의 양자화 값도 논문의 `(a_k, b_k)` 표와 비교했고(`k = 20`의 5→6 동점 포함, 출력은 생략), 모두 일치했습니다. 즉 이 입력들에서 양자화기가 논문의 반올림 규칙을 그대로 따릅니다.

## 함수로 정리한 선택 규칙

```python
import torch
from mxfp4 import mxfp4, CANDIDATES


def select_row_factors(W, H, rule="dense"):
    """Pick one macro factor per output row of W (m x d).

    H is the Gram X_hat^T X_hat of quantized calibration inputs (d x d).
    rule: "mbs" (weight SSE), "diag", "block32", or "dense" (MacroFit).
    """
    if rule == "diag":
        H = torch.diag(torch.diag(H))
    elif rule == "block32":
        mask = torch.block_diag(*[torch.ones(32, 32, dtype=H.dtype)] * (H.shape[0] // 32))
        H = H * mask
    scores = []
    for c in CANDIDATES:
        dW = mxfp4(c * W) / c - W                      # whole-row error under c
        scores.append((dW ** 2).sum(1) if rule == "mbs"
                      else ((dW @ H) * dW).sum(1))      # dW_r H dW_r^T per row
    idx = torch.stack(scores).argmin(0)                 # first minimizer on ties
    c = torch.tensor(CANDIDATES, dtype=W.dtype)[idx][:, None]
    return c[:, 0], mxfp4(c * W) / c                    # factors, dequantized weights
```

## 검증 2: Qwen3-0.6B의 모든 선형 레이어

논문 실험은 GPU에서 Qwen3-8B, Gemma-4-12B, Qwen3.5-35B-A3B로 진행됐습니다. 저는 같은 다섯 규칙을 Qwen3-0.6B(CPU, FP32)에 레이어별로 돌렸습니다.

- 캘리브레이션: WikiText-2 train 분할에서 512토큰 창 16개(8,192토큰). 논문은 최대 512토큰짜리 Pile 텍스트 128개를 씁니다.
- 활성값: 각 프로젝션 입력은 양자화하지 않은 모델에서 가져와 일반 MXFP4 round-to-nearest를 적용하고, `H = X_hat^T X_hat`로 둡니다. 논문 기본 설정은 MBS로 양자화된 모델의 입력을 쓰고 토큰별 활성 매크로 계수를 쓰며, 일반 RTN 활성값은 Table 14의 ablation으로 다룹니다.
- 홀드아웃: WikiText-2 test 분할에서 따로 뽑은 512토큰 창 8개로, 가중치가 유발한 오차 `E_weight`와 W4A4 전체 오차 `||X_hat W_hat^T - X W^T||^2`를 잽니다.
- 대상: 프로젝션 196개 전부(28개 블록의 q, k, v, o, gate, up, down), 행 344,064개. 임베딩과 LM head는 양자화하지 않습니다.

캘리브레이션 스크립트의 점수 계산 루프는 `select_row_factors`와 같은 계산입니다. 레이어 0의 `q_proj`에 이 함수를 다시 돌려 보니 네 규칙 모두에서 스크립트의 선택과 100% 같은 행을 골랐습니다. 아래는 모든 레이어에 대한 요약입니다(QSNR은 dB 단위 `10 log10(signal / error)`의 레이어 평균, `E_weight %`는 홀드아웃에서 가중치가 유발한 오차를 모두 합해 기준 출력 에너지 대비 백분율로 나타낸 값).

```text
196 projections, 344,064 rows
method    weight QSNR  E_weight %  W4A4 QSNR (layer means; E_weight pooled)
rtn            18.911      0.7998     16.493
mbs            19.244      0.7047     16.675
diag           19.068      0.5749     16.960
block32        19.048      0.5198     17.048
dense          19.011      0.4630     17.242
dense vs mbs: higher weight error in 196/196 layers, lower W4A4 output error in 196/196
dense vs mbs     : changed 87.49% of rows; on changed rows dense wins held-out 85.18%, pooled SSE reduction 37.15%
dense vs diag    : changed 79.75% of rows; on changed rows dense wins held-out 79.34%, pooled SSE reduction 23.37%
dense vs block32 : changed 76.45% of rows; on changed rows dense wins held-out 76.50%, pooled SSE reduction 14.41%
```

논문이 설명한 패턴이 이 규모에서도 뚜렷하게 나타납니다.

- 가중치 QSNR은 MBS가 가장 좋습니다. 그게 MBS의 최적화 대상이니 당연합니다. Dense는 196개 레이어 전부에서 MBS보다 가중치 QSNR이 *낮고*, 동시에 196개 전부에서 홀드아웃 W4A4 전체 출력 QSNR이 *높습니다*. 논문도 Qwen3-8B의 Block-128 변형에서 같은 갈림을 보고합니다. 가중치 QSNR은 252개 레이어 전부에서 떨어지고, W4A4 출력 QSNR은 247개에서 올랐습니다.
- `H`를 더 많이 남길수록 출력 지표가 단조롭게 좋아집니다. RTN, MBS, Diagonal, Block-32, Dense 순입니다. 그룹 간 항만 추가하는 단계(Block-32에서 Dense)에서 홀드아웃 `E_weight` 합계가 출력 에너지 대비 0.5198%에서 0.4630%로 11% 더 줄었습니다.
- Dense와 Block-32는 행의 76.45%에서 다른 계수를 고릅니다. 논문의 Qwen3-8B 수치는 75.43%입니다. 선택이 바뀐 행에서 Dense의 홀드아웃 가중치 유발 오차가 더 낮은 비율은 76.50%(논문 70.53%), 합산 감소율은 14.41%(논문 21.83%)입니다. 모델, 데이터, 활성 경로가 다르므로 방향과 대략적인 크기만 비교하는 게 맞습니다.

레이어 국소 오차가 최종 지표는 아니므로, WikiText-2 test에서 또 다른 창 16개(예측 토큰 8,176개)로 토큰 단위 perplexity도 쟀습니다. 모든 프로젝션의 가중치와 입력을 MXFP4로 둔 W4A4입니다. FP32와 RTN 줄은 한 번의 실행에서, 나머지 네 줄은 같은 스크립트의 두 번째 실행에서 나왔고, 괄호 안 시간은 공유 CPU에서 방법별로 걸린 시간입니다.

```text
fp32        ppl 27.244
rtn         ppl 44.647  (88s)
mbs         ppl 43.327  (92s)
diag        ppl 39.721  (87s)
block32     ppl 40.913  (86s)
dense       ppl 37.201  (84s)
```

Dense는 RTN과 full precision 사이 perplexity 격차의 약 43%를 회복하고, MBS는 8%에 그칩니다. Block-32는 국소 오차가 더 낮은데도 여기서는 Diagonal보다 나쁩니다. 레이어 국소 이득이 그대로 옮겨지지 않는다는 점을 보여 주는데, 논문도 헤시안 변형과 캘리브레이션 분할에 따라 최종 결과가 단조롭지 않다고 보고합니다. 작은 모델에 꽤 가혹한 W4A4 설정, 캘리브레이션 분할 하나, 실행 한 번짜리 결과이므로 벤치마크가 아니라 방향을 확인하는 sanity check로 봐 주세요.

## 논문이 큰 모델에서 보고한 결과

다음은 제 수치가 아니라 논문의 수치입니다. 주요 행 단위 W4A4 비교에서 MacroFit은 MBS 대비 WikiText-2 단어 perplexity를 Qwen3-8B에서 13.82→13.31, Gemma-4-12B에서 12.39→10.93, Qwen3.5-35B-A3B에서 8.46→8.36으로 낮추고, 6개 태스크 평균 정확도도 세 모델 모두에서 올립니다(67.12→67.61, 61.20→61.79, 74.67→75.51). 저자들은 정확도 쪽에 신중합니다. Qwen3-8B와 Gemma-4-12B에서 6개 태스크 이득의 paired 95% bootstrap 구간은 0을 포함하고, Qwen3-8B의 캘리브레이션 분할 네 개 중 Dense가 Diagonal보다 평균 정확도가 높은 건 두 개뿐입니다. 레이어 단위 출력 QSNR 이득은 네 분할 모두에서 거의 같은데도(+0.206~+0.208 dB) 그렇습니다. MXFP4 그룹을 16개 값으로 줄이고 128열마다 계수를 하나 두면 MacroFit의 6개 태스크 평균은 NVFP4 RTN과 0.44포인트 차이까지 좁혀집니다.

## 트레이드오프와 한계

- **최적화 대상은 W4A4 전체 오차가 아니라 가중치가 유발한 오차입니다.** 논문의 "Full" 목적 함수는 가중치 오차와 활성 오차의 상호작용까지 점수에 넣어 W4A4 전체 오차를 더 낮춥니다. 최종 perplexity는 Qwen3-8B에서는 Dense, Gemma-4-12B에서는 Full이 나았습니다. 어느 쪽도 확실한 승자는 아닙니다.
- **캘리브레이션 비용은 `d^2`에 비례합니다.** Dense는 프로젝션 입력마다 `d x d` Gram 행렬이 필요합니다. 0.6B 모델에서는 부담이 적지만(제 캘리브레이션 전체가 forward 포함, float64로 2 vCPU에서 약 20분), 논문의 Qwen3-8B 실행에서는 FP32 Gram이 모두 33.8 GiB였고 누적과 탐색에 Dense 284.9초, Diagonal 261.6초가 걸렸습니다. 라우팅되는 MoE 전문가는 입력 폭보다 적은 캘리브레이션 토큰을 받는 경우가 많아 Gram이 특이 행렬이 됩니다. 점수 계산 자체는 되지만 적은 데이터로 맞춘 결과입니다.
- **행 단위는 레이아웃 선택입니다.** 논문 Table 1에서 더 촘촘한 공유(32~256열)가 대체로 품질이 좋지만 엄밀히 단조롭지는 않고, 커널 시간이 듭니다. MacroFit은 값싼 레이아웃에서 최대한을 뽑아내는 방법입니다.
- **경쟁이 아니라 조합입니다.** 계수는 GPTQ식 가중치 업데이트 전에 정해지고, 논문은 GPTQ나 SoScale식 탐색 앞에 붙일 수 있음을 보입니다. 다만 그 조합들은 활성 경로를 맞추지 않은 채 비교했습니다.
- **제 재현은 범위가 좁습니다.** 작은 모델 하나, 캘리브레이션 분할 하나, 태스크 정확도 없음, 업스트림 활성값은 양자화하지 않음, 활성값에는 논문의 토큰별 계수 대신 일반 RTN을 썼습니다.

## 정리

- 출력 행마다 매크로 계수를 하나 두면 후보가 16개뿐이라, 각 후보를 dense 활성 Gram 행렬 아래에서 실제 출력 오차로 점수 매길 여유가 있습니다.
- 가중치 복원 오차는 잘못된 목표입니다. Qwen3-0.6B에서 Dense의 선택은 196개 레이어 전부에서 가중치 QSNR은 더 나쁘고 출력 QSNR은 더 좋았습니다.
- 그룹 간 항이 중요합니다. 32x32 대각 블록만 남기면 논문에서도 이 재현에서도 약 4분의 3의 행에서 결정이 달라집니다.
- 추론 비용은 행 단위 MBS와 같으므로 행 단위 MXFP4 파이프라인에 쉽게 적용할 수 있습니다. 그래도 최종 지표는 확인하세요. 논문에서도 제 실행에서도 국소 오차와 perplexity가 똑같이 움직이지는 않았습니다.

## 참고 자료

- Zhao et al., "MacroFit: Hardware-Efficient Macro Scaling for MXFP4 Quantization" (arXiv:2612.40738, v1, 2026년 12월 24일): https://arxiv.org/abs/2612.40738
- Chhugani et al., "Unveiling the Potential of Quantization with MXFP4: Strategies for Quantization Error Reduction" (Macro Block Scaling): https://arxiv.org/abs/2603.08713
- OCP Microscaling Formats (MX) Specification v1.0: https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf
- Rouhani et al., "Microscaling Data Formats for Deep Learning": https://arxiv.org/abs/2310.10537
- vLLM v0.9.1 MXFP4 유틸리티 (AMD Quark를 통한 even-rounded E8M0 스케일): https://raw.githubusercontent.com/vllm-project/vllm/v0.9.1/vllm/model_executor/layers/quantization/utils/mxfp4_utils.py
- Frantar et al., "GPTQ": https://arxiv.org/abs/2210.17323
- Zhao et al., "SoScale: Second-Order Scale Search for FP4 Quantization": https://arxiv.org/abs/2611.16426
- Qwen3-0.6B 모델 카드: https://huggingface.co/Qwen/Qwen3-0.6B
- WikiText 데이터셋: https://huggingface.co/datasets/Salesforce/wikitext
