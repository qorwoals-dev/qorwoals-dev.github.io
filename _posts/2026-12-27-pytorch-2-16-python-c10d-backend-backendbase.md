---
title: "Writing a torch.distributed backend in Python with PyTorch 2.16's BackendBase: DDP over a key-value store"
tags: [ml, pytorch, distributed, ddp]
---

Until now, a new communication backend for `torch.distributed` meant C++. You subclassed `c10d::Backend`, built a C++ extension, and called `register_backend` from its Python wrapper. PyTorch 2.16, released on December 17, 2026, adds `dist.BackendBase`, a class that lets you write the same thing in Python. The release blog puts it in one sentence: it "lets users write c10d process group backends in Python instead of C++", with documentation that covers entry-point registration, `Work` subclasses, capability flags and backend-specific collectives.

That makes the backend layer something you can prototype, test and teach without a compiler. To see how far it goes, I wrote a roughly 100-line backend that moves tensors through the c10d key-value store. I installed it as a package that registers itself through an entry point, then trained a two-process `DistributedDataParallel` model with it on CPU. The final weights were bit-identical to the same run on Gloo. Along the way the experiment showed exactly which collectives DDP calls, how the returned `Work` objects behave, and one trap: an unbounded store that the minimal example does not warn about.

## Background: where a backend sits

A `ProcessGroup` is what user code passes around as `group=`. Under it, for each device type, sits a `Backend` (`ProcessGroupGloo`, `ProcessGroupNCCL`, and so on) that implements the collectives: `allreduce`, `broadcast`, `allgather`, `reduce_scatter`, point-to-point `send`/`recv`, `barrier`. Every collective returns a `Work` handle. You `wait()` on it, or ask it for a `torch.futures.Future`.

The 2.16 docs page "Custom backends" describes the Python path this way: "Each overridden method is called from C++ in place of the corresponding `c10d::Backend` virtual, so the backend plugs into `torch.distributed`, `ProcessGroup` and `DeviceMesh` like a C++ backend." The rules that matter for writing one, all from that page:

- **Creator.** `Backend.register_backend(name, creator, devices=[...])` stores a creator. The creator is called with `(store, group_rank, group_size, timeout)` for every process group that uses the backend, subgroups from `new_group` included.
- **Entry points.** Instead of registering on import, a package can declare a `torch.distributed.backends` entry point that names a zero-argument registrar. It is loaded the first time the name is used, for example by `init_process_group("my_backend")`, and the entry-point name must match the registered name.
- **Methods.** Override only the collectives you support. The rest raise an error that names the backend.
- **Work.** Subclass `dist.Work` and override at least `wait(timeout)` and `get_future()`. A few others (`is_completed`, `get_future_result`, `source_rank`, ...) can be overridden; "Other `Work` methods can't be overridden from Python."
- **Name.** Override `getBackendName()`, not `name()`.
- **Custom methods** are reached through `dist.get_backend_impl()`.

PyTorch uses the mechanism itself. In 2.16, `FakeProcessGroup` (the no-communication backend used in tests) is a Python class in `torch/distributed/_backends/fake.py` that subclasses `dist.BackendBase`. The built-in backends are now listed as entry points too: in the installed wheel, `importlib.metadata.entry_points(group="torch.distributed.backends")` returns `mpi`, `gloo`, `nccl`, `nccl2`, `nccl-lazy`, `ucc`, `xccl`, `nccl4py` and `fake`.

## The experiment: a backend that talks through the store

Setup:

| Component | Version |
|---|---|
| Python | 3.13.18 |
| torch | 2.16.0+cpu (PyPI files uploaded 2026-12-17) |
| Machine | 2 shared vCPUs, no GPU; other jobs running at the same time |

Every process group already has a `Store`, the key-value service that `init_process_group` uses for rendezvous (a `TCPStore` on rank 0 in the setup below). The creator receives it. That is enough for a slow but correct backend. Each rank `set`s its tensor's bytes under a key derived from a per-backend sequence number, then `get`s every rank's key (`get` blocks until the key exists) and reduces locally. Because every rank adds the contributions in the same rank order, every rank ends with the same bits.

Packaging comes first. The entry point is the part that is new in 2.16:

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

The backend, `storecomm/src/storecomm/__init__.py`:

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

