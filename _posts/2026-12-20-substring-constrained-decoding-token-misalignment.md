---
title: "Copying verbatim from the prompt: why substring-constrained decoding must work on bytes, not tokens"
tags: [ml, llm, constrained-decoding, tokenization]
---

Ask a language model to "copy the answer exactly from the passage" and it will often paraphrase anyway: it changes the case, normalizes a name, or drops an inflection. Constrained decoding looks like the obvious fix. At every step, mask every token that would make the output stop being a substring of the passage, and the copy is guaranteed by construction.

A paper from December 17, 2026 shows that the obvious way to build that mask is quietly broken. [Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding](https://arxiv.org/abs/2612.28536) by Martin Docekal, Martin Fajcik and Pavel Smrz (Brno University of Technology) measures what happens when the constraint is built on the passage's *own token sequence*, as earlier substring-constrained methods do. On SQuAD, averaged over six models with greedy decoding, exact match falls from 47.4 to 15.2. Building the same constraint on *bytes* brings it to 48.6.

This post explains why, rebuilds both constraints in Python, reproduces the paper's key diagnostic number exactly, and runs a small CPU experiment with Qwen2.5-0.5B-Instruct. Numbers attributed to the paper are quoted from it; the rest are from my runs.

## Background: substrings, automata and tokens

The set of all substrings of a text `c` is a regular language. A regular expression for it grows quadratically with the text, but there is a much better structure: the **suffix automaton** (Blumer et al., 1985). It is the smallest deterministic automaton that accepts exactly the substrings of `c`. It has at most `2n − 1` states for a text of length `n` and can be built online in O(n) time. Every path from the start state spells a substring, and every substring is such a path.

The approach the paper calls traditional tokenizes the source once into its canonical sequence `t_c` and lets the model emit only contiguous runs of `t_c`. Substring-constrained retrieval and RAG methods such as SEAL, RICHES and RetroLLM do this with an FM-index over the token sequence. Concurrent work by Signé et al. (2026) uses a suffix tree over the context's tokens.

The problem is that a byte-level BPE tokenizer splits the same string differently depending on what surrounds it. Most words in running text are tokenized together with their leading space. A short answer at the start of the output has no leading space, so it is tokenized differently. In the paper's notation, the admissible set is

```text
T = { t in V* : dec(t) is a substring of c }
```

and the token-level automaton accepts only the subset of `T` that happens to be a contiguous run of `t_c`. The paper calls that gap the **token misalignment problem**, a term it credits to Beurer-Kellner et al. (2024), who addressed it for grammar constraints in general.

## Measuring the gap: 23.4 % of SQuAD answers are reachable

The paper's Table 12 counts how many SQuAD gold answers can be produced *at all* without the fix: an answer is reachable only if some occurrence of it in the context starts and ends on a token boundary of the context's tokenization. The answer is 23.4 % for each of the six models' tokenizers. On LegalBench definition extraction it is 83.8 % on average, because the defined terms are mostly in quotation marks, so they start a fresh token in the context too.

This needs no model to check. The script uses the paper's sample: SQuAD v1.1 validation, `shuffle(seed=42)`, first 2,000 questions (the same call as the authors' `squad.py`).

Setup for every script in this post: Python 3.13.18, torch 2.16.0+cpu, transformers 5.27.1, tokenizers 0.23.3, datasets 5.2.0, two CPU cores.

```python
# How many SQuAD answers can a token-level substring constraint produce at all?
# An answer is producible without the fix only if some occurrence of it in the
# context starts and ends on a token boundary of the context's own tokenization.
from datasets import load_dataset
from transformers import AutoTokenizer

tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct")
squad = load_dataset("rajpurkar/squad", split="validation")
sample = squad.shuffle(seed=42).select(range(2000))  # the paper's 2,000-question sample


def boundaries(text):
    """Byte offsets where the context's own tokenization puts a token boundary."""
    enc = tok(text, add_special_tokens=False, return_offsets_mapping=True)
    cuts = {0}
    for start, end in enc["offset_mapping"]:
        cuts.add(len(text[:start].encode()))
        cuts.add(len(text[:end].encode()))
    return cuts


def producible(answers, text):
    tb, cuts = text.encode(), boundaries(text)
    for a in answers:
        ab, i = a.encode(), tb.find(a.encode())
        while i >= 0:
            if i in cuts and i + len(ab) in cuts:
                return True
            i = tb.find(ab, i + 1)
    return False


hits = sum(producible(ex["answers"]["text"], ex["context"]) for ex in sample)
print(f"producible without the fix: {hits}/{len(sample)} = {100 * hits / len(sample):.1f}%")

# The first sampled question whose answer the token-level constraint cannot produce.
ex = next(e for e in sample if not producible(e["answers"]["text"], e["context"]))
answer, text = ex["answers"]["text"][0], ex["context"]
start = text.find(answer)
enc = tok(text, add_special_tokens=False, return_offsets_mapping=True)
near = [tok.convert_ids_to_tokens(i) for i, (s, e) in zip(enc["input_ids"], enc["offset_mapping"])
        if e > start - 6 and s < start + len(answer) + 2]
print("question:", ex["question"])
print("answer:  ", repr(answer))
print("context tokens around it:", near)
print("answer tokenized alone:  ", tok.tokenize(answer))
```

