---
title: "Lifecycle 2.12 rebuilds SavedStateHandle on SavedStateContainer: what breaks, what gets fixed, and one restore gap"
tags: [android, jetpack, lifecycle, viewmodel]
---

`SavedStateHandle` is one of those APIs most Android apps touch and few people think about. Lifecycle 2.12, now at release candidate, rewrites how it works inside. Every key is now an object in a new `SavedStateContainer` from `androidx.savedstate` 1.6. The release notes give the user-visible effect a single sentence: using `getStateFlow` and `getLiveData` on the same key now throws. That's the change most likely to crash an app on upgrade, because half-migrated ViewModels do exactly that.

I ran the same Robolectric test suite against lifecycle 2.11.1 (current stable) and 2.12.0-rc01 to see what actually differs. Besides the new exception, I found a fixed synchronization bug, a fixed crash with `SparseArray`, a saved-state format that is several times larger, and one gap: a custom `SavedStateValue` that you put into the handle's container is not restored after process death.

## Background: what changed, and when

The relevant entries in the release notes:

- **savedstate 1.6.0-alpha05 (October 21, 2026)** introduced `SavedStateContainer` "to serve as the common implementation base for SaveableStateRegistry, SavedStateHandle, and SavedStateRegistry", and added `asContainer()` and `getOrCreateContainer()` to `SavedStateRegistry`.
- **lifecycle 2.12.0-alpha05 (same day)** added `asContainer()`, `getOrCreateContainer()` and `getOrCreateSavedStateHandle()` to `SavedStateHandle`, and stated that using `getStateFlow` and `getLiveData` together "will throw an IllegalArgumentException".
- **alpha07 (December 2, 2026)** renamed the container accessors to `get`, `set`, `getOrPut` and `remove`.
- **lifecycle 2.12.0-rc01 and savedstate 1.6.0-rc01 (December 16, 2026)** fixed "an IllegalArgumentException when saving SparseArray values in SavedStateHandle". The Google Maven AAR `lifecycle-viewmodel-savedstate-android-2.12.0-rc01.aar` has `Last-Modified: Wed, 16 Dec 2026 17:11:22 GMT`.

Lifecycle 2.11.1 (November 18, 2026) is the current stable release. I diffed the rc01 sources jars against `androidx-main` for `SavedStateHandle.kt`, `SavedStateHandle.android.kt`, `SavedStateHandleImpl.kt` and `SavedStateContainer.kt`. They are identical, so nothing below has changed since the RC.

## How it works now

A `SavedStateContainer` is a map from `String` keys to `SavedStateValue<T>` objects. `SavedStateValue` is a small interface: it is a `SavedStateProvider` and a `SavedStateRestorer`, and it exposes a `value`. `saveState()` on the container asks every registered value for its `SavedState` and nests them by key. `restoreState()` stores incoming state in an internal "unconsumed" map and hands it to each value. If a value is registered later, `put()` restores it from the unconsumed map at that point. State for keys nobody registers is kept and saved again.

In 2.11.1, `SavedStateHandle` kept four separate maps: `regular` values, read-only `flows`, `mutableFlows`, and `liveDatas`. A `set()` fanned the new value out to whichever existed. In 2.12, each key holds exactly one `SavedStateValue`, and the type of that object says how the key is accessed. Internally there is `SimpleSavedStateValue` for plain `set`/`get`, `StateFlowSavedStateValue` for both `getStateFlow` and `getMutableStateFlow`, `LiveDataSavedStateValue` for `getLiveData`, and `SavedStateProviderSavedStateValue` for `setSavedStateProvider`.

Three consequences follow from the source:

1. **One owner per key.** A key backed by a `StateFlowSavedStateValue` can't also be a `LiveDataSavedStateValue`. `getLiveData` checks `require(existing !is StateFlowSavedStateValue<*>)`, and `getStateFlow` and `getMutableStateFlow` check the reverse. In 2.11.1 only `getMutableStateFlow` and `getLiveData` were mutually exclusive.
2. **A new on-disk shape.** Each value now saves itself as its own `SavedState` (a `Bundle` on Android) holding one key, `androidx.lifecycle.savedstate.value`, whose value is a one-element `ArrayList`. The source comment says the list wrapper exists so that `SparseArray` gets through `bundleOf`.
3. **Restore is eager.** `SavedStateHandle.createHandle` turns the restored `Bundle` into a map and wraps every entry in a `SimpleSavedStateValue` straight away. It does not use the container's unconsumed map. Keep this in mind for the last finding.

