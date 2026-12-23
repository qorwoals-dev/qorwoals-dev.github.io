---
title: "Hugging Face tokenizers 1.0: the compile() API, what it drops, and the fold tables that skip BPE"
tags: [ml, tokenizers, data-pipelines, llm-inference]
---

Tokenization sits in front of every training and inference job, and in most Python stacks it is done by Hugging Face's `tokenizers` library. On December 15, 2026 (UTC), version 1.0.0 landed on PyPI, and the announcement post the next day promises a lot: up to 50× faster than 0.23, a native library about half the size, and the same token ids as 0.23 in 99.99% of encodes.

Two things matter if you maintain a data pipeline or a serving stack. First, 1.0 is not a drop-in upgrade. The Python API was redesigned, and some features that data pipelines rely on, such as offsets and training, are not in 1.0 yet. Second, much of the speed comes from a simple idea about BPE that you can check in about fifty lines of Python. This post covers both. I ran the migration on CPU, compared ids against 0.23.3, and reproduced one of the post's headline numbers about the BPE shortcut exactly.

## Background: what a tokenizer does per call

A `tokenizer.json` describes a pipeline. A normalizer cleans the text. Added tokens (special tokens such as `<|endoftext|>`) are matched first. A pre-tokenizer splits the remaining text into "pre-tokens", usually with a regex like GPT-2's `'s|'t|... ?\p{L}+| ?\p{N}+|...`. The model then encodes each pre-token separately. For byte-level BPE (GPT-2, Llama 3, Qwen and most current LLMs), that means splitting the pre-token into bytes and repeatedly merging the adjacent pair with the lowest merge rank until no listed merge applies. A post-processor adds template tokens such as `[CLS]`.

In 0.x, one `Tokenizer` object held that configuration and also did the encoding. It returned an `Encoding` full of alignment data: tokens, offsets, word ids, overflow windows. That richness made it the reference implementation, and it also meant every call paid for regex matching, hash-map lookups and allocations.

## What changed in the API

The migration guide calls 1.0 "a ground-up redesign". The most visible change is that the editable configuration and the encoder are now two objects. `Tokenizer` loads and edits a `tokenizer.json`, and `tokenizer.compile()` builds a read-only `CompiledTokenizer` that does `encode`, `encode_batch`, `tokenize`, `decode`, `decode_tokens` and `decode_stream`. If you edit the `Tokenizer` after compiling, you have to call `compile()` again.

```python
# tokenizers 1.0.0: load, compile, encode
import json
import tokenizers
from tokenizers import Tokenizer

tok = Tokenizer.from_file("gpt2-tokenizer.json")   # editable configuration
print(tokenizers.__version__, json.loads(tok.to_str())["version"],
      type(tok.pre_tokenizer).__name__)

compiled = tok.compile()                           # read-only, encodes/decodes
enc = compiled.encode("Hello, world!")
print(enc.ids, compiled.tokenize("Hello, world!"))
print("offsets:", hasattr(enc, "offsets"), "| train:", hasattr(tok, "train"))
```

```text
1.0.0 2.0 Split
[15496, 11, 995, 0] ['Hello', ',', 'Ġworld', '!']
offsets: False | train: False
```

The first line shows a quieter change. GPT-2's `tokenizer.json` is a format 1.0 file with a `ByteLevel` pre-tokenizer. v1 upgrades it in memory to its canonical 2.0 format. There, `ByteLevel` becomes a plain regex `Split`, and byte-level encoding becomes a property of the BPE model (`byte_level=True`). The guide lists the other conversions: `Metaspace` is split into a piece normalizer plus a `Split`, and `BertProcessing`, `RobertaProcessing` and `Sequence` post-processors become `TemplateProcessing`.

Other breaking changes from the migration guide:

- `Encoding` has only `ids`, `type_ids` and `attention_mask`, plus `*_dlpack` exports for PyTorch, NumPy and JAX. For token strings, call `compiled.tokenize(text)`.
- A pair is one tuple: `compiled.encode((a, b))`, not `encode(a, b)`. `is_pretokenized`, `decode_batch`, `num_special_tokens_to_add` and `from_buffer` are gone.
- `enable_padding()` and `enable_truncation()` are replaced by `Padding` and `Truncation` objects. You set them on the `Tokenizer` before compiling or pass them per call.
- `TOKENIZERS_PARALLELISM` is no longer read. Use `tokenizers.set_max_threads()`.
- `DecodeStream` is bound to a compiled tokenizer, so `step()` takes only the next id.

