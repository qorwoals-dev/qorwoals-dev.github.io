---
title: "androidx.tracing 2.1.0-alpha02를 JVM에서 재 보기: 스레드당 트레이스 버퍼 5.5 MiB → 78 KiB, 스레드 ID는 진짜 커널 TID로"
tags: [android, tracing, perfetto, performance]
english_post: /blog/androidx-tracing-2-1-per-thread-memory-kernel-tids/
---

`androidx.tracing` 2.0(2026년 8월 12일 stable)부터 in-process tracing API가 생겼습니다. 시스템 트레이스 세션이 없어도 앱이 직접 트레이스 슬라이스를 자기 버퍼에 기록하고, 이를 Perfetto 트레이스 파일로 씁니다. 같은 API가 Kotlin Multiplatform 코드와 일반 호스트 JVM에서도 동작하므로, 라이브러리나 데스크톱 도구도 Android 앱과 같은 슬라이스를 남길 수 있습니다.

2026년 12월 16일에 나온 2.1.0-alpha02의 릴리스 노트는 짧습니다. 그중 두 줄은 직접 측정해 볼 가치가 있었습니다.

- "Reduced per-Track memory footprint in androidx.tracing. (Ib0395, b/586597136)"
- "Use Linux kernel thread IDs (/proc/thread-self) on desktop so in-process traces align with Linux Perfetto scheduling tracks. (I8631d)"

"메모리 사용량 감소"는 생각보다 컸습니다. JVM에서 2.0.5는 슬라이스를 한 번이라도 남긴 스레드마다 미리 할당한 트레이스 객체를 약 5.5 MiB씩 붙잡고 있었고, 2.1.0-alpha02는 약 78 KiB만 유지합니다. 이 글에서는 라이브러리 소스를 보며 그 이유를 설명하고, 측정에 쓴 프로그램을 함께 보여 줍니다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| `androidx.tracing:tracing-wire` (desktop variant) | **2.0.5**(현재 stable)와 **2.1.0-alpha02** |
| 빌드 | Gradle 8.14.9, Kotlin Gradle plugin 2.5.0 (Kotlin/JVM, AGP 없음), OpenJDK 21.0.13 |
| 트레이스 확인 | Perfetto Python 패키지 0.60.0 (`trace_processor` v60.0) |

모든 실행은 2-vCPU Linux VM의 데스크톱 JVM에서 했고, Android 기기에서는 돌려 보지 않았습니다. 아래에 나오는 Android 관련 내용은 같은 버전의 `tracing-android`, `tracing-wire-android` 소스를 읽고 정리한 것입니다. 바이트 수치는 HotSpot 기준입니다. ART는 객체 레이아웃이 다르므로 폰에서는 절대 크기가 다르게 나올 수 있습니다. 다만 객체 개수는 같은 공통 코드에서 나옵니다.

## 배경: in-process tracing의 구성

