---
title: "InPlace: 블록을 지우지 않고 NOR 플래시 속 마이크로컨트롤러 신경망을 업데이트하기"
tags: [ml, on-device-ml, tinyml, quantization]
english_post: /blog/inplace-nor-flash-weight-updates-without-erase/
---

## 왜 중요한가

휴대폰에 모델을 배포하는 일은 대부분 다운로드 문제입니다. 마이크로컨트롤러에 모델을 배포하는 일은 여기에 *저장* 문제가 더해집니다. 가중치는 보통 NOR 플래시에 들어 있는데, NOR 플래시에는 까다로운 규칙이 있습니다. 프로그램(쓰기) 연산은 비트를 1에서 0으로만 바꿀 수 있습니다. 비트를 다시 1로 만들려면 지우기(erase)가 필요하고, 지우기는 블록 전체를 날립니다. 흔한 직렬 플래시 칩에서 블록은 보통 4 KB입니다. 재학습은 가중치를 여기저기 바꾸기 때문에, 거의 모든 블록에 0에서 1로 바뀌어야 하는 비트가 적어도 하나씩 생깁니다. 아래에서 다룰 논문의 가장 큰 네트워크에서는 일반적인 전체 업데이트가 매번 가중치 블록 68개 중 67개를 지웠습니다.

지우기는 새 내용을 쓰기 전에 기존 내용을 없애 버리므로, 안전한 설치 프로그램에는 모델의 두 번째 사본이 필요합니다. 작은 기기에는 그럴 공간이 없을 수 있습니다.

