---
title: "androidx.core 1.20 MemorySnapshot: cheap process memory numbers for in-app telemetry"
tags: [android, androidx-core, memory, performance]
---

Most Android apps track crashes and frame times in production, but few track memory, because the platform APIs for it are either expensive, rate-limited, or too coarse. `androidx.core` 1.20.0, released as stable on December 16, 2026, adds a small class aimed at exactly this gap: `androidx.core.os.MemorySnapshot`. It reads the kernel's own counters for your process and returns them as plain `Long` values, in bytes.

This post covers what the class reports, how it works inside (I read the 1.20.0 sources jar), how to use it to measure the memory cost of an operation, and one behavior of the 1.20.0 build you should know about before you call it in a tight loop. The code was built with AGP 9.5.3 and run under Robolectric on API 24 and API 37.

## Background: the existing options

Android already has several ways to ask "how much memory am I using?", and each has a catch.

- `Debug.getMemoryInfo(Debug.MemoryInfo)` breaks usage down into Dalvik, native heap and "everything else". Its reference page notes it may not see some protected allocations such as graphics, and points you to `ActivityManager.getProcessMemoryInfo` instead.
- `ActivityManager.getProcessMemoryInfo(int[])` is documented as "only intended for debugging or building a user-facing process management UI". Since Android Q, regular apps only get data for processes running as their own UID, and "the sample rate allowed by this API is significantly limited": call it too often and you get the previous result again.
- `Debug.getPss()` reads PSS from smaps. `Debug.getRss()` reads RSS "as given by the status file", but it was only added in API level 35.

`MemorySnapshot` sits next to these. Its KDoc describes it as "a lightweight, point-in-time snapshot of memory metrics" for "routine telemetry, performance monitoring, and regression tracking", and contrasts it with `Debug.getMemoryInfo` and `getProcessMemoryInfo`, saying it avoids "expensive system traversals or platform rate-limiting". It works from `minSdk` 24, the minimum of `core` 1.20.0.

The class first appeared in 1.20.0-alpha01 (November 18, 2026), whose notes describe it as providing "low-overhead, point-in-time process and UID cgroup memory statistics for processes belonging to the calling application". The 1.20.0 stable notes don't repeat it in their "Important changes" list, but the class is public in the 1.20.0 AAR and its reference page says "Added in 1.20.0".

## The API

There are two factory functions on the companion object, both `@JvmStatic`:

- `MemorySnapshot.capture()`: the calling process. It is defined as `capture(0)`.
- `MemorySnapshot.capture(pid: Int)`: another process, which "must belong to the calling application", for example a `:remote` service process.

Both return `MemorySnapshot?`. Every property is a `Long` in bytes, and an individual value is `-1L` when the device can't provide it.

| Property | Source on the device (per KDoc and code) |
|---|---|
| `rssBytes` | `VmRSS` in `/proc/<pid>/status` |
| `anonRssBytes` | `RssAnon`: Java heap, native heap, thread stacks |
| `fileRssBytes` | `RssFile`: DEX, `.so` files, assets |
| `shmemRssBytes` | `RssShmem`: memfd/ashmem |
| `swapBytes` | `VmSwap`: anonymous memory in swap or zRAM |
| `vssBytes` | `VmSize`: virtual address space |
| `rssHwmBytes` | `VmHWM`: peak RSS over the process lifetime |
| `processMemoryUsageBytes` | `memory.current` in the process cgroup |
| `packageMemoryUsageBytes` | `memory.current` in the UID cgroup (all processes of the app) |

The KDoc is unusually direct about interpretation. `vssBytes` "does NOT reflect the physical memory consumed, and is NOT indicative of memory leaks or OOM risks". `rssHwmBytes` "does NOT reset between snapshots". And because anonymous pages can be moved to zRAM under pressure, the KDoc for `anonRssBytes` recommends combining it with `swapBytes` to get the full anonymous footprint. The two cgroup values, per the KDoc, require Android 17 or higher and are `-1L` otherwise.

## How it works

The implementation is one Kotlin file, `androidx/core/os/MemorySnapshot.kt`, about 500 lines. Here is what `capture(pid)` does in 1.20.0:

1. **Validate the pid.** A negative pid throws `IllegalArgumentException`. For a pid other than 0 or `Process.myPid()`, the library calls `Os.kill(pid, 0)`, which sends no signal and only checks permission. `EPERM` becomes `IllegalArgumentException("Process $pid does not belong to the calling application")`. Any other error, such as a process that no longer exists, makes `capture` return `null`.
2. **Read `/proc/self/status`** (or `/proc/<pid>/status`) with a 1 KB `BufferedReader`, and stop after the seven lines it needs. Numbers are parsed in place by a small hand-written parser that allocates nothing and returns `-1` on malformed input or overflow, instead of throwing.
3. **Find the UID cgroup.** The library lists `/proc/self/fd` and calls `Os.readlink` on each entry, looking for a descriptor that points into `/sys/fs/cgroup/apps/uid_…`, `/sys/fs/cgroup/system/uid_…` or `/sys/fs/cgroup/uid_…`. If it finds one, it reads `memory.current` through that descriptor for both the process (`pid_<pid>/memory.current`) and the whole UID.
4. **Fallback for secondary processes.** If `/proc/<pid>/status` of another process can't be read but the cgroup is available, the library takes `anon`, `file` and `shmem` from the cgroup's `memory.stat`, subtracts `shmem` from `file` (in cgroup v2, `file` includes shmem pages), and estimates RSS and peak from `memory.current` and `memory.peak`.
5. **Return `null`** if `rssBytes` is missing, or, for the calling process, if `vssBytes` is missing.

A small documentation detail: the 1.20.0 KDoc of `capture()` says it returns `null` if "both `VmRSS` and `VmSize` are unavailable", but the code returns `null` if either one is missing. The current `androidx-main` source has corrected the sentence to "either `VmRSS` or `VmSize`".

## Code: measuring an operation

Versions used: `androidx.core:core-ktx:1.20.0`, AGP 9.5.3 with its built-in Kotlin support (Kotlin Gradle plugin 2.2.10 in `buildEnvironment`), Gradle 9.9.4, compileSdk 37.2, Robolectric 4.18.1, OpenJDK 21. Repositories are `google()` and Maven Central. The module file:

```kotlin
plugins {
    id("com.android.application")
}

android {
    namespace = "dev.example.memsnap"
    compileSdk {
        version = release(37) { minorApiLevel = 2 }
    }
    defaultConfig {
        minSdk = 24
        targetSdk = 37
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.20.0")

    testImplementation("junit:junit:4.13.2")
    testImplementation("androidx.test.ext:junit:1.3.0")
    testImplementation("org.robolectric:robolectric:4.18.1")
}
```

The helper follows the "memory delta" sample that ships with the library: capture before and after, and compare anonymous RSS plus swap, so that pages pushed to zRAM during the operation are still counted.

```kotlin
package dev.example.memsnap

import androidx.core.os.MemorySnapshot

/** Anonymous memory including swap, or -1 if either value is unavailable. */
val MemorySnapshot.anonFootprintBytes: Long
    get() = if (anonRssBytes >= 0 && swapBytes >= 0) anonRssBytes + swapBytes else -1L

class MeasuredResult<T>(val value: T, val anonDeltaBytes: Long?, val peakRssBytes: Long?)

/**
 * Runs [block] between two snapshots. The delta is null when a snapshot or a value is missing.
 * Call it off the main thread: capture() does file I/O.
 */
inline fun <T> measureAnonMemory(block: () -> T): MeasuredResult<T> {
    val before = MemorySnapshot.capture()
    val value = block()
    val after = MemorySnapshot.capture()
    if (before == null || after == null) return MeasuredResult(value, null, null)
    val b = before.anonFootprintBytes
    val a = after.anonFootprintBytes
    val delta = if (a >= 0 && b >= 0) a - b else null
    val peak = after.rssHwmBytes.takeIf { it >= 0 }
    return MeasuredResult(value, delta, peak)
}
```

Why does this work under Robolectric? `MemorySnapshot` is plain file I/O plus `android.system.Os` calls, and these tests ran on a Linux host, so `capture()` reads the real `/proc/self/status` of the test JVM. That makes the numbers below the JVM's, not an Android app's, but the code paths are the library's own. The test:

```kotlin
package dev.example.memsnap

import android.os.Build
import android.os.Process
import androidx.core.os.MemorySnapshot
import androidx.test.ext.junit.runners.AndroidJUnit4
import java.io.File
import java.io.FileInputStream
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.annotation.Config

@RunWith(AndroidJUnit4::class)
@Config(sdk = [24, 37])
class MemorySnapshotTest {
    private fun mb(bytes: Long) = if (bytes < 0) "$bytes" else "${bytes / (1024 * 1024)} MB"

    @Test
    fun currentProcess() {
        println("SDK_INT=${Build.VERSION.SDK_INT}")
        val s = MemorySnapshot.capture() ?: error("capture() returned null")
        println("rss=${mb(s.rssBytes)} anon=${mb(s.anonRssBytes)} file=${mb(s.fileRssBytes)} shmem=${mb(s.shmemRssBytes)}")
        println("swap=${mb(s.swapBytes)} vss=${mb(s.vssBytes)} hwm=${mb(s.rssHwmBytes)}")
        println("anon+file+shmem == rss: ${s.anonRssBytes + s.fileRssBytes + s.shmemRssBytes == s.rssBytes}")
        println("processCgroup=${s.processMemoryUsageBytes} packageCgroup=${s.packageMemoryUsageBytes}")
    }

    @Test
    fun measureAllocation() {
        val result = measureAnonMemory {
            // 64 MiB, one write per 4 KiB page so the pages become resident.
            ByteArray(64 * 1024 * 1024).also { a -> for (i in a.indices step 4096) a[i] = 1 }
        }
        println("allocated=${mb(result.value.size.toLong())} anonDelta=${result.anonDeltaBytes?.let(::mb)} peak=${result.peakRssBytes?.let(::mb)}")
    }

    @Test
    fun otherProcesses() {
        val child = ProcessBuilder("sleep", "30").start()
        Thread.sleep(500) // give the child time to exec `sleep`
        val live = MemorySnapshot.capture(child.pid().toInt())
        println("child alive: rss=${live?.rssBytes?.div(1024)} KB vss=${live?.vssBytes?.div(1024)} KB")
        child.destroy()
        child.waitFor()
        println("child exited: ${MemorySnapshot.capture(child.pid().toInt())}")
        try {
            MemorySnapshot.capture(-1)
        } catch (e: IllegalArgumentException) {
            println("capture(-1): ${e.message}")
        }
    }

    @Test
    fun captureCostVersusOpenFds() {
        fun fdCount() = File("/proc/self/fd").list()!!.size
        fun avgMicros(op: () -> Unit): Long {
            repeat(200) { op() } // warm-up
            val n = 2000
            val start = System.nanoTime()
            repeat(n) { op() }
            return (System.nanoTime() - start) / n / 1000
        }
        val capture = { MemorySnapshot.capture(); Unit }
        val statusOnly = { File("/proc/self/status").readLines(); Unit }
        println("open fds=${fdCount()} capture=${avgMicros(capture)} us status read=${avgMicros(statusOnly)} us")
        val extra = List(2000) { FileInputStream("/dev/null") }
        println("open fds=${fdCount()} capture=${avgMicros(capture)} us status read=${avgMicros(statusOnly)} us")
        extra.forEach { it.close() }
        println("Process.myPid()=${Process.myPid()} host pid=${ProcessHandle.current().pid()}")
    }
}
```

Output of `gradle :app:testDebugUnitTest -i` for API 37. I added the `#` lines with test names. The API 24 run showed the same pattern with different absolute numbers, because each run is a JVM in a different state.

```text
# currentProcess
SDK_INT=37
rss=430 MB anon=397 MB file=33 MB shmem=0 MB
swap=0 MB vss=3107 MB hwm=430 MB
anon+file+shmem == rss: true
processCgroup=-1 packageCgroup=-1

# otherProcesses
child alive: rss=1788 KB vss=2752 KB
child exited: null
capture(-1): pid (-1) must be non-negative

# measureAllocation
allocated=64 MB anonDelta=64 MB peak=510 MB

# captureCostVersusOpenFds
open fds=175 capture=1651 us status read=13 us
open fds=2175 capture=20606 us status read=15 us
Process.myPid()=0 host pid=13028
```

What the output shows:

- **The RSS split adds up.** `anon + file + shmem` equals `rss` exactly, as the KDoc says. `vss` is about 3 GB for a JVM with about 430 MB resident, a good reminder of why the KDoc warns against using it.
- **The cgroup values are `-1`.** The Linux host has no descriptor pointing to an Android UID cgroup, which is what a pre-Android-17 device looks like to the library.
- **The delta tracks real allocations.** Allocating and touching 64 MiB raised `anon + swap` by 64 MB (65 MB in the API 24 run). The peak keeps growing across tests because `VmHWM` never resets.
- **Other processes and errors.** A child process was readable (the host doesn't hide `/proc/<pid>`, and the test runs as the same user). After it exited, `capture(pid)` returned `null`. A negative pid threw.
- **`Process.myPid()` returned 0 under Robolectric,** not the host pid, so in these tests the library treats only pid 0 as "self". `capture()` passes 0, so it is unaffected.

## The 1.20.0 caveat: the descriptor scan repeats

The last test is the reason for this section. With 175 open descriptors, `capture()` took about 1.7 ms on average. Reading `/proc/self/status` alone took 13 µs. With 2,000 extra descriptors open, `capture()` grew to about 20.6 ms while the status read stayed flat. So almost all of the time is the descriptor scan, and the scan runs again on every call.

The source explains why. This is an excerpt from `CgroupFdHolder` in the 1.20.0 sources jar:

```kotlin
@Volatile private var cachedFd: Int = INVALID_C_GROUP_FD

val FD: Int
    get() =
        if (cachedFd == INVALID_C_GROUP_FD) {
            findCgroupFd(File("/proc/self/fd")).also { cachedFd = it }
        } else {
            cachedFd
        }
```

`INVALID_C_GROUP_FD` is `-1`. It is used both as "not looked up yet" and as "looked up, not found". When no cgroup descriptor exists, the cache stores `-1`, and the next call scans again. I checked the compiled `classes.jar` in the 1.20.0 AAR with `javap`: the getter compares against `-1` (`iconst_m1`), so the published binary matches the source.

The current `androidx-main` source (read on December 24, 2026) has a separate `CGROUP_FD_UNINITIALIZED = -2` sentinel, wraps the lookup in `synchronized`, and only accepts a link target that equals the app's own `uid_<uid>` directory and is a directory. No release with that change was published as of today. The latest `androidx.core` on Google Maven is 1.20.0.

My reasoning, not a measured device result: according to the KDoc, the cgroup values need Android 17, so on older devices the scan will probably find nothing and repeat on every `capture()`. Its cost on a phone depends on the number of open descriptors and on `readlink` speed, and I did not measure it. The Robolectric timings above come from a Linux host and are not device numbers. They only show that the cost grows with the descriptor count. For periodic sampling every few seconds this probably doesn't matter. For a per-frame or per-item loop it might.

## Trade-offs and when to use it

- **Use it for trends, not attribution.** It tells you that anonymous memory grew by 64 MB, not which objects. For that you still need heap dumps or the profiler.
- **Prefer `anonRssBytes + swapBytes` for deltas,** as the library's sample does. Expect negative deltas when a GC runs during the measured block. The sample's comments say so too.
- **Handle `null` and `-1` everywhere.** `capture()` can return `null`, and each property can be `-1L`. The KDoc says a `null` from `capture()` "indicates a persistent error", so stop sampling instead of retrying.
- **Keep it off the main thread.** This is my recommendation, not a rule from the docs: `capture()` opens and reads files, and in 1.20.0 it may also list `/proc/self/fd`.
- **Secondary processes:** `capture(pid)` is for your own app's processes. A pid outside your UID throws, and an exited one returns `null`. `vssBytes` may be `-1L` for other processes.
- **The upgrade cost:** `core` 1.20.0 requires compileSdk 37 and AGP 9.1.0 or newer (AAR metadata), and `minSdk` 24.
- **What I could not verify:** I ran no device or emulator, so the Android 17 cgroup path, `memory.stat` fallback and on-device timings are described from the source only.

## Takeaways

- `androidx.core` 1.20.0 adds `MemorySnapshot.capture()` and `capture(pid)`: RSS split into anon/file/shmem, swap, peak, VSS and, on Android 17+, process and UID cgroup usage, all in bytes.
- It reads `/proc/<pid>/status` and cgroup files directly, with no Binder call and no rate limit, which makes it suitable for periodic in-app telemetry.
- Measure operations with `anonRssBytes + swapBytes`. Ignore `vssBytes` for leak hunting.
- In 1.20.0, a failed cgroup lookup is not cached, so each `capture()` scans `/proc/self/fd`. Sample at a modest rate until a release with the `androidx-main` fix ships.

## References

- androidx.core release notes (1.20.0 on December 16, 2026; 1.20.0-alpha01 on November 18, 2026): https://developer.android.com/jetpack/androidx/releases/core
- `MemorySnapshot` reference (Kotlin): https://developer.android.com/reference/kotlin/androidx/core/os/MemorySnapshot
- Google Maven, `androidx.core:core:1.20.0` (sources jar; the AAR and POM are in the same directory): https://dl.google.com/android/maven2/androidx/core/core/1.20.0/core-1.20.0-sources.jar
- `MemorySnapshot.kt` on androidx-main: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/core/core/src/main/java/androidx/core/os/MemorySnapshot.kt
- `MemorySnapshotSamples.kt` on androidx-main: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/core/core/samples/src/main/java/androidx/core/os/MemorySnapshotSamples.kt
- `ActivityManager.getProcessMemoryInfo` reference: https://developer.android.com/reference/android/app/ActivityManager#getProcessMemoryInfo(int[])
- `Debug` reference (`getMemoryInfo`, `getPss`, `getRss`): https://developer.android.com/reference/android/os/Debug
