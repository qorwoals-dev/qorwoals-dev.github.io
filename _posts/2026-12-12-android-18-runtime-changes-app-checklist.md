---
title: "Android 18 Beta 1 runtime changes: a checklist for app and SDK developers"
tags: [android, android-18, art, kotlin]
---

Most Android release notes are about new APIs you can choose to adopt. The runtime section of the Android 18 Beta 1 announcement is different. It describes four changes inside ART and the main-thread `MessageQueue`, and you don't opt in to them. Two of them apply to every app on an Android 18 device, whatever its `targetSdkVersion`. A third applies as soon as you target API level 38. None of them comes with a new API to call. They change what already-shipped code does.

This post walks through those four changes as a checklist. For each one it covers what changed, which code is at risk, how to find that code, and what to replace it with. The Kotlin examples compile with Kotlin 2.3.21 and 2.5.0 against Android 17 framework classes. I haven't run them on an Android 18 device, so treat the device-side steps as the documented procedure, not something I've tested.

## Background: where these changes come from

Google published [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) on December 4, 2026 (build DP21.261120.004, API level 38). Beta 1 starts a biweekly beta cycle, and Google is targeting Platform Stability for February, when the SDK and NDK APIs are final and app-facing behaviors are largely final. So you have about two months to find problems while the behavior can still change, and while a bug report can still make a difference.

