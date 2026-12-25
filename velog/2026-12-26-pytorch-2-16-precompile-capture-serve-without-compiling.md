---
title: "CPU에서 써 본 PyTorch 2.16 precompile: 한 번 캡처해서 컴파일 없이 서빙하기, 그래도 남는 g++ 호출"
tags: [ml, pytorch, torch-compile, inference]
english_post: /blog/pytorch-2-16-precompile-capture-serve-without-compiling/
---

`torch.compile`은 서빙에서 콜드 스타트 문제가 있습니다. 첫 호출 때 Dynamo가 파이썬 코드를 추적하고, 그래프마다 AOTAutograd와 Inductor로 내리고, 커널을 빌드합니다. 새 레플리카가 뜰 때마다 이 비용을 다시 내고, 트래픽이 처음 보는 shape나 분기로 들어오면 서빙 도중에 또 컴파일합니다. 2026년 12월 17일에 나온 PyTorch 2.16은 `torch.compiler.precompile`을 다른 방식 쪽으로 한 걸음 더 옮겼습니다. 컴파일은 "캡처" 프로세스에서 한 번만 하고 결과를 파일 두 개로 저장합니다. 서빙 프로세스는 그 파일을 읽어 쓰기만 하고, 그 밖의 컴파일은 아예 거부합니다.

릴리스 블로그가 꼽는 변경은 세 가지입니다. 캡처 프런트엔드의 기본값이 `DynamoTracer`로 바뀌었고, 캡처한 커널이 캐시 파일 안에 고정(freeze)되며, 새 컨텍스트 매니저 `precompile.no_compilation()`이 남은 컴파일 시도를 모두 에러로 바꿉니다. 그래프 브레이크, shape에 따른 분기, 키워드 인자가 들어간 작은 모델로 CPU에서 셋 다 써 봤습니다. 캡처와 거부 동작은 문서대로였습니다. 다만 덜 뻔한 점이 하나 있었습니다. CPU에서는 Inductor 캐시 디렉터리가 비어 있는 서빙 프로세스가 g++를 11번이나 실행했고, 그중 모델 커널을 빌드한 실행은 하나도 없었습니다.

## 배경: precompile이 무엇이고 무엇이 아닌가

이 API는 프로토타입으로 표시되어 있습니다. 모듈 docstring에는 "signatures, error types and the artifact format may change between releases without a deprecation cycle"라고 적혀 있습니다. `torch.compile`의 가드 직렬화 모드인 `torch._dynamo.config.caching_precompile`과도 다른 기능입니다. 이름이 겹친다는 경고가 소스에도 있습니다.

캡처하면 파일 한 쌍이 나옵니다.

- **`artifact_path`**: 파이썬 소스 파일입니다. 호출 규약, 사람이 읽을 수 있는 메타데이터(`FRAMES`, `DROPPED_GUARDS`, `TORCH_VERSION`), 그리고 가드 트리·변환된 바이트코드·컴파일된 서브그래프를 담은 불투명한 base64 섹션이 들어 있습니다.
- **`cache_path`**: 파이썬 파일의 sha256을 담은 무결성 태그 봉투입니다. AOTAutograd 엔트리와 고정된 Triton·C++ 커널 바이너리가 여기 들어 있습니다. 다른 캡처에서 나온 캐시는 `load()`가 거부합니다.

가중치는 두 파일 어디에도 없습니다. 서빙할 때 모델을 다시 넘겨야 하고, 그 모델의 파라미터·버퍼 구조는 캡처 때 모델과 같아야 합니다. 두 파일 모두 실행되는 입력이기도 합니다. `load()`는 "is about to EXEC python_code, which is untrusted executable input"이라는 경고를 찍으니, 직접 만든 아티팩트만 로드해야 합니다.