The roadmap page lists what is not in 1.0 at all. Offsets and alignment (`offsets`, `word_ids`, `sequence_ids`, `char_to_token`) are planned; until then the advice is to stay on 0.23 when you need to map tokens back to text. The same goes for truncation with stride and the overflowing windows it produces, and for training (`tokenizers.trainers`, `Tokenizer.train`). The suggested workaround for training is to train with 0.23 and load the saved file in 1.0. For BPE dropout and Unigram sampling, it is "not decided" whether they will come back, and a `tokenizer.json` with dropout above 0 fails to load.

The ecosystem has not caught up yet either. The announcement says transformers still uses 0.23 because it needs some of the missing features. I checked what that means in practice. transformers 5.27.1, the latest release on PyPI when I checked, declares `tokenizers<0.24.0,>=0.23.1`. In a fresh virtual environment, `pip install -U tokenizers` still installed 1.0.0 and only printed a resolver warning about the conflict. After that, `import transformers` failed with an `ImportError` from its version check. If your environment includes transformers, pin `tokenizers<0.24` until transformers supports 1.0, and use a separate environment for 1.0.

## How it gets fast: fold tables, a word cache, and the merge loop

The announcement's deep dive lists seven optimizations. They include a SIMD pre-tokenizer called bitcannon, which applies the GPT-2, cl100k, o200k, Tekken and Kimi K2 split patterns as boolean algebra over 64-byte bitstreams instead of running a regex engine. Vocabulary lookups use PtrHash perfect hashing, and the encode hot path does no heap allocations. The idea that is easiest to reason about sits in front of BPE. Each pre-token tries three paths, cheapest first:

1. **Fold.** At load time, v1 runs the merge loop once on the text of every vocabulary entry. If an entry merges back into exactly itself, it is marked foldable. At encode time, a pre-token whose text equals a foldable entry is emitted directly as that id, with no merging.
2. **Word cache.** Each thread keeps a cache of the last 65,536 pre-tokens it merged, laid out like a Swiss table.
3. **Merge loop.** Everything else runs BPE. In the 1.0.0 source, a simple rescanning loop handles words of up to 24 bytes when the first content byte is ASCII and up to 8 bytes otherwise; longer words go to a priority queue. The post's benchmark explains the choice: the loop is 4% to 19% faster up to 12 bytes, and the queue is 1.6× faster at 28 bytes and 3× at 51.

