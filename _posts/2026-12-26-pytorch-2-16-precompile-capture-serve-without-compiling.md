---
title: "PyTorch 2.16 precompile on CPU: capture once, serve without compiling, and the g++ calls that remain"
tags: [ml, pytorch, torch-compile, inference]
---

`torch.compile` has a cold-start problem in serving. The first call traces the Python with Dynamo, lowers each graph through AOTAutograd and Inductor, and builds kernels. Every new replica pays that cost, and if traffic reaches a shape or branch that was never seen before, the replica compiles again in the middle of serving. PyTorch 2.16, released on December 17, 2026, moves `torch.compiler.precompile` further toward a different model: run the compile once in a "capture" process, write it to two files, and have serving processes load those files and refuse to compile anything.

The release blog lists three changes. `DynamoTracer` is now the default capture front-end. Captured kernels are frozen into the cache file. And a new `precompile.no_compilation()` context manager turns any leftover compilation into an error. I tried all three on CPU with a small model that has a graph break, a shape-dependent branch and a keyword argument. The capture and the refusals worked as documented. One thing was less obvious: on CPU, a serving process with an empty Inductor cache directory still ran g++ 11 times, and none of those runs built model kernels.

## Background: what precompile is (and is not)

The API is marked as a prototype. The module docstring says "signatures, error types and the artifact format may change between releases without a deprecation cycle". It is also not the same thing as `torch._dynamo.config.caching_precompile`, a guard-serialization mode of `torch.compile`; the source warns about the shared name.

A capture produces a pair of files:

- **`artifact_path`**: a Python source file. It holds the calling convention, readable metadata (`FRAMES`, `DROPPED_GUARDS`, `TORCH_VERSION`), and opaque base64 sections with the guard trees, the transformed bytecode and the compiled subgraphs.
- **`cache_path`**: an integrity-tagged envelope with a sha256 of the Python file. It holds the AOTAutograd entries plus the frozen Triton and C++ kernel binaries. `load()` refuses a cache that came from a different capture.

The weights are not in either file. You pass the model again at serve time, and its parameter and buffer structure must match the captured model. Both files are executable input: `load()` prints a warning that it "is about to EXEC python_code, which is untrusted executable input", so load only artifacts you produced.

In 2.15, the blog says, precompile "took only a single make_fx trace of one positional call". That front-end still exists as `MakeFxTracer`, and it still takes exactly one call and specializes control flow to it. The 2.16 default, `DynamoTracer`, records whatever Dynamo compiles while your own calls run: the entry frame, the continuation after each graph break, and every recompiled variant, each with its own guard tree. The artifact then picks among those variants by their guards at call time.

## How it works: capture, load, refuse

Capture is driven by the caller. `capture()` returns a context manager. Every call you make inside the block runs for real and is added to the capture, and the two files are written when the block exits. With `DynamoTracer`, `fn` must be a module-level function of an importable module. I checked what happens otherwise: a function defined in the script's `__main__` captured without error, but `load()` in another process refused it ("captured from a function defined in the capturing script's `__main__` module, which no other process can import").

At load time, the cache primes Inductor's kernel caches, and the Python file is executed to rebuild the dispatcher. There is no compiler behind a standalone artifact, so a call that no captured variant covers raises `PrecompileError` instead of compiling. The one exception is a frame Dynamo gave up on during capture (`eager_fallbacks`), which runs eagerly at serve time just as it did during capture.

`no_compilation()` adds a process-wide policy on top. From `torch/compiler/_no_compile.py`: it keeps a depth counter under a lock and exports `TORCH_PRECOMPILE_NO_COMPILATION=1` so child processes inherit it. Dynamo graph compilation, Triton compilation and autotuning then raise. When `load()` runs inside it, the load is strict: if the cache cannot prime the kernel caches, `load()` fails instead of falling back to JIT compilation. The `load()` docstring notes one exception: "`no_compilation` does not gate C++ builds".

## Running it on CPU

Setup:

| Component | Version |
|---|---|
| Python | 3.13.18 |
| torch | 2.16.0+cpu (CPU wheel; PyPI files uploaded 2026-12-17) |
| C++ compiler | g++ 13.3.0 (Ubuntu 24.04) |
| Machine | 2 shared vCPUs, x86-64 with AVX-512 and AMX flags; no GPU |

