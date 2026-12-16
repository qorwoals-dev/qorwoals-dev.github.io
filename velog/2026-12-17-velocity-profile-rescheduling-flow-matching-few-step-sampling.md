---
title: "Velocity-profile 재스케줄링: 재학습 없이 flow-matching 이미지 모델의 샘플링 스텝 줄이기"
tags: [ml, flow-matching, diffusers, inference]
english_post: /blog/velocity-profile-rescheduling-flow-matching-few-step-sampling/
---

Stable Diffusion 3.5 같은 flow-matching 이미지 생성 모델은 노이즈에서 데이터까지 ODE를 적분해서 이미지를 만듭니다. 적분 스텝 하나가 거대한 트랜스포머의 forward pass 한 번입니다(classifier-free guidance를 쓰면 두 번). 그래서 스텝 수, 즉 NFE(number of function evaluations)가 이미지 생성 비용의 대부분을 차지합니다. 8스텝을 6스텝으로 줄이면 GPU 시간이 4분의 1 줄어듭니다.

적은 스텝으로 생성하려는 연구는 대부분 무언가를 새로 학습합니다. distill한 student 모델, 학습된 solver, 최적화된 timestep 스케줄 같은 것들입니다. 2026년 12월 15일에 올라온 프리프린트 [Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets](https://arxiv.org/abs/2612.24199)(Bondar, Babenko)는 훨씬 값싼 방법을 살펴봅니다. 모델과 Euler sampler는 그대로 두고, 스텝을 *어디에* 둘지만 바꿉니다. `diffusers`에서는 `sigmas=`로 리스트 하나를 넘기면 끝입니다. 논문에 따르면 Stable Diffusion 3.5 Medium에서 "ease-in-out"이라는 그리드는 6스텝만으로 기본 스케줄이 8스텝을 써야 얻는 CLIPScore에 도달했습니다.

이 글에서는 아이디어를 설명하고, 실제 `diffusers` scheduler로 논문의 스텝 그리드를 재현한 뒤, 장난감 모델로 "가장 좋은" 그리드가 왜 모델마다 다른지 보여 드립니다.

## 배경: flow matching에서 스텝 스케줄이란

[Flow matching](https://arxiv.org/abs/2210.02747)과 [rectified flow](https://arxiv.org/abs/2209.03003)는 노이즈 샘플 `x0 ~ N(0, I)`과 데이터 `x1`을 잇는 직선 경로 위에서 네트워크를 학습합니다.

```text
x_tau = x0 + tau * (x1 - x0),   tau in [0, 1]
```

네트워크 `v_theta(x, tau)`는 이 경로를 따라가는 속도를 배웁니다. 샘플링은 `tau = 0`의 노이즈에서 시작해 `dx/dtau = v_theta(x, tau)`를 `tau = 1`까지 적분합니다. Euler 방법과 그리드 `tau_0 = 0 < tau_1 < ... < tau_N = 1`을 쓰면 한 스텝은 다음과 같습니다.

```text
x_{i+1} = x_i + v_theta(x_i, tau_i) * (tau_{i+1} - tau_i)
```

그리드는 마음대로 정할 수 있습니다. ODE의 정확한 해는 그리드와 무관하지만 이산화 오차는 그리드에 따라 달라지고, 4~8스텝에서는 이 오차가 큽니다. [Stable Diffusion 3](https://arxiv.org/abs/2403.03206)는 같은 경로를 노이즈 레벨 `sigma = 1 - tau`로 씁니다(sigma = 1이 순수 노이즈, 0이 이미지). 여기에 해상도에 따른 **time shift**도 적용합니다.

```text
S_s(sigma) = s * sigma / (1 + (s - 1) * sigma)
```

논문은 SD3.5 Medium에 `s = 3`을 씁니다. 이 shift는 양 끝점은 그대로 두면서 노드를 노이즈 쪽으로 몰아줍니다.

## 아이디어: 그리드를 velocity profile로 표현하기

이 논문은 저자의 이전 연구 [Velocity Scheduled Flow Matching](https://arxiv.org/abs/2607.11442)(VSFM)을 바탕으로 합니다. `t in [0, 1]` 위에서 정의되고 적분하면 1이 되는 속도 프로파일 `v(t) >= 0`을 잡습니다. 이것을 적분한 `alpha(t)`가 *movement profile*이고, 0에서 1까지 증가합니다. 이제 샘플이 같은 직선 위를 움직이되 속도만 `v(t)`로 바뀝니다.

```text
v~(x, t) = v(t) * v_theta(x, alpha(t))
```

`tau = alpha(t)`로 치환하면 네트워크가 학습한 원래 ODE로 그대로 돌아옵니다. 즉 프로파일은 **정확한 해는 건드리지 않고 이산화 방식만 바꿉니다**. `t`에서 균일한 그리드로 Euler를 돌리는 것은, 비균일 그리드 `tau_i = alpha(i/N)` 위에서 같은 N번의 네트워크 호출로 보통의 Euler를 돌리는 것과 똑같습니다. 재학습도, 새 solver도 필요 없습니다.

논문은 모션 플래닝에서 가져온 다항식 프로파일 여섯 개를 씁니다.

| 프로파일 | `alpha(t)` | 형태 |
|---|---|---|
| linear | `t` | 등속 |
| uniform deceleration | `2t - t^2` | 감속형: 빠르게 출발해서 데이터 쪽에서 속도가 0 |
| coasting | `(3t - t^3)/2` | 감속형 |
| smooth landing | `1 - (1 - t)^3` | 감속형 |
| ease-in-out | `3t^2 - 2t^3` | 대칭형: 양 끝에서 속도 0 |
| minimum jerk | `10t^3 - 15t^4 + 6t^5` | 대칭형 |

SD3.5에서는 프로파일을 모델 고유의 shift와 합성합니다. 노이즈 레벨 `1 - alpha(i/N)`을 넘기면 `diffusers`가 여기에 `S_3`을 적용하므로, sampler는 `sigma_i = S_3(1 - alpha(i/N))`을 방문합니다. 논문은 이 합성도 유효한 movement profile임을 보입니다(Eq. 4). shift는 노이즈 쪽에서 속도를 `s`로 나누고 데이터 쪽에서 `s`를 곱합니다. 그래서 linear 프로파일에서는 노이즈 쪽 스텝이 짧아지는 만큼 데이터 쪽 스텝이 반드시 길어집니다. 대칭형 프로파일은 양 끝 속도가 0이라 shift 뒤에도 양 끝을 모두 촘촘하게 유지합니다.

## 실제 scheduler로 그리드 재현하기

그리드 자체는 (접근 승인이 필요한) SD3.5 가중치 없이도 확인할 수 있습니다. 파이프라인은 `FlowMatchEulerDiscreteScheduler`를 쓰는데, 아래 스크립트는 이것을 `shift=3.0`으로 만들고 각 스케줄이 방문하는 노이즈 레벨을 출력합니다. Python 3.13, numpy 2.5.5, torch 2.16.0+cpu, diffusers 0.43.0(오늘 기준 PyPI 최신)에서 실행했습니다. 논문이 쓴 diffusers 0.35.2에서도 출력이 똑같았습니다.

```python
# Print the noise levels the SD3-style Euler sampler actually visits.
# Needs only torch + diffusers (no model weights): shift=3.0 is the value the paper uses.
import numpy as np
from diffusers import FlowMatchEulerDiscreteScheduler

PROFILES = {
    "linear":       lambda t: t,
    "uniform dec.": lambda t: 2 * t - t**2,
    "ease-in-out":  lambda t: 3 * t**2 - 2 * t**3,
    "minimum jerk": lambda t: 10 * t**3 - 15 * t**4 + 6 * t**5,
}

def profile_sigmas(alpha, n):
    t = np.arange(n) / n
    return (1.0 - alpha(t)).tolist()      # what you pass as `sigmas=`

sched = FlowMatchEulerDiscreteScheduler(num_train_timesteps=1000, shift=3.0)
sched.set_timesteps(num_inference_steps=4)
print(f"{'native':<13}", np.round(sched.sigmas.numpy(), 3))
for name, alpha in PROFILES.items():
    sched.set_timesteps(sigmas=profile_sigmas(alpha, 4))
    print(f"{name:<13}", np.round(sched.sigmas.numpy(), 3))

for n in (16, 24):
    for name in ("linear", "ease-in-out"):
        sched.set_timesteps(sigmas=profile_sigmas(PROFILES[name], n))
        s = sched.sigmas.numpy()
        print(f"N={n} {name:<12} last step covers {100 * (s[-2] - s[-1]):.1f}% of the noise range")
for n in (4, 8, 28):
    sched.set_timesteps(num_inference_steps=n)
    print(f"native N={n:<3} last node sigma = {sched.sigmas[-2].item():.4f}")
```

출력:

```text
native        [1.    0.858 0.602 0.009 0.   ]
linear        [1.   0.9  0.75 0.5  0.  ]
uniform dec.  [1.    0.794 0.5   0.167 0.   ]
ease-in-out   [1.    0.942 0.75  0.357 0.   ]
minimum jerk  [1.    0.963 0.75  0.257 0.   ]
N=16 linear       last step covers 16.7% of the noise range
N=16 ease-in-out  last step covers 3.3% of the noise range
N=24 linear       last step covers 11.5% of the noise range
N=24 ease-in-out  last step covers 1.5% of the noise range
native N=4   last node sigma = 0.0089
native N=8   last node sigma = 0.0089
native N=28  last node sigma = 0.0089
```

논문의 Table 1, 그리고 Section 2.2의 마지막 스텝 비율과 일치합니다. 눈에 띄는 점이 두 가지 있습니다.

**기본(native) 스케줄은 스텝 하나를 낭비합니다.** 기본 설정에서 scheduler는 N개의 노드를 1부터 *이미 shift된* 최소 학습 sigma(`S_3(0.001)`, 약 0.003)까지 균일하게 깔고, 그다음에 한 번 더 shift합니다. 그래서 마지막 노드는 N과 상관없이 항상 0.009 근처에 놓입니다. 파이프라인 기본값인 28스텝도 마찬가지입니다. N = 4일 때는 네트워크 호출 네 번 중 한 번이 노이즈 범위의 0.9%만 담당해서 이미지를 거의 바꾸지 못합니다. 논문은 이것을 Lin et al.이 diffusion 스케줄의 노이즈 쪽 끝에서 찾아낸 결함에 빗대는데, 여기서는 데이터 쪽 끝에서 일어납니다. 낭비는 1/N로 줄어들기 때문에 스텝 수가 적을수록 문제가 큽니다.

**linear에 shift를 합치면 마지막 스텝이 길게 남습니다.** 16스텝에서도 linear 프로파일의 마지막 스텝은 노이즈 범위의 16.7%를 차지합니다. ease-in-out은 3.3%입니다.

## 논문이 측정한 것

실험 설정은 다음과 같습니다. SD3.5 Medium을 half precision, 1024×1024, guidance 7.0, Euler 샘플링으로 돌렸습니다. PartiPrompts 1,632개 전체와 DrawBench 200개 전체에 대해 프롬프트당 이미지 한 장씩 만들었고, 모든 스케줄에서 seed 42를 써서 같은 노이즈에서 시작하는 paired 비교가 되게 했습니다. 프롬프트 정합도는 CLIPScore로, 수렴 정도는 각 세트의 첫 50개 프롬프트에서 100-NFE 이미지와의 PSNR로 쟀습니다. 두 번째 모델로는 저자들이 TorchCFM 레시피로 CIFAR-10에서 직접 학습한 I-CFM UNet을 쓰고, 샘플 50,000장의 FID로 평가했습니다.

SD3.5 Medium 결과(논문 수치 그대로 인용):

- **4 NFE.** ease-in-out이 25.69(Parti), 24.54(DrawBench)였고, linear는 24.17과 23.60, native는 21.74와 21.67이었습니다. paired bootstrap으로 본 native 대비 향상은 Parti에서 4.01(95% CI 3.77–4.23), DrawBench에서 2.44(2.08–2.79)였습니다.
- **6 NFE vs 8 NFE.** 6스텝 ease-in-out이 27.58과 26.09, 8스텝 native가 27.44와 25.98이었습니다. 논문은 이것을 25% 적은 호출로 같은 프롬프트 정합도를 얻은 것으로 봅니다.
- **16 NFE 이상.** CLIPScore가 포화되어 native, linear, ease-in-out, minimum jerk의 차이가 0.17 이내였습니다. 하지만 이미지는 계속 바뀌었습니다. 24 NFE에서 ease-in-out은 기준 이미지와의 PSNR이 16.1 dB(DrawBench), 18.3 dB(Parti)였고, linear는 12.6 dB와 12.4 dB였습니다. linear가 50스텝은 써야 닿는 수준입니다.
- **감속형 프로파일**은 두 프롬프트 세트 모두에서 4~24 NFE 전 구간에 걸쳐 가장 나빴습니다.

CIFAR-10 모델에서는 이야기가 다릅니다. 4 NFE에서는 역시 ease-in-out이 가장 좋았지만(FID 48.41, linear는 53.77), 24 NFE에서는 coasting이 가장 좋았습니다(6.27, ease-in-out은 6.32). 32~100 NFE에서는 이전 VSFM 논문에서 보고한 대로 감속형 프로파일이 계속 앞섰습니다. SD3.5에 대한 저자들의 설명은 이렇습니다. 감속형 프로파일은 순수 노이즈에서 출발하는 첫 스텝이 긴데, "an error made in a long first step cannot be repaired by short steps near the data."

## 장난감 실험: 순위가 모델마다 다른 이유

GPU 없이 효과를 보기 위한 **장난감 예제**입니다. 논문의 실험이 아닙니다. 데이터는 성분이 세 개인 2차원 가우시안 혼합입니다. 이 경우 flow-matching 속도 `E[x1 - x0 | x_tau]`를 닫힌 형태로 구할 수 있으므로, 완벽하게 학습된 네트워크 대신 쓸 수 있습니다. 모든 스케줄이 같은 노이즈 샘플 4,000개에서 출발해 같은 속도장을 `s = 3` shift와 함께 적분합니다. 스크립트는 N스텝 결과와 4,000스텝 기준 결과 사이의 RMS 거리를 출력합니다. numpy만 쓰고, 3초 정도면 끝납니다.

```python
# Toy illustration only -- not the paper's experiment and not its numbers.
# One exact flow-matching velocity field, integrated with plain Euler on grids
# set by different velocity profiles (composed with an SD3-style shift s=3).
import numpy as np

rng = np.random.default_rng(0)
MU = np.array([[-2.0, 0.0], [2.0, 0.0], [0.0, 2.5]])  # 3-component 2D mixture
S = 0.05                                             # component std (sharp data end)

def velocity(x, tau):
    """Exact E[x1 - x0 | x_tau] for x_tau = (1-tau) x0 + tau x1, x0 ~ N(0, I),
    x1 ~ mixture of N(mu_k, S^2 I). Stands in for a trained network v_theta(x, tau)."""
    var = (1 - tau) ** 2 + (tau * S) ** 2
    d = x[:, None, :] - tau * MU[None]               # (n, K, 2)
    logw = -(d ** 2).sum(-1) / (2 * var)
    w = np.exp(logw - logw.max(1, keepdims=True))
    w /= w.sum(1, keepdims=True)
    e_x1 = MU[None] + (tau * S**2 / var) * d          # E[x1 | x_tau, k]
    e_x0 = ((1 - tau) / var) * d                      # E[x0 | x_tau, k]
    return (w[..., None] * (e_x1 - e_x0)).sum(1)

def shift(sigma, s=3.0):                              # sigma = 1 - tau (noise level)
    return s * sigma / (1 + (s - 1) * sigma)

PROFILES = {                                          # movement profiles alpha(t)
    "linear":         lambda t: t,
    "uniform decel.": lambda t: 2 * t - t**2,
    "smooth landing": lambda t: 1 - (1 - t) ** 3,
    "ease-in-out":    lambda t: 3 * t**2 - 2 * t**3,
    "minimum jerk":   lambda t: 10 * t**3 - 15 * t**4 + 6 * t**5,
}

def sigma_grid(name, n):
    if name == "native-style":                        # mimics the diffusers default
        smin = shift(1 / 1000)                        # shifted training sigma_min
        return np.append(shift(np.linspace(1.0, smin, n)), 0.0)
    t = np.arange(n) / n
    return np.append(shift(1 - PROFILES[name](t)), 0.0)

def sample(x0, sigmas):
    x = x0.copy()
    for i in range(len(sigmas) - 1):                  # one "network call" per step
        tau, tau_next = 1 - sigmas[i], 1 - sigmas[i + 1]
        x = x + velocity(x, tau) * (tau_next - tau)
    return x

x0 = rng.standard_normal((4000, 2))
ref = sample(x0, sigma_grid("linear", 4000))
check = sample(x0, sigma_grid("ease-in-out", 4000))
print(f"reference self-check (two 4000-step grids): {np.sqrt(((ref - check)**2).sum(1).mean()):.4f}")
budgets = (4, 6, 8, 16, 32)
print("RMS distance of each N-step sample to the reference:")
print("profile".ljust(18) + "".join(f"N={n:<6}" for n in budgets))
for name in ["native-style", *PROFILES]:
    errs = [np.sqrt(((sample(x0, sigma_grid(name, n)) - ref) ** 2).sum(1).mean()) for n in budgets]
    print(f"{name:<18}" + "".join(f"{e:<8.3f}" for e in errs))
```

출력(numpy 2.5.3):

```text
reference self-check (two 4000-step grids): 0.0006
RMS distance of each N-step sample to the reference:
profile           N=4     N=6     N=8     N=16    N=32    
native-style      0.932   0.476   0.297   0.209   0.108   
linear            0.664   0.363   0.266   0.203   0.111   
uniform decel.    0.568   0.426   0.348   0.243   0.130   
smooth landing    0.632   0.504   0.416   0.294   0.159   
ease-in-out       0.528   0.439   0.367   0.247   0.130   
minimum jerk      0.662   0.506   0.399   0.291   0.157   
```

self-check 줄이 이 구성의 핵심을 확인해 줍니다. 전혀 다른 4,000스텝 그리드 두 개가 같은 샘플에 도착합니다. 즉 프로파일은 이산화 오차만 바꿉니다. N = 4에서는 native 스타일 그리드가 확실히 가장 나쁘고(마지막 호출이 거의 낭비되므로) ease-in-out이 가장 좋습니다. 그런데 N = 6부터는 이 장난감에서 평범한 linear가 이기고, ease-in-out은 논문이 SD3.5에서 측정한 만큼의 큰 이득을 보여 주지 *않습니다*. 모순은 아닙니다. 2차원 혼합 분포의 속도장은 1024×1024 latent 모델의 속도장과 전혀 다르고, 논문의 CIFAR-10 모델도 SD3.5와 순위가 달랐습니다. 이 장난감은 메커니즘을 보여 줄 뿐, 이득의 크기를 보여 주지는 않습니다.

## 파이프라인에서 쓰기

`diffusers`의 `StableDiffusion3Pipeline.__call__`은 `sigmas`를 받습니다. 이것을 넘기면 스텝 수는 리스트 길이로 정해지고, scheduler는 설정된 shift를 그대로 적용합니다. 아래 코드는 논문의 레시피를 따른 것입니다. 접근 승인이 필요한 SD3.5 Medium 가중치와 GPU가 있어야 해서 직접 실행하지는 않았습니다.

```python
# Not run here: needs access to the gated SD3.5 Medium weights and a CUDA GPU.
import numpy as np
import torch
from diffusers import StableDiffusion3Pipeline

pipe = StableDiffusion3Pipeline.from_pretrained(
    "stabilityai/stable-diffusion-3.5-medium", torch_dtype=torch.float16
).to("cuda")

n = 6
t = np.arange(n) / n
sigmas = (1.0 - (3 * t**2 - 2 * t**3)).tolist()   # ease-in-out, before the shift

image = pipe(
    "A black apple and a green backpack.",
    sigmas=sigmas,
    guidance_scale=7.0,
    generator=torch.Generator("cuda").manual_seed(42),
).images[0]
```

이미 shift한 값을 넘기면 안 됩니다. scheduler는 받은 값에 무조건 shift를 적용합니다. 또 `FlowMatchEulerDiscreteScheduler`를 쓰는 모델이라면 dynamic shifting으로 설정된 모델까지 포함해, scheduler가 사용자 지정 sigma에 자기 shift를 똑같이 적용합니다. 그래서 다른 모델에서 실제로 얻는 그리드는 내 프로파일과 그 모델의 shift를 합성한 것입니다. 논문이 설명하는 합성과 정확히 같지만, 가장 좋은 프로파일은 달라질 수 있습니다.

## 트레이드오프와 한계

- **모델 의존적입니다.** 논문은 SD3.5 Medium의 4~50 NFE 구간에 ease-in-out을 권합니다. 하지만 CIFAR-10에서는 24 NFE부터 감속형 프로파일이 이겼습니다. 저자들은 목표 NFE에서 프롬프트 수백 개로 후보들을 비교해 보라고 조언합니다.
- **지표.** CLIPScore와 100-NFE 기준 이미지와의 PSNR만 썼고, 사람 선호도 평가는 하지 않았습니다. 수렴 분석은 세트당 프롬프트 50개, seed 하나였습니다. 기준 이미지도 완전히 수렴한 것은 아닙니다. 논문에 따르면 100-NFE linear 이미지와 100-NFE ease-in-out 이미지의 일치도는 19.9 dB(DrawBench), 21.7 dB(Parti)에 그칩니다.
- **과포화.** 논문은 16~24 NFE에서 ease-in-out의 색이 더 포화될 수 있다고 적고 있습니다.
- **범위.** Euler 방법과 shift `s = 3`만 다뤘습니다. [Align Your Steps](https://arxiv.org/abs/2404.14507) 같은 최적화된 스케줄이나, 이미 1~4스텝으로 동작하는 distill 모델과는 비교하지 않았습니다.
- **출판 상태.** 8쪽짜리 짧은 프리프린트이고, STUE-2026 학회 논문집(Springer LNNS)에 실릴 예정입니다. 코드 링크는 없지만, 레시피는 한 줄짜리 수식으로 완전히 정해집니다.

## 정리

- flow matching에서 스텝 그리드는 순전히 추론 시점의 선택입니다. 단조 증가하는 movement profile이라면 무엇이든 ODE의 정확한 해는 그대로 두고 이산화 오차만 재분배합니다.
- `diffusers`의 SD3 스타일 기본 스케줄은 마지막 노드를 항상 sigma 0.009 근처에 둡니다. 그래서 스텝 수가 아주 적으면 호출 하나가 거의 낭비됩니다. 이것은 가중치 없이 scheduler만으로 확인할 수 있습니다.
- ease-in-out 같은 대칭형 프로파일은 time shift 뒤에도 *양 끝* 모두에서 스텝을 짧게 유지합니다. 논문은 SD3.5 Medium에서 이 프로파일이 6스텝으로 기본 8스텝의 CLIPScore에 도달했고, linear보다 대략 절반의 스텝으로 수렴했다고 보고합니다.
- float 리스트 하나면 되니 시도해 볼 가치는 충분합니다. 다만 도입하기 전에 내 모델과 내 스텝 예산에서 직접 측정해 보세요. 논문의 두 모델 사이에서도, 위의 장난감에서도 프로파일 순위가 바뀌었습니다.

## References

- Bondar, V., Babenko, V. "Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets." arXiv:2612.24199, December 15, 2026. https://arxiv.org/abs/2612.24199
- Bondar, V. "Velocity Scheduled Flow Matching." arXiv:2607.11442, 2026. https://arxiv.org/abs/2607.11442
- Lipman, Y., et al. "Flow Matching for Generative Modeling." ICLR 2023. https://arxiv.org/abs/2210.02747
- Liu, X., Gong, C., Liu, Q. "Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow." ICLR 2023. https://arxiv.org/abs/2209.03003
- Esser, P., et al. "Scaling Rectified Flow Transformers for High-Resolution Image Synthesis." ICML 2024. https://arxiv.org/abs/2403.03206
- Sabour, A., Fidler, S., Kreis, K. "Align Your Steps: Optimizing Sampling Schedules in Diffusion Models." ICML 2024. https://arxiv.org/abs/2404.14507
- diffusers on PyPI (0.43.0): https://pypi.org/project/diffusers/
- diffusers `FlowMatchEulerDiscreteScheduler` source: https://github.com/huggingface/diffusers/blob/main/src/diffusers/schedulers/scheduling_flow_match_euler_discrete.py