블로그에 따르면 2.15의 precompile은 "took only a single make_fx trace of one positional call"이었습니다. 이 프런트엔드는 `MakeFxTracer`라는 이름으로 남아 있고, 여전히 호출을 정확히 한 번만 받아 그 호출의 제어 흐름에 맞춰 특수화합니다. 2.16의 기본값인 `DynamoTracer`는 사용자가 직접 하는 호출이 실행되는 동안 Dynamo가 컴파일하는 것을 모두 기록합니다. 진입 프레임, 그래프 브레이크마다 생기는 이어지는 프레임(continuation), 재컴파일로 생긴 변형(variant)까지 각자의 가드 트리와 함께 담깁니다. 호출 시점에는 아티팩트가 가드를 보고 그중 하나를 골라 실행합니다.

## 동작 방식: 캡처, 로드, 거부

캡처는 호출하는 쪽이 주도합니다. `capture()`는 컨텍스트 매니저를 돌려줍니다. 블록 안에서 하는 호출은 모두 실제로 실행되면서 캡처에 더해지고, 블록을 빠져나갈 때 두 파일이 기록됩니다. `DynamoTracer`를 쓸 때 `fn`은 import할 수 있는 모듈의 최상위 함수여야 합니다. 그렇지 않으면 어떻게 되는지 확인해 봤습니다. 스크립트의 `__main__`에 정의한 함수는 에러 없이 캡처됐지만, 다른 프로세스에서 `load()`하자 거부됐습니다("captured from a function defined in the capturing script's `__main__` module, which no other process can import").

로드할 때는 캐시가 Inductor의 커널 캐시를 미리 채우고, 파이썬 파일이 실행되면서 디스패처가 다시 만들어집니다. standalone 아티팩트 뒤에는 컴파일러가 없으므로, 어떤 캡처 변형에도 맞지 않는 호출은 컴파일하는 대신 `PrecompileError`를 던집니다. 예외는 캡처 중에 Dynamo가 포기한 프레임(`eager_fallbacks`) 하나뿐입니다. 이런 프레임은 캡처 때처럼 서빙 때도 eager로 실행됩니다.

`no_compilation()`은 그 위에 프로세스 전체 정책을 하나 더 얹습니다. `torch/compiler/_no_compile.py`를 보면 락 아래에서 깊이 카운터를 관리하고, 자식 프로세스도 물려받도록 `TORCH_PRECOMPILE_NO_COMPILATION=1`을 export합니다. 이 정책이 켜져 있으면 Dynamo 그래프 컴파일, Triton 컴파일, 오토튜닝이 모두 에러를 냅니다. 이 안에서 `load()`를 부르면 strict 로드가 됩니다. 캐시로 커널 캐시를 채우지 못하면 JIT 컴파일로 넘어가지 않고 `load()`가 실패합니다. `load()` docstring은 예외 하나를 밝혀 둡니다. "`no_compilation` does not gate C++ builds".

## CPU에서 돌려 보기

환경:

| 구성 요소 | 버전 |
|---|---|
| Python | 3.13.18 |
| torch | 2.16.0+cpu (CPU 휠, PyPI 파일 업로드 2026-12-17) |
| C++ 컴파일러 | g++ 13.3.0 (Ubuntu 24.04) |
| 머신 | 공유 vCPU 2개, AVX-512·AMX 플래그가 있는 x86-64, GPU 없음 |

torch는 새 venv에 `pip install torch==2.16.0 --index-url https://download.pytorch.org/whl/cpu`로 설치했습니다. 아래 시간은 모두 다른 작업과 함께 쓰는, 노이즈가 많은 VM 한 대에서 잰 값입니다. 벤치마크가 아니라 대략적인 규모로만 봐 주세요.

모델 모듈에는 2층 MLP와 `step` 함수가 있습니다. `step`에는 예전의 단일 추적 캡처가 다루지 못하던 세 가지, 즉 그래프 브레이크, 배치 크기에 따른 분기, 키워드 인자가 들어 있습니다.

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

캡처는 세 번 호출합니다.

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