I installed torch into a fresh venv with `pip install torch==2.16.0 --index-url https://download.pytorch.org/whl/cpu`. All timings below are single-VM measurements on a shared, noisy machine. Read them as orders of magnitude, not benchmarks.

The model module has a two-layer MLP and a `step` function with the three things the old single-trace capture could not handle: a graph break, a branch on the batch size, and a keyword argument.

```python
import torch
from torch import nn


class TinyMLP(nn.Module):
    def __init__(self, d=64):
        super().__init__()
        self.up = nn.Linear(d, 4 * d)
        self.down = nn.Linear(4 * d, d)

    def forward(self, x):
        return x + self.down(torch.nn.functional.gelu(self.up(x)))


def step(model, x, scale=1.0):
    y = model(x)
    torch._dynamo.graph_break()  # stands in for logging, a .item(), etc.
    if x.shape[0] > 8:           # shape-dependent branch
        y = y.softmax(-1)
    return y * scale


def make_model(seed=0):
    torch.manual_seed(seed)
    return TinyMLP().eval()
```

The capture makes three calls:

```python
import time
import torch
import torch.compiler.precompile as pc
from tinymodel import make_model, step

torch.set_num_threads(2)
model = make_model()

t0 = time.perf_counter()
with torch.no_grad(), pc.capture(
    step, artifact_path="art/step.py", cache_path="art/step.cache"
) as cap:
    cap(model, torch.randn(4, 64))
    cap(model, torch.randn(16, 64))
    cap(model, torch.randn(4, 64), scale=0.5)  # keyword argument
    summary = cap.summary()
print(f"capture: {time.perf_counter() - t0:.1f} s")
print(summary)
```

The serving script loads the pair inside `no_compilation()` with a model that has different weights. It checks each result against eager `step`, then tries an input with a new rank and an unrelated `torch.compile` call:

```python
import time
import torch
import torch.compiler.precompile as pc
from tinymodel import make_model, step

torch.set_num_threads(2)
model = make_model(seed=1)  # same architecture, different weights

with torch.no_grad(), pc.no_compilation():
    t0 = time.perf_counter()
    f = pc.load("art/step.py", "art/step.cache")
    print(f"load: {time.perf_counter() - t0:.2f} s")

    cases = [((4, 64), {}), ((16, 64), {}), ((4, 64), {"scale": 0.5}),
             ((2, 64), {}), ((32, 64), {}), ((4, 64), {"scale": 3.0}),
             ((2, 4, 64), {})]
    for shape, kw in cases:
        x = torch.randn(*shape)
        try:
            y = f(model, x, **kw)
            err = (y - step(model, x, **kw)).abs().max().item()
            print(f"{str(shape):9} {kw}: served, max|diff| vs eager = {err:.1e}")
        except torch.compiler.PrecompileError as e:
            print(f"{str(shape):9} {kw}: PrecompileError: {str(e).splitlines()[0][:90]}")

    try:
        torch.compile(lambda t: t.sin() + 1)(torch.randn(8))
    except Exception as e:
        print(f"torch.compile under no_compilation: {type(e).__name__}: "
              f"{str(e).splitlines()[0][:70]}")
```

A driver script runs the capture with its own Inductor cache directory and then serves twice: once with an empty cache directory, which simulates a fresh replica, and once more with the same directory. A `g++` wrapper on `PATH` logs every compiler call the serving process makes.

