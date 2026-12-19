---
title: "kotlinx.coroutines 1.12: nonCancellable replaces withContext(NonCancellable), and future await() becomes consume()"
tags: [android, kotlin, coroutines]
---

`kotlinx.coroutines` 1.12.0-rc01 was published to Maven Central on December 18, 2026. Its changelog has a short "Breaking changes and deprecations" section, and two entries there will show up as new warnings in most Android codebases:

- "Introduced `nonCancellable` as the structured-concurrency replacement for `NonCancellable`" (#4768).
- "The `await` overloads that cancelled their source were renamed to `consume`" (#4329), and they "received the `mayInterruptIfRunning` parameter where applicable" (#4814).

Both look like renames, but neither is only a rename. The first fixes a cleanup pattern that is easy to get wrong: written the common way, it can swallow the exception you actually care about. The second renames a function whose name hid the fact that it cancels what it waits for. This post shows both on the JVM with a real AndroidX `ViewModel`, and covers what to change. It also covers a side effect of the release: the library is now marked for Kotlin's unused return value checker.

## Versions and what I ran

| Item | Version |
|---|---|
| kotlinx.coroutines | `kotlinx-coroutines-core`, `-swing`, `-guava` **1.12.0-rc01** (compared with **1.11.0**) |
| AndroidX | `androidx.lifecycle:lifecycle-viewmodel` 2.11.1 (the KMP artifact, desktop JVM variant) |
| Kotlin | Kotlin Gradle plugin 2.5.0 (also tried 2.2.10) |
| Build / JDK | Gradle 8.14.3, OpenJDK 21.0.13 |

Everything ran on the desktop JVM. `kotlinx-coroutines-swing` supplies `Dispatchers.Main` there, and the desktop `lifecycle-viewmodel` builds `viewModelScope` from `Dispatchers.Main.immediate + SupervisorJob()`, the same as on Android. I did not run anything on an Android device or emulator. 1.12.0-rc01 is a release candidate, so details may still change before 1.12.0.

## Background: the trap in `withContext(NonCancellable + dispatcher)`

You need a non-cancellable block when cleanup has to suspend. A `finally` block in a cancelled coroutine runs, but any suspending call inside it throws `CancellationException` straight away. The long-standing answer has been `withContext(NonCancellable) { ... }`. Cleanup usually also needs a dispatcher, such as `Dispatchers.IO` for a file write, so many codebases merged the two:

```kotlin
finally {
    withContext(NonCancellable + Dispatchers.IO) { saveDraft(text) }
}
```

The new KDoc on the deprecated `NonCancellable` object marks this as "DO NOT DO THIS" and gives the reason. `withContext` follows the **prompt cancellation** rule: when it returns to the caller's dispatcher, it checks the *caller's* job. The block ran on `Dispatchers.IO`, so returning to `Dispatchers.Main` needs a dispatch. The caller is cancelled, so that dispatch throws `CancellationException` "even if the block passed to `withContext` finished successfully, overriding the original exception thrown by the `try` block."

The pattern the docs recommended was to keep `NonCancellable` alone and switch dispatchers *inside* it: `withContext(NonCancellable) { withContext(Dispatchers.IO) { ... } }`. It works, but it's easy to forget. The KDoc describes a similar problem when a child coroutine is launched directly inside `withContext(NonCancellable)`. Waiting for the child can cause a dispatch at the end of the block, so the call "may throw a `CancellationException`" too, and the fix there is to wrap the body in `coroutineScope`.

## What `nonCancellable` is

The new function is a top-level `suspend fun <T> nonCancellable(block: suspend CoroutineScope.() -> T): T` in common code. The KDoc describes it as similar to `coroutineScope` "in all aspects except that it is completely unaffected by the caller's cancellation." The 1.12.0-rc01 source does three things:

1. It runs `withContext(NonCancellable) { coroutineScope { block() } }`. That is the documented safe pattern, with the `coroutineScope` that fixes the child-coroutine case already included.
2. It registers a small `StrongReferenceJobNode` on the caller's job. The source comment says this keeps a strong reference to the running block from the caller (issue #1061).
3. It declares a `callsInPlace(block, EXACTLY_ONCE)` contract and is marked `@IgnorableReturnValue`.

The KDoc also states that there is "no prompt cancellation guarantee for this function." When it returns, it does not check whether the caller was cancelled. Inside a `finally` that's what you want. Elsewhere it's a trap, as shown below.

`NonCancellable` itself is now `@Deprecated(..., level = DeprecationLevel.WARNING)` with the message "For asynchronous cleanup, use `nonCancellable` instead." The annotation has no `ReplaceWith`, so the IDE has no automatic replacement for it. A comment in the source gives the plan: "WARNING in 1.12, ERROR in 1.13, HIDDEN in 1.14". That is a plan in a code comment, not a promise.

## Seeing it: a ViewModel closed during cleanup

The scenario: a screen submits text. The upload fails with an `IOException`, and in `finally` the ViewModel saves a draft on `Dispatchers.IO`. While the draft is being written, the user leaves and the ViewModel is cleared.

```kotlin
// build.gradle.kts
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

val coroutines = "1.12.0-rc01"

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:$coroutines")
    // Dispatchers.Main on the desktop JVM (the Swing event thread).
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-swing:$coroutines")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-guava:$coroutines")
    implementation("androidx.lifecycle:lifecycle-viewmodel:2.11.1")
}

kotlin { jvmToolchain(21) }
application {
    mainClass.set("demo.MainKt")
    applicationDefaultJvmArgs = listOf("-Djava.awt.headless=true")
}
```

`settings.gradle.kts` declares `mavenCentral()` and `google()`, and `gradlePluginPortal()` for plugins. Here is `Main.kt`:

```kotlin
package demo

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.ViewModelStore
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import java.io.IOException
import kotlinx.coroutines.*

suspend fun uploadToServer(text: String) {
    delay(30)
    throw IOException("upload failed")
}

suspend fun saveDraft(text: String) {
    delay(50) // pretend to write a file
    println("  draft saved on ${Thread.currentThread().name}")
}

class EditorViewModel(private val useNew: Boolean) : ViewModel() {
    fun submit(text: String) {
        val handler = CoroutineExceptionHandler { _, e -> println("  handler got: $e") }
        val job = viewModelScope.launch(handler) {
            try {
                uploadToServer(text)
            } finally {
                if (useNew) {
                    nonCancellable {
                        withContext(Dispatchers.IO) { saveDraft(text) }
                    }
                } else {
                    @Suppress("DEPRECATION")
                    withContext(NonCancellable + Dispatchers.IO) { saveDraft(text) }
                }
                println("  after saveDraft: isActive=$isActive, thread=${Thread.currentThread().name}")
            }
        }
        val _ = job.invokeOnCompletion { println("  job ended with: $it") }
    }
}

fun closeScreenDuringSave(useNew: Boolean) = runBlocking {
    println(if (useNew) "nonCancellable { withContext(IO) }" else "withContext(NonCancellable + IO)")
    val store = ViewModelStore()
    val factory = viewModelFactory { initializer { EditorViewModel(useNew) } }
    val vm = ViewModelProvider.create(store, factory)[EditorViewModel::class]
    withContext(Dispatchers.Main) { vm.submit("hello") }
    delay(50) // the upload has failed; saveDraft is running
    withContext(Dispatchers.Main) { store.clear() } // the screen is finished
    delay(200)
}

fun main() {
    closeScreenDuringSave(useNew = false)
    closeScreenDuringSave(useNew = true)
    futureDemo()
}
```

`futureDemo()` is in a second file, shown later. The first part of the `gradle run` output:

```text
withContext(NonCancellable + IO)
  draft saved on DefaultDispatcher-worker-3
  job ended with: kotlinx.coroutines.JobCancellationException: Job was cancelled; job=SupervisorJobImpl{Cancelling}@1f266bd5
nonCancellable { withContext(IO) }
  draft saved on DefaultDispatcher-worker-3
  after saveDraft: isActive=false, thread=AWT-EventQueue-0
  handler got: java.io.IOException: upload failed
  job ended with: java.io.IOException: upload failed
```

What the two runs show:

- **The draft is saved in both.** `NonCancellable` does protect the block itself.
- **The old pattern loses the `IOException`.** When the block returns to the main thread, `withContext` sees the cancelled ViewModel job and throws `CancellationException`. That exception replaces the `IOException` from the `try` block. The line after the save never runs, the `CoroutineExceptionHandler` is never called, and the job ends as an ordinary cancellation. A crash reporter or logger attached to that handler would never see the upload failure.
- **`nonCancellable` keeps it.** Control comes back to the main thread, the next line runs, and the coroutine fails with `IOException: upload failed`, which the handler receives.

I ran the program eight times. Only object hashes and worker thread numbers changed between runs. The timings (30 ms upload, 50 ms save, clear at about 50 ms) leave about 20 ms of slack either way, so this is a demo, not a stress test.

**This isn't new in 1.12.** I ran the same program on 1.11.0 and the old pattern lost the `IOException` there too. On 1.11.0, the nested form `withContext(NonCancellable) { withContext(Dispatchers.IO) { ... } }` produced the same output as `nonCancellable` above. If you can't move to 1.12 yet, that nested form is the fix to use now.

## The pitfall in the other direction

Look at `isActive=false` in the output. After `nonCancellable` returns, the code goes on running on the main thread even though the ViewModel is already cleared. That's because the function has no prompt cancellation guarantee. The KDoc's own pitfall example is calling `updateUi()` right after a `nonCancellable` block that is *not* in a `finally`: the UI may already be gone.

The KDoc's fix is to call `ensureActive()` after the block. Be careful with that inside a `finally`, though. I added `ensureActive()` after `nonCancellable` in the demo, and the job ended with `JobCancellationException` again. The `IOException` was lost exactly as in the old pattern, because `ensureActive()` throws `CancellationException` from the `finally`. Inside cleanup code, check `isActive` and skip the UI work instead of throwing.

## `await()` on futures is now `consume()`

The second change affects integration modules. The deprecation message explains why: "The name is misleading: instead of just awaiting this value, the function also cancels the computation if the caller is cancelled." Elsewhere in kotlinx.coroutines, `Deferred.await()` does not cancel the `Deferred` when the caller is cancelled.

From the 1.12.0-rc01 sources jars:

| Function | 1.12.0-rc01 |
|---|---|
| `ListenableFuture<T>.await()` (`kotlinx-coroutines-guava`) | Deprecated (WARNING). Use `consume(mayInterruptIfRunning = false)` |
| `CompletionStage<T>.await()` (`kotlinx-coroutines-core`, JVM) | Deprecated (WARNING). Use `consume(mayInterruptIfRunning = false)` |
| `Task<T>.await(cancellationTokenSource)` (`kotlinx-coroutines-play-services`) | Deprecated (WARNING). Use `consume(cancellationTokenSource)` |
| `Task<T>.await()` with no arguments (`kotlinx-coroutines-play-services`) | **Not deprecated.** It stops waiting on cancellation but cannot cancel the task |

Source comments give the plan as "WARNING in 1.12, ERROR in 1.14, HIDDEN in 1.16" for the future overloads. For the `Task` overload the comment says "removed in 1.16 (was experimental)".

Android has one more `await` to know about. AndroidX has its own `ListenableFuture<T>.await()` in the `androidx.concurrent.futures` package. In 1.3.0 it ships in `concurrent-futures-ktx`; in 1.4.0-beta01 the Kotlin sources are in `concurrent-futures` itself. It isn't part of kotlinx.coroutines, so this release doesn't deprecate it. But in both versions' sources it behaves the same way: it calls `cancel(false)` on the future when the caller is cancelled. Its KDoc even points to `kotlinx.coroutines.NonCancellable` if you don't want that. Which `await` you get depends on your import.

Here is the second file of the demo:

```kotlin
package demo

import com.google.common.util.concurrent.ListenableFuture
import com.google.common.util.concurrent.SettableFuture
import kotlinx.coroutines.*
import kotlinx.coroutines.guava.asDeferred
import kotlinx.coroutines.guava.await
import kotlinx.coroutines.guava.consume

fun cancelCaller(label: String, wait: suspend (ListenableFuture<String>) -> String) = runBlocking {
    val future = SettableFuture.create<String>() // e.g. a future from a Java API
    val caller = launch { val _ = wait(future) }
    delay(20)
    caller.cancelAndJoin()
    println("$label -> future cancelled: ${future.isCancelled}")
}

fun futureDemo() {
    @Suppress("DEPRECATION")
    cancelCaller("await()") { it.await() }
    cancelCaller("consume()") { it.consume() }
    cancelCaller("asDeferred().await()") { it.asDeferred().await() }
}
```

Output:

```text
await() -> future cancelled: true
consume() -> future cancelled: true
asDeferred().await() -> future cancelled: false
```

Without the `@Suppress`, the compiler reports: `'suspend fun <T> ListenableFuture<T>.await(): T' is deprecated. The name is misleading: ...`. So the migration depends on what you meant:

- **One caller, and the work isn't needed if it leaves**, as with most UI-driven calls: switch to `consume()`. Behavior is unchanged. Only the name now says what it does.
- **The work must finish, or several callers share it**: use `asDeferred().await()`. On the Guava side the KDoc also suggests `Futures.nonCancellationPropagating`.

## A side effect: kotlinx.coroutines is now marked for the unused return value checker

The changelog also says 1.12.0-rc01 "Marked the library API entries for the unused return value checker" (#4771). Kotlin 2.5.0 enables that checker by default in `check` mode, which warns only for APIs that are marked. I compiled the same file against both versions with KGP 2.5.0:

```kotlin
package demo

import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.channels.Channel

fun checks(scope: CoroutineScope, events: Flow<Int>, state: MutableStateFlow<Int>) {
    scope.launch { }                          // 1
    scope.async { 42 }                        // 2
    events.map { it * 2 }                     // 3
    events.onEach { println(it) }             // 4
    state.asStateFlow()                       // 5
    state.compareAndSet(0, 1)                 // 6
    state.tryEmit(3)                          // 7
    scope.coroutineContext.job.invokeOnCompletion { } // 8
    Channel<Int>().trySend(1)                 // 9
}
```

On 1.11.0 there were no warnings. On 1.12.0-rc01:

```text
w: Checks.kt:9:11 Unused return value of 'async'.
w: Checks.kt:10:12 Unused return value of 'map'.
w: Checks.kt:11:12 Unused return value of 'onEach'.
w: Checks.kt:12:11 Unused return value of 'asStateFlow'.
w: Checks.kt:13:11 Unused return value of 'compareAndSet'.
w: Checks.kt:15:32 Unused return value of 'invokeOnCompletion'.
w: Checks.kt:16:20 Unused return value of 'trySend'.
```

`launch` and `tryEmit` are treated as ignorable. A dropped `async`, and a `Flow` operator chain built but never collected (lines 3 and 4), are now flagged. That second one is a classic bug in ViewModels. Two notes. The default depends on your Kotlin *language version*: with KGP 2.2.10 or a `languageVersion` pinned below 2.5, you won't see these warnings unless you turn the checker on. And `val _ = ...`, which this post's code uses to drop results on purpose, didn't compile with KGP 2.2.10: it reported "unnamed local variables" as experimental. Without those two `val _ =`, the demo compiled and produced the same output on 2.2.10.

## Other entries worth knowing

These are from the changelog. I did not test them.

- Coroutines started with `CoroutineStart.ATOMIC` now rethrow an exception thrown by the original `dispatch` call (#4792). The changelog lists this under breaking changes.
- "Improved the performance of `Dispatchers.Main` initialization on Android" (#4660).
- `flow` emissions are faster in many cases. The changelog says "Solid 20% for straightforward no-dispatch cases" (#4767). That figure is from the changelog, not my measurement.
- Fixes for `SharedFlow` with no buffer missing emissions when other emitters are cancelled (#4759), `runTest` not waiting for `backgroundScope` tasks (#4685), and `Dispatchers.Default.limitedParallelism()` starving `Dispatchers.Default` (#4804).
- The library is built with Kotlin 2.3.21 (#4676).

## Migration checklist

1. Search for `NonCancellable`. Replace `withContext(NonCancellable)` and `withContext(NonCancellable + X)` with `nonCancellable { withContext(X) { ... } }`. Any `NonCancellable + dispatcher` combination in a `finally` is the version that can hide exceptions today, before you upgrade.
2. After a `nonCancellable` block, don't assume the caller is still alive. Check `isActive` before touching UI state. Don't call `ensureActive()` inside a `finally` unless you want a `CancellationException` to replace the original error.
3. Search for `.await()` on `ListenableFuture`, `CompletableFuture` and `CompletionStage`, and check the import. For `kotlinx.coroutines.guava.await` and `kotlinx.coroutines.future.await`, choose between `consume()` and `asDeferred().await()` as described above. `androidx.concurrent.futures.await` isn't deprecated, but it cancels in the same way.
4. If you build with warnings as errors, expect new unused-return-value warnings from coroutine APIs on Kotlin 2.5.

## Takeaways

- `withContext(NonCancellable + dispatcher)` in a `finally` can replace your real exception with `CancellationException`. That happened on both 1.11.0 and 1.12.0-rc01 in my runs.
- 1.12's `nonCancellable { }` packages the safe pattern: `NonCancellable` alone, plus a `coroutineScope`, plus a strong reference from the caller. It deprecates `NonCancellable` at WARNING level.
- `nonCancellable` has no prompt cancellation guarantee. Code after it runs even if the caller is cancelled.
- `await()` on Guava and JDK futures, and `Task.await(cts)`, become `consume()`. The behavior is the same; the name is more honest. Use `asDeferred().await()` when the work must not be cancelled.
- 1.12.0-rc01 is a release candidate. Check the final 1.12.0 notes before you depend on details.

## References

- kotlinx.coroutines CHANGES.md (1.12.0-rc01 and 1.11.0 sections): https://raw.githubusercontent.com/Kotlin/kotlinx.coroutines/master/CHANGES.md
- kotlinx.coroutines releases: https://github.com/Kotlin/kotlinx.coroutines/releases
- `kotlinx-coroutines-core-jvm` 1.12.0-rc01 on Maven Central (sources jar: `NonCancellable.kt`, `Guidance.kt`, `future/Future.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-core-jvm/1.12.0-rc01/
- `kotlinx-coroutines-guava` 1.12.0-rc01 (`ListenableFuture.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-guava/1.12.0-rc01/
- `kotlinx-coroutines-play-services` 1.12.0-rc01 (`Tasks.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-play-services/1.12.0-rc01/
- AndroidX `concurrent-futures-ktx` 1.3.0 (`androidx/concurrent/futures/ListenableFuture.kt`): https://dl.google.com/android/maven2/androidx/concurrent/concurrent-futures-ktx/1.3.0/
- AndroidX `concurrent-futures` 1.4.0-beta01 (same file): https://dl.google.com/android/maven2/androidx/concurrent/concurrent-futures/1.4.0-beta01/
- AndroidX `lifecycle-viewmodel` 2.11.1 desktop sources (`CloseableCoroutineScope.kt`, `viewModelScope` dispatcher): https://dl.google.com/android/maven2/androidx/lifecycle/lifecycle-viewmodel-desktop/2.11.1/
- Kotlin docs, unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
