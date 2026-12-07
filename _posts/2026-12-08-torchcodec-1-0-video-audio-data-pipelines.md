---
title: "TorchCodec 1.0: turning video and audio into tensors for training and inference"
tags: [ml, pytorch, data-loading, multimodal]
---

When people talk about training on video or audio, they talk about models. In practice, a surprising share of the work is the step before the model: opening an `.mp4`, seeking to the right frames, decoding them, converting colors, resizing, and doing all of that fast enough that the GPU is not waiting. Get it wrong and you either starve the accelerator or quietly train on the wrong frames.

On December 2, 2026, the PyTorch team released **TorchCodec 1.0** ([announcement](https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/)). TorchCodec began as a video decoder and now decodes and encodes video, audio and images; the team describes it as the place where all of PyTorch's media decoding and encoding lives. The APIs had already been stable in practice; 1.0 makes that official.

This post covers what TorchCodec gives you, how to build a training-friendly clip loader with it, and when its new low-level API is worth the extra code.

## Background: why a separate media library?

Decoding media is mostly a solved problem — [FFmpeg](https://www.ffmpeg.org/) solves it — but FFmpeg is not easy to use correctly from Python, and it doesn't return PyTorch tensors. TorchCodec's [README](https://github.com/meta-pytorch/torchcodec) states its design in three points: Pythonic APIs that follow Python and PyTorch conventions, FFmpeg underneath (using the version already installed on your system), and output as PyTorch tensors ready for transforms or training.

According to the announcement, it has been used in production for more than two years. Hugging Face `datasets`, `transformers` and LeRobot use it to decode audio and video; vLLM uses it to decode video, audio and images sent to multimodal models; and SGLang uses it as its preferred video and audio decoder.

## Installing it

```bash
pip install torch torchcodec
```

From the README:

- **Versions:** TorchCodec `1.0` supports `torch >= 2.11` and Python `>= 3.11, <= 3.15`. The announcement adds that TorchCodec is ABI stable, so a given TorchCodec version keeps working with future PyTorch versions.
- **FFmpeg:** video and audio need FFmpeg with shared libraries, any major version from 4 to 9. Image decoding and encoding do not need FFmpeg at all.
- **CUDA:** on Linux (x86 and aarch64), the default wheels are CUDA-enabled and still work on machines without a GPU. On macOS and Windows the default wheels are CPU-only. GPU video decoding requires a GPU with NVDEC that supports your codec.

## The high-level API: `VideoDecoder`

For most work, one class is enough:

```python
from torchcodec.decoders import VideoDecoder

decoder = VideoDecoder("clip.mp4")  # device="cuda" to decode on the GPU

print(decoder.metadata)      # num_frames, duration_seconds, codec, average_fps, ...

frame = decoder[0]           # uint8 tensor, shape [C, H, W]
every_20th = decoder[0:-1:20]  # uint8 tensor, shape [N, C, H, W]

# With timing information:
batch = decoder.get_frames_at(indices=[2, 100])
batch.data, batch.pts_seconds, batch.duration_seconds

# By time instead of index:
batch = decoder.get_frames_played_at(seconds=[0.5, 10.4])
```

The decoder accepts a path, a URL, raw `bytes`, a tensor of encoded bytes, or any file-like object with `read` and `seek` — which is how you stream from object storage without downloading the whole file first.

A few constructor arguments matter for performance and correctness. All of these come from the `VideoDecoder` docstring in the 1.0 source:

- **`seek_mode`**: `"exact"` (default) scans the file once when the decoder is created, so that asking for frame `i` always returns frame `i`. `"approximate"` skips the scan and trusts the container's metadata. The [performance tips](https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/performance_tips.html) recommend `"exact"` when frame accuracy matters, and says `"approximate"` should be faster for long videos where you only decode a few frames.
- **`num_ffmpeg_threads`**: defaults to `1`, which the docstring says may be best when you run many decoders in parallel (for example, one per `DataLoader` worker). Use more threads when a single decoder works alone; `0` lets FFmpeg decide.
- **`transforms`**: resize and crop *during* decoding, with `torchcodec.transforms.Resize`, `CenterCrop` and `RandomCrop` (TorchVision v2 transforms are accepted too). Resizing a 1080p frame down to 224×224 inside the decoder means you never hold the full-resolution frame in memory. `Resize` always uses bilinear interpolation with antialiasing.
- **`dimension_order`**: `"NCHW"` (default) or `"NHWC"`. FFmpeg decodes natively to NHWC; converting to NCHW is a cheap no-copy view.
- **`output_dtype`**: `torch.uint8` (default), `torch.float32` in [0, 1], or `"auto"`, which picks float32 for HDR content.

The same performance tips also point out an easy win: if you need several frames, call a batch method (`get_frames_at`, `get_frames_in_range`, `get_frames_played_at`, `get_frames_played_in_range`) instead of calling the single-frame methods in a loop.

## A clip dataset for training

Video models usually train on short clips sampled from longer videos. TorchCodec ships samplers for this in `torchcodec.samplers`: `clips_at_random_indices`, `clips_at_regular_indices`, `clips_at_random_timestamps` and `clips_at_regular_timestamps`. They return a `FrameBatch` whose `data` has shape `[num_clips, num_frames_per_clip, C, H, W]`.

Here is a minimal `Dataset` that returns one random 8-frame clip per video, resized during decoding:

```python
# torch >= 2.11, torchcodec 1.0
import torch
from torch.utils.data import DataLoader, Dataset

from torchcodec.decoders import VideoDecoder
from torchcodec.samplers import clips_at_random_indices
from torchcodec.transforms import Resize


class VideoClipDataset(Dataset):
    def __init__(self, paths, num_frames=8, frame_stride=2, size=(224, 224)):
        self.paths = paths
        self.num_frames = num_frames
        self.frame_stride = frame_stride
        self.size = size

    def __len__(self):
        return len(self.paths)

    def __getitem__(self, i):
        # One decoder per item: cheap to create in approximate mode,
        # and nothing is shared between DataLoader worker processes.
        decoder = VideoDecoder(
            self.paths[i],
            seek_mode="approximate",
            num_ffmpeg_threads=1,
            transforms=[Resize(size=self.size)],  # (height, width)
        )
        clips = clips_at_random_indices(
            decoder,
            num_clips=1,
            num_frames_per_clip=self.num_frames,
            num_indices_between_frames=self.frame_stride,
        )
        # clips.data: uint8, shape [1, T, C, H, W] -> float [T, C, H, W]
        return clips.data[0].float() / 255.0


loader = DataLoader(
    VideoClipDataset(paths=["a.mp4", "b.mp4"]),
    batch_size=2,
    num_workers=2,
)
```

Some design notes, so you can adapt it:

- **Parallelism lives in the `DataLoader`.** Each worker decodes its own files with a single FFmpeg thread, which matches the docstring's advice for many decoders in parallel.
- **Approximate mode is a trade-off.** For random-clip training, a frame that is off by one is usually acceptable, and skipping the scan saves time per item. If your labels are tied to exact frames (action boundaries, frame-level annotations), use `"exact"`, or precompute frame mappings once with ffprobe and pass them as `custom_frame_mappings`, which the docs describe as exact seeking without the full scan.
- **Short videos.** If a clip would run past the end of the video, the sampler's `policy` decides what happens: `"repeat_last"` (default) repeats the last frame, `"wrap"` wraps around, and `"error"` raises.

## Audio

`AudioDecoder` follows the same pattern and can resample and remix channels while decoding. It also reads the audio track of a video file:

```python
from torchcodec.decoders import AudioDecoder

decoder = AudioDecoder("interview.mp4", sample_rate=16_000, num_channels=1)
samples = decoder.get_samples_played_in_range(start_seconds=0.0, stop_seconds=5.0)

samples.data          # float tensor in [-1, 1], shape (num_channels, num_samples)
samples.sample_rate   # 16000
```

The range is half-open, `[start_seconds, stop_seconds)`. For plain WAV files that don't need resampling or remixing, the docs suggest the faster `WavDecoder`.

## The new low-level API: when you need control

The biggest addition in the run-up to 1.0 is a set of low-level building blocks. Decoding is really three stages, and TorchCodec now exposes each as an object:

```text
Demuxer  ->  VideoPacketDecoder  ->  ColorConverter
Packets      RawFrames (often YUV)   RGB frames

Demuxer  ->  AudioPacketDecoder  ->  AudioConverter
Packets      RawAudioSamples          AudioSamples
```

A video pipeline looks like this. The loop follows the announcement; the final `drain()` comes from the `VideoPacketDecoder` docstring, and it matters, because codecs can hold frames back until they are told the stream ended:

```python
from torchcodec.decoders import ColorConverter, Demuxer, VideoPacketDecoder

demuxer = Demuxer("video.mp4", streams="video")
video_stream = demuxer.streams[0]
decoder = VideoPacketDecoder(video_stream.codec_parameters, device="cuda")
converter = ColorConverter(device="cuda")

frames = []
for packet in demuxer:                         # demuxing, on CPU
    for raw_frame in decoder.decode(packet):   # decoding, on GPU
        frames.append(converter.convert(raw_frame))
for raw_frame in decoder.drain():              # flush frames held by the codec
    frames.append(converter.convert(raw_frame))
```

What this unlocks, according to the docs:

- **Pipelining.** Each stage releases the GIL, so demuxing, decoding and color conversion can run on separate threads. The announcement says overlapping decoding and conversion on CPU is often noticeably faster, while on CUDA it may be better to only split off demuxing, because GPU color conversion is very cheap.
- **Multi-process pipelines.** Packets and codec parameters can be pickled, so one process can demux and another can decode.
- **Raw YUV access.** You can read the decoder's own planes with no conversion and no copy; 10-bit HDR comes out as `uint16`. The docs even mention training directly in YUV space.
- **Decoding without a demuxer.** `VideoPacketDecoder` only needs codec parameters and packets, so packets can come from a database, the network or your own container parser.
- **Several streams in one pass**, for example video and audio together with `Demuxer(path, streams=("video", "audio"))`.
- **Endless sources** such as pipes and live streams, which have no duration or end.

There is one footgun worth knowing: after you seek the `Demuxer`, call `reset()` on every packet decoder it feeds. The 1.0 code raises an error if you forget, rather than silently decoding garbage.

On performance, the announcement reports that a coding agent "hill-climbed" a decoding pipeline built on these APIs to **1.4–1.9× the throughput of a simple baseline and up to 1.36× an equally tuned `VideoDecoder`**. The post doesn't give hardware or workload details beyond linking the tutorial, so treat these as the authors' numbers for their setup, not a guarantee for yours.

## Trade-offs and when to use what

- **Start with `VideoDecoder` / `AudioDecoder`.** They handle demuxing, decoding and conversion in one call, and with samplers and decoder transforms they cover most training and inference loaders.
- **Reach for the low-level API** when profiling shows decoding is your bottleneck, when you need raw YUV or HDR precision, when you decode several streams from one file, or when your packets don't come from a regular file.
- **FFmpeg is a system dependency.** TorchCodec uses the FFmpeg you have installed. That keeps wheels small and codec support broad, but it also means two machines with different FFmpeg builds can differ in codec and GPU support. Pin your FFmpeg in containers.
- **GPU decoding has hardware limits.** NVDEC supports specific codecs per GPU generation; check NVIDIA's support matrix before you plan around it.
- **Exact vs. approximate seeking is a correctness decision**, not only a speed knob. Choose deliberately.

## Takeaways

- TorchCodec 1.0 (released December 2, 2026) is PyTorch's library for decoding and encoding video, audio and images into and out of tensors, on CPU or CUDA.
- It needs `torch >= 2.11`, Python 3.11–3.15, and a system FFmpeg 4–9 for audio and video.
- `VideoDecoder` + `torchcodec.samplers` + decoder-side `Resize` is a compact, efficient clip loader; keep `num_ffmpeg_threads=1` when the `DataLoader` provides parallelism.
- The low-level `Demuxer` → `PacketDecoder` → `Converter` API is for pipelining, raw YUV, multi-stream and custom packet sources. Remember `drain()` at the end and `reset()` after seeking.

*Note: the API names and signatures here were checked against the TorchCodec `v1.0.0` source and docs. The example code was not executed for this post.*

## References

- TorchCodec 1.0 announcement (Dec 2, 2026): https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/
- TorchCodec repository and README (installation, compatibility table): https://github.com/meta-pytorch/torchcodec
- TorchCodec `v1.0.0` source (docstrings for `VideoDecoder`, `AudioDecoder`, samplers, low-level blocks): https://github.com/meta-pytorch/torchcodec/tree/v1.0.0
- TorchCodec documentation: https://meta-pytorch.org/torchcodec/stable/index.html
- Performance tips: https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/performance_tips.html
- Low-level pipelines tutorial: https://meta-pytorch.org/torchcodec/stable/generated_examples/low_level/pipelines.html
- Sampling tutorial: https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/sampling.html
- NVIDIA video encode/decode support matrix: https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new