To build against the preview, the [Android 18 SDK setup page](https://developer.android.com/about/versions/18/setup-sdk) uses these preview identifiers:

```kotlin
android {
    compileSdkPreview = "Dev"
    defaultConfig {
        // Only when you're ready to opt in to target-38 behavior changes
        targetSdkPreview = "Dev"
    }
}
```

You don't need `targetSdkPreview` to see the all-apps changes. Installing your current production APK on an Android 18 Beta 1 device or emulator is enough.

| Change | Who is affected | Typical symptom |
|---|---|---|
| Lock-free `MessageQueue` for everyone | All apps on Android 18, any target | Reflection on `mMessages` returns `null` |
| Sealed class verification in ART | Apps that load or generate classes unusually | `VerifyError` at class load |
| No `synchronized` on value-based classes | Apps running on **and** targeting Android 18 | Exception such as `java.lang.Integer is not an identity class` |
| Time-based GC triggering by default | All apps on Android 18 | Different `Runtime.totalMemory()` numbers |

## 1. MessageQueue is lock-free for every app

### What changed

Android 17 introduced a new `MessageQueue` implementation for apps targeting API 37 or higher. The [February 2026 deep dive](https://android-developers.googleblog.com/2026/02/under-hood-android-17s-lock-free.html) names it DeliQueue. Producers push messages onto a lock-free Treiber stack, and the Looper thread moves them into a min-heap that only it owns. The old design used a single monitor lock, so a low-priority background thread posting a message could block the UI thread.

In Android 18 Beta 1, Google removed the legacy implementation. `android.os.MessageQueue` now runs lock-free for every app regardless of `targetSdkVersion`. The blog repeats the numbers from internal Android 17 beta traces: 15% less main-thread time spent in lock contention, 4% fewer missed frames in apps, and a 9.1% reduction in 95th-percentile time from app startup to first frame.

### What breaks

Code that reflects on private `MessageQueue` fields. The [MessageQueue behavior change guide](https://developer.android.com/about/versions/17/changes/messagequeue) gives `mMessages` as the main example: the field still exists for binary compatibility, but it is always `null`, even when messages are queued. On Android 17 this only affected apps targeting API 37. On Android 18 it also affects an app still targeting API 33, or an SDK embedded in someone else's app.

The usual culprits are homegrown main-thread watchdogs, "queue depth" metrics, frame monitors and old test utilities. A typical pattern looks like this:

```kotlin
// Unsupported: returns null on Android 18, so this "monitor" silently reports an empty queue.
val field = MessageQueue::class.java.getDeclaredField("mMessages").apply { isAccessible = true }
val head = field.get(Looper.getMainLooper().queue) as Message?
```

Search your codebase and your dependencies (an SDK can hide this) for `mMessages`, `getDeclaredField` on `MessageQueue`, and `Message.next`.

### What to use instead

The blog points to public `Looper` logging or `ProfilingManager`. `Looper.setMessageLogging(Printer)` is public, and the framework source shows the Looper printing a line that starts with `>>>>> Dispatching to` before each message and `<<<<< Finished to` after it. That's enough to measure how long each main-thread message takes:

```kotlin
import android.os.Looper
import android.os.SystemClock
import android.util.Log
import android.util.Printer

class MainThreadStallDetector(
    private val thresholdMs: Long = 200,
    private val onStall: (durationMs: Long, message: String) -> Unit = { d, m ->
        Log.w("StallDetector", "Main thread busy for $d ms: $m")
    },
) : Printer {
    private var dispatchStart = 0L
    private var current: String? = null

    override fun println(x: String) {
        if (x.startsWith(">>>>> Dispatching")) {
            dispatchStart = SystemClock.uptimeMillis()
            current = x
        } else if (x.startsWith("<<<<< Finished")) {
            val duration = SystemClock.uptimeMillis() - dispatchStart
            if (duration >= thresholdMs) onStall(duration, current.orEmpty())
            current = null
        }
    }

    fun install() = Looper.getMainLooper().setMessageLogging(this)
    fun uninstall() = Looper.getMainLooper().setMessageLogging(null)
}
```

If what you really wanted from the queue was "is the main thread idle?", `MessageQueue` has public APIs for that:

```kotlin
fun mainQueueLooksIdle(): Boolean = Looper.getMainLooper().queue.isIdle

fun runWhenMainThreadIdle(block: () -> Unit) {
    Looper.getMainLooper().queue.addIdleHandler {
        block()
        false // one-shot: remove this IdleHandler after it runs
    }
}
```

The `Printer` approach has costs:

- **One printer per Looper.** `setMessageLogging` replaces the previous printer. If a library has already installed one, you'll override it, or it will override you.
- **String building on every message.** Once a printer is set, the Looper builds a log string from `msg.target`, `msg.callback` and `msg.what` for every dispatch. That's fine in debug and internal builds. Measure it before you ship it to all users, or enable it for a sampled fraction of sessions.
- **No queue length.** No public API tells you how many messages are pending. If your dashboards plot queue depth, that metric has no supported equivalent.

For production diagnostics, [ProfilingManager](https://developer.android.com/topic/performance/tracing/profiling-manager/overview) can capture system traces from real users, and the Android 17 deep dive shows how to find `monitor contention` slices in Perfetto. (This blog covered [ProfilingManager heap dumps](/blog/profilingmanager-heap-dumps-memory-leaks/) earlier.)

### Tests

The behavior change guide asks for **Espresso 3.7.0 or newer**, which uses `TestLooperManager` instead of internals, and **Robolectric 4.17 or newer**. If you still use `@LooperMode(LEGACY)`, move to `@LooperMode(PAUSED)`. As of today, Google Maven lists Espresso 3.7.0 as the latest stable release, and Maven Central lists Robolectric 4.18.1.

## 2. ART now verifies sealed hierarchies

### What changed

Java 17 `sealed` classes are recorded in a `PermittedSubclasses` class-file attribute. According to the blog, `javac` and D8/R8 already validated sealed hierarchies at compile time and recorded permitted-subclass metadata in DEX files for minSdk 34 and higher. ART didn't enforce that metadata at runtime. Starting with Android 18, it does. When it loads a class or interface, ART checks that:

- a `sealed` class is not also `final`;
- every direct subtype of a sealed type is listed in its permitted subclasses;
- the sealed supertype and its permitted subtype are defined by the same `ClassLoader`;
- a subtype in a different package from its sealed supertype is `public`.

A class that fails these checks is rejected with a `VerifyError`. The blog doesn't tie this change to `targetSdkVersion`.

### Why Kotlin developers should care

You might think this only matters for Java `sealed` classes. It doesn't. I compiled the same Kotlin `sealed interface` with Kotlin 2.5.0 and `-jvm-target 11` and then `17`. With JVM target 17, the compiler emitted a `PermittedSubclasses` attribute listing every subtype. With target 11 it didn't. Kotlin 2.3.21 with JVM target 17 behaved the same way. If your project compiles Kotlin with JVM target 17 or newer, as many current Android projects do, your Kotlin sealed hierarchies are JVM-sealed hierarchies too.

```kotlin
sealed interface UiState {
    data object Loading : UiState
    data class Ready(val items: List<String>) : UiState
    data class Failed(val message: String) : UiState
}
// javap -v UiState.class (Kotlin 2.3.21 / 2.5.0, -jvm-target 17):
// PermittedSubclasses:
//   UiState$Failed
//   UiState$Loading
//   UiState$Ready
```

If your whole app is compiled together by the standard toolchain, the hierarchy is consistent and nothing changes. The blog lists the cases that can break:

- loading DEX code dynamically, or using custom `ClassLoader` implementations, especially when a sealed type and its subtypes end up in different class loaders;
- bytecode instrumentation that rewrites sealed hierarchies;
- code that generates subclasses of sealed types at runtime. The blog's example is **mocking a sealed class or interface with Mockito in instrumented tests**.

The last case is the one most teams will hit. A mock of `UiState` is a new runtime-generated subtype, and that subtype isn't in the permitted list. The fix is usually better test design anyway. Use a real permitted subtype, or mock the collaborator that produces the state instead of the state itself:

```kotlin
// Instead of mock<UiState>(), build a real instance of a permitted subtype.
val readyState: UiState = UiState.Ready(items = listOf("a", "b"))
```

If you ship a plugin system or split code across dynamically loaded modules, keep each sealed hierarchy inside one module, and recompile dependent modules together when a hierarchy changes.

## 3. No more `synchronized` on value-based classes (target 38)

### What changed

Value-based classes, as the [Java SE 25 documentation](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/doc-files/ValueBased.html) defines them, are classes like `java.lang.Integer` and `java.time.LocalDate` whose instances have no reliable identity. Java has long warned that synchronizing on them "is strongly discouraged" and that "synchronization may fail" in a future release. On Android 18 it does. To prepare for future language and memory-layout optimizations, ART refuses monitor synchronization on value-based instances for apps that **run on and target** Android 18. The symptom is an exception with a message like `java.lang.Integer is not an identity class`. Google notes that the message is for debugging and may change.

### What Kotlin already catches, and what it doesn't

Kotlin gives you a head start. Both Kotlin 2.3.21 and 2.5.0 reject `synchronized(x)` at compile time with "synchronizing on 'Int' is forbidden" when `x` is statically typed as `Int`, `Long`, `Char` or `Boolean`, and also when it's an `@JvmInline value class`. But the check depends on the static type. These compile without a warning on both versions:

```kotlin
// Before: compiles, but the monitor is a boxed java.lang.Integer.
class LegacyCache {
    private val lock: Any = 0
    private val map = HashMap<String, String>()
    fun put(k: String, v: String) = synchronized(lock) { map[k] = v }
}

// Before: one monitor per user id, via the boxed id.
class LegacyUserSync {
    fun syncUser(userId: Long) {
        synchronized(userId as Any) { /* ... */ }
    }
}
```

I also checked `java.time.Instant`, `java.util.Optional` and a `java.lang.Integer`-typed value. The Kotlin compiler didn't flag any of them.

The replacements are standard:

```kotlin
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.locks.ReentrantLock
import kotlin.concurrent.withLock

// After: a lock object nobody else can share.
class SafeCache {
    private val lock = Any()
    private val map = HashMap<String, String>()
    fun put(k: String, v: String) = synchronized(lock) { map[k] = v }
}

// After: explicit per-key lock objects.
class UserSync {
    private val locks = ConcurrentHashMap<Long, Any>()
    fun syncUser(userId: Long) {
        val lock = locks.computeIfAbsent(userId) { Any() }
        synchronized(lock) { /* ... */ }
    }
}

class Counter {
    private val lock = ReentrantLock()
    private var count = 0
    fun increment() = lock.withLock { count++ }
}
```

The per-key version also fixes a real bug in the old code. `Long` boxes are only cached for small values, so two calls with the same large `userId` could lock different objects. Meanwhile unrelated code that happened to lock the same cached box would contend with yours. (The map in `UserSync` grows with the number of keys. Bound or evict it if keys are unbounded.)

### Finding the ones you missed

On the device side, Google's documented approach is to push the APK you actually ship, after R8 and any obfuscation, to the device and run `dex2oat` over it. Then look for `monitor-enter on value-class` warnings in logcat:

```bash
adb push app-release.apk /data/local/tmp/app.apk
adb shell dex2oat --dex-file=/data/local/tmp/app.apk --oat-file=/data/local/tmp/output.oat
adb logcat -d | grep "monitor-enter on value-class"
```

The documentation shows output such as `W dex2oat : void edt.b(): monitor-enter on value-class (Ljava/lang/Boolean;).` This finds explicit synchronization that the compiler can see, including code in your dependencies.

You can also get an earlier signal from JVM unit tests. HotSpot has a diagnostic flag for exactly this. In an Android module:

```kotlin
// build.gradle.kts (module)
tasks.withType<Test>().configureEach {
    jvmArgs("-XX:+UnlockDiagnosticVMOptions", "-XX:DiagnoseSyncOnValueBasedClasses=2")
}
```

Running the "before" classes above on JDK 21 with `=2` logged `Synchronizing on object ... of klass java.lang.Integer at LegacyCache.put(Locks.kt:9)` and the matching `java.lang.Long` line, with stack traces. With `=1`, the JVM aborts with a fatal error instead. This is HotSpot, not ART. It only sees code paths your tests execute and classes the host JDK marks as value-based. Treat it as a cheap early warning, not proof.

If you use React Native, the docs say the library's issues are fixed in 0.87.0, with a backport to 0.86.2.

## 4. Time-based GC is the default

### What changed

ART used to schedule concurrent GC mainly from byte-allocation watermarks. As a result, an app that allocated a burst of garbage during startup and then went idle could keep that garbage around indefinitely. After a Pixel-only rollout in Android 17, Android 18 enables **time-based GC triggering** by default. GC timing now adapts to the allocation rate and to the time since the last collection, and ART can reclaim memory concurrently once the app goes idle. Google reports less `kswapd` CPU time, fewer low-memory kills and fewer cold starts on memory-constrained phones in Pixel beta testing, with neutral battery impact.

### What to check

You don't need to change any code. Two habits are worth dropping, though:

- **Idle `System.gc()` calls.** The blog says the time-based collector already reclaims memory after bursty work, at lower CPU cost than an explicit call.
- **Treating `Runtime.totalMemory()` as "used memory".** On Android 18, `totalMemory()` reports the heap growth limit, and the `Heap Size` in `dumpsys meminfo` looks larger. If your telemetry plots `totalMemory()`, expect an apparent regression on Android 18 that isn't real. Report the live footprint instead:

```kotlin
data class HeapSnapshot(val usedBytes: Long, val limitBytes: Long, val maxBytes: Long)

fun heapSnapshot(): HeapSnapshot {
    val rt = Runtime.getRuntime()
    return HeapSnapshot(
        usedBytes = rt.totalMemory() - rt.freeMemory(), // live footprint
        limitBytes = rt.totalMemory(), // on Android 18: the heap growth limit
        maxBytes = rt.maxMemory(),
    )
}
```

Split your dashboards by OS version for a while, so a change in the metric isn't mistaken for a change in your app.

## Trade-offs and open questions

- **This is Beta 1.** Google says behaviors are "largely final" only at Platform Stability. Thresholds, messages and even scope can still change, so recheck the docs before each beta.
- **Not every change is target-gated.** The `MessageQueue` change and time-based GC reach your current production build as soon as users update their OS. If you ship an SDK, you can't wait for your host apps to raise their target.
- **The sealed-class rules have edge cases the blog doesn't spell out**, for example exactly which minSdk and toolchain combinations put permitted-subclass metadata into your DEX. If you rely on dynamic class loading, test on an Android 18 image instead of reasoning from the rules.
- **The `dex2oat` scan only finds explicit synchronization.** Reflection-driven or dynamically generated locking won't show up there.

## Takeaways

- Install your current production APK on an Android 18 Beta 1 image now. Two of the four runtime changes apply regardless of `targetSdkVersion`.
- Remove any reflection on `MessageQueue` internals. Use `Looper.setMessageLogging`, `MessageQueue.isIdle()`/`addIdleHandler`, or ProfilingManager traces, and update to Espresso 3.7.0+ and Robolectric 4.17+.
- Kotlin sealed types compiled for JVM target 17+ are JVM-sealed. Stop mocking them in instrumented tests, and keep each hierarchy in one class loader.
- Before targeting API 38, replace every lock that could be a boxed primitive or other value-based object. Kotlin catches the statically typed cases. `dex2oat` and `-XX:DiagnoseSyncOnValueBasedClasses` help with the rest.
- Drop idle `System.gc()` calls and report `totalMemory() - freeMemory()` instead of `totalMemory()`.

## References

- Android Developers Blog, "The first beta of Android 18" (Dec 4, 2026): https://developer.android.com/blog/posts/the-first-beta-of-android-18
- Android 18 behavior changes (all apps and apps targeting Android 18): https://developer.android.com/about/versions/18/behavior-changes-18
- Set up the Android 18 SDK: https://developer.android.com/about/versions/18/setup-sdk
- MessageQueue behavior change guidance (Android 17): https://developer.android.com/about/versions/17/changes/messagequeue
- Android Developers Blog, "Under the hood: Android 17's lock-free MessageQueue" (Feb 17, 2026): https://android-developers.googleblog.com/2026/02/under-hood-android-17s-lock-free.html
- `Looper.java` source (message logging): https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/os/Looper.java
- ProfilingManager overview: https://developer.android.com/topic/performance/tracing/profiling-manager/overview
- Java SE 25, Value-based Classes: https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/doc-files/ValueBased.html
- Robolectric, paused looper mode migration: https://robolectric.org/blog/2019/06/04/paused-looper/
