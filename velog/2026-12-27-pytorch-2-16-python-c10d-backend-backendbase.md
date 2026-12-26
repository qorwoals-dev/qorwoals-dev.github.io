---
title: "PyTorch 2.16 BackendBase로 torch.distributed 백엔드를 Python으로 짜 보기: 키-값 스토어 위에서 돌린 DDP"
tags: [ml, pytorch, distributed, ddp]
english_post: /blog/pytorch-2-16-python-c10d-backend-backendbase/
---

지금까지 `torch.distributed`에 새 통신 백엔드를 붙이려면 C++가 필요했습니다. `c10d::Backend`를 상속하고, C++ 확장을 빌드하고, Python 래퍼에서 `register_backend`를 호출하는 식이었습니다. 2026년 12월 17일에 나온 PyTorch 2.16은 같은 일을 Python으로 할 수 있게 해 주는 `dist.BackendBase`를 추가했습니다. 릴리스 블로그는 이 기능을 한 문장으로 소개합니다. 사용자가 "c10d process group backends in Python instead of C++"를 작성할 수 있게 해 주고, 엔트리 포인트 등록, `Work` 서브클래스, capability 플래그, 백엔드 고유 collective를 다루는 문서도 함께 나왔다는 내용입니다.

이제 백엔드 계층은 컴파일러 없이도 프로토타이핑하고, 테스트하고, 설명할 수 있는 대상이 됐습니다. 어디까지 되는지 보려고 c10d 키-값 스토어로 텐서를 주고받는 100줄 남짓한 백엔드를 직접 만들었습니다. 엔트리 포인트로 스스로 등록되는 패키지로 설치한 다음, CPU에서 두 프로세스짜리 `DistributedDataParallel` 모델을 학습시켰습니다. 최종 가중치는 같은 실험을 Gloo로 돌린 결과와 비트 단위로 같았습니다. 그 과정에서 DDP가 정확히 어떤 collective를 호출하는지, 반환된 `Work` 객체가 어떻게 동작하는지, 그리고 최소 예제가 알려 주지 않는 함정 하나(끝없이 커지는 스토어)도 드러났습니다.

## 배경: 백엔드는 어디에 있나

`ProcessGroup`은 사용자 코드가 `group=`으로 넘기는 객체입니다. 그 아래에는 디바이스 타입마다 실제 collective(`allreduce`, `broadcast`, `allgather`, `reduce_scatter`, 점대점 `send`/`recv`, `barrier`)를 구현하는 `Backend`(`ProcessGroupGloo`, `ProcessGroupNCCL` 등)가 하나씩 붙어 있습니다. 모든 collective는 `Work` 핸들을 돌려줍니다. 여기에 `wait()`를 걸거나 `torch.futures.Future`를 받아 쓸 수 있습니다.

2.16 문서의 "Custom backends" 페이지는 Python 경로를 이렇게 설명합니다. "Each overridden method is called from C++ in place of the corresponding `c10d::Backend` virtual, so the backend plugs into `torch.distributed`, `ProcessGroup` and `DeviceMesh` like a C++ backend." 백엔드를 작성할 때 알아야 할 규칙은 모두 이 페이지에 있습니다.

- **생성자.** `Backend.register_backend(name, creator, devices=[...])`가 생성 함수를 등록합니다. 이 함수는 해당 백엔드를 쓰는 프로세스 그룹마다 `(store, group_rank, group_size, timeout)` 인자로 호출되고, `new_group`으로 만든 하위 그룹도 예외가 아닙니다.
- **엔트리 포인트.** import 시점에 등록하는 대신, 패키지가 인자 없는 등록 함수를 가리키는 `torch.distributed.backends` 엔트리 포인트를 선언할 수 있습니다. 이 함수는 백엔드 이름이 처음 쓰일 때(예: `init_process_group("my_backend")`) 로드되고, 엔트리 포인트 이름은 등록하는 백엔드 이름과 같아야 합니다.
- **메서드.** 지원하는 collective만 오버라이드하면 됩니다. 나머지를 호출하면 백엔드 이름이 들어간 에러가 납니다.
- **Work.** `dist.Work`를 상속해서 최소한 `wait(timeout)`과 `get_future()`를 오버라이드합니다. `is_completed`, `get_future_result`, `source_rank` 같은 몇몇 메서드도 오버라이드할 수 있지만 "Other `Work` methods can't be overridden from Python."이라고 되어 있습니다.
- **이름.** `name()`이 아니라 `getBackendName()`을 오버라이드합니다.
- **커스텀 메서드**에는 `dist.get_backend_impl()`로 접근합니다.

