---
title: "Catching memory leaks in production with ProfilingManager heap dumps"
tags: [android, performance, memory, kotlin]
---

Most memory leaks are easy to fix and hard to find. On your test phone the app looks fine; in the field, after a six-hour session on a 3 GB device, it dies with an `OutOfMemoryError`. The crash report shows only the allocation that happened to fail, not the objects that had been filling the heap for hours. LeakCanary helps in debug builds, but it can't see your users' devices, and `Debug.dumpHprofData` in a release build freezes the app and writes raw memory, user data included, to disk.

Android's `ProfilingManager` closes that gap. It lets a release build ask the system for a **Java heap dump** (and system traces, heap profiles and stack samples) from real users' devices, with rate limiting and privacy redaction handled by the platform. On December 7, 2026 the Android Developers Blog published a case study in which Porter, an Indian logistics company, used it to find leaks that had taken weeks to chase by hand. Porter reports a 35.5% lower P99 memory footprint, 56% fewer user-perceived ANRs and 71.5% fewer fatal OOM crashes per week (their own Android vitals numbers; the post notes that results vary).

This post focuses on the memory side: the two ways to collect a heap dump in the field, how to receive and upload the files, what the rate limiter does, and how to open the result in Perfetto.

## Background: what ProfilingManager is

`android.os.ProfilingManager` is a system service that arrived in **Android 15 (API level 35)**. It is delivered through the Profiling mainline module (`com.google.android.profiling`), so it gets fixes through module updates, not only through OS releases. It supports four profile types:

| Type | Platform constant | AndroidX builder | File extension |
|---|---|---|---|
| System trace | `PROFILING_TYPE_SYSTEM_TRACE` (4) | `SystemTraceRequestBuilder` | `.perfetto-trace` |
| Java heap dump | `PROFILING_TYPE_JAVA_HEAP_DUMP` (1) | `JavaHeapDumpRequestBuilder` | `.perfetto-java-heap-dump` |
| Heap profile | `PROFILING_TYPE_HEAP_PROFILE` (2) | `HeapProfileRequestBuilder` | `.perfetto-heap-profile` |
| Stack sampling | `PROFILING_TYPE_STACK_SAMPLING` (3) | `StackSamplingRequestBuilder` | `.perfetto-stack-sample` |

There are two ways to start a capture:

- **App-driven profiling (Android 15+).** Your code calls `requestProfiling` when it decides something is worth capturing.
- **Trigger-based profiling (Android 16+).** You register interest in system events with `addProfilingTriggers`, and the system captures a profile when the event happens. For memory, the important one is **`TRIGGER_TYPE_OOM`**, added in **Android 17 (API level 37)**, which captures a Java heap dump when your app throws an uncaught `OutOfMemoryError`.

## How a ProfilingManager heap dump differs from HPROF

Two design choices make this safe to run on users' devices:

- **It doesn't freeze the app.** The system forks a copy-on-write clone of your process and dumps the heap from the clone.
- **It records the graph, not the contents.** The `.perfetto-java-heap-dump` file contains classes, instance sizes, references (with field names) and GC roots. It omits primitive field values, string contents and the payloads of primitive arrays such as `byte[]`. You can see that a `byte[]` of 30 MiB is retained by an `Activity`, but not what is inside it. This protects privacy and keeps the files small.

One requirement: capturing a Java heap dump from a release build needs the app to be **profileable** by the system. That is the default unless your manifest sets `<profileable android:enabled="false" />`.

## Path 1: an app-driven heap dump when the heap stays high

Porter's most useful signal wasn't a system trigger. They polled `Runtime.totalMemory()`, `freeMemory()` and `maxMemory()` every 10–15 seconds and requested a heap dump when Java heap usage *stayed* above a configurable threshold. That catches a leak while it is growing, before it becomes an OOM, and it works on Android 15 and 16, where `TRIGGER_TYPE_OOM` doesn't exist.

