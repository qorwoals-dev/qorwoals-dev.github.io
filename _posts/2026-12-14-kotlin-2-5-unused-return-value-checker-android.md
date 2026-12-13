---
title: "Kotlin 2.5's unused return value checker on Android: what it catches, what it misses, and how to turn it up"
tags: [android, kotlin, static-analysis, gradle]
---

Some Kotlin bugs compile cleanly and run without crashing. You write `state.copy(isLoading = true)` but forget to assign the result. You call `query.trim()` as if it changed the string in place. You call `list.sortedBy { ... }` and keep using the old, unsorted list. Nothing fails. The screen just shows the wrong thing, and you spend an afternoon finding out why.

Kotlin 2.5.0, released on December 2, 2026, makes the **unused return value checker** Stable and turns it on by default. This post looks at it from an Android app's point of view. Which of these mistakes does it catch out of the box? Which does it miss, and why? How do you get more out of it in a multi-module Gradle build? I ran every example with the real 2.5.0 compiler, and all the diagnostics below are copied from those runs.

## Versions used

| Component | Version |
|---|---|
| Kotlin compiler (`kotlinc`) | 2.5.0 (`kotlin-compiler-2.5.0.zip` from the JetBrains/kotlin GitHub release) |
| Kotlin Gradle plugin | 2.5.0 (`kotlin("jvm")`), on Gradle 9.9.4 |
| JDK | OpenJDK 21.0.13 |
| kotlinx.coroutines | `kotlinx-coroutines-core-jvm` 1.11.0 |
| androidx.annotation | `annotation-jvm` 1.11.0 |
| Error Prone annotations | 2.53.0 |
| Guava | 33.8.0-jre |

I didn't build an Android app module with AGP, and I didn't run anything on a device. The compiler checks below are the same for Android and JVM code, because they run in the Kotlin frontend. Where a statement depends on AGP, I say so.

## Background: from experiment to default

The checker was introduced as Experimental in Kotlin 2.3.0, behind `-Xreturn-value-checker=check`. Its design is in KEEP-0412. The KEEP starts with an argument: in most code, a function that returns something other than `Unit` expects the caller to use the result. The proposal says that functions whose results can safely be dropped make up only "about 15% of all functions". So the long-term goal is to flip the default, as Swift did: every non-`Unit` result must be used unless the function is marked ignorable.

The whole ecosystem can't switch at once, so the KEEP defines three modes. Kotlin 2.5.0 makes the middle one the default:

- **`check`** (default in 2.5.0): warn only when the called function is *marked* as must-use. That covers most of the Kotlin standard library, plus any library or file that has opted in.
- **`full`**: also treat every function in *your* module as must-use, and record that in the compiled metadata so that downstream modules get warnings too.
- **`disable`**: off.

A value counts as "used" if you store it, return or throw it, pass it as an argument, call something on it, or use it as a condition, or if it's the last expression of a lambda. Results of type `Unit`, `Nothing` and `Nothing?` never count, and neither do `++`/`--` or shortcuts like `ok || return`.

There's a catch that matters on Android: the default depends on the **language version**, not only on the compiler version. The compiler's own help text says the `default` mode is "based on the current language version: Since Kotlin 2.5, checker is enabled by default." I compiled the same file with `-language-version 2.4 -api-version 2.4` and got no warnings at all. With `-Xreturn-value-checker=check` added, the warnings came back. If your build pins `languageVersion` to an older version, you won't get the checker unless you ask for it.

## What `check` mode catches in a ViewModel

Here is a ViewModel-shaped class with six suspicious lines. It's compiled against the real kotlinx.coroutines jar, with no flags:

```kotlin
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.onEach
import kotlinx.coroutines.flow.update

data class FeedState(val isLoading: Boolean = false, val items: List<String> = emptyList())

class FeedViewModel(private val scope: CoroutineScope) {
    private val _state = MutableStateFlow(FeedState())
    val state: StateFlow<FeedState> = _state

    fun onRefresh(raw: List<String>, query: String) {
        _state.value.copy(isLoading = true)          // bug: forgot `_state.value =`
        query.trim()                                  // bug: String is immutable
        raw.filter { it.contains(query) }             // bug: filtered list dropped
        raw.sortedBy { it.length }                    // bug: sortedBy returns a new list
        state.onEach { println(it) }                  // bug: forgot .launchIn(scope)
        _state.update { it.copy(isLoading = false) }  // fine: update returns Unit
        mutableListOf<String>().add("x")              // fine: add is @IgnorableReturnValue
    }
}
```