서빙 스크립트는 `no_compilation()` 안에서, 가중치가 다른 모델로 파일 쌍을 로드합니다. 결과를 하나씩 eager `step`과 비교한 뒤, 차원 수(rank)가 다른 입력과 상관없는 `torch.compile` 호출도 시도합니다.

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

드라이버 스크립트는 캡처를 별도의 Inductor 캐시 디렉터리로 실행한 다음 서빙을 두 번 돌립니다. 처음에는 새 레플리카를 흉내 내려고 빈 캐시 디렉터리로, 두 번째는 같은 디렉터리로 다시 돌립니다. `PATH`에 넣은 `g++` 래퍼가 서빙 프로세스의 컴파일러 호출을 모두 기록합니다.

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

`err.py`는 `no_compilation()` 밖에서 아티팩트를 로드하고, 3차원 입력에 대한 에러 메시지 전체를 출력합니다.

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

출력:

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

## 결과 읽기

**그래프 브레이크와 변형이 모두 캡처됐습니다.** `FRAMES`에는 코드 객체가 두 개 있습니다. 변형 2개를 가진 `step`과, 그래프 브레이크 뒤에 이어지는 프레임(변형 3개)입니다. 별도 실행에서 캡처할 때 `TORCH_LOGS=recompiles`를 켜 보니 이유가 보였습니다. 배치 16 호출은 `x`의 크기 가드(expected 4, actual 16)에서 걸렸고, 키워드 호출은 이어지는 프레임의 `scale == 1.0` 가드에서 걸렸습니다. 캡처한 변형은 제가 하지 않은 호출까지 처리했습니다. 캡처 때 한 번도 쓰지 않은 배치 크기 2와 32, 그리고 `scale=3.0`도 컴파일 없이 서빙됐고, eager와의 차이는 1e-6 이내였습니다. 크기가 한 번 바뀌면 그 크기를 동적으로 만드는 Dynamo의 automatic dynamic shapes와 맞아떨어지는 결과입니다. 다만 불투명한 가드 트리를 풀어 보지는 않았기 때문에, 어느 변형이 어느 호출을 처리했는지는 모릅니다. 거부는 확실히 동작합니다. 3차원 입력은 모든 가드를 통과하지 못해 에러가 나고, `err.py`에서 보듯 `no_compilation()` 밖에서도 마찬가지입니다.

**`no_compilation()`은 프로세스 전체에 걸립니다.** 상관없는 `torch.compile` 람다도 `PrecompileError`("forbids Dynamo graph compilation")를 냈습니다. 원래 의도한 동작이지만, 이 정책으로 도는 서빙 프로세스에는 지연 컴파일되는 보조 함수를 둘 수 없다는 뜻이기도 합니다.

**서빙 시점에 컴파일된 모델 커널은 없었지만 g++는 실행됐습니다.** 캐시에는 고정된 C++ 커널 바이너리가 6개 있었고, `main.cpp`가 g++로 하나도 넘어가지 않았는데도 서빙 캐시 디렉터리에 `*.main.so` 파일 6개가 모두 나타났습니다. 콜드 실행에서 실제로 일어난 컴파일 11번은 Inductor의 CPU 기능 프로브였습니다. `__avx_chk_kernel`, `__avx512_bf16_chk_kernel`, `__avx512_vnni_chk_kernel`, `__amx_chk_kernel` 같은 아주 작은 소스이고, 각각 빌드한 뒤 자식 파이썬 프로세스에서 `dlopen`해 봅니다(`torch/_inductor/cpu_vec_isa.py`). 나머지 3번은 버전 조회였습니다. 프로브 결과는 Inductor 캐시 디렉터리에 캐시됩니다. 그래서 두 번째 실행은 버전 조회 3번만 했고, 로드도 12초가 아니라 2.5초에 끝났습니다.

여기서 두 가지가 더 나옵니다. 둘 다 같은 코드로 캡처한 아티팩트로 앞서 돌린 서빙 실행에서 확인했습니다.