The AndroidX Core helpers (`androidx.core:core` 1.15.0 or higher; 1.19.1 is the current stable) make the request short:

```kotlin
// build.gradle.kts: compileSdk = 37
// implementation("androidx.core:core:1.19.1")
// implementation("androidx.work:work-runtime:2.12.0")

import android.content.Context
import android.os.Build
import android.os.ProfilingResult
import android.util.Log
import androidx.annotation.RequiresApi
import androidx.core.os.JavaHeapDumpRequestBuilder
import androidx.core.os.requestProfiling
import java.util.concurrent.Executors
import java.util.function.Consumer
import kotlinx.coroutines.*

@RequiresApi(Build.VERSION_CODES.VANILLA_ICE_CREAM) // API 35
class HeapWatchdog(
    private val appContext: Context,
    private val scope: CoroutineScope,
    private val thresholdRatio: Double = 0.85,  // illustrative values:
    private val samplesRequired: Int = 3,       // tune them from your
    private val intervalMs: Long = 15_000,      // own vitals data
) {
    private val callbackExecutor = Executors.newSingleThreadExecutor()

    fun start(): Job = scope.launch(Dispatchers.Default) {
        var samplesOver = 0
        while (isActive) {
            val rt = Runtime.getRuntime()
            val used = rt.totalMemory() - rt.freeMemory()
            val ratio = used.toDouble() / rt.maxMemory()

            samplesOver = if (ratio >= thresholdRatio) samplesOver + 1 else 0
            if (samplesOver >= samplesRequired) {
                requestHeapDump(ratio)
                return@launch // at most one request per process
            }
            delay(intervalMs)
        }
    }

    private fun requestHeapDump(ratio: Double) {
        val request = JavaHeapDumpRequestBuilder()
            .setTag("heap-high") // returned by ProfilingResult.getTag()
            .build()

        // The upload is handled by the global listener (see below), which
        // also receives this result. Here we only log failures.
        requestProfiling(appContext, request, callbackExecutor, Consumer { result ->
            if (result.errorCode != ProfilingResult.ERROR_NONE) {
                Log.w("HeapWatchdog", "heap dump at ${"%.2f".format(ratio)} failed: " +
                    "${result.errorCode} ${result.errorMessage}")
            }
        })
    }
}
```

A few notes on this sketch:

- The threshold and sample count are examples, not recommendations. Porter made theirs server-configurable.
- `maxMemory()` is the managed Java heap limit. This watchdog doesn't see native memory. Porter found that fixing Java-side leaks still freed a lot of native memory, because leaked `Activity`, `MapView` and `WebView` objects were keeping large native allocations alive.
- The `return@launch` keeps the app from asking again in the same process. The system rate-limits anyway, but there is no reason to spend quota on repeats.

## Path 2: `TRIGGER_TYPE_OOM` on Android 17+

On API 37 and higher, you can let the system do the work. Register the trigger once, and when an uncaught `OutOfMemoryError` occurs, the system starts a new Java heap dump of the crashing process. The app is dying at that moment, so the system finishes the capture in the background and **queues the result**. It is delivered the next time your app runs and registers a global listener.

```kotlin
import android.os.ProfilingManager
import android.os.ProfilingTrigger

@RequiresApi(Build.VERSION_CODES.CINNAMON_BUN) // API 37
fun enableOomTrigger(context: Context) {
    val pm = context.getSystemService(ProfilingManager::class.java) ?: return
    val oom = ProfilingTrigger.Builder(ProfilingTrigger.TRIGGER_TYPE_OOM)
        .setRateLimitingPeriodHours(24) // per-trigger cooldown; default is 12 h
        .build()
    pm.addProfilingTriggers(listOf(oom))
}

@RequiresApi(Build.VERSION_CODES.CINNAMON_BUN)
fun disableOomTrigger(context: Context) {
    context.getSystemService(ProfilingManager::class.java)
        ?.removeProfilingTriggersByType(intArrayOf(ProfilingTrigger.TRIGGER_TYPE_OOM))
}
```