["In-Place Updating of Neural Network Weights in NOR Flash Memory Without Erase Operations"](https://arxiv.org/abs/2612.48998)(S. M. Mahbub Uddin Ahmed, 독립 연구자, arXiv v1 2026년 12월 30일)는 다른 길을 택합니다. 업데이트를 학습시키는 서버는 기기에 어떤 바이트가 들어 있는지 정확히 알고 있습니다. 그래서 새 네트워크를 *비트를 지우는 것만으로* 도달할 수 있는 가중치 값으로만 학습시킵니다. 그러면 기기는 프로그램 연산만으로 업데이트를 설치할 수 있고, 가중치 블록은 하나도 지워지지 않습니다.

아래에서는 방법을 설명하고, 핵심 제약을 NumPy 몇 줄로 다시 만들어 보고, CPU에서 제 나름의 작은 시뮬레이션을 돌려 봅니다. "논문"이라고 표시한 수치는 논문의 것이고, 제 스크립트에서 나온 수치는 제 것이라고 밝혀 두었습니다.

## 배경: "도달 가능하다"는 것의 의미

각 가중치가 플래시의 바이트 b 하나라고 합시다. 그 위에 새 바이트를 프로그램하면 셀에는 기존 값과 새 값의 비트 AND가 남습니다. 프로그램은 비트를 지울 수는 있어도 세울 수는 없기 때문입니다. 따라서 지우기 없이 이 바이트가 될 수 있는 값은

R(b) = { c : c AND b = c }

즉 1인 비트가 b의 1인 비트의 부분집합인 바이트들뿐입니다. 1인 비트가 k개인 바이트는 자기 자신을 포함해 2^k개의 값에 도달할 수 있습니다. 논문 그림 1의 예: 00111000은 56입니다. 목표값 30은 비트를 하나 세워야 하므로 도달할 수 없습니다. 도달 가능한 가장 가까운 값은 32입니다.

아이디어 자체가 새로운 것은 아닙니다. Rivest와 Shamir가 1982년에 한 번만 쓸 수 있는 메모리(write-once memory) 부호를 연구했고, [FlipBit](https://www.eecg.utoronto.ca/~enright/buck-hpca2024.pdf)(Buck, Ganesan, Enright Jerger, HPCA 2024)은 플래시 에너지를 아끼기 위해 0→1 전환을 피하는 근삿값을 쓰며, ML 모델에도 적용했습니다. InPlace 논문이 주장하는 차이는 제약을 *언제* 거느냐입니다. 학습이 끝난 뒤가 아니라 학습하는 동안입니다.

## 동작 방식

### 1. 가중치가 양방향으로 움직이도록 디코더 두 개

가중치는 8비트 부호-크기(sign-magnitude) 표현입니다. 부호 비트 s(세워져 있으면 음수)와 7비트 크기 m으로 이뤄집니다. 모든 가중치를 v0 = s·m으로 해석하면 크기 비트를 지울 때 가중치는 0 쪽으로만 움직이고, 업데이트할 때마다 네트워크가 쪼그라듭니다. InPlace는 각 가중치를 같은 확률로 무작위로 두 디코더 중 하나에 배정합니다.

- v0 = s·m: 크기 비트를 지우면 가중치가 0 쪽으로 움직입니다.
- v1 = s·(127 − m): 크기 비트를 지우면 가중치가 0에서 멀어집니다.

배정은 고정된 시드로 만들기 때문에 기기가 시작할 때 다시 계산하면 되고, 따로 저장할 필요가 없습니다(ESP32에서 16 ms, RAM 6.5 KB, 논문). 저장된 바이트와 정수 목표값의 모든 쌍에 대해 도달 가능한 가장 가까운 바이트를 한 번 계산해 표로 둡니다. 디코더마다 256바이트 × 목표값 255개입니다.

### 2. 저장된 바이트를 기준으로 학습

서버는 실수 가중치를 유지하면서 현재 기기에 저장된 바이트에서 출발합니다. 순전파에서는 각 가중치를 도달 가능한 가장 가까운 값으로 바꿉니다. 역전파에서는 기울기가 이 치환을 그대로 통과합니다(straight-through estimator). 저자는 이것을 가중치마다 허용값 집합이 다른 양자화 인식 학습(QAT)이라고 설명합니다. 아직 움직일 수 있는 가중치가 움직일 수 없는 가중치를 보완하도록 학습됩니다.

### 3. 가중치의 최대 10%만 변경

다운로드를 작게 유지하려고 한 번에 바뀔 수 있는 가중치를 비율 f = 10%로 제한합니다. 서버는 시험 패스를 10번 돌리면서 가중치마다 모든 스텝의 예상 손실 감소량 −g·Δw를 더합니다. 저장된 바이트가 바뀐 가중치 중에서 합이 양수이면서 가장 큰 것을 최대 10%까지 고릅니다. 그런 다음 이전 가중치로 되돌리고, 나머지는 모두 고정한 채 다시 학습합니다. 이는 [Deep Partial Updating](https://arxiv.org/abs/2007.03071)의 두 선택 기준 중 하나입니다.

### 4. 빈 플래시에 쓰는 보조 파라미터

제약된 가중치만으로는 부족했습니다. 저자의 첫 설계에서는 자유로운 파라미터 몇 개만 다시 학습하는 방법보다 나을 게 없었습니다. 그래서 업데이트마다 채널별 gain과 offset, 출력 bias, 마지막 레이어도 다시 학습합니다. 이 "보조 파라미터"는 가중치 수의 약 2%(DS-CNN은 12%)이고, 비트 규칙이 적용되지 않는 빈 플래시에 씁니다. 빈 슬롯이 다 떨어지면 기기는 저장된 변경분을 합쳐 두 번째 영역에 쓰는데, 이때는 지우기가 필요합니다. 큰 네트워크에서는 업데이트당 약 3회의 지우기로, 전체 업데이트의 67회와 비교됩니다(논문의 계산).

### 5. 전원이 끊겨도 살아남는 설치 프로그램

같은 업데이트를 두 번 써도 한 번 쓴 것과 같은 비트가 남으므로, 중단된 설치는 그냥 다시 하면 됩니다. 기기는 다운로드를 검증하고, 보조 파라미터를 빈 슬롯에 쓰고, 페이지 단위로 비트를 지우며 다시 읽어 확인한 뒤, 전체 가중치를 검사하고 업데이트 완료를 표시합니다. 사용 중인 뱅크는 절대 지우지 않으므로 보조 파라미터의 완전한 사본이 항상 존재합니다.

## 코드

버전: Python 3.13, NumPy 2.5.3, `torch==2.16.0+cpu`, scikit-learn 1.9.1. 첫 번째 스크립트는 도달 가능 집합, 두 디코더, 조회 표를 만들고 논문의 예시를 확인합니다.

```python
# reachable.py -- which int8 weights can NOR flash reach without an erase?
import numpy as np

BYTES = np.arange(256)
SIGN = np.where(BYTES & 0x80, -1, 1)          # sign bit set = negative
MAG = BYTES & 0x7F                            # 7-bit magnitude
DECODE = np.stack([SIGN * MAG,                # v0 = s * m
                   SIGN * (127 - MAG)])       # v1 = s * (127 - m)

def reachable(b):
    """R(b) = {c : c AND b == c}: bytes a program operation can leave behind."""
    return BYTES[(BYTES & b) == BYTES]

# CLOSEST[d, b, t + 127] = reachable byte whose value is closest to target t
CLOSEST = np.zeros((2, 256, 255), dtype=np.uint8)
for d in range(2):
    for b in range(256):
        r = reachable(b)
        err = np.abs(DECODE[d][r][None, :] - np.arange(-127, 128)[:, None])
        CLOSEST[d, b] = r[err.argmin(1)]

if __name__ == "__main__":
    b = 0b00111000
    r = reachable(b)
    print(f"stored {b:08b} = {DECODE[0][b]} under v0; reachable values:",
          sorted(DECODE[0][r].tolist()))
    c = int(CLOSEST[0, b, 30 + 127])
    print(f"target 30 -> byte {c:08b} = {DECODE[0][c]}  (bits only cleared: {(c & ~b) == 0})")
    print(f"same byte under v1 = {DECODE[1][b]}; reachable values:",
          sorted(DECODE[1][r].tolist()))

    # How much freedom is left as bits get used up? Each "update" asks every
    # weight to move by a random amount (std 8 levels); the byte takes the
    # closest reachable value instead.
    rng = np.random.default_rng(0)
    for d in range(2):
        cur = rng.integers(0, 256, 100_000)
        cols = []
        for step in range(1, 13):
            t = np.clip(DECODE[d][cur] + np.rint(rng.normal(0, 8, cur.size)), -127, 127).astype(int)
            cur = CLOSEST[d, cur, t + 127].astype(int)
            err = np.abs(DECODE[d][cur] - t).mean()
            bits = np.unpackbits(cur.astype(np.uint8)[:, None], axis=1).sum(1).mean()
            if step in (1, 2, 4, 8, 12):
                cols.append(f"u{step}: err {err:4.1f}, bits {bits:.1f}")
        print(f"v{d}:", " | ".join(cols))
```

```text
stored 00111000 = 56 under v0; reachable values: [0, 8, 16, 24, 32, 40, 48, 56]
target 30 -> byte 00100000 = 32  (bits only cleared: True)
same byte under v1 = 71; reachable values: [71, 79, 87, 95, 103, 111, 119, 127]
v0: u1: err  4.1, bits 3.4 | u2: err  4.5, bits 2.9 | u4: err  5.2, bits 2.2 | u8: err  5.9, bits 1.6 | u12: err  6.1, bits 1.4
v1: u1: err  3.9, bits 3.4 | u2: err  4.4, bits 2.9 | u4: err  4.9, bits 2.2 | u8: err  5.3, bits 1.7 | u12: err  5.3, bits 1.5
```

같은 바이트가 v0에서는 56이고 0 쪽으로만 줄어들 수 있으며, v1에서는 71이고 127 쪽으로만 커질 수 있습니다. 뒷부분은 논문에 없는 제 스트레스 테스트입니다. 모든 가중치가 표준편차 8단계(평균 크기 약 6.4)의 무작위 이동을 요청하고, 도달 가능한 가장 가까운 값을 받습니다. 첫 업데이트에서도 평균 오차가 약 4단계이고, 1인 비트가 줄어들수록(바이트당 3.4개 → 12번 업데이트 후 약 1.5개) 오차가 커집니다. 맹목적인 반올림은 요청한 변화의 대부분을 버립니다. 그래서 네트워크를 도달 가능한 값에 *맞춰* 학습시키거나, 적어도 반올림한 뒤 자유 파라미터를 다시 학습시켜야 합니다.

두 번째 스크립트는 논문의 정신을 따른 작은 시뮬레이션이지 재현이 아닙니다. scikit-learn의 8×8 숫자(digits) 데이터를 씁니다. 기본 모델은 숫자 0–5를 배우고, 네 번의 업데이트가 숫자를 하나씩 추가하며, 이전 학습 데이터 전체를 재생(replay)합니다. 주 가중치는 int8 레이어 두 개(64×256, 256×256, 81,920바이트 = 4 KB 블록 20개)입니다. 보조 파라미터는 채널별 gain과 offset, 마지막 레이어이며 여기서는 float32로 둡니다(논문은 8비트 변경분으로 보냅니다). 논문 표 III과 같은 네 종류의 업데이트를 비교하되 DPU는 뺐습니다.

```python
# inplace_toy.py -- a small InPlace-style experiment on sklearn's 8x8 digits
import sys, numpy as np, torch, torch.nn.functional as F
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
from reachable import DECODE, CLOSEST

BLOCK = 4096                                           # NOR erase block, bytes
DEC = torch.tensor(DECODE, dtype=torch.float32)        # [2, 256]
TABLE = torch.tensor(CLOSEST.astype(np.int64))         # [2, 256, 255]

class Net(torch.nn.Module):
    """Main int8 weights (in flash) + auxiliary params (gain/offset, last layer)."""
    def __init__(self, sizes=(64, 256, 256), classes=10):
        super().__init__()
        self.w = torch.nn.ParameterList([torch.nn.Parameter(torch.randn(o, i) / i ** 0.5)
                                         for i, o in zip(sizes[:-1], sizes[1:])])
        self.gain = torch.nn.ParameterList([torch.nn.Parameter(torch.ones(o)) for o in sizes[1:]])
        self.off = torch.nn.ParameterList([torch.nn.Parameter(torch.zeros(o)) for o in sizes[1:]])
        self.head = torch.nn.Linear(sizes[-1], classes)
        self.step = [None] * len(self.w)               # fixed after initial training
        self.mode, self.stored, self.dec = "float", None, None

    def main_weight(self, k):
        w = self.w[k]
        if self.mode == "float":
            return w
        t = (w / self.step[k]).round().clamp(-127, 127)
        if self.mode == "int8":                        # unconstrained 8-bit QAT
            q = t
        else:                                          # "inplace": closest reachable
            byte = TABLE[self.dec[k], self.stored[k], t.long() + 127]
            q = DEC[self.dec[k], byte]
        return w + (q * self.step[k] - w).detach()     # straight-through estimator

    def forward(self, x):
        for k in range(len(self.w)):
            x = F.relu((x @ self.main_weight(k).T) * self.gain[k] + self.off[k])
        return self.head(x)

def encode(net):
    """Bytes the device should hold for the current main weights."""
    out = []
    for k, w in enumerate(net.w):
        t = (w.detach() / net.step[k]).round().clamp(-127, 127).long()
        neg = (t < 0).long()
        m = torch.where(net.dec[k] == 0, t.abs(), 127 - t.abs())
        if net.mode == "inplace":                      # take exactly the reachable byte
            same = DEC[net.dec[k], net.stored[k]] == t  # keep byte if value unchanged
            out.append(torch.where(same, net.stored[k], TABLE[net.dec[k], net.stored[k], t + 127]))
        else:
            out.append(neg * 128 + m)
    return out

def flash_cost(old, new):
    o, n = torch.cat([b.flatten() for b in old]), torch.cat([b.flatten() for b in new])
    needs_set = (n & ~o & 0xFF) != 0                   # some bit must go 0 -> 1
    blocks = torch.zeros((o.numel() + BLOCK - 1) // BLOCK, dtype=torch.bool)
    blocks[torch.arange(o.numel())[needs_set] // BLOCK] = True
    return int((n != o).sum()), int(blocks.sum())

def train(net, params, X, y, epochs, lr, mask=None, score=None):
    opt = torch.optim.Adam(params, lr=lr)
    for _ in range(epochs):
        for idx in torch.randperm(len(X)).split(32):
            before = [w.detach().clone() for w in net.w] if score is not None else None
            loss = F.cross_entropy(net(X[idx]), y[idx])
            opt.zero_grad(); loss.backward()
            if mask is not None:                       # only selected weights may move
                for w, m in zip(net.w, mask):
                    w.grad *= m
            grads = [w.grad.clone() for w in net.w] if score is not None else None
            opt.step()
            if score is not None:                      # accumulate -g * dw per weight
                for s, g, w, b in zip(score, grads, net.w, before):
                    s -= g * (w.detach() - b)

def accuracy(net, X, y):
    with torch.no_grad():
        return (net(X).argmax(1) == y).float().mean().item() * 100

def aux_params(net):
    return list(net.gain) + list(net.off) + list(net.head.parameters())

def run(method, seed, frac=0.10, epochs=15):
    torch.manual_seed(seed)
    X, y = load_digits(return_X_y=True)
    X = torch.tensor(X / 16.0, dtype=torch.float32); y = torch.tensor(y)
    Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.3, random_state=seed, stratify=y)
    net = Net()
    seen = ytr < 6                                     # initial model: digits 0-5
    train(net, net.parameters(), Xtr[seen], ytr[seen], 30, 3e-3)
    net.step = [w.detach().abs().max().item() / 127 for w in net.w]
    net.mode = "int8"
    train(net, net.parameters(), Xtr[seen], ytr[seen], 10, 1e-3)
    g = torch.Generator().manual_seed(1234)            # decoder per weight, fixed seed
    net.dec = [torch.randint(0, 2, w.shape, generator=g) for w in net.w]
    flash = encode(net)
    rows = []
    for new_class in (6, 7, 8, 9):                     # each update adds one digit
        seen = ytr <= new_class                        # replay: all data seen so far
        Xs, ys = Xtr[seen], ytr[seen]
        net.stored = flash
        if method == "full":
            train(net, net.parameters(), Xs, ys, epochs, 1e-3)
        elif method == "aux only":
            train(net, aux_params(net), Xs, ys, epochs, 3e-3)
        elif method == "rounding":
            train(net, net.parameters(), Xs, ys, epochs, 1e-3)
            net.mode = "inplace"                       # snap to reachable, freeze...
            with torch.no_grad():
                for k, w in enumerate(net.w):
                    w.copy_(net.main_weight(k))
            train(net, aux_params(net), Xs, ys, epochs, 3e-3)   # ...retrain aux
        elif method == "inplace":
            net.mode = "inplace"
            start = [w.detach().clone() for w in net.w]
            aux0 = [p.detach().clone() for p in aux_params(net)]
            score = [torch.zeros_like(w) for w in net.w]
            train(net, net.parameters(), Xs, ys, 10, 1e-3, score=score)   # trial passes
            trial = encode(net)
            cand = torch.cat([torch.where(t != s, sc, torch.zeros_like(sc)).flatten()
                              for t, s, sc in zip(trial, flash, score)])
            keep = cand.topk(int(frac * cand.numel())).indices
            keep = keep[cand[keep] > 0]
            flat = torch.zeros_like(cand); flat[keep] = 1
            mask, i = [], 0
            with torch.no_grad():                      # restore, then train selected
                for w, w0 in zip(net.w, start):
                    w.copy_(w0); mask.append(flat[i:i + w.numel()].view_as(w)); i += w.numel()
                for p, p0 in zip(aux_params(net), aux0):
                    p.copy_(p0)
            train(net, net.parameters(), Xs, ys, epochs, 1e-3, mask=mask)
        new_flash = encode(net)
        changed, erased = flash_cost(flash, new_flash)
        flash = new_flash
        if method in ("inplace", "rounding"):
            net.mode = "int8"                          # re-read weights from flash
            with torch.no_grad():
                for k, w in enumerate(net.w):
                    w.copy_(DEC[net.dec[k], flash[k]] * net.step[k])
        rows.append((accuracy(net, Xte[yte <= new_class], yte[yte <= new_class]),
                     changed, erased))
    return rows

if __name__ == "__main__":
    seeds = range(int(sys.argv[1]) if len(sys.argv) > 1 else 5)
    n_bytes = 64 * 256 + 256 * 256
    print(f"main weights: {n_bytes} bytes = {n_bytes // BLOCK} erase blocks of {BLOCK} B")
    print("method     acc after updates +6 +7 +8 +9   last (sd)  bytes changed  blocks erased")
    for method in ("full", "aux only", "rounding", "inplace"):
        res = np.array([run(method, s) for s in seeds])          # [seed, update, 3]
        acc = res[..., 0].mean(0)
        print(f"{method:9s}  " + " ".join(f"{a:5.1f}" for a in acc)
              + f"   {acc[-1]:5.1f} ({res[:, -1, 0].std():.1f})"
              + f"  {res[..., 1].mean():9.0f}  {res[..., 2].mean():9.1f} / update")
```

```text
main weights: 81920 bytes = 20 erase blocks of 4096 B
method     acc after updates +6 +7 +8 +9   last (sd)  bytes changed  blocks erased
full        99.2  99.1  98.4  97.9    97.9 (0.5)      56529       20.0 / update
aux only    98.4  98.0  96.2  95.9    95.9 (0.3)          0        0.0 / update
rounding    99.2  98.9  97.9  97.4    97.4 (0.6)      17162        0.0 / update
inplace     98.7  98.5  98.1  97.3    97.3 (0.4)       7560        0.0 / update
```

정확도는 지금까지 본 모든 숫자의 테스트 이미지에 대한 값이고, 시드 5개 평균입니다(제 실행에서는 vCPU 2개로 3–7분). 훨씬 쉬운 과제이지만 패턴은 논문과 같습니다. 전체 업데이트는 바이트의 약 69%를 바꾸고 매번 블록 20개를 모두 지워야 합니다. InPlace와 반올림+재학습은 비트를 세우지 않으므로 아무것도 지우지 않고, 최종 정확도는 전체 업데이트와 약 0.5포인트 이내입니다. 시드 표준편차가 0.4–0.6이므로 이 차이는 뚜렷하게 구분되지 않습니다. 보조 파라미터만 다시 학습하면 약 2포인트를 잃습니다. InPlace는 10% 제한 덕분에 반올림보다 훨씬 적은 바이트를 씁니다(7,560 대 17,162). 제 시뮬레이션은 비트 연산과 학습 쪽만 확인합니다. 플래시 칩도, 전원 차단도, 뱅크 전환도 없습니다.

## 논문이 측정한 것

이 절의 수치는 모두 논문의 것입니다.

- **재생과 10% 제한을 쓴 정확도(표 III).** 큰 네트워크(가중치 277,920개, Speech Commands의 단어 25개, 업데이트 17회, 시드 10개)에서 InPlace는 지금까지 본 전체 데이터에서 95.8%, 전체 업데이트는 95.9%였습니다. 차이는 −0.07포인트(95% 신뢰구간 −0.21 ~ +0.06)입니다. MLPerf Tiny의 DS-CNN에서는 0.75포인트, 작은 네트워크 세 개에서는 1.11포인트 낮았습니다.
- **지우기와 다운로드.** InPlace는 가중치 블록을 0개 지웠습니다. 큰 네트워크에서 전체 업데이트와 DPU는 17회 업데이트 동안 각각 1,139개 블록을 지웠습니다. InPlace의 압축 다운로드는 업데이트당 25 KB로, 전체 업데이트 115 KB, 반올림 37 KB와 비교됩니다.
- **학습 후 반올림.** 보조 파라미터를 다시 학습하지 않으면, 반올림은 작은 네트워크 튜닝에서 88.2%에 그쳐 InPlace의 91.8%에 못 미쳤습니다. 재학습을 하면 두 방법은 전체 데이터 기준 0.5포인트 이내였습니다. 논문 스스로 밝히듯, InPlace가 반올림보다 남은 주된 장점은 9–49% 더 작은 다운로드입니다.
- **실제 보드.** 4 MB 플래시 칩을 단 ESP32 한 대에서 설치 프로그램은 불완전한 쓰기 889회, 불완전한 지우기 244회, 반복적인 USB 케이블 분리를 겪고도 잘못된 모델을 한 번도 남기지 않았습니다. 24번의 업데이트 후마다 가중치 52,608개짜리 숫자 인식 네트워크를 플래시에서 실행했고, 예측 2,880개가 모두 서버와 일치했습니다. 디코더 두 개 때문에 추론이 7% 느려졌습니다(31.5 ms 대 29.3 ms).
- **칩에 대한 의외의 발견.** 중단된 지우기 570회 중 318회에서 블록의 0이 오히려 *늘었습니다*. 칩이 지우기 전에 블록을 0으로 프로그램한다는 뜻으로 보입니다. 반대 가정 위에 만든 초기 뱅크 전환 절차는 이 동작을 모델링하자 시뮬레이션 6회 중 5회 실패했고, 교체되었습니다.

## 트레이드오프와 한계

- **예산은 바닥난다.** 지운 비트는 돌아오지 않습니다. 재생도 10% 제한도 없으면, 50번의 업데이트 중 첫 번째에는 약 23,000개, 마지막에는 약 120개의 가중치가 바뀌었고 정확도는 전체 업데이트에 뒤처졌습니다(논문). 기기는 가끔 전체 재작성이 필요합니다. 얼마나 자주인지는 미해결입니다. 10번째 업데이트마다 재작성하는 가설은 결론이 나지 않았습니다.
- **하드웨어 요구 사항.** 플래시는 지우기 사이에 한 페이지에 여러 번 프로그램할 수 있어야 합니다. 플래시 암호화는 꺼져 있어야 하고, 두 번째 프로그램을 막는 워드 단위 오류 정정 부호(ECC)가 있는 플래시에서는 동작하지 않습니다. 어떤 데이터시트는 지워진 바이트에 대한 프로그램만 기술합니다.
- **롤백 불가.** 이전 버전이 비트 단위로 덮어써지므로 기기는 이전 버전으로 돌아갈 수 없습니다.
- **규모.** 가장 큰 네트워크의 가중치는 28만 개였고, 아키텍처는 두 종류만 시험했으며, 재생 실험은 최대 25회 업데이트에서 끝났습니다. 결과는 보드 한 대, 플래시 칩 하나에서 나왔고, 플래시 마모와 에너지는 측정하지 않았습니다. 지우기가 줄었다고 플래시 수명이 자동으로 늘어나는 것은 아닙니다.
- **더 싼 대안으로 충분할 수 있다.** 다운로드 크기가 가장 중요하다면, 보조 파라미터만 다시 학습하는 방법은 InPlace보다 0.4–2.1포인트 낮았지만 다운로드가 2–6배 작았습니다(논문). 지우기가 괜찮다면 DPU가 약간 더 정확했습니다.
- **출처.** 단일 저자의 프리프린트이며 아직 동료 평가를 받지 않았습니다. 가설은 최종 실행 전에 기록되었고, 지지되지 않은 13개도 함께 보고되어 있습니다. 감사의 글에는 문헌 검색, 방법 개발, 코드 작성, 본문 초안에 Claude를 사용했다고 적혀 있습니다.

## 정리

- InPlace는 기기에 이미 있는 바이트를 기준으로 학습하므로 NOR 플래시가 비트를 세울 일이 없습니다. 각 가중치는 비트를 지워서 도달할 수 있는 가장 가까운 값을 쓰고, 기울기는 straight-through로 흐르며, 디코더 두 개로 가중치가 커지거나 작아질 수 있고, 변경은 10%로 제한됩니다.
- 빈 플래시에 두는 몇 안 되는 자유로운 "보조" 파라미터가 큰 역할을 합니다. 이것이 있으면 학습 후 단순 반올림도 InPlace에 가까웠고, 없으면 반올림은 몇 포인트를 잃었습니다.
- 논문의 가장 큰 네트워크에서 정확도는 가중치 블록 지우기 0회로 전체 업데이트와 −0.07포인트 이내로 같았습니다. 제 digits 장난감 시뮬레이션도 같은 모양이었습니다. 지우기 0회, 전체 업데이트보다 약 0.5포인트 뒤.
- 이 방식은 전체 재작성 사이에 적당한 횟수의 업데이트를 받고, 모델의 두 번째 사본을 둘 수 없는 기기에 잘 맞습니다.

## 참고 자료

- S. M. Mahbub Uddin Ahmed. "In-Place Updating of Neural Network Weights in NOR Flash Memory Without Erase Operations." arXiv:2612.48998, 2026. https://arxiv.org/abs/2612.48998
- A. Buck, K. Ganesan, N. Enright Jerger. "FlipBit: Approximate Flash Memory for IoT Devices." HPCA 2024. https://www.eecg.utoronto.ca/~enright/buck-hpca2024.pdf
- Z. Qu, C. Liu, L. Thiele. "Deep Partial Updating: Towards Communication Efficient Updating for On-device Inference." ECCV 2022, arXiv:2007.03071. https://arxiv.org/abs/2007.03071
- B. Jacob et al. "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference." arXiv:1712.05877. https://arxiv.org/abs/1712.05877
- Y. Bengio, N. Léonard, A. Courville. "Estimating or Propagating Gradients Through Stochastic Neurons for Conditional Computation." arXiv:1308.3432. https://arxiv.org/abs/1308.3432
- scikit-learn `load_digits` 문서. https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html