```sh
#!/bin/sh
# Run from the directory that holds tinymodel.py, capture.py, serve.py, err.py.
# PY points at the venv's python. A g++ wrapper on PATH logs every C++
# compiler call the serving process makes.
PY=${PY:-python}
mkdir -p art shim
printf '#!/bin/sh\necho "$*" >> "$GXX_LOG"\nexec /usr/bin/g++ "$@"\n' > shim/g++
chmod +x shim/g++
rm -rf art/* cache_capture cache_serve

echo "--- capture (producer)"
TORCHINDUCTOR_CACHE_DIR=$PWD/cache_capture $PY capture.py
grep -A3 '^FRAMES' art/step.py
wc -c art/step.py art/step.cache

for run in "empty cache dir" "same cache dir again"; do
  echo "--- serve ($run)"
  : > gxx.log
  PATH=$PWD/shim:$PATH GXX_LOG=$PWD/gxx.log \
    TORCHINDUCTOR_CACHE_DIR=$PWD/cache_serve $PY serve.py 2>/dev/null
  echo "g++ calls: $(grep -c . gxx.log)" \
       "| ISA probe sources: $(grep -l '_chk_kernel' cache_serve/*/*.cpp | wc -l)" \
       "| model kernels on disk: $(ls cache_serve/*/*.main.so | wc -l)"
done

echo "--- uncovered call"
$PY err.py 2>/dev/null
```

`err.py` loads the artifact outside `no_compilation()` and prints the full error for the rank-3 input:

```python
import torch
import torch.compiler.precompile as pc
from tinymodel import make_model

with torch.no_grad():
    f = pc.load("art/step.py", "art/step.cache")
    try:
        f(make_model(), torch.randn(2, 4, 64))
    except torch.compiler.PrecompileError as e:
        print(e)
```

Output:

```text
--- capture (producer)
capture: 15.6 s
2 frames (1 from graph breaks), 5 guarded codes, 5 backend graphs
FRAMES = [
    ('step', 2),
    ('torch_dynamo_resume_in_step_at_17', 3),
]
210334 art/step.py
407725 art/step.cache
618059 total
--- serve (empty cache dir)
load: 12.18 s
(4, 64)   {}: served, max|diff| vs eager = 2.4e-07
(16, 64)  {}: served, max|diff| vs eager = 6.0e-08
(4, 64)   {'scale': 0.5}: served, max|diff| vs eager = 1.2e-07
(2, 64)   {}: served, max|diff| vs eager = 2.4e-07
(32, 64)  {}: served, max|diff| vs eager = 3.0e-08
(4, 64)   {'scale': 3.0}: served, max|diff| vs eager = 9.5e-07
(2, 4, 64) {}: PrecompileError: precompile: no captured variant of 'step' matches this call (2 captured). Either a guard o
torch.compile under no_compilation: PrecompileError: precompile.no_compilation() forbids Dynamo graph compilation; the supp
g++ calls: 14 | ISA probe sources: 11 | model kernels on disk: 6
--- serve (same cache dir again)
load: 2.46 s
(4, 64)   {}: served, max|diff| vs eager = 2.4e-07
(16, 64)  {}: served, max|diff| vs eager = 6.0e-08
(4, 64)   {'scale': 0.5}: served, max|diff| vs eager = 1.2e-07
(2, 64)   {}: served, max|diff| vs eager = 2.4e-07
(32, 64)  {}: served, max|diff| vs eager = 3.0e-08
(4, 64)   {'scale': 3.0}: served, max|diff| vs eager = 9.5e-07
(2, 4, 64) {}: PrecompileError: precompile: no captured variant of 'step' matches this call (2 captured). Either a guard o
torch.compile under no_compilation: PrecompileError: precompile.no_compilation() forbids Dynamo graph compilation; the supp
g++ calls: 3 | ISA probe sources: 11 | model kernels on disk: 6
--- uncovered call
precompile: no captured variant of 'step' matches this call (2 captured). Either a guard on the call's arguments or on a module global the graph baked in no longer holds (restore that environment), or this call shape was never captured: the artifact serves only what capture exercised, so add an example covering it and recapture.
```

## Reading the results

**The graph break and the variants were captured.** `FRAMES` lists two code objects: `step` with 2 variants, and the continuation after the graph break with 3. With `TORCH_LOGS=recompiles` set during capture (a separate run), the reasons appeared: the batch-16 call failed the `x` size guard (expected 4, actual 16), and the keyword call failed a `scale == 1.0` guard in the continuation. The captured variants also covered calls I never made. Batch sizes 2 and 32 and `scale=3.0`, none of them seen during capture, were served without compiling, and they matched eager to within 1e-6. That fits Dynamo's automatic dynamic shapes, which make a size dynamic after it changes once, but I did not decode the opaque guard trees, so I can't say which variant served which call. The refusal is real, though: a rank-3 input fails every guard and raises, and it does so even outside `no_compilation()`, as `err.py` shows.

