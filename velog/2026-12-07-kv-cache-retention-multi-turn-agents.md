---
title: "AI 에이전트는 왜 LLM 캐시를 망가뜨릴까: prefix caching, cache-aware routing, KV 보존"
tags: [ml, llm-inference, kv-cache, agents]
english_post: /blog/kv-cache-retention-multi-turn-agents/
---

에이전트에서 LLM API를 호출할 때를 생각해 보자. 파일을 읽고, 테스트를 돌리고, 다시 모델을 부르는 코딩 어시스턴트 같은 것 말이다. 매 턴마다 지금까지의 대화 전체가 다시 전송된다. 20번째 턴에는 히스토리가 5만 토큰쯤 실려 있는데, 그중 새로운 건 몇백 토큰뿐일 수도 있다. 서버가 매번 그 모든 토큰의 attention key/value를 다시 계산해야 한다면 에이전트는 끔찍하게 느리고 비쌀 것이다.

서빙 엔진은 **prefix caching**으로 이걸 피한다. 이전 요청의 KV 캐시를 남겨 두었다가, 새 프롬프트가 같은 토큰으로 시작하면 재사용하는 방식이다. 그런데 에이전트는 기존 채팅에는 없던 변수를 하나 들고 온다. 턴과 턴 사이에 도구가 실행되는 동안 세션이 조용해진다. 몇 초일 때도 있고 몇 분일 때도 있다. 그동안 다음 턴을 싸게 만들어 줄 캐시는 GPU 메모리에 그냥 앉아서 다른 모든 세션과 자리를 다툰다.

이 글에서는 실제 엔진(vLLM)에서 prefix caching이 어떻게 동작하는지, 라우터(SGLang)가 요청을 어느 GPU로 보낼지 어떻게 정하는지, 그리고 최근 논문이 무엇이 빠져 있다고 주장하는지(*어떤 유휴 캐시를 남길지*에 대한 원칙 있는 결정)를 살펴본다.

## 배경: KV 캐시 한 문단 요약

트랜스포머 디코더는 모든 레이어에서 토큰마다 key 벡터와 value 벡터를 계산한다. 뒤에 오는 토큰은 앞의 모든 key/value에 attention을 건다. 생성 중에는 이것들을 다시 계산하지 않도록 **KV 캐시**에 저장한다. 긴 프롬프트에 대해 이 값을 계산하는 단계(*prefill*)가 첫 토큰 지연, 즉 TTFT(time to first token)의 비싼 부분이다. 두 요청이 앞의 N개 토큰을 공유한다면 앞 N개의 KV 값도 똑같으므로, 두 번째 요청은 그만큼의 prefill을 통째로 건너뛸 수 있다.

## vLLM의 prefix caching

