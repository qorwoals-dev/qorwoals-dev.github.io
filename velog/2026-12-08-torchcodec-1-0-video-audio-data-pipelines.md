---
title: "TorchCodec 1.0: 학습과 추론을 위해 비디오·오디오를 텐서로 바꾸는 법"
tags: [ml, pytorch, data-loading, multimodal]
english_post: /blog/torchcodec-1-0-video-audio-data-pipelines/
---

비디오나 오디오로 학습한다고 하면 다들 모델 얘기를 한다. 그런데 실제로는 모델 앞 단계가 생각보다 큰 비중을 차지한다. `.mp4`를 열고, 원하는 프레임으로 seek 하고, 디코딩하고, 색 공간을 변환하고, 리사이즈하고, 이걸 GPU가 놀지 않을 만큼 빠르게 해야 한다. 잘못하면 가속기를 굶기거나, 조용히 엉뚱한 프레임으로 학습하게 된다.

2026년 12월 2일, PyTorch 팀이 **TorchCodec 1.0**을 공개했다([발표 글](https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/)). TorchCodec은 비디오 디코더로 시작했지만 지금은 비디오·오디오·이미지의 디코딩과 인코딩을 모두 다루고, 팀은 이를 PyTorch의 미디어 디코딩·인코딩이 모두 모이는 곳이라고 소개한다. API는 사실상 이미 한동안 안정적이었고, 1.0은 그걸 공식화한 릴리스다.

이 글에서는 TorchCodec이 무엇을 제공하는지, 학습에 쓰기 좋은 클립 로더를 어떻게 만드는지, 그리고 새 저수준 API가 추가 코드만큼의 값어치를 하는 건 언제인지 정리한다.

## 배경: 왜 별도의 미디어 라이브러리인가

