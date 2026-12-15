---
title: "CTC 프레임 가지치기에 인증서 붙이기: 프레임 대부분을 버려도 키워드 판정이 그대로라는 것을 증명하는 법"
tags: [ml, speech-recognition, ctc, inference]
english_post: /blog/certified-ctc-frame-pruning-keyword-search/
---

음성 인식이나 OCR 모델 중에는 텍스트를 바로 내놓지 않는 것이 많습니다. 대신 확률 표를 내놓습니다. 오디오 프레임(이미지라면 세로 열) 하나가 한 행이고, 문자 하나가 한 열이며, 여기에 특별한 **blank** 열이 하나 더 붙습니다. 이것이 **CTC**(connectionist temporal classification)입니다. 온디바이스용 작은 음성 인식기, wav2vec 2.0 계열 음성 모델, PP-OCR 같은 OCR 엔진에서 쓰입니다.

앱은 이 표에 질문을 여러 번 던지곤 합니다. 이 음성 메모에 "invoice"가 있나? "meeting"은? 연락처 이름 200개 중 하나라도 나오나? 간판에 적힌 단어는 이 50개 단어 목록 중 무엇인가? 질문 하나마다 모든 프레임을 한 번씩 훑어야 하는데, 프레임 대부분은 blank입니다. 그러니 프레임을 버리면 쉽게 빨라질 것 같습니다. 하지만 blank 프레임이라고 *아무거나* 버려도 되는 것은 아니고, 지금까지의 국소적인 가지치기 규칙으로는 삭제 때문에 답이 얼마나 바뀌었는지 알 수 없습니다.