PyTorch도 이 메커니즘을 직접 씁니다. 2.16에서 테스트용 무통신 백엔드인 `FakeProcessGroup`은 `torch/distributed/_backends/fake.py`에 있는 Python 클래스이고 `dist.BackendBase`를 상속합니다. 기본 백엔드들도 이제 엔트리 포인트로 등록됩니다. 설치된 wheel에서 `importlib.metadata.entry_points(group="torch.distributed.backends")`를 호출하면 `mpi`, `gloo`, `nccl`, `nccl2`, `nccl-lazy`, `ucc`, `xccl`, `nccl4py`, `fake`가 나옵니다.

## 실험: 스토어로 통신하는 백엔드

환경:

| 구성 요소 | 버전 |
|---|---|
| Python | 3.13.18 |
| torch | 2.16.0+cpu (PyPI 파일 업로드 2026-12-17) |
| 머신 | 공유 vCPU 2개, GPU 없음, 다른 작업이 동시에 실행 중 |

모든 프로세스 그룹에는 이미 `Store`가 있습니다. `init_process_group`이 랑데부에 쓰는 키-값 서비스로, 아래 설정에서는 rank 0에 뜨는 `TCPStore`입니다. 생성 함수가 이 스토어를 넘겨받으니, 느리지만 정확한 백엔드를 만들기에는 이것으로 충분합니다. 각 rank는 백엔드마다 따로 세는 시퀀스 번호로 키를 만들고, 그 키에 자기 텐서의 바이트를 `set`합니다. 그다음 모든 rank의 키를 `get`하고(`get`은 키가 생길 때까지 기다립니다) 로컬에서 리덕션합니다. 모든 rank가 기여분을 같은 rank 순서로 더하므로 모두 같은 비트를 얻습니다.

먼저 패키징입니다. 2.16에서 새로 생긴 부분은 엔트리 포인트입니다.

```toml
[project]
name = "storecomm"
version = "0.1.0"
requires-python = ">=3.10"

[project.entry-points."torch.distributed.backends"]
storecomm = "storecomm:register_backend"

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"
```

백엔드 본체 `storecomm/src/storecomm/__init__.py`:

```python
"""A c10d backend written in Python that moves tensors through the c10d Store."""
import torch
import torch.distributed as dist

_SUM = dist.ReduceOp.RedOpType.SUM
_AVG = dist.ReduceOp.RedOpType.AVG
_MAX = dist.ReduceOp.RedOpType.MAX


class StoreWork(dist.Work):
    """Already finished: every collective below runs synchronously."""

    def __init__(self, result):
        super().__init__()
        self._future = torch.futures.Future()
        self._future.set_result(result)

    def wait(self, timeout=None):
        return True

    def get_future(self):
        return self._future

    def is_completed(self):
        return True


class StoreBackend(dist.BackendBase):
    def __init__(self, store, rank, world_size, timeout):
        super().__init__(rank, world_size)
        self._store = store
        self._seq = 0
        self.calls = {}

    def getBackendName(self):
        return "storecomm"

    # -- helpers -------------------------------------------------------
    def _next(self, op):
        self.calls[op] = self.calls.get(op, 0) + 1
        self._seq += 1
        return f"{op}/{self._seq}"

    def _put(self, key, t):
        self._store.set(key, t.detach().contiguous().view(-1).view(torch.uint8).numpy().tobytes())

    def _get(self, key, like):
        raw = bytearray(self._store.get(key))
        return torch.frombuffer(raw, dtype=torch.uint8).view(like.dtype).view(like.shape)

    def _done(self, key, keys):
        # The last rank to finish reading deletes the payloads, so the
        # store does not keep one copy of every tensor ever sent.
        if self._store.add(f"{key}/read", 1) == self.size():
            for k in keys + [f"{key}/read"]:
                self._store.delete_key(k)

    def _exchange(self, op, t):
        """Publish t, return every rank's copy in rank order."""
        key = self._next(op)
        keys = [f"{key}/{r}" for r in range(self.size())]
        self._put(keys[self.rank()], t)
        parts = [self._get(k, t) for k in keys]
        self._done(key, keys)
        return parts

    # -- collectives ---------------------------------------------------
    def allreduce(self, tensors, opts):
        op = opts.reduceOp.op
        for t in tensors:
            parts = self._exchange("allreduce", t)
            if op in (_SUM, _AVG):
                acc = parts[0].clone()
                for p in parts[1:]:
                    acc += p  # same order on every rank -> same bits everywhere
                if op == _AVG:
                    acc /= self.size()
            elif op == _MAX:
                acc = torch.stack(parts).amax(0)
            else:
                raise RuntimeError(f"storecomm: unsupported reduce op {op}")
            t.copy_(acc)
        return StoreWork(tensors)

    def broadcast(self, tensors, opts):
        key = self._next("broadcast")
        t = tensors[opts.rootTensor]
        if self.rank() == opts.rootRank:
            self._put(key, t)
        else:
            t.copy_(self._get(key, t))
        self._done(key, [key])
        return StoreWork(tensors)

    def allgather(self, output_lists, inputs, opts):
        for outs, t in zip(output_lists, inputs):
            for out, part in zip(outs, self._exchange("allgather", t)):
                out.copy_(part)
        return StoreWork(output_lists)

    def barrier(self, opts):
        self._exchange("barrier", torch.zeros(1))
        return StoreWork([])


def register_backend():
    dist.Backend.register_backend("storecomm", StoreBackend, devices=["cpu"])
```

