---
title: "프롬프트에서 그대로 복사하기: 부분 문자열 제약 디코딩은 토큰이 아니라 바이트 위에서 동작해야 한다"
tags: [ml, llm, constrained-decoding, tokenization]
english_post: /blog/substring-constrained-decoding-token-misalignment/
---

언어 모델에게 "지문에서 답을 그대로 복사하라"고 해도 모델은 자주 말을 바꿉니다. 대소문자를 바꾸거나, 이름을 정규화하거나, 굴절 어미를 떨어뜨립니다. 제약 디코딩(constrained decoding)이 당연한 해결책처럼 보입니다. 매 스텝마다 출력이 지문의 부분 문자열에서 벗어나게 만드는 토큰을 모두 가리면, 구조상 복사가 보장되기 때문입니다.

2026년 12월 17일에 올라온 논문은 이 마스크를 만드는 가장 당연한 방법이 조용히 망가져 있다는 것을 보여 줍니다. Brno University of Technology의 Martin Docekal, Martin Fajcik, Pavel Smrz가 쓴 [Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding](https://arxiv.org/abs/2612.28536)은, 기존의 부분 문자열 제약 방법들처럼 제약을 지문 *자신의 토큰 시퀀스* 위에 만들면 어떤 일이 생기는지 측정합니다. SQuAD에서 greedy 디코딩으로 여섯 모델을 평균하면 exact match가 47.4에서 15.2로 떨어집니다. 같은 제약을 *바이트* 위에 만들면 48.6이 됩니다.

이 글에서는 그 이유를 설명하고, 두 제약을 Python으로 다시 구현하고, 논문의 핵심 진단 수치를 정확히 재현하고, Qwen2.5-0.5B-Instruct로 CPU에서 작은 실험을 돌려 봅니다. 논문의 수치라고 밝힌 것은 논문에서 인용한 것이고, 나머지는 제가 직접 돌린 결과입니다.

## 배경: 부분 문자열, 오토마톤, 토큰

텍스트 `c`의 모든 부분 문자열의 집합은 정규 언어입니다. 이를 정규식으로 쓰면 텍스트 길이에 대해 제곱으로 커지지만, 훨씬 좋은 구조가 있습니다. 바로 **suffix automaton**(Blumer et al., 1985)입니다. `c`의 부분 문자열을 정확히 받아들이는 가장 작은 결정적 오토마톤이고, 길이 `n`인 텍스트에 대해 상태가 최대 `2n − 1`개이며 O(n) 시간에 온라인으로 만들 수 있습니다. 시작 상태에서 출발하는 모든 경로는 부분 문자열 하나를 나타내고, 모든 부분 문자열은 그런 경로 하나에 대응합니다.

논문이 "전통적" 방식이라고 부르는 접근은 원문을 한 번 토크나이즈해 정규 토큰 시퀀스 `t_c`를 만들고, 모델이 `t_c`의 연속 구간만 내도록 합니다. SEAL, RICHES, RetroLLM 같은 부분 문자열 제약 검색·RAG 방법은 토큰 시퀀스 위의 FM-index로 이를 구현합니다. 동시기 연구인 Signé et al.(2026)은 문맥 토큰 위의 suffix tree를 씁니다.

문제는 바이트 수준 BPE 토크나이저가 같은 문자열도 주변에 따라 다르게 자른다는 점입니다. 본문 속 단어는 대부분 앞의 공백과 함께 하나의 토큰이 됩니다. 출력 맨 앞에 오는 짧은 답에는 앞 공백이 없으니 다르게 토크나이즈됩니다. 논문의 표기로 허용되어야 할 집합은 다음과 같습니다.

```text
T = { t in V* : dec(t) is a substring of c }
```

그런데 토큰 수준 오토마톤은 `T` 가운데 우연히 `t_c`의 연속 구간인 것만 받아들입니다. 논문은 이 차이를 **토큰 불일치 문제**(token misalignment problem)라고 부르며, 이 용어를 문법 제약 전반에서 이 문제를 다룬 Beurer-Kellner et al.(2024)에게서 가져왔다고 밝힙니다.

## 차이 측정하기: SQuAD 답의 23.4%만 도달 가능하다

논문의 Table 12는 수정(fix) 없이 SQuAD 정답을 *아예* 만들어 낼 수 있는 비율을 셉니다. 정답이 문맥 안에서 나타나는 위치 중 하나가 문맥 토큰화의 토큰 경계에서 시작하고 끝나야만 도달할 수 있습니다. 결과는 여섯 모델의 토크나이저 모두에서 23.4%입니다. LegalBench 정의 추출에서는 평균 83.8%인데, 정의되는 용어가 대부분 따옴표 안에 있어서 문맥에서도 새 토큰으로 시작하기 때문입니다.

이건 모델 없이도 확인할 수 있습니다. 스크립트는 논문과 같은 표본을 씁니다. SQuAD v1.1 validation을 `shuffle(seed=42)`한 뒤 앞의 2,000문항이며, 저자들의 `squad.py`와 같은 호출입니다.

이 글의 모든 스크립트 환경: Python 3.13.18, torch 2.16.0+cpu, transformers 5.27.1, tokenizers 0.23.3, datasets 5.2.0, CPU 코어 2개.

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

논문의 수치와 정확히 같습니다. (`Ġ`는 바이트 수준 BPE 어휘에서 앞 공백을 표시하는 문자입니다.) 예시가 메커니즘을 보여 줍니다. 지문 속 이름은 공백을 포함한 토큰 `ĠHor`로 시작합니다. 토큰 수준 제약은 공백이 붙은 `' Horace Walpole'`은 낼 수 있지만 `'Horace Walpole'`은 절대 낼 수 없습니다. 후자도 지문의 부분 문자열이지만, 지문 토큰의 연속 구간은 아니기 때문입니다.

## 해결책: 바이트 오토마톤을 토큰 전이로 컴파일하기

논문의 방법은 suffix automaton을 원문의 **바이트** 위에 만듭니다(BPE 토큰이 UTF-8 문자 하나를 쪼갤 수 있으므로 바이트 단위여야 합니다). 그런 다음 토크나이저마다 한 번 만들어 두는 어휘의 바이트 수준 prefix tree(trie)를 이용해 이 오토마톤을 토큰 전이로 컴파일합니다. 각 오토마톤 상태에서 trie와 오토마톤을 한 바이트씩 함께 따라가다가, 지금까지 읽은 바이트가 완전한 토큰이 되면 `state --token--> destination` 전이를 기록합니다. 따라서 어떤 토큰은 그 바이트가 원문의 부분 문자열을 이어 갈 때 정확히 허용되며, 원문 자체의 토큰이 어디서 잘렸는지는 상관없습니다.

논문의 Algorithm 1은 이 탐색을 위상 순서로 진행하면서 `(trie node, origin state)` 쌍의 frontier를 들고 다닙니다. Appendix B는 컴파일이 시간과 공간 모두 O(n)임을 보입니다. suffix automaton의 상태는 최대 `2n − 1`개이고, 오토마톤이 결정적이므로 출발 상태 하나가 trie 노드 하나당 frontier 항목을 최대 하나만 만들며, trie 크기와 256바이트 알파벳은 `n`과 무관하기 때문입니다.

바이트를 고려한 부분 문자열 제약이 처음은 아닙니다. Guidance에는 매 디코딩 스텝마다 바이트 위에서 매칭하는 전용 substring 구문이 있고, Koo et al.(2024)은 범용 오토마톤 프레임워크 안에서 부분 문자열을 지원합니다. 다만 논문에 따르면 후자의 부분 문자열 비용은 분석된 적이 없습니다. 이 논문에서 새로운 부분은 원문마다 디코딩 전에 한 번, 선형 시간에 끝나는 컴파일입니다.

아래 제 구현은 같은 탐색을 각 상태에서 출발하는 깊이 우선 탐색으로 합니다. 같은 전이를 같은 최악 경계로 만들지만 상태 사이에 작업을 공유하지는 않습니다. 수정 없는 기준선은 같은 `SuffixAutomaton` 클래스를 바이트 대신 토큰 id 위에 돌린 것입니다.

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

프롬프트와 "end-of-sequence는 항상 허용한다"는 규칙은 저자들의 SQuAD 실험에서 그대로 가져왔습니다. 스크립트 자체는 제가 다시 구현한 것입니다. 저자들의 저장소([KNOT-FIT-BUT/extractively_guided_decoding](https://github.com/KNOT-FIT-BUT/extractively_guided_decoding), 퍼블릭 도메인)에는 Hugging Face `LogitsProcessor` 형태의 실제 구현과 함께 speculative copying, 대소문자 무시 매칭, 아래에서 설명할 태그 모드가 들어 있습니다.

`compile_tokens`를 믿기 전에 brute force와 비교했습니다. SQuAD 문맥 세 개에서 무작위 접두사 `w` 45개(빈 접두사 포함)에 대해, 허용 토큰 집합은 151k 토큰 어휘 전체를 훑어 계산한 `{t : w + bytes(t)가 c에 나타남}`과 같아야 합니다. 불일치는 0건이었습니다.

## 실행: CPU에서 SQuAD 200문항

`python egd.py 200`은 같은 SQuAD 표본의 앞 200문항에 대해 세 설정을 모두 돌립니다. 일반 greedy 디코딩(plain), 토큰 수준 제약("no fix"), 바이트 수준 제약("fix")입니다. 코어 2개에서 대략 50분 걸렸고, 대부분은 문항마다 세 번 부르는 `generate`에 쓰였습니다. 모델 로딩 진행 표시줄을 뺀 출력입니다.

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

읽는 법:

- **토큰 수준 제약은 논문이 설명한 방식 그대로 실패합니다.** Walpole 문항과 1890 문항을 보세요. 모델이 시작하고 싶은 단어는 지문에서 앞 공백과 붙어 있어서, 평소의 첫 토큰이 가려집니다. 공백이 붙은 변형은 허용되지만, 그걸 골라도 exact match는 실패합니다. 여기서 모델이 고른 최선의 허용 토큰은 문단의 첫 단어였는데, 지문에서 앞 공백이 없는 몇 안 되는 단어 중 하나입니다. 일단 거기서 시작하면 greedy 디코딩은 64토큰 한도나 문단 끝까지 계속 복사합니다. 논문도 앵커 벤치마크에서 같은 실패를 보고합니다(아래 참고). 터치다운 문항에서는 지문 속 이름이 `ĠJonathan ĠStewart`이므로 `Jonathan`으로 출력을 시작할 수 없습니다. Qwen2.5는 숫자를 한 자리씩, 공백은 별도 토큰으로 토크나이즈하므로 점수 `10`은 도달 가능하고, 모델은 그것을 복사합니다.
- **바이트 수준 제약은 모델이 하려던 말을 유지하면서 그대로 복사되게 만듭니다.** exact match는 27.0%(plain), 16.0%(no fix), 28.5%(fix)입니다. 제약을 건 출력은 전부 문맥의 부분 문자열이지만, plain 출력은 63.5%만 그렇습니다.
- **수정이 모델을 더 똑똑하게 만들지는 않습니다.** Walpole 문항에서 plain과 fix 출력은 같은 오답을 내고, 이제 그 오답을 정확히 인용할 뿐입니다.
- **문단 수준에서는 컴파일 비용이 작습니다.** 순수 Python으로 SQuAD 문맥당 5.7 ms이고, 토큰 수준 오토마톤은 0.6 ms입니다.

비교하자면 논문의 Qwen2.5-0.5B-Instruct 행(2,000문항, greedy, GPU에서 bf16)은 EM 20.6 / 11.2 / 24.1이고, plain 출력 중 부분 문자열인 비율은 53.2%입니다. 제 절대 수치가 더 높고, 200문항이라 불확실성이 위아래로 몇 포인트는 됩니다. 정밀도(CPU fp32)와 attention 커널도 다릅니다. 순서는 같고, no fix에서의 하락 폭도 비슷합니다(여기서는 −11.0, 논문은 −9.4).

## 논문이 보고하는 것

이 절의 수치는 모두 논문의 것이며, SQuAD 2,000문항과 instruction-tuned 모델 여섯 개(Qwen2.5-0.5B, Llama-3.2-3B, Qwen3.5-9B, GPT-OSS-20B, Olmo-3.1-32B-Instruct, Llama-3.3-70B; 가장 큰 두 모델은 4비트)에서 나왔습니다.

- **SQuAD.** greedy 디코딩의 평균 exact match는 제약 없음 47.4, 토큰 수준 제약 15.2, 바이트 수준 제약 48.6입니다. 제약 없는 디코딩 대비 +1.2는 Holm–Bonferroni 보정 후에도 유의합니다. 정규화 EM의 상승(+0.4)은 유의하지 않은데, 저자들은 이를 더 나은 구간을 고른 것이 아니라 "정확한 표면형을 재현한" 효과로 해석합니다. 제약 없는 greedy 디코딩과 비교한 상승 폭은 작은 모델에서 가장 큽니다. Qwen2.5-0.5B는 +3.5 EM, Llama-3.2-3B는 +1.7, 더 큰 모델은 0.1–1.0입니다.
- **LegalBench 정의 추출.** 여기서는 불일치가 거의 문제가 되지 않습니다(수정 없음 70.6, 수정 있음 71.3 EM). 정답의 83.8%가 어차피 도달 가능하기 때문입니다. 그래도 제약 자체는 제약 없는 greedy 디코딩보다 EM을 4.2 높입니다. 모든 출력이 부분 문자열이고, 제약 없는 greedy 디코딩은 89.3%입니다.
- **OARelatedWork-anchors**(새 벤치마크: 앵커와 그 양쪽 약 다섯 단어를 복사). 수정 없이 제약을 걸면 제약이 없을 때보다 *나쁩니다*. 문단에서 Hit 29.5 대 32.9, 긴 텍스트에서 4.9 대 14.2입니다. 예측의 64.5%가 문단 맨 앞에서 복사를 시작하고, 비어 있지 않은 예측의 43.0%가 문단 전체를 반환합니다. 수정을 하면 39.8과 22.2입니다.
- **UniversalNER.** 표준 F1은 떨어집니다(53.7 → 49.0). 하지만 표준 F1은 문장에서 위치를 찾을 수 없는 개체를 조용히 무시합니다. 이를 오류로 세는 strict F1은 43.6에서 46.5로 오르며, 상승 폭은 굴절이 많은 언어(크로아티아어, 러시아어, 슬로바키아어)에서 가장 큽니다. 제약 없는 모델이 이름을 기본형으로 쓰는 경향이 있기 때문입니다.

## 자유 형식 텍스트: 태그, 그리고 솔직한 부정적 결과

grounded generation에서 논문은 모델이 자유롭게 쓰게 하고, `<ext>…</ext>`로 표시한 구간만 제약합니다. 오토마톤은 여는 태그를 기다리는 자유 부분, 바이트 suffix automaton, 그리고 자유 텍스트로 돌아가는 닫는 태그로 이루어진 합성 오토마톤이 됩니다(Appendix C). 불일치는 태그 자체에도 문제를 일으킵니다. BPE가 태그 문자를 이웃 문자와 합치기 때문입니다.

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

`<`, `ext`, `>`라는 정확한 시퀀스만 기다리는 토큰 수준 매처는 `>"`나 `>.`를 알아보지 못합니다. 바이트 수준 컴파일은 자유 텍스트, 태그, 복사 텍스트의 경계를 가로지르는 토큰도 처리합니다. 모델당 100개 예시로 다시 돌려 본 결과, 수정이 없으면 응답의 13%에서만 제약이 실제로 적용되었다고 논문은 보고합니다.

저자들이 숨기지 않고 보고하는 결과도 있습니다. FACTS Grounding에서 태그 방식은 grounding 점수를 39.0에서 51.2로 올립니다(greedy, 수정 있음). 그런데 *제약 없이* 같은 태그 프롬프트만 쓰면 52.8이 나옵니다. 이득은 모델에게 인용하라고 요청한 데서 옵니다. 인용을 강제하면 그것이 원문 그대로라는 보장을 얻는 대신 1.6포인트를 잃습니다. OARelatedWork에서도 같은 양상이며, 제약을 건 응답의 56%에는 표시된 구간이 하나도 없습니다.

## 비용

논문 Appendix O의 수치로, Guidance 기준선이 쓰는 `llguidance` 매처와 CPU 단일 스레드에서 비교한 것입니다.

- **컴파일.** 미리 하는 일이 더 많습니다. 문단당 6.7 ms 대 3.1 ms, 32k 문자 이하 문서에서 793 ms 대 50 ms이며, 후자의 절반 이상은 CPython의 순환 가비지 컬렉터에 쓰입니다(컬렉터를 끄면 364 ms).
- **스텝당.** 구현이 Python인데도 마스크 계산은 `llguidance`보다 2–3배 빠릅니다(문단에서 28 대 53 µs, 긴 문서에서 58 대 166 µs).
- **GPU 엔드투엔드.** 출력 토큰당 시간은 측정 가능한 변화가 없었습니다(비율 1.00). 눈에 보이는 비용은 첫 토큰 전에 제약을 만드는 시간으로, 긴 문서당 0.86–1.36초입니다.

역시 바이트 위에서 매칭하는 Guidance는 강력한 기준선입니다(LegalBench에서 72.9 EM으로 최고). 논문은 Guidance가 가끔 너무 일찍 멈춘다고 지적합니다. 출력이 끝날 수 있는 시점이 되면, 허용된 토큰 중 최선을 고르는 대신 금지된 선택을 end-of-sequence로 바꾸기 때문입니다.

## 트레이드오프와 사용 시점

- **출력이 원문 그대로의 구간이어야 할 때 쓰세요.** 추출형 QA, 근거 인용, 조항 인용, 굴절이 많은 언어에서 개체 이름 복사 같은 경우입니다. 지금 구현이 `tokenizer.encode(source)`로 제약을 만든다면 이 버그가 있는 것이고, 23.4%라는 수치가 얼마나 나빠질 수 있는지 보여 줍니다.
- **모델이 더 똑똑해지기를 기대하지는 마세요.** SQuAD에 대한 논문의 해석은 이득이 더 나은 구간이 아니라 정확한 표면형에서 온다는 것입니다. grounded generation에서는 프롬프트가 모든 일을 했습니다.
- **바이트 수준 부분 문자열은 문자 수준 부분 문자열이 아닙니다.** 오토마톤은 여러 바이트로 된 UTF-8 문자 중간에서 시작하거나 끝나는 바이트 구간도 받아들입니다. 논문의 Appendix D가 이를 막는 제한을 제시하지만 실험에는 쓰지 않았습니다. Llama-3.2-3B의 개체 이름 네 개가 문자 중간에서 끝났습니다.
- **구조가 필요하면 범용 문법 엔진과 함께 쓰세요.** 논문의 방법은 문법 프레임워크가 아닙니다. UniversalNER에서는 CSV 형식이 아니라 개체 이름만 제약했습니다.
- **메모리.** 논문에서 어휘 구조는 토크나이저당 148 MiB(여섯 모델의 중앙값)이고, 긴 문서에서의 최대 메모리는 100 MiB로 `llguidance`의 28 MiB보다 큽니다.

## 정리

- 원문 자신의 토큰으로 만든 부분 문자열 제약은 유효한 답 대부분을 막습니다. 표본 SQuAD 답 중 23.4%만 도달 가능하며, Qwen2.5 토크나이저로 이 수치를 정확히 재현했습니다.
- suffix automaton을 바이트 위에 만들고 어휘 trie를 통해 컴파일하면, 모든 부분 문자열의 모든 토큰화를 선형 시간과 공간으로 허용할 수 있습니다.
- CPU에서 Qwen2.5-0.5B-Instruct로 SQuAD 200문항을 돌렸을 때, 토큰 수준 제약은 exact match를 27.0%에서 16.0%로 떨어뜨렸고 바이트 수준 제약은 28.5%로 올렸습니다. 이 모델에 대한 논문의 2,000문항 결과와 같은 순서입니다.
- 논문의 grounding 결과는 좋은 경고입니다. 이득은 모델에게 복사한 부분을 표시하라고 요청한 데서 나왔습니다. 제약이 더해 준 것은 정확도가 아니라 보장이었습니다.

## 참고 자료

- Docekal, Fajcik, Smrz. *Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding.* arXiv:2612.28536v1, submitted 2026-12-17. https://arxiv.org/abs/2612.28536
- 저자 코드(퍼블릭 도메인). https://github.com/KNOT-FIT-BUT/extractively_guided_decoding
- Beurer-Kellner, Fischer, Vechev. *Guiding LLMs The Right Way: Fast, Non-Invasive Constrained Generation.* arXiv:2403.06988. https://arxiv.org/abs/2403.06988
- Koo, Liu, He. *Automata-based constraints for language model decoding.* arXiv:2407.08103. https://arxiv.org/abs/2407.08103
- Blumer et al. *The smallest automaton recognizing the subwords of a text.* Theoretical Computer Science 40 (1985).
- Hugging Face의 SQuAD v1.1. https://huggingface.co/datasets/rajpurkar/squad
- Qwen2.5-0.5B-Instruct 모델 카드. https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- llguidance. https://github.com/guidance-ai/llguidance
