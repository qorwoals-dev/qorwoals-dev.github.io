---
title: "Inside ART's time-based GC trigger: the square-root rule, read from the Android 17 source"
tags: [android, art, garbage-collection, performance]
---

On December 17, 2026, the Android Developers Blog published a long post by Richard Uhler on **time-based garbage collection triggering** in the Android Runtime (ART). ART is changing how it decides *when* to collect garbage. The change is planned to be on by default on Android 18 and higher, for every app, whatever its `targetSdk`. Pixel devices on Android 17 already run it.

I covered the app-facing checklist briefly on December 12 (stop calling `System.gc()`, and stop reading `Runtime.totalMemory()` as "used memory"). This post is about the mechanism. I read the trigger's C++ source in AOSP, ported its core to a small Kotlin model, and ran that model on the JVM. The goal is to understand one idea well: **a time-based trigger lets the heap grow with the square root of the allocation rate, and that keeps GC CPU and wasted memory in balance.**

## Versions and what I ran

| Item | Version |
|---|---|
| ART source read | AOSP `platform/art`, branch `android17-qpr2-release` (commit `17abc0e`, September 13, 2026); also compared with tag `android-17.0.0_r1` |
| Framework source read | `platform/frameworks/base`, branch `android17-qpr2-release` (commit `008444a`) |
| Kotlin compiler | 2.5.0 (`-Werror`) |
| JDK | OpenJDK 21.0.13 |

The Kotlin model is mine, not ART. It is a simplified port of one class, `TimeBasedGcTrigger`, and its numbers come from assumptions that I state below. I did not run anything on a device or an emulator. The Android 18 build may differ from the Android 17 QPR2 source I read.

## Background: the old trigger is a target footprint

Before this change, ART used **utilization-based** triggering. After each GC it sets a *target footprint*, the heap size at which the next GC starts. Here is the blog's pseudocode, condensed, with its sample values for a 6 GB phone:

```text
delta = bytes_allocated × (1.0 / heaptargetutilization − 1.0)
delta = min(delta, heapmaxfree)        # e.g. 32 MB
delta = max(delta, heapminfree)        # e.g. 8 MB
if foreground:
  delta = delta × (1 + foreground-heap-growth-multiplier)
target_footprint = min(bytes_allocated + delta, growth_limit)
```

There are seven tuning knobs (`heapsize`, `heapgrowthlimit`, `heapstartsize`, `heaptargetutilization`, `heapminfree`, `heapmaxfree` and the foreground multiplier). Device makers set them per RAM class. The blog points out that the reference settings for 4 GB and 6 GB devices date from 2019, and that nothing has been added since for 12 GB or 16 GB devices.

Time plays no part in that formula, which causes two problems:

1. **Garbage per cycle doesn't depend on the allocation rate.** A background app with 100 MB live hits `heapmaxfree` and collects every 32 MB allocated. If it allocates 32 times faster, it collects 32 times more often.
2. **Idle apps keep their garbage.** If an app allocates a burst and then stops just below the target footprint, nothing ever triggers a GC. Some apps worked around this with periodic `System.gc()` calls. Those calls are expensive, full, compacting collections.

## The time-based rule

The new trigger balances two costs:

- **CPU:** the fraction of one CPU spent on GC, which is the cost of one GC divided by the time between GCs.
- **Memory:** the fraction of *device* RAM taken by potentially unreachable objects.

ART collects when those two fractions would be equal. The blog's worked example uses a 200 ms GC every 30 seconds (about 0.67% of a CPU) and 60 MB of garbage on an 8 GB device (about 0.73% of RAM). ART would collect slightly sooner, and the two settle at about 0.7% each.

In practice this becomes a threshold on an *area*. As garbage builds up at a constant rate, "bytes allocated since the last GC" plotted against time forms a triangle. ART collects when the triangle's area reaches:

```text
threshold = 0.5 × cpu_cost_of_gc × total_device_memory
```

Here is why that gives a square root. Say an app allocates at rate `r`, a GC costs `C`, and the device has `M` bytes of RAM. The triangle's area after time `t` is `0.5 · r · t²`. Setting it equal to `0.5 · C · M` gives:

```text
t       = sqrt(C · M / r)          # time between GCs
garbage = r · t = sqrt(C · M · r)  # heap growth before each GC
C / t   = garbage / M = sqrt(C · r / M)
```

The last line is the balance condition: at the trigger point, the CPU fraction equals the memory fraction. Garbage per cycle grows with √r rather than staying fixed. The paper the blog cites, Kirisame, Shenoy and Panchekha, "Optimal Heap Limits for Reducing Browser Memory Use" (OOPSLA 2022), derives this "square-root" heap limit rule and shows that it minimizes total memory across many heaps for a given total GC time, with no communication between heaps. That fits Android, where many processes share one phone's RAM.

## What the source actually does

The logic lives in `runtime/gc/time_based_gc_trigger.cc` on the QPR2 branch. At the `android-17.0.0_r1` tag the same logic was still inline in `heap.cc`. These are the parts worth knowing.

**The threshold is reset after every GC.** `GcCompleted()` sets `time_based_gc_threshold_ = time_based_gc_threshold_factor_ * gc_cost_ms`. The factor is `total_memory_kb / memory_gc_cost_factor`. When the `time_based_gc_triggering_via_integral` flag is on, the cost factor is doubled first, which gives the blog's 0.5. `gc_cost_ms` is the *measured thread CPU time* of the GC that just finished. If ART gets faster, or the device has more RAM, the trigger adapts without anyone editing a tuning file.

**There is one knob.** The default `memory_gc_cost_factor` is `1.0` (`kDefaultMemoryGcCostFactor`). In `AndroidRuntime.cpp`, the system property `dalvik.vm.heap-memory-gc-cost-factor` maps to `-XX:HeapMemoryGcCostFactor`, and `dalvik.vm.enable_time_based_gc_trigger` maps to `-XX:EnableTimeBasedGcTrigger`. The built-in default for the latter is `false`. `runtime.cc` also checks a kill switch, `persist.device_config.runtime_native_boot.force_disable_time_based_gc_trigger`. Together these are the switches that keep the feature optional per device.

**Progress is an integral.** With the integral flag, `TimeIntegral::AddSample()` adds `elapsed_ms × kb_allocated_since_gc` each time it is sampled. Without the flag, progress is simply `kb_since_gc × ms_since_gc`. For a constant allocation rate, the halved threshold and the triangle's halved area cancel out. Both variants then trigger at the same moment, and my model reproduces that.

**Pure-time triggering uses a scheduled heap task.** If the app stops allocating, no allocation will ever check the threshold. So ART schedules a `TimeBasedGcThresholdCheckTask` on the `HeapTaskDaemon` thread. Rescheduling it on every allocation would take a lock each time, so ART deliberately schedules it early. If the app is still allocating, the next check goes at `sqrt(time_since_gc × time_to_threshold)`, which is where a constant rate would meet the threshold (the derivation is in a source comment). Checks are throttled to at least 10 ms apart. A trigger caused by time alone shows up as a `PureTimeGcRequested` trace section.

**A growth-limit guard.** Because the heap can now grow further during bursts, the trigger samples the allocation rate every time the heap covers 25% of the remaining distance to the growth limit. If the projected time to reach the limit gets close to the expected GC duration, it requests a `ProactiveGcRequested` collection. The expected duration is the largest of the last, average young and average full GC CPU times. `concurrent_start_bytes` is kept as a last-resort backstop.

**Young vs. full is a throughput comparison.** After a young GC, the source solves `(X − Ny)/Ey > (X − Nf)/Ef` for `X`. Here `Ny` and `Nf` are the bytes alive after the last GC and after the last full GC, and `Ey` and `Ef` are the average young and full GC CPU costs. Below that `X`, a full GC is expected to reclaim more per millisecond, so it asks for a full GC. In that case it also adds a penalty to the progress. The penalty accounts for garbage that only a full GC can see.

**`totalMemory()` becomes the growth limit.** In `heap.cc`, when the trigger is enabled, each concurrent GC ends with `SetIdealFootprint(growth_limit_)`. A source comment explains that this is a generous fallback "for use in things like GetTotalMemory". `GetTotalMemory()` returns `max(target_footprint_, bytes_allocated)`, so `Runtime.totalMemory()` reports roughly the growth limit, as the blog says. `totalMemory() - freeMemory()` still equals bytes allocated.

