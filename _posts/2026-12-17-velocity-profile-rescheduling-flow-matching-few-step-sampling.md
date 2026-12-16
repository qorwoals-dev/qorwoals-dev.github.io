---
title: "Velocity-profile rescheduling: fewer sampling steps for flow-matching image models, with no retraining"
tags: [ml, flow-matching, diffusers, inference]
---

A flow-matching image generator like Stable Diffusion 3.5 makes an image by integrating an ODE from noise to data. Every integration step is one forward pass of a large transformer (two with classifier-free guidance). So the number of steps, the NFE (number of function evaluations), is the main cost of generating an image. Cutting it from 8 to 6 saves a quarter of the GPU time.

Most work on few-step generation trains something new: a distilled student, a learned solver, or an optimized timestep schedule. A preprint posted on December 15, 2026, [Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets](https://arxiv.org/abs/2612.24199) (Bondar and Babenko), looks at something much cheaper. It keeps the model and the Euler sampler as they are and only changes *where* the steps go. In `diffusers` this is a single list passed as `sigmas=`. The paper reports that on Stable Diffusion 3.5 Medium, one particular grid, "ease-in-out", reached with 6 steps the CLIPScore the default schedule needs 8 steps for.

This post explains the idea, reproduces the paper's step grids with the real `diffusers` scheduler, and uses a toy model to show why the "best" grid depends on the model.

## Background: what a step schedule is in flow matching

[Flow matching](https://arxiv.org/abs/2210.02747) and [rectified flow](https://arxiv.org/abs/2209.03003) train a network on a straight path between a noise sample `x0 ~ N(0, I)` and a data point `x1`:

```text
x_tau = x0 + tau * (x1 - x0),   tau in [0, 1]
```

The network `v_theta(x, tau)` learns the velocity along this path. Sampling starts from noise at `tau = 0` and integrates `dx/dtau = v_theta(x, tau)` to `tau = 1`. With the Euler method and a grid `tau_0 = 0 < tau_1 < ... < tau_N = 1`, each step is:

```text
x_{i+1} = x_i + v_theta(x_i, tau_i) * (tau_{i+1} - tau_i)
```

The grid is a free choice. The exact ODE solution doesn't depend on it, but the discretization error does, and at 4 to 8 steps that error is large. [Stable Diffusion 3](https://arxiv.org/abs/2403.03206) writes the same path in terms of the noise level `sigma = 1 - tau` (sigma = 1 is pure noise, 0 is the image). It also applies a resolution-dependent **time shift**:

```text
S_s(sigma) = s * sigma / (1 + (s - 1) * sigma)
```

The paper uses `s = 3` for SD3.5 Medium. The shift keeps both ends fixed but packs nodes toward the noise end.

## The idea: describe the grid by a velocity profile

The paper builds on the author's earlier [Velocity Scheduled Flow Matching](https://arxiv.org/abs/2607.11442) (VSFM). Take a velocity profile `v(t) >= 0` on `t in [0, 1]` that integrates to 1. Its integral `alpha(t)`, the *movement profile*, rises from 0 to 1. Now let the sample move along the same straight segment, but at speed `v(t)`:

```text
v~(x, t) = v(t) * v_theta(x, alpha(t))
```

Substituting `tau = alpha(t)` turns this back into the ODE the network was trained on. So the profile **does not change the exact solution, only how it is discretized**. Euler on a uniform grid in `t` is then just ordinary Euler on the non-uniform grid `tau_i = alpha(i/N)`, with the same N network calls. No retraining, no new solver.

The paper takes six polynomial profiles from motion planning:

| Profile | `alpha(t)` | Shape |
|---|---|---|
| linear | `t` | constant speed |
| uniform deceleration | `2t - t^2` | braking: fast start, slows to zero at the data end |
| coasting | `(3t - t^3)/2` | braking |
| smooth landing | `1 - (1 - t)^3` | braking |
| ease-in-out | `3t^2 - 2t^3` | symmetric: zero speed at both ends |
| minimum jerk | `10t^3 - 15t^4 + 6t^5` | symmetric |

For SD3.5 the profile is composed with the model's native shift. You pass the noise levels `1 - alpha(i/N)`, and `diffusers` applies `S_3` to them, so the sampler visits `sigma_i = S_3(1 - alpha(i/N))`. The paper shows the composition is again a valid movement profile (its Eq. 4). The shift divides the velocity by `s` at the noise end and multiplies it by `s` at the data end. With the linear profile, that means shorter steps near the noise always come with longer steps near the data. A symmetric profile has zero speed at both ends, so it keeps both ends finely resolved even after the shift.

## Reproducing the grids with the real scheduler

The grids themselves can be checked without the (gated) SD3.5 weights. The pipeline uses `FlowMatchEulerDiscreteScheduler`; the script below builds it with `shift=3.0` and prints the noise levels that each schedule visits. Tested with Python 3.13, numpy 2.5.5, torch 2.16.0+cpu and diffusers 0.43.0 (the latest on PyPI today). The output was identical with diffusers 0.35.2, the version the paper used.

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

Output:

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

These match the paper's Table 1 and the last-step percentages in its Section 2.2. Two things stand out.

**The native schedule wastes a step.** By default the scheduler spaces N nodes uniformly from 1 down to the *shifted* minimum training sigma (`S_3(0.001)`, about 0.003), then shifts them again. So the last node always lands at about 0.009, whatever N is, including the pipeline default of 28. At N = 4, one of the four network calls covers 0.9% of the noise range and hardly changes the image. The paper compares this to the flaw Lin et al. found at the noise end of diffusion schedules; here it is at the data end. The waste shrinks as 1/N, which is why it matters most at small budgets.

**Linear plus shift leaves a long final step.** At 16 steps, the linear profile's last step still covers 16.7% of the noise range, against 3.3% for ease-in-out.

## What the paper measured

Setup: SD3.5 Medium in half precision at 1024×1024, guidance 7.0, Euler sampling. All 1,632 PartiPrompts and all 200 DrawBench prompts, one image per prompt, seed 42 for every schedule (so the comparison is paired). Prompt alignment was measured with CLIPScore. Convergence was measured as PSNR to a 100-NFE image on the first 50 prompts of each set. A second model was an I-CFM UNet the authors trained on CIFAR-10 with the TorchCFM recipe, scored by FID on 50,000 samples.

Results on SD3.5 Medium, quoted from the paper:

- **4 NFE.** Ease-in-out scored 25.69 (Parti) and 24.54 (DrawBench), against 24.17 and 23.60 for linear and 21.74 and 21.67 for native. A paired bootstrap gave a gain over native of 4.01 (95% CI 3.77–4.23) on Parti and 2.44 (2.08–2.79) on DrawBench.
- **6 vs 8 NFE.** Ease-in-out with 6 steps reached 27.58 and 26.09; native with 8 steps reached 27.44 and 25.98. The paper calls this the same prompt alignment for 25% fewer evaluations.
- **16 NFE and up.** CLIPScore saturated: native, linear, ease-in-out and minimum jerk differed by no more than 0.17. The images kept changing, though. At 24 NFE ease-in-out was at 16.1 dB (DrawBench) and 18.3 dB (Parti) PSNR to the reference, against 12.6 and 12.4 dB for linear. That is about the level linear reaches with 50 steps.
- **Braking profiles** were the worst schedules at every budget from 4 to 24 NFE on both prompt sets.

The CIFAR-10 model tells a different story. At 4 NFE ease-in-out was again best (FID 48.41 vs 53.77 for linear), but at 24 NFE coasting was best (6.27 vs 6.32 for ease-in-out). At 32–100 NFE the braking profiles stayed ahead, as the earlier VSFM paper had reported. The authors' explanation for SD3.5: a braking profile's first step from pure noise is long, and "an error made in a long first step cannot be repaired by short steps near the data."

## A toy experiment: why the ranking depends on the model

To see the effect without a GPU, here is a **toy** that is not the paper's experiment. The data is a three-component 2D Gaussian mixture. For that, the flow-matching velocity `E[x1 - x0 | x_tau]` has a closed form, so it can stand in for a perfectly trained network. Every schedule integrates the same field from the same 4,000 noise samples, with the shift `s = 3`. The script reports the RMS distance of each N-step result to a 4,000-step reference. Pure numpy; it runs in about 3 seconds.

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

Output (numpy 2.5.3):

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

The self-check confirms the point of the construction: two very different 4,000-step grids land on the same samples, so profiles only change the discretization error. At N = 4, the native-style grid is clearly the worst (its last call is nearly wasted) and ease-in-out is the best. From N = 6 on, though, plain linear wins in this toy, and ease-in-out does *not* show the large advantage the paper measured on SD3.5. That isn't a contradiction. A two-dimensional mixture has a very different velocity field from a 1024×1024 latent model; the paper's own CIFAR-10 model also ranked the profiles differently from SD3.5. The toy shows the mechanism, not the size of the gain.

## Using it in a pipeline

In `diffusers`, `StableDiffusion3Pipeline.__call__` accepts `sigmas`. When you pass it, the number of steps is taken from its length, and the scheduler still applies its configured shift. The snippet below follows the paper's recipe. I did not run it: it needs the gated SD3.5 Medium weights and a GPU.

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

Don't pass already-shifted values: the scheduler shifts whatever you give it. Also, the scheduler applies its own shift to custom sigmas in the same way for any model that uses `FlowMatchEulerDiscreteScheduler`, including models configured for dynamic shifting. So on another model, the grid you get is your profile composed with that model's shift. That is exactly the composition the paper describes, but the best profile may differ.

## Trade-offs and limitations

- **Model-dependent.** Ease-in-out was the paper's recommendation for SD3.5 Medium at 4–50 NFE. On CIFAR-10, braking profiles won from 24 NFE on. The authors' advice is to compare the candidates at your target NFE on a few hundred prompts.
- **Metrics.** CLIPScore and PSNR to a 100-NFE reference only; no human preference study. The convergence analysis used 50 prompts per set and one seed. The reference images are not fully converged themselves: the paper notes the 100-NFE linear and ease-in-out images agree at only 19.9 dB (DrawBench) and 21.7 dB (Parti).
- **Oversaturation.** The paper notes ease-in-out colors may be more saturated at 16–24 NFE.
- **Scope.** Only the Euler method and shift `s = 3` were studied. There is no comparison with optimized schedules such as [Align Your Steps](https://arxiv.org/abs/2404.14507), or with distilled few-step models, which already work at 1–4 steps.
- **Publication status.** It's a short preprint (8 pages), to appear in the proceedings of STUE-2026 (Springer LNNS). No code is linked, although the recipe is fully specified by a one-line formula.

## Takeaways

- In flow matching, the step grid is a pure inference-time choice: any monotone movement profile leaves the exact ODE solution unchanged and only redistributes discretization error.
- The default SD3-style schedule in `diffusers` always puts its last node near sigma 0.009, so at very small budgets one call is nearly wasted. You can see this with the scheduler alone, no weights needed.
- A symmetric profile like ease-in-out keeps steps short at *both* ends even after the time shift. On SD3.5 Medium the paper found it matched the default 8-step CLIPScore in 6 steps and converged with about half the steps of linear.
- Since it costs one list of floats, it's worth trying, but measure on your own model and budget before adopting it. The ranking of profiles changed between the paper's two models and in the toy above.

## References

- Bondar, V., Babenko, V. "Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets." arXiv:2612.24199, December 15, 2026. https://arxiv.org/abs/2612.24199
- Bondar, V. "Velocity Scheduled Flow Matching." arXiv:2607.11442, 2026. https://arxiv.org/abs/2607.11442
- Lipman, Y., et al. "Flow Matching for Generative Modeling." ICLR 2023. https://arxiv.org/abs/2210.02747
- Liu, X., Gong, C., Liu, Q. "Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow." ICLR 2023. https://arxiv.org/abs/2209.03003
- Esser, P., et al. "Scaling Rectified Flow Transformers for High-Resolution Image Synthesis." ICML 2024. https://arxiv.org/abs/2403.03206
- Sabour, A., Fidler, S., Kreis, K. "Align Your Steps: Optimizing Sampling Schedules in Diffusion Models." ICML 2024. https://arxiv.org/abs/2404.14507
- diffusers on PyPI (0.43.0): https://pypi.org/project/diffusers/
- diffusers `FlowMatchEulerDiscreteScheduler` source: https://github.com/huggingface/diffusers/blob/main/src/diffusers/schedulers/scheduling_flow_match_euler_discrete.py