- **서빙 호스트에 C++ 컴파일러가 있어야 합니다.** `PATH`의 `g++`를 종료 코드 1로 끝나는 스크립트로 바꾸자, 캐시 디렉터리가 이미 데워져 있었는데도 `load()`가 `InvalidCxxCompiler: No working C++ compiler found in torch._inductor.config.cpp.cxx: (None, 'g++')`로 실패했습니다. 트레이스백은 프로브 결과의 fingerprint를 만들려고 컴파일러를 찾는 `_get_isa_dry_compile_fingerprint`를 지나갑니다. 즉 CPU 아티팩트를 쓴다고 서빙 이미지에서 툴체인을 뺄 수 있는 것은 아닙니다.
- **`TORCHINDUCTOR_VEC_ISA_OK=1`은 프로빙 일부를 건너뜁니다.** 빈 캐시 디렉터리에서 각각 한 번씩 돌려 보니, 이 변수를 켰을 때 프로브 빌드가 11개에서 7개로 줄었고 로드는 10.1초에서 3.7초가 됐습니다. AVX-512 bf16/VNNI와 AMX 검사는 여전히 빌드됐습니다. 이 변수는 테스트 빌드 대신 CPU 플래그를 믿으라고 Inductor에 알려 주는 것이라, 커널 선택에 어떤 영향이 있는지 확인하지 않고 프로덕션에 켜지는 않겠습니다.

**콜드/웜 스타트를 평범한 `torch.compile`과 비교.** `bench.py`는 새 프로세스에서 첫 세 번의 호출(캡처 때와 같은 호출)에 걸리는 시간을 잽니다. `torch.compile(step)`이나 `pc.load(...)` 중 하나를 쓰고, 각자 자기 캐시 디렉터리를 씁니다. "cold" 실행 전에는 디렉터리를 지우고, "warm" 실행에서는 그대로 둡니다.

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

캐시가 빈 호스트에서는 모든 라운드에서 precompile이 더 빨랐습니다(10.6–15.4초 대 14.0–21.2초). 다만 그 시간의 대부분은 모델과 상관없는 프로브에 들어갔습니다. 캐시 디렉터리가 유지되면 두 방식 모두 2–3.5초였습니다. 이 경우 평범한 `torch.compile` 쪽도 Inductor 자체의 디스크 캐시 덕을 봤는데, 디렉터리가 남아 있기만 하면 이 캐시가 precompile이 하는 일의 상당 부분을 해 줍니다. 제 해석으로는, CPU의 장난감 모델에서 precompile의 속도 이득은 크지 않습니다. 진짜로 더해 주는 것은 보장입니다. 서빙 프로세스는 캡처한 것만 실행하고, 그 밖의 것은 조용히 넘어가지 않고 확실하게 실패합니다. 모델이 크거나, 그래프 브레이크가 많거나, GPU 오토튜닝이 들어가면 콜드 스타트에서 컴파일이 차지하는 비중이 훨씬 커지는데, 그 경우는 여기서 측정하지 않았습니다.

## 트레이드오프와 언제 쓸지