```text
$ kotlinc -cp kotlinx-coroutines-core-jvm-1.11.0.jar FeedViewModel.kt -d out
FeedViewModel.kt:15:15: warning: unused return value of 'trim'.
        query.trim()                                  // bug: String is immutable
              ^^^^
FeedViewModel.kt:16:13: warning: unused return value of 'filter'.
        raw.filter { it.contains(query) }             // bug: filtered list dropped
            ^^^^^^
FeedViewModel.kt:17:13: warning: unused return value of 'sortedBy'.
        raw.sortedBy { it.length }                    // bug: sortedBy returns a new list
            ^^^^^^^^
```

The three standard-library mistakes are caught with no setup. `MutableList.add` stays quiet because the standard library marks it as ignorable.

Two bugs get through:

1. **The dropped `copy()`.** `FeedState` is your own data class, and in `check` mode your own code isn't marked, so its generated `copy` isn't either. This is probably the most common state bug in a Compose or MVI codebase.
2. **The flow that is never collected.** `state.onEach { ... }` builds a cold flow and drops it. In my run with kotlinx.coroutines 1.11.0, none of the coroutine calls I tried produced a warning. I also tried `map`, `async` and `tryEmit` in a separate file. The library doesn't mark its API as must-use yet, so the checker has nothing to go on.

The KEEP calls this an ecosystem migration. Each library has to opt in before its callers get warnings. Until kotlinx.coroutines and AndroidX opt in, `check` mode on an Android project mostly protects your standard-library calls.

## `full` mode: make your own code must-use

Compiling the same file with `-Xreturn-value-checker=full` adds the missing warning:

```text
$ kotlinc -Xreturn-value-checker=full -cp kotlinx-coroutines-core-jvm-1.11.0.jar FeedViewModel.kt -d out
FeedViewModel.kt:14:22: warning: unused return value of 'copy'.
        _state.value.copy(isLoading = true)          // bug: forgot `_state.value =`
                     ^^^^
```

(The three standard-library warnings from before are reported as well. I left them out here.)

`full` mode also changes what other modules see, which is what makes it useful in a modularized Android app. The KEEP says the compiler "sets the metadata flag for all declarations". So a `:core:data` module built in `full` mode carries its must-use information into every feature module that depends on it, even when those modules are still in the default `check` mode. I checked this with two separate compilations:

```kotlin
// :core:data — compiled with -Xreturn-value-checker=full (and, in a second run, check)
package core.data

data class Draft(val title: String, val body: String = "")

class DraftStore {
    private val drafts = mutableMapOf<Long, Draft>()

    fun put(id: Long, draft: Draft): Draft? = drafts.put(id, draft)
    fun normalize(draft: Draft): Draft = draft.copy(title = draft.title.trim())
}
```

```kotlin
// :feature:editor — compiled in the default check mode against :core:data's classes
package feature.editor

import core.data.Draft
import core.data.DraftStore

fun onTitleChanged(store: DraftStore, draft: Draft) {
    store.normalize(draft)        // forgot to use the normalized copy
    draft.copy(title = "x")       // same mistake, data-class copy
    store.put(1L, draft)          // returns the previous value
}
```

When `:core:data` was built in `check` mode, the feature module compiled with no warnings. When it was built in `full` mode, the feature module got this:

```text
Feature.kt:8:11: warning: unused return value of 'normalize'.
Feature.kt:9:11: warning: unused return value of 'copy'.
Feature.kt:10:11: warning: unused return value of 'put'.
```

(I removed the source-echo lines.) The third warning shows the cost. `put` returns the previous value, which callers usually don't need. If a module goes `full`, its authors should mark functions like this with `@IgnorableReturnValue`, just as the standard library does for `MutableList.add`. That's the review work the KEEP asks library authors to do before they opt in.

## Opting in piece by piece with annotations

If switching a whole module is too much, `@MustUseReturnValues` marks a single class or file, and `@IgnorableReturnValue` exempts single functions. Both are in the `kotlin` package and need no import or opt-in in 2.5.0. Repository interfaces are a good place to start, because ignoring a `Result` there means silently ignoring a failure:

```kotlin
@MustUseReturnValues
interface ProfileRepository {
    suspend fun save(name: String): Result<Unit>
    fun cacheKey(id: Long): String

    @IgnorableReturnValue
    fun prefetch(id: Long): Boolean
}

class FakeProfileRepository : ProfileRepository {
    override suspend fun save(name: String): Result<Unit> = Result.success(Unit)
    override fun cacheKey(id: Long): String = "profile:$id"
    override fun prefetch(id: Long): Boolean = true
}

suspend fun onSaveClicked(repo: ProfileRepository, name: String) {
    repo.save(name)                         // Result<Unit> silently dropped
    repo.prefetch(42)                       // explicitly ignorable
    runCatching { name.toInt() }            // stdlib
    val _ = repo.cacheKey(42)               // explicit discard
    repo.save(name).onFailure { println(it) } // used as receiver
    FakeProfileRepository().cacheKey(1)     // inherited from the interface
}
```

```text
Repo.kt:17:10: warning: unused return value of 'save'.
Repo.kt:19:5: warning: unused return value of 'runCatching'.
Repo.kt:22:29: warning: unused return value of 'cacheKey'.
```

Four things to notice:

- `Result<Unit>` is not `Unit`, so dropping it is reported. That's exactly what you want for a repository call.
- `suspend` functions work the same way as regular ones.
- `FakeProfileRepository` has no annotations, but its overrides **inherit** must-use status from the interface. The KEEP's rule is that ignorability "is copied from the base class/interface by default". It also says you can't override an explicitly ignorable function with a must-use one. The reverse is allowed: you can mark an override `@IgnorableReturnValue` inside a must-use scope.
- `val _ = ...` is the standard way to discard a value on purpose. It suppresses the warning at that one call site and makes the intent visible in code review.

## Java interop: Error Prone yes, `androidx.annotation.CheckResult` no

Many Android codebases still have Java code, and many depend on Guava. The checker treats five Java annotations as equivalent to `@MustUseReturnValues`: Error Prone's, FindBugs', JetBrains', Spring's and jOOQ's `CheckReturnValue`. It treats Error Prone's `@CanIgnoreReturnValue` as `@IgnorableReturnValue`. AndroidX's `@CheckResult` is not on the list, and the compiler confirms this:

```java
// LegacyPrefs.java
package legacy;

import com.google.errorprone.annotations.CanIgnoreReturnValue;
import com.google.errorprone.annotations.CheckReturnValue;

@CheckReturnValue
public class LegacyPrefs {
    public String read(String key) { return ""; }

    @CanIgnoreReturnValue
    public boolean write(String key, String value) { return true; }
}
```

```java
// LegacyFormatter.java
package legacy;

import androidx.annotation.CheckResult;

public class LegacyFormatter {
    @CheckResult
    public String format(String s) { return s.trim(); }
}
```

```kotlin
import com.google.common.collect.ImmutableList
import legacy.LegacyFormatter
import legacy.LegacyPrefs

fun interop(prefs: LegacyPrefs, formatter: LegacyFormatter, tags: ImmutableList<String>) {
    prefs.read("token")          // Error Prone @CheckReturnValue on the class
    prefs.write("token", "abc")  // Error Prone @CanIgnoreReturnValue
    formatter.format(" hi ")     // androidx.annotation.CheckResult
    tags.reverse()               // Guava
}
```

```text
Interop.kt:6:11: warning: unused return value of 'read'.
Interop.kt:9:10: warning: unused return value of 'reverse'.
```

I got the same result whether the Java files were compiled together with the Kotlin file or were already compiled into class files by `javac`. Guava's `reverse()` is caught because `com.google.common.collect` has a package-level Error Prone `@CheckReturnValue` (I checked its `package-info.class`). `formatter.format(...)` is not caught.

So checking `@CheckResult` is still the job of **Android Lint**. Its documentation describes the annotation as a way to make sure "a method's result or return value is actually used". The two tools complement each other: Lint knows AndroidX's annotation, and the compiler knows Kotlin's annotations and metadata. If you own Java code that both Kotlin callers and Lint should check, the KEEP's list suggests Error Prone's `@CheckReturnValue` is the annotation the Kotlin compiler will honor. I didn't test whether Lint also reads Error Prone's annotation.

## Configuring it in Gradle

Kotlin 2.5.0 adds two Gradle DSL properties. The docs show them with an opt-in to `ExperimentalKotlinGradlePluginApi`:

```kotlin
// build.gradle.kts of a module — Kotlin Gradle plugin 2.5.0
import org.jetbrains.kotlin.gradle.ExperimentalKotlinGradlePluginApi
import org.jetbrains.kotlin.gradle.dsl.ReturnValueCheckerMode

@OptIn(ExperimentalKotlinGradlePluginApi::class)
kotlin {
    returnValueCheckerMode = ReturnValueCheckerMode.Full
    returnValueCheckerModeForTests = ReturnValueCheckerMode.Disabled
}
```