A few details are easy to get wrong. The reduce op arrives as a `ReduceOp` object inside `AllreduceOptions`, and `opts.reduceOp.op` gives the `RedOpType` enum to compare against (the Fake backend in the PyTorch source does the same). `broadcast` gets the root from `opts.rootRank`, and the tensor index from `opts.rootTensor`. The sequence number only works because c10d already requires every rank to issue collectives in the same order. If one rank skips a collective, the keys drift apart and some rank blocks in `get` until the store timeout. That failure mode is the same one you get from any real backend.

Install and run:

```sh
python -m venv venv
venv/bin/pip install --index-url https://download.pytorch.org/whl/cpu torch==2.16.0 numpy
venv/bin/pip install ./storecomm
```

The training script never imports `storecomm`. It only names the backend, so the backend is loaded through the entry point. Each rank starts from a different random init and sees different data, so DDP has to do real work: broadcast rank 0's weights at construction and average the gradients on every step.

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

Output (c10d's IPv6 socket warnings removed):

```text
gloo impl: torch.distributed.distributed_c10d.ProcessGroupGloo | calls: None
  rank0 == rank1 bitwise: True
storecomm impl: storecomm.StoreBackend | calls: {'allgather': 1, 'broadcast': 4, 'allreduce': 20}
  rank0 == rank1 bitwise: True
gloo vs storecomm: bitwise True max|diff| 0.000e+00
```

`get_backend_impl()` returns the Python object itself, so the `calls` counter is readable from user code. After 20 SGD steps, both ranks agree bit for bit, and the result matches Gloo bit for bit.

## What DDP actually asked for

The counts (1 allgather, 4 broadcasts, 20 all-reduces) are not obvious, so I ran a variant of the script (not shown) that wraps the three methods and prints the tensor shapes and the Python caller on rank 0. It ran DDP construction plus three forward/backward passes:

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

I matched each call against the v2.16.0 source:

- **Allgather `(1,)` and broadcast `(12,)`** come from `verify_params_across_processes` in `reducer.cpp`. It all-gathers each rank's parameter count, then broadcasts rank 0's sizes and strides, `2 * t.dim()` values per parameter. The model has two weight matrices and two bias vectors: 2·(2+1+2+1) = 12.
- **Broadcast `(2372,)`** is `_sync_module_states` sending rank 0's parameters as one coalesced buffer: 32·64 + 64 + 64·4 + 4 = 2,372 floats. This is why different per-rank seeds still give identical models.
- **All-reduce `(2372,)`** once per backward: the whole model fits in one gradient bucket.
- **Broadcast `(5,)` then `(1,)`** happens once, in the second forward. `Reducer::sync_bucket_indices` sends rank 0's rebuilt bucket layout: an int tensor of `total_size + 1` entries (four parameter indices plus the bucket count), followed by the bucket sizes. That explains the fourth broadcast in the 20-step run.

So DDP on CPU needs exactly four methods: `allreduce`, `broadcast`, `allgather` and (for `dist.barrier`) `barrier`. Before I added `_done`, the same three-step probe left 15 keys in the store instead of 1. Every payload stayed in rank 0's `TCPStore` for the life of the job, so a long training run would grow it without bound. The minimal example in the docs uses a single process and a `HashStore`, so it never runs into this. Any store-backed design has to decide who deletes what. Here the last reader deletes, using the store's atomic `add` as the counter.

## Unsupported methods, Work handles and the fake backend

Three smaller checks, in one process with a `HashStore`:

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

The first line shows that the error names the backend and the C++-level method (`reduce_scatter_single`), not the Python API you called (`reduce_scatter_tensor`). The docs' method table is the map between the two.

The second line contradicts my own comment in the script. The handle that `dist.all_reduce(..., async_op=True)` returns has the Python type `dist.Work`, not `StoreWork`. I checked this separately. `isinstance(work, StoreWork)` is `False`, but `work.wait()` still runs `StoreWork.wait` (I patched it to print), and `impl.allreduce(...)` called directly returns a real `StoreWork`. The overrides take effect, but extra attributes you hang on your `Work` subclass are not reachable through the public collective API. Put that state on the backend, or use a backend-specific method through `get_backend_impl()`.

The third line confirms the release note: `init_process_group("fake")` works without importing a testing module, and the object is a `BackendBase` subclass.

## Cost: what the store path pays

A second script (not shown) times 20 `dist.all_reduce` calls per size after a warm-up and compares rank 0's results between backends. First run, two and three processes:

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

Two more two-process runs gave Gloo 20.63 and 9.82 ms and storecomm 38.67 and 73.80 ms at 1M floats. The machine has two shared vCPUs and was busy, so treat these as rough. The stable pattern is that at 4 MB per rank the store path is roughly 2–7.5× slower than Gloo. At 1K floats the numbers are too noisy to rank the two. That is expected: every byte goes through rank 0's store server, which is a hub, not a ring or a tree.

The three-process results are the more interesting part. With three ranks, storecomm's answer differs from Gloo's in the last bit (up to 9.5e-07). Both are valid float sums, just in a different order. Floating-point addition is not associative, and my backend always computes `(r0 + r1) + r2`, while Gloo's algorithm adds in its own order. With two ranks there is only one pairing, which is why the DDP run matched. A Python backend gives you full control of reduction order. You can use that to make results reproducible across world sizes or backends, but you cannot expect bit-identity with another backend for free. The leftover store keys (1 to 5 at the end, depending on which rank's cleanup finished before the count) stayed bounded.