The post says that for GPT-2, "49,912 of its 50,257 tokens are foldable", and that on English text 9 pre-tokens in 10 fold and only 3% reach the merge loop. Both claims can be checked without the library. The exact rule is in `BpeModel::prove_fold` in the 1.0.0 source. An entry is foldable if its bytes are valid UTF-8, because a pre-token is always a string slice, and merging its own text gives back exactly that entry. Single-byte entries are trivially foldable. The script below applies that rule with a textbook BPE, then sends the pre-tokens of *Pride and Prejudice* (Project Gutenberg #1342) through the three paths. Before relying on it, I checked that this BPE plus GPT-2's regex reproduces tokenizers 0.23.3's ids on all 11,883 non-empty lines of the book.

```bash
curl -L -o gpt2-tokenizer.json https://huggingface.co/openai-community/gpt2/resolve/main/tokenizer.json
curl -L -o pg1342.txt https://www.gutenberg.org/cache/epub/1342/pg1342.txt
```

```python
# Usage: python fold_paths.py tokenizer.json text.txt   (GPT-2 style byte-level BPE)
# 1) Which vocabulary entries can tokenizers v1 "fold", i.e. emit without BPE?
#    Rule from BpeModel::prove_fold in 1.0.0: the entry's bytes are valid UTF-8,
#    and the merge loop run on its own text returns exactly that entry.
# 2) Which path would each pre-token of a text take: fold, word cache, or merge?
import json, sys
import regex  # pip install regex (needed for \p{L} in the GPT-2 pattern)

tj = json.load(open(sys.argv[1], encoding="utf-8"))
vocab = tj["model"]["vocab"]
ranks = {tuple(m.split(" ")): r for r, m in enumerate(tj["model"]["merges"])}

# GPT-2's printable stand-in character for each byte (bytes_to_unicode)
bs = list(range(33, 127)) + list(range(161, 173)) + list(range(174, 256))
cs, n = bs[:], 0
for b in range(256):
    if b not in bs:
        bs.append(b); cs.append(256 + n); n += 1
byte_to_char = {b: chr(c) for b, c in zip(bs, cs)}
char_to_byte = {c: b for b, c in byte_to_char.items()}

def bpe(word):
    """Textbook BPE: repeatedly merge the lowest-rank adjacent pair."""
    syms = list(word)
    while len(syms) > 1:
        rank, i = min((ranks.get(p, 1 << 30), i)
                      for i, p in enumerate(zip(syms, syms[1:])))
        if rank == 1 << 30:
            break
        syms[i:i + 2] = [syms[i] + syms[i + 1]]
    return syms

def is_utf8(tok):
    try:
        bytes(char_to_byte[c] for c in tok).decode("utf-8")
        return True
    except (KeyError, UnicodeDecodeError):
        return False

utf8 = {t for t in vocab if is_utf8(t)}
fold = {t for t in utf8 if len(t) == 1 or bpe(t) == [t]}
print(f"vocab {len(vocab):,} | valid UTF-8 {len(utf8):,} | foldable {len(fold):,}")

# GPT-2's pre-tokenization regex
pattern = regex.compile(r"""'s|'t|'re|'ve|'m|'ll|'d| ?\p{L}+| ?\p{N}+"""
                        r"""| ?[^\s\p{L}\p{N}]+|\s+(?!\S)|\s+""")
text = open(sys.argv[2], encoding="utf-8").read()
seen, paths = set(), {"fold": 0, "cache": 0, "merge": 0}
for piece in pattern.findall(text):
    word = "".join(byte_to_char[b] for b in piece.encode("utf-8"))
    if word in fold:
        paths["fold"] += 1
    elif word in seen:          # assumes the 65,536-entry cache never evicts
        paths["cache"] += 1
    else:
        seen.add(word)
        paths["merge"] += 1
total = sum(paths.values())
print(f"{total:,} pre-tokens: " + ", ".join(
    f"{k} {v / total:.1%}" for k, v in paths.items()))
```

```text
vocab 50,257 | valid UTF-8 49,913 | foldable 49,912
170,737 pre-tokens: fold 91.3%, cache 6.4%, merge 2.3%
```

The count matches the announcement exactly. The 345 entries that cannot fold are the 344 byte sequences that aren't valid UTF-8 on their own (such as lone continuation bytes, which GPT-2 shows as `¡`, `¢`, …) plus `<|endoftext|>`, whose text BPE splits into several pieces. Every other GPT-2 token is reachable as a whole word. On the novel, 91.3% of pre-tokens fold and 2.3% reach the merge loop, in line with the post's "9 in 10" and "3%". The cache column assumes nothing is evicted, which is safe here: only 3,908 distinct words ever reach the merge loop, far below the 65,536-entry capacity. The post reports that Chinese and Russian text behave very differently, with 16% to 54% of pre-tokens needing the merge loop. The speedup on non-English text therefore depends more on the cache and the merge engine than on folding.

## Checking parity and speed on your own data

The 99.99% figure comes from a large survey: 3,611 distinct tokenizers from the 50,000 most downloaded Hub models, run over FineWeb documents and chat conversations against 0.23.3. Differences were concentrated in rare scripts with BERT-style tokenizers, and come from updated punctuation and Unicode tables. That is reassuring, but your corpus is the one that matters. The script below runs unchanged under both versions, so you can install each in its own virtual environment and diff the ids:

```python
# Usage: python dump_ids.py TOKENIZER_JSON TEXT_FILE OUT_JSON
# Works with tokenizers 0.23 and 1.0. Encodes every non-empty line on one
# thread, saves the ids, and prints throughput for the first pass (fresh
# tokenizer) and the best of five later passes.
import json, sys, time
import tokenizers
from tokenizers import Tokenizer

tok_path, text_path, out_path = sys.argv[1:4]
lines = [l for l in open(text_path, encoding="utf-8").read().splitlines() if l.strip()]
nbytes = sum(len(l.encode("utf-8")) for l in lines)
tok = Tokenizer.from_file(tok_path)

if tokenizers.__version__.startswith("0."):
    encode = lambda s: tok.encode(s, add_special_tokens=False).ids
else:
    tokenizers.set_max_threads(1)
    compiled = tok.compile()
    encode = lambda s: compiled.encode(s, add_special_tokens=False).ids

def one_pass():
    t0 = time.perf_counter()
    ids = [encode(l) for l in lines]
    return ids, time.perf_counter() - t0

ids, first = one_pass()
warm = min(one_pass()[1] for _ in range(5))
json.dump(ids, open(out_path, "w"))
print(f"{tokenizers.__version__}: {sum(map(len, ids)):,} tokens, "
      f"first pass {nbytes / first / 1e6:.1f} MB/s, warm {nbytes / warm / 1e6:.1f} MB/s")
```

```python
# Usage: python compare.py OLD.json NEW.json
import json, sys
old, new = (json.load(open(p)) for p in sys.argv[1:3])
diff = [i for i, (a, b) in enumerate(zip(old, new)) if a != b]
print(f"{len(old):,} lines, {len(diff)} with different ids")
```

```text
0.23.3: 181,730 tokens, first pass 3.0 MB/s, warm 3.6 MB/s
1.0.0: 181,730 tokens, first pass 43.0 MB/s, warm 56.3 MB/s
11,883 lines, 0 with different ids
```

This ran on a 2-core Intel Xeon VM at 2.30 GHz with Python 3.13.18, calling `encode` once per line from Python, so per-call overhead is included. Repeated runs stayed within a few percent. On this setup, 1.0 was about 14× faster on a cold first pass and 15× with a warm cache. That is less than the post's "up to 50×", which was measured with the Rust benchmark tool tokbench on an AMD EPYC 7R13 and varies by language and tokenizer, but it is the same order of improvement. I also ran Qwen/Qwen3-0.6B and google-bert/bert-base-multilingual-cased on the same book and on the Thai and Korean Wikipedia articles about each language. All nine tokenizer/text combinations produced identical ids in both versions. The installed native library also shrank, from 11.3 MB to 5.2 MB on Linux x86-64, which matches the post's "2.1× smaller".

## Trade-offs and when to upgrade

Upgrade now if your workload is encode or decode only: batch tokenization for pretraining data, serving-side prompt encoding, or edge and browser deployments. 1.0 also ships Node.js and WebAssembly bindings, and the post says the `tokenizers-wasm` package is under 2 MB unpacked. Diff the ids on a sample of your own data first, as above, especially if you use BERT-style tokenizers on non-Latin scripts.

Wait if you need offsets for NER, span extraction or highlighting, stride-based windowing for long documents, tokenizer training, BPE dropout, or anything that imports transformers. Upgrading is also a code migration, not just a version bump: `compile()`, tuple pairs, `Padding` and `Truncation` objects, and `set_max_threads` instead of the environment variable.

There are performance caveats too. Parallelism changed shape: per the post, a single long string with no special tokens in it is one task on one thread, because cutting only at special tokens guarantees the same ids. Small inputs (a batch under 8 KiB or a string under 16 KiB) also stay on one thread. A process forked after the thread pool starts encodes on a single thread. If you used to rely on `encode` of one huge document being parallel, split it yourself or use `encode_batch`.

## Takeaways

- tokenizers 1.0.0 (PyPI, December 15, 2026; Python 3.11+) splits the API into an editable `Tokenizer` and a read-only `CompiledTokenizer`, and `Encoding` now carries only ids, type ids and the attention mask.
- Offsets, stride windows and training are planned but not in 1.0. transformers 5.27.1 still requires `tokenizers<0.24`, and its import fails if 1.0 is installed.
- The main BPE shortcut is simple: 49,912 of GPT-2's 50,257 entries merge back into themselves, so a pre-token equal to one of them never runs BPE. On an English novel that covers 91% of pre-tokens.
- On my CPU run, ids were identical to 0.23.3 across three tokenizers and three scripts, and encoding was about 14–15× faster from Python. Check parity and speed on your own data before you switch.

## References

- https://huggingface.co/blog/tokenizers-v1-release — announcement and technical deep dive (December 16, 2026)
- https://huggingface.co/docs/tokenizers/main/en/migration — Migrating to Tokenizers v1
- https://huggingface.co/docs/tokenizers/main/en/roadmap — features not in v1 and workarounds
- https://huggingface.co/docs/tokenizers/main/en/getting-started/python — Python quickstart
- https://pypi.org/project/tokenizers/1.0.0/ — release files and the 1.0.0 source distribution (`tk-encode/src/models/bpe/model.rs`)
- https://pypi.org/project/transformers/5.27.1/ — dependency pin on tokenizers
- https://huggingface.co/openai-community/gpt2 — GPT-2 `tokenizer.json`
- https://www.gutenberg.org/ebooks/1342 — Pride and Prejudice, test text
- https://th.wikipedia.org/wiki/ภาษาไทย and https://ko.wikipedia.org/wiki/한국어 — extra test texts for the parity check