Things that are easy to get wrong:

- **Triggers persist.** They survive app restarts and reboots until you remove them or the app is uninstalled. If a device leaves your sampled cohort or you turn a flag off, call `removeProfilingTriggersByType` or `clearProfilingTriggers`. Not calling `addProfilingTriggers` again doesn't stop them.
- **Your crash handler must delegate.** `TRIGGER_TYPE_OOM` relies on the default uncaught exception handler to tell the system about the crash and wait for the capture. If you install a custom `Thread.UncaughtExceptionHandler`, it has to call through to the default handler instead of killing the process itself. Otherwise no heap dump is captured.
- **Per-trigger cooldown.** `setRateLimitingPeriodHours` sets a minimum gap between results for that trigger, on top of the system limits. If you don't set one, the default is 12 hours. `0` turns off the app-side cooldown.

## Receiving results: one global listener, registered every launch

Trigger-based results are delivered **only** to a listener registered with `registerForAllProfilingResults`. That listener also receives app-driven results, and it is how queued results from a previous, crashed process reach you. Triggers persist, but the listener doesn't, so register it on every app start. The docs recommend doing this on a background executor after startup so it doesn't slow cold start.

```kotlin
import android.app.Application
import androidx.work.*

class MyApp : Application() {
    private val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)

    override fun onCreate() {
        super.onCreate()
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.VANILLA_ICE_CREAM) return

        appScope.launch {
            val pm = getSystemService(ProfilingManager::class.java) ?: return@launch
            pm.registerForAllProfilingResults(Executors.newSingleThreadExecutor()) { result ->
                if (result.errorCode == ProfilingResult.ERROR_NONE) {
                    enqueueProfileUpload(result.resultFilePath!!, result.triggerType, result.tag)
                }
            }

            val inCohort = isInMemoryProfilingCohort() // your remote config
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.CINNAMON_BUN) {
                if (inCohort) enableOomTrigger(this@MyApp) else disableOomTrigger(this@MyApp)
            }
            if (inCohort) HeapWatchdog(this@MyApp, appScope).start()
        }
    }

    private fun enqueueProfileUpload(path: String, triggerType: Int, tag: String?) {
        val request = OneTimeWorkRequestBuilder<ProfileUploadWorker>()
            .setConstraints(
                Constraints.Builder()
                    .setRequiredNetworkType(NetworkType.UNMETERED)
                    .setRequiresCharging(true)
                    .build()
            )
            .setInputData(workDataOf("path" to path, "trigger" to triggerType, "tag" to tag))
            .build()
        // Unique by path so a result delivered twice is uploaded once.
        WorkManager.getInstance(this)
            .enqueueUniqueWork("profile-$path", ExistingWorkPolicy.KEEP, request)
    }
}
```

The official upload guide also adds `setRequiresDeviceIdle(true)`. Porter made charging and idle optional. The worker compresses the file, uploads it and deletes it:

```kotlin
import java.io.File
import java.util.zip.GZIPOutputStream

class ProfileUploadWorker(ctx: Context, params: WorkerParameters) :
    CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val file = File(inputData.getString("path") ?: return@withContext Result.failure())
        if (!file.exists()) return@withContext Result.success() // already cleaned up

        val gz = File(applicationContext.cacheDir, file.name + ".gz")
        file.inputStream().use { input ->
            GZIPOutputStream(gz.outputStream()).use { input.copyTo(it) }
        }
        val ok = uploadToBackend( // your HTTP client / cloud SDK
            gz,
            inputData.getInt("trigger", 0),
            inputData.getString("tag"),
        )
        gz.delete()
        if (ok) { file.delete(); Result.success() } else Result.retry()
    }
}
```

`isInMemoryProfilingCohort()` and `uploadToBackend()` are placeholders for your own code. `CoroutineWorker` and the `OneTimeWorkRequestBuilder`/`workDataOf` helpers have been in the main `work-runtime` artifact since WorkManager moved them out of `work-runtime-ktx`.