- **커버리지는 사용자 몫입니다.** `with` 블록 안에서 실행된 것만 배포됩니다. 캡처에서 한 번도 거치지 않은 shape 종류, dtype, grad 모드는 서빙 때 에러가 납니다. 캡처 루프를 프로덕션 트래픽의 대표 샘플로 구성하고, `summary()`와 아티팩트 안의 `DROPPED_GUARDS` / `RISKY_DROPPED_GUARDS` 목록을 읽어 보세요. `DynamoTracer`의 `require_complete`, `require_no_risky_drops` 게이트는 기본으로 켜져 있습니다.
- **버전 고정.** Dynamo 아티팩트에는 직렬화된 바이트코드와 pickle된 가드 상태가 들어 있어서, 만든 쪽의 파이썬 버전과 torch 빌드에 묶입니다(아티팩트에 `_DYNAMO_PYTHON_VERSION = (3, 13)`과 `TORCH_VERSION = '2.16.0+cpu'`가 기록됩니다). 둘 중 하나라도 올리면 아티팩트를 다시 만들어야 합니다.
- **툴체인과 경로.** CPU에서는 서빙 호스트에 여전히 g++가 필요하고, 빈 캐시 디렉터리에서의 첫 로드는 ISA 프로브 비용을 냅니다. 제 생각에 현실적인 해법은 데워진 `TORCHINDUCTOR_CACHE_DIR`를 이미지에 넣어 두거나, 이미지 빌드 중에 로드를 한 번 돌려 두는 것입니다. 다른 머신에서 복사해 온 프로브 캐시도 받아들여지는지는 시험해 보지 않았습니다.
- **아직 지원하지 않는 것.** CUDA 그래프는 두 트레이서 모두 캡처 단계에서 거부합니다(`mode="reduce-overhead"` 포함). installed 아티팩트(그래프 브레이크가 자식 모듈의 `forward` 안에 있는 경우)는 언로드할 수 없습니다. 문서의 표현대로 "serve an installed artifact from a process you can throw away"입니다.
- **보안.** 두 파일 모두 실행됩니다. 코드처럼 다뤄서 자체 빌드 파이프라인에서 만들고, 사용자에게서 받지 마세요.

같은 릴리스에는 opt-in C++ FakeTensor(`torch._dynamo.config.use_cpp_fake_tensor` 또는 `CPP_FAKETENSOR=1`)도 들어 있고, 블로그는 이것이 `torch.compile` 시간을 "by up to 30%" 줄인다고 말합니다. 이 장난감 모델에서 켜고 끄고 두 번씩 빠르게 돌려 봤을 때는 노이즈를 넘는 차이가 없었습니다(10.4–10.7초 대 10.5–11.1초). 여기서는 C++ 커널 빌드가 시간 대부분을 차지하기 때문일 것입니다. 결론을 내기 전에 실제 모델로 시험해 보겠습니다.

## 정리

- 2.16의 `torch.compiler.precompile.capture()`는 사용자의 호출이 거쳐 간 그래프 브레이크 이후 프레임과 재컴파일 변형을 키워드 인자까지 포함해 모두 기록합니다. 아티팩트는 가드를 보고 이들을 골라 서빙하고, 그 밖의 호출에는 에러를 냅니다.
- `no_compilation()`은 Dynamo·Triton·오토튜닝 컴파일을 `PrecompileError`로 바꾸는 프로세스 전체 스위치이고, `load()`를 strict하게 만듭니다. C++ 빌드는 막지 않습니다.
- CPU에서 캡처한 C++ 커널 6개는 모두 컴파일 없이 캐시에서 복원됐습니다. 그래도 빈 캐시 디렉터리의 서빙 호스트는 ISA 프로브 때문에 g++를 11번 실행했고, 동작하는 컴파일러가 없으면 `load()`부터 실패했습니다.
- 이 API는 프로토타입이고, 만든 쪽의 파이썬과 torch 빌드에 묶여 있습니다. 업그레이드할 때마다 다시 캡처하고, 아티팩트 파일은 실행 코드로 다루세요.

## 참고 자료

- https://pytorch.org/blog/pytorch-2-16-release-blog/ — PyTorch 2.16 릴리스 블로그(2026년 12월 17일): precompile, C++ FakeTensor 섹션
- https://pypi.org/project/torch/2.16.0/ — 릴리스 파일과 업로드 날짜
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_precompile.py — `capture`, `load`, `DynamoTracer`, `MakeFxTracer`, "precompile programming model" 노트(2.16.0 CPU 휠의 파일과 동일)
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/compiler/_no_compile.py — `no_compilation()` 구현
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_inductor/codecache.py — 고정된 C++ 커널 복원과 `_relocatable_command_line`
- https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/_inductor/cpu_vec_isa.py — CPU ISA 프로브 빌드와 `TORCHINDUCTOR_VEC_ISA_OK`