몇 가지는 틀리기 쉽습니다. 리덕션 연산은 `AllreduceOptions` 안의 `ReduceOp` 객체로 들어오고, 비교할 `RedOpType` enum은 `opts.reduceOp.op`로 꺼냅니다(PyTorch 소스의 Fake 백엔드도 같은 방식입니다). `broadcast`의 루트 rank는 `opts.rootRank`, 텐서 인덱스는 `opts.rootTensor`로 들어옵니다. 시퀀스 번호 방식이 통하는 이유는, 모든 rank가 같은 순서로 collective를 호출해야 한다는 c10d의 규칙이 원래 있기 때문입니다. 어떤 rank가 collective 하나를 건너뛰면 키가 어긋나고, 일부 rank는 스토어 타임아웃이 날 때까지 `get`에서 멈춥니다. 실제 백엔드에서 겪는 실패 양상과 같습니다.

설치와 실행:

```sh
python -m venv venv
venv/bin/pip install --index-url https://download.pytorch.org/whl/cpu torch==2.16.0 numpy
venv/bin/pip install ./storecomm
```

학습 스크립트는 `storecomm`을 import하지 않고 백엔드 이름만 넘깁니다. 그래서 백엔드는 엔트리 포인트를 통해 로드됩니다. 각 rank는 서로 다른 랜덤 초기값에서 시작하고 서로 다른 데이터를 보기 때문에, DDP가 실제로 일을 해야 합니다. 생성 시점에 rank 0의 가중치를 브로드캐스트하고, 매 스텝 그래디언트를 평균해야 합니다.