Two rules from the docs are worth repeating:

- **Don't parse filenames.** Use `getResultFilePath()`, `getTriggerType()` and `getTag()`. The naming scheme already changed once (the August 2026 module release added milliseconds, a `_uid-<uid>` suffix and trigger-type markers). Files land in `/data/user/0/<package>/files/profiling/`.
- **Delete after upload.** Recent module versions remove delivered files older than 5 days, but that cleanup runs only when new results are delivered. Undelivered queued results are kept for up to 7 days and then discarded.

## Rate limits: plan for "no"

Captures are expensive, so `ProfilingManager` keeps quotas over rolling time windows at two levels:

- **Process:** your app's own quota, the same for every app. Exceeding it gives `ERROR_FAILED_RATE_LIMIT_PROCESS`.
- **System:** a device-wide quota shared by all apps. A request can fail with `ERROR_FAILED_RATE_LIMIT_SYSTEM` even if your app hasn't used its own.

App-driven requests always get a `ProfilingResult` with an error code. Triggers are different: if a trigger is throttled, the system drops it silently and your listener is never called. The docs advise against trying to predict quotas in your app. Instead, control volume from the server: enable profiling for a small random share of sessions, target the cohort you are investigating (for example, low-RAM devices with high OOM rates), and give different triggers to different user groups so a frequent one doesn't use up the quota a rare one needs.

## Testing locally

On a test device you can switch the throttling off and fire captures from adb:

```shell
# Let app-driven requestProfiling calls through (testing only)
adb shell device_config put profiling_testing rate_limiter.disabled true

# Android 16+ with a recent Profiling module: on-demand heap dump (type 1)
adb shell cmd profiling_service request-profiling 1 com.example.myapp

# Register and simulate the OOM trigger (trigger type 7)
adb shell cmd profiling_service add-trigger 7 com.example.myapp
adb shell cmd profiling_service trigger 7 com.example.myapp

# Inspect throttles, registered triggers and queued results
adb shell dumpsys profiling_service

# Clean up afterwards
adb shell device_config delete profiling_testing rate_limiter.disabled
```

Results from `request-profiling` go only to global listeners, which is one more reason to register one.

## Analyzing the dump

Release heap dumps contain R8-obfuscated names. Bundle each dump with the `mapping.txt` of that exact build using Perfetto's `trace_processor`:

```shell
trace_processor bundle \
  --proguard-map /path/to/mapping.txt \
  profile_trigger-type-7_<datetime>_uid-<uid>.perfetto-java-heap-dump \
  deobfuscated_oom.tar
```