**Startup still has a special path.** The blog says time-based triggering doesn't *need* special handling for the first collection. In the QPR2 source, though, the post-fork code still raises the footprint to the growth limit at launch and schedules shrink tasks. It also calls `time_based_gc_trigger_.Reset()`, which makes `IsActive()` return `false` until the first GC completes. So the first collection is still triggered the old way, and the time-based rule takes over after it.

## A runnable model

To see the behavior, I ported the core of `TimeBasedGcTrigger` (integral variant) and the blog's utilization pseudocode to Kotlin. To keep it small, I left out the young/full heuristics, the growth-limit guard and native allocations. The model assumes the following: a background app, a fixed 100 MiB live heap, a GC that frees all garbage instantly, an assumed 50 ms CPU per GC, and an 8 GiB device. Utilization uses the blog's 6 GB sample knobs.

```kotlin
// A simplified JVM model of two ART GC triggering policies.
// Time-based part follows TimeBasedGcTrigger (AOSP art, android17-qpr2-release),
// "via integral" variant, without the young/full heuristics or growth-limit sampling.
import kotlin.math.max
import kotlin.math.min

const val MB = 1024L // the model counts in KB

// ---- Utilization-based policy (pseudocode from the Android Developers Blog) ----
class UtilizationTrigger(
    private val targetUtilization: Double = 0.5, // heaptargetutilization
    private val minFreeKb: Long = 8 * MB,          // heapminfree
    private val maxFreeKb: Long = 32 * MB,         // heapmaxfree
    private val growthLimitKb: Long = 256 * MB,    // heapgrowthlimit
) {
    var targetFootprintKb = 0L
        private set

    fun gcCompleted(liveKb: Long) {
        var delta = (liveKb * (1.0 / targetUtilization - 1.0)).toLong()
        delta = min(delta, maxFreeKb)
        delta = max(delta, minFreeKb)
        targetFootprintKb = min(liveKb + delta, growthLimitKb) // background app: no multiplier
    }

    fun shouldGc(heapKb: Long) = heapKb >= targetFootprintKb
}

// ---- Time-based policy (port of the core of TimeBasedGcTrigger) ----
class TimeBasedTrigger(totalMemoryKb: Double, memoryGcCostFactor: Double = 1.0) {
    // ComputeTimeBasedGcThresholdFactor(): the integral variant doubles the cost factor.
    private val thresholdFactor = (totalMemoryKb / (memoryGcCostFactor * 2.0)).toLong()
    private var threshold = 0L        // ms * KB
    private var liveAfterGcKb = 0L
    private var integral = 0L         // area under "KB allocated since GC", in ms * KB
    private var lastSampleMs = 0L

    fun gcCompleted(nowMs: Long, liveKb: Long, gcCostMs: Long) {
        threshold = thresholdFactor * gcCostMs
        liveAfterGcKb = liveKb
        integral = 0
        lastSampleMs = nowMs
    }

    // TimeIntegral.AddSample(): area += elapsed ms * current value.
    fun shouldGc(nowMs: Long, heapKb: Long): Boolean {
        integral += (nowMs - lastSampleMs) * (heapKb - liveAfterGcKb)
        lastSampleMs = nowMs
        return integral >= threshold
    }

    fun thresholdMsKb() = threshold
}

data class Stats(val gcs: Int, val avgPeakGarbageMb: Double, val firstGcMs: Long?, val lastGcMs: Long?)

// Simulate `seconds` of app time in 1 ms steps. The app has a fixed live heap and
// allocates garbage at allocKbPerMs while `allocating(nowMs)` is true.
fun simulate(
    policy: String,
    seconds: Int,
    liveKb: Long,
    gcCostMs: Long,
    totalMemoryKb: Double,
    allocKbPerMs: Double,
    allocating: (Long) -> Boolean = { true },
): Stats {
    val util = UtilizationTrigger()
    val time = TimeBasedTrigger(totalMemoryKb)
    // Start right after a GC so both policies begin from the same state.
    util.gcCompleted(liveKb)
    time.gcCompleted(0, liveKb, gcCostMs)

    var garbage = 0.0
    var gcs = 0
    var peakSum = 0.0
    var firstGc: Long? = null
    var lastGc: Long? = null
    for (now in 1L..seconds * 1000L) {
        if (allocating(now)) garbage += allocKbPerMs
        val heapKb = liveKb + garbage.toLong()
        val trigger = if (policy == "util") util.shouldGc(heapKb) else time.shouldGc(now, heapKb)
        if (trigger) {
            gcs++
            peakSum += garbage
            if (firstGc == null) firstGc = now
            lastGc = now
            garbage = 0.0 // the model's GC frees all garbage instantly
            util.gcCompleted(liveKb)
            time.gcCompleted(now, liveKb, gcCostMs)
        }
    }
    val avgPeak = if (gcs == 0) 0.0 else peakSum / gcs / MB
    return Stats(gcs, avgPeak, firstGc, lastGc)
}

fun pct(x: Double) = "%.2f%%".format(x * 100)

fun main() {
    val deviceKb = 8.0 * 1024 * MB // 8 GiB device
    val liveKb = 100 * MB          // 100 MiB live heap
    val gcCostMs = 50L             // assumed CPU cost of one GC
    val seconds = 120

    val t = TimeBasedTrigger(deviceKb).apply { gcCompleted(0, liveKb, gcCostMs) }
    println("threshold = ${t.thresholdMsKb()} ms*KB (0.5 * $gcCostMs ms * 8 GiB)")
    println()
    println("Steady allocation, $seconds s, live heap 100 MiB, GC cost $gcCostMs ms")
    println("rate MiB/s | policy | GCs | GC every | GC CPU | peak garbage | garbage/device")
    for (rateMbPerS in listOf(1, 4, 16, 32)) {
        val kbPerMs = rateMbPerS * MB / 1000.0
        for (policy in listOf("util", "time")) {
            val s = simulate(policy, seconds, liveKb, gcCostMs, deviceKb, kbPerMs)
            val intervalMs = s.lastGcMs!! / s.gcs.toDouble()
            val cpu = gcCostMs / intervalMs
            val memFrac = s.avgPeakGarbageMb * MB / deviceKb
            println(
                "%10d | %-6s | %3d | %6.2f s | %6s | %8.1f MiB | %s".format(
                    rateMbPerS, policy, s.gcs, intervalMs / 1000, pct(cpu), s.avgPeakGarbageMb, pct(memFrac),
                ),
            )
        }
    }

    println()
    println("Burst then idle: 20 MiB/s for 1 s, then no allocation for 119 s")
    for (policy in listOf("util", "time")) {
        val s = simulate(policy, seconds, liveKb, gcCostMs, deviceKb, 20 * MB / 1000.0) { it <= 1000 }
        val first = s.firstGcMs?.let { "first GC at %.1f s".format(it / 1000.0) } ?: "no GC"
        println("%-4s: %d GC(s), %s".format(policy, s.gcs, first))
    }
}
```