```python
import os, sys
import torch
import torch.distributed as dist
import torch.multiprocessing as mp
from torch.nn.parallel import DistributedDataParallel as DDP

STEPS = 20


def train(rank, world, backend, port, out):
    os.environ.update(MASTER_ADDR="127.0.0.1", MASTER_PORT=str(port))
    # no "import storecomm": the entry point loads it on first use
    dist.init_process_group(backend, rank=rank, world_size=world)
    torch.manual_seed(rank)  # different init per rank: DDP must broadcast rank 0's
    model = torch.nn.Sequential(
        torch.nn.Linear(32, 64), torch.nn.ReLU(), torch.nn.Linear(64, 4)
    )
    ddp = DDP(model)
    opt = torch.optim.SGD(ddp.parameters(), lr=0.1)
    g = torch.Generator().manual_seed(1234 + rank)  # each rank sees its own data
    for _ in range(STEPS):
        x = torch.randn(16, 32, generator=g)
        y = torch.randint(0, 4, (16,), generator=g)
        loss = torch.nn.functional.cross_entropy(ddp(x), y)
        opt.zero_grad()
        loss.backward()
        opt.step()
    impl = dist.get_backend_impl()
    calls = getattr(impl, "calls", None)
    flat = torch.cat([p.detach().view(-1) for p in model.parameters()])
    torch.save({"flat": flat, "calls": calls,
                "type": type(impl).__module__ + "." + type(impl).__name__},
               f"{out}/{backend}-{rank}.pt")
    dist.destroy_process_group()


if __name__ == "__main__":
    out = sys.argv[1]
    for i, backend in enumerate(["gloo", "storecomm"]):
        mp.spawn(train, args=(2, backend, 29500 + i, out), nprocs=2)
    r = {(b, k): torch.load(f"{out}/{b}-{k}.pt") for b in ["gloo", "storecomm"] for k in (0, 1)}
    for b in ["gloo", "storecomm"]:
        print(b, "impl:", r[(b, 0)]["type"], "| calls:", r[(b, 0)]["calls"])
        print("  rank0 == rank1 bitwise:", torch.equal(r[(b, 0)]["flat"], r[(b, 1)]["flat"]))
    a, s = r[("gloo", 0)]["flat"], r[("storecomm", 0)]["flat"]
    print("gloo vs storecomm: bitwise", torch.equal(a, s), "max|diff| %.3e" % (a - s).abs().max())
```

출력(c10d의 IPv6 소켓 경고는 지웠습니다):

```text
gloo impl: torch.distributed.distributed_c10d.ProcessGroupGloo | calls: None
  rank0 == rank1 bitwise: True
storecomm impl: storecomm.StoreBackend | calls: {'allgather': 1, 'broadcast': 4, 'allreduce': 20}
  rank0 == rank1 bitwise: True
gloo vs storecomm: bitwise True max|diff| 0.000e+00
```

`get_backend_impl()`은 Python 객체 자체를 돌려주므로 사용자 코드에서 `calls` 카운터를 읽을 수 있습니다. SGD 20스텝 뒤에 두 rank의 가중치는 비트 단위로 같았고, Gloo로 돌린 결과와도 비트 단위로 같았습니다.

## DDP가 실제로 요청한 것

1번의 allgather, 4번의 broadcast, 20번의 all-reduce라는 숫자는 바로 이해되지 않습니다. 그래서 세 메서드를 감싸 rank 0에서 텐서 shape와 Python 호출 위치를 출력하는 변형 스크립트(본문에는 싣지 않음)를 돌렸습니다. DDP 생성 후 forward/backward를 세 번 실행했습니다.

```text
allgather shapes=[(1,)] from distributed.py:__init__
broadcast shapes=[(12,)] from distributed.py:__init__
broadcast shapes=[(2372,)] from utils.py:_sync_module_states
--- step
allreduce shapes=[(2372,)] from __init__.py:backward
broadcast shapes=[(5,)] from distributed.py:forward
broadcast shapes=[(1,)] from distributed.py:forward
allreduce shapes=[(2372,)] from __init__.py:backward
allreduce shapes=[(2372,)] from __init__.py:backward
keys left in store: 1
```

각 호출을 v2.16.0 소스와 맞춰 봤습니다.

- **allgather `(1,)`과 broadcast `(12,)`**는 `reducer.cpp`의 `verify_params_across_processes`에서 나옵니다. 각 rank의 파라미터 개수를 all-gather한 다음, rank 0의 크기와 stride를 파라미터당 `2 * t.dim()`개씩 브로드캐스트합니다. 모델에는 가중치 행렬 2개와 bias 벡터 2개가 있으니 2·(2+1+2+1) = 12입니다.
- **broadcast `(2372,)`**는 `_sync_module_states`가 rank 0의 파라미터를 하나로 합친 버퍼로 보내는 호출입니다. 32·64 + 64 + 64·4 + 4 = 2,372개의 float입니다. rank마다 시드가 달라도 모델이 똑같아지는 이유가 이것입니다.
- **all-reduce `(2372,)`**는 backward마다 한 번 일어납니다. 모델 전체가 그래디언트 버킷 하나에 들어가기 때문입니다.
- **broadcast `(5,)` 다음 `(1,)`**은 두 번째 forward에서 딱 한 번 일어납니다. `Reducer::sync_bucket_indices`가 rank 0에서 다시 만든 버킷 배치를 보냅니다. 먼저 `total_size + 1`개짜리 int 텐서(파라미터 인덱스 4개와 버킷 수)를 보내고, 이어서 버킷 크기를 보냅니다. 20스텝 실행에서 나온 네 번째 broadcast가 바로 이것입니다.

