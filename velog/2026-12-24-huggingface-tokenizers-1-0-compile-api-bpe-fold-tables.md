---
title: "Hugging Face tokenizers 1.0: compile() API, 빠진 기능들, 그리고 BPE를 건너뛰는 fold 테이블"
tags: [ml, tokenizers, data-pipelines, llm-inference]
english_post: /blog/huggingface-tokenizers-1-0-compile-api-bpe-fold-tables/
---

토큰화는 모든 학습·추론 작업의 맨 앞단에 있고, 파이썬 스택에서는 대부분 Hugging Face의 `tokenizers` 라이브러리가 그 일을 합니다. 2026년 12월 15일(UTC) PyPI에 1.0.0 버전이 올라왔고, 다음 날 나온 발표 글은 꽤 큰 약속을 합니다. 0.23보다 최대 50배 빠르고, 네이티브 라이브러리 크기는 절반 정도이며, 인코딩의 99.99%에서 0.23과 같은 토큰 id를 낸다는 것입니다.

데이터 파이프라인이나 서빙 스택을 관리한다면 알아 둘 것이 두 가지입니다. 첫째, 1.0은 그냥 버전만 올리면 되는 업그레이드가 아닙니다. 파이썬 API가 새로 설계되었고, 오프셋이나 학습처럼 데이터 파이프라인이 기대는 기능 일부가 아직 1.0에 없습니다. 둘째, 속도 향상의 상당 부분은 BPE에 대한 단순한 아이디어에서 나오고, 이는 파이썬 50줄 정도로 직접 확인할 수 있습니다. 이 글은 두 가지를 모두 다룹니다. CPU에서 마이그레이션을 직접 해 보고, 0.23.3과 id를 비교하고, BPE 지름길에 관한 발표 글의 핵심 수치 하나를 정확히 재현했습니다.

## 배경: 토크나이저가 호출마다 하는 일

`tokenizer.json`은 하나의 파이프라인을 기술합니다. 노멀라이저가 텍스트를 정리합니다. 추가 토큰(`<|endoftext|>` 같은 스페셜 토큰)을 먼저 찾아냅니다. 프리토크나이저가 나머지 텍스트를 "프리토큰(pre-token)"으로 나누는데, 보통 GPT-2의 `'s|'t|... ?\p{L}+| ?\p{N}+|...` 같은 정규식을 씁니다. 그다음 모델이 프리토큰을 하나씩 따로 인코딩합니다. 바이트 레벨 BPE(GPT-2, Llama 3, Qwen 등 요즘 LLM 대부분)라면 프리토큰을 바이트로 쪼갠 뒤, 병합 순위(rank)가 가장 낮은 인접 쌍을 더 이상 적용할 병합 규칙이 없을 때까지 반복해서 합칩니다. 마지막으로 포스트프로세서가 `[CLS]` 같은 템플릿 토큰을 붙입니다.

0.x에서는 `Tokenizer` 객체 하나가 이 설정을 들고 있으면서 인코딩도 직접 했습니다. 반환되는 `Encoding`에는 토큰 문자열, 오프셋, 단어 id, 오버플로 윈도 같은 정렬(alignment) 정보가 가득했습니다. 이 풍부함 덕분에 기준 구현이 될 수 있었지만, 호출할 때마다 정규식 매칭, 해시맵 조회, 메모리 할당 비용을 치러야 했다는 뜻이기도 합니다.

## API에서 바뀐 것

마이그레이션 가이드는 1.0을 "a ground-up redesign"이라고 부릅니다. 가장 눈에 띄는 변화는 편집 가능한 설정과 인코더가 두 객체로 나뉜 것입니다. `Tokenizer`는 `tokenizer.json`을 불러오고 편집하는 역할이고, `tokenizer.compile()`이 읽기 전용 `CompiledTokenizer`를 만듭니다. `encode`, `encode_batch`, `tokenize`, `decode`, `decode_tokens`, `decode_stream`은 이 컴파일된 객체에서 호출합니다. 컴파일한 뒤 `Tokenizer`를 고쳤다면 `compile()`을 다시 불러야 합니다.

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

첫 줄에는 조용한 변화가 하나 보입니다. GPT-2의 `tokenizer.json`은 `ByteLevel` 프리토크나이저를 쓰는 1.0 포맷 파일입니다. v1은 이것을 메모리에서 자체 표준인 2.0 포맷으로 변환합니다. 변환 후에는 `ByteLevel`이 평범한 정규식 `Split`이 되고, 바이트 레벨 인코딩은 BPE 모델의 속성(`byte_level=True`)이 됩니다. 가이드에는 다른 변환도 정리되어 있습니다. `Metaspace`는 피스 노멀라이저와 `Split`으로 나뉘고, `BertProcessing`, `RobertaProcessing`, `Sequence` 포스트프로세서는 `TemplateProcessing`으로 바뀝니다.

