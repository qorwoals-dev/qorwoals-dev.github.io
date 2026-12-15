---
title: "Certified frame pruning for CTC: drop most of the frames and prove your keyword decisions did not change"
tags: [ml, speech-recognition, ctc, inference]
---

Many speech and OCR models don't output text directly. They output a probability table: one row per audio frame (or image column), one column per character, plus a special **blank**. This is **CTC** (connectionist temporal classification), and you find it in small on-device recognizers, in wav2vec 2.0-style speech models, and in OCR engines like PP-OCR.

Apps often ask that table many questions. Does this voice memo contain "invoice"? "Meeting"? Any of 200 contact names? Which word from this 50-word list is on the sign? Each question is a pass over every frame, and most frames are blank. Dropping frames sounds like an easy speedup. But you can't safely drop *any* blank frame, and local pruning rules don't tell you how much a deletion changed the answers.

A paper posted to arXiv on December 11, 2026, [Certified Frame Pruning for CTC-Based Speech and Text Recognition](https://arxiv.org/abs/2612.18572) (Kang Liu, Xi'an Jiaotong University; Suyan Li, National University of Singapore), gives an exact answer to that question. It also uses the answer to *certify* which keyword and lexicon decisions are guaranteed to stay the same. This post explains the idea and implements it in about 60 lines of NumPy. I then ran it on a quantized wav2vec 2.0 model on CPU. The paper's numbers are quoted from the PDF (v1). My numbers are labeled as mine.

## Background: CTC in two minutes

At frame `t` the encoder gives a distribution `p_t` over the alphabet plus blank (written ⊥). CTC treats frames as independent given the input. A *path* picks one symbol per frame, and the **collapse** map turns a path into text: merge adjacent identical symbols, then remove blanks. So `H H ⊥ E L ⊥ L O` becomes `HELLO`.

That second `⊥` matters. Without it, the two `L`s would merge into one. This is why "just drop the blank frames" is dangerous: a blank between two identical letters carries information. Earlier methods such as [Blank Collapse](https://arxiv.org/abs/2210.17017) prune with local rules that keep the *greedy* (most likely) transcript intact. But a deletion can keep the greedy transcript and still move probability between the other transcripts, and keyword search sums over all of them.

The paper's small example has three frames. Frames 1 and 3 always emit `A`. Frame 2 emits `A` with probability 0.9 and blank with probability 0.1. The full sequence gives `AA` with probability 0.1 (when the blank separates the two As) and `A` otherwise. Delete frame 2 and you always get `A`. The best transcript is unchanged, but `P(AA)` fell by 0.1, and the expected transcript length also fell by 0.1 characters.

## How it works

### 1. Distortion is exactly the expected length you lose

To measure how far apart two *distributions* over strings are, the paper uses the **edit Wasserstein-1 distance**: the smallest expected edit distance over all ways of pairing a sample from the full distribution with one from the compressed distribution.

The key observation is a coupling. Sample one full path, then read only the retained frames from that same sample. The compressed transcript is then always a **subsequence** of the full one. A retained frame that starts a run also lies in some run of the full path. And if two retained runs share a label, the frame that separates them also separates them in the full path. So turning one into the other costs exactly `|Y| − |Y_S|` deletions. No pairing can do better, because each edit shortens a string by at most one character. That gives **Theorem 1**:

```text
W1_edit(P, P_S) = E|Y| − E|Y_S|
```

The expected length is cheap to compute. Frame `j` starts a new symbol exactly when it emits a non-blank `a` and the previous retained frame `i` did not emit the same `a`:

```text
r(i, j) = Σ_a p_j(a) · (1 − p_i(a))            (sum over non-blank symbols)
d(S)    = Σ_t r(t−1, t)  −  Σ_h r(s_{h−1}, s_h)  (full minus retained, virtual blank frame at 0)
```

So for **any** set of kept frames `S`, whatever rule chose it, you get the exact distortion `d(S)` in O(T·|A|) time.

### 2. Choosing frames under a budget

Fix a budget `ε` (the paper uses 0.05 expected characters per input) and look for the smallest `S` with `d(S) ≤ ε`. Since `d(S)` is a sum of "jump costs" between consecutive kept frames, this is a shortest-path problem. A dynamic program finds the true minimum in O((m*+1)·T²) time, after O(T²·|A|) time to prepare the jump costs.

The faster option is **backward greedy deletion** (Algorithm 1). Start with all frames. Repeatedly delete the frame whose removal adds the least distortion,

```text
Δ_j = r(i, j) + r(j, k) − r(i, k)     (i, k = current neighbours of j)
```

and stop when the next deletion would exceed the budget. Deleting `j` only changes the costs of its two neighbours, so a linked list plus a heap gives O(T·|A| + T log T) time. Greedy is not always optimal. The paper's Figure 3 has four frames whose probabilities of emitting `A` are 0.2, 0, 0.8 and 0.5, with budget 0.22. Greedy first drops frame 4 (cost 0.10) and then gets stuck with three frames. Dropping frame 1 first (cost 0.20) turns frame 2 into a leading blank that is free to delete, which leaves two frames.

### 3. Certifying decisions

Since total variation distance is bounded by `d` (Corollary 1), the probability of *any* event changes by at most `d`. That gives two cheap tests:

- **Keyword threshold.** Say you detect a keyword when `P(word) ≥ τ`. The compressed decision provably matches the full one if `|P_S(word) − τ| > d` (Eq. 11). If the test fails, recompute that one query on the full frames.
- **Lexicon winner.** If the top two compressed scores differ by more than `2d`, the winner is the same on the full frames (Eq. 12). This test works even if the lexicon arrives after compression.

There is a catch. On one IIIT5K word image, the model gives the whole 50-word lexicon only 5.29 × 10⁻⁵ probability. Pruning from 13 frames to 8 keeps the greedy transcript `GWALIA` but flips the lexicon winner from `GWALIAB` to `BALL`. When the lexicon's total probability is that small, a tiny absolute shift can reverse the ranking. For this case the paper adds a bound on the *normalized* lexicon distribution (Theorem 3). It also restores deleted frames in reverse order until the check passes. Restoring frame 13, which is 97.8% blank, brings `GWALIAB` back.

## What the paper reports

All numbers below are from the paper (budget 0.05):

- **Frames removed** (Table 1): backward greedy removes 51.15%–69.42% of frames across six settings, within 0.02 percentage points of the exact DP. On their LibriSpeech test-clean subset with a quantized wav2vec 2.0 encoder: 65.96% for greedy and 65.97% for DP, versus 38.65% for calibrated Blank Collapse.
- **Keyword spotting** (Table 2, threshold 0.90): there were 75,864 queries. 298 (0.39%) failed the certificate and fell back to full frames. Those 298 included all 61 decisions that pruning would have flipped, so no flips remained.
- **Lexicon recognition** (Table 3): on IIIT5K, pruning changed 3 winners. Restoring 91 frames on 30 images certified every winner, with 63.61% of frames still removed.
- **Speed** (Section 6.4): this only pays off when you ask many questions. With 107 keywords arriving in 1, 4 or 8 batches, the median speedups including frame selection were 0.87×, 1.07× and 1.22×. With the selected frames already stored, the speedups were 2.53×–2.82×. For a single recognition pass, the encoder dominates and pruning saves nothing (1.866 s vs 1.873 s on 256 word images). With beam search and a trigram LM at weight 0.5, pruning gave a 1.54× speedup with WER 7.65% → 7.71%. The certificates do not cover beam search with a language model, so that part is purely empirical.

## Code: implementing it and running it on wav2vec 2.0

Tested with Python 3.13.18, NumPy 2.5.3, onnxruntime 1.29.0, soundfile 0.14.0 and pyarrow 26.0.1, on CPU. The paper links no code, so this is my own implementation of Eqs. 2–4 and 11, Algorithm 1, and the keyword recursion from Appendix B.1.

```python
# ctc_prune.py
import heapq
import numpy as np

def _pad(post):
    """Add virtual blank frames at positions 0 and T+1. Column 0 is the CTC blank."""
    blank = np.zeros((1, post.shape[1])); blank[0, 0] = 1.0
    return np.vstack([blank, post, blank])

def _r(P, i, j):
    """Eq. 2: chance that frame j starts a new symbol when frame i is its retained predecessor."""
    return float(np.sum(P[j, 1:] * (1.0 - P[i, 1:])))

def distortion(post, keep):
    """Eq. 3: d(S) = E|Y| - E|Y_S| for retained 1-based frame indices `keep`."""
    P, T = _pad(post), len(post)
    full = sum(_r(P, t - 1, t) for t in range(1, T + 1))
    path = [0] + sorted(keep)
    return full - sum(_r(P, a, b) for a, b in zip(path, path[1:]))

def greedy_prune(post, eps):
    """Algorithm 1 (backward greedy deletion): linked list + lazy min-heap."""
    P, T = _pad(post), len(post)
    prev, nxt = list(range(-1, T + 1)), list(range(1, T + 3))
    def cost(j):  # Eq. 4: extra distortion from deleting j between its current neighbors
        return _r(P, prev[j], j) + _r(P, j, nxt[j]) - _r(P, prev[j], nxt[j])
    version, alive = [0] * (T + 2), [True] * (T + 2)
    heap = [(cost(j), j, 0) for j in range(1, T + 1)]; heapq.heapify(heap)
    d = 0.0
    while heap:
        c, j, v = heapq.heappop(heap)
        if not alive[j] or v != version[j]:
            continue                      # stale heap entry
        if d + c > eps:
            break
        d += c; alive[j] = False
        i, k = prev[j], nxt[j]; nxt[i], prev[k] = k, i
        for n in (i, k):                  # only the two neighbors change cost
            if 1 <= n <= T:
                version[n] += 1; heapq.heappush(heap, (cost(n), n, version[n]))
    return [j for j in range(1, T + 1) if alive[j]], d

def keyword_prob(post, word, sep):
    """Appendix B.1: P(word occurs as a whole word). word = label ids, sep = word separator id."""
    L, w = len(word), [sep] + list(word)
    B, N, eta = np.zeros(L + 1), np.zeros(L + 1), 0.0
    B[0] = 1.0
    for p in post:
        F = B[L] + N[L]
        B2, N2 = np.zeros(L + 1), np.zeros(L + 1)
        for j in range(1, L + 1):
            B2[j] = p[0] * (B[j] + N[j])
            N2[j] = p[w[j]] * (N[j] + B[j - 1] + (w[j] != w[j - 1]) * N[j - 1])
        B2[0] = p[0] * (B[0] + N[0])
        N2[0] = p[sep] * (1.0 - eta - F)
        eta += p[sep] * F
        B, N = B2, N2
    return eta + B[L] + N[L]

def certified(p_compressed, d, tau):
    """Eq. 11: the compressed decision provably matches the full one if this is True."""
    return abs(p_compressed - tau) > d
```

First, the paper's toy examples:

```python
# toy.py
import numpy as np
from ctc_prune import distortion, greedy_prune

def frames(p_a):                      # columns: [blank, "A"]
    return np.array([[1 - p, p] for p in p_a])

# Figure 2 of the paper: the middle frame is blank with probability 0.1
print("Fig. 2, drop frame 2:", round(distortion(frames([1, .9, 1]), [1, 3]), 3))

# Figure 3: greedy is not always optimal
post = frames([.2, 0, .8, .5])
print("single-frame costs:", [round(distortion(post, [k for k in (1, 2, 3, 4) if k != j]), 2)
                              for j in (1, 2, 3, 4)])
keep, d = greedy_prune(post, eps=0.22)
print("greedy keeps", keep, "d =", round(d, 2))
print("keeping [3, 4] instead: d =", round(distortion(post, [3, 4]), 2))
```

```text
Fig. 2, drop frame 2: 0.1
single-frame costs: [0.2, 0.16, 0.4, 0.1]
greedy keeps [1, 2, 3] d = 0.1
keeping [3, 4] instead: d = 0.2
```

The single-frame costs and the greedy result match the paper's Figure 3 (0.20, 0.16, 0.40, 0.10; greedy keeps three frames, two are enough).

Next, a real model. The paper used a quantized ONNX export of `wav2vec2-base-960h` (Xenova), so I used the same checkpoint at a later revision, with the 73 clips of the small `librispeech_asr_dummy` set (LibriSpeech dev-clean audio):

```bash
pip install numpy==2.5.3 onnxruntime==1.29.0 soundfile==0.14.0 pyarrow==26.0.1
M=https://huggingface.co/Xenova/wav2vec2-base-960h/resolve/a19f851b3d42865797e410752b4c570c871e4825
D=https://huggingface.co/datasets/hf-internal-testing/librispeech_asr_dummy/resolve/5be91486e11a2d616f4ec5db8d3fd248585ac07a
curl -L -o model_quantized.onnx $M/onnx/model_quantized.onnx
curl -L -o vocab.json $M/vocab.json
curl -L -o librispeech_dummy.parquet $D/clean/validation-00000-of-00001.parquet
```

```python
# speech_demo.py
import io, json
import numpy as np, onnxruntime as ort, pyarrow.parquet as pq, soundfile as sf
from ctc_prune import distortion, greedy_prune, keyword_prob, certified

vocab = json.load(open("vocab.json"))          # "<pad>" = 0 is the CTC blank, "|" separates words
inv, SEP = {v: k for k, v in vocab.items()}, vocab["|"]
opts = ort.SessionOptions(); opts.intra_op_num_threads = 1
sess = ort.InferenceSession("model_quantized.onnx", opts, providers=["CPUExecutionProvider"])

def posteriors(wav):
    x = (wav - wav.mean()) / np.sqrt(wav.var() + 1e-7)       # Wav2Vec2 feature normalization
    logits = sess.run(None, {"input_values": x[None].astype(np.float32)})[0][0].astype(np.float64)
    e = np.exp(logits - logits.max(-1, keepdims=True))
    return e / e.sum(-1, keepdims=True)

def greedy_text(post):
    a = post.argmax(1)
    return "".join(inv[x] for i, x in enumerate(a) if x != 0 and (i == 0 or x != a[i - 1])).replace("|", " ")

KEYWORDS = ("YES NO UP DOWN LEFT RIGHT ON OFF STOP GO THE OF AND TO A IN IS IT YOU THAT "
            "HE WAS FOR HIS WITH AS I HAD BUT AT BE THIS FROM BY").split()
EPS, TAU = 0.05, 0.9
frames = kept = naive_kept = same = queries = fallbacks = flips = 0
naive_over = []
rows = pq.read_table("librispeech_dummy.parquet").to_pylist()
for row in rows:
    wav, sr = sf.read(io.BytesIO(row["audio"]["bytes"]), dtype="float32")
    post = posteriors(wav)
    keep, d = greedy_prune(post, EPS)
    small = post[np.array(keep) - 1]
    frames += len(post); kept += len(keep); same += greedy_text(post) == greedy_text(small)
    naive = [t + 1 for t in range(len(post)) if post[t, 0] < 0.99]   # "drop confident blanks"
    naive_kept += len(naive); naive_over.append(distortion(post, naive) > EPS)
    for word in KEYWORDS:
        ids = [vocab[c] for c in word]
        p_s = keyword_prob(small, ids, SEP)
        queries += 1
        if certified(p_s, d, TAU):
            flips += (p_s >= TAU) != (keyword_prob(post, ids, SEP) >= TAU)  # audit only
        else:
            fallbacks += 1                                                 # decode on all frames
print(f"{len(rows)} clips, {frames} frames; greedy removed {1 - kept / frames:.2%}, "
      f"greedy transcript unchanged on {same}/{len(rows)}")
print(f"naive p(blank)>=0.99 rule removed {1 - naive_kept / frames:.2%}, "
      f"but exceeded d=0.05 on {sum(naive_over)}/{len(rows)} clips")
print(f"{queries} keyword queries: {fallbacks} fallbacks, {flips} certified decisions that were wrong")
```

```text
73 clips, 23998 frames; greedy removed 61.09%, greedy transcript unchanged on 73/73
naive p(blank)>=0.99 rule removed 50.09%, but exceeded d=0.05 on 55/73 clips
2482 keyword queries: 19 fallbacks, 0 certified decisions that were wrong
```

This took about 84 seconds on one CPU thread, mostly in the encoder. What I observed:

- **The size of the effect carries over.** Greedy removed 61.09% of frames at budget 0.05. That is within the range of the paper's three speech rows (51.15%–66.22%), on different audio.
- **The naive rule is much worse than it looks.** Dropping every frame with `p(blank) ≥ 0.99` removes fewer frames *and* goes over the budget on 55 of 73 clips. In a separate check (script not shown), a looser `p(blank) ≥ 0.999` rule still changed the greedy transcript on 37 clips, for example `MANNER → MANER` and `MATTER → MATER`. That is the double-letter blank from the background section, deleted.
- **Greedy is close to optimal.** I also wrote the O(m·T²) dynamic program (not shown). On the 55 clips with at most 400 frames, greedy kept 4,530 frames and the DP kept 4,527.
- **The certificate works, and it is conservative.** At budget 0.05 no decision would actually have flipped. With a deliberately loose budget of 1.0, 8 decisions would have flipped, and all 8 were among the 1,427 queries sent to fallback. For every query at every budget I tried (0.01, 0.05, 0.25, 1.0), `|P − P_S|` stayed at least 0.0067 below `d`, so the bound holds but is not tight.
- **I checked the math by brute force (script not shown).** On 200 random tiny inputs, I enumerated every path and solved the optimal transport problem exactly as a linear program. `W1_edit` matched `E|Y| − E|Y_S|` to within 4.4 × 10⁻⁷, which is solver tolerance. The keyword recursion matched path enumeration to within 2 × 10⁻¹⁵.

This is a sanity check on 73 clips, a 34-word list I chose, and a later model revision than the paper's, not a replication. I did not time anything: pure-Python keyword search says little about a C++ decoder.

## Trade-offs and when to use it

- **It needs repeated queries.** Selection has a cost: in the paper, pruning was slower (0.87×) when all keywords arrived in one batch, and it did not help a single recognition pass. Good fits are searching stored recordings for new lists of names, many hotwords on the same audio, or OCR against several lexicons.
- **Selection is offline.** The algorithms need the full posterior sequence. Streaming selection with limited lookahead is listed as an open problem.
- **Fallback needs the original posteriors.** Keep them, or recompute the encoder, for queries that fail the test.
- **The guarantee is relative to the full model, not to the truth.** In the paper, the full-frame model found only 23.15% of labeled Speech Commands targets at threshold 0.90, and certification faithfully keeps those misses too.
- **Beam search with an external LM is not certified.** The paper's LM results are empirical only.
- **Rare lexicons need extra care.** When the lexicon's total mass is tiny, use the normalized bound and frame restoration, not just `2d`.

## Takeaways

- For CTC, the distortion caused by deleting frames has an exact, cheap formula: **the expected number of characters you lose**. You can score any pruning rule with it, including your own heuristics.
- Backward greedy deletion under a budget of 0.05 removed about 50–70% of frames in the paper, and 61% in my CPU run, while staying within a few frames of the optimum.
- One number, `d`, then certifies every threshold decision whose compressed probability is more than `d` from the threshold. The rest fall back to full frames, so final decisions never differ from full decoding.
- Never prune "obvious" blanks without measuring: the blank between two identical letters is the one you can't lose.

## References

- Kang Liu, Suyan Li. *Certified Frame Pruning for CTC-Based Speech and Text Recognition.* arXiv:2612.18572v1, Dec 11, 2026. https://arxiv.org/abs/2612.18572
- Graves, Fernández, Gomez, Schmidhuber. *Connectionist Temporal Classification: Labelling Unsegmented Sequence Data with Recurrent Neural Networks.* ICML 2006. https://www.cs.toronto.edu/~graves/icml_2006.pdf
- Jung, Kwon, Seo, Seo. *Blank Collapse: Compressing CTC emission for the faster decoding.* arXiv:2210.17017. https://arxiv.org/abs/2210.17017
- Baevski, Zhou, Mohamed, Auli. *wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations.* arXiv:2006.11477. https://arxiv.org/abs/2006.11477
- Xenova/wav2vec2-base-960h (quantized ONNX checkpoint). https://huggingface.co/Xenova/wav2vec2-base-960h
- hf-internal-testing/librispeech_asr_dummy (dataset). https://huggingface.co/datasets/hf-internal-testing/librispeech_asr_dummy