## The test project

| Component | Version |
|---|---|
| `androidx.lifecycle:lifecycle-viewmodel-savedstate`, `lifecycle-livedata` | 2.11.1 and 2.12.0-rc01 (also 2.12.0-alpha07 for one check) |
| `androidx.savedstate:savedstate` (resolved) | 1.4.0 with lifecycle 2.11.1, 1.6.0-rc01 with 2.12.0-rc01 |
| `androidx.activity:activity-ktx` | 1.13.1 |
| AGP / built-in Kotlin Gradle plugin | 9.5.3 / 2.2.10 |
| Gradle | 9.9.4 |
| compileSdk / Robolectric SDK | 37.2 / 37 |
| Robolectric | 4.18.1 |
| JDK | OpenJDK 21.0.13 |

It is a single app module. A Gradle property selects the lifecycle version, and `!!` pins it strictly so transitive dependencies can't move it. Tests that call 2.12-only APIs live in a separate source directory that is only added for 2.12. The manifest declares one activity, `HostActivity`. Here is the module build file:

```kotlin
plugins {
    id("com.android.application")
}

// ./gradlew :app:testDebugUnitTest -Plifecycle=2.11.1   (default: 2.12.0-rc01)
val lifecycle = providers.gradleProperty("lifecycle").getOrElse("2.12.0-rc01")

android {
    namespace = "dev.example.handle"
    compileSdk { version = release(37) { minorApiLevel = 2 } }
    defaultConfig {
        minSdk = 24
        targetSdk = 37
    }
    testOptions.unitTests.isIncludeAndroidResources = true
}

// Tests that use APIs which only exist in 2.12
if (lifecycle.startsWith("2.12")) {
    android.sourceSets.getByName("test").kotlin.srcDir("src/test212/java")
}

dependencies {
    implementation("androidx.activity:activity-ktx:1.13.1")
    implementation("androidx.lifecycle:lifecycle-viewmodel-savedstate:$lifecycle!!")
    implementation("androidx.lifecycle:lifecycle-livedata:$lifecycle!!")
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.robolectric:robolectric:4.18.1")
}

tasks.withType<Test>().configureEach {
    systemProperty(
        "robolectric.dependency.repo.url",
        "https://maven-central.storage-download.googleapis.com/maven2",
    )
    testLogging { showStandardStreams = true }
}
```

```kotlin
package dev.example.handle

import androidx.activity.ComponentActivity

class HostActivity : ComponentActivity()
```

The two ViewModels are the core of the story. `MixedSearchViewModel` is what a half-migrated screen often looks like: an old View-based screen observes LiveData while a new Compose screen collects a StateFlow, for the same key. `SearchViewModel` is the shape I'd use instead.

```kotlin
package dev.example.handle

import androidx.lifecycle.LiveData
import androidx.lifecycle.MutableLiveData
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.asLiveData
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

/** Half-migrated: an old View screen reads LiveData, a new Compose screen reads StateFlow. */
class MixedSearchViewModel(handle: SavedStateHandle) : ViewModel() {
    val queryLiveData: MutableLiveData<String> = handle.getLiveData("query", "")
    val query: StateFlow<String> = handle.getStateFlow("query", "")
}

/** One owner per key: the MutableStateFlow. LiveData is derived from it. */
class SearchViewModel(handle: SavedStateHandle) : ViewModel() {
    private val _query = handle.getMutableStateFlow("query", "")
    val query: StateFlow<String> = _query.asStateFlow()
    val queryLiveData: LiveData<String> = _query.asLiveData()

    fun onQueryChanged(text: String) {
        _query.value = text
    }
}
```

To simulate process death, a helper saves the activity's state, writes it into a `Parcel`, reads it back, and starts a new activity from the result. Because the second activity has a fresh `ViewModelStore`, the ViewModel is created again from saved state, as it would be after the process is killed.