## Trade-offs and when to use it

What I verified it is good for:

- **Prototyping a new transport or algorithm.** You can try a quantized all-reduce, a different reduction order, or logging and fault injection without a C++ build, and run it under real DDP.
- **Instrumentation.** The probe above answered "what does DDP send, and when" in a few lines. The same wrapper works around any framework that takes a `group`.
- **Packaging.** With the entry point, users only write `init_process_group("storecomm")`. The import side effect that third-party C++ backends needed is gone.

Limits, verified or from the docs:

- **Speed.** Every collective call crosses from C++ into Python, and here every byte also went through a single store server. The docs make no performance claim, and my numbers show the store design is a toy. A serious Python backend would move data over its own transport (sockets, shared memory, a vendor library's Python bindings) and use Python only for control.
- **Synchronous by construction.** My `Work` is complete at return. A real backend that overlaps communication with backward has to complete futures from another thread, and the docs say `get_future_result()` overrides "must be cheap and must not block" because Flight Recorder calls them as each op is issued. I did not test an asynchronous backend.
- **Ordering is your problem.** Sequence-numbered keys inherit c10d's rule that every rank issues the same collectives in the same order. If that rule is broken, the job hangs until the timeout.
- **API stability.** The page's C++ section keeps the warning that third-party backend support "is experimental and subject to change", and `register_backend`'s docstring says the same. The Python section adds no stability promise of its own.

Opinion: the most useful immediate application is probably not shipping a new backend but testing. A Python backend can count, delay, corrupt or reorder collectives deterministically, and the 2.16 docs point at `test/distributed/c10d_backend_common.py` (a `python-gloo` backend that forwards to Gloo) as a way to run the shared c10d suites against a new backend.

## Takeaways

- PyTorch 2.16's `dist.BackendBase` lets you write a c10d backend in Python. Overridden methods are called from C++ in place of the `c10d::Backend` virtuals, so DDP, `ProcessGroup` and `DeviceMesh` use it unchanged.
- A `torch.distributed.backends` entry point makes the backend loadable by name, and PyTorch now registers its own backends the same way.
- On CPU, DDP needed only `allreduce`, `broadcast`, `allgather` and `barrier`. A 100-line store-based backend trained a two-process model to bit-identical weights with Gloo.
- Clean up whatever you put in the store, keep all state on the backend rather than the `Work` subclass, and expect reduction-order differences from other backends at three or more ranks.

## References

- PyTorch 2.16 release blog ("Public Functional Collectives, Per-Collective Configs, and Python Backends"): https://pytorch.org/blog/pytorch-2-16-release-blog/
- Custom backends (PyTorch 2.16 docs): https://docs.pytorch.org/docs/2.16/distributed/custom_backends.html
- Docs source for the page above: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/docs/source/distributed/custom_backends.md
- `FakeProcessGroup` as a `BackendBase` subclass: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/distributed/_backends/fake.py
- `Backend.register_backend` and entry-point loading: https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/distributed/distributed_c10d.py
- DDP reducer (`verify_params_across_processes`, `sync_bucket_indices`): https://raw.githubusercontent.com/pytorch/pytorch/v2.16.0/torch/csrc/distributed/c10d/reducer.cpp
- torch 2.16.0 on PyPI: https://pypi.org/project/torch/2.16.0/
- PyTorch CPU wheel index: https://download.pytorch.org/whl/cpu