2026년 12월 11일 arXiv에 올라온 논문 [Certified Frame Pruning for CTC-Based Speech and Text Recognition](https://arxiv.org/abs/2612.18572)(Kang Liu, 시안교통대학교; Suyan Li, 싱가포르 국립대학교)은 이 질문에 정확한 답을 줍니다. 그리고 그 답을 이용해 어떤 키워드 판정과 어휘(lexicon) 판정이 바뀌지 않는다고 *인증(certify)*할 수 있는지도 보여 줍니다. 이 글에서는 아이디어를 설명하고, NumPy 60줄 남짓으로 직접 구현한 뒤, 양자화된 wav2vec 2.0 모델로 CPU에서 돌려 봅니다. 논문의 수치는 PDF(v1)에서 인용했고, 제가 잰 수치는 따로 표시했습니다.

## 배경: 2분 만에 보는 CTC

프레임 `t`에서 인코더는 알파벳과 blank(⊥로 씁니다)에 대한 분포 `p_t`를 내놓습니다. CTC는 입력이 주어졌을 때 프레임들이 서로 독립이라고 봅니다. *경로(path)*는 프레임마다 기호를 하나씩 고른 것이고, **collapse** 함수가 경로를 텍스트로 바꿉니다. 먼저 이웃한 같은 기호를 하나로 합치고, 그다음 blank를 지웁니다. 그래서 `H H ⊥ E L ⊥ L O`는 `HELLO`가 됩니다.

여기서 두 번째 `⊥`가 중요합니다. 이것이 없으면 두 `L`이 하나로 합쳐집니다. "blank 프레임만 지우면 된다"는 생각이 위험한 이유가 이것입니다. 같은 글자 두 개 사이의 blank는 정보를 담고 있습니다. [Blank Collapse](https://arxiv.org/abs/2210.17017) 같은 기존 방법은 *greedy*(가장 그럴듯한) 전사 결과가 바뀌지 않도록 국소 규칙으로 프레임을 지웁니다. 그런데 삭제가 greedy 전사는 그대로 두면서도 다른 전사들 사이의 확률을 옮길 수 있고, 키워드 검색은 그 모든 전사의 확률을 더합니다.

논문의 작은 예를 보겠습니다. 프레임이 세 개 있습니다. 1번과 3번 프레임은 항상 `A`를 냅니다. 2번 프레임은 확률 0.9로 `A`, 0.1로 blank를 냅니다. 전체 시퀀스에서는 blank가 두 A를 갈라놓을 때 확률 0.1로 `AA`가 나오고, 나머지 경우에는 `A`가 나옵니다. 2번 프레임을 지우면 항상 `A`입니다. 가장 그럴듯한 전사는 그대로지만 `P(AA)`가 0.1 줄었고, 전사 길이의 기댓값도 0.1글자 줄었습니다.

## 동작 원리

### 1. 왜곡은 정확히 "잃어버린 길이의 기댓값"이다

문자열 위의 두 *분포*가 얼마나 다른지 재기 위해, 논문은 **edit Wasserstein-1 거리**를 씁니다. 전체 분포에서 뽑은 샘플과 압축된 분포에서 뽑은 샘플을 짝짓는 모든 방법 중에서, 편집 거리의 기댓값이 가장 작은 값입니다.

핵심은 짝짓기(coupling) 하나입니다. 전체 경로를 한 번 뽑은 다음, 같은 샘플에서 남긴 프레임만 읽습니다. 그러면 압축된 전사는 항상 전체 전사의 **부분 수열(subsequence)**이 됩니다. 남긴 프레임 중 run을 시작하는 프레임은 전체 경로에서도 어떤 run 안에 있습니다. 그리고 남긴 run 두 개가 같은 라벨이면, 둘을 갈라놓는 프레임이 전체 경로에서도 둘을 갈라놓습니다. 그래서 한쪽을 다른 쪽으로 바꾸는 비용은 정확히 `|Y| − |Y_S|`번의 삭제입니다. 편집 한 번은 문자열을 최대 한 글자만 줄이므로 이보다 나은 짝짓기는 없습니다. 이것이 **정리 1(Theorem 1)**입니다.

```text
W1_edit(P, P_S) = E|Y| − E|Y_S|
```

길이의 기댓값은 계산이 쉽습니다. 프레임 `j`가 새 기호를 시작하는 경우는 정확히, `j`가 blank가 아닌 `a`를 내고 직전에 남긴 프레임 `i`가 같은 `a`를 내지 않았을 때입니다.

```text
r(i, j) = Σ_a p_j(a) · (1 − p_i(a))            (sum over non-blank symbols)
d(S)    = Σ_t r(t−1, t)  −  Σ_h r(s_{h−1}, s_h)  (full minus retained, virtual blank frame at 0)
```

즉 남긴 프레임 집합 `S`가 **무엇이든**, 어떤 규칙으로 골랐든, 정확한 왜곡 `d(S)`를 O(T·|A|) 시간에 구할 수 있습니다.

### 2. 예산 안에서 프레임 고르기

예산 `ε`를 정하고(논문은 입력마다 기대 글자 수 0.05를 씁니다), `d(S) ≤ ε`를 만족하는 가장 작은 `S`를 찾습니다. `d(S)`는 연속으로 남긴 프레임 사이의 "점프 비용"의 합이므로, 이 문제는 최단 경로 문제가 됩니다. 점프 비용을 준비하는 데 O(T²·|A|), 그다음 동적 계획법(DP)이 O((m*+1)·T²) 시간에 진짜 최솟값을 찾습니다.

더 빠른 방법은 **backward greedy deletion**(Algorithm 1)입니다. 모든 프레임에서 출발해, 지웠을 때 왜곡이 가장 적게 늘어나는 프레임을 하나씩 지웁니다.

```text
Δ_j = r(i, j) + r(j, k) − r(i, k)     (i, k = current neighbours of j)
```

다음 삭제가 예산을 넘으면 멈춥니다. `j`를 지우면 비용이 바뀌는 것은 양옆 이웃 두 개뿐이라서, 연결 리스트와 힙을 쓰면 O(T·|A| + T log T) 시간이면 됩니다. 다만 greedy가 항상 최적은 아닙니다. 논문의 그림 3에는 `A`를 낼 확률이 각각 0.2, 0, 0.8, 0.5인 프레임 네 개가 있고 예산은 0.22입니다. greedy는 먼저 4번 프레임을 지우고(비용 0.10) 프레임 세 개에서 더 나아가지 못합니다. 반대로 1번 프레임을 먼저 지우면(비용 0.20) 2번 프레임이 맨 앞의 blank가 되어 공짜로 지울 수 있고, 프레임 두 개만 남습니다.

### 3. 판정 인증하기

total variation 거리가 `d` 이하이므로(Corollary 1), *어떤* 사건의 확률도 최대 `d`까지만 바뀝니다. 여기서 값싼 검사 두 가지가 나옵니다.

- **키워드 임계값.** `P(word) ≥ τ`일 때 키워드를 검출한다고 합시다. `|P_S(word) − τ| > d`이면 압축된 판정이 전체 판정과 같다는 것이 보장됩니다(식 11). 검사를 통과하지 못하면 그 질의 하나만 전체 프레임으로 다시 계산합니다.
- **어휘 1등 단어.** 압축된 점수의 1등과 2등 차이가 `2d`보다 크면, 전체 프레임에서도 1등은 같습니다(식 12). 이 검사는 어휘 목록이 압축 *후에* 주어져도 쓸 수 있습니다.

함정이 하나 있습니다. IIIT5K의 한 단어 이미지에서 모델은 50단어 어휘 전체에 겨우 5.29 × 10⁻⁵의 확률만 줍니다. 프레임을 13개에서 8개로 줄이면 greedy 전사는 `GWALIA`로 그대로인데, 어휘 1등은 `GWALIAB`에서 `BALL`로 바뀝니다. 어휘 전체의 확률이 이렇게 작으면 아주 작은 절대적 변화로도 순위가 뒤집힙니다. 이런 경우를 위해 논문은 *정규화된* 어휘 분포에 대한 경계(Theorem 3)를 추가하고, 검사를 통과할 때까지 지웠던 프레임을 역순으로 되살립니다. blank 확률이 97.8%인 13번 프레임 하나만 되살려도 `GWALIAB`가 1등으로 돌아옵니다.

## 논문이 보고한 결과

아래 수치는 모두 논문에서 가져왔습니다(예산 0.05).

- **지운 프레임 비율**(표 1): backward greedy는 여섯 가지 설정에서 프레임의 51.15%–69.42%를 지웠고, 정확한 DP와의 차이는 0.02%p 이내였습니다. 양자화된 wav2vec 2.0 인코더로 LibriSpeech test-clean 부분집합을 썼을 때 greedy 65.96%, DP 65.97%였고, 보정한 Blank Collapse는 38.65%였습니다.
- **키워드 검출**(표 2, 임계값 0.90): 질의는 75,864개였습니다. 그중 298개(0.39%)가 인증을 통과하지 못해 전체 프레임으로 돌아갔습니다. 이 298개 안에 가지치기 때문에 뒤집혔을 판정 61개가 모두 들어 있었으므로, 남은 뒤집힘은 없었습니다.
- **어휘 인식**(표 3): IIIT5K에서 가지치기로 1등 단어가 3개 바뀌었습니다. 이미지 30장에서 프레임 91개를 되살리자 모든 1등 단어가 인증되었고, 그래도 프레임의 63.61%는 지운 상태였습니다.
- **속도**(6.4절): 질문을 많이 던질 때만 이득입니다. 키워드 107개를 1, 4, 8개 묶음으로 나눠 보냈을 때, 프레임 선택 시간까지 포함한 중앙값 속도 향상은 0.87×, 1.07×, 1.22×였습니다. 선택한 프레임을 미리 저장해 두면 2.53×–2.82×였습니다. 인식을 한 번만 할 때는 인코더가 시간 대부분을 차지해서 가지치기로 얻는 것이 없습니다(단어 이미지 256장에서 1.866초 대 1.873초). 빔 서치와 trigram 언어 모델(가중치 0.5)을 함께 쓰면 1.54× 빨라졌고 WER은 7.65%에서 7.71%가 되었습니다. 인증서는 언어 모델을 쓰는 빔 서치는 다루지 않으므로, 이 부분은 순전히 실험 결과입니다.

## 코드: 직접 구현해서 wav2vec 2.0에 돌려 보기

Python 3.13.18, NumPy 2.5.3, onnxruntime 1.29.0, soundfile 0.14.0, pyarrow 26.0.1로 CPU에서 테스트했습니다. 논문에는 코드 링크가 없어서, 식 2–4와 식 11, Algorithm 1, 부록 B.1의 키워드 점화식을 제가 직접 구현했습니다.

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

먼저 논문의 장난감 예제부터 돌려 봅니다.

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

프레임 하나씩 지울 때의 비용과 greedy 결과가 논문 그림 3과 같습니다(0.20, 0.16, 0.40, 0.10; greedy는 프레임 세 개를 남기지만 두 개면 충분).

다음은 실제 모델입니다. 논문은 `wav2vec2-base-960h`를 양자화한 ONNX 버전(Xenova)을 썼기 때문에, 저도 같은 체크포인트의 더 나중 리비전을 썼습니다. 오디오는 작은 `librispeech_asr_dummy` 세트의 클립 73개(LibriSpeech dev-clean 음성)입니다.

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

CPU 스레드 하나로 약 84초 걸렸고, 대부분 인코더 시간이었습니다. 관찰한 내용은 다음과 같습니다.

- **효과의 크기가 그대로 재현됩니다.** 예산 0.05에서 greedy는 프레임의 61.09%를 지웠습니다. 다른 오디오인데도 논문의 음성 실험 세 줄(51.15%–66.22%) 범위 안에 들어갑니다.
- **단순한 규칙은 보기보다 훨씬 나쁩니다.** `p(blank) ≥ 0.99`인 프레임을 모두 지우는 규칙은 프레임을 더 적게 지우면서도 73개 중 55개 클립에서 예산을 넘었습니다. 별도로 확인해 보니(스크립트는 생략), 더 느슨한 `p(blank) ≥ 0.999` 규칙도 37개 클립에서 greedy 전사를 바꿨습니다. 예를 들어 `MANNER → MANER`, `MATTER → MATER`입니다. 배경 절에서 말한, 같은 글자 사이의 blank가 지워진 것입니다.
- **greedy는 최적에 가깝습니다.** O(m·T²) 동적 계획법도 따로 작성했습니다(생략). 프레임이 400개 이하인 클립 55개에서 greedy는 4,530개, DP는 4,527개 프레임을 남겼습니다.
- **인증서는 제대로 동작하고, 보수적입니다.** 예산 0.05에서는 실제로 뒤집혔을 판정이 하나도 없었습니다. 일부러 예산을 1.0으로 느슨하게 잡자 판정 8개가 뒤집혔을 텐데, 8개 모두 전체 프레임으로 돌아간 질의 1,427개 안에 있었습니다. 시험한 모든 예산(0.01, 0.05, 0.25, 1.0)의 모든 질의에서 `|P − P_S|`는 `d`보다 최소 0.0067 작았습니다. 경계는 성립하지만 빡빡하지는 않습니다.
- **수식도 무차별 대입으로 확인했습니다(스크립트 생략).** 무작위로 만든 작은 입력 200개에서 모든 경로를 나열하고, 최적 수송 문제를 선형 계획법으로 정확히 풀었습니다. `W1_edit`는 `E|Y| − E|Y_S|`와 4.4 × 10⁻⁷ 이내로 일치했는데, 이는 솔버 허용 오차 수준입니다. 키워드 점화식은 경로 나열 결과와 2 × 10⁻¹⁵ 이내로 일치했습니다.

이것은 클립 73개, 제가 고른 34개 단어 목록, 논문보다 나중 리비전의 모델로 해 본 sanity check이지 재현 실험이 아닙니다. 시간은 재지 않았습니다. 순수 Python 키워드 검색의 속도로는 C++ 디코더에 대해 알 수 있는 것이 별로 없기 때문입니다.

## 트레이드오프와 언제 쓸지

- **반복 질의가 있어야 합니다.** 프레임 선택에도 비용이 듭니다. 논문에서는 키워드가 한 묶음으로 한꺼번에 들어오면 가지치기가 오히려 느렸고(0.87×), 인식을 한 번만 할 때는 도움이 되지 않았습니다. 저장된 녹음에서 새 이름 목록을 검색하거나, 같은 오디오에서 여러 핫워드를 찾거나, 여러 어휘 목록으로 OCR을 할 때 잘 맞습니다.
- **선택은 오프라인입니다.** 알고리즘에는 사후확률 시퀀스 전체가 필요합니다. 앞을 조금만 볼 수 있는 스트리밍 환경에서의 선택은 논문도 열린 문제로 남겨 두었습니다.
- **fallback에는 원래 사후확률이 필요합니다.** 검사를 통과하지 못한 질의를 위해 보관하거나, 인코더를 다시 돌려야 합니다.
- **보장 대상은 정답이 아니라 전체 프레임 모델입니다.** 논문에서 전체 프레임 모델은 임계값 0.90에서 Speech Commands의 라벨된 타깃 중 23.15%만 찾았고, 인증은 이 놓친 것들까지 그대로 유지합니다.
- **외부 언어 모델을 쓰는 빔 서치는 인증되지 않습니다.** 논문의 언어 모델 결과는 실험적 관찰일 뿐입니다.
- **확률이 작은 어휘는 더 조심해야 합니다.** 어휘 전체의 확률이 아주 작으면 `2d` 검사만 쓰지 말고 정규화된 경계와 프레임 복원을 함께 쓰세요.

## 정리

- CTC에서 프레임 삭제로 생기는 왜곡에는 정확하고 값싼 공식이 있습니다. **잃어버리는 글자 수의 기댓값**입니다. 직접 만든 휴리스틱을 포함해 어떤 가지치기 규칙이든 이것으로 점수를 매길 수 있습니다.
- 예산 0.05에서 backward greedy deletion은 논문에서 프레임의 약 50–70%를, 제 CPU 실행에서는 61%를 지웠고, 최적해와의 차이는 프레임 몇 개였습니다.
- `d`라는 숫자 하나로, 압축된 확률이 임계값에서 `d`보다 멀리 떨어진 모든 판정을 인증할 수 있습니다. 나머지는 전체 프레임으로 돌아가므로 최종 판정은 전체 디코딩과 절대 달라지지 않습니다.
- "뻔한" blank라도 재 보지 않고 지우지 마세요. 같은 글자 두 개 사이의 blank는 잃으면 안 되는 프레임입니다.

## References

- Kang Liu, Suyan Li. *Certified Frame Pruning for CTC-Based Speech and Text Recognition.* arXiv:2612.18572v1, Dec 11, 2026. https://arxiv.org/abs/2612.18572
- Graves, Fernández, Gomez, Schmidhuber. *Connectionist Temporal Classification: Labelling Unsegmented Sequence Data with Recurrent Neural Networks.* ICML 2006. https://www.cs.toronto.edu/~graves/icml_2006.pdf
- Jung, Kwon, Seo, Seo. *Blank Collapse: Compressing CTC emission for the faster decoding.* arXiv:2210.17017. https://arxiv.org/abs/2210.17017
- Baevski, Zhou, Mohamed, Auli. *wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations.* arXiv:2006.11477. https://arxiv.org/abs/2006.11477
- Xenova/wav2vec2-base-960h (quantized ONNX checkpoint). https://huggingface.co/Xenova/wav2vec2-base-960h
- hf-internal-testing/librispeech_asr_dummy (dataset). https://huggingface.co/datasets/hf-internal-testing/librispeech_asr_dummy
