---
title: "문장 전체로 합성한 것과 똑같은 스트리밍 TTS: 코어 하나로 도는 4.6M 파라미터 음성 모델의 청크 마스크"
tags: [ml, tts, streaming, on-device]
english_post: /blog/chunk-masked-streaming-tts-small-multilingual-model/
---

언어 모델 뒤에 텍스트 음성 변환(TTS)을 붙이는 앱이 점점 늘고 있습니다. 모델은 사용자가 기다리는 동안 단어 하나씩 글을 쓰고, 음성은 문장이 끝나기 전에 시작되어야 합니다. 이 파이프라인이 휴대폰이나 바쁜 서버 코어 하나에서 돈다면 TTS 모델도 작아야 합니다.

2026년 12월 15일에 올라온 프리프린트 [Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters](https://arxiv.org/abs/2612.24460)(Petrović, Delibašić, Milićević, Todorović, 베오그라드 대학교와 Factory Group)는 18.5 MB짜리 모델 하나에 많은 것을 담았습니다. 8개 언어, 어느 언어든 읽을 수 있는 88개 음성, 그리고 단어 단위 스트리밍입니다. 저자들은 프로세서 코어 하나에서 실시간보다 16–69배 빠르다고 보고합니다. 이 글에서는 논문의 설계 중 하나만 깊이 봅니다. 세 단어만 받고 말하기 시작하면서도, 문장 전체를 보고 만든 것과 같은 오디오를 내는 방법입니다. 아이디어는 PyTorch 약 100줄로 충분하고, 아래에서 직접 다시 만들어 봅니다.

## 배경: 보통의 TTS 트랜스포머는 왜 스트리밍이 안 될까

이 모델은 FastSpeech 계열의 non-autoregressive 파이프라인입니다. 음소 인코더 뒤에 길이(duration) 예측기가 있습니다. 그다음 각 음소의 상태를 그 음소가 이어지는 프레임 수만큼 반복합니다. prosody 스택이 프레임마다 pitch, 유성음 여부, 에너지를 예측하고, acoustic 스택이 미분 가능한 source–filter vocoder의 제어값을 예측합니다. 신경망 업샘플링 네트워크는 없습니다. 예측된 pitch로 도는 오실레이터가 주기성을 만들고, 네트워크는 256 샘플(24 kHz에서 10.7 ms)마다 스펙트럼 포락선(causal cepstral 계수 200개)을 예측합니다.

모든 스택은 같은 블록을 씁니다. 헤드 4개에 rotary position을 쓰는 self-attention, 폭 7의 depthwise convolution, feed-forward 층으로 이루어져 있고 채널은 192개입니다. 보통의 설계라면 attention과 convolution 둘 다 문장 전체를 봅니다. 그러면 처음 세 단어에 해당하는 프레임이 나머지 문장을 알게 된 뒤에 바뀌고, 청취자가 듣는 소리가 텍스트가 어떻게 도착했느냐에 따라 달라집니다.

## 동작 원리: 단어 단위 청크, 그리고 미래는 보지 않기

논문의 해법은 **모든 attention과 모든 convolution**이 현재 단어 청크와 과거만 보게 제한하는 것입니다.

- **청크는 프레임이 아니라 단어로 나눕니다.** 추론할 때 텍스트를 세 단어씩 청크로 자릅니다. 청크는 단어의 첫 음소에서 시작하므로, 단어 뒤의 구두점과 쉼은 그 단어의 청크에 속합니다.
- **Attention 마스크.** 음소(또는 프레임)는 자기 청크와 이전 청크의 모든 위치를 볼 수 있고, 이후 위치는 볼 수 없습니다. 청크 안에서는 양방향으로 attention합니다.
- **경계가 있는 convolution.** 커널 탭이 현재 청크의 끝이나 그 뒤를 읽으려 하면 대신 0을 읽습니다. 공개된 코드에서는 `src/tiny_voca/model.py`의 `bounded_conv`입니다.
- **같은 가중치, 두 가지 모드.** 같은 파일의 `synthesize()`는 문장 전체가 주어져도 같은 청크 마스크를 적용합니다. 코드 주석에는 "A streaming model speaks a whole utterance as it would speak it in chunks of chunk_words words."라고 적혀 있습니다. 즉 "문장 전체"와 "스트리밍"은 같은 계산을 순서만 바꿔 하는 것입니다.

스트리밍 모드(`Stream` 클래스)에서는 청크마다 작은 상태를 다음으로 넘깁니다.

- 지금까지 본 모든 위치의 정규화된 입력. 청크의 attention이 이것을 key와 value로 읽습니다.
- 각 convolution 입력의 마지막 `kernel // 2`개 위치. 다음 청크의 왼쪽 탭은 실제 값을 보고, 오른쪽은 0으로 채웁니다.
- 7프레임 pitch smoothing 필터를 위한 이전 raw pitch 값 6개.
- 오실레이터 위상과 노이즈 생성기. vocoder가 멈춘 지점에서 이어서 진행합니다.

오디오는 음소보다 3프레임(`HOLD = 3`) 늦게 나옵니다. vocoder가 다음 프레임의 pitch와 합성 윈도의 절반을 필요로 하기 때문입니다.

**무작위 청크 경계로 학습하기.** 학습 중에는 각 단어 시작이 확률 `rate`로 새 청크를 엽니다. 이 확률 자체도 발화마다 0.15와 0.8 사이에서 균등하게 뽑습니다(`train.py`의 `uniform_(0.15, 0.8)`). 그래서 모델은 대략 1단어부터 7단어까지의 청크를 보게 됩니다. 논문은 이것이 스트리밍 음성 인식의 *dynamic chunk training*([Zhang et al., 2020](https://arxiv.org/abs/2012.05481))을 합성기의 모든 attention과 convolution에 적용한 것이라고 설명합니다. [CosyVoice 2](https://arxiv.org/abs/2412.10117)는 훨씬 큰 모델에서 chunk-aware 스트리밍을 씁니다.

## 논문이 보고한 결과

아래 숫자는 모두 논문에서 인용한 것이며, 제가 재현하지는 않았습니다.

- **스트리밍 vs 문장 전체.** 이어 붙인 스트리밍 오디오와 문장 전체 오디오(같은 청크 경계, 같은 길이, 같은 노이즈)의 차이는, 테스트한 두 음성에서 **신호보다 77.5 dB와 59.5 dB 낮은** 잔차였습니다. 저자들은 이 잔차를 부동소수점 연산 순서가 달라서 생긴 것으로 봅니다. 같은 설계의 이전 모델에서는 스레드 수만 다른 두 스트리밍 실행도 이미 83–87 dB 수준으로 달랐습니다.
- **지연.** 텍스트를 단어 단위로 넣을 때 첫 오디오까지 **13–32 ms의 계산**이 필요합니다(아랍어는 프런트엔드가 diacritization 모델을 돌려서 약 80 ms). 논문은 이 시간에 첫 청크를 기다리는 시간이 빠져 있다고 짚습니다. "a language model that writes ten words per second supplies the first three words after 0.3 s."
- **속도.** Xeon Platinum 8480C 코어 하나에서 실시간의 16–69배입니다(Table 8). 코어당 프로세스 하나씩 돌리면 전체 처리량은 1개일 때 39.3배, 4개일 때 142.7배, 16개일 때 383.5배입니다(Table 16).
- **스트리밍의 비용.** 저자들은 attention과 convolution이 문장 전체를 보는 모델을 처음부터 한 번 더 학습했습니다. 원어민 음성의 단어 오류율은 문장 전체 모델 2.32 %, 스트리밍 모델 2.20 %였고, 같은 문장에서의 paired 차이는 +0.12 포인트 [−0.20, 0.44]였습니다. 화자 유사도는 0.01 이내로 같았습니다. 예측 자연스러움(UTMOS)은 **문장 전체 모델이 0.19 높았습니다(3.58 대 3.39)**. 저자들은 "did not listen to the two models side by side"라고 밝힙니다.

참고로 논문의 Table 1 일부를 옮깁니다. 다른 시스템들은 문장 전체를 받아야 시작할 수 있습니다.

| System | Params (M) | Languages (of 8) | Speed (× real time) | First audio (ms) |
|---|---|---|---|---|
| 이 모델 | 4.6 | 8 | 16–69 | 13–80 |
| Piper, medium voices | ≤16 | 7 | 1.1–13 | 150–1 700 |
| MMS-TTS | 36 (언어별) | 6 | 2.0 | 1 000–2 000 |
| Kokoro | 82 | 2 (저자들이 실행할 수 있었던 두 언어) | 1.2 | 2 100 |

## 공개된 체크포인트 확인하기

코드는 [github.com/andrijaster/small_tts](https://github.com/andrijaster/small_tts)에 있고, 가중치는 v1.0 릴리스에 첨부되어 있습니다. 패키지 자체는 실행하지 않았습니다(아래 한계 참고). 대신 `torch.load(..., weights_only=True)`로 체크포인트를 열어 파라미터 수를 셌습니다. 이 옵션은 unpickler가 텐서, 기본 타입, 딕셔너리만 읽도록 제한합니다. (PyTorch 문서는 그래도 신뢰할 수 없는 데이터는 절대 로드하지 말라고 경고하므로, 버려도 되는 환경에서 실행했습니다.) Python 3.13.18, torch 2.16.0+cpu, numpy 2.5.5로 테스트했습니다.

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

합계가 논문 Table 2의 4 611 331과 정확히 같습니다. step(346 000), 청크 크기(3단어), cepstral 계수 200개도 논문 Appendix A와 일치합니다.

## 장난감 재구현: 스트리밍이 전체와 같아지는 조건, 그리고 깨지는 경우

마스크가 왜 같은 출력을 보장하는지 보려고, 무작위 가중치로 블록 4개짜리 작은 스택을 만들었습니다. 블록은 attention, 폭 7의 depthwise convolution, feed-forward 층으로 되어 있습니다. 논문 블록의 구조를 따랐지만 제가 단순화해서 직접 짠 코드입니다. rotary position, dropout, padding 마스크가 없고, 논문의 모델이 **아닙니다**. 스크립트는 세 가지 방식으로 실행합니다.

1. 청크 마스크를 쓰고 문장 전체를 한 번에;
2. 세 "단어"씩 스트리밍하면서 attention 기록과 convolution tail을 넘기기;
3. 두 가지 잘못된 버전: 같은 가중치에 마스크를 전혀 쓰지 않는 경우, 그리고 상태를 넘기지 않고 청크를 따로따로 돌리는 경우.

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

CPU 출력(Python 3.13.18, torch 2.16.0+cpu, 두 번 실행해도 동일):

```text
49 positions, chunk borders at [13, 28, 40, 49]
streamed vs chunk-masked whole :  -138.9 dB
full-context whole vs streamed :   -18.5 dB
stateless chunks vs masked     :   -16.2 dB
```

이 장난감 결과는 이렇게 읽으면 됩니다.

- **−138.9 dB**는 스트리밍 출력과 청크 마스크 전체 출력이 float32 반올림 오차를 빼면 같다는 뜻입니다. 마스크 덕분에 어떤 위치도 자기 청크 이후의 값에 의존하지 않으므로, 청크 단위로 계산해도 결과가 바뀔 수 없습니다. 논문의 잔차(신호보다 59–77 dB 낮음)가 이 장난감보다 훨씬 큰 이유는, 실제 TTS 파이프라인에는 길이, pitch 필터링, 오실레이터, STFT 영역 vocoder가 문장 전체에 걸쳐 더해져 반올림 오차가 쌓일 곳이 많기 때문입니다. 제 장난감은 오디오가 아니라 hidden state를 재므로 두 숫자를 직접 비교할 수는 없습니다.
- **−18.5 dB**는 같은 가중치에 마스크를 쓰지 않았을 때입니다. 모든 위치가 미래를 볼 수 있어서, 뒤 단어가 도착하면 첫 청크의 출력이 바뀝니다. 바로 "텍스트가 어떻게 도착했느냐에 따라 소리가 달라지는" 문제입니다.
- **−16.2 dB**는 마스크만으로는 부족하다는 것을 보여 줍니다. 과거 기록(attention의 key와 convolution의 왼쪽 탭)을 버린 청크는 다른 값을 계산합니다. 그래서 `Stream`이 상태를 들고 다닙니다.

두 번째 요소인 무작위 경계 학습은 단어마다 동전을 던지는 것뿐입니다. 아래 장난감은 학습 중에 모델이 보게 될 청크 분할을 출력합니다.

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

학습이 여러 청크 분할을 다루기 때문에, 체크포인트 하나를 나중에 어떤 청크 크기로든 돌릴 수 있습니다. 공개 모델은 세 단어를 씁니다.

## 트레이드오프와 한계

- **자연스러움에는 대가가 있습니다.** 저자들이 학습한 한 쌍의 모델에서 스트리밍은 단어 오류율이나 화자 유사도에 측정 가능한 손해를 주지 않았지만, 예측 자연스러움은 0.19 떨어졌습니다. 논문은 이 차이가 이 모델과 Piper의 UTMOS 차이보다 크다고 적습니다. 각 모델은 한 번씩만 학습했고, 둘을 귀로 비교한 사람은 없습니다.
- **실제 지연은 네트워크가 아니라 텍스트에서 옵니다.** 13–32 ms는 계산 시간일 뿐입니다. 세 단어 청크라면 여전히 LLM이 세 단어를 쓸 때까지 기다려야 합니다(초당 10단어면 0.3초). 청크를 줄이면 이 대기는 줄지만, 청크마다 쓸 수 있는 문맥도 줄어듭니다.
- **메모리는 프런트엔드가 차지합니다.** 합성기는 18.5 MB이지만, 8개 언어를 모두 말한 프로세스는 1.2–1.4 GB를 차지합니다. 거의 전부가 텍스트 프런트엔드와 사전입니다(영어만 쓰면 0.6 GB). 속도와 메모리는 서버 CPU에서만 측정했고, "not on a phone or in a browser"라고 논문에 적혀 있습니다.
- **청크마다 과거를 다시 계산합니다.** 공개된 `Attention.step`은 새 청크가 올 때마다 KV cache를 두지 않고 지금까지 본 모든 위치의 key와 value를 다시 계산합니다. 문장 길이 입력이라면 문제없습니다. 긴 글을 읽으면 비용이 커질 것으로 보이는데, 이것은 코드를 읽고 내린 제 추정이고 논문이 측정한 내용은 아닙니다.
- **라이선스.** 저장소의 `LICENSE`는 PolyForm Noncommercial 1.0.0이고(tiny-voca에서 가져온 부분은 Apache-2.0), 가중치는 비상업적 용도로만 쓸 수 있습니다. 논문 부록에는 Apache-2.0이라고 되어 있으니, 무언가를 배포하기 전에 저장소를 확인하세요.
- **검증하지 못한 것.** `voca` 패키지를 실행하거나 오디오를 합성하지는 않았습니다. 이 샌드박스에서는 패키지와 GitHub에 있는 phonemizer를 설치할 수 없었기 때문에, dB, 지연, 속도, 단어 오류율 숫자는 논문에서 인용한 것이지 재현한 것이 아닙니다. 체크포인트의 파라미터 수와 설정은 직접 확인했고, `model.py`와 `train.py`(커밋 `b9b1b9f`)의 마스킹과 스트리밍 코드는 읽어 보았습니다.

## 정리

- non-autoregressive 모델을 스트리밍하려면 위치를 섞는 **모든** 층, 즉 attention *과* convolution을 마스크해야 합니다. 문장 전체를 보는 convolution 하나만 있어도 미래 텍스트가 과거 오디오를 바꿀 수 있습니다.
- 청크는 입력이 도착하는 단위(단어)로 정하고, 오프라인 모드에서도 같은 마스크를 쓰세요. 그러면 "스트리밍"과 "전체"가 같은 함수를 순서만 바꿔 계산하는 것이 됩니다.
- 각 층에 필요한 상태(attention 기록, convolution 왼쪽 탭, 필터 tail, 오실레이터 위상, RNG)를 빠짐없이 넘기세요. 하나라도 빠지면 출력이 어긋난다는 것을 상태 없는 장난감이 보여 줍니다.
- 무작위 청크 경계로 학습하면 체크포인트 하나로 어떤 청크 크기든 쓸 수 있습니다.
- 같은지 확인할 때는 `==`가 아니라 dB 잔차를 쓰세요. 부동소수점 연산 순서만 달라도 작은 잔차가 남기 때문입니다.

## References

- Petrović, Delibašić, Milićević, Todorović. *Small Enough for One Core: Multilingual Streaming TTS with 4.6M Parameters.* arXiv:2612.24460, December 15, 2026. https://arxiv.org/abs/2612.24460
- Code, recipes and release v1.0 (weights): https://github.com/andrijaster/small_tts and https://github.com/andrijaster/small_tts/releases/tag/v1.0
- Zhang et al. *Unified Streaming and Non-streaming Two-pass End-to-end Model for Speech Recognition.* arXiv:2012.05481. https://arxiv.org/abs/2012.05481
- Du et al. *CosyVoice 2: Scalable Streaming Speech Synthesis with Large Language Models.* arXiv:2412.10117. https://arxiv.org/abs/2412.10117
- PyTorch `torch.load` (`weights_only`): https://docs.pytorch.org/docs/2.16/generated/torch.load.html