```kotlin
package dev.example.handle

import android.os.Bundle
import android.os.Parcel
import org.robolectric.Robolectric
import org.robolectric.android.controller.ActivityController

/** Saves state, round-trips it through a Parcel, and starts a brand-new activity from it. */
fun ActivityController<HostActivity>.recreateAfterProcessDeath(): ActivityController<HostActivity> {
    val outState = Bundle()
    pause().stop().saveInstanceState(outState).destroy()

    val parcel = Parcel.obtain()
    parcel.writeBundle(outState)
    val bytes = parcel.marshall()
    parcel.recycle()

    val fresh = Parcel.obtain()
    fresh.unmarshall(bytes, 0, bytes.size)
    fresh.setDataPosition(0)
    val restored = fresh.readBundle(HostActivity::class.java.classLoader)!!
    fresh.recycle()

    return Robolectric.buildActivity(HostActivity::class.java).setup(restored)
}

/** Finds the first nested Bundle that contains [key] and prints its tree. */
@Suppress("DEPRECATION")
fun Bundle.findBundleWithKey(key: String): Bundle? {
    if (containsKey(key)) return this
    for (k in keySet()) {
        val child = get(k) as? Bundle ?: continue
        child.findBundleWithKey(key)?.let { return it }
    }
    return null
}

@Suppress("DEPRECATION")
fun Bundle.tree(indent: String = ""): String =
    keySet().sorted().joinToString("\n") { k ->
        when (val v = get(k)) {
            is Bundle -> "$indent$k: Bundle\n" + v.tree("$indent  ")
            else -> "$indent$k: ${v?.javaClass?.simpleName} = $v"
        }
    }

fun Throwable.rootCause(): Throwable = cause?.rootCause() ?: this
```

```kotlin
package dev.example.handle

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModelProvider
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [37])
class MixedAccessTest {

    private fun attempt(label: String, block: () -> Any?) {
        val result = runCatching(block)
        println(
            "$label -> " +
                result.fold(
                    { "ok: $it" },
                    { e -> e.rootCause().let { "${it::class.simpleName}: ${it.message}" } },
                ),
        )
    }

    @Test
    fun liveDataThenStateFlow() {
        val handle = SavedStateHandle()
        attempt("getLiveData then getStateFlow") {
            val live = handle.getLiveData("query", "")
            val flow = handle.getStateFlow("query", "")
            live.value = "kotlin"
            "flow.value=${flow.value}"
        }
    }

    @Test
    fun stateFlowThenLiveData() {
        val handle = SavedStateHandle()
        attempt("getStateFlow then getLiveData") {
            val flow = handle.getStateFlow("query", "")
            val live = handle.getLiveData<String>("query")
            live.value = "kotlin"
            "flow.value=${flow.value}"
        }
    }

    @Test
    fun mutableStateFlowAndLiveData() {
        val handle = SavedStateHandle()
        attempt("getMutableStateFlow then getLiveData") {
            handle.getMutableStateFlow("query", "")
            handle.getLiveData<String>("query")
        }
    }

    @Test
    fun stateFlowThenMutableStateFlow() {
        val handle = SavedStateHandle()
        attempt("getStateFlow then getMutableStateFlow") {
            val readOnly = handle.getStateFlow("query", "")
            val writable = handle.getMutableStateFlow("query", "")
            writable.value = "kotlin"
            "readOnly.value=${readOnly.value}, handle[query]=${handle.get<String>("query")}"
        }
    }

    @Test
    fun mixedViewModelInActivity() {
        val activity = Robolectric.buildActivity(HostActivity::class.java).setup().get()
        attempt("MixedSearchViewModel") {
            ViewModelProvider(activity)[MixedSearchViewModel::class.java]
        }
    }
}
```