결국 CPU의 DDP에 필요한 메서드는 `allreduce`, `broadcast`, `allgather`, 그리고 `dist.barrier`용 `barrier`, 이렇게 네 개뿐이었습니다. `_done`을 넣기 전에는 같은 3스텝 프로브가 스토어에 키를 1개가 아니라 15개 남겼습니다. 모든 페이로드가 작업이 끝날 때까지 rank 0의 `TCPStore`에 그대로 쌓였으니, 긴 학습이라면 스토어가 끝없이 커졌을 겁니다. 문서의 최소 예제는 프로세스 하나와 `HashStore`만 쓰기 때문에 이 문제를 만나지 않습니다. 스토어를 쓰는 설계라면 누가 무엇을 지울지 반드시 정해야 합니다. 여기서는 스토어의 원자적 `add`를 카운터로 써서 마지막으로 읽은 rank가 지우게 했습니다.

## 지원하지 않는 메서드, Work 핸들, fake 백엔드

`HashStore`를 쓰는 단일 프로세스에서 작은 확인 세 가지를 했습니다.

```python
import torch
import torch.distributed as dist

# 1. A collective the backend does not override
dist.init_process_group("storecomm", store=dist.HashStore(), rank=0, world_size=1)
out = torch.empty(4)
try:
    dist.reduce_scatter_tensor(out, torch.ones(4))
except Exception as e:
    print(type(e).__name__, "->", str(e).splitlines()[0])

# 2. async_op=True still returns our Work object
work = dist.all_reduce(torch.ones(3), async_op=True)
print(type(work).__name__, work.is_completed(), work.get_future().wait())
print("impl:", type(dist.get_backend_impl()).__name__, "| backend name:", dist.get_backend())
dist.destroy_process_group()

# 3. The built-in fake backend is now a Python backend too
dist.init_process_group("fake", store=dist.HashStore(), rank=3, world_size=8)
t = torch.ones(2)
dist.all_reduce(t)
impl = dist.get_backend_impl()
print("fake:", type(impl).__module__, type(impl).__name__,
      "| BackendBase subclass:", isinstance(impl, dist.BackendBase), "| after all_reduce:", t)
dist.destroy_process_group()
```

```text
RuntimeError -> Backend storecomm does not support reduce_scatter_single
Work True [tensor([1., 1., 1.])]
impl: StoreBackend | backend name: storecomm
fake: torch.distributed._backends.fake FakeProcessGroup | BackendBase subclass: True | after all_reduce: tensor([1., 1.])
```

첫 줄을 보면, 에러 메시지에 나오는 것은 백엔드 이름과 C++ 수준 메서드 이름(`reduce_scatter_single`)이지, 직접 호출한 Python API 이름(`reduce_scatter_tensor`)이 아닙니다. 둘을 연결하는 지도는 문서의 메서드 표입니다.

둘째 줄은 스크립트에 제가 써 둔 주석과 어긋납니다. `dist.all_reduce(..., async_op=True)`가 돌려준 핸들의 Python 타입은 `StoreWork`가 아니라 `dist.Work`입니다. 따로 확인해 보니 `isinstance(work, StoreWork)`는 `False`였습니다. 하지만 `work.wait()`를 부르면 `StoreWork.wait`가 실행됐고(print를 넣어 패치해 확인), `impl.allreduce(...)`를 직접 부르면 진짜 `StoreWork`가 돌아왔습니다. 오버라이드는 적용되지만, `Work` 서브클래스에 붙인 추가 속성은 공개 collective API로는 꺼낼 수 없다는 뜻입니다. 그런 상태는 백엔드 쪽에 두거나, `get_backend_impl()`로 백엔드 고유 메서드를 호출하는 편이 낫습니다.