**`no_compilation()` is process-wide.** The unrelated `torch.compile` lambda raised `PrecompileError` ("forbids Dynamo graph compilation"). That is the point of the feature, but it also means you cannot keep a lazily compiled helper in a serving process that runs under this policy.

**No model kernel was compiled at serve time, but g++ still ran.** The cache held six frozen C++ kernel binaries, and all six `*.main.so` files appeared in the serving cache directory without a single `main.cpp` reaching g++. The 11 compiles that did happen on the cold run were Inductor's CPU capability probes. These are tiny sources named `__avx_chk_kernel`, `__avx512_bf16_chk_kernel`, `__avx512_vnni_chk_kernel` and `__amx_chk_kernel`, and each one is built and then `dlopen`ed in a child Python process (`torch/_inductor/cpu_vec_isa.py`). The other 3 calls were version queries. The probe results are cached in the Inductor cache directory, which is why the second run made only the 3 version queries and loaded in 2.5 s instead of 12.

Two more things follow from this. Both were measured in earlier serve runs with an artifact captured from the same code:

- **A C++ compiler must exist on the serving host.** With `g++` on `PATH` replaced by a script that exits with status 1, `load()` failed with `InvalidCxxCompiler: No working C++ compiler found in torch._inductor.config.cpp.cxx: (None, 'g++')`, even when the cache directory was already warm. The traceback goes through `_get_isa_dry_compile_fingerprint`, which looks up the compiler to fingerprint the probe results. So a CPU artifact does not remove the toolchain from your serving image.
- **`TORCHINDUCTOR_VEC_ISA_OK=1` skips part of the probing.** In one run each on an empty cache directory, setting it cut the probe builds from 11 to 7, and the load took 3.7 s instead of 10.1 s. The AVX-512 bf16/VNNI and AMX checks still built. I would not set this in production without checking the effect on kernel selection: it tells Inductor to trust the CPU flags instead of a test build.

**Cold and warm start, compared with plain `torch.compile`.** `bench.py` times the first three calls (the same calls as in the capture) in a fresh process. It uses either `torch.compile(step)` or `pc.load(...)`, each with its own cache directory. The directory is deleted before the "cold" run and kept for the "warm" run.

```python
import sys
import time
import torch
import torch.compiler.precompile as pc
from tinymodel import make_model, step

torch.set_num_threads(2)
model = make_model(seed=1)
calls = [((4, 64), {}), ((16, 64), {}), ((4, 64), {"scale": 0.5})]

t0 = time.perf_counter()
with torch.no_grad():
    if sys.argv[1] == "compile":
        f = torch.compile(step)
    else:
        f = pc.load("art/step.py", "art/step.cache")
    for shape, kw in calls:
        f(model, torch.randn(*shape), **kw)
print(f"{sys.argv[1]}: first 3 calls done after {time.perf_counter() - t0:.1f} s")
```

```sh
#!/bin/sh
# usage: sh bench.sh  (run from exp/)
for i in 1 2 3; do
  for m in compile precompile; do
    rm -rf cache_$m
    TORCHINDUCTOR_CACHE_DIR=$PWD/cache_$m ../venv/bin/python bench.py $m 2>/dev/null | sed "s/^/round $i cold  /"
    TORCHINDUCTOR_CACHE_DIR=$PWD/cache_$m ../venv/bin/python bench.py $m 2>/dev/null | sed "s/^/round $i warm  /"
  done
done
```

```text
round 1 cold  compile: first 3 calls done after 17.8 s
round 1 warm  compile: first 3 calls done after 2.4 s
round 1 cold  precompile: first 3 calls done after 10.6 s
round 1 warm  precompile: first 3 calls done after 1.8 s
round 2 cold  compile: first 3 calls done after 14.0 s
round 2 warm  compile: first 3 calls done after 3.2 s
round 2 cold  precompile: first 3 calls done after 12.5 s
round 2 warm  precompile: first 3 calls done after 2.5 s
round 3 cold  compile: first 3 calls done after 21.2 s
round 3 warm  compile: first 3 calls done after 3.5 s
round 3 cold  precompile: first 3 calls done after 15.4 s
round 3 warm  precompile: first 3 calls done after 2.5 s
```