I compiled it with `kotlinc GcModel.kt -Werror -include-runtime -d gcmodel.jar` and ran `java -jar gcmodel.jar`. This is the actual output:

```text
threshold = 209715200 ms*KB (0.5 * 50 ms * 8 GiB)

Steady allocation, 120 s, live heap 100 MiB, GC cost 50 ms
rate MiB/s | policy | GCs | GC every | GC CPU | peak garbage | garbage/device
         1 | util   |   3 |  32.00 s |  0.16% |     32.0 MiB | 0.39%
         1 | time   |   5 |  20.24 s |  0.25% |     20.2 MiB | 0.25%
         4 | util   |  15 |   8.00 s |  0.63% |     32.0 MiB | 0.39%
         4 | time   |  11 |  10.12 s |  0.49% |     40.5 MiB | 0.49%
        16 | util   |  59 |   2.00 s |  2.50% |     32.0 MiB | 0.39%
        16 | time   |  23 |   5.06 s |  0.99% |     81.0 MiB | 0.99%
        32 | util   | 120 |   1.00 s |  5.00% |     32.0 MiB | 0.39%
        32 | time   |  33 |   3.58 s |  1.40% |    114.5 MiB | 1.40%

Burst then idle: 20 MiB/s for 1 s, then no allocation for 119 s
util: 0 GC(s), no GC
time: 1 GC(s), first GC at 10.7 s
```

How to read it:

- **Utilization** always allows 32 MiB of garbage, because a 100 MiB live heap puts this background app at the `heapmaxfree` cap. Its GC CPU therefore grows linearly with the rate, from 0.16% to 5%.
- **Time-based** keeps the "GC CPU" and "garbage/device" columns equal on every row. That is the balance condition. When the rate goes up 4×, the interval shrinks only 2× and garbage doubles. That is the square root at work. The numbers match the closed form: at 16 MiB/s, `sqrt(C · M / r)` gives 5.06 s.
- **Slow allocators get collected more often.** At 1 MiB/s the time-based rule actually does *more* work than the old rule (0.25% vs. 0.16%), because 32 MiB of idle garbage costs more memory than it is worth. This is the rebalancing the blog describes, with effort moving to where it buys the most memory.
- **Burst then idle.** The old rule never collects, because the heap sits below the target footprint. The time-based rule collects at 10.7 s, which is when 20 MiB × elapsed time fills up the threshold.

The absolute numbers depend on my assumed 50 ms GC cost and on what I left out; only the shapes carry over to real devices.

## Trade-offs and limits

- **Heap size looks worse during allocation bursts.** This is by design. A busy app keeps more garbage so that it collects less often. Dashboards that alert on Dalvik "Heap Size" or on `totalMemory()` will show regressions on Android 18 that aren't real. Use `totalMemory() - freeMemory()` (shown as "Heap Alloc" in `dumpsys meminfo`) or the memory metrics in the official memory overview.
- **Your allocation churn now costs RAM as well as CPU.** Under the old rule, reducing churn gave you fewer GCs. Under the new rule it also gives you a smaller heap. Perfetto's ART allocation profiling is the tool the blog recommends for finding churn.
- **`System.gc()` makes things worse.** It forces a full, compacting collection and goes around the device-wide balance.
- **Native memory is counted, but only on notifications.** Native progress only counts when ART is told about native allocations (for example through `NativeAllocationRegistry`), and it can now pick a young GC instead of always a full one.
- **What I couldn't verify.** I don't know the flag states on shipping Pixel builds or on Android 18 Beta. I didn't check the effect on real apps. The blog's Pixel results are Google's own and are cited as such.

## Takeaways

1. ART's new trigger collects when **GC CPU fraction = garbage fraction of device RAM**. In the source this is a threshold on the area under the heap-growth curve: `0.5 × measured GC CPU ms × device RAM`.
2. The result is a **square-root rule**: garbage per cycle grows with √(allocation rate), so fast allocators get headroom and slow or idle ones get collected.
3. The only tuning left is `heapsize`, `heapgrowthlimit` and a single cost factor (default `1.0`). Everything else adapts to measured GC cost and total RAM.
4. On Android 18 it is planned to be on for every app. Reduce churn, delete `System.gc()` calls, and don't use `totalMemory()` or `freeMemory()` to predict GC.

## References

- Android Developers Blog, "How it works: time-based garbage collection triggering" (December 17, 2026): https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
- AOSP ART, `time_based_gc_trigger.cc` (android17-qpr2-release, commit 17abc0e): https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/time_based_gc_trigger.cc
- AOSP ART, `time_based_gc_trigger.h`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/time_based_gc_trigger.h
- AOSP ART, `heap.cc`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/heap.cc
- AOSP ART, `runtime.cc`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/runtime.cc
- AOSP ART, `art-rw-flags.aconfig`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/build/flags/art-rw-flags.aconfig
- AOSP frameworks/base, `AndroidRuntime.cpp` (android17-qpr2-release): https://android.googlesource.com/platform/frameworks/base/+/008444ab4b0b846a884dcbe6de97d8d5cd4e7451/core/jni/AndroidRuntime.cpp
- AOSP ART, `gc_configuration.md` (android-17.0.0_r1): https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/gc_configuration.md
- AOSP ART, `native_gc_triggering.md` (android-17.0.0_r1): https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/native_gc_triggering.md
- Kirisame, Shenoy, Panchekha, "Optimal Heap Limits for Reducing Browser Memory Use", OOPSLA 2022: https://arxiv.org/abs/2204.10455 (DOI https://doi.org/10.1145/3563323)
- Perfetto, ART allocation profiling: https://perfetto.dev/docs/data-sources/native-heap-profiler#art-allocation-profiling