미디어 디코딩 자체는 대부분 해결된 문제다. [FFmpeg](https://www.ffmpeg.org/)가 해결했다. 하지만 Python에서 FFmpeg을 제대로 쓰기는 쉽지 않고, FFmpeg은 PyTorch 텐서를 돌려주지 않는다. TorchCodec [README](https://github.com/meta-pytorch/torchcodec)는 설계를 세 가지로 요약한다. Python과 PyTorch 관례를 따르는 API, 내부에서는 FFmpeg(시스템에 이미 설치된 버전) 사용, 그리고 변환이나 학습에 바로 넣을 수 있는 PyTorch 텐서 출력.

발표 글에 따르면 2년 넘게 프로덕션에서 쓰였다. Hugging Face `datasets`, `transformers`, LeRobot이 오디오와 비디오 디코딩에 쓰고, vLLM은 멀티모달 모델로 들어오는 비디오·오디오·이미지 디코딩에 쓰며, SGLang은 비디오·오디오 디코더로 TorchCodec을 우선 사용한다.

## 설치

```bash
pip install torch torchcodec
```

README 기준으로:

- **버전:** TorchCodec `1.0`은 `torch >= 2.11`, Python `>= 3.11, <= 3.15`를 지원한다. 발표 글은 TorchCodec이 ABI stable이라서, 특정 TorchCodec 버전이 이후 PyTorch 버전에서도 계속 동작한다고 덧붙인다.
- **FFmpeg:** 비디오와 오디오에는 공유 라이브러리가 포함된 FFmpeg이 필요하다. 메이저 버전 4부터 9까지 지원한다. 이미지 디코딩·인코딩에는 FFmpeg이 전혀 필요 없다.
- **CUDA:** Linux(x86, aarch64)의 기본 wheel은 CUDA를 지원하며, GPU가 없는 머신에서도 동작한다. macOS와 Windows의 기본 wheel은 CPU 전용이다. GPU 비디오 디코딩에는 해당 코덱을 지원하는 NVDEC이 있는 GPU가 필요하다.

## 고수준 API: `VideoDecoder`

대부분의 작업은 클래스 하나로 충분하다.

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

디코더는 경로, URL, 원시 `bytes`, 인코딩된 바이트를 담은 텐서, 또는 `read`와 `seek`이 있는 파일류 객체를 받는다. 오브젝트 스토리지에서 파일 전체를 내려받지 않고 스트리밍할 때 이걸 쓰면 된다.

성능과 정확성에 중요한 생성자 인자가 몇 개 있다. 모두 1.0 소스의 `VideoDecoder` docstring에 나온 내용이다.

- **`seek_mode`**: `"exact"`(기본값)는 디코더를 만들 때 파일을 한 번 스캔해서, 프레임 `i`를 요청하면 항상 프레임 `i`를 돌려준다. `"approximate"`는 스캔을 건너뛰고 컨테이너 메타데이터를 믿는다. [성능 팁](https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/performance_tips.html)은 프레임 정확성이 중요하면 `"exact"`를 쓰고, 긴 비디오에서 몇 프레임만 디코딩한다면 `"approximate"`가 더 빠를 거라고 안내한다.
- **`num_ffmpeg_threads`**: 기본값은 `1`이다. docstring에 따르면 여러 디코더를 병렬로 돌릴 때(예: `DataLoader` 워커마다 하나씩) 이게 가장 좋을 수 있다. 디코더 하나만 단독으로 돌릴 때는 스레드를 늘리고, `0`을 주면 FFmpeg이 알아서 정한다.
- **`transforms`**: 디코딩 *도중에* 리사이즈와 크롭을 한다. `torchcodec.transforms.Resize`, `CenterCrop`, `RandomCrop`을 쓸 수 있다(TorchVision v2 transform도 받는다). 1080p 프레임을 디코더 안에서 224×224로 줄이면 원본 해상도 프레임을 메모리에 들고 있을 일이 없다. `Resize`는 항상 antialiasing이 켜진 bilinear 보간을 쓴다.
- **`dimension_order`**: `"NCHW"`(기본값) 또는 `"NHWC"`. FFmpeg은 원래 NHWC로 디코딩하고, NCHW 변환은 복사 없는 저렴한 view 연산이다.
- **`output_dtype`**: `torch.uint8`(기본값), [0, 1] 범위의 `torch.float32`, 또는 HDR 콘텐츠면 float32를 고르는 `"auto"`.

같은 성능 팁 문서는 쉬운 개선점도 짚는다. 여러 프레임이 필요하면 단일 프레임 메서드를 반복 호출하지 말고 배치 메서드(`get_frames_at`, `get_frames_in_range`, `get_frames_played_at`, `get_frames_played_in_range`)를 쓰자.

## 학습용 클립 데이터셋

비디오 모델은 보통 긴 영상에서 뽑은 짧은 클립으로 학습한다. TorchCodec은 이를 위한 샘플러를 `torchcodec.samplers`에 제공한다. `clips_at_random_indices`, `clips_at_regular_indices`, `clips_at_random_timestamps`, `clips_at_regular_timestamps`. 이들은 `data`의 shape이 `[num_clips, num_frames_per_clip, C, H, W]`인 `FrameBatch`를 돌려준다.

아래는 영상마다 무작위 8프레임 클립 하나를 디코딩 도중 리사이즈해서 돌려주는 최소한의 `Dataset`이다.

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

입맛에 맞게 고칠 수 있도록 설계 메모를 남긴다.

- **병렬성은 `DataLoader`가 맡는다.** 워커마다 FFmpeg 스레드 하나로 자기 파일을 디코딩한다. 여러 디코더를 병렬로 돌릴 때에 대한 docstring의 조언과 맞는다.
- **approximate 모드는 트레이드오프다.** 무작위 클립 학습에서는 한 프레임 어긋나는 정도는 보통 괜찮고, 스캔을 건너뛰면 아이템마다 시간이 절약된다. 라벨이 정확한 프레임에 묶여 있다면(행동 경계, 프레임 단위 어노테이션 등) `"exact"`를 쓰거나, ffprobe로 프레임 매핑을 한 번 미리 계산해서 `custom_frame_mappings`로 넘기자. 문서는 이걸 전체 스캔 없이 정확한 seek를 하는 방법으로 설명한다.
- **짧은 영상.** 클립이 영상 끝을 넘어가면 샘플러의 `policy`가 처리 방식을 정한다. `"repeat_last"`(기본값)는 마지막 프레임을 반복하고, `"wrap"`은 처음으로 돌아가고, `"error"`는 예외를 던진다.

## 오디오

`AudioDecoder`도 같은 패턴이고, 디코딩하면서 리샘플링과 채널 변환을 할 수 있다. 비디오 파일의 오디오 트랙도 읽는다.

```python
from torchcodec.decoders import AudioDecoder

decoder = AudioDecoder("interview.mp4", sample_rate=16_000, num_channels=1)
samples = decoder.get_samples_played_in_range(start_seconds=0.0, stop_seconds=5.0)

samples.data          # float tensor in [-1, 1], shape (num_channels, num_samples)
samples.sample_rate   # 16000
```

범위는 반열린 구간 `[start_seconds, stop_seconds)`이다. 리샘플링이나 채널 변환이 필요 없는 일반 WAV 파일이라면 문서는 더 빠른 `WavDecoder`를 권한다.

## 새 저수준 API: 제어가 필요할 때

1.0을 앞두고 추가된 가장 큰 기능은 저수준 빌딩 블록이다. 디코딩은 사실 세 단계이고, TorchCodec은 이제 각 단계를 객체로 노출한다.

```text
Demuxer  ->  VideoPacketDecoder  ->  ColorConverter
Packets      RawFrames (often YUV)   RGB frames

Demuxer  ->  AudioPacketDecoder  ->  AudioConverter
Packets      RawAudioSamples          AudioSamples
```

비디오 파이프라인은 이렇게 생겼다. 루프는 발표 글을 따랐고, 마지막의 `drain()`은 `VideoPacketDecoder` docstring에서 가져왔다. 코덱은 스트림이 끝났다는 신호를 받기 전까지 프레임을 붙잡고 있을 수 있어서 이 부분이 중요하다.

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

문서에 따르면 이걸로 가능해지는 것들:

- **파이프라이닝.** 각 단계가 GIL을 놓기 때문에 demux, 디코딩, 색 변환을 별도 스레드에서 돌릴 수 있다. 발표 글은 CPU에서는 디코딩과 변환을 겹치는 게 눈에 띄게 빠른 경우가 많고, CUDA에서는 GPU 색 변환이 아주 싸기 때문에 demux만 분리하는 게 나을 수 있다고 한다.
- **멀티 프로세스 파이프라인.** 패킷과 코덱 파라미터를 pickle 할 수 있어서, 한 프로세스는 demux, 다른 프로세스는 디코딩을 맡을 수 있다.
- **원시 YUV 접근.** 디코더의 plane을 변환도 복사도 없이 읽을 수 있다. 10비트 HDR은 `uint16`으로 나온다. 문서는 YUV 공간에서 바로 학습하는 것까지 언급한다.
- **demuxer 없이 디코딩.** `VideoPacketDecoder`는 코덱 파라미터와 패킷만 있으면 되므로, 패킷이 데이터베이스나 네트워크, 직접 만든 컨테이너 파서에서 와도 된다.
- **한 번에 여러 스트림.** 예를 들어 `Demuxer(path, streams=("video", "audio"))`로 비디오와 오디오를 같이.
- **끝없는 소스.** 길이도 끝도 없는 파이프나 라이브 스트림.

알아 둘 함정이 하나 있다. `Demuxer`를 seek 한 뒤에는 그 demuxer가 패킷을 넘기는 모든 패킷 디코더에서 `reset()`을 호출해야 한다. 1.0 코드는 이걸 잊으면 조용히 깨진 결과를 내는 대신 에러를 던진다.

성능에 대해서는, 코딩 에이전트가 이 API로 만든 디코딩 파이프라인을 "hill-climbing"으로 튜닝해서 **단순한 베이스라인 대비 1.4–1.9배, 똑같이 튜닝한 `VideoDecoder` 대비 최대 1.36배**의 처리량을 얻었다고 발표 글은 전한다. 하드웨어나 워크로드 정보는 튜토리얼 링크 외에는 없으니, 저자들의 환경에서 나온 수치로 받아들이고 내 환경에서도 그렇다고 보장된다고 생각하지는 말자.

## 트레이드오프와 선택 기준

- **`VideoDecoder` / `AudioDecoder`로 시작하자.** demux, 디코딩, 변환을 한 번에 처리해 주고, 샘플러와 디코더 transform을 더하면 학습·추론 로더 대부분을 감당한다.
- **저수준 API는** 프로파일링 결과 디코딩이 병목일 때, 원시 YUV나 HDR 정밀도가 필요할 때, 한 파일에서 여러 스트림을 디코딩할 때, 패킷이 일반 파일에서 오지 않을 때 꺼내 들자.
- **FFmpeg은 시스템 의존성이다.** TorchCodec은 설치된 FFmpeg을 쓴다. 덕분에 wheel이 작고 코덱 지원이 넓지만, FFmpeg 빌드가 다른 두 머신은 코덱이나 GPU 지원이 다를 수 있다. 컨테이너에서는 FFmpeg 버전을 고정하자.
- **GPU 디코딩에는 하드웨어 제약이 있다.** NVDEC이 지원하는 코덱은 GPU 세대마다 다르다. 이걸 전제로 설계하기 전에 NVIDIA의 지원 매트릭스를 확인하자.
- **exact vs. approximate seek은 속도 옵션이기 전에 정확성 결정이다.** 의도를 갖고 고르자.

## 정리

- TorchCodec 1.0(2026년 12월 2일 공개)은 비디오·오디오·이미지를 CPU나 CUDA에서 텐서로 디코딩하고 다시 인코딩하는 PyTorch의 라이브러리다.
- `torch >= 2.11`, Python 3.11–3.15, 그리고 오디오·비디오용 시스템 FFmpeg 4–9가 필요하다.
- `VideoDecoder` + `torchcodec.samplers` + 디코더 측 `Resize`면 간결하고 효율적인 클립 로더가 된다. 병렬성을 `DataLoader`가 맡는다면 `num_ffmpeg_threads=1`을 유지하자.
- 저수준 `Demuxer` → `PacketDecoder` → `Converter` API는 파이프라이닝, 원시 YUV, 멀티 스트림, 커스텀 패킷 소스를 위한 것이다. 마지막의 `drain()`과 seek 후의 `reset()`을 잊지 말자.

*참고: API 이름과 시그니처는 TorchCodec `v1.0.0` 소스와 문서로 확인했다. 예제 코드는 이 글을 위해 실행해 보지는 않았다.*

## 참고 자료

- TorchCodec 1.0 announcement (Dec 2, 2026): https://pytorch.org/blog/torchcodec-1-0-the-media-layer-of-pytorch/
- TorchCodec repository and README (installation, compatibility table): https://github.com/meta-pytorch/torchcodec
- TorchCodec `v1.0.0` source (docstrings for `VideoDecoder`, `AudioDecoder`, samplers, low-level blocks): https://github.com/meta-pytorch/torchcodec/tree/v1.0.0
- TorchCodec documentation: https://meta-pytorch.org/torchcodec/stable/index.html
- Performance tips: https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/performance_tips.html
- Low-level pipelines tutorial: https://meta-pytorch.org/torchcodec/stable/generated_examples/low_level/pipelines.html
- Sampling tutorial: https://meta-pytorch.org/torchcodec/stable/generated_examples/decoding/sampling.html
- NVIDIA video encode/decode support matrix: https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new
