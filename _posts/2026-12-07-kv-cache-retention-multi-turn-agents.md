---
title: "Why AI agents break LLM caching: prefix caching, cache-aware routing, and KV retention"
tags: [ml, llm-inference, kv-cache, agents]
---

When you call an LLM API from an agent — a coding assistant that reads files, runs tests, and calls the model again — every turn re-sends the whole conversation so far. Turn 20 might carry 50,000 tokens of history, of which only a few hundred are new. If the server had to recompute attention keys and values for all of them every time, agents would be painfully slow and expensive.

Serving engines avoid this with **prefix caching**: they keep the KV cache from earlier requests and reuse it when a new prompt starts with the same tokens. But agents introduce a twist that classic chat did not: between turns, the session goes quiet while a tool runs — sometimes for seconds, sometimes for minutes. During that pause, the cache that would make the next turn cheap is just sitting in GPU memory, competing with every other session.

This post explains how prefix caching works in a real engine (vLLM), how routers try to send requests to the right GPU (SGLang), and what a recent paper argues is missing: a principled decision about *which idle caches to keep*.

## Background: the KV cache in one paragraph

A transformer decoder computes, for every token at every layer, a key vector and a value vector. Later tokens attend to all earlier keys and values. During generation, these are stored in the **KV cache** so they don't have to be recomputed. Computing them for a long prompt (the *prefill*) is the expensive part of the first token's latency — the time to first token (TTFT). If two requests share the same first N tokens, their first N KV entries are identical, so the second request can skip that part of prefill entirely.

## How prefix caching works in vLLM

vLLM's [Automatic Prefix Caching design doc](https://docs.vllm.ai/en/stable/design/prefix_caching/) describes a block-based design:

- The KV cache is split into fixed-size **blocks** of tokens. Only *full* blocks are cached.
- Each block gets a **hash** computed from three things: the parent block's hash, the tokens in this block, and "extra hashes" such as LoRA adapter IDs, multimodal input hashes, or a per-request `cache_salt`.
- Because the parent's hash is chained in, a block hash identifies the entire prefix up to that block, not just the block's own tokens.
- On a new request, the scheduler hashes the prompt block by block and looks each hash up. **Matching stops at the first miss.** The doc's example: a 14-token prompt where only the first two blocks match reuses 8 tokens, even though part of the third block also matched.
- Freed blocks go into an LRU free queue. When memory is needed, the least recently used free block is evicted. Blocks still referenced by a running request are never evicted.

One detail is easy to overlook: when a request finishes, vLLM appends its blocks to the free queue **in reverse order**, so the *last* block of the prompt is evicted first. The doc's reasoning is that tail blocks are the least likely to be shared. There is a second benefit: since matching stops at the first miss, losing the *first* block of a prefix makes every later block useless. Evicting from the tail preserves the reusable part longest.

The hash algorithm is configurable with `--prefix-caching-hash-algo`. The default is `sha256`; `sha256_cbor` is recommended if you need hashes that are reproducible across processes and languages; the `xxhash` variants are faster but non-cryptographic, and the doc warns that collisions could cause undefined behavior or even leak data between tenants. The `cache_salt` field exists for exactly that multi-tenant concern: requests only share cache blocks if they carry the same salt.

## A toy model you can run

Here is a minimal model of chained block hashing with naive LRU eviction. It uses only the Python standard library (tested with Python 3.13).