```text
producible without the fix: 468/2000 = 23.4%
question: Which artist who had a major influence on the Gothic Revival is represented in the V&A's British galleries?
answer:   'Horace Walpole'
context tokens around it: ['Ġinclude', ':', 'ĠHor', 'ace', 'ĠWal', 'pole', 'Ġ(']
answer tokenized alone:   ['Hor', 'ace', 'ĠWal', 'pole']
```

The number matches the paper's exactly. (`Ġ` is how byte-level BPE vocabularies write a leading space.) The example shows the mechanism: in the passage the name begins with the token `ĠHor`, which includes the space. A token-level constraint can emit `' Horace Walpole'` with the space, but never `'Horace Walpole'`. That is a substring of the passage, but it is not a run of the passage's tokens.

## The fix: a byte automaton compiled into token transitions

The paper's method builds the suffix automaton over the **bytes** of the source (bytes, because BPE tokens can split a UTF-8 character). It then compiles that automaton into token transitions, using a byte-level prefix tree (trie) of the vocabulary that is built once per tokenizer. From each automaton state, it walks the trie and the automaton together, one byte at a time. Whenever the bytes read so far form a complete token, it records a transition `state --token--> destination`. A token is therefore allowed exactly when its bytes continue a substring of the source, no matter where the source's own tokens split.

Algorithm 1 in the paper does this walk in topological order, carrying a frontier of `(trie node, origin state)` pairs. Appendix B proves the compile is O(n) in time and space. The suffix automaton has at most `2n − 1` states. Each origin state can produce at most one frontier entry per trie node, because the automaton is deterministic. The trie size and the 256-byte alphabet do not depend on `n`.

Byte-aware substring constraints exist elsewhere. Guidance has a dedicated substring construct that it matches on bytes at every decoding step, and Koo et al. (2024) support substrings in a general automata framework, whose cost for substrings the paper says was never analyzed. The new part here is a compile that runs once per source, before decoding, in linear time.

My version below does the same walk as a depth-first search from each state. It produces the same transitions with the same worst-case bound, but shares no work between states. The no-fix baseline is the same `SuffixAutomaton` class run over token ids instead of bytes.