I verified this exact block in a `kotlin("jvm")` 2.5.0 project on Gradle 9.9.4. `compileKotlin` reported the dropped `copy()` (`w: ...Main.kt:2:28 Unused return value of 'copy'.`), and `compileTestKotlin` reported nothing for the same code. If you don't set `returnValueCheckerModeForTests`, it uses the value of `returnValueCheckerMode`.

What I could confirm for Android modules, without running AGP:

- Both properties are declared on KGP's `KotlinBaseExtension`, and `KotlinAndroidExtension` extends that interface. So the block type-checks in an Android module's `kotlin {}` extension.
- KGP 2.5.0 contains an Android-specific helper (`isMainAndroidCompilation`) that decides which compilations count as "main". I didn't check how AGP 9's built-in Kotlin variants (unit tests, instrumented tests, test fixtures) map onto it, so check your own build's task output.

**Check your KGP version.** According to the AGP documentation, with built-in Kotlin and no declared KGP version, AGP 9.0 through 9.5 use KGP **2.2.10**, and AGP 9.6 (currently in alpha) uses 2.4.20. With either of those you get no checker by default. Declaring another Kotlin Gradle plugin, such as `org.jetbrains.kotlin.plugin.compose`, at 2.5.0 aligns KGP to that version. So does adding `kotlin-gradle-plugin:2.5.0` to the buildscript classpath.

To fail CI on these warnings without making every other warning an error, raise just this diagnostic. `-Xrender-internal-diagnostic-names` shows that its name is `RETURN_VALUE_NOT_USED`:

```kotlin
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xwarning-level=RETURN_VALUE_NOT_USED:error")
    }
}
```

With this added, the Gradle build failed with `e: ...Main.kt:2:28 Unused return value of 'copy'.`.

## Trade-offs and limitations

- **Coverage depends on the libraries.** In `check` mode you only get warnings for code that has opted in. In my tests, kotlinx.coroutines 1.11.0 and the `@CheckResult`-annotated AndroidX-style API produced none.
- **`full` mode means review work.** Functions whose results callers usually ignore, like `put` above, will start warning at call sites. Annotate them with `@IgnorableReturnValue` instead of scattering `val _ =` everywhere.
- **Language version matters.** If `languageVersion` is pinned below 2.5, the checker is off by default.
- **It's a warning by default.** If your project already ignores warnings, nothing changes until you promote `RETURN_VALUE_NOT_USED`.
- **Higher-order functions are partly handled.** The docs describe a `returnsResultOf()` contract for `let`-style functions. Contracts are still Experimental, and the docs warn that this contract produces binaries that compilers 2.4.0 and earlier can't read. I didn't test it.

## Takeaways

- Kotlin 2.5.0 turns the unused return value checker on in `check` mode. It catches dropped standard-library results like `trim()`, `filter` and `sortedBy` with no setup.
- On Android, it misses two common bugs by default: a dropped `copy()` of your own state class, and an uncollected `Flow`. Your code and kotlinx.coroutines 1.11.0 aren't marked as must-use.
- `full` mode (or `@MustUseReturnValues`) fixes the first, and in a multi-module app it carries the warnings to every consuming module through metadata.
- Error Prone and Guava annotations are honored, but `androidx.annotation.CheckResult` isn't, so keep Lint.
- Make sure the build really uses KGP 2.5.0 and language version 2.5. Then consider promoting `RETURN_VALUE_NOT_USED` to an error.

## References

- What's new in Kotlin 2.5.0 (released December 2, 2026): https://kotlinlang.org/docs/whatsnew25.html
- Kotlin docs, Unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
- KEEP-0412, Unused return value checker: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0412-unused-return-value-checker.md
- What's new in Kotlin 2.3.0 (checker introduced as Experimental): https://kotlinlang.org/docs/whatsnew23.html
- Kotlin compiler options reference (`-Xreturn-value-checker`, `-Xwarning-level`): https://kotlinlang.org/docs/compiler-reference.html
- Android Developers, Migrate to built-in Kotlin (default KGP versions in AGP 9.x): https://developer.android.com/build/migrate-to-built-in-kotlin
- Android Developers, Improve code inspection with annotations (`@CheckResult`): https://developer.android.com/studio/write/annotations
- Error Prone `@CheckReturnValue`: https://errorprone.info/api/latest/com/google/errorprone/annotations/CheckReturnValue.html
- Kotlin compiler 2.5.0 release: https://github.com/JetBrains/kotlin/releases/tag/v2.5.0