마이그레이션 가이드에 나온 그 밖의 호환성 깨짐은 다음과 같습니다.

- `Encoding`에는 `ids`, `type_ids`, `attention_mask`, 그리고 PyTorch·NumPy·JAX용 `*_dlpack` 내보내기만 남았습니다. 토큰 문자열이 필요하면 `compiled.tokenize(text)`를 호출합니다.
- 문장 쌍은 튜플 하나로 넘깁니다. `encode(a, b)`가 아니라 `compiled.encode((a, b))`입니다. `is_pretokenized`, `decode_batch`, `num_special_tokens_to_add`, `from_buffer`는 없어졌습니다.
- `enable_padding()`과 `enable_truncation()`은 `Padding`, `Truncation` 객체로 대체되었습니다. 컴파일 전에 `Tokenizer`에 설정하거나, 호출할 때마다 넘깁니다.
- `TOKENIZERS_PARALLELISM`은 더 이상 읽지 않습니다. `tokenizers.set_max_threads()`를 씁니다.
- `DecodeStream`은 컴파일된 토크나이저에 묶이므로 `step()`에는 다음 id만 넘깁니다.

로드맵 페이지에는 1.0에 아예 없는 기능이 정리되어 있습니다. 오프셋과 정렬 정보(`offsets`, `word_ids`, `sequence_ids`, `char_to_token`)는 계획되어 있고, 그전까지 토큰을 원문 위치로 되돌려야 한다면 0.23을 계속 쓰라고 안내합니다. stride를 둔 잘라내기와 그로 생기는 오버플로 윈도, 그리고 학습(`tokenizers.trainers`, `Tokenizer.train`)도 마찬가지입니다. 학습은 0.23으로 한 뒤 저장한 파일을 1.0에서 불러오는 방법을 권합니다. BPE dropout과 Unigram 샘플링은 다시 들어올지 "not decided" 상태이고, dropout이 0보다 큰 `tokenizer.json`은 로드에 실패합니다.

생태계도 아직 따라오지 못했습니다. 발표 글에 따르면 transformers는 빠진 기능 일부가 필요해서 여전히 0.23을 씁니다. 실제로 어떤 일이 생기는지 확인해 봤습니다. 확인 시점에 PyPI 최신 릴리스였던 transformers 5.27.1은 `tokenizers<0.24.0,>=0.23.1`을 선언합니다. 새 가상환경에서 `pip install -U tokenizers`를 실행하자 충돌에 대한 resolver 경고만 출력한 채 1.0.0을 그대로 설치했습니다. 그 뒤로는 `import transformers`가 버전 검사에서 `ImportError`를 내며 실패했습니다. transformers가 깔린 환경이라면 transformers가 1.0을 지원할 때까지 `tokenizers<0.24`로 고정하고, 1.0은 별도 환경에서 쓰는 편이 안전합니다.

## 빨라지는 원리: fold 테이블, 단어 캐시, 병합 루프

발표 글의 기술 해설에는 최적화 일곱 가지가 나옵니다. 그중 bitcannon이라는 SIMD 프리토크나이저는 정규식 엔진을 돌리는 대신 GPT-2, cl100k, o200k, Tekken, Kimi K2의 분할 패턴을 64바이트 비트스트림 위의 불 연산으로 적용합니다. 어휘 조회에는 PtrHash 완전 해싱을 쓰고, 인코딩 핫 패스에서는 힙 할당이 일어나지 않습니다. 그중 가장 이해하기 쉬운 아이디어는 BPE 앞단에 있습니다. 각 프리토큰은 비용이 싼 순서대로 세 경로를 시도합니다.

1. **Fold.** 로드 시점에 v1은 어휘의 모든 항목에 대해 그 텍스트로 병합 루프를 한 번씩 돌려 봅니다. 결과가 정확히 자기 자신으로 합쳐지면 foldable로 표시합니다. 인코딩 시점에 프리토큰 텍스트가 foldable 항목과 같으면 병합 없이 바로 그 id를 냅니다.
2. **단어 캐시.** 스레드마다 최근에 병합한 프리토큰 65,536개를 Swiss table 구조의 캐시에 보관합니다.
3. **병합 루프.** 나머지는 모두 BPE를 돌립니다. 1.0.0 소스를 보면, 첫 내용 바이트가 ASCII인 단어는 24바이트까지, 그 밖의 단어는 8바이트까지 단순한 재스캔 루프로 처리하고, 더 긴 단어는 우선순위 큐로 보냅니다. 이렇게 나눈 이유는 발표 글의 벤치마크에 나옵니다. 12바이트까지는 루프가 4%~19% 빠르고, 28바이트에서는 큐가 1.6배, 51바이트에서는 3배 빠릅니다.

