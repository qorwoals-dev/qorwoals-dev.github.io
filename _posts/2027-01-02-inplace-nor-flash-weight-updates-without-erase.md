---
title: "InPlace: updating a microcontroller's neural network in NOR flash without erasing a block"
tags: [ml, on-device-ml, tinyml, quantization]
---

## Why this matters

Shipping a model to a phone is mostly a download problem. Shipping a model to a microcontroller is also a *storage* problem. The weights usually live in NOR flash, and NOR flash has an awkward rule: a program operation can only turn bits from 1 to 0. Turning any bit back to 1 needs an erase, and an erase wipes a whole block, typically 4 KB on common serial flash chips. Retraining changes weights everywhere, so almost every block has at least one bit that must go from 0 to 1. In the largest network of the paper discussed here, a normal full update erased 67 of the 68 weight blocks every time.

An erase also destroys the old content before the new one is written, so a safe installer needs a second copy of the model, which a small device may not have.

["In-Place Updating of Neural Network Weights in NOR Flash Memory Without Erase Operations"](https://arxiv.org/abs/2612.48998) (S. M. Mahbub Uddin Ahmed, independent researcher; arXiv v1, 30 December 2026) takes a different route. The server that trains the update knows exactly which bytes are on the device. So it trains the new network only with weight values that can be reached *by clearing bits*. The device then installs the update with program operations alone, and no weight block is erased.

Below I explain the method, rebuild its core constraint in a few lines of NumPy, and run a small simulation of my own on CPU. Numbers marked "paper" come from the paper. Numbers from my scripts are labelled as mine.

## Background: what "reachable" means

Say each weight is one byte b in flash. Programming a new byte over it leaves the bitwise AND of old and new in the cell, because a program can clear bits but not set them. So without an erase, the byte can only become one of the values in

R(b) = { c : c AND b = c }

that is, the bytes whose 1-bits are a subset of b's 1-bits. A byte with k bits set has 2^k reachable values, itself included. The paper's Figure 1 example: 00111000 is 56. A target of 30 would need a bit to be set, so it is out of reach. The closest reachable value is 32.

This idea is not new in itself. Rivest and Shamir studied write-once memory codes in 1982, and [FlipBit](https://www.eecg.utoronto.ca/~enright/buck-hpca2024.pdf) (Buck, Ganesan and Enright Jerger, HPCA 2024) writes an approximate value that avoids 0→1 flips to save flash energy, including for ML models. The difference the InPlace paper claims is *when* the constraint is applied: during training, not after.

## How it works

### 1. Two decoders so weights can move both ways

Weights are 8-bit sign-magnitude: a sign bit s (set means negative) and a 7-bit magnitude m. If every weight were decoded as v0 = s·m, clearing magnitude bits could only move it toward zero, and every update would shrink the network. InPlace assigns each weight, at random with equal probability, to one of two decoders:

- v0 = s·m: clearing magnitude bits moves the weight toward zero;
- v1 = s·(127 − m): clearing magnitude bits moves it away from zero.

The assignment comes from a fixed seed, so the device recomputes it at startup and doesn't store it (on the ESP32 this took 16 ms and 6.5 KB of RAM, paper). For every pair of stored byte and integer target, the closest reachable byte is computed once and kept in a table: 256 bytes × 255 targets per decoder.

### 2. Training against the stored bytes

The server keeps real-valued weights and starts from the bytes currently on the device. In the forward pass, each weight is replaced by its closest reachable value. In the backward pass the gradient goes straight through that replacement (the straight-through estimator). The author describes it as quantization-aware training where every weight has its own set of allowed values. Weights that can still move learn to make up for weights that can't.

### 3. Changing at most 10% of the weights

To keep the download small, at most a fraction f = 10% of the weights may change. The server runs 10 trial passes and, for each weight, adds up the estimated loss reduction −g·Δw over all steps. Among weights whose stored byte changed, it picks at most 10% with the largest positive sums. Then it restores the previous weights and trains again with everything else frozen. This is one of the two selection criteria from [Deep Partial Updating](https://arxiv.org/abs/2007.03071).

### 4. Auxiliary parameters in blank flash

Constrained weights alone were not enough: in the author's first design, they were not better than simply retraining a few free parameters. So each update also retrains the per-channel gain and offset, the output bias and the last layer. These "auxiliary parameters" are about 2% of the weights (12% for the DS-CNN) and are written to blank flash, where the bit rule doesn't bite. When the blank slots run out, the device sums the stored changes into a second area, which does need an erase. For the larger network this costs about 3 erases per update, compared with 67 for the full update (paper's calculation).

### 5. An installer that survives power loss

Writing the same update twice leaves the same bits as writing it once, so an interrupted install can simply be repeated. The device verifies the download, writes the auxiliary parameters to a blank slot, clears bits page by page with read-back, then checks all weights and marks the update complete. The bank in use is never erased, so a full copy of the auxiliary parameters always exists.

## Code

Versions: Python 3.13, NumPy 2.5.3, `torch==2.16.0+cpu`, scikit-learn 1.9.1. The first script builds the reachable sets, the two decoders and the lookup table, and checks the paper's example.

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

The same byte means 56 under v0, which can only shrink toward 0, and 71 under v1, which can only grow toward 127. The second part is my own stress test, not from the paper: every weight asks for a random move with standard deviation 8 levels (mean size about 6.4) and gets the closest reachable value. Even at the first update the average miss is about 4 levels, and it grows as set bits run out (3.4 → about 1.5 per byte after 12 updates). Blind rounding throws away most of the requested change. This is why the network has to be trained *for* the reachable values, or at least have free parameters retrained after rounding.

The second script is a small simulation in the spirit of the paper, not a reproduction of it. It uses scikit-learn's 8×8 digits. The base model learns digits 0–5, and four updates each add one digit, with replay of all earlier training data. The main weights are two int8 layers (64×256 and 256×256, 81,920 bytes = 20 blocks of 4 KB). The auxiliary parameters are the per-channel gain and offset and the last layer, kept in float32 here (the paper sends them as 8-bit changes). It compares the same four kinds of update as the paper's Table III, minus DPU.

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

Accuracy is on the test images of all digits seen so far, averaged over 5 seeds (3 to 7 minutes on 2 vCPUs in my runs). The pattern matches the paper's on a much easier task. The full update changes about 69% of the bytes and has to erase all 20 blocks every time. InPlace and rounding-plus-retraining never set a bit, so they erase nothing, and their final accuracy is within about half a point of the full update. With a seed standard deviation of 0.4–0.6 that gap is not clearly resolved. Retraining only the auxiliary parameters costs about 2 points. InPlace writes far fewer bytes than rounding (7,560 vs 17,162), because of the 10% limit. My simulation checks only the bit arithmetic and the training side: no flash chip, no power loss, no bank switching.

## What the paper measured

All numbers in this section are the paper's.

- **Accuracy, with replay and the 10% limit (Table III).** On the larger network (277,920 weights, 25 words from Speech Commands, 17 updates, 10 seeds), InPlace reached 95.8% on all data seen, against 95.9% for the full update: a difference of −0.07 points (95% CI −0.21 to +0.06). On the DS-CNN from MLPerf Tiny it was 0.75 points lower, and on three small networks 1.11 points lower.
- **Erases and download.** InPlace erased 0 weight blocks. On the larger network the full update and DPU each erased 1,139 blocks per sequence of 17 updates. InPlace's compressed download was 25 KB per update, against 115 KB for the full update and 37 KB for rounding.
- **Rounding after training.** Without retraining the auxiliary parameters, rounding reached only 88.2% in tuning on the small networks, against 91.8% for InPlace. With the retraining, the two were within 0.5 points on all seen data. The honest summary, which the paper gives itself, is that the main remaining advantage of InPlace over rounding is a 9–49% smaller download.
- **On a real board.** On one ESP32 with a 4 MB flash chip, the installer recovered from 889 incomplete writes, 244 incomplete erases and repeated unplugging of the USB cable without a single incorrect model. After each of 24 updates, a 52,608-weight digit network ran from flash, and all 2,880 predictions matched the server. The two decoders made inference 7% slower (31.5 ms vs 29.3 ms).
- **A surprise about the chip.** In 318 of 570 interrupted erases, the block had *more* zeros than before, which suggests the chip programs a block to zero before erasing it. An earlier bank-switching procedure built on the opposite assumption failed in 5 of 6 simulated runs once this behaviour was modelled, and was replaced.

## Trade-offs and limitations

- **The budget runs out.** Cleared bits never come back. Without replay and without the 10% limit, about 23,000 weights changed in the first of 50 updates and about 120 in the last, and accuracy fell behind the full update (paper). A device will need an occasional full rewrite. How often is open: the hypothesis that tested a rewrite every 10th update was inconclusive.
- **Hardware requirements.** The flash must allow several program operations on a page between erases. Flash encryption must be off, and flash with per-word error-correcting codes that block a second program won't work. Some datasheets only describe programming erased bytes.
- **No rollback.** The old version is overwritten bit by bit, so the device can't return to it.
- **Scale.** The largest network had 0.28 million weights, only two architectures were tested, and replay runs stopped at 25 updates. Results come from one board and one flash chip, and flash wear and energy were not measured. Fewer erases do not automatically mean longer flash life.
- **Cheaper alternatives may be enough.** If download size matters most, retraining only the auxiliary parameters was 0.4–2.1 points worse than InPlace but its download was 2–6× smaller (paper). If erases are fine, DPU was slightly more accurate.
- **Provenance.** This is a single-author preprint, not yet peer reviewed. Its hypotheses were recorded before the final runs, and the 13 that were not supported are reported too. The acknowledgment says Claude was used to search the literature, develop the method, write code and draft the text.

## Takeaways

- InPlace trains against the bytes already on the device, so NOR flash never has to set a bit: each weight uses its closest value reachable by clearing bits, with a straight-through gradient, two decoders so weights can grow or shrink, and a 10% change limit.
- A few free "auxiliary" parameters in blank flash matter a lot. With them, even plain rounding after training came close to InPlace. Without them, rounding lost several points.
- On the paper's largest network, accuracy matched a full update within −0.07 points with zero weight-block erases. My toy digits simulation showed the same shape: zero erases, about half a point behind a full update.
- The approach fits devices that get a moderate number of updates between full rewrites and can't keep a second copy of the model.

## References

- S. M. Mahbub Uddin Ahmed. "In-Place Updating of Neural Network Weights in NOR Flash Memory Without Erase Operations." arXiv:2612.48998, 2026. https://arxiv.org/abs/2612.48998
- A. Buck, K. Ganesan, N. Enright Jerger. "FlipBit: Approximate Flash Memory for IoT Devices." HPCA 2024. https://www.eecg.utoronto.ca/~enright/buck-hpca2024.pdf
- Z. Qu, C. Liu, L. Thiele. "Deep Partial Updating: Towards Communication Efficient Updating for On-device Inference." ECCV 2022, arXiv:2007.03071. https://arxiv.org/abs/2007.03071
- B. Jacob et al. "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference." arXiv:1712.05877. https://arxiv.org/abs/1712.05877
- Y. Bengio, N. Léonard, A. Courville. "Estimating or Propagating Gradients Through Stochastic Neurons for Conditional Computation." arXiv:1308.3432. https://arxiv.org/abs/1308.3432
- scikit-learn `load_digits` documentation. https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html