```kotlin
package dev.example.handle

import android.graphics.Point
import android.os.Bundle
import android.os.Parcel
import android.util.SparseArray
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config

class ScratchViewModel(val handle: SavedStateHandle) : ViewModel()

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [37])
class RoundTripTest {

    @Test
    fun searchQuerySurvivesProcessDeath() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        val vm = ViewModelProvider(first.get())[SearchViewModel::class.java]
        vm.queryLiveData.observe(first.get()) { }
        vm.onQueryChanged("coroutines")
        ViewModelProvider(first.get())[ScratchViewModel::class.java].handle["page"] = 3

        val outState = Bundle()
        first.saveInstanceState(outState)
        println("saved handle bundle:\n" + outState.findBundleWithKey("page")!!.tree("  "))

        val second = first.recreateAfterProcessDeath()
        val restored = ViewModelProvider(second.get())[SearchViewModel::class.java]
        val scratch = ViewModelProvider(second.get())[ScratchViewModel::class.java]
        println("restored query=${restored.query.value}, page=${scratch.handle.get<Int>("page")}")
    }

    @Test
    fun sparseArraySurvivesProcessDeath() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        val handle = ViewModelProvider(first.get())[ScratchViewModel::class.java].handle
        handle["pins"] = SparseArray<Point>().apply { put(7, Point(1, 2)) }

        val result = runCatching {
            val second = first.recreateAfterProcessDeath()
            val restored = ViewModelProvider(second.get())[ScratchViewModel::class.java].handle
            restored.get<SparseArray<Point>>("pins")?.get(7)
        }
        println("SparseArray round trip -> " + result.fold({ "ok: $it" }, { "${it::class.simpleName}: ${it.message}" }))
    }

    @Test
    fun parcelSizeOfTwentyInts() {
        val activity = Robolectric.buildActivity(HostActivity::class.java).setup()
        val handle = ViewModelProvider(activity.get())[ScratchViewModel::class.java].handle
        repeat(20) { i -> handle["k$i"] = i }

        val outState = Bundle()
        activity.saveInstanceState(outState)
        val handleState = outState.findBundleWithKey("k0")!!
        val parcel = Parcel.obtain()
        parcel.writeBundle(handleState)
        println("handle state with 20 Int keys: ${parcel.dataSize()} bytes in a Parcel")
        parcel.recycle()
    }
}
```

I ran `gradle clean :app:testDebugUnitTest :app:assembleDebug -Plifecycle=<version>` for each version. Both builds succeeded, with 8 tests on 2.11.1 and 12 on 2.12.0-rc01 and no failures. The tests print what happened instead of asserting, so the same code can run on both versions. This is the 2.11.1 output, copied from Gradle's console:

```text
MixedAccessTest > mixedViewModelInActivity STANDARD_OUT
    MixedSearchViewModel -> ok: dev.example.handle.MixedSearchViewModel@27acf26

MixedAccessTest > liveDataThenStateFlow STANDARD_OUT
    getLiveData then getStateFlow -> ok: flow.value=kotlin

MixedAccessTest > mutableStateFlowAndLiveData STANDARD_OUT
    getMutableStateFlow then getLiveData -> IllegalArgumentException: StateFlow and LiveData are mutually exclusive for the same key. Please use either 'getMutableStateFlow' or 'getLiveData' for key 'query', but not both.

MixedAccessTest > stateFlowThenLiveData STANDARD_OUT
    getStateFlow then getLiveData -> ok: flow.value=kotlin

MixedAccessTest > stateFlowThenMutableStateFlow STANDARD_OUT
    getStateFlow then getMutableStateFlow -> ok: readOnly.value=, handle[query]=kotlin

RoundTripTest > parcelSizeOfTwentyInts STANDARD_OUT
    handle state with 20 Int keys: 416 bytes in a Parcel

RoundTripTest > searchQuerySurvivesProcessDeath STANDARD_OUT
    saved handle bundle:
      page: Integer = 3
    restored query=coroutines, page=3

RoundTripTest > sparseArraySurvivesProcessDeath STANDARD_OUT
    SparseArray round trip -> IllegalArgumentException: Illegal value type android.util.SparseArray for key "pins"
```

And the same tests on 2.12.0-rc01:

```text
MixedAccessTest > mixedViewModelInActivity STANDARD_OUT
    MixedSearchViewModel -> IllegalArgumentException: StateFlow and LiveData are mutually exclusive for the same key. Please use either 'getMutableStateFlow' or 'getLiveData' for key 'query', but not both.

MixedAccessTest > liveDataThenStateFlow STANDARD_OUT
    getLiveData then getStateFlow -> IllegalArgumentException: StateFlow and LiveData are mutually exclusive for the same key. Please use either 'getMutableStateFlow' or 'getLiveData' for key 'query', but not both.

MixedAccessTest > mutableStateFlowAndLiveData STANDARD_OUT
    getMutableStateFlow then getLiveData -> IllegalArgumentException: StateFlow and LiveData are mutually exclusive for the same key. Please use either 'getMutableStateFlow' or 'getLiveData' for key 'query', but not both.

MixedAccessTest > stateFlowThenLiveData STANDARD_OUT
    getStateFlow then getLiveData -> IllegalArgumentException: StateFlow and LiveData are mutually exclusive for the same key. Please use either 'getMutableStateFlow' or 'getLiveData' for key 'query', but not both.

MixedAccessTest > stateFlowThenMutableStateFlow STANDARD_OUT
    getStateFlow then getMutableStateFlow -> ok: readOnly.value=kotlin, handle[query]=kotlin

RoundTripTest > parcelSizeOfTwentyInts STANDARD_OUT
    handle state with 20 Int keys: 2576 bytes in a Parcel

RoundTripTest > searchQuerySurvivesProcessDeath STANDARD_OUT
    saved handle bundle:
      page: Bundle
        androidx.lifecycle.savedstate.value: ArrayList = [3]
    restored query=coroutines, page=3

RoundTripTest > sparseArraySurvivesProcessDeath STANDARD_OUT
    SparseArray round trip -> ok: Point(1, 2)
```