On a cold host, precompile was faster in every round (10.6–15.4 s against 14.0–21.2 s), but most of its time went to the probes, not to anything specific to the model. With a persistent cache directory, both paths took 2–3.5 s. Here the plain `torch.compile` path was helped by Inductor's own on-disk caches, which do much of what precompile does if the directory survives. My reading: for a toy model on CPU, precompile's speed win is modest. What it really adds is a guarantee. The serving process runs only what was captured, and anything else fails loudly. With large models, many graph breaks, or GPU autotuning, the compile share of a cold start is much larger. I have not measured that here.

## Trade-offs and when to use it

- **Coverage is your job.** Only what runs inside the `with` block ships. A shape class, dtype or grad mode that the capture never exercised raises at serve time. Make the capture loop a representative sample of production traffic, and read `summary()` and the `DROPPED_GUARDS` / `RISKY_DROPPED_GUARDS` lists in the artifact. The `require_complete` and `require_no_risky_drops` gates on `DynamoTracer` are on by default.
- **Version lock.** A Dynamo artifact embeds serialized bytecode and pickled guard state, so it is tied to the producer's Python version and torch build (the artifact records `_DYNAMO_PYTHON_VERSION = (3, 13)` and `TORCH_VERSION = '2.16.0+cpu'`). Rebuild artifacts whenever you upgrade either one.
- **Toolchain and paths.** On CPU, you still need g++ on the serving host, and the first load on a fresh cache directory pays for the ISA probes. In my opinion, the practical fix is to bake a warmed `TORCHINDUCTOR_CACHE_DIR` into the image, or to run one load during image build. I have not tested whether a probe cache copied from another machine is accepted.
- **Not supported yet.** CUDA graphs are refused at capture for both tracers (`mode="reduce-overhead"` included). An installed artifact (one whose graph break sits inside a child module's `forward`) cannot be unloaded: "serve an installed artifact from a process you can throw away".
- **Security.** Both files are executed. Treat them like code: produce them in your own build pipeline and don't accept them from users.

The same release also adds an opt-in C++ FakeTensor (`torch._dynamo.config.use_cpp_fake_tensor`, or `CPP_FAKETENSOR=1`), which the blog says reduces `torch.compile` time "by up to 30%". On this toy model, two quick runs with and without it showed no difference outside the noise (10.4–10.7 s vs 10.5–11.1 s), probably because C++ kernel builds dominate here. I would test it on a real model before drawing conclusions.

## Takeaways

- `torch.compiler.precompile.capture()` in 2.16 records every graph-break continuation and every recompiled variant that your calls exercise, keyword arguments included. The artifact serves them by guard and raises on anything else.
- `no_compilation()` is a process-wide switch that turns Dynamo, Triton and autotuning compiles into `PrecompileError`, and it makes `load()` strict. It does not gate C++ builds.
- On CPU, all six captured C++ kernels were restored from the cache without compiling. The serving host still ran g++ 11 times for ISA probes on an empty cache directory, and `load()` failed outright without a working compiler.
- The API is a prototype, locked to the producing Python and torch build. Recapture on every upgrade, and treat the artifact files as executable code.

## References

- https://pytorch.org/blog/pytorch-2-16-release-blog/ — PyTorch 2.16 release blog (December 17, 2026): precompile and C++ FakeTensor sections
- https://pypi.org/project/torch/2.16.0/ — release files and upload dates
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_precompile.py — `capture`, `load`, `DynamoTracer`, `MakeFxTracer` and the "precompile programming model" note (identical to the file in the 2.16.0 CPU wheel)
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/compiler/_no_compile.py — `no_compilation()` implementation
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_inductor/codecache.py — frozen C++ kernel restore and `_relocatable_command_line`
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_inductor/cpu_vec_isa.py — CPU ISA probe builds and `TORCHINDUCTOR_VEC_ISA_OK`
