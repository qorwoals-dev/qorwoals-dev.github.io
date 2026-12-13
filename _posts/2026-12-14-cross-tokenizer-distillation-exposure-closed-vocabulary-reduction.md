---
title: "Distilling across tokenizers: sequence alignment and exposure-closed vocabulary reduction"
tags: [ml, distillation, tokenizers, llm]
---

Say you want a small model for your app, something like Qwen3.5-0.8B, and you want it to learn from a stronger teacher such as Gemma 4. The textbook way is knowledge distillation (KD): train the student to match the teacher's next-token distribution at every position. That only works if both models split the text into the same tokens. Gemma and Qwen use different tokenizers, so at many positions the student and the teacher are predicting different things and there is nothing to compare.

A paper posted to arXiv on December 10, 2026 by researchers at Samsung Research (accepted at AAAI 2027), [Improved Cross Tokenizer Distillation via Sequence Alignment Maximization](https://arxiv.org/abs/2612.16905) (Zaidi, Anshumann et al.), tackles this directly. It doesn't invent a new loss to work around the mismatch. Instead it **edits both tokenizers**: it deletes carefully chosen BPE merges so the two models split text in the same places more often. The key result is a structural condition, **exposure-closure**, that tells you which deletions keep the original model usable with the reduced tokenizer without any retraining.

This post explains the idea, measures the problem on real tokenizers, and checks the central theorem on Qwen3.5's real merge list. Everything below ran on CPU with Python 3.13, `tokenizers` 0.23.3 and `pyarrow` 26.0.1. The BPE engine, the closure algorithm and the search are **my own re-implementations** written from the paper's definitions. As far as I could find, the paper links no code. The distillation results quoted later come from the paper. I did not reproduce them.

## Background: what "aligned" means

The paper defines **sequence alignment** like this. A student token is *aligned* if the teacher's tokenization of the same text contains a token with exactly the same byte span. Sequence alignment is the fraction of student tokens that are aligned. KD losses that compare distributions can only be applied at aligned positions. At the other positions the student gets weaker signals, such as plain cross-entropy or chunk-level likelihoods, as in ALM ([Minixhofer et al.](https://arxiv.org/abs/2503.20083)). So alignment puts a ceiling on how much the teacher can teach.

How bad is it in practice? I measured it on the first 400 `targets` texts per language (361 for Korean, which has fewer) from the [Aya dataset](https://huggingface.co/datasets/CohereLabs/aya_dataset), with Qwen3.5-0.8B as the student and Gemma-4-E2B-it as the teacher. The tokenizers came from their Hugging Face repos. The core is a byte-span computation:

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

English, Japanese and Korean are already in good shape. For Hindi and Tamil, Gemma's tokens are much longer, so most Qwen tokens sit inside a Gemma token and have no partner. That matches the paper's numbers for this pair: 40.1% for Hindi and 30.2% for Tamil with the original tokenizers (Table 2). Its sample is different from mine, so the figures don't match exactly. This low-alignment regime is what the paper targets.

## How it works

### BPE as an ordered list of merges

A BPE tokenizer is a base alphabet (bytes) plus an ordered merge list. Merge `m_i: (L, R) → T` replaces every adjacent `(L, R)` pair with `T` in one left-to-right pass, and the merges run in order. Delete some merges and you get a *reduced vocabulary* whose tokenization only ever adds boundaries. That is the lever: splitting a teacher token at a point where the student has a boundary turns an unaligned position into an aligned one.

There is an obvious constraint: if you delete `T`, every later merge that uses `T` as an input must go too. The paper calls this *well-formed*. But that isn't enough. Here is a real failure on Qwen3.5's merge list, from my script below. Delete `" mom"` (= `" m" + "om"`) together with its well-formed closure (15 merges). The word `" moment"` used to be one token. Now:

```text
'Ġmoment': reduced=['Ġm', 'oment'] Dem(full)=['Ġm', 'om', 'ent']
```

Splitting `" mom"` *exposed* the piece `"om"`. A later, surviving merge `("om", "ent")` then fired on it and produced `"oment"`, a token that crosses a boundary the original tokenization had. The reduced encoding is no longer just "the original encoding with some tokens split".

### Demerge reachability and exposure-closure

The paper names the property we want **demerge reachability**: for every string `x`, `enc(x; V') = Dem_S(enc(x; V))`. In words, the reduced encoding equals the original encoding with each deleted token recursively split back into its two parts. Its main theorem (Theorem 4) says that for a well-formed deletion set `S` this holds **if and only if** `S` is **exposure-closed**: no surviving merge may fire at a new place because a deleted token's parts were exposed.

Algorithm 2 in the appendix builds such a set. To delete merge `m_j = (L, R) → T`, it also deletes every later merge that:

1. uses `T` as a constituent (well-formedness), or
2. has `R` as its left input or `L` as its right input (it could fire on an exposed piece),

and it repeats this recursively. The paper calls the result `RCH(m)`.

Why does this make the reduction lossless? Because demerging is exactly undone by "remerging" (re-applying the deleted merges in order). That gives a one-to-one map between original and reduced encodings of the same text. The paper shows that an exposure-closed reduction is equivalent to moving the deleted merges to the end of the list. That is the *suffix-truncation* case, for which the earlier CTLS work ([Phan, Khisti and Ullrich, 2025](https://arxiv.org/abs/2512.14954)) already gives exact probability transfer via a "cover-sum" identity. So the *original* model can produce next-token distributions over the *reduced* vocabulary without retraining. The appendix adds a trick: the remerged prefixes form a tree that can be packed into one sequence with a tree attention mask. That means one forward pass per sequence, over a longer sequence.

### Searching for a high-alignment pair

With a safe way to delete merges, the paper runs a greedy search (Algorithm 1). For each candidate merge it estimates a reward (aligned tokens gained) and a cost (extra tokens), summed over `RCH(m)`. It scores the candidate as `(A + rew) / (L + cost)` and deletes the best one, until a per-round length budget `β = 5%` is used up. Rounds alternate between teacher and student until neither side improves. The paper ran 400 samples per language with 15–30 rounds, which took "under an hour on 128 CPU cores and 4 H100 GPUs". The GPUs hold a sparse reachability matrix over roughly 250k merges.

Finally, the distillation loss (**G-CTKD**) compares distributions only at aligned positions. It handles tokens that exist in only one vocabulary by collapsing all non-shared probability mass into a single **ghost token**, so both distributions have the same support and KL divergence is defined. Unaligned positions fall back to cross-entropy. The paper uses KD weight 0.6 and temperature 1.5.

## Code: checking the theorem on a real tokenizer

My implementation of ordered-merge BPE, the demerge operator and Algorithm 2:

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

The comment in `closure` points to something I hit on the real file. In Qwen3.5-0.8B's `tokenizer.json` (247,587 merges), **27 merges use a constituent that is only created by a later merge**. The paper's formalism assumes a canonical order. Hugging Face's priority-based BPE handles these merges fine, but a well-formedness check that only looks "later" misses them. Loading the reduced file then fails with ``Token `...` out of vocabulary``. The paper does discuss a related cleanup for Gemma's SentencePiece-converted merges (App. D.5). The out-of-order Qwen entries are my own observation.

The test: tokenize 1,500 Aya documents (300 each in English, Korean, Japanese, Hindi and Tamil), confirm my encoder matches Hugging Face, delete `" mom"` with and without exposure-closure, then write a reduced `tokenizer.json`:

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

Two things stand out. First, the theorem holds on this corpus. With the exposure-closed set there are zero violations, and in a separate run re-applying the deleted merges restored the original encoding for all 31,826 pretokens. Second, look at the size. Deleting one common token like `" mom"` drags in **224,027 of 247,587 merges** (90%), and the token count grows 3.5×. Algorithm 2 is a conservative, syntactic rule. On 300 random Qwen3.5 merges, the median `RCH` size was 4,360 and only 27% had size 1. That is why the paper's search weighs each candidate by the cost of its *whole* forced-deletion set.

### A toy version of the search

I also wrote a small, simplified version of Algorithm 1 for two byte-level BPE tokenizers. Teacher: Qwen3.5. Student: Phi-4-mini. It used 400 Hindi training documents, `β = 5%`, alternating rounds, and skipped any candidate whose `RCH` exceeded 3,000 merges (a shortcut of mine). Alignment was measured exactly on 400 held-out documents:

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

The direction matches the paper. Alignment goes up, length goes up, and the reduction stays lossless. The size of the gain does not: the paper reports **37.7% → 97.7%** for Qwen3.5→Phi4 across its 11-language mix (Table 1). My toy uses one language, a size cap and single-level reward estimates, so treat it as an illustration, not a reproduction. Also, in my Hindi sample Phi-4-mini needed *fewer* tokens than Qwen3.5, so the student was the side worth splitting.

## What the paper reports

All of these are the authors' numbers:

- **Alignment** (Table 1): Gemma4→Phi4 17.6% → 74.1%, Gemma4→Qwen3.5 35.9% → 89.2%, Qwen3.5→Phi4 37.7% → 97.7%. That averages about 57 points. The price is longer sequences, mostly on one side: the Gemma4 teacher got 57.6% longer in the Gemma4→Qwen3.5 pair.
- **Lossless training signal** (Table 3): the per-byte loss is 0.641 with both the original and the reduced vocabulary, and the gradient cosine similarity is 0.999. Table 11 shows the same even when 80% of merges are deleted.
- **Better teacher signal**: after reduction, 97.0% of aligned positions put at least 0.95 of the teacher's mass on shared tokens, versus 75.3% before (Fig. 2b).
- **Distillation** (Gemma-4-E2B-it → Qwen3.5-0.8B, 11 languages, mostly Indic plus Burmese, GPT-5.4-mini as judge on a 1–7 scale; Table 4): average 3.30 for their method, against 2.93 for SFT, 2.92 for GOLD and 2.79 for ALM. In pairwise judging it wins about 50% of prompts and loses about 23%. Reduction also helps GOLD (2.92 → 3.05, Table 5). Alignment and score rise together across five intermediate checkpoints (Pearson r = 0.98).
- **Transfer**: Gemma4-E2B → Granite-4.0-1B-Base improves from 4.41 to 4.89, and Gemma4-12B → Qwen3.5-4B from 4.56 to 4.78.

## Trade-offs and limitations

- **You pay in sequence length.** The paper's argument is that any method giving exact full distributions at every student position must evaluate the teacher at those boundaries anyway. Still, a teacher sequence that is 56–104% longer (Table 1) costs real compute during distillation. Suffix truncation is worse: it collapses Qwen3.5→Phi4 to byte level, with 4.4× and 3.4× longer sequences.
- **It matters most where the tokenizers disagree.** By my measurement, English, Japanese and Korean between Gemma4 and Qwen3.5 are already 84–91% aligned. The big gains are in scripts like Devanagari and Tamil.
- **Pre-tokenizers cap the result.** Deleting merges never removes a boundary, so splits imposed by different regex pre-tokenizers or normalizations (NFC vs. NFD) stay. The paper computes "normalization-aware" alignment on raw byte spans for this reason.
- **Real tokenizer files are messy.** SentencePiece-converted merge lists need canonicalizing (Gemma: 514,906 → 236,335 merges, per App. D.5). Qwen3.5's file has out-of-order merges.
- **Evaluation is LLM-as-judge** on the Aya suite. There are no standard benchmarks, and no code was linked when I checked.
- **This is a training-time technique.** The distilled student ships with its original tokenizer. Nothing changes in your on-device runtime.

## Takeaways

- Cross-tokenizer KD is limited by **sequence alignment**, and alignment depends heavily on the language. Measure it before you choose a teacher. It takes a few lines with `tokenizers`.
- You can't delete BPE merges freely. **Exposure-closure** is the exact condition under which a reduced vocabulary is just "the original, split further". When it holds, the original model's probabilities transfer exactly, and the reduction can be reversed.
- On Qwen3.5's real merge list the condition held: 0 violations on 31,826 pretokens. The forced-deletion sets can be huge, though, so choosing *which* merges to delete is the real engineering problem.
- The paper's reported gains are largest for low-alignment pairs and come from LLM-judged multilingual evaluations. Expect less on English-only distillation.

## References

- Zaidi, Anshumann, Kedia, Shin, Lee, Lee. *Improved Cross Tokenizer Distillation via Sequence Alignment Maximization.* arXiv:2612.16905, Dec 10, 2026 (AAAI 2027). https://arxiv.org/abs/2612.16905
- Phan, Khisti, Ullrich. *Cross-Tokenizer Likelihood Scoring Algorithms for Language Model Distillation.* arXiv:2512.14954. https://arxiv.org/abs/2512.14954
- Minixhofer, Vulić, Ponti. *Universal Cross-Tokenizer Distillation via Approximate Likelihood Matching.* arXiv:2503.20083. https://arxiv.org/abs/2503.20083
- Aya dataset (CohereLabs). https://huggingface.co/datasets/CohereLabs/aya_dataset
- Qwen3.5-0.8B tokenizer. https://huggingface.co/Qwen/Qwen3.5-0.8B
- Gemma-4-E2B-it tokenizer. https://huggingface.co/google/gemma-4-E2B-it
- Phi-4-mini-instruct tokenizer. https://huggingface.co/microsoft/Phi-4-mini-instruct
- Hugging Face `tokenizers` (0.23.3). https://pypi.org/project/tokenizers/
