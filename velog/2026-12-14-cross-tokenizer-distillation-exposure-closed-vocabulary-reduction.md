---
title: "토크나이저가 다른 모델끼리 증류하기: 시퀀스 정렬과 exposure-closed 어휘 축소"
tags: [ml, distillation, tokenizers, llm]
english_post: /blog/cross-tokenizer-distillation-exposure-closed-vocabulary-reduction/
---

앱에 넣을 작은 모델, 예를 들어 Qwen3.5-0.8B를 Gemma 4 같은 더 강한 교사 모델로부터 학습시키고 싶다고 해 봅시다. 교과서적인 방법은 지식 증류(knowledge distillation, KD)입니다. 모든 위치에서 학생이 교사의 다음 토큰 분포를 따라가도록 학습시키는 것이죠. 그런데 이 방법은 두 모델이 텍스트를 같은 토큰으로 쪼갤 때만 통합니다. Gemma와 Qwen은 토크나이저가 다릅니다. 그래서 많은 위치에서 학생과 교사가 서로 다른 것을 예측하고 있고, 비교할 대상 자체가 없습니다.

2026년 12월 10일 arXiv에 올라온 삼성 리서치 연구진의 논문(AAAI 2027 채택) [Improved Cross Tokenizer Distillation via Sequence Alignment Maximization](https://arxiv.org/abs/2612.16905)(Zaidi, Anshumann 외)은 이 문제를 정면으로 다룹니다. 불일치를 우회하는 새 손실 함수를 만드는 대신 **두 토크나이저를 직접 고칩니다**. 신중하게 고른 BPE merge를 지워서 두 모델이 같은 위치에서 텍스트를 자르는 경우를 늘리는 것이죠. 핵심 결과는 **exposure-closure**라는 구조적 조건입니다. 이 조건은 어떤 merge를 지워야 원래 모델을 재학습 없이 축소된 토크나이저와 함께 쓸 수 있는지 알려 줍니다.

이 글에서는 아이디어를 설명하고, 실제 토크나이저로 문제의 크기를 측정하고, 논문의 핵심 정리를 Qwen3.5의 실제 merge 목록에서 확인합니다. 아래 내용은 모두 CPU에서 Python 3.13, `tokenizers` 0.23.3, `pyarrow` 26.0.1로 실행했습니다. BPE 엔진, closure 알고리즘, 탐색 코드는 논문의 정의를 보고 **제가 직접 다시 구현한 것**입니다. 제가 찾아본 범위에서는 논문에 공개 코드 링크가 없습니다. 뒤에 인용하는 증류 결과는 논문의 수치이고, 제가 재현하지는 않았습니다.

## 배경: "정렬됐다"는 것의 의미

논문은 **시퀀스 정렬(sequence alignment)**을 이렇게 정의합니다. 같은 텍스트에 대한 교사의 토큰화 결과 안에 바이트 범위(byte span)가 정확히 같은 토큰이 있으면, 그 학생 토큰은 *정렬된* 것입니다. 시퀀스 정렬은 정렬된 학생 토큰의 비율입니다. 분포를 비교하는 KD 손실은 정렬된 위치에서만 쓸 수 있습니다. 나머지 위치에서 학생은 더 약한 신호만 받습니다. 예를 들면 일반 cross-entropy나, ALM([Minixhofer 외](https://arxiv.org/abs/2503.20083))처럼 청크 단위 likelihood를 쓰는 방식입니다. 결국 정렬 비율이 교사가 가르칠 수 있는 양의 상한이 됩니다.

실제로는 얼마나 심할까요? [Aya 데이터셋](https://huggingface.co/datasets/CohereLabs/aya_dataset)에서 언어별로 앞쪽 `targets` 텍스트 400개(한국어는 데이터가 적어 361개)를 골라 측정했습니다. 학생은 Qwen3.5-0.8B, 교사는 Gemma-4-E2B-it이고, 토크나이저는 각 Hugging Face 저장소에서 받았습니다. 핵심은 바이트 범위 계산입니다.

```python
import re
from tokenizers import Tokenizer

def bytes_to_unicode():                          # GPT-2's byte <-> printable-char table
    bs = list(range(ord("!"), ord("~")+1)) + list(range(ord("¡"), ord("¬")+1)) + list(range(ord("®"), ord("ÿ")+1))
    cs = bs[:]; n = 0
    for b in range(256):
        if b not in bs:
            bs.append(b); cs.append(256+n); n += 1
    return dict(zip(bs, map(chr, cs)))
U2B = {v: k for k, v in bytes_to_unicode().items()}
FALLBACK = re.compile(r"^<0x([0-9A-Fa-f]{2})>$")

def token_bytes(tok: str, kind: str) -> bytes:
    if kind == "bytelevel":                      # GPT-2 / Qwen / Phi byte-level BPE
        return bytes(U2B[c] for c in tok)
    m = FALLBACK.match(tok)                      # SentencePiece-style byte fallback (Gemma)
    if m:
        return bytes([int(m.group(1), 16)])
    return tok.replace("\u2581", " ").encode("utf-8")

def spans(tk: Tokenizer, kind: str, text: str):
    out, pos = [], 0
    for t in tk.encode(text, add_special_tokens=False).tokens:
        n = len(token_bytes(t, kind)); out.append((pos, pos + n)); pos += n
    assert pos == len(text.encode("utf-8")), "spans do not cover the text"
    return out

def seq_alignment(student_spans, teacher_spans):
    t = set(teacher_spans)
    return sum(s in t for s in student_spans), len(student_spans)
```

```text
English   samples=400 qwen_tokens=39349 gemma_tokens=38761 bytes/tok qwen=4.74 gemma=4.82  seq_alignment=90.7%
Korean    samples=361 qwen_tokens=41842 gemma_tokens=45738 bytes/tok qwen=4.58 gemma=4.19  seq_alignment=84.3%
Japanese  samples=400 qwen_tokens=18959 gemma_tokens=19487 bytes/tok qwen=4.65 gemma=4.52  seq_alignment=89.3%
Hindi     samples=400 qwen_tokens=66597 gemma_tokens=41458 bytes/tok qwen=6.17 gemma=9.91  seq_alignment=38.1%
Tamil     samples=400 qwen_tokens=123727 gemma_tokens=73230 bytes/tok qwen=5.72 gemma=9.66  seq_alignment=28.2%
```

영어, 일본어, 한국어는 이미 상태가 좋습니다. 힌디어와 타밀어에서는 Gemma 토큰이 훨씬 길어서, 대부분의 Qwen 토큰이 Gemma 토큰 하나의 안쪽에 들어가 짝을 찾지 못합니다. 같은 모델 쌍에 대한 논문 수치와도 맞습니다. 원래 토크나이저 기준으로 힌디어 40.1%, 타밀어 30.2%입니다(Table 2). 표본이 달라서 숫자가 정확히 같지는 않습니다. 논문이 겨냥하는 것이 바로 이런 저정렬 구간입니다.

## 동작 원리

### 순서가 있는 merge 목록으로서의 BPE

BPE 토크나이저는 기본 알파벳(바이트)과 순서가 정해진 merge 목록으로 이루어집니다. merge `m_i: (L, R) → T`는 왼쪽에서 오른쪽으로 한 번 훑으면서 인접한 `(L, R)` 쌍을 모두 `T`로 바꾸고, merge들은 순서대로 적용됩니다. 일부 merge를 지우면 *축소된 어휘(reduced vocabulary)*가 생기는데, 이 어휘로 토큰화하면 경계가 늘어나기만 합니다. 이것이 핵심 지렛대입니다. 학생 쪽에 경계가 있는 지점에서 교사 토큰을 쪼개면, 정렬되지 않았던 위치가 정렬됩니다.

당연한 제약이 하나 있습니다. `T`를 지우면 `T`를 입력으로 쓰는 뒤쪽 merge도 모두 지워야 합니다. 논문은 이것을 *well-formed*라고 부릅니다. 그런데 이것만으로는 부족합니다. 아래 스크립트로 Qwen3.5의 merge 목록에서 실제로 깨지는 예를 찾았습니다. `" mom"`(= `" m" + "om"`)을 well-formed closure(merge 15개)와 함께 지워 봅니다. 원래 토큰 하나였던 `" moment"`는 이제 이렇게 됩니다.

```text
'Ġmoment': reduced=['Ġm', 'oment'] Dem(full)=['Ġm', 'om', 'ent']
```

`" mom"`을 쪼개자 `"om"` 조각이 *노출(expose)*됐습니다. 그러자 살아남은 뒤쪽 merge `("om", "ent")`가 여기에 적용돼 `"oment"`가 만들어졌습니다. 이 토큰은 원래 토큰화에 있던 경계를 가로지릅니다. 축소된 인코딩이 더 이상 "원래 인코딩에서 몇몇 토큰을 쪼갠 것"이 아니게 된 것입니다.

### Demerge reachability와 exposure-closure

논문은 우리가 원하는 성질을 **demerge reachability**라고 부릅니다. 모든 문자열 `x`에 대해 `enc(x; V') = Dem_S(enc(x; V))`가 성립하는 것입니다. 풀어 말하면, 축소된 인코딩이 원래 인코딩에서 지워진 토큰을 재귀적으로 두 조각으로 되돌린 것과 같아야 합니다. 논문의 핵심 정리(Theorem 4)는 well-formed한 삭제 집합 `S`에 대해, 이 성질이 **`S`가 exposure-closed일 때, 그리고 그때만** 성립한다고 말합니다. exposure-closed란, 지워진 토큰의 조각이 노출됐다는 이유만으로 살아남은 merge가 새로운 위치에 적용되는 일이 없다는 뜻입니다.

부록의 Algorithm 2가 이런 집합을 만듭니다. merge `m_j = (L, R) → T`를 지우려면, 다음 조건 중 하나에 해당하는 뒤쪽 merge를 모두 함께 지웁니다.

1. `T`를 구성 요소로 쓰는 merge(well-formedness)
2. 왼쪽 입력이 `R`이거나 오른쪽 입력이 `L`인 merge(노출된 조각에 적용될 수 있음)

이 과정을 재귀적으로 반복합니다. 논문은 그 결과를 `RCH(m)`이라고 부릅니다.

이렇게 하면 왜 축소가 무손실일까요? demerge는 "remerge"(지운 merge를 순서대로 다시 적용하는 것)로 정확히 되돌릴 수 있기 때문입니다. 그래서 같은 텍스트의 원래 인코딩과 축소된 인코딩이 일대일로 대응합니다. 논문은 exposure-closed 축소가 지운 merge들을 목록 맨 뒤로 옮긴 것과 같다는 것을 보입니다. 이것은 *suffix truncation*의 경우이고, 앞선 CTLS 연구([Phan, Khisti, Ullrich, 2025](https://arxiv.org/abs/2512.14954))가 "cover-sum" 항등식으로 정확한 확률 변환을 이미 제공합니다. 따라서 *원래* 모델이 재학습 없이 *축소된* 어휘 위의 다음 토큰 분포를 내놓을 수 있습니다. 부록에는 요령이 하나 더 있습니다. remerge된 prefix들이 트리를 이루기 때문에, 트리 attention mask를 써서 하나의 시퀀스로 묶을 수 있습니다. 그래서 시퀀스는 길어지지만 forward pass는 시퀀스당 한 번이면 됩니다.

### 정렬이 높은 토크나이저 쌍 찾기

merge를 안전하게 지우는 방법이 생겼으니, 논문은 탐욕적 탐색(Algorithm 1)을 돌립니다. 후보 merge마다 보상(새로 정렬되는 토큰 수)과 비용(늘어나는 토큰 수)을 `RCH(m)` 전체에 대해 합산해 추정합니다. 점수는 `(A + rew) / (L + cost)`이고, 라운드당 길이 예산 `β = 5%`를 다 쓸 때까지 점수가 가장 높은 후보부터 지웁니다. 라운드는 교사와 학생을 번갈아 가며, 양쪽 모두 더 나아지지 않을 때까지 계속됩니다. 논문은 언어당 400개 샘플로 15–30 라운드를 돌렸고, 이 탐색이 "128개 CPU 코어와 H100 GPU 4장에서 한 시간 이내(under an hour on 128 CPU cores and 4 H100 GPUs)" 걸렸다고 합니다. GPU에는 약 25만 개 merge에 대한 희소 reachability 행렬을 올려 둡니다.

마지막으로 증류 손실 **G-CTKD**는 정렬된 위치에서만 분포를 비교합니다. 한쪽 어휘에만 있는 토큰은, 공유되지 않는 확률 질량을 모두 **ghost token** 하나로 모아서 처리합니다. 그러면 두 분포의 support가 같아져 KL divergence를 계산할 수 있습니다. 정렬되지 않은 위치는 cross-entropy로 대신합니다. 논문은 KD 가중치 0.6, temperature 1.5를 썼습니다.

## 코드: 실제 토크나이저로 정리 확인하기

순서 있는 merge 기반 BPE, demerge 연산자, Algorithm 2를 제가 구현한 코드입니다.

```python
import json
from collections import defaultdict, deque

class MergeList:
    def __init__(self, tokenizer_json):
        m = json.load(open(tokenizer_json))["model"]
        self.merges = [tuple(x.split(" ")) if isinstance(x, str) else tuple(x) for x in m["merges"]]
        self.out = [l + r for l, r in self.merges]             # token created by merge i
        self.index_of = {t: i for i, t in enumerate(self.out)}
        self.by_left, self.by_right = defaultdict(list), defaultdict(list)
        for i, (l, r) in enumerate(self.merges):
            self.by_left[l].append(i); self.by_right[r].append(i)

    def ranks(self, deleted=frozenset()):
        return {p: i for i, p in enumerate(self.merges) if i not in deleted}

    def closure(self, seeds, exposure=True, cap=None):
        """Algorithm 2 (RCH). exposure=False gives only the well-formed closure."""
        S, q = set(seeds), deque(seeds)
        while q:
            j = q.popleft(); L, R = self.merges[j]; T = self.out[j]
            cands = self.by_left[T] + self.by_right[T]            # uses T -> well-formed
            if exposure:
                cands += self.by_left[R] + self.by_right[L]       # can fire on exposed L/R
            for k, i in enumerate(cands):
                # well-formed candidates are taken regardless of index: a few real merge lists
                # (e.g. Qwen3.5's) contain merges whose constituent is created by a LATER merge
                wf = k < len(self.by_left[T]) + len(self.by_right[T])
                if (wf or i > j) and i not in S:
                    S.add(i); q.append(i)
                    if cap is not None and len(S) > cap:
                        return None
        return S

def bpe(symbols, ranks):
    """Apply merges in rank order; each merge is one left-to-right, non-overlapping pass."""
    sym = list(symbols)
    while len(sym) > 1:
        best = min((ranks.get((a, b), 1 << 60), k) for k, (a, b) in enumerate(zip(sym, sym[1:])))
        if best[0] == 1 << 60:
            break
        a, b = sym[best[1]], sym[best[1] + 1]; out, k = [], 0
        while k < len(sym):
            if k + 1 < len(sym) and sym[k] == a and sym[k + 1] == b:
                out.append(a + b); k += 2
            else:
                out.append(sym[k]); k += 1
        sym = out
    return sym

def demerge(tokens, ml, S):
    out = []
    def split(t):
        i = ml.index_of.get(t)
        if i is not None and i in S:
            l, r = ml.merges[i]; split(l); split(r)
        else:
            out.append(t)
    for t in tokens:
        split(t)
    return out
```

`closure` 안의 주석은 실제 파일에서 마주친 문제를 가리킵니다. Qwen3.5-0.8B의 `tokenizer.json`(merge 247,587개)에는 **뒤쪽 merge에서야 만들어지는 토큰을 구성 요소로 쓰는 merge가 27개** 있습니다. 논문의 형식화는 merge 순서가 정규화돼 있다고 가정합니다. Hugging Face의 우선순위 기반 BPE는 이런 merge도 문제없이 처리하지만, "뒤쪽"만 확인하는 well-formedness 검사는 이를 놓칩니다. 그러면 축소된 파일을 불러올 때 ``Token `...` out of vocabulary`` 오류가 납니다. 논문도 SentencePiece에서 변환한 Gemma merge 목록을 정리하는 비슷한 작업을 다루지만(App. D.5), Qwen의 순서 문제는 제가 직접 관찰한 것입니다.

검증 방법은 이렇습니다. Aya 문서 1,500개(영어, 한국어, 일본어, 힌디어, 타밀어 각 300개)를 토큰화하고, 제 인코더가 Hugging Face와 같은 결과를 내는지 확인합니다. 그다음 `" mom"`을 exposure-closure 없이, 그리고 exposure-closure와 함께 지워 보고, 축소된 `tokenizer.json`을 저장합니다.

```python
import sys, json, unicodedata
import pyarrow.parquet as pq
from tokenizers import Tokenizer
from bpe import MergeList, bpe, demerge

tok_json, data, out_json, seed = sys.argv[1:5]
hf, ml = Tokenizer.from_file(tok_json), MergeList(tok_json)
rows = pq.read_table(data, columns=["targets", "language"]).to_pylist()
docs = [unicodedata.normalize("NFC", r["targets"])
        for lang in ["English", "Korean", "Japanese", "Hindi", "Tamil"]
        for r in [x for x in rows if x["language"] == lang][:300]]
pretoks = [[p for p, _ in hf.pre_tokenizer.pre_tokenize_str(d)] for d in docs]
uniq = sorted({p for ps in pretoks for p in ps})
full = ml.ranks()
enc = {p: bpe(p, full) for p in uniq}
same = sum(sum((enc[p] for p in ps), []) == hf.encode(d, add_special_tokens=False).tokens
           for d, ps in zip(docs, pretoks))
print(f"{len(docs)} docs, {len(uniq)} unique pretokens; my BPE == HF on {same} docs")

for exposure in (False, True):
    S = ml.closure([ml.index_of[seed]], exposure=exposure)
    red = ml.ranks(S)
    bad = [p for p in uniq if bpe(p, red) != demerge(enc[p], ml, S)]
    print(f"exposure={exposure}: deleted {len(S)} merges, violations {len(bad)}")
    for p in bad[:2]:
        print(f"  {p!r}: reduced={bpe(p, red)} Dem(full)={demerge(enc[p], ml, S)}")

# S is now exposure-closed: write a reduced tokenizer.json and load it with HF tokenizers
cfg = json.load(open(tok_json)); m = cfg["model"]
dead = {ml.out[i] for i in S}
m["merges"] = [x for i, x in enumerate(m["merges"]) if i not in S]
m["vocab"] = {t: i for t, i in m["vocab"].items() if t not in dead}   # ids are unchanged
json.dump(cfg, open(out_json, "w"), ensure_ascii=False)
small = Tokenizer.from_file(out_json)
agree = sum(small.encode(d, add_special_tokens=False).tokens ==
            sum((demerge(enc[p], ml, S) for p in ps), []) for d, ps in zip(docs, pretoks))
n0 = sum(len(hf.encode(d, add_special_tokens=False).ids) for d in docs)
n1 = sum(len(small.encode(d, add_special_tokens=False).ids) for d in docs)
print(f"reduced tokenizer.json == Dem(full) on {agree} docs; tokens {n0} -> {n1}")
```

```text
1500 docs, 31826 unique pretokens; my BPE == HF on 1500 docs
exposure=False: deleted 15 merges, violations 2
  'Ġmoment': reduced=['Ġm', 'oment'] Dem(full)=['Ġm', 'om', 'ent']
  'Ġmoms': reduced=['Ġm', 'oms'] Dem(full)=['Ġm', 'om', 's']
exposure=True: deleted 224027 merges, violations 0
reduced tokenizer.json == Dem(full) on 1500 docs; tokens 217374 -> 757422
```

눈에 띄는 점이 두 가지 있습니다. 첫째, 이 코퍼스에서 정리가 성립합니다. exposure-closed 집합에서는 위반이 0건이고, 별도 실행에서 지운 merge를 다시 적용했더니 31,826개 pretoken 전부 원래 인코딩으로 돌아왔습니다. 둘째, 규모입니다. `" mom"` 같은 흔한 토큰 하나를 지웠을 뿐인데 **merge 247,587개 중 224,027개(90%)**가 함께 지워지고, 토큰 수는 3.5배로 늘어납니다. Algorithm 2는 보수적인 구문 규칙입니다. Qwen3.5의 merge 300개를 무작위로 뽑아 보니 `RCH` 크기의 중앙값은 4,360이었고, 크기가 1인 경우는 27%뿐이었습니다. 논문의 탐색이 각 후보의 비용을 강제 삭제 집합 *전체* 기준으로 따지는 이유가 여기 있습니다.

### 탐색의 장난감 버전

두 byte-level BPE 토크나이저를 대상으로 Algorithm 1을 단순화한 버전도 작성했습니다. 교사는 Qwen3.5, 학생은 Phi-4-mini입니다. 힌디어 학습 문서 400개, `β = 5%`, 번갈아 도는 라운드를 썼고, `RCH`가 merge 3,000개를 넘는 후보는 건너뛰었습니다(제가 넣은 지름길입니다). 정렬은 별도로 남겨 둔 문서 400개에서 정확히 측정했습니다.

```text
orig   : held-out alignment=62.6%  student_tokens=48725  teacher_tokens=65706
round 0 (reduce teacher): -8 merges; held-out alignment=62.7%  student_tokens=48725 (+0.0%)  teacher_tokens=65796 (+0.1%)
round 1 (reduce student): -1150 merges; held-out alignment=65.3%  student_tokens=52780 (+8.3%)  teacher_tokens=65796 (+0.1%)
round 2 (reduce teacher): -3 merges; held-out alignment=65.3%  student_tokens=52780 (+8.3%)  teacher_tokens=65826 (+0.2%)
round 3 (reduce student): -1469 merges; held-out alignment=69.9%  student_tokens=55870 (+14.7%)  teacher_tokens=65826 (+0.2%)
round 4 (reduce teacher): -4 merges; held-out alignment=70.1%  student_tokens=55870 (+14.7%)  teacher_tokens=65899 (+0.3%)
round 5 (reduce student): -4222 merges; held-out alignment=75.3%  student_tokens=59240 (+21.6%)  teacher_tokens=65899 (+0.3%)
round 6 (reduce teacher): -0 merges; held-out alignment=75.3%  student_tokens=59240 (+21.6%)  teacher_tokens=65899 (+0.3%)
round 7 (reduce student): -16 merges; held-out alignment=75.4%  student_tokens=59351 (+21.8%)  teacher_tokens=65899 (+0.3%)
round 8 (reduce teacher): -0 merges; held-out alignment=75.4%  student_tokens=59351 (+21.8%)  teacher_tokens=65899 (+0.3%)
round 9 (reduce student): -0 merges; held-out alignment=75.4%  student_tokens=59351 (+21.8%)  teacher_tokens=65899 (+0.3%)
teacher: 15 merges deleted; demerge-reachability violations 0/5601 held-out pretokens
student: 6857 merges deleted; demerge-reachability violations 0/5695 held-out pretokens
```

방향은 논문과 같습니다. 정렬이 올라가고, 길이도 늘어나고, 축소는 여전히 무손실입니다. 하지만 개선 폭은 다릅니다. 논문은 11개 언어 혼합에서 Qwen3.5→Phi4 정렬이 **37.7% → 97.7%**라고 보고합니다(Table 1). 제 장난감 버전은 한 언어만 쓰고, 크기 상한을 두고, 보상을 한 단계 분할로만 추정하므로 재현이 아니라 예시로 봐 주세요. 또 제 힌디어 표본에서는 Phi-4-mini가 Qwen3.5보다 토큰을 *더 적게* 썼기 때문에, 쪼갤 가치가 있는 쪽이 학생이었습니다.

## 논문이 보고한 결과

아래는 모두 저자들의 수치입니다.

- **정렬**(Table 1): Gemma4→Phi4 17.6% → 74.1%, Gemma4→Qwen3.5 35.9% → 89.2%, Qwen3.5→Phi4 37.7% → 97.7%. 평균 약 57%p 상승입니다. 대가는 시퀀스 길이 증가인데, 주로 한쪽에 몰립니다. Gemma4→Qwen3.5 쌍에서 Gemma4 교사 쪽 시퀀스가 57.6% 길어졌습니다.
- **무손실 학습 신호**(Table 3): 바이트당 loss가 원래 어휘와 축소된 어휘 모두 0.641이고, gradient cosine 유사도는 0.999입니다. Table 11에 따르면 merge의 80%를 지워도 결과는 같습니다.
- **더 나은 교사 신호**: 축소 후에는 정렬된 위치의 97.0%에서 교사 확률 질량의 0.95 이상이 공유 토큰에 몰립니다. 축소 전에는 75.3%였습니다(Fig. 2b).
- **증류**(Gemma-4-E2B-it → Qwen3.5-0.8B, 인도계 언어 중심에 버마어를 더한 11개 언어, GPT-5.4-mini가 1–7점으로 채점, Table 4): 제안 방법 평균 3.30, SFT 2.93, GOLD 2.92, ALM 2.79. 쌍대 비교에서는 프롬프트의 약 50%에서 이기고 약 23%에서 집니다. 어휘 축소는 GOLD에도 도움이 됩니다(2.92 → 3.05, Table 5). 중간 체크포인트 다섯 개에서 정렬과 점수가 함께 올라갑니다(Pearson r = 0.98).
- **다른 조합으로의 전이**: Gemma4-E2B → Granite-4.0-1B-Base는 4.41에서 4.89로, Gemma4-12B → Qwen3.5-4B는 4.56에서 4.78로 올랐습니다.

## 트레이드오프와 한계

- **시퀀스 길이로 값을 치릅니다.** 논문의 논리는 이렇습니다. 학생의 모든 위치에서 정확한 전체 분포를 주는 방법이라면 어차피 그 경계마다 교사를 평가해야 한다는 것이죠. 그래도 교사 시퀀스가 56–104% 길어지는 것(Table 1)은 증류 단계에서 실제 연산 비용입니다. suffix truncation은 더 나쁩니다. Qwen3.5→Phi4를 바이트 수준까지 무너뜨려 시퀀스가 각각 4.4배, 3.4배로 길어집니다.
- **토크나이저가 서로 다르게 자르는 곳에서 효과가 큽니다.** 제 측정으로는 Gemma4와 Qwen3.5 사이에서 영어, 일본어, 한국어가 이미 84–91% 정렬돼 있습니다. 큰 이득은 데바나가리 문자나 타밀 문자 같은 곳에서 나옵니다.
- **pre-tokenizer가 상한을 정합니다.** merge를 지워도 경계는 사라지지 않습니다. 그래서 서로 다른 정규식 pre-tokenizer나 정규화(NFC vs. NFD)가 만든 분할은 그대로 남습니다. 논문이 원문 바이트 범위 기준의 "normalization-aware" 정렬을 계산하는 이유입니다.
- **실제 토크나이저 파일은 지저분합니다.** SentencePiece에서 변환한 merge 목록은 정규화가 필요합니다(App. D.5에 따르면 Gemma는 514,906 → 236,335개). Qwen3.5 파일에는 순서가 어긋난 merge가 있습니다.
- **평가는 LLM-as-judge 방식입니다.** Aya 평가 세트를 썼고, 표준 벤치마크 결과는 없습니다. 제가 확인했을 때는 코드 링크도 없었습니다.
- **학습 단계의 기법입니다.** 증류된 학생은 원래 토크나이저 그대로 배포됩니다. 온디바이스 런타임에서 바뀌는 것은 없습니다.

## 정리

- 토크나이저가 다른 모델 사이의 KD는 **시퀀스 정렬**에 제한을 받고, 정렬 비율은 언어에 따라 크게 다릅니다. 교사를 고르기 전에 먼저 측정해 보세요. `tokenizers`로 몇 줄이면 됩니다.
- BPE merge는 마음대로 지울 수 없습니다. **exposure-closure**는 축소된 어휘가 "원래 것을 더 잘게 쪼갠 것"이 되기 위한 정확한 조건입니다. 이 조건이 성립하면 원래 모델의 확률이 정확히 옮겨 가고, 축소를 되돌릴 수도 있습니다.
- Qwen3.5의 실제 merge 목록에서 이 조건은 성립했습니다(pretoken 31,826개에서 위반 0건). 다만 강제 삭제 집합이 매우 커질 수 있어서, *어떤* merge를 지울지 고르는 것이 진짜 엔지니어링 문제입니다.
- 논문이 보고한 이득은 정렬이 낮은 모델 쌍에서 가장 크고, LLM이 채점한 다국어 평가에서 나온 것입니다. 영어만 증류한다면 효과는 더 작을 것으로 예상하세요.

## 참고 자료

- Zaidi, Anshumann, Kedia, Shin, Lee, Lee. *Improved Cross Tokenizer Distillation via Sequence Alignment Maximization.* arXiv:2612.16905, Dec 10, 2026 (AAAI 2027). https://arxiv.org/abs/2612.16905
- Phan, Khisti, Ullrich. *Cross-Tokenizer Likelihood Scoring Algorithms for Language Model Distillation.* arXiv:2512.14954. https://arxiv.org/abs/2512.14954
- Minixhofer, Vulić, Ponti. *Universal Cross-Tokenizer Distillation via Approximate Likelihood Matching.* arXiv:2503.20083. https://arxiv.org/abs/2503.20083
- Aya dataset (CohereLabs). https://huggingface.co/datasets/CohereLabs/aya_dataset
- Qwen3.5-0.8B tokenizer. https://huggingface.co/Qwen/Qwen3.5-0.8B
- Gemma-4-E2B-it tokenizer. https://huggingface.co/google/gemma-4-E2B-it
- Phi-4-mini-instruct tokenizer. https://huggingface.co/microsoft/Phi-4-mini-instruct
- Hugging Face `tokenizers` (0.23.3). https://pypi.org/project/tokenizers/