## What the runs show

**Mixed LiveData and StateFlow now fails when the ViewModel is created.** On 2.11.1, `MixedSearchViewModel` works, the bare-handle tests work in either order, and a value written through the LiveData shows up in the StateFlow. On 2.12.0-rc01 both orders throw `IllegalArgumentException` the moment the second accessor is called, which is inside the ViewModel constructor. The error message still names only `getMutableStateFlow`, even when you called `getStateFlow`. The KDoc doesn't quite match either: `getStateFlow`'s documentation doesn't mention the restriction, and `getMutableStateFlow`'s says that mixing "will result in an `IllegalStateException`". The code uses `require`, so you get an `IllegalArgumentException`. If you catch exceptions by type around ViewModel creation, catch the one the code throws.

The fix is `SearchViewModel`. The `MutableStateFlow` owns the key, LiveData consumers get `asLiveData()` (from `lifecycle-livedata`), and writes go through one function. It survived process death on both versions (`restored query=coroutines`).

**`getStateFlow` and `getMutableStateFlow` now share a value.** On 2.11.1, if you call `getStateFlow` first and `getMutableStateFlow` second, they are separate flows. A write to the mutable one reaches the handle but not the read-only flow (`readOnly.value=` is empty). On 2.12.0-rc01 both are views of the same `StateFlowSavedStateValue`, and the read-only flow sees `kotlin`. That was a quiet bug, and it is gone.

**`SparseArray` now survives saving.** In both versions, `SavedStateHandle.set` accepts a `SparseArray`, since it's on the accepted-types list. On 2.11.1, though, the failure comes later, when the activity saves its state: `Illegal value type android.util.SparseArray for key "pins"`, thrown by `bundleOf`. The `set` call itself succeeded, because it runs outside `runCatching`. In an app, that would happen during `onSaveInstanceState`. I also ran 2.12.0-alpha07, which fails the same way but names the wrapper key: `Illegal value type android.util.SparseArray for key "androidx.lifecycle.savedstate.value"`. rc01 saves and restores it (`Point(1, 2)`).

**The saved state is bigger.** With 20 `Int` keys, the handle's `Bundle` took 416 bytes in a `Parcel` on 2.11.1 and 2,576 bytes on 2.12.0-rc01, about 108 more bytes per key. alpha07, before the `ArrayList` wrapper, measured 2,336 bytes. Each key now carries a nested `Bundle` plus the 35-character wrapper key. These numbers come from Robolectric's `Parcel`, not a device. I'd expect a device to be in the same range, since the wrapper adds the same strings and containers there, but I haven't measured one. For a handle with a few keys this doesn't matter. For a handle that stores dozens of small values, it moves you toward the binder transaction buffer limit ("currently 1MB", per the `TransactionTooLargeException` docs) sooner.

Reading the restore code, a value without the wrapper key is passed through unchanged. So flat `Bundle`s, such as navigation arguments used as default state, or state saved by 2.11, should still restore. That is my reading of the source. I didn't test either case.

## Containers: nested handles work, custom values need care

The new API lets a ViewModel split its state into namespaces. Here is the 2.12-only test file:

```kotlin
package dev.example.handle

import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.savedstate.SavedState
import androidx.savedstate.SavedStateValue
import androidx.savedstate.read
import androidx.savedstate.savedState
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config

/** Two independent sub-states, each with its own SavedStateHandle and its own key space. */
class CheckoutViewModel(handle: SavedStateHandle) : ViewModel() {
    val address: SavedStateHandle = handle.getOrCreateSavedStateHandle("address")
    val payment: SavedStateHandle = handle.getOrCreateSavedStateHandle("payment")
    val rootKeys: Set<String> = handle.keys()
}

/** A hand-written SavedStateValue: a counter that saves itself as {"n": Int}. */
class Counter : SavedStateValue<Int> {
    override var value: Int = 0

    override fun saveState(): SavedState = savedState { putInt("n", value) }

    override fun restoreState(savedState: SavedState?) {
        value = savedState?.read { if (contains("n")) getInt("n") else 0 } ?: 0
    }
}

class CounterViewModel(val handle: SavedStateHandle) : ViewModel()

/**
 * After process death the handle holds the raw SavedState under [key], not your SavedStateValue.
 * Hand that state to a fresh instance and register it in place of the placeholder.
 */
inline fun <T, reified V : SavedStateValue<T>> SavedStateHandle.savedStateValue(
    key: String,
    create: () -> V,
): V {
    val container = asContainer()
    val existing = container.get<T>(key)
    if (existing is V) return existing
    return create().also { value ->
        value.restoreState(get<Any?>(key) as? SavedState)
        container[key] = value
    }
}

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [37])
class ContainerTest {

    @Test
    fun nestedHandlesSurviveProcessDeath() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        val vm = ViewModelProvider(first.get())[CheckoutViewModel::class.java]
        vm.address["zip"] = "04524"
        vm.payment["zip"] = "card-on-file"
        println("root keys before: ${vm.rootKeys}")

        val second = first.recreateAfterProcessDeath()
        val restored = ViewModelProvider(second.get())[CheckoutViewModel::class.java]
        println("root keys after: ${restored.rootKeys}")
        println("address.zip=${restored.address.get<String>("zip")}, payment.zip=${restored.payment.get<String>("zip")}")
    }

    @Test
    fun customValueInHandleContainer() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        val handle = ViewModelProvider(first.get())[CounterViewModel::class.java].handle
        val counter = handle.asContainer().getOrPut("taps") { Counter() }
        counter.value = 3
        println("before: taps=${counter.value}")

        val second = first.recreateAfterProcessDeath()
        val restored = ViewModelProvider(second.get())[CounterViewModel::class.java].handle
        val container = restored.asContainer()
        println("after: container[taps] is ${container.get<Any?>("taps")?.javaClass?.simpleName}")
        println("after: handle[taps] = ${restored.get<Any?>("taps")}")
        val attempt = runCatching { container.getOrPut("taps") { Counter() }.value }
        println("after: getOrPut -> " + attempt.fold({ "ok: $it" }, { "${it::class.simpleName}" }))
    }

    @Test
    fun customValueInRegistryContainer() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        first.get().savedStateRegistry.asContainer().getOrPut("taps") { Counter() }.value = 3

        val second = first.recreateAfterProcessDeath()
        val counter = second.get().savedStateRegistry.asContainer().getOrPut("taps") { Counter() }
        println("registry container after: taps=${counter.value}")
    }

    @Test
    fun customValueInHandleWithHelper() {
        val first = Robolectric.buildActivity(HostActivity::class.java).setup()
        val handle = ViewModelProvider(first.get())[CounterViewModel::class.java].handle
        handle.savedStateValue("taps") { Counter() }.value = 3

        val second = first.recreateAfterProcessDeath()
        val restored = ViewModelProvider(second.get())[CounterViewModel::class.java].handle
        println("helper after: taps=${restored.savedStateValue("taps") { Counter() }.value}")
    }
}
```

```text
ContainerTest > customValueInRegistryContainer STANDARD_OUT
    registry container after: taps=3

ContainerTest > customValueInHandleWithHelper STANDARD_OUT
    helper after: taps=3

ContainerTest > nestedHandlesSurviveProcessDeath STANDARD_OUT
    root keys before: [address, payment]
    root keys after: [address, payment]
    address.zip=04524, payment.zip=card-on-file

ContainerTest > customValueInHandleContainer STANDARD_OUT
    before: taps=3
    after: container[taps] is SimpleSavedStateValue
    after: handle[taps] = Bundle[{n=3}]
    after: getOrPut -> ClassCastException
```

`getOrCreateSavedStateHandle("address")` and `("payment")` each give you a full `SavedStateHandle` with its own key space. Both can hold a `zip` key, and both came back after process death. The root handle only sees the two container keys. This is useful when a screen is assembled from independent parts that each want a handle. Before, you had to prefix keys by hand.