vLLM의 [Automatic Prefix Caching 설계 문서](https://docs.vllm.ai/en/stable/design/prefix_caching/)는 블록 기반 설계를 설명한다.

- KV 캐시는 고정 크기의 토큰 **블록**으로 나뉜다. *꽉 찬* 블록만 캐시된다.
- 각 블록의 **해시**는 세 가지로 계산된다. 부모 블록의 해시, 이 블록의 토큰들, 그리고 LoRA 어댑터 ID, 멀티모달 입력 해시, 요청별 `cache_salt` 같은 "extra hash"다.
- 부모 해시가 연쇄적으로 들어가기 때문에, 블록 해시는 그 블록의 토큰만이 아니라 거기까지의 prefix 전체를 식별한다.
- 새 요청이 오면 스케줄러는 프롬프트를 블록 단위로 해시하고 하나씩 조회한다. **첫 번째 miss에서 매칭이 멈춘다.** 문서의 예시에서는 14토큰 프롬프트 중 앞의 두 블록만 일치해서 8토큰을 재사용한다. 세 번째 블록이 일부 일치하더라도 소용없다.
- 해제된 블록은 LRU free queue로 들어간다. 메모리가 필요하면 가장 오래 쓰이지 않은 free 블록부터 쫓겨난다. 실행 중인 요청이 참조하는 블록은 절대 쫓겨나지 않는다.

놓치기 쉬운 디테일이 하나 있다. 요청이 끝나면 vLLM은 그 블록들을 free queue에 **역순으로** 넣는다. 그래서 프롬프트의 *마지막* 블록이 가장 먼저 쫓겨난다. 문서의 설명은 꼬리 쪽 블록이 공유될 가능성이 가장 낮다는 것이다. 이점이 하나 더 있다. 매칭이 첫 miss에서 멈추기 때문에 prefix의 *첫* 블록을 잃으면 그 뒤의 모든 블록이 쓸모없어진다. 꼬리부터 쫓아내면 재사용 가능한 부분이 가장 오래 살아남는다.

해시 알고리즘은 `--prefix-caching-hash-algo`로 바꿀 수 있다. 기본값은 `sha256`이고, 프로세스나 언어가 달라도 재현 가능한 해시가 필요하면 `sha256_cbor`가 권장된다. `xxhash` 계열은 더 빠르지만 암호학적 해시가 아니라서, 충돌 시 정의되지 않은 동작이나 심지어 테넌트 간 데이터 유출이 생길 수 있다고 문서가 경고한다. `cache_salt` 필드가 바로 그 멀티테넌트 문제를 위해 존재한다. 같은 salt를 가진 요청끼리만 캐시 블록을 공유한다.

## 직접 돌려 볼 수 있는 장난감 모델

연쇄 블록 해싱과 단순 LRU 축출을 최소한으로 흉내 낸 코드다. Python 표준 라이브러리만 쓴다(Python 3.13에서 테스트).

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

출력:

```text
turn 2 cached tokens: 12 of 18
turn 2 after other traffic: 0 of 18
```

이 작은 예제에서 두 가지를 배울 수 있다.

1. 1턴은 14토큰이었지만 캐시된 건 12토큰뿐이다. 끝에 남은 덜 찬 블록은 캐시되지 않는다.
2. 다른 트래픽이 들어왔을 때 쫓겨난 블록은 *단 하나*였다(용량 8에 블록 9개). 하지만 그게 세션 prefix의 **첫** 블록이었기 때문에 캐시 히트가 12토큰에서 0으로 떨어졌다. vLLM이 꼬리부터 쫓아내는 이유가 바로 이것이고, 단순한 최근성(recency)이 에이전트 워크로드에서 약한 신호인 이유이기도 하다.

## 라우팅: 다음 턴은 어느 GPU로 보낼까

엔진 하나는 자기가 들고 있는 캐시만 재사용할 수 있다. 레플리카가 여러 개라면, 2턴이 1턴을 처리한 레플리카로 갈지는 라우터가 정한다. 다른 곳으로 보내면 prefix 전체를 다시 계산해야 한다.

SGLang 라우터는 널리 쓰이는 휴리스틱인 [cache-aware 정책](https://docs.sglang.ai/advanced_features/router.html)(기본값)을 문서화해 두었다.

- 워커마다 **근사 radix tree**를 두고, 그 워커가 어떤 prefix를 캐시하고 있을지 추적한다.
- 부하가 균형 잡혀 있고 어떤 워커의 최장 prefix 일치율이 `--cache-threshold`(기본값 `0.5`)를 넘으면 그 워커로 보낸다. 아니면 남은 캐시 용량이 가장 큰 워커를 고른다.
- 부하가 불균형하면 캐시는 무시하고 가장 한가한 워커로 보낸다. 불균형의 정의는 `(max_load - min_load) > balance_abs_threshold`(기본값 32) **이면서** `max_load > balance_rel_threshold * min_load`(기본값 1.0001)인 경우다.
- 근사 트리는 `--eviction-interval-secs`(기본값 60)마다 LRU로 정리된다.

합리적인 규칙이지만 반응적(reactive)이라는 점에 주목하자. 이 세션이 *다시 돌아올 가능성*이 얼마나 되는지, 특정 유휴 캐시가 차지하는 메모리만큼의 가치가 있는지는 묻지 않는다.

## PARK 논문이 더하는 것

논문 ["Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation"](https://arxiv.org/pdf/2611.34584)(Miao, Nie, Zhou, Yuan, Lu, Zhu — University of Colorado Boulder, Tsinghua University, StepFun)은 에이전트 서빙을 하나의 결합된 자원 배분 문제로 본다. *수락(admission)*, *라우팅*, *유휴 캐시 보존*은 같은 두 가지 희소 자원, 즉 연산과 KV 메모리를 나눠 쓰기 때문에 함께 결정해야 한다는 것이다.

수식 없이 핵심 아이디어만 정리하면 이렇다.

- **자원에 가격을 매긴다.** 저자들은 fluid linear program을 세우고, 그 쌍대 변수(dual variable)를 엔드포인트별 연산과 메모리의 *그림자 가격(shadow price)*으로 쓴다. 그러면 라우팅 결정은 일종의 입찰이 된다. 가치에서 자원 비용을 뺀 값이 가장 큰 곳으로 턴을 보낸다.
- **보존 여부는 비용 테스트다.** 유휴 캐시는 그것을 재사용했을 때의 기대 가치가, 세션이 돌아오길 기다리는 동안 내는 "메모리 임대료"보다 클 때 남긴다.
- **중간 길이 캐시가 가장 중요하다.** 분석(Proposition 4.2)은 충분조건으로 다음을 보인다. 아주 긴 캐시는 아끼는 것보다 임대료가 더 들 수 있고, 아주 짧은 캐시는 다시 만들기 싸며, 중간 길이 캐시가 가장 높은 보존 우선순위를 가져야 한다. 기다리는 시간이 길어질수록(느린 도구) 남길 가치가 있는 범위는 좁아진다.
- **실용적인 컨트롤러, PARK.** 가격을 온라인으로 갱신하고, 세션을 같은 레플리카에 두는 쪽을 선호하며("session-affine routing") 한 턴 앞을 내다보는 이전(migration) 판단을 한다. 그리고 LRU 대신 **retention index**를 쓴다. 대략 "메모리 바이트당, 대기 시간 단위당 기대 재사용 가치"다. 블록을 이 우선순위로 버킷에 나누고, 가장 낮은 버킷부터 쫓아낸다.

### 보고된 결과

구현은 vLLM 위에 중앙 라우터를 얹은 구조이고, Step 3.7 Flash(약 197B 파라미터 mixture-of-experts 모델)를 H200 GPU에서 레플리카당 8-way tensor parallelism으로 서빙했다. 워크로드는 소프트웨어 엔지니어링 작업 2,645개로 이뤄진 실제 운영 믹스("SWE")와 Terminal-Bench 2.0 형식 작업 1,468개("TB")였다.

16 GPU(레플리카 2개, 3시간 실행)에서 논문이 보고한 결과는 다음과 같다.

| 워크로드 | PARK 출력 tokens/s | 최고 베이스라인 | 향상 |
|---|---|---|---|
| SWE | 6,575 | SGLang 방식 cache-aware routing: 5,296 | +24.2% |
| TB | 8,590 | Shortest queue: 6,135 | +40.0% |

retention index만 따로 떼어 본 단일 레플리카 ablation(SWE)에서는, vLLM 기본 LRU를 대체했더니 잃어버린 이전 prefix 토큰 비율이 13.26%에서 2.17%로 줄고, 출력 처리량이 36.7% 늘었으며, 평균 TTFT가 25.56초에서 16.49초로 줄었다. 세션 고정(affinity)도 인상적이다. 돌아온 요청 중 다른 레플리카로 옮겨진 비율이 PARK는 0.14%, round robin은 50.14%였다.

### 기억해 둘 단서

- 저자들 자체 스택, 모델 하나, 워크로드 두 개에서 나온 단일 논문의 결과다. 숫자는 근거로 보되 법칙으로 받아들이진 말자.
- 이론은 결정론적 fluid 모델과 점근적 가정 위에 있다. 보존 분석은 다루기 쉽게 메모리 가격을 고정했고, Proposition 4.2는 필요조건이 아니라 충분조건이다.
- 단일 레플리카 ablation은 워크로드 하나, 30분 구간만 다룬다. 128 GPU 확장 결과는 베이스라인 표 없이 보고됐다.
- SGLang 베이스라인은 SGLang 자체가 아니라, 저자들이 SGLang의 라우팅 규칙을 vLLM으로 옮겨 구현한 것이다.

## 나한테는 언제 중요할까

- **호스팅된 API를 호출한다면.** 축출 정책은 못 건드려도 *prefix 안정성*은 챙길 수 있다. 시스템 프롬프트와 도구 정의를 바이트 단위로 똑같이, 맨 앞에 두자. 새 내용은 끝에 붙이자. 타임스탬프나 랜덤 ID를 프롬프트 앞쪽에 넣지 말자. 앞쪽이 바뀌면 그 뒤의 모든 블록이 무효가 된다.
- **vLLM이나 SGLang을 직접 운영한다면.** 뭔가를 튜닝하기 전에 prefix 캐시 히트율부터 측정하자. 트래픽이 도구 대기가 긴 에이전트형이라면 LRU의 사각지대는 실제로 존재한다. session-affine 라우팅이 가장 싼 첫걸음이다.
- **에이전트 프레임워크를 만든다면.** 긴 도구 호출은 서버 입장에서 공짜가 아니다. 기다리는 동안 캐시는 늙어 간다. 도구 호출을 묶거나 부분 결과를 스트리밍하는 게 생각보다 중요할 수 있다.

## 정리

- prefix caching은 연쇄 해시로 식별되는 KV 블록을 재사용한다. 매칭은 첫 번째로 빠진 블록에서 멈춘다.
- 에이전트 워크로드는 "중간중간 멈추는 버스트"다. 가치 있는 캐시가 하필 유휴 상태일 때, 다른 세션의 메모리 압박이 그걸 쫓아낸다.
- cache-aware 라우터(예: SGLang)는 prefix 일치와 부하를 저울질하지만, 세션이 돌아올지는 따지지 않는다.
- PARK 논문은 연산과 메모리에 가격을 매기고, 바이트·시간당 기대 재사용 가치로 캐시를 보존하자고 주장하며, 자기 환경에서 최고 베이스라인 대비 24–40%의 처리량 향상을 보고한다.
- 어떤 스택이든 프롬프트의 prefix를 안정적으로 유지하자. 모든 계층이 보상해 주는 유일한 최적화다.

## 참고 자료

- [Automatic Prefix Caching — vLLM design docs](https://docs.vllm.ai/en/stable/design/prefix_caching/)
- [SGLang Router documentation](https://docs.sglang.ai/advanced_features/router.html)
- Miao, Nie, Zhou, Yuan, Lu, Zhu. [Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation](https://arxiv.org/pdf/2611.34584), arXiv:2611.34584
