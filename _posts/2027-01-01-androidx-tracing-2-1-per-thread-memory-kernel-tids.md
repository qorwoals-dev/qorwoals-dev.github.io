---
title: "androidx.tracing 2.1.0-alpha02 on the JVM: per-thread trace buffers drop from 5.5 MiB to 78 KiB, and thread IDs become real kernel TIDs"
tags: [android, tracing, perfetto, performance]
---

`androidx.tracing` 2.0 (stable since August 12, 2026) added an in-process tracing API. Your app records its own trace slices into a buffer it controls and writes them as a Perfetto trace file. You don't need a system trace session to be running. The same API works in Kotlin Multiplatform code and on a plain host JVM, so a library or a desktop tool can emit the same slices as the Android app.

Version 2.1.0-alpha02 came out on December 16, 2026. Its release notes list a few small items. Two of them are worth a measurement:

- "Reduced per-Track memory footprint in androidx.tracing. (Ib0395, b/586597136)"
- "Use Linux kernel thread IDs (/proc/thread-self) on desktop so in-process traces align with Linux Perfetto scheduling tracks. (I8631d)"

"Reduced footprint" turned out to be large. On the JVM, every thread that emitted a slice with 2.0.5 kept about 5.5 MiB of pre-allocated trace objects alive. With 2.1.0-alpha02 it keeps about 78 KiB. This post explains why, using the library sources, and shows the programs I used to measure it.

## Versions and what I ran

| Item | Version |
|---|---|
| `androidx.tracing:tracing-wire` (desktop variant) | **2.0.5** (current stable) and **2.1.0-alpha02** |
| Build | Gradle 8.14.9, Kotlin Gradle plugin 2.5.0 (Kotlin/JVM, no AGP), OpenJDK 21.0.13 |
| Trace inspection | Perfetto Python package 0.60.0 (`trace_processor` v60.0) |

Everything ran on the desktop JVM on a 2-vCPU Linux VM. I did not run anything on an Android device. The Android statements below come from reading the `tracing-android` and `tracing-wire-android` sources for the same versions. Byte counts are HotSpot numbers. ART lays out objects differently, so expect different absolute sizes on a phone, though the object counts come from the same common code.

## Background: how in-process tracing is wired