발표 글은 GPT-2에서 "49,912 of its 50,257 tokens are foldable"이라고 하고, 영어 텍스트에서는 프리토큰 10개 중 9개가 fold되고 병합 루프까지 가는 것은 3%뿐이라고 합니다. 두 주장 모두 라이브러리 없이 확인할 수 있습니다. 정확한 규칙은 1.0.0 소스의 `BpeModel::prove_fold`에 있습니다. 프리토큰은 항상 문자열 조각이므로 항목의 바이트가 유효한 UTF-8이어야 하고, 그 텍스트를 병합했을 때 정확히 그 항목이 나와야 foldable입니다. 1바이트 항목은 당연히 foldable입니다. 아래 스크립트는 이 규칙을 교과서적인 BPE로 적용한 뒤, *오만과 편견*(Project Gutenberg #1342)의 프리토큰이 세 경로 중 어디로 가는지 셉니다. 이 결과를 믿기 전에, 이 BPE와 GPT-2 정규식 조합이 책의 비어 있지 않은 11,883줄 전부에서 tokenizers 0.23.3과 같은 id를 낸다는 것을 먼저 확인했습니다.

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

숫자가 발표 글과 정확히 일치합니다. fold되지 않는 345개 항목은 그 자체로는 유효한 UTF-8이 아닌 바이트열 344개(GPT-2가 `¡`, `¢`, … 로 표시하는 단독 연속 바이트 등)와, BPE가 여러 조각으로 나누는 `<|endoftext|>`입니다. 나머지 GPT-2 토큰은 모두 단어 하나로 통째로 도달할 수 있습니다. 소설 전체에서는 프리토큰의 91.3%가 fold되고 2.3%만 병합 루프까지 가므로, 발표 글의 "10개 중 9개"와 "3%"에 들어맞습니다. 캐시 열은 아무것도 축출되지 않는다고 가정했는데, 여기서는 문제가 없습니다. 병합 루프까지 가는 서로 다른 단어가 3,908개뿐이라 65,536개 용량에 한참 못 미치기 때문입니다. 발표 글에 따르면 중국어와 러시아어 텍스트는 사정이 크게 달라서 프리토큰의 16%~54%가 병합 루프를 거칩니다. 그래서 영어가 아닌 텍스트에서는 속도 향상이 fold보다 캐시와 병합 엔진에 더 많이 달려 있습니다.

## 내 데이터로 동일성과 속도 확인하기

99.99%라는 수치는 대규모 조사에서 나왔습니다. Hub에서 다운로드가 가장 많은 모델 50,000개에서 서로 다른 토크나이저 3,611개를 뽑아, FineWeb 문서와 채팅 대화로 0.23.3과 비교했습니다. 차이는 BERT 계열 토크나이저의 드문 문자 체계에 몰려 있었고, 갱신된 구두점·유니코드 테이블 때문이었습니다. 안심이 되는 결과지만, 결국 중요한 것은 내 코퍼스입니다. 아래 스크립트는 두 버전에서 수정 없이 돌아가므로, 각 버전을 별도 가상환경에 설치하고 id를 비교하면 됩니다.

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

실행 환경은 2.30 GHz 2코어 Intel Xeon VM, Python 3.13.18이었고, 파이썬에서 줄마다 `encode`를 한 번씩 호출했으므로 호출당 오버헤드가 포함되어 있습니다. 반복 실행해도 차이는 몇 퍼센트 안쪽이었습니다. 이 환경에서 1.0은 캐시가 빈 첫 패스에서 약 14배, 캐시가 찬 상태에서 약 15배 빨랐습니다. 발표 글의 "최대 50배"보다는 작은데, 그 수치는 Rust 벤치마크 도구 tokbench로 AMD EPYC 7R13에서 잰 것이고 언어와 토크나이저에 따라 달라집니다. 그래도 개선 폭의 자릿수는 같습니다. Qwen/Qwen3-0.6B와 google-bert/bert-base-multilingual-cased 토크나이저로도 같은 책과, 태국어·한국어 위키백과의 각 언어 문서를 돌려 봤습니다. 토크나이저/텍스트 조합 아홉 개 모두 두 버전에서 id가 같았습니다. 설치된 네이티브 라이브러리도 Linux x86-64에서 11.3 MB에서 5.2 MB로 줄어, 발표 글의 "2.1× smaller"와 맞았습니다.

## 트레이드오프와 업그레이드 시점

인코딩·디코딩만 하는 작업이라면 지금 올려도 좋습니다. 사전학습 데이터를 배치로 토큰화하거나, 서빙 쪽에서 프롬프트를 인코딩하거나, 엣지·브라우저에 배포하는 경우입니다. 1.0은 Node.js와 WebAssembly 바인딩도 함께 내놓았고, 발표 글에 따르면 `tokenizers-wasm` 패키지는 압축을 풀어도 2 MB가 안 됩니다. 다만 먼저 위처럼 내 데이터 샘플로 id를 비교해 보세요. 특히 BERT 계열 토크나이저를 라틴 문자가 아닌 텍스트에 쓴다면 꼭 확인해야 합니다.

NER, 스팬 추출, 하이라이트처럼 오프셋이 필요하거나, 긴 문서를 stride 윈도로 나누거나, 토크나이저를 학습하거나, BPE dropout을 쓰거나, transformers를 import하는 코드가 있다면 기다리는 편이 낫습니다. 업그레이드는 버전 숫자만 바꾸는 일이 아니라 코드 마이그레이션이기도 합니다. `compile()`, 튜플로 넘기는 문장 쌍, `Padding`·`Truncation` 객체, 환경 변수 대신 `set_max_threads`를 모두 손봐야 합니다.

성능 면의 주의점도 있습니다. 병렬화 방식이 달라졌습니다. 발표 글에 따르면 스페셜 토큰이 없는 긴 문자열 하나는 한 스레드에서 처리되는 작업 하나입니다. 스페셜 토큰 위치에서만 잘라야 id가 같다는 것이 보장되기 때문입니다. 작은 입력(8 KiB 미만 배치나 16 KiB 미만 문자열)도 한 스레드에 머뭅니다. 스레드 풀이 생긴 뒤 fork된 프로세스는 단일 스레드로 인코딩합니다. 거대한 문서 하나를 `encode`할 때 병렬로 돌기를 기대했다면, 직접 나누거나 `encode_batch`를 쓰세요.

## 정리

- tokenizers 1.0.0(PyPI, 2026년 12월 15일, Python 3.11 이상)은 API를 편집 가능한 `Tokenizer`와 읽기 전용 `CompiledTokenizer`로 나눴고, `Encoding`에는 이제 id, type id, attention mask만 들어 있습니다.
- 오프셋, stride 윈도, 학습은 계획되어 있지만 1.0에는 없습니다. transformers 5.27.1은 여전히 `tokenizers<0.24`를 요구하며, 1.0이 설치되어 있으면 import에 실패합니다.
- 핵심 BPE 지름길은 단순합니다. GPT-2 어휘 50,257개 중 49,912개는 병합하면 자기 자신으로 돌아오므로, 그중 하나와 같은 프리토큰은 BPE를 아예 돌지 않습니다. 영어 소설에서는 이것이 프리토큰의 91%를 차지합니다.
- 제 CPU 실행에서는 토크나이저 세 개와 문자 체계 세 가지에서 id가 0.23.3과 완전히 같았고, 파이썬에서 인코딩 속도는 약 14~15배 빨랐습니다. 전환하기 전에 내 데이터로 동일성과 속도를 확인하세요.

## 참고 자료

- https://huggingface.co/blog/tokenizers-v1-release — 발표 글과 기술 해설 (2026년 12월 16일)
- https://huggingface.co/docs/tokenizers/main/en/migration — Migrating to Tokenizers v1
- https://huggingface.co/docs/tokenizers/main/en/roadmap — v1에 없는 기능과 대안
- https://huggingface.co/docs/tokenizers/main/en/getting-started/python — Python 퀵스타트
- https://pypi.org/project/tokenizers/1.0.0/ — 릴리스 파일과 1.0.0 소스 배포판 (`tk-encode/src/models/bpe/model.rs`)
- https://pypi.org/project/transformers/5.27.1/ — tokenizers 의존성 고정
- https://huggingface.co/openai-community/gpt2 — GPT-2 `tokenizer.json`
- https://www.gutenberg.org/ebooks/1342 — 오만과 편견, 테스트 텍스트
- https://th.wikipedia.org/wiki/ภาษาไทย 및 https://ko.wikipedia.org/wiki/한국어 — 동일성 확인용 추가 테스트 텍스트
