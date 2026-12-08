---
title: "ExecuTorch WebGPU: running PyTorch models on the GPU in a browser tab"
tags: [ml, executorch, webgpu, on-device]
---

If you want to run a neural network inside a web page today, you usually start by converting it: PyTorch to ONNX for ONNX Runtime Web, or into a TensorFlow format for TensorFlow.js. Each conversion is another chance for an operator to be missing or to behave slightly differently.

On November 10, 2026, the PyTorch team published [ExecuTorch WebGPU: PyTorch Models on the GPU, in the Browser](https://pytorch.org/blog/executorch-webgpu-pytorch-models-on-the-gpu-in-the-browser/). It introduces a new ExecuTorch backend that runs exported PyTorch programs on the GPU through [WebGPU](https://www.w3.org/TR/webgpu/), both in the browser and natively. The pitch is that the same `.pte` file you produce for ExecuTorch on phones can be served from a CDN and executed in a browser tab, with no GGUF, ONNX or TFLite conversion in between.

This post explains how the backend is built, walks through exporting a small model with ExecuTorch 1.6.0 (including a real partitioning pitfall), shows what the browser side looks like, and covers the limitations you should know before you depend on it. The short version: it is promising and already runs real LLMs and vision models, but the project itself calls it experimental.

## Background: ExecuTorch in one paragraph

[ExecuTorch](https://github.com/pytorch/executorch) is PyTorch's runtime for on-device inference. You capture a model with `torch.export`, lower it to ExecuTorch's "edge" representation, and let a *partitioner* decide which parts of the graph go to a hardware *backend* (a "delegate") such as XNNPACK for CPUs, Core ML on Apple devices, or Vulkan for GPUs. The result is a single `.pte` file that a small C++ runtime loads on the device. Anything the partitioner does not delegate runs on ExecuTorch's CPU kernels.

WebGPU is a W3C API that gives web pages access to the GPU for both graphics and general compute. Compute work is written in WGSL, WebGPU's shading language. Browsers translate it to the platform's native API.

## How the WebGPU backend works

### It reuses the Vulkan export path

The most interesting design decision is on the Python side. According to the [backend README](https://github.com/pytorch/executorch/tree/v1.6.0/backends/webgpu) and the [WebGPU docs page](https://docs.pytorch.org/executorch/stable/backends/webgpu/webgpu-overview.html), WebGPU does not have its own serialization format. `WebGPUPartitioner` is a thin wrapper over the existing `VulkanPartitioner`, and the `.pte` file contains a Vulkan FlatBuffer delegate payload (with `VH00`/`VK00` headers). The WebGPU runtime reads that payload, ignores Vulkan's texture-storage annotations, and runs the graph with WebGPU buffers and WGSL compute pipelines.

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

(Diagram from the ExecuTorch WebGPU docs.)

Two consequences follow, and both are stated in the docs:

- The WebGPU runtime registers itself as `VulkanBackend` so it can consume those payloads. **Do not link the Vulkan and WebGPU runtimes into the same app**; they claim the same backend identifier.
- The partitioner mostly inherits Vulkan's idea of what is supported, and the docs say it "does not independently validate the narrower WebGPU runtime capability set." An operator that Vulkan supports but WebGPU does not implement can be delegated anyway and then fail when the runtime builds the graph, instead of falling back to the CPU. In the 1.6.0 source, the wrapper adds one small override (for `aten.arange`, so its unsupported forms stay on the CPU), but there is no general WebGPU capability check.

### Native and browser builds share one runtime

On native platforms, the backend uses [Dawn](https://dawn.googlesource.com/dawn), Chromium's WebGPU implementation, with its Tint shader compiler. The docs list macOS (Metal) and Linux (Vulkan) as native targets. In the browser, the same C++ runtime is compiled to WebAssembly with Emscripten, and Emscripten's `emdawnwebgpu` port connects it to the browser's WebGPU JavaScript API. The blog post adds that the same `.pte` also runs natively on Vulkan on Android and D3D12 on Windows.

All operators are hand-written WGSL compute shaders kept in the repository; the README says the backend registers "more than 100" operator symbols. These include the usual elementwise, reduction, normalization, convolution and matmul ops, plus LLM-specific kernels: SDPA with KV cache, cache updates, rotary embeddings, fused SwiGLU and QKV projections, and 4-bit and 8-bit quantized linear and embedding kernels. There are even training primitives (`adamw_step`, `fused_ce`, `linear_q4gsw_backward`), which is how the team demonstrates LoRA fine-tuning in a tab.

### Dynamic shapes: allocate for the maximum

LLM inference changes shapes on every step: the prompt length during prefill, then one token at a time during decode. The backend handles this by allocating each tensor's GPU buffer at its **maximum exported shape** and resizing logically at runtime. The README describes "shape-routed dispatch": runtime dimensions pick specialized kernels, such as a tiled GEMM for prefill and a cooperative GEMV for decode. The practical takeaway is that your upper bounds in `torch.export` (for example, maximum sequence length) directly determine GPU memory use.

## Numbers, and where they come from

There are two sets of published numbers, measured differently.

**Blog post (WebGPU vs. CPU in the same browser).** On an Apple M1 Pro in Google Chrome, quantized Llama 3.2 1B and Qwen3-0.6B, with 128 to 8K tokens of context: WebGPU was 4–7× faster than the WebAssembly + XNNPACK CPU path on prefill and 2–10× faster on decode. WebGPU used 4-bit groupwise weights (group size 64) with fp32 activations. The CPU baseline was multi-threaded XNNPACK with 4-bit weights and 8-bit dynamic activations. Timings were wall-clock medians of 5 runs after 3 warmups.

**Backend README (absolute throughput).** Measured in July 2026 on an Apple M4 Pro in Chrome Canary with GPU timestamp queries, for one optimized 4-bit Llama 3.2 1B artifact:

| Context / prompt tokens | Prefill | Decode |
|---:|---:|---:|
| 128 | 1,881.5 tokens/s | 188.3 tokens/s |
| 1,024 | 2,209.7 tokens/s | 167.2 tokens/s |
| 8,192 | 1,164.2 tokens/s | 96.2 tokens/s |

(Selected rows; the README has six.) The README itself warns that these figures "describe this artifact and device, not the performance of every model or hardware configuration." A student laptop with integrated graphics will behave differently, so measure on the devices your users have.

The blog lists models with ready-made `.pte` files: Llama 3.2 1B, Qwen2.5-0.5B, Qwen3-0.6B and Gemma 3 1B for text, SmolVLM for vision-language, Depth Anything V2 Small, SAM 2.1 Hiera Tiny, D-FINE Small, Real-ESRGAN and MODNet for vision, and Whisper base for speech-to-text. They are on Hugging Face, and there is a playground at executorch.ai/playground.

## Exporting your own model

Here is a complete export script for a tiny image classifier. I ran it with `torch==2.15.0` (CPU build) and `executorch==1.6.0` on Python 3.13. ExecuTorch 1.6.0 pins `torch==2.15.0` and supports Python 3.11 to 3.15.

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

The output (trimmed):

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

Everything that does real work is in a single delegated subgraph. The one remaining non-delegated node is a `getitem`, which only unpacks the delegate's output. The partitioner's log also showed that it fused each convolution with its ReLU into `et_vk.conv_with_clamp`, which has a WebGPU kernel.

### The pitfall: one line split the graph in two

My first version wrote the pooling line as `x.mean(dim=(2, 3))`, the most common way to write global average pooling. With that line, the partitioner logged `Due to [op args not supported], skipping ... aten.mean.dim` and produced **two** delegated subgraphs, with the mean running on the CPU in between:

```text
Total delegated subgraphs: 2
Number of delegated nodes: 7
Number of non-delegated nodes: 3
```

Each subgraph boundary means data goes from the GPU back to the CPU and back again, which can cost more than the GPU saves on a small model. Flattening the spatial dimensions and reducing over a single dimension kept the whole model on the GPU. This is a habit worth building for any ExecuTorch backend: always print the delegation summary after lowering.

Two caveats about this check. First, it shows what the *Vulkan-based* partitioner accepted, not what the WebGPU runtime implements. I cross-checked the delegated ops for this model (`conv_with_clamp`, `mean.dim`, `linear`, `_softmax`, `view_copy`, `clone`) against the operator registrations in `backends/webgpu/runtime/ops` at the v1.6.0 tag, and all are present. For a larger model, do the same, or run the backend's operator tests. Second, I could not run the `.pte` itself, because the environment had no WebGPU device.

## The browser side

To run a delegated `.pte` in a page, you build ExecuTorch's WebAssembly extension with the WebGPU backend linked in. The [Wasm extension README](https://github.com/pytorch/executorch/tree/v1.6.0/extension/wasm) at v1.6.0 gives the configuration (Emscripten 4.0.19 is the pinned version):

```bash
emcmake cmake . -DEXECUTORCH_BUILD_WASM=ON \
    -DEXECUTORCH_BUILD_WEBGPU=ON \
    -DEXECUTORCH_BUILD_WASM_WEBGPU=ON \
    -DCMAKE_BUILD_TYPE=Release \
    -Bcmake-out-wasm-webgpu

cmake --build cmake-out-wasm-webgpu --target executorch_wasm -j32
```

The README explains the extra link flags this option adds. `-sASYNCIFY` is needed because reading results back from the GPU waits asynchronously. `-sALLOW_MEMORY_GROWTH=1 -sMAXIMUM_MEMORY=4GB` is needed because the `.pte` buffer sits in the Wasm heap while its weights are uploaded, and Emscripten's default 16 MiB heap is too small. Because of Asyncify, `forward()` on a WebGPU-delegated method can return a `Promise`, so you should always `await` it.

You also link `executorch_wasm` into your own Emscripten target, which produces a `.js` and a `.wasm` file. In the page, the JavaScript API from that README looks like this. I put it together from the documented API and the extension's tests, but did not run it:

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

Remember the `delete()` calls: tensors and modules are C++ objects living in the Wasm heap, and JavaScript's garbage collector will not free them for you. The README also notes that the JS tensor API currently supports only `Float` and `Long` scalar types, and the whole JavaScript/Wasm API is marked experimental.

## Trade-offs and limitations

- **Experimental status.** The docs, README and blog all describe the backend as experimental or in early development. APIs and build flags may change.
- **No automatic CPU fallback for missing ops.** Because partitioning follows Vulkan's rules, an op Vulkan accepts but WebGPU lacks can fail at load time. The Wasm README is explicit that "there is no CPU fallback in this configuration once a model is delegated."
- **Browser support.** The Wasm README says WebGPU is available in desktop Chrome, and the benchmarks were run in Chrome and Chrome Canary. Plan for users whose browser or GPU cannot provide an adapter: `initWebGPU()` throws in that case, so catch it and fall back to a CPU-only build or a server.
- **Adapter-dependent features.** FP16 shader paths need the `shader-f16` feature, and GPU timestamp profiling needs timestamp-query support. Neither is guaranteed.
- **Memory.** Maximum-shape allocation is simple and fast, but the maximum sequence length you export with directly costs GPU memory, and the Wasm heap is capped at 4 GB in this configuration.
- **Download size.** "No server" also means every user downloads the weights. Even 4-bit 1B-parameter models are large for a web page, so caching and clear loading UX matter.

When does it make sense? Privacy-sensitive features (photos, voice, documents that should not leave the device), offline-capable web apps, and demos where you want one exported artifact to cover phones and the web. If you need broad browser coverage today or a stable API, more established web runtimes such as ONNX Runtime Web or TensorFlow.js are the more conservative choice.

## Takeaways

- ExecuTorch now has a WebGPU backend that runs `torch.export`-ed models on the GPU in the browser and natively, from the same `.pte`.
- It reuses the Vulkan partitioner and payload format. The runtime registers as `VulkanBackend`, so never link both runtimes together.
- Always inspect delegation after lowering. A one-line change (`mean(dim=(2, 3))` to `flatten(2).mean(-1)`) turned two GPU subgraphs into one in my example.
- On the JS side, call `initWebGPU()` first, `await` `forward()`, and `delete()` what you create.
- Published speedups (4–7× prefill, 2–10× decode vs. the CPU path on an M1 Pro) are encouraging, but they come from Apple Silicon in Chrome. Measure on your users' hardware.

## References

- PyTorch blog, "ExecuTorch WebGPU: PyTorch Models on the GPU, in the Browser" (Nov 10, 2026): https://pytorch.org/blog/executorch-webgpu-pytorch-models-on-the-gpu-in-the-browser/
- ExecuTorch WebGPU backend docs: https://docs.pytorch.org/executorch/stable/backends/webgpu/webgpu-overview.html
- WebGPU backend source and README (v1.6.0): https://github.com/pytorch/executorch/tree/v1.6.0/backends/webgpu
- ExecuTorch Wasm extension README (v1.6.0): https://github.com/pytorch/executorch/tree/v1.6.0/extension/wasm
- WebGPU specification (W3C): https://www.w3.org/TR/webgpu/
- Dawn: https://dawn.googlesource.com/dawn