셋째 줄은 릴리스 노트 내용을 확인해 줍니다. `init_process_group("fake")`는 테스트 모듈을 import하지 않아도 동작하고, 그 객체는 `BackendBase`의 서브클래스입니다.

## 비용: 스토어 경로가 치르는 값

두 번째 스크립트(본문에는 싣지 않음)는 크기별로 워밍업 뒤 `dist.all_reduce`를 20번 호출해 시간을 재고, 두 백엔드의 rank 0 결과를 비교합니다. 프로세스 2개와 3개로 돌린 첫 실행 결과입니다.

```text
gloo      world=2 ms/all_reduce:     1,024:     0.72     65,536:    11.47  1,048,576:    12.73 | store keys at end: 3
storecomm world=2 ms/all_reduce:     1,024:     0.47     65,536:    20.00  1,048,576:    41.01 | store keys at end: 4
  n=    1,024: bitwise equal True, max|diff| 0.00e+00
  n=   65,536: bitwise equal True, max|diff| 0.00e+00
  n=1,048,576: bitwise equal True, max|diff| 0.00e+00
gloo      world=3 ms/all_reduce:     1,024:     3.78     65,536:    21.56  1,048,576:    32.86 | store keys at end: 4
storecomm world=3 ms/all_reduce:     1,024:     1.15     65,536:   103.52  1,048,576:   115.49 | store keys at end: 5
  n=    1,024: bitwise equal False, max|diff| 4.77e-07
  n=   65,536: bitwise equal False, max|diff| 4.77e-07
  n=1,048,576: bitwise equal False, max|diff| 9.54e-07
```

프로세스 2개로 두 번 더 돌렸을 때 1M float 기준 Gloo는 20.63ms와 9.82ms, storecomm은 38.67ms와 73.80ms였습니다. 공유 vCPU 2개짜리 머신이 바쁜 상태였으니 대략적인 수치로만 봐야 합니다. 일관되게 보인 경향은, rank당 4MB에서 스토어 경로가 Gloo보다 대략 2~7.5배 느리다는 것입니다. 1K float에서는 잡음이 너무 커서 둘의 순위를 매길 수 없습니다. 예상한 결과입니다. 모든 바이트가 rank 0의 스토어 서버를 거치는 구조라 링이나 트리가 아니라 허브이기 때문입니다.

더 흥미로운 것은 프로세스 3개 결과입니다. rank가 셋이면 storecomm의 답이 Gloo와 마지막 비트에서 달라집니다(최대 9.5e-07). 둘 다 올바른 float 합이고 더한 순서만 다릅니다. 부동소수점 덧셈에는 결합법칙이 성립하지 않습니다. 제 백엔드는 항상 `(r0 + r1) + r2`를 계산하고, Gloo는 자기 알고리즘의 순서로 더합니다. rank가 둘이면 더하는 방법이 하나뿐이라 DDP 실험에서는 결과가 같았던 것입니다. Python 백엔드를 쓰면 리덕션 순서를 완전히 통제할 수 있고, 이를 이용해 world size나 백엔드가 달라도 같은 결과가 나오게 만들 수 있습니다. 하지만 다른 백엔드와 비트 단위로 같은 결과가 저절로 나오지는 않습니다. 끝에 남은 스토어 키(정리가 끝난 rank와 개수를 센 시점에 따라 1~5개)는 늘어나지 않고 일정 범위 안에 머물렀습니다.

## 트레이드오프와 쓸 만한 곳

직접 확인한 장점:

- **새 전송 방식이나 알고리즘 프로토타이핑.** 양자화 all-reduce, 다른 리덕션 순서, 로깅이나 장애 주입을 C++ 빌드 없이 시도하고 실제 DDP 아래에서 돌려 볼 수 있습니다.
- **계측.** 위의 프로브는 "DDP가 언제 무엇을 보내는가"라는 질문에 몇 줄로 답했습니다. `group`을 받는 프레임워크라면 어디에나 같은 래퍼를 씌울 수 있습니다.
- **패키징.** 엔트리 포인트가 있으면 사용자는 `init_process_group("storecomm")`만 쓰면 됩니다. 서드파티 C++ 백엔드에 필요했던 import 부수 효과가 사라집니다.

한계(직접 확인했거나 문서에 나온 것):