There are three pieces ([in-process tracing guide](https://developer.android.com/topic/performance/tracing/in-process-tracing)):

- **`Tracer`**: the API you call, such as `trace(category, name) { ... }`, `traceCoroutine`, `instant` and `counter`. Libraries should depend only on `androidx.tracing:tracing`.
- **`TraceSink`**: serializes events. The one in `tracing-wire` writes Perfetto `TracePacket`s to a file on a background coroutine (`Dispatchers.IO + NonCancellable` by default).
- **`TraceDriver`**: owns the sink, creates the `Tracer`, and has `flush()` and `close()`.

On Android, `tracing-wire` registers an `androidx.startup` initializer. The default driver writes to `noBackupFilesDir/perfetto_traces/`. Its categories are off unless a profiler-control receiver component has been enabled, for example by tooling that starts in-process tracing. If your `Application` implements `AbstractTraceDriver.Factory`, your driver is used instead, and its default `isCategoryEnabled` is `{ Trace.isEnabled() }`. On the JVM there is no bootstrapping, so you create the driver yourself.

One small trap: the guide's JVM snippet calls `TraceDriver(sink = sink, isEnabled = true)`. Neither 2.0.5 nor 2.1.0-alpha02 has that parameter on the desktop class. The compiler reports "No parameter with name 'isEnabled' found." Use `TraceDriver(sink = sink)` or pass `isCategoryEnabled`.

Inside the library, events are written to **tracks**. There is one `ProcessTrack`, one `ThreadTrack` per thread that has emitted something, and one `CounterTrack` per counter. Each track has its own object pool. To keep the hot path free of allocations, events are not built on demand. A track takes a `PooledTracePacketArray` (32 reusable `TraceEvent` objects) from its pool, fills it, and hands the full array to the sink. The sink serializes it and returns it to the pool.

## What 2.0.5 pre-allocated

In 2.0.5, `ProtoPool` creates every track's pool with `TRACE_PACKET_POOL_ARRAY_POOL_SIZE = 256`. `Pool`'s constructor fills it eagerly (`repeat(size) { scrapPool.addLast(factory(this)) }`). The pool itself is created lazily, the first time the track emits an event. So the first slice on any thread allocates:

- 256 arrays × 32 events = **8,192 `TraceEvent`s**, and
- for each event, the 2.0.5 constructor fills four lists of four entries each: `MetadataEntry`, `Frame`, `AttributeEntry` and category strings (`METADATA_ENTRIES_EXPECTED_SIZE = 4` and so on).

That memory is never released while the driver is alive. `ProcessTrack.threads` is a map that grows, and nothing in the sources removes a `ThreadTrack` when its thread dies. A thread pool that rotates through many threads therefore pays this cost once per thread it ever traced.

2.1.0-alpha02 changes both parts:

- Pools now start small and grow. The initial sizes are `PROCESS_TRACK_POOL_SIZE = 1`, `COUNTER_TRACK_POOL_SIZE = 2` and `THREAD_TRACK_POOL_SIZE = 4`. When `obtain()` keeps falling back to allocation, the retention capacity doubles, up to `TRACE_PACKET_POOL_ARRAY_POOL_SIZE`, which is now **64**. The KDoc says the goal is that "sustained high-throughput tracks converge to zero steady-state allocations without over-allocating cold or low-rate tracks."
- `TraceEvent` stores metadata, categories, frames and attributes in a `BlockList` that starts with one block (four for frames), not in pre-filled `MutableList`s. This is the release note's "block-backed list implementation". The old public mutable fields (`metadataEntries`, `lastMetadataEntryIndex`, ...) became read-only `List` getters. Only code that read `TraceEvent` directly, such as a custom sink, could notice the API change.

## Measuring it

Here is the build. The version is a Gradle property, so the same code runs against both releases. Repositories are `google()` plus Maven Central.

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

The program creates a driver and traces one slice on the main thread to warm up. Then it starts 32 threads one after another. Each thread records a single slice with one metadata entry and exits. After a `flush()` and a short wait for the sink to recycle arrays, it compares the used heap with the baseline. It also reads the JVM's class histogram through the `DiagnosticCommand` MBean (the same data as `jcmd <pid> GC.class_histogram`), so the result includes exact object counts, not just a heap estimate.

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

The 2.0.5 numbers match the source exactly. The run has 34 tracks (process, main, 32 workers), and 34 × 256 × 32 = 278,528 `TraceEvent`s, each with four `MetadataEntry`, four `Frame` and four `AttributeEntry` objects (278,528 × 4 = 1,114,112). For 32 one-slice threads that is about 177 MiB of heap. In 2.1.0-alpha02 there are 134 packet arrays: 33 thread tracks × 4 initial arrays, plus the process track's one and one more. That is 4,288 events. The heap delta drops by about 72×, and the histogram object counts were identical across repeated runs.

The per-thread figure is the one to keep in mind. On 2.0.5, a `Dispatchers.IO` pool, which by default can grow to "64 threads or the number of cores (whichever is larger)" ([docs](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html)), could hold over 300 MiB of trace buffers if all 64 workers emitted a slice.

## What happens to a hot thread

Small pools should not mean extra allocation on a busy thread, and the growth rule is meant to handle that. This test records 200,000 empty slices on the main thread, then flushes and counts what is still alive. It reuses `usedHeapAfterGc()` and `histogram()` from `Footprint.kt`.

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

Across four runs per version, 2.0.5 left 512 or 513 arrays: the process track's and the main thread's 256-array pools, plus one in flight. 2.1.0-alpha02 left 66 or 67. The main thread's pool reached its cap of 64, plus a few arrays for the process track and the array being filled. So the busy thread keeps a 2,048-event reserve, and quiet threads keep 128. When even 64 arrays are not enough, both versions allocate a new array instead of dropping events. A comment in `Pool.obtain()` explains why: dropping a packet could lose the end of a slice and leave unmatched begin/end pairs. Extra arrays beyond the cap are not kept when they come back to the pool.

## Kernel thread IDs on Linux

The second change affects how traces line up with system traces. A `ThreadTrack` writes a Perfetto thread descriptor with `tid = kernelTaskId`. On Android, `currentTaskId()` has always been `Os.gettid()`. On desktop, 2.0.5 returned `Thread.currentThread().id`, with the comment "We don't map to Kernel tasks ids on the JVM." In 2.1.0-alpha02, on Linux, it reads the `/proc/thread-self` symlink, which resolves to `<pid>/task/<tid>` ([proc_pid_task(5)](https://man7.org/linux/man-pages/man5/proc_thread-self.5.html), Linux 3.17 and later), and falls back to the Java ID if that fails.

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

I opened the resulting trace with Perfetto's trace processor:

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

2.0.5 (program output, then the trace):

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

With 2.0.5, the trace said `main` was thread 1 and `worker` was thread 22. Those are JVM counters, so if you merged this trace with a Linux system trace, the slices would land on the wrong thread, or on a thread that doesn't exist. With 2.1.0-alpha02, the `tid`s are the real kernel IDs, the same ones the scheduler uses. The `flush` slice comes from the library tracing itself (category `androidx.tracing`, emitted in `TraceContext.flush()`).

Matching thread IDs are not enough to merge traces on desktop. The 2.1.0-alpha02 KDoc on `TraceSink` adds a clock caveat. Desktop timestamps come from `System.nanoTime()` (`CLOCK_MONOTONIC`), but Linux Perfetto system traces use `CLOCK_BOOTTIME`. When you bundle both into one [trace archive](https://perfetto.dev/docs/concepts/merging-traces), add a [`perfetto_manifest`](https://perfetto.dev/docs/reference/perfetto-manifest) that syncs the app trace to the system trace's `MONOTONIC` clock. On Android, timestamps already use `CLOCK_BOOTTIME`, so you only need a distinct `sequenceId` per trace source.

## Trade-offs and when to care

- **Who is affected on Android.** The per-thread cost only exists when categories are enabled. With the auto-initialized driver, that means in-process tracing has been switched on. With your own `Factory` driver, it depends on what your `isCategoryEnabled` returns: the default follows `Trace.isEnabled()`, and a lambda that always returns `true` traces everything all the time. If you ship field tracing that is always on with 2.0.x, measure your heap. I measured HotSpot, not ART.
- **2.1.0-alpha02 is an alpha.** It also brings 2.1.0-alpha01's changes: Perfetto `InlineCallstack` protos, and per-category enabling from benchmarks via `PerfettoTraceRule`. Weigh that before moving production code off 2.0.5. If you stay on 2.0.x, keep the number of traced threads small. Trace on a few long-lived threads, or use category filtering so worker pools don't emit.
- **Steady state still costs something.** 78 KiB per quiet thread on HotSpot is not zero. A thread that has been hot keeps up to 64 arrays (2,048 events) for the driver's lifetime, because the pool's capacity only grows.
- **What I didn't test:** ART object sizes, coroutine-heavy workloads (`traceCoroutine` slices are also written to per-thread tracks, so they hit the same pools), and macOS or Windows, where the desktop code still uses Java thread IDs.

## Takeaways

- In `androidx.tracing` 2.0.x, the first slice on a thread pre-allocates 256 × 32 trace events plus their entry lists. On HotSpot that was about 5.5 MiB per thread, and it stays allocated while the driver is alive.
- 2.1.0-alpha02 starts thread pools at 4 arrays and grows them to at most 64 under load. In the same test that measured about 78 KiB per thread, with no dropped events.
- On Linux desktop, 2.1.0-alpha02 records kernel TIDs, so in-process slices land on the correct threads when merged with system traces. Timestamps still need a `perfetto_manifest` clock sync.
- The guide's JVM snippet passes `isEnabled = true`. That parameter doesn't exist; use `TraceDriver(sink = sink)`.

## References

- AndroidX Tracing release notes (2.1.0-alpha02, 2.1.0-alpha01, 2.0.5, 2.0.0): https://developer.android.com/jetpack/androidx/releases/tracing
- In-process tracing guide: https://developer.android.com/topic/performance/tracing/in-process-tracing
- Sources jars on Google Maven: `androidx.tracing:tracing-desktop`, `tracing-wire-desktop`, `tracing-android`, `tracing-wire-android` (2.0.5 and 2.1.0-alpha02): https://dl.google.com/android/maven2/androidx/tracing/group-index.xml
- proc_pid_task(5), `/proc/thread-self`: https://man7.org/linux/man-pages/man5/proc_thread-self.5.html
- Perfetto, merging traces: https://perfetto.dev/docs/concepts/merging-traces
- Perfetto, `perfetto_manifest` reference: https://perfetto.dev/docs/reference/perfetto-manifest