```python
# Toy model of block-level prefix caching (Python 3.10+, standard library only).
import hashlib
from collections import OrderedDict

BLOCK_SIZE = 4  # tokens per KV block (real engines use larger blocks, e.g. 16)


def block_hashes(tokens: list[int]) -> list[str]:
    """Hash each *full* block, chaining in the parent block's hash."""
    hashes, parent = [], ""
    full = len(tokens) // BLOCK_SIZE * BLOCK_SIZE
    for i in range(0, full, BLOCK_SIZE):
        block = tokens[i:i + BLOCK_SIZE]
        h = hashlib.sha256(f"{parent}|{block}".encode()).hexdigest()[:12]
        hashes.append(h)
        parent = h
    return hashes


class PrefixCache:
    """Fixed-capacity block cache with LRU eviction."""

    def __init__(self, capacity_blocks: int):
        self.capacity = capacity_blocks
        self.blocks: OrderedDict[str, None] = OrderedDict()

    def lookup(self, tokens: list[int]) -> int:
        """Return how many prompt tokens are already cached (prefix only)."""
        hit = 0
        for h in block_hashes(tokens):
            if h not in self.blocks:
                break  # matching stops at the first miss
            self.blocks.move_to_end(h)  # touch: most recently used
            hit += BLOCK_SIZE
        return hit

    def insert(self, tokens: list[int]) -> None:
        for h in block_hashes(tokens):
            self.blocks[h] = None
            self.blocks.move_to_end(h)
            while len(self.blocks) > self.capacity:
                self.blocks.popitem(last=False)  # evict least recently used


cache = PrefixCache(capacity_blocks=8)
system = list(range(100, 108))            # 8-token shared system prompt
turn1 = system + [1, 2, 3, 4, 5, 6]       # agent turn 1 (14 tokens)
cache.insert(turn1)

turn2 = turn1 + [7, 8, 9, 10]             # turn 2 re-sends the whole history
print("turn 2 cached tokens:", cache.lookup(turn2), "of", len(turn2))

# While the agent waits on a slow tool call, other sessions fill the cache...
for s in range(3):
    cache.insert([900 + s] * 8)

print("turn 2 after other traffic:", cache.lookup(turn2), "of", len(turn2))
```

Output:

```text
turn 2 cached tokens: 12 of 18
turn 2 after other traffic: 0 of 18
```

Two lessons fall out of this tiny example:

1. Turn 1 had 14 tokens but only 12 were cached — the trailing partial block is never cached.
2. Only *one* block was evicted when other traffic arrived (9 blocks for a capacity of 8), but because it was the **first** block of the session's prefix, the hit dropped from 12 tokens to 0. This is exactly why vLLM evicts tail-first — and why plain recency is a weak signal for agent workloads.

## Routing: which GPU should get the next turn?

A single engine can only reuse cache it holds. With many replicas, the router decides whether turn 2 lands on the replica that served turn 1. Send it elsewhere and the whole prefix is recomputed.

SGLang's router documents a widely used heuristic, the [cache-aware policy](https://docs.sglang.ai/advanced_features/router.html) (its default):

- It keeps an **approximate radix tree per worker** that tracks which prefixes it has probably cached.
- If load is balanced and the best prefix match on some worker exceeds `--cache-threshold` (default `0.5`), route there. Otherwise, pick the worker with the most free cache capacity.
- If load is imbalanced — defined as `(max_load - min_load) > balance_abs_threshold` (default 32) **and** `max_load > balance_rel_threshold * min_load` (default 1.0001) — ignore the cache and go to the least busy worker.
- The approximate trees are pruned with LRU every `--eviction-interval-secs` (default 60).

This is a sensible rule, but notice it is reactive: it never asks whether the session is *likely to come back*, or whether a particular idle cache is worth the memory it occupies.

## What the PARK paper adds