- **속도.** 모든 collective 호출이 C++에서 Python으로 넘어오고, 이 실험에서는 모든 바이트가 스토어 서버 하나를 거쳤습니다. 문서는 성능에 대해 아무 주장도 하지 않으며, 제 측정으로 보면 스토어 설계는 장난감 수준입니다. 제대로 된 Python 백엔드라면 데이터는 자체 전송 경로(소켓, 공유 메모리, 벤더 라이브러리의 Python 바인딩)로 옮기고 Python은 제어에만 써야 할 겁니다.
- **구조상 동기식.** 제 `Work`는 반환되는 순간 이미 완료돼 있습니다. 통신을 backward와 겹치려는 실제 백엔드는 다른 스레드에서 future를 완료해야 합니다. 문서는 Flight Recorder가 각 연산을 발행할 때 `get_future_result()`를 호출하므로 이 오버라이드가 "must be cheap and must not block"이어야 한다고 말합니다. 비동기 백엔드는 테스트하지 않았습니다.
- **순서는 직접 책임져야 합니다.** 시퀀스 번호 키는 모든 rank가 같은 순서로 같은 collective를 호출한다는 c10d 규칙에 그대로 기댑니다. 이 규칙이 깨지면 작업은 타임아웃까지 멈춥니다.
- **API 안정성.** 문서 페이지의 C++ 섹션에는 서드파티 백엔드 지원이 "is experimental and subject to change"라는 경고가 그대로 있고, `register_backend` docstring도 같은 말을 합니다. Python 섹션은 따로 안정성을 약속하지 않습니다.

개인적인 의견으로는, 지금 당장 가장 쓸모 있는 곳은 새 백엔드를 출시하는 일보다 테스트일 것 같습니다. Python 백엔드는 collective를 결정적으로 세고, 늦추고, 망가뜨리고, 순서를 바꿀 수 있습니다. 2.16 문서도 Gloo로 위임하는 `python-gloo` 백엔드가 정의된 `test/distributed/c10d_backend_common.py`를, 새 백엔드에 공용 c10d 테스트 묶음을 돌리는 방법으로 안내합니다.

## 정리

- PyTorch 2.16의 `dist.BackendBase`로 c10d 백엔드를 Python으로 작성할 수 있습니다. 오버라이드한 메서드가 `c10d::Backend` 가상 함수 자리에서 C++로부터 호출되므로, DDP, `ProcessGroup`, `DeviceMesh`가 코드 수정 없이 그대로 씁니다.
- `torch.distributed.backends` 엔트리 포인트를 선언하면 이름만으로 백엔드를 로드할 수 있고, PyTorch도 이제 자체 백엔드를 같은 방식으로 등록합니다.
- CPU의 DDP에 필요한 것은 `allreduce`, `broadcast`, `allgather`, `barrier`뿐이었습니다. 스토어 기반 100줄짜리 백엔드로 두 프로세스 모델을 학습시켰더니 Gloo와 비트 단위로 같은 가중치가 나왔습니다.
- 스토어에 넣은 것은 반드시 치우고, 상태는 `Work` 서브클래스가 아니라 백엔드에 두세요. 또 rank가 셋 이상이면 다른 백엔드와 리덕션 순서 차이가 생긴다고 예상해야 합니다.

## 참고 자료

- PyTorch 2.16 릴리스 블로그("Public Functional Collectives, Per-Collective Configs, and Python Backends"): https://pytorch.org/blog/pytorch-2-16-release-blog/
- Custom backends (PyTorch 2.16 문서): https://docs.pytorch.org/docs/2.16/distributed/custom_backends.html
- 위 문서 페이지의 소스: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/docs/source/distributed/custom_backends.md
- `BackendBase` 서브클래스인 `FakeProcessGroup`: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/distributed/_backends/fake.py
- `Backend.register_backend`와 엔트리 포인트 로딩: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/distributed/distributed_c10d.py
- DDP reducer(`verify_params_across_processes`, `sync_bucket_indices`): https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/csrc/distributed/c10d/reducer.cpp
- PyPI의 torch 2.16.0: https://pypi.org/project/torch/2.16.0/
- PyTorch CPU wheel 인덱스: https://download.pytorch.org/whl/cpu