The gap is with your own `SavedStateValue`. I registered a `Counter` through `handle.asContainer().getOrPut("taps")`, set it to 3, and killed the process. Afterwards, the container holds a `SimpleSavedStateValue` wrapping the raw `Bundle[{n=3}]`, because of the eager restore described earlier. `getOrPut` returns that existing object, and the cast to `Counter` at the call site throws `ClassCastException`. Using `set` instead replaces the placeholder and silently drops the saved 3. `getOrCreateContainer` has special code to turn such a placeholder back into a child container, but there is no equivalent for arbitrary values.

The same `Counter` works through `SavedStateRegistry.asContainer()` (`taps=3`), because the registry restores through the unconsumed map. Inside a ViewModel, the `savedStateValue` helper above works around the gap: it reads the raw state from the handle, restores a fresh instance from it, and puts that instance in place of the placeholder. I'd treat this as a gap in an RC, not intended behavior. Nothing in the KDoc says custom values in a handle's container behave differently from those in a registry's container. I haven't filed it.

## Trade-offs and migration advice

The following is my opinion, based on the runs above.

- **Before upgrading, search for keys used with both `getLiveData` and `getStateFlow`/`getMutableStateFlow`.** The crash happens at ViewModel creation, so any screen that does this will fail on first open. A unit test that simply constructs each ViewModel with a `SavedStateHandle()` would catch it.
- **Make the StateFlow the owner** and derive LiveData with `asLiveData()`, not the other way round. That matches the direction most codebases are moving, and it behaves the same on 2.11 and 2.12.
- **Use nested handles instead of key prefixes** for composite screens, once you're on 2.12.
- **Be careful with custom `SavedStateValue`s in a handle's container** until the restore path changes. Register them in a registry container, or use a helper like the one above, and test the process-death path explicitly.
- **Watch the saved-state size** if you store many small values. One `Parcelable` or serialized object costs one wrapper. Twenty primitives cost twenty.
- **It's an RC.** These are rc01 results. Re-run the matrix when 2.12.0 ships.

Limitations: everything ran under Robolectric on a JVM, not on a device or emulator. The parcel sizes are Robolectric's.

## Takeaways

- Lifecycle 2.12.0-rc01 (December 16, 2026) stores each `SavedStateHandle` key as one `SavedStateValue` in a `SavedStateContainer` (savedstate 1.6.0-rc01).
- Using `getLiveData` with `getStateFlow` on one key now throws `IllegalArgumentException` in either order. It worked in 2.11.1. Own the key with `getMutableStateFlow` and derive LiveData from it.
- Fixed along the way: `getStateFlow` and `getMutableStateFlow` now share one value, and `SparseArray` values no longer crash on save (they did in 2.11.1).
- Each value is now saved inside its own wrapper `Bundle`. In my measurement, 20 ints grew from 416 to 2,576 parcel bytes.
- `getOrCreateSavedStateHandle()` gives clean nested state. But a custom `SavedStateValue` in `handle.asContainer()` isn't restored after process death without a workaround.

## References

- Lifecycle release notes (2.12.0-rc01, alpha07, alpha05; 2.11.1): https://developer.android.com/jetpack/androidx/releases/lifecycle
- SavedState release notes (1.6.0-rc01, alpha07, alpha05): https://developer.android.com/jetpack/androidx/releases/savedstate
- `SavedStateHandle` reference: https://developer.android.com/reference/kotlin/androidx/lifecycle/SavedStateHandle
- `SavedStateContainer` reference: https://developer.android.com/reference/kotlin/androidx/savedstate/SavedStateContainer
- `SavedStateValue` reference: https://developer.android.com/reference/kotlin/androidx/savedstate/SavedStateValue
- `SavedStateHandle.kt` (common KDoc): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/SavedStateHandle.kt
- `SavedStateHandle.android.kt` (mutual-exclusion checks, `createHandle`): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/androidMain/kotlin/androidx/lifecycle/SavedStateHandle.android.kt
- `SavedStateHandleImpl.kt` (container-backed implementation): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/internal/SavedStateHandleImpl.kt
- `SavedStateContainer.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateContainer.kt
- `TransactionTooLargeException` reference (binder buffer size): https://developer.android.com/reference/android/os/TransactionTooLargeException