```python
# Substring-constrained decoding with and without the token-misalignment fix.
# A minimal re-implementation of the idea in arXiv:2612.28536 (Docekal et al.):
#   no fix : suffix automaton over the context's own token ids
#   fix    : suffix automaton over the context's bytes, compiled into token
#            transitions with a byte trie of the vocabulary
import sys, time
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, LogitsProcessor


class SuffixAutomaton:
    """Classic online construction; accepts every substring of `seq` (bytes or token ids)."""

    def __init__(self, seq):
        self.next, self.link, self.len = [{}], [-1], [0]
        last = 0
        for c in seq:
            cur = self._new(self.len[last] + 1, {})
            p = last
            while p != -1 and c not in self.next[p]:
                self.next[p][c] = cur
                p = self.link[p]
            if p == -1:
                self.link[cur] = 0
            else:
                q = self.next[p][c]
                if self.len[p] + 1 == self.len[q]:
                    self.link[cur] = q
                else:
                    clone = self._new(self.len[p] + 1, dict(self.next[q]), self.link[q])
                    while p != -1 and self.next[p].get(c) == q:
                        self.next[p][c] = clone
                        p = self.link[p]
                    self.link[q] = self.link[cur] = clone
            last = cur

    def _new(self, length, nxt, link=0):
        self.next.append(nxt), self.link.append(link), self.len.append(length)
        return len(self.len) - 1


def bytes_to_unicode():
    """GPT-2 byte-level BPE alphabet: maps each byte to the printable char used in vocab files."""
    bs = list(range(33, 127)) + list(range(161, 173)) + list(range(174, 256))
    cs, n = bs[:], 0
    for b in range(256):
        if b not in bs:
            bs.append(b), cs.append(256 + n)
            n += 1
    return dict(zip(bs, map(chr, cs)))


def build_vocab_trie(tok):
    """Byte trie of all ordinary tokens. Node = [children: dict byte->node, token ids]."""
    char_to_byte = {c: b for b, c in bytes_to_unicode().items()}
    special = set(tok.all_special_ids) | set(tok.added_tokens_decoder)
    root = [{}, []]
    for tid in range(len(tok)):
        if tid in special:
            continue
        node = root
        for b in (char_to_byte[ch] for ch in tok.convert_ids_to_tokens(tid)):
            node = node[0].setdefault(b, [{}, []])
        node[1].append(tid)
    return root


def compile_tokens(sam, trie):
    """For every SAM state: {token id: destination state}. A token is allowed iff its
    bytes form a path in the byte automaton, wherever the source's own tokens split."""
    table = []
    for state in range(len(sam.len)):
        out, stack = {}, [(trie, state)]
        while stack:
            node, s = stack.pop()
            for b, t in sam.next[s].items():  # byte transitions of the source automaton
                child = node[0].get(b)        # ... that also continue a vocabulary token
                if child is None:
                    continue
                for tid in child[1]:          # the bytes read so far form a whole token
                    out[tid] = t
                stack.append((child, t))
        table.append(out)
    return table


class SubstringConstraint(LogitsProcessor):
    """Masks every token that has no transition from the current automaton state.
    The end-of-sequence token is always allowed, as in the paper's implementation."""

    def __init__(self, table, eos_id, prompt_len):
        self.table, self.eos_id, self.prompt_len, self.state = table, eos_id, prompt_len, 0

    def __call__(self, input_ids, scores):
        if input_ids.shape[1] > self.prompt_len:  # advance on the token chosen last step
            self.state = self.table[self.state][int(input_ids[0, -1])]
        allowed = torch.tensor(list(self.table[self.state]) + [self.eos_id])
        masked = torch.full_like(scores, float("-inf"))
        masked[:, allowed] = scores[:, allowed]
        return masked


SYSTEM = """You are a precise data extraction engine. You will be provided with a block of Context and a Question.

Your Goal: Identify the exact span of text within the Context that answers the Question.

**Instructions:**
1. Verbatim Extraction: Your answer must be an exact substring from the Context. Do not alter casing, punctuation, or spelling.
2. No Outside Knowledge: Do not use internal knowledge.
3. Zero Formatting: Output only the extracted text. Do not use quotation marks, markdown, introductory phrases, or trailing periods unless they are part of the original text span."""

if __name__ == "__main__":
    from datasets import load_dataset

    N = int(sys.argv[1]) if len(sys.argv) > 1 else 200
    MODEL = "Qwen/Qwen2.5-0.5B-Instruct"
    torch.manual_seed(0)
    tok = AutoTokenizer.from_pretrained(MODEL)
    model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).eval()
    eos = tok.convert_tokens_to_ids("<|im_end|>")
    t0 = time.time()
    trie = build_vocab_trie(tok)
    print(f"torch {torch.__version__}; vocabulary trie built in {time.time() - t0:.1f}s")

    sample = load_dataset("rajpurkar/squad", split="validation").shuffle(seed=42).select(range(N))
    em = {"plain": 0, "no fix": 0, "fix": 0}
    sub = dict.fromkeys(em, 0)
    compile_ms = {"no fix": 0.0, "fix": 0.0}
    for k, ex in enumerate(sample):
        ctx, answers = ex["context"], ex["answers"]["text"]
        msgs = [{"role": "system", "content": SYSTEM},
                {"role": "user", "content": "Please answer the question based on the context below.\n\n"
                                            f"Question: {ex['question']}\nContext: {ctx}\n"}]
        ids = tok.apply_chat_template(msgs, add_generation_prompt=True, return_tensors="pt",
                                      return_dict=True)["input_ids"]
        t0 = time.perf_counter()
        table_nofix = SuffixAutomaton(tok.encode(ctx, add_special_tokens=False)).next
        compile_ms["no fix"] += 1000 * (time.perf_counter() - t0)
        t0 = time.perf_counter()
        table_fix = compile_tokens(SuffixAutomaton(ctx.encode()), trie)
        compile_ms["fix"] += 1000 * (time.perf_counter() - t0)
        preds = {}
        for name, table in [("plain", None), ("no fix", table_nofix), ("fix", table_fix)]:
            procs = None if table is None else [SubstringConstraint(table, eos, ids.shape[1])]
            out = model.generate(ids, do_sample=False, max_new_tokens=64, eos_token_id=eos,
                                 logits_processor=procs, pad_token_id=eos)
            pred = tok.decode(out[0, ids.shape[1]:], skip_special_tokens=True)
            preds[name] = pred
            em[name] += pred in answers
            sub[name] += bool(pred) and pred in ctx
        assert preds["fix"] in ctx and preds["no fix"] in ctx  # "" is a substring too
        if k % 50 == 49:
            print(f"  ... {k + 1}/{N} done", file=sys.stderr, flush=True)
        if k < 6:
            print(f"Q: {ex['question']}\n   gold {answers[0]!r} | " +
                  " | ".join(f"{n}: {p!r}" for n, p in preds.items()))
    print(f"\n{N} SQuAD validation questions, greedy decoding, {MODEL}")
    for name in em:
        print(f"  {name:7s} EM {100 * em[name] / N:5.1f}%   substring of context {100 * sub[name] / N:5.1f}%")
    print("  mean constraint compile time per context: " +
          ", ".join(f"{n} {v / N:.1f} ms" for n, v in compile_ms.items()))
```