구성 요소는 셋입니다([in-process tracing 가이드](https://developer.android.com/topic/performance/tracing/in-process-tracing)).

- **`Tracer`**: 실제로 호출하는 API입니다. `trace(category, name) { ... }`, `traceCoroutine`, `instant`, `counter` 등이 있습니다. 라이브러리는 `androidx.tracing:tracing`에만 의존하면 됩니다.
- **`TraceSink`**: 이벤트를 직렬화합니다. `tracing-wire`에 들어 있는 sink는 Perfetto `TracePacket`을 백그라운드 코루틴(기본값 `Dispatchers.IO + NonCancellable`)에서 파일에 씁니다.
- **`TraceDriver`**: sink를 소유하고 `Tracer`를 만들며, `flush()`와 `close()`를 제공합니다.

Android에서는 `tracing-wire`가 `androidx.startup` initializer를 등록합니다. 기본 driver는 `noBackupFilesDir/perfetto_traces/`에 기록합니다. 다만 프로파일러 제어용 receiver 컴포넌트가 켜지기 전까지는 카테고리가 모두 꺼져 있습니다. 예를 들어 도구가 in-process tracing을 시작하면 이 컴포넌트가 켜집니다. `Application`이 `AbstractTraceDriver.Factory`를 구현하면 직접 만든 driver를 쓰게 되는데, 이때 `isCategoryEnabled`의 기본값은 `{ Trace.isEnabled() }`입니다. JVM에는 이런 자동 초기화가 없으므로 driver를 직접 만들어야 합니다.

작은 함정이 하나 있습니다. 가이드의 JVM 예제는 `TraceDriver(sink = sink, isEnabled = true)`를 호출하는데, 2.0.5와 2.1.0-alpha02의 desktop 클래스 모두 이런 파라미터가 없습니다. 컴파일하면 "No parameter with name 'isEnabled' found." 오류가 납니다. `TraceDriver(sink = sink)`로 쓰거나 `isCategoryEnabled`를 넘기면 됩니다.

라이브러리 내부에서 이벤트는 **track**에 기록됩니다. `ProcessTrack`이 하나 있고, 무언가를 기록한 스레드마다 `ThreadTrack`이 하나씩, 카운터마다 `CounterTrack`이 하나씩 생깁니다. 각 track은 자기만의 객체 풀을 가집니다. 핫 패스에서 할당을 피하려고 이벤트를 그때그때 만들지 않습니다. track은 풀에서 `PooledTracePacketArray`(재사용 가능한 `TraceEvent` 32개)를 하나 꺼내 채우고, 가득 차면 sink에 넘깁니다. sink는 이를 직렬화한 뒤 풀에 돌려줍니다.

## 2.0.5가 미리 할당하던 것

2.0.5의 `ProtoPool`은 모든 track의 풀을 `TRACE_PACKET_POOL_ARRAY_POOL_SIZE = 256`으로 만들고, `Pool` 생성자가 이 풀을 즉시 다 채웁니다(`repeat(size) { scrapPool.addLast(factory(this)) }`). 풀 자체는 track이 처음 이벤트를 기록할 때 lazy하게 생성됩니다. 따라서 어느 스레드든 첫 슬라이스를 기록하는 순간 다음이 할당됩니다.

- 배열 256개 × 이벤트 32개 = **`TraceEvent` 8,192개**
- 이벤트마다 2.0.5 생성자가 채워 두는 리스트 네 개(`MetadataEntry`, `Frame`, `AttributeEntry`, 카테고리 문자열, 각 4칸. `METADATA_ENTRIES_EXPECTED_SIZE = 4` 등)

이 메모리는 driver가 살아 있는 동안 해제되지 않습니다. `ProcessTrack.threads`는 계속 커지기만 하는 맵이고, 스레드가 종료돼도 `ThreadTrack`을 제거하는 코드가 소스에 없습니다. 그래서 여러 스레드를 돌려 쓰는 스레드 풀은 한 번이라도 트레이스를 남긴 스레드 수만큼 이 비용을 냅니다.

2.1.0-alpha02는 두 부분을 모두 바꿨습니다.

- 풀이 작게 시작해서 필요할 때 커집니다. 초기 크기는 `PROCESS_TRACK_POOL_SIZE = 1`, `COUNTER_TRACK_POOL_SIZE = 2`, `THREAD_TRACK_POOL_SIZE = 4`입니다. `obtain()`이 계속 새 할당으로 넘어가면 보관 용량을 두 배씩 늘리고, 상한은 `TRACE_PACKET_POOL_ARRAY_POOL_SIZE`로 이제 **64**입니다. KDoc은 목표를 "sustained high-throughput tracks converge to zero steady-state allocations without over-allocating cold or low-rate tracks"라고 설명합니다.
- `TraceEvent`는 메타데이터, 카테고리, 프레임, 속성을 미리 채운 `MutableList` 대신 `BlockList`에 담습니다. `BlockList`는 블록 하나로 시작합니다(프레임은 네 개). 릴리스 노트의 "block-backed list implementation"이 이것입니다. 예전의 public mutable 필드(`metadataEntries`, `lastMetadataEntryIndex` 등)는 읽기 전용 `List` getter로 바뀌었습니다. 이 API 변경은 커스텀 sink처럼 `TraceEvent`를 직접 읽는 코드에만 영향을 줍니다.

## 측정

빌드 파일입니다. 버전을 Gradle 프로퍼티로 받으므로 같은 코드를 두 릴리스에 모두 돌릴 수 있습니다. 저장소는 `google()`과 Maven Central입니다.

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

val tracing = providers.gradleProperty("tracingVersion").getOrElse("2.1.0-alpha02")

dependencies {
    implementation("androidx.tracing:tracing-wire:$tracing")
}

kotlin { jvmToolchain(21) }
application { mainClass.set(providers.gradleProperty("main").getOrElse("MainKt")) }
```

프로그램은 driver를 만들고 메인 스레드에서 슬라이스 하나로 워밍업합니다. 그다음 스레드 32개를 차례로 실행하는데, 각 스레드는 메타데이터 하나가 붙은 슬라이스를 한 번 기록하고 끝납니다. `flush()`를 호출하고 sink가 배열을 회수할 시간을 잠깐 준 뒤, 사용 중인 힙을 기준값과 비교합니다. 여기에 `DiagnosticCommand` MBean으로 JVM 클래스 히스토그램(`jcmd <pid> GC.class_histogram`과 같은 데이터)도 읽습니다. 그래서 힙 추정치만이 아니라 정확한 객체 개수까지 얻을 수 있습니다.

```kotlin
import androidx.tracing.wire.TraceDriver
import androidx.tracing.wire.TraceSink
import java.io.File
import java.lang.management.ManagementFactory
import javax.management.ObjectName
import kotlin.concurrent.thread

fun usedHeapAfterGc(): Long {
    repeat(3) { System.gc(); Thread.sleep(100) }
    val rt = Runtime.getRuntime()
    return rt.totalMemory() - rt.freeMemory()
}

/** Instance count and shallow bytes per class, from the JVM's own class histogram. */
fun histogram(prefix: String): Map<String, Pair<Long, Long>> {
    val text = ManagementFactory.getPlatformMBeanServer().invoke(
        ObjectName("com.sun.management:type=DiagnosticCommand"),
        "gcClassHistogram", arrayOf<Any>(arrayOf<String>()), arrayOf("[Ljava.lang.String;"),
    ) as String
    return text.lines().mapNotNull { line ->
        val cols = line.trim().split(Regex("\\s+"))
        if (cols.size >= 4 && cols[3].startsWith(prefix)) cols[3] to (cols[1].toLong() to cols[2].toLong())
        else null
    }.toMap()
}

fun main(args: Array<String>) {
    val threads = args.firstOrNull()?.toInt() ?: 32
    val dir = File("out/footprint").apply { mkdirs() }
    val driver = TraceDriver(sink = TraceSink(directory = dir))
    val tracer = driver.tracer
    tracer.trace("com.example", "warmup") { }
    driver.flush()
    val before = usedHeapAfterGc()

    repeat(threads) { i ->
        thread(name = "worker-$i") {
            tracer.trace("com.example", "work", metadataBlock = { addMetadataEntry("i", i.toLong()) }) {
                Thread.sleep(1)
            }
        }.join()
    }
    driver.flush()
    Thread.sleep(500) // let the sink drain and recycle packet arrays
    val after = usedHeapAfterGc()

    println("threads traced: $threads")
    println("heap delta: ${(after - before) / 1024} KiB (${(after - before) / threads / 1024} KiB per thread)")
    for ((cls, v) in histogram("androidx.tracing.").entries.sortedByDescending { it.value.second }.take(4)) {
        println("  %-45s %8d instances %10d bytes".format(cls, v.first, v.second))
    }
    driver.close()
}
```

2.0.5:

```text
threads traced: 32
heap delta: 181719 KiB (5678 KiB per thread)
  androidx.tracing.MetadataEntry                 1114112 instances   53477376 bytes
  androidx.tracing.AttributeEntry                1114112 instances   26738688 bytes
  androidx.tracing.Frame                         1114112 instances   26738688 bytes
  androidx.tracing.TraceEvent                     278528 instances   26738688 bytes
```

2.1.0-alpha02:

```text
threads traced: 32
heap delta: 2524 KiB (78 KiB per thread)
  androidx.tracing.BlockList                       17155 instances     411720 bytes
  androidx.tracing.TraceEvent                       4288 instances     343040 bytes
  androidx.tracing.PooledTracePacketArray            134 instances       3216 bytes
  androidx.tracing.ThreadTrack                        33 instances       2640 bytes
```

2.0.5의 숫자는 소스와 정확히 맞습니다. 이 실행에는 track이 34개(process, main, worker 32개) 있고, 34 × 256 × 32 = 278,528개의 `TraceEvent`가 생깁니다. 이벤트마다 `MetadataEntry`, `Frame`, `AttributeEntry`가 4개씩 붙으니 각각 278,528 × 4 = 1,114,112개입니다. 슬라이스 하나씩만 기록한 스레드 32개 때문에 힙이 약 177 MiB 늘어난 셈입니다. 2.1.0-alpha02에서는 패킷 배열이 134개입니다. 스레드 track 33개 × 초기 배열 4개에 process track 몫 1개, 그리고 1개가 더 있습니다. 이벤트로는 4,288개입니다. 힙 증가량은 약 72배 줄었고, 히스토그램의 객체 개수는 반복 실행해도 똑같았습니다.

기억해 둘 숫자는 스레드당 비용입니다. `Dispatchers.IO`의 스레드 수 상한은 기본적으로 "64 threads or the number of cores (whichever is larger)"입니다([문서](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html)). 2.0.5에서 워커 64개가 모두 슬라이스를 남기면 트레이스 버퍼만으로 300 MiB가 넘을 수 있습니다.

## 바쁜 스레드에서는 어떻게 되나

풀이 작아졌다고 바쁜 스레드에서 할당이 늘어나면 안 되고, 풀이 커지는 규칙이 바로 그 경우를 위한 것입니다. 아래 테스트는 메인 스레드에서 빈 슬라이스를 200,000개 기록한 뒤 flush하고, 살아 있는 객체 수를 셉니다. `Footprint.kt`의 `usedHeapAfterGc()`와 `histogram()`을 그대로 씁니다.

```kotlin
import androidx.tracing.wire.TraceDriver
import androidx.tracing.wire.TraceSink
import java.io.File

fun main() {
    val driver = TraceDriver(sink = TraceSink(directory = File("out/burst").apply { mkdirs() }))
    val tracer = driver.tracer
    repeat(200_000) { tracer.trace("com.example", "tick") { } }
    driver.flush()
    Thread.sleep(500)
    usedHeapAfterGc()
    val arrays = histogram("androidx.tracing.PooledTracePacketArray").values.sumOf { it.first }
    val events = histogram("androidx.tracing.TraceEvent").values.sumOf { it.first }
    println("after 200,000 slices on one thread: $arrays packet arrays, $events TraceEvents alive")
    driver.close()
}
```

```text
2.0.5:         after 200,000 slices on one thread: 513 packet arrays, 16422 TraceEvents alive
2.1.0-alpha02: after 200,000 slices on one thread: 66 packet arrays, 2118 TraceEvents alive
```

버전마다 네 번씩 돌렸습니다. 2.0.5는 배열이 512~513개 남았습니다. process track과 메인 스레드의 256개짜리 풀 두 개에, 처리 중인 배열 하나입니다. 2.1.0-alpha02는 66~67개였습니다. 메인 스레드의 풀이 상한인 64까지 커졌고, 여기에 process track 몫과 채우는 중인 배열 몇 개가 더해집니다. 즉 바쁜 스레드는 이벤트 2,048개 분량을 예비로 두고, 한가한 스레드는 128개만 둡니다. 64개로도 부족하면 두 버전 모두 이벤트를 버리지 않고 배열을 새로 할당합니다. `Pool.obtain()`의 주석에 이유가 있습니다. 패킷을 버리면 슬라이스의 끝을 잃어 begin/end 짝이 맞지 않게 될 수 있기 때문입니다. 상한을 넘어 할당된 배열은 풀로 돌아올 때 보관하지 않습니다.

## Linux의 커널 스레드 ID

두 번째 변경은 시스템 트레이스와 맞춰 볼 때 중요합니다. `ThreadTrack`은 Perfetto thread descriptor에 `tid = kernelTaskId`를 기록합니다. Android의 `currentTaskId()`는 처음부터 `Os.gettid()`였습니다. 데스크톱에서 2.0.5는 "We don't map to Kernel tasks ids on the JVM."이라는 주석과 함께 `Thread.currentThread().id`를 반환했습니다. 2.1.0-alpha02는 Linux에서 `/proc/thread-self` 심볼릭 링크를 읽습니다. 이 링크는 `<pid>/task/<tid>`를 가리키며([proc_pid_task(5)](https://man7.org/linux/man-pages/man5/proc_thread-self.5.html), Linux 3.17 이상), 읽지 못하면 Java ID로 돌아갑니다.

```kotlin
import androidx.tracing.wire.TraceDriver
import androidx.tracing.wire.TraceSink
import java.io.File
import java.nio.file.Files
import java.nio.file.Paths
import kotlin.concurrent.thread

fun kernelTid(): Long =
    Files.readSymbolicLink(Paths.get("/proc/thread-self")).toString().substringAfterLast('/').toLong()

fun main() {
    val dir = File("out/ids").apply { mkdirs() }
    TraceDriver(sink = TraceSink(directory = dir)).use { driver ->
        val tracer = driver.tracer
        val t = Thread.currentThread()
        println("${t.name}: java id=${t.threadId()}, kernel tid=${kernelTid()}")
        tracer.trace("com.example", "onMain") { Thread.sleep(5) }
        thread(name = "worker") {
            val w = Thread.currentThread()
            println("${w.name}: java id=${w.threadId()}, kernel tid=${kernelTid()}")
            tracer.trace("com.example", "onWorker") { Thread.sleep(5) }
        }.join()
    }
}
```

결과 트레이스는 Perfetto trace processor로 열었습니다.

```python
import sys
from perfetto.trace_processor import TraceProcessor
tp = TraceProcessor(trace=sys.argv[1])
for q in sys.argv[2:]:
    for r in tp.query(q):
        print(r.__dict__)
```

```bash
python tp.py out/ids/*.perfetto-trace "select t.tid, t.name as thread, s.name as slice from slice s join thread_track tt on s.track_id = tt.id join thread t using (utid) order by s.ts"
```

2.0.5 (프로그램 출력, 그다음 트레이스 내용):

```text
main: java id=1, kernel tid=31586
worker: java id=22, kernel tid=31607
{'tid': 1, 'thread': 'main', 'slice': 'onMain'}
{'tid': 22, 'thread': 'worker', 'slice': 'onWorker'}
{'tid': 1, 'thread': 'main', 'slice': 'flush'}
```

2.1.0-alpha02:

```text
main: java id=1, kernel tid=31968
worker: java id=22, kernel tid=31989
{'tid': 31968, 'thread': 'main', 'slice': 'onMain'}
{'tid': 31989, 'thread': 'worker', 'slice': 'onWorker'}
{'tid': 31968, 'thread': 'main', 'slice': 'flush'}
```

2.0.5의 트레이스에서는 `main`이 스레드 1, `worker`가 스레드 22로 기록됐습니다. 이 값은 JVM 내부 카운터라서, 이 트레이스를 Linux 시스템 트레이스와 합치면 슬라이스가 엉뚱한 스레드나 존재하지 않는 스레드에 붙습니다. 2.1.0-alpha02에서는 `tid`가 스케줄러가 쓰는 것과 같은 실제 커널 ID입니다. `flush` 슬라이스는 라이브러리가 자기 자신을 트레이스한 것입니다(카테고리 `androidx.tracing`, `TraceContext.flush()`에서 기록).

데스크톱에서는 스레드 ID만 맞는다고 트레이스를 합칠 수 있는 것은 아닙니다. 2.1.0-alpha02의 `TraceSink` KDoc에는 시계에 관한 주의 사항이 추가됐습니다. 데스크톱 타임스탬프는 `System.nanoTime()`(`CLOCK_MONOTONIC`)인데, Linux Perfetto 시스템 트레이스는 `CLOCK_BOOTTIME`을 씁니다. 그래서 둘을 하나의 [trace archive](https://perfetto.dev/docs/concepts/merging-traces)로 묶을 때는 [`perfetto_manifest`](https://perfetto.dev/docs/reference/perfetto-manifest)를 넣어 앱 트레이스를 시스템 트레이스의 `MONOTONIC` 시계에 맞춰야 합니다. Android는 타임스탬프가 이미 `CLOCK_BOOTTIME`이므로, 트레이스 소스마다 `sequenceId`만 다르게 주면 됩니다.

## 트레이드오프와 신경 써야 할 때

- **Android에서 영향받는 경우.** 스레드당 비용은 카테고리가 켜져 있을 때만 생깁니다. 자동 초기화된 driver라면 in-process tracing이 켜진 상태여야 하고, 직접 만든 `Factory` driver라면 `isCategoryEnabled`가 무엇을 반환하는지에 달려 있습니다. 기본값은 `Trace.isEnabled()`를 따르고, 항상 `true`를 반환하는 람다를 넘기면 늘 모든 것을 트레이스합니다. 2.0.x로 필드 트레이싱을 항상 켜 둔 채 배포하고 있다면 힙을 측정해 보세요. 제가 잰 것은 ART가 아니라 HotSpot입니다.
- **2.1.0-alpha02는 alpha입니다.** 2.1.0-alpha01의 변경도 함께 들어옵니다. Perfetto `InlineCallstack` proto, 그리고 `PerfettoTraceRule`로 benchmark에서 카테고리별로 켜는 기능입니다. 프로덕션 코드를 2.0.5에서 옮기기 전에 따져 보세요. 2.0.x에 머문다면 트레이스하는 스레드 수를 줄이는 게 좋습니다. 오래 사는 몇몇 스레드에서만 트레이스하거나, 카테고리 필터로 워커 풀에서는 이벤트가 나오지 않게 하세요.
- **정상 상태에도 비용은 있습니다.** HotSpot 기준 한가한 스레드당 78 KiB는 0이 아닙니다. 한 번 바빴던 스레드는 풀 용량이 늘어나기만 하므로, driver가 살아 있는 동안 배열을 최대 64개(이벤트 2,048개)까지 유지합니다.
- **테스트하지 않은 것:** ART에서의 객체 크기, 코루틴 위주 워크로드(`traceCoroutine` 슬라이스도 스레드별 track에 기록되므로 같은 풀을 씁니다), 그리고 여전히 Java 스레드 ID를 쓰는 macOS와 Windows.

## 정리

- `androidx.tracing` 2.0.x에서는 어떤 스레드든 첫 슬라이스를 기록할 때 트레이스 이벤트 256 × 32개와 그에 딸린 엔트리 리스트를 미리 할당합니다. HotSpot에서 스레드당 약 5.5 MiB였고, driver가 살아 있는 동안 유지됩니다.
- 2.1.0-alpha02는 스레드 풀을 배열 4개로 시작해 부하가 있을 때 최대 64개까지 늘립니다. 같은 테스트에서 스레드당 약 78 KiB였고, 버려진 이벤트는 없었습니다.
- Linux 데스크톱에서 2.1.0-alpha02는 커널 TID를 기록하므로, 시스템 트레이스와 합쳤을 때 in-process 슬라이스가 올바른 스레드에 붙습니다. 타임스탬프는 여전히 `perfetto_manifest`로 시계를 맞춰야 합니다.
- 가이드의 JVM 예제에 있는 `isEnabled = true`는 존재하지 않는 파라미터입니다. `TraceDriver(sink = sink)`를 쓰세요.

## 참고 자료

- AndroidX Tracing release notes (2.1.0-alpha02, 2.1.0-alpha01, 2.0.5, 2.0.0): https://developer.android.com/jetpack/androidx/releases/tracing
- In-process tracing guide: https://developer.android.com/topic/performance/tracing/in-process-tracing
- Sources jars on Google Maven: `androidx.tracing:tracing-desktop`, `tracing-wire-desktop`, `tracing-android`, `tracing-wire-android` (2.0.5 and 2.1.0-alpha02): https://dl.google.com/android/maven2/androidx/tracing/group-index.xml
- proc_pid_task(5), `/proc/thread-self`: https://man7.org/linux/man-pages/man5/proc_thread-self.5.html
- Perfetto, merging traces: https://perfetto.dev/docs/concepts/merging-traces
- Perfetto, `perfetto_manifest` reference: https://perfetto.dev/docs/reference/perfetto-manifest
