---
title: "ExecuTorch WebGPU: 브라우저 탭에서 PyTorch 모델을 GPU로 돌리기"
tags: [ml, executorch, webgpu, on-device]
english_post: /blog/executorch-webgpu-pytorch-models-in-the-browser/
---

지금 웹 페이지 안에서 신경망을 돌리려면 보통 변환부터 한다. PyTorch 모델을 ONNX로 바꿔 ONNX Runtime Web에 올리거나, TensorFlow 포맷으로 바꿔 TensorFlow.js로 돌린다. 변환을 한 번 거칠 때마다 연산자가 빠지거나 동작이 미묘하게 달라질 여지가 생긴다.

2026년 11월 10일, PyTorch 팀이 [ExecuTorch WebGPU: PyTorch Models on the GPU, in the Browser](https://pytorch.org/blog/executorch-webgpu-pytorch-models-on-the-gpu-in-the-browser/)라는 글을 올렸다. export한 PyTorch 프로그램을 [WebGPU](https://www.w3.org/TR/webgpu/)를 통해 GPU에서 실행하는 새 ExecuTorch 백엔드로, 브라우저와 네이티브 양쪽에서 동작한다. 핵심 메시지는 휴대폰용 ExecuTorch에 쓰던 바로 그 `.pte` 파일을 CDN에 올려두면 브라우저 탭에서 그대로 실행된다는 것이다. 중간에 GGUF, ONNX, TFLite로 변환할 필요가 없다.

이 글에서는 백엔드가 어떻게 만들어졌는지, ExecuTorch 1.6.0으로 작은 모델을 export하는 과정(실제로 겪은 파티셔닝 함정 포함), 브라우저 쪽 코드가 어떤 모습인지, 그리고 의존하기 전에 알아야 할 한계를 정리한다. 요약하면 이렇다. 이미 실제 LLM과 비전 모델이 돌아갈 만큼 유망하지만, 프로젝트 스스로 실험 단계라고 밝히고 있다.

## 배경: ExecuTorch를 한 문단으로

[ExecuTorch](https://github.com/pytorch/executorch)는 PyTorch의 온디바이스 추론 런타임이다. `torch.export`로 모델을 캡처하고, ExecuTorch의 "edge" 표현으로 낮춘 다음, *파티셔너(partitioner)*가 그래프의 어느 부분을 하드웨어 *백엔드*("delegate")로 보낼지 결정한다. 백엔드로는 CPU용 XNNPACK, Apple 기기용 Core ML, GPU용 Vulkan 등이 있다. 결과물은 `.pte` 파일 하나이고, 기기에서는 작은 C++ 런타임이 이 파일을 로드한다. 파티셔너가 위임하지 않은 부분은 ExecuTorch의 CPU 커널에서 실행된다.

WebGPU는 웹 페이지가 그래픽과 범용 연산 모두에 GPU를 쓸 수 있게 해 주는 W3C API다. 연산 코드는 WebGPU의 셰이딩 언어인 WGSL로 작성하고, 브라우저가 이를 플랫폼의 네이티브 API로 변환한다.

## WebGPU 백엔드의 동작 방식

### Vulkan export 경로를 재사용한다

가장 흥미로운 설계 결정은 Python 쪽에 있다. [백엔드 README](https://github.com/pytorch/executorch/tree/v1.6.0/backends/webgpu)와 [WebGPU 문서 페이지](https://docs.pytorch.org/executorch/stable/backends/webgpu/webgpu-overview.html)에 따르면 WebGPU에는 자체 직렬화 포맷이 없다. `WebGPUPartitioner`는 기존 `VulkanPartitioner`를 얇게 감싼 래퍼이고, `.pte` 파일에는 Vulkan FlatBuffer delegate 페이로드(`VH00`/`VK00` 헤더)가 들어간다. WebGPU 런타임은 이 페이로드를 읽되 Vulkan의 텍스처 저장 관련 표시는 무시하고, WebGPU 버퍼와 WGSL 컴퓨트 파이프라인으로 그래프를 실행한다.

```text
PyTorch model
    │  torch.export
    ▼
ExportedProgram
    │  WebGPUPartitioner (thin wrapper over VulkanPartitioner)
    ▼
Vulkan FlatBuffer delegate payload (VH00/VK00) inside a .pte file
    │
    ├── Native: Dawn/Tint → Metal or Vulkan
    └── Browser: Emscripten + emdawnwebgpu → browser WebGPU implementation
```

(ExecuTorch WebGPU 문서의 다이어그램)

여기서 두 가지 결과가 나오고, 둘 다 문서에 적혀 있다.

- WebGPU 런타임은 이 페이로드를 받기 위해 자신을 `VulkanBackend`로 등록한다. 그래서 **Vulkan 런타임과 WebGPU 런타임을 한 앱에 같이 링크하면 안 된다.** 둘이 같은 백엔드 식별자를 쓴다.
- 파티셔너는 무엇이 지원되는지에 대한 판단을 대부분 Vulkan에서 물려받는다. 문서에 따르면 파티셔너는 "더 좁은 WebGPU 런타임의 지원 범위를 따로 검증하지 않는다." 그래서 Vulkan은 지원하지만 WebGPU에는 구현이 없는 연산자가 위임될 수 있고, 이 경우 CPU로 넘어가는 대신 런타임이 그래프를 만들 때 실패한다. 1.6.0 소스를 보면 래퍼가 작은 예외 하나(`aten.arange`의 지원되지 않는 형태는 CPU에 남김)를 추가하긴 했지만, WebGPU 전반에 대한 지원 여부 검사는 없다.

### 네이티브와 브라우저가 런타임 하나를 공유한다

네이티브 환경에서는 Chromium의 WebGPU 구현체인 [Dawn](https://dawn.googlesource.com/dawn)과 그 셰이더 컴파일러 Tint를 쓴다. 문서에 나온 네이티브 대상은 macOS(Metal)와 Linux(Vulkan)다. 브라우저에서는 같은 C++ 런타임을 Emscripten으로 WebAssembly로 컴파일하고, Emscripten의 `emdawnwebgpu` 포트가 이를 브라우저의 WebGPU JavaScript API에 연결한다. 블로그 글은 같은 `.pte`가 Android의 Vulkan과 Windows의 D3D12에서도 네이티브로 돌아간다고 덧붙인다.

연산자는 모두 저장소 안에 있는 손으로 작성한 WGSL 컴퓨트 셰이더이고, README에 따르면 등록된 연산자 심볼이 "100개 이상"이다. 흔한 elementwise, reduction, normalization, convolution, matmul 연산 외에도 LLM 전용 커널이 있다. KV cache를 쓰는 SDPA, 캐시 업데이트, rotary embedding, SwiGLU와 QKV projection 융합, 4비트·8비트 양자화 linear와 embedding 커널 등이다. 학습용 기본 연산(`adamw_step`, `fused_ce`, `linear_q4gsw_backward`)까지 있어서, 팀은 이걸로 브라우저 탭 안에서 LoRA 파인튜닝을 시연한다.

### 동적 shape: 최대 크기로 미리 잡는다

LLM 추론은 매 스텝마다 shape가 바뀐다. prefill에서는 프롬프트 길이만큼, decode에서는 토큰 하나씩이다. 이 백엔드는 각 텐서의 GPU 버퍼를 **export 시점의 최대 shape**로 할당해 두고, 런타임에는 논리적으로만 크기를 바꾼다. README는 이를 "shape-routed dispatch"라고 설명한다. 런타임 차원에 따라 특화된 커널을 고르는데, 예를 들어 prefill에는 타일링된 GEMM을, decode에는 cooperative GEMV를 쓴다. 실용적인 결론은 `torch.export`에 주는 상한(예: 최대 시퀀스 길이)이 GPU 메모리 사용량을 그대로 결정한다는 점이다.

## 숫자와 그 출처

공개된 수치는 두 종류이고, 측정 방식이 다르다.

**블로그 글 (같은 브라우저에서 WebGPU 대 CPU).** Apple M1 Pro, Google Chrome, 양자화된 Llama 3.2 1B와 Qwen3-0.6B, 컨텍스트 128~8K 토큰 조건에서 WebGPU는 WebAssembly + XNNPACK CPU 경로보다 prefill이 4~7배, decode가 2~10배 빨랐다. WebGPU 쪽은 4비트 groupwise 가중치(group size 64)에 fp32 activation을 썼고, CPU 기준선은 멀티스레드 XNNPACK에 4비트 가중치와 8비트 동적 activation이었다. 3회 워밍업 후 5회 실행의 wall-clock 중앙값이다.

**백엔드 README (절대 처리량).** 2026년 7월, Apple M4 Pro의 Chrome Canary에서 GPU timestamp query로 측정했고, 최적화된 4비트 Llama 3.2 1B artifact 하나에 대한 결과다.

| Context / prompt tokens | Prefill | Decode |
|---:|---:|---:|
| 128 | 1,881.5 tokens/s | 188.3 tokens/s |
| 1,024 | 2,209.7 tokens/s | 167.2 tokens/s |
| 8,192 | 1,164.2 tokens/s | 96.2 tokens/s |

(일부 행만 옮겼고, README에는 여섯 행이 있다.) README 스스로도 이 수치가 "이 artifact와 이 기기에 대한 것이며, 모든 모델이나 하드웨어 구성의 성능을 뜻하지 않는다"고 경고한다. 내장 그래픽을 쓰는 학생 노트북에서는 결과가 다를 테니, 실제 사용자 기기에서 직접 측정해야 한다.

블로그에는 바로 쓸 수 있는 `.pte` 파일이 있는 모델들도 나온다. 텍스트는 Llama 3.2 1B, Qwen2.5-0.5B, Qwen3-0.6B, Gemma 3 1B, 비전-언어는 SmolVLM, 비전은 Depth Anything V2 Small, SAM 2.1 Hiera Tiny, D-FINE Small, Real-ESRGAN, MODNet, 음성 인식은 Whisper base다. Hugging Face에 올라가 있고, executorch.ai/playground에서 직접 써 볼 수 있다.

## 직접 모델 export하기

아래는 작은 이미지 분류기를 export하는 전체 스크립트다. Python 3.13에서 `torch==2.15.0`(CPU 빌드)과 `executorch==1.6.0`으로 실제로 실행했다. ExecuTorch 1.6.0은 `torch==2.15.0`에 고정되어 있고 Python 3.11~3.15를 지원한다.

```bash
pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
pip install executorch==1.6.0
```

```python
# torch==2.15.0, executorch==1.6.0
import torch
import torch.nn as nn

from executorch.backends.webgpu.partitioner import WebGPUPartitioner
from executorch.devtools.backend_debug import get_delegation_info
from executorch.exir import to_edge_transform_and_lower


class TinyClassifier(nn.Module):
    """A small image classifier: 3x64x64 image -> 10 class probabilities."""

    def __init__(self, num_classes: int = 10) -> None:
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 16, kernel_size=3, padding=1),
            nn.ReLU(),
            nn.Conv2d(16, 32, kernel_size=3, stride=2, padding=1),
            nn.ReLU(),
        )
        self.head = nn.Linear(32, num_classes)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.features(x)
        x = x.flatten(2).mean(dim=-1)   # global average pooling, one dim
        return torch.softmax(self.head(x), dim=-1)


model = TinyClassifier().eval()
example_inputs = (torch.randn(1, 3, 64, 64),)

exported = torch.export.export(model, example_inputs)
edge = to_edge_transform_and_lower(exported, partitioner=[WebGPUPartitioner()])

# What ended up inside the GPU delegate, and what stayed on the CPU?
info = get_delegation_info(edge.exported_program().graph_module)
print(info.get_summary())
print(info.get_operator_delegation_dataframe().to_string(index=False))

et_program = edge.to_executorch()
with open("tiny_classifier_webgpu.pte", "wb") as f:
    f.write(et_program.buffer)
print("wrote", len(et_program.buffer), "bytes")
```

출력(일부 생략):

```text
Total delegated subgraphs: 1
Number of delegated nodes: 9
Number of non-delegated nodes: 1

                  op_type  occurrences_in_delegated_graphs  occurrences_in_non_delegated_graphs
    aten__softmax_default                                1                                    0
       aten_addmm_default                                1                                    0
 aten_convolution_default                                2                                    0
            aten_mean_dim                                1                                    0
aten_permute_copy_default                                1                                    0
        aten_relu_default                                2                                    0
   aten_view_copy_default                                1                                    0
                  getitem                                0                                    1
                    Total                                9                                    1
wrote 26408 bytes
```

실제 연산은 전부 위임된 서브그래프 하나에 들어갔다. 위임되지 않은 노드 하나는 `getitem`인데, delegate의 출력을 꺼내는 역할만 한다. 파티셔너 로그를 보면 각 convolution을 뒤따르는 ReLU와 합쳐 `et_vk.conv_with_clamp`로 융합했는데, 이 연산에는 WebGPU 커널이 있다.

### 함정: 한 줄 때문에 그래프가 둘로 쪼개졌다

처음에는 pooling 줄을 global average pooling의 가장 흔한 작성법인 `x.mean(dim=(2, 3))`으로 썼다. 그랬더니 파티셔너가 `Due to [op args not supported], skipping ... aten.mean.dim`이라는 로그를 남기고 위임 서브그래프를 **두 개** 만들었다. 그 사이의 mean은 CPU에서 실행됐다.

```text
Total delegated subgraphs: 2
Number of delegated nodes: 7
Number of non-delegated nodes: 3
```

서브그래프 경계마다 데이터가 GPU에서 CPU로 갔다가 다시 돌아온다. 작은 모델에서는 이 비용이 GPU로 얻는 이득보다 클 수도 있다. 공간 차원을 펼친 뒤 한 차원에 대해서만 reduce하도록 바꾸자 모델 전체가 GPU에 남았다. 어떤 ExecuTorch 백엔드를 쓰든, lowering 후에는 항상 delegation 요약을 출력해 보는 습관을 들일 만하다.

이 검사에는 주의할 점이 두 가지 있다. 첫째, 이건 *Vulkan 기반* 파티셔너가 받아들인 것을 보여줄 뿐, WebGPU 런타임이 구현한 것을 보여주지는 않는다. 이 모델에서 위임된 연산(`conv_with_clamp`, `mean.dim`, `linear`, `_softmax`, `view_copy`, `clone`)을 v1.6.0 태그의 `backends/webgpu/runtime/ops`에 등록된 연산자 목록과 대조해 봤고, 모두 있었다. 더 큰 모델이라면 같은 대조를 하거나 백엔드의 연산자 테스트를 돌려야 한다. 둘째, 작업 환경에 WebGPU 장치가 없어서 `.pte` 자체를 실행해 보지는 못했다.

## 브라우저 쪽

위임된 `.pte`를 페이지에서 실행하려면 WebGPU 백엔드를 링크한 ExecuTorch WebAssembly 확장을 빌드해야 한다. v1.6.0의 [Wasm 확장 README](https://github.com/pytorch/executorch/tree/v1.6.0/extension/wasm)에 설정 방법이 나와 있다(Emscripten은 4.0.19로 고정).

```bash
emcmake cmake . -DEXECUTORCH_BUILD_WASM=ON \
    -DEXECUTORCH_BUILD_WEBGPU=ON \
    -DEXECUTORCH_BUILD_WASM_WEBGPU=ON \
    -DCMAKE_BUILD_TYPE=Release \
    -Bcmake-out-wasm-webgpu

cmake --build cmake-out-wasm-webgpu --target executorch_wasm -j32
```

README는 이 옵션이 추가하는 링크 플래그도 설명한다. GPU에서 결과를 읽어올 때 비동기로 기다려야 해서 `-sASYNCIFY`가 필요하다. 또 가중치를 올리는 동안 `.pte` 버퍼가 Wasm 힙에 있어야 하는데 Emscripten 기본 힙(16 MiB)으로는 부족해서 `-sALLOW_MEMORY_GROWTH=1 -sMAXIMUM_MEMORY=4GB`도 들어간다. Asyncify 때문에 WebGPU로 위임된 메서드의 `forward()`는 `Promise`를 반환할 수 있으니 항상 `await`하는 게 맞다.

그다음 `executorch_wasm`을 자신의 Emscripten 타깃에 링크하면 `.js`와 `.wasm` 파일이 나온다. 페이지에서 쓰는 JavaScript API는 README 기준으로 아래와 같다. 문서화된 API와 확장의 테스트 코드를 바탕으로 작성했지만 실행해 보지는 못했다.

```js
// Emscripten calls this once the runtime is ready.
var Module = {
  onRuntimeInitialized: async () => {
    // Must be called before loading a WebGPU-delegated .pte; throws if no adapter/device.
    await Module.initWebGPU();

    const bytes = await (await fetch("tiny_classifier_webgpu.pte")).arrayBuffer();
    const model = Module.Module.load(bytes);          // accepts ArrayBuffer or Uint8Array

    const pixels = new Array(1 * 3 * 64 * 64).fill(0.5); // your preprocessed image
    const input = Module.Tensor.fromArray([1, 3, 64, 64], pixels);

    const outputs = await model.forward([input]);
    const probs = Array.from(outputs[0].data);        // copy out of Wasm memory

    input.delete();
    outputs.forEach((t) => t.delete());
    console.log(probs);
  },
};
```

```html
<script src="executorch_wasm_lib.js"></script>
```

`delete()` 호출을 잊지 말자. 텐서와 모듈은 Wasm 힙에 사는 C++ 객체라서 JavaScript 가비지 컬렉터가 해제해 주지 않는다. README에 따르면 JS 텐서 API는 현재 `Float`와 `Long` 타입만 지원하고, JavaScript/Wasm API 전체가 실험적 기능으로 표시되어 있다.

## 트레이드오프와 한계

- **실험 단계.** 문서, README, 블로그 모두 이 백엔드를 실험적이거나 초기 개발 단계라고 설명한다. API와 빌드 플래그가 바뀔 수 있다.
- **없는 연산에 대한 자동 CPU fallback이 없다.** 파티셔닝이 Vulkan 규칙을 따르기 때문에, Vulkan은 받아들이지만 WebGPU에는 없는 연산은 로드 시점에 실패할 수 있다. Wasm README는 "이 구성에서는 모델이 한번 위임되면 CPU fallback이 없다"고 분명히 적고 있다.
- **브라우저 지원.** Wasm README는 WebGPU를 데스크톱 Chrome에서 쓸 수 있다고 하고, 벤치마크도 Chrome과 Chrome Canary에서 측정했다. 브라우저나 GPU가 adapter를 제공하지 못하는 사용자도 고려해야 한다. 이 경우 `initWebGPU()`가 예외를 던지므로, 잡아서 CPU 전용 빌드나 서버로 넘기면 된다.
- **adapter에 따라 달라지는 기능.** FP16 셰이더 경로는 `shader-f16` 기능이, GPU timestamp 프로파일링은 timestamp query 지원이 필요하다. 둘 다 보장되지 않는다.
- **메모리.** 최대 shape 할당은 단순하고 빠르지만, export할 때 정한 최대 시퀀스 길이가 곧바로 GPU 메모리 비용이 된다. 이 구성에서 Wasm 힙은 4GB로 제한된다.
- **다운로드 크기.** "서버가 필요 없다"는 말은 모든 사용자가 가중치를 내려받는다는 뜻이기도 하다. 4비트로 줄인 1B 파라미터 모델도 웹 페이지 치고는 크기 때문에 캐싱과 친절한 로딩 UX가 중요하다.

그렇다면 언제 쓸 만할까? 기기 밖으로 나가면 안 되는 데이터(사진, 음성, 문서)를 다루는 기능, 오프라인에서도 동작해야 하는 웹 앱, 그리고 export한 artifact 하나로 휴대폰과 웹을 모두 커버하고 싶은 데모에 잘 맞는다. 지금 당장 넓은 브라우저 호환성이나 안정적인 API가 필요하다면 ONNX Runtime Web이나 TensorFlow.js처럼 더 자리 잡은 웹 런타임이 보수적인 선택이다.

## 정리

- ExecuTorch에 WebGPU 백엔드가 생겼다. `torch.export`로 만든 모델을 같은 `.pte`로 브라우저와 네이티브 양쪽 GPU에서 실행한다.
- Vulkan 파티셔너와 페이로드 포맷을 재사용한다. 런타임이 `VulkanBackend`로 등록되므로 두 런타임을 절대 함께 링크하지 말자.
- lowering 후에는 항상 delegation을 확인하자. 예제에서는 한 줄(`mean(dim=(2, 3))` → `flatten(2).mean(-1)`)을 바꾸니 GPU 서브그래프 두 개가 하나로 합쳐졌다.
- JS 쪽에서는 `initWebGPU()`를 먼저 호출하고, `forward()`는 `await`하고, 만든 객체는 `delete()`하자.
- 공개된 속도 향상(M1 Pro에서 CPU 경로 대비 prefill 4~7배, decode 2~10배)은 고무적이지만 Chrome 위의 Apple Silicon에서 나온 수치다. 사용자 하드웨어에서 직접 측정하자.

## 참고 자료

- PyTorch blog, "ExecuTorch WebGPU: PyTorch Models on the GPU, in the Browser" (2026년 11월 10일): https://pytorch.org/blog/executorch-webgpu-pytorch-models-on-the-gpu-in-the-browser/
- ExecuTorch WebGPU backend docs: https://docs.pytorch.org/executorch/stable/backends/webgpu/webgpu-overview.html
- WebGPU backend source and README (v1.6.0): https://github.com/pytorch/executorch/tree/v1.6.0/backends/webgpu
- ExecuTorch Wasm extension README (v1.6.0): https://github.com/pytorch/executorch/tree/v1.6.0/extension/wasm
- WebGPU specification (W3C): https://www.w3.org/TR/webgpu/
- Dawn: https://dawn.googlesource.com/dawn
