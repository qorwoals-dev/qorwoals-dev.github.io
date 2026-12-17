---
title: "Streaming TTS that matches the whole sentence: chunk masks in a 4.6M-parameter, one-core speech model"
tags: [ml, tts, streaming, on-device]
---

More and more apps end with text-to-speech (TTS) after a language model. The model writes word by word while the user waits, and the speech should start before the sentence is finished. If this runs on a phone or on a busy server core, the TTS model also has to be small.

A preprint posted on December 15, 2026, [Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters](https://arxiv.org/abs/2612.24460) (Petrović, Delibašić, Milićević and Todorović, University of Belgrade and Factory Group), packs a lot into one 18.5 MB model: eight languages, 88 voices that can each read every language, and word-by-word streaming. The authors report 16–69 times faster than real time on one processor core. This post looks at one design choice from the paper: how the model can start speaking after three words and still produce the same audio as if it had seen the whole sentence. The idea fits in about 100 lines of PyTorch, and I rebuild it below.

## Background: why a normal TTS transformer can't stream

The model is a non-autoregressive, FastSpeech-style pipeline. A phoneme encoder is followed by a duration predictor. Each phoneme's state is then repeated for as many frames as it lasts. A prosody stack predicts pitch, voicing and energy per frame, and an acoustic stack predicts the controls of a differentiable source–filter vocoder. There is no neural upsampling network. An oscillator at the predicted pitch supplies the periodicity, and the network predicts spectral envelopes (200 causal cepstral coefficients) every 256 samples (10.7 ms at 24 kHz).

Every stack uses the same block: self-attention with four heads and rotary positions, a depthwise convolution of width 7, and a feed-forward layer, at 192 channels. In a usual design both the attention and the convolution see the whole sentence. Then the frames for the first three words change once the rest of the sentence is known, so what the listener hears depends on how the text happened to arrive.

## How it works: chunks of words, and nothing from the future

The paper's fix is to restrict **every attention and every convolution** to the current chunk of words and the past:

- **Chunks are made of words, not frames.** At inference the text is cut into chunks of three words. A chunk starts at the first phoneme of a word, so the punctuation and the pause after a word belong to that word's chunk.
- **Attention mask.** A phoneme (or frame) may attend to every position in its own chunk and in earlier chunks, and to nothing later. Inside a chunk, attention runs in both directions.
- **Bounded convolution.** A kernel tap that would read a position at or past the end of the current chunk reads zero instead. In the released code this is `bounded_conv` in `src/tiny_voca/model.py`.
- **Same weights, two modes.** `synthesize()` in that file applies the same chunk masks even when the whole sentence is available. The comment there says: "A streaming model speaks a whole utterance as it would speak it in chunks of chunk_words words." So "whole utterance" and "streamed" are the same computation done in a different order.

In streaming mode (the `Stream` class), each chunk carries a small state forward:

- the normalized inputs of everything seen so far, which the chunk's attention reads as keys and values;
- the last `kernel // 2` positions of each convolution's input, so the next chunk's left taps see real values, with zeros on the right;
- the six previous raw pitch values for the seven-frame pitch smoothing filter;
- the oscillator phase and the noise generator, so the vocoder continues where it stopped.

The audio runs three frames (`HOLD = 3`) behind the phonemes, because the vocoder needs the pitch of the next frame and half a synthesis window.

**Training with random chunk borders.** During training, every word start opens a new chunk with probability `rate`. That probability is itself drawn per utterance, uniformly between 0.15 and 0.8 (`uniform_(0.15, 0.8)` in `train.py`), so the model sees chunks from about one to about seven words. The paper notes that this is the *dynamic chunk training* of streaming speech recognition ([Zhang et al., 2020](https://arxiv.org/abs/2012.05481)) applied to every attention and convolution of a synthesizer. [CosyVoice 2](https://arxiv.org/abs/2412.10117) uses chunk-aware streaming in a much larger model.

## What the paper reports

All numbers below are quoted from the paper. I did not reproduce them.

- **Streamed vs whole.** Joined streaming audio differs from whole-utterance audio (same chunk borders, same durations, same noise) by a residual **77.5 dB and 59.5 dB below the signal** for the two voices tested. The authors attribute the residual to floating-point work done in a different order. On an earlier model, two stream runs that differed only in thread count already differed at 83–87 dB.
- **Delay.** With text fed word by word, the first audio needs **13–32 ms of computation** (about 80 ms in Arabic, whose front end runs a diacritization model). The paper points out that this excludes the wait for the first chunk: "a language model that writes ten words per second supplies the first three words after 0.3 s."
- **Speed.** 16–69× real time on one core of a Xeon Platinum 8480C (Table 8). With one process per core, total throughput is 39.3× with 1 process, 142.7× with 4 and 383.5× with 16 (Table 16).
- **Cost of streaming.** The authors trained a second model from scratch with attention and convolutions over the whole sentence. Word error with native voices was 2.32 % (whole-sentence) vs 2.20 % (streaming), a paired difference of +0.12 points [−0.20, 0.44]. Speaker similarity was the same within 0.01. Predicted naturalness (UTMOS) was **0.19 higher for the whole-sentence model, 3.58 against 3.39**. The authors say they "did not listen to the two models side by side."

For context, here is part of the paper's Table 1. The other systems need the whole sentence before they start:

| System | Params (M) | Languages (of 8) | Speed (× real time) | First audio (ms) |
|---|---|---|---|---|
| This model | 4.6 | 8 | 16–69 | 13–80 |
| Piper, medium voices | ≤16 | 7 | 1.1–13 | 150–1 700 |
| MMS-TTS | 36 (per language) | 6 | 2.0 | 1 000–2 000 |
| Kokoro | 82 | 2 (the two the authors could run) | 1.2 | 2 100 |

## Checking the released checkpoint

The code is at [github.com/andrijaster/small_tts](https://github.com/andrijaster/small_tts) and the weights are attached to its v1.0 release. I didn't run the package itself (see the limitations below). I did open the checkpoint with `torch.load(..., weights_only=True)`, which restricts the unpickler to tensors, primitive types and dictionaries, and counted its parameters. (The PyTorch docs still warn never to load untrusted data, so I did this in a throwaway environment.) Tested with Python 3.13.18, torch 2.16.0+cpu and numpy 2.5.5.

```python
# Count the parameters of the released checkpoint without running any of its code.
# weights_only=True restricts the unpickler to tensors, primitive types and dicts.
import torch

ck = torch.load("small_tts_voices.pt", map_location="cpu", weights_only=True)
sd = ck["model"]
cfg = ck["config"]
print("step:", ck["step"], "| chunk_words:", cfg["chunk_words"],
      "| channels:", cfg["channels"], "| cep_causal:", cfg["cep_causal"])
groups = {}
for name, t in sd.items():
    groups[name.split(".")[0]] = groups.get(name.split(".")[0], 0) + t.numel()
for name in ["encoder", "prosody_stack", "acoustic_stack", "vocoder"]:
    print(f"{name:15s}{groups[name]:>11,}")
print(f"{'total':15s}{sum(groups.values()):>11,}")
```

```text
step: 346000 | chunk_words: 3 | channels: 192 | cep_causal: 200
encoder          1,588,864
prosody_stack      794,624
acoustic_stack   1,985,984
vocoder             49,022
total            4,611,331
```

The total matches Table 2 of the paper (4 611 331) exactly. The step (346 000), chunk size (3 words) and 200 cepstral coefficients match the paper's Appendix A.

## A toy rebuild: stream equals whole, and what breaks it

To see why the masks give equal outputs, here is a small stack of four blocks with random weights: attention, a width-7 depthwise convolution, and a feed-forward layer. It follows the structure of the paper's block but is my own simplified code. It has no rotary positions, no dropout and no padding masks, and it is **not** the paper's model. The script runs it three ways:

1. whole utterance with chunk masks;
2. streamed, three "words" at a time, carrying attention history and a convolution tail;
3. two wrong versions: the same weights with no masks at all, and chunks run on their own with no carried state.

```python
# Toy check: a block whose attention and convolution see only "own chunk + past"
# gives the same output whether you run the whole utterance at once or feed it
# chunk by chunk with a small carried state. Random weights, not the paper's model.
import torch
import torch.nn as nn
import torch.nn.functional as F

torch.manual_seed(0)
C, HEADS, KERNEL = 64, 4, 7
HALF = KERNEL // 2


class Block(nn.Module):
    def __init__(self):
        super().__init__()
        self.norm1, self.norm2 = nn.LayerNorm(C), nn.LayerNorm(C)
        self.qkv, self.out = nn.Linear(C, 3 * C), nn.Linear(C, C)
        self.depthwise = nn.Conv1d(C, C, KERNEL, groups=C)  # padding handled by hand
        self.ff = nn.Sequential(nn.Linear(C, 4 * C), nn.GELU(), nn.Linear(4 * C, C))

    def attend(self, q_in, kv_in, mask=None):
        q = self.qkv(q_in)[..., :C]
        _, k, v = self.qkv(kv_in).chunk(3, dim=-1)
        split = lambda t: t.view(1, t.shape[1], HEADS, C // HEADS).transpose(1, 2)
        y = F.scaled_dot_product_attention(split(q), split(k), split(v), attn_mask=mask)
        return self.out(y.transpose(1, 2).reshape(1, -1, C))

    def conv(self, x):  # x already padded: [1, T + 2*HALF, C] -> [1, T, C]
        return self.depthwise(x.transpose(1, 2)).transpose(1, 2)

    def whole(self, x, end):
        """Whole utterance. end[t] = index one past the chunk of position t (None = no limit)."""
        T = x.shape[1]
        mask = None if end is None else (torch.arange(T)[None, :] < end[:, None])
        x = x + self.attend(self.norm1(x), self.norm1(x), mask)
        h = F.pad(self.norm2(x), (0, 0, HALF, HALF))            # zeros at both edges
        if end is not None:                                       # taps past the chunk end read zero
            reach = torch.arange(T)[:, None] + torch.arange(-HALF, HALF + 1)[None]
            windows = h.unfold(1, KERNEL, 1) * (reach < end[:, None])[None, :, None, :]
            y = (windows * self.depthwise.weight[:, 0][None, None]).sum(-1) + self.depthwise.bias
        else:
            y = self.conv(h)
        return x + self.ff(y)

    def step(self, x, state):
        """One chunk. state carries the normalized past (for attention) and the conv tail."""
        own = self.norm1(x)
        state["seen"] = torch.cat([state.get("seen", own[:, :0]), own], dim=1)
        x = x + self.attend(own, state["seen"])                  # chunk attends to itself + past
        h = self.norm2(x)
        before = state.get("tail", h.new_zeros(1, HALF, C))
        state["tail"] = torch.cat([before, h], dim=1)[:, -HALF:]
        y = self.conv(torch.cat([before, h, h.new_zeros(1, HALF, C)], dim=1))  # zeros on the right
        return x + self.ff(y)


def chunk_ends(word_of, words_per_chunk=3):
    """word_of[t] = word index of position t. Returns one-past-the-chunk index per position."""
    chunk = word_of // words_per_chunk
    last = {int(c): i + 1 for i, c in enumerate(chunk)}          # last position + 1 of each chunk
    return torch.tensor([last[int(c)] for c in chunk])


def residual_db(a, b):
    return 10 * torch.log10(((a - b) ** 2).sum() / (a ** 2).sum()).item()


blocks = [Block().eval() for _ in range(4)]                       # a 4-block stack
lengths = torch.randint(2, 7, (11,))                              # 11 "words" of 2..6 positions
word_of = torch.repeat_interleave(torch.arange(11), lengths)
x = torch.randn(1, len(word_of), C)
end = chunk_ends(word_of)
borders = sorted(set(end.tolist()))
print(f"{len(word_of)} positions, chunk borders at {borders}")

with torch.no_grad():
    def whole(h, end):
        for b in blocks:
            h = b.whole(h, end)
        return h

    ref = whole(x, end)                                           # chunk masks, all at once
    states, pieces, start = [{} for _ in blocks], [], 0
    for stop in borders:                                          # text arrives 3 words at a time
        h = x[:, start:stop]
        for b, st in zip(blocks, states):
            h = b.step(h, st)
        pieces.append(h)
        start = stop
    streamed = torch.cat(pieces, dim=1)
    full = whole(x, None)                                         # no chunk masks at all
    naive = torch.cat([whole(x[:, a:b], None)                     # chunks with no carried state
                       for a, b in zip([0] + borders[:-1], borders)], dim=1)

print(f"streamed vs chunk-masked whole : {residual_db(ref, streamed):7.1f} dB")
print(f"full-context whole vs streamed : {residual_db(full, streamed):7.1f} dB")
print(f"stateless chunks vs masked     : {residual_db(ref, naive):7.1f} dB")
```

Output on CPU (Python 3.13.18, torch 2.16.0+cpu; identical on a second run):

```text
49 positions, chunk borders at [13, 28, 40, 49]
streamed vs chunk-masked whole :  -138.9 dB
full-context whole vs streamed :   -18.5 dB
stateless chunks vs masked     :   -16.2 dB
```

How to read this toy result:

- **−138.9 dB** means the streamed and chunk-masked outputs are equal up to float32 rounding. The masks guarantee that no position ever depends on anything after its chunk, so computing chunk by chunk can't change the result. The paper's residual (59–77 dB below the signal) is much bigger than this toy's, because a full TTS pipeline adds durations, pitch filtering, an oscillator and an STFT-domain vocoder over a whole utterance, so rounding has more places to build up. My toy measures hidden states, not audio, so the two numbers can't be compared directly.
- **−18.5 dB** is what happens with the same weights and no masks. Every position can see the future, so the first chunk's output changes once later words arrive. This is the "audio depends on how the text arrived" problem.
- **−16.2 dB** shows that masks alone aren't enough. A chunk that drops its history (the attention keys and the convolution's left taps) computes something else. That is why `Stream` carries a state.

The second piece, training with random borders, is just a coin flip per word. This toy prints what chunkings the model would see during training:

```python
# Toy: dynamic chunk borders as described in the paper's Section 3 ("Streaming").
# Each word start (except the first) opens a new chunk with probability `rate`,
# and `rate` itself is drawn per utterance between 0.15 and 0.8.
import torch

g = torch.Generator().manual_seed(1)
words = 12
for utterance in range(4):
    rate = 0.15 + 0.65 * torch.rand(1, generator=g).item()
    opens = torch.rand(words - 1, generator=g) < rate        # one coin per word start 2..12
    sizes, size = [], 1
    for o in opens.tolist():
        if o:
            sizes.append(size)
            size = 1
        else:
            size += 1
    sizes.append(size)
    print(f"rate={rate:.2f}  words per chunk: {sizes}")
print("inference: fixed chunks of 3 words ->", [3] * (words // 3))
```

```text
rate=0.64  words per chunk: [1, 1, 2, 2, 2, 1, 1, 1, 1]
rate=0.59  words per chunk: [1, 1, 1, 1, 1, 3, 1, 1, 1, 1]
rate=0.37  words per chunk: [4, 5, 1, 1, 1]
rate=0.76  words per chunk: [1, 1, 1, 2, 2, 1, 1, 1, 1, 1]
inference: fixed chunks of 3 words -> [3, 3, 3, 3]
```

Because training covers many chunkings, one checkpoint can be run with any chunk size afterwards. The release uses three words.

## Trade-offs and limitations

- **Naturalness has a price.** In the authors' single pair of training runs, streaming cost nothing measurable in word error or speaker similarity, but predicted naturalness dropped by 0.19. The paper notes this is larger than the model's UTMOS gap to Piper. Each model was trained once, and nobody compared the two by ear.
- **The real delay is the text, not the network.** The 13–32 ms is computation only. With three-word chunks you still wait for three words from the LLM (0.3 s at ten words per second). Smaller chunks cut that wait but give each chunk less context to work with.
- **The front ends dominate memory.** The synthesizer is 18.5 MB, but a process that has spoken all eight languages holds 1.2–1.4 GB. Almost all of that is the text front ends and their dictionaries (0.6 GB with English only). Speed and memory were measured on a server CPU only, "not on a phone or in a browser."
- **Recomputing the past each chunk.** In the released `Attention.step`, each new chunk recomputes keys and values over everything seen so far instead of keeping a KV cache. That is fine for sentence-length inputs. For long-form audio I'd expect the cost to grow; this is my reading of the code, not something the paper measures.
- **Licensing.** The repository's `LICENSE` is PolyForm Noncommercial 1.0.0 (with Apache-2.0 for the parts taken from tiny-voca), and the weights are for non-commercial use. The paper's appendix says Apache-2.0, so check the repo before you ship anything.
- **What I couldn't verify.** I did not run the `voca` package or synthesize audio. In this sandbox I could not install the package and its GitHub-hosted phonemizer, so the dB, latency, speed and word-error figures are quoted from the paper, not reproduced. I did check the checkpoint's parameter count and config, and I read the masking and streaming code in `model.py` and `train.py` (commit `b9b1b9f`).

## Takeaways

- To stream a non-autoregressive model, mask **every** layer that mixes positions: attention *and* convolutions. A single full-context convolution is enough to let future text change past audio.
- Define chunks in units the input arrives in (words), and run the same masks in offline mode, so "streamed" and "whole" are the same function computed in a different order.
- Carry exactly the state each layer needs (attention history, the convolution's left taps, filter tails, oscillator phase, RNG). Leave any of it out and the outputs drift, as the stateless toy shows.
- Train with random chunk borders so that one checkpoint serves any chunk size.
- Check equality with a dB residual, not `==`, because floating-point order alone leaves a small residual.

## References

- Petrović, Delibašić, Milićević, Todorović. *Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters.* arXiv:2612.24460, December 15, 2026. https://arxiv.org/abs/2612.24460
- Code, recipes and release v1.0 (weights): https://github.com/andrijaster/small_tts and https://github.com/andrijaster/small_tts/releases/tag/v1.0
- Zhang et al. *Unified Streaming and Non-streaming Two-pass End-to-end Model for Speech Recognition.* arXiv:2012.05481. https://arxiv.org/abs/2012.05481
- Du et al. *CosyVoice 2: Scalable Streaming Speech Synthesis with Large Language Models.* arXiv:2412.10117. https://arxiv.org/abs/2412.10117
- PyTorch `torch.load` (`weights_only`): https://docs.pytorch.org/docs/2.16/generated/torch.load.html