The paper ["Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation"](https://arxiv.org/pdf/2611.34584) (Miao, Nie, Zhou, Yuan, Lu, Zhu — University of Colorado Boulder, Tsinghua University, and StepFun) treats agent serving as a joint resource-allocation problem: *admission*, *routing*, and *idle-cache retention* should be decided together, because they share the same two scarce resources — compute and KV memory.

The core ideas, at a level that doesn't need the math:

- **Prices for resources.** The authors formulate a fluid linear program and use its dual variables as *shadow prices* for compute and memory on each endpoint. A routing decision is then a bid: send the turn where its value minus the resource cost is highest.
- **Keep-or-evict as a cost test.** An idle cache is kept if the expected value of reusing it exceeds the "memory rent" it pays while waiting for the session to return.
- **Medium-length caches matter most.** Their analysis (Proposition 4.2) gives sufficient conditions showing that very long caches can cost more rent than they save, very short caches are cheap to rebuild, and intermediate-length caches deserve the highest retention priority. Longer expected waits (slow tools) shrink the range worth keeping.
- **A practical controller, PARK.** It updates prices online, prefers keeping a session on the same replica ("session-affine routing") with a one-turn migration lookahead, and replaces LRU with a **retention index** — roughly, expected reuse value per byte of memory per unit of waiting time. Blocks are bucketed by this priority and the lowest bucket is evicted first.

### Reported results

The implementation runs on vLLM with a central router, serving Step 3.7 Flash (a ~197B-parameter mixture-of-experts model) on H200 GPUs with 8-way tensor parallelism per replica. Workloads were a production mix of 2,645 software-engineering tasks ("SWE") and 1,468 Terminal-Bench 2.0-format tasks ("TB").

On 16 GPUs (two replicas, three-hour runs), the paper reports:

| Workload | PARK output tokens/s | Best baseline | Improvement |
|---|---|---|---|
| SWE | 6,575 | SGLang-style cache-aware routing: 5,296 | +24.2% |
| TB | 8,590 | Shortest queue: 6,135 | +40.0% |

A single-replica ablation on SWE isolates the retention index alone: replacing vLLM's native LRU cut the share of lost prior-prefix tokens from 13.26% to 2.17%, raised output throughput 36.7%, and reduced mean TTFT from 25.56 s to 16.49 s. Session affinity was also striking: PARK moved only 0.14% of returning requests to a different replica, versus 50.14% for round robin.

### Caveats worth keeping in mind

- This is a single paper with results from the authors' own stack, one model, and two workloads. Treat the numbers as evidence, not as a law.
- The theory uses a deterministic fluid model and asymptotic assumptions; the retention analysis holds memory prices fixed for tractability, and Proposition 4.2 gives sufficient (not necessary) conditions.
- The single-replica ablation covers one workload and a 30-minute window. A 128-GPU scale-up is reported without a baseline table.
- The SGLang baseline is the authors' port of SGLang's routing rule into vLLM, not SGLang itself.

## When does this matter for you?

- **You call a hosted API.** You can't control eviction, but you can control *prefix stability*. Keep the system prompt and tool definitions byte-identical and at the start; append new content at the end; avoid putting timestamps or random IDs early in the prompt. Any change early in the prompt invalidates every block after it.
- **You run vLLM or SGLang yourself.** Measure your prefix cache hit rate before tuning anything. If your traffic is agentic with long tool pauses, LRU's blind spot is real — session-affine routing is the cheap first step.
- **You build an agent framework.** Long tool calls aren't free for the server: the cache is aging while you wait. Batching tool calls or streaming partial results can matter more than you'd think.

## Takeaways

- Prefix caching reuses KV blocks identified by chained hashes; matching stops at the first missing block.
- Agent workloads are "bursty with pauses": the valuable cache is idle exactly when memory pressure from other sessions evicts it.
- Cache-aware routers (e.g., SGLang's) balance prefix match against load, but don't reason about whether a session will return.
- The PARK paper argues for pricing compute and memory and retaining caches by expected reuse value per byte-time, reporting 24–40% throughput gains over the best baseline in its setup.
- Whatever your stack, keep prompts prefix-stable — it's the one optimization every layer rewards.

## References

- [Automatic Prefix Caching — vLLM design docs](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [SGLang Router documentation](https://docs.sglang.ai/advanced_features/router.html)
- Miao, Nie, Zhou, Yuan, Lu, Zhu. [Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation](https://arxiv.org/pdf/2611.34584), arXiv:2611.34584