Open the `.tar` in the [Perfetto UI](https://ui.perfetto.dev/), choose **Heapdump Explorer**, and look at the flame graph with the measure set to object size. The official OOM case study shows the typical pattern: a singleton `StatsReporter` holds a listener list that keeps eight destroyed copies of an `Activity` alive, each with a 30 MiB buffer. The count of live instances of a class that should exist once is usually the clue. The fix is the familiar one: unregister in `onDestroy`.

Porter's leaks were less obvious. One was a location request wrapped in `suspendCancellableCoroutine` that used a `CancellationToken` that never cancelled, so the pending GMS `Task` kept 25 `MainActivity` instances alive. Another was a third-party SDK that re-enqueued a WorkManager worker in a tight loop, until two workers' objects took nearly 65% of the Java heap. Neither would have shown up in an OOM stack trace. At scale, Porter ran a daily job that deobfuscated the previous day's dumps and posted the top retained classes and retention chains to Slack.

## Trade-offs and limitations

- **API levels.** App-driven heap dumps need Android 15. `TRIGGER_TYPE_OOM` needs Android 17. On older devices you get nothing, so keep your existing crash reporting.
- **No guarantee.** Rate limits, and for some triggers the background-trace schedule, mean you get a sample of events, not every one. Treat dumps as evidence for a hypothesis you already formed from vitals and crash clusters, as Porter recommends.
- **Java heap only.** A heap dump shows managed objects (plus native memory registered through `NativeAllocationRegistry`). For native allocations, use a heap profile (`PROFILING_TYPE_HEAP_PROFILE`).
- **One process.** A heap dump covers a single process, not your whole package. For `TRIGGER_TYPE_OOM` it is the crashing process. For app requests in a multi-process app, the API reference says the calling process is targeted.
- **You own the pipeline.** Upload, storage, deobfuscation and retention are up to you. If you don't want to build that, the Porter post lists Datadog, Firebase Crashlytics, Measure.sh and Sentry as SDKs that support ProfilingManager.

## Takeaways

- `ProfilingManager` gives release builds privacy-redacted Java heap dumps from real devices without freezing the app.
- On Android 15+, request a dump yourself when the heap stays high. On Android 17+, add `TRIGGER_TYPE_OOM` to capture the heap at the moment of an OOM crash.
- Register `registerForAllProfilingResults` on every launch: it is the only way trigger results, and results queued from a crashed process, reach you.
- Triggers persist across restarts. Remove them when a device leaves the cohort, and make sure a custom crash handler delegates to the default one.
- Expect throttling, control volume from the server, upload on unmetered networks, and delete files after upload.
- Deobfuscate with `trace_processor bundle --proguard-map` and read the retention chain in Perfetto's Heapdump Explorer.

*Note: the code follows the official ProfilingManager guides and API reference (compileSdk 37, androidx.core 1.19.1, WorkManager 2.12.0). It was not compiled for this post. `HeapWatchdog`, its thresholds, `isInMemoryProfilingCohort()` and `uploadToBackend()` are the author's illustrations, not official APIs.*

## References

- How Porter cut user-perceived ANRs by 56% and memory use by 35% with ProfilingManager (Dec 7, 2026): https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager
- ProfilingManager overview: https://developer.android.com/topic/performance/tracing/profiling-manager/overview
- App-driven profiling (incl. Java heap dumps): https://developer.android.com/topic/performance/tracing/profiling-manager/how-to-capture
- Trigger-based profiling: https://developer.android.com/topic/performance/tracing/profiling-manager/trigger-based-capture
- Rate limiting and collection behavior: https://developer.android.com/topic/performance/tracing/profiling-manager/will-my-profile-always-be-collected
- Retrieve and upload profiles: https://developer.android.com/topic/performance/tracing/profiling-manager/upload-worker
- Retrieve and analyze profiles (heap dump vs HPROF): https://developer.android.com/topic/performance/tracing/profiling-manager/retrieve-and-analyze
- Case study: Debug an OOM crash: https://developer.android.com/topic/performance/tracing/profiling-manager/debugging-oom-example
- Debug commands for local profiling: https://developer.android.com/topic/performance/tracing/profiling-manager/debug-mode
- Profiling module release notes: https://developer.android.com/topic/performance/tracing/profiling-manager/release-notes
- `ProfilingManager` reference: https://developer.android.com/reference/android/os/ProfilingManager
- `ProfilingResult` reference: https://developer.android.com/reference/android/os/ProfilingResult
- `ProfilingTrigger` and `ProfilingTrigger.Builder` reference: https://developer.android.com/reference/android/os/ProfilingTrigger
- `JavaHeapDumpRequestBuilder` (androidx.core): https://developer.android.com/reference/kotlin/androidx/core/os/JavaHeapDumpRequestBuilder
- AndroidX Core release notes: https://developer.android.com/jetpack/androidx/releases/core
- WorkManager release notes: https://developer.android.com/jetpack/androidx/releases/work
- `<profileable>` manifest element: https://developer.android.com/guide/topics/manifest/profileable-element
- Perfetto symbolization and deobfuscation: https://perfetto.dev/docs/learning-more/symbolization