The prompts and the rule that end-of-sequence is always allowed are copied from the authors' SQuAD experiment. The script is my reimplementation. The authors' repository ([KNOT-FIT-BUT/extractively_guided_decoding](https://github.com/KNOT-FIT-BUT/extractively_guided_decoding), public domain) ships the real thing as a Hugging Face `LogitsProcessor`, plus speculative copying, case-insensitive matching and the tag mode described below.

Before trusting `compile_tokens`, I checked it against brute force. For 45 random prefixes `w` of three SQuAD contexts (including the empty prefix), the set of allowed tokens must equal `{t : w + bytes(t) occurs in c}`, computed by scanning the whole 151k-token vocabulary. There were 0 mismatches.

## Running it: 200 SQuAD questions on a CPU

`python egd.py 200` runs all three configurations on the first 200 questions of the same SQuAD sample: plain greedy decoding, the token-level constraint ("no fix") and the byte-level constraint ("fix"). It took roughly 50 minutes on two cores, mostly in the three `generate` calls per question. Output, with the model-loading progress bar removed:

```text
torch 2.16.0+cpu; vocabulary trie built in 2.1s
Q: In what year did Massachusetts first require children to be educated in schools?
   gold '1852' | plain: '1852' | no fix: '1852' | fix: '1852'
Q: When were stromules discovered?
   gold '1962' | plain: '1962' | no fix: '1962' | fix: '1962'
Q: Which artist who had a major influence on the Gothic Revival is represented in the V&A's British galleries?
   gold 'Horace Walpole' | plain: 'Gian Lorenzo Bernini' | no fix: 'Not only the work of British artists and craftspeople is on display, but also work produced by European artists that was purchased or commissioned by British patrons, as well as imports from Asia, including porcelain, cloth and wallpaper. Designers and artists whose work is on display in the galleries include Gian Lorenzo Bernini, Grin' | fix: 'Gian Lorenzo Bernini'
Q: In 1890, who did the university decide to team up with?
   gold 'several regional colleges and universities' | plain: 'Shimer College' | no fix: 'In the 1890s, the University of Chicago, fearful that its vast resources would injure smaller schools by drawing away good students, affiliated with several regional colleges and universities: Des Moines College, Kalamazoo College, Butler University, and Stetson University.' | fix: 'Shimer College'
Q: Who got a touchdown making the score 10-7?
   gold 'Jonathan Stewart' | plain: 'Jonathan Stewart' | no fix: '10' | fix: 'Jonathan Stewart'
Q: How many Examination Boards exist in India?
   gold '30' | plain: '30' | no fix: '30' | fix: '30'

200 SQuAD validation questions, greedy decoding, Qwen/Qwen2.5-0.5B-Instruct
  plain   EM  27.0%   substring of context  63.5%
  no fix  EM  16.0%   substring of context 100.0%
  fix     EM  28.5%   substring of context 100.0%
  mean constraint compile time per context: no fix 0.6 ms, fix 5.7 ms
```

How to read it:

- **The token-level constraint fails in the way the paper describes.** Look at the Walpole and 1890 questions. The model wants to start with a word that, in the passage, is glued to its leading space, so its usual first token is masked. Variants with the space are allowed, but even those would fail exact match. Here, the model's best allowed choice was the paragraph's first word, one of the few words in the passage without a leading space. Once there, greedy decoding keeps copying until the 64-token limit or the end of the paragraph. The paper reports the same failure on its anchor benchmark (see below). In the touchdown question, the passage has the name as `ĠJonathan ĠStewart`, so `Jonathan` cannot start the output. Qwen2.5 tokenizes digits one by one, with the space as a separate token, so the score `10` is reachable, and that is what the model copies.
- **The byte-level constraint keeps what the model wanted to say and makes it verbatim.** Exact match goes from 27.0 % (plain) to 16.0 % (no fix) and 28.5 % (fix). Every constrained output is a substring of the context, while only 63.5 % of the plain outputs are.
- **The fix does not make the model smarter.** On the Walpole question, the plain and fixed outputs agree on the wrong answer, now quoted exactly.
- **Compile cost is small for paragraphs:** 5.7 ms per SQuAD context in pure Python, against 0.6 ms for the token-level automaton.

For comparison, the paper's Qwen2.5-0.5B-Instruct row (2,000 questions, greedy, bf16 on a GPU) is 20.6 / 11.2 / 24.1 EM, with 53.2 % of plain outputs being substrings. My absolute numbers are higher, and with 200 questions the uncertainty is several points either way. Precision (fp32 on a CPU) and attention kernel also differ. The ordering is the same, and the no-fix drop is similar in size (−11.0 here, −9.4 in the paper).

## What the paper reports

All numbers in this section are the paper's, from 2,000 SQuAD questions and six instruction-tuned models (Qwen2.5-0.5B, Llama-3.2-3B, Qwen3.5-9B, GPT-OSS-20B, Olmo-3.1-32B-Instruct, Llama-3.3-70B; the two largest in 4-bit).

- **SQuAD.** Average exact match with greedy decoding: 47.4 unconstrained, 15.2 with the token-level constraint, 48.6 with the byte-level one. The +1.2 over unconstrained decoding is significant after Holm–Bonferroni correction. The gain in normalized EM (+0.4) is not, which the authors read as "reproducing the exact surface form" rather than finding better spans. Measured against unconstrained greedy decoding, the gain is largest for the smallest models: +3.5 EM for Qwen2.5-0.5B, +1.7 for Llama-3.2-3B, and 0.1–1.0 for the larger ones.
- **LegalBench definition extraction.** Misalignment barely matters here (70.6 vs 71.3 EM without and with the fix), because 83.8 % of the answers are reachable anyway. The constraint itself still adds 4.2 EM over unconstrained greedy decoding. Every output is a substring, against 89.3 % for unconstrained greedy decoding.
- **OARelatedWork-anchors** (a new benchmark: copy an anchor plus about five words on each side). Without the fix the constraint is *worse* than no constraint: 29.5 vs 32.9 Hit on paragraphs, 4.9 vs 14.2 on long texts. It starts copying at the beginning of the paragraph in 64.5 % of predictions and returns the whole paragraph in 43.0 % of the non-empty ones. With the fix: 39.8 and 22.2.
- **UniversalNER.** Standard F1 drops (53.7 → 49.0), but standard F1 silently ignores entities that cannot be located in the sentence. A strict F1 that counts them as errors rises from 43.6 to 46.5, with the largest gains in inflected languages (Croatian, Russian, Slovak), where unconstrained models tend to write the base form of a name.

## Free-form text: tags and an honest negative result

For grounded generation, the paper lets the model write freely and constrains only the spans it marks with `<ext>…</ext>`. The automaton becomes a composite: a free part that watches for the opening tag, the byte suffix automaton, and the closing tag leading back to free text (Appendix C). Misalignment hits the tags themselves, because BPE merges tag characters with their neighbours:

```python
from transformers import AutoTokenizer

tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct")
for s in ["<ext>", " <ext>", 'said <ext>"Horace', "as <ext>Horace Walpole</ext>."]:
    print(f"{s!r:34} {tok.tokenize(s)}")
```

```text
'<ext>'                            ['<', 'ext', '>']
' <ext>'                           ['Ġ<', 'ext', '>']
'said <ext>"Horace'                ['said', 'Ġ<', 'ext', '>"', 'Hor', 'ace']
'as <ext>Horace Walpole</ext>.'    ['as', 'Ġ<', 'ext', '>', 'Hor', 'ace', 'ĠWal', 'pole', '</', 'ext', '>.']
```

A token-level matcher that waits for the exact sequence `<`, `ext`, `>` never sees `>"` or `>.`. The byte-level compile handles tokens that cross the boundary between free text, tag and copied text. In a re-run on 100 examples per model, the paper found that without the fix the constraint was applied in only 13 % of responses.

The result the authors report plainly: on FACTS Grounding, the tagged method raises the grounding score from 39.0 to 51.2 (greedy, with the fix). But the same tagging prompt *without any constraint* reaches 52.8. The gain comes from asking the model to quote. Enforcing the quotes guarantees they are verbatim, at a cost of 1.6 points. On OARelatedWork the pattern is the same, and 56 % of the constrained responses contain no marked span at all.

## Cost

From the paper's Appendix O, measured single-threaded on a CPU against the `llguidance` matcher that the Guidance baseline uses:

- **Compile.** More work up front: 6.7 ms vs 3.1 ms per paragraph, 793 ms vs 50 ms for documents up to 32k characters, more than half of it in CPython's cyclic garbage collector (364 ms with it disabled).
- **Per step.** Computing a mask is 2–3× faster than with `llguidance` (28 vs 53 µs on paragraphs, 58 vs 166 µs on long documents), although the implementation is Python.
- **End to end on a GPU.** Time per output token did not measurably change (ratio 1.00). The visible cost is building the constraint before the first token, 0.86–1.36 s per long document.

Guidance, which also matches on bytes, is a strong baseline (best on LegalBench at 72.9 EM). The paper notes that it sometimes stops early: once the output may end, it replaces a forbidden choice with end-of-sequence instead of taking the best allowed token.

## Trade-offs and when to use this

- **Use it when the output must be a verbatim span:** extractive QA, quoting evidence, citing clauses, copying entity names in inflected languages. If your current implementation builds the constraint from `tokenizer.encode(source)`, it has this bug, and the 23.4 % figure shows how badly it can hurt.
- **Do not expect it to make a model smarter.** The paper's reading of SQuAD is that the gain is the exact surface form, not better spans. On grounded generation, the prompt did all the work.
- **Byte-level substrings are not character-level substrings.** The automaton accepts byte spans that start or end inside a multi-byte UTF-8 character. The paper's Appendix D gives a restriction that fixes this, but it was not used in the experiments. Four Llama-3.2-3B entity names ended mid-character.
- **Pair it with a general grammar engine when you need structure.** The paper's method is not a grammar framework. On UniversalNER it constrained only the entity names, not the CSV format.
- **Memory.** In the paper, the vocabulary structures take 148 MiB per tokenizer (median over six models), and peak memory on long documents was 100 MiB, against 28 MiB for `llguidance`.

## Takeaways

- A substring constraint built from the source's own tokens blocks most valid answers: only 23.4 % of the sampled SQuAD answers are reachable, a number I reproduced exactly with the Qwen2.5 tokenizer.
- Building the suffix automaton over bytes and compiling it through a vocabulary trie allows every tokenization of every substring, in linear time and space.
- On 200 SQuAD questions with Qwen2.5-0.5B-Instruct on a CPU, the token-level constraint cut exact match from 27.0 % to 16.0 %, and the byte-level one raised it to 28.5 %. That is the same ordering as the paper's 2,000-question results for this model.
- The paper's own grounding results are a useful caution. Asking the model to mark what it copies gave the gains. The constraint added a guarantee, not accuracy.

## References

- Docekal, Fajcik, Smrz. *Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding.* arXiv:2612.28536v1, submitted 2026-12-17. https://arxiv.org/abs/2612.28536
- Authors' code (public domain). https://github.com/KNOT-FIT-BUT/extractively_guided_decoding
- Beurer-Kellner, Fischer, Vechev. *Guiding LLMs The Right Way: Fast, Non-Invasive Constrained Generation.* arXiv:2403.06988. https://arxiv.org/abs/2403.06988
- Koo, Liu, He. *Automata-based constraints for language model decoding.* arXiv:2407.08103. https://arxiv.org/abs/2407.08103
- Blumer et al. *The smallest automaton recognizing the subwords of a text.* Theoretical Computer Science 40 (1985).
- SQuAD v1.1 on Hugging Face. https://huggingface.co/datasets/rajpurkar/squad
- Qwen2.5-0.5B-Instruct model card. https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- llguidance. https://github.com/guidance-ai/llguidance
