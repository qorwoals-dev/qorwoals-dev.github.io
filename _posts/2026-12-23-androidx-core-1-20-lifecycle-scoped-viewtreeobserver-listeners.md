---
title: "androidx.core 1.20: ViewTreeObserver listeners that remove themselves"
tags: [android, androidx-core, lifecycle, memory-leaks]
---

`ViewTreeObserver` is one of the oldest leak sources in Android UI code. You add an `OnGlobalLayoutListener` to a view you don't own, such as the activity's decor view, and forget to remove it. Or you remember, but you remove it from an observer object that is no longer the one holding your listener. The listener keeps a reference to your fragment and its old views, and it keeps running.

`androidx.core` 1.20.0, released as stable on December 16, 2026, adds a small fix for this: `View` extension functions that add a `ViewTreeObserver` listener and remove it automatically when a `LifecycleOwner` is destroyed or when a given view is detached. This post explains the API, walks through how it is implemented (I read the 1.20.0 sources), and shows test results from Robolectric on API 24 and API 37.

## Background: why removing these listeners is hard

There are two separate problems.

**1. The listener outlives the code that added it.** A fragment that listens to `requireActivity().window.decorView` registers on an observer owned by the activity's window. When the fragment is replaced and goes to the back stack, its view is destroyed, but the window, and the listener, are still there. If the lambda captures `view` or `this`, the old view hierarchy stays in memory, and the callback keeps doing work for UI nobody can see.

**2. The observer you hold may not be the live one.** `View.getViewTreeObserver()` returns different objects depending on whether the view is attached. The reference documentation is explicit: "The returned ViewTreeObserver observer is not guaranteed to remain valid for the lifetime of this View. If the caller of this method keeps a long-lived reference to ViewTreeObserver, it should always check for the return value of ViewTreeObserver.isAlive()."

What happens inside the framework: a view that is not attached to a window creates its own "floating" observer. When the view is attached, `View.dispatchAttachedToWindow` merges the floating observer's listeners into the window's observer and kills the floating one (I confirmed the `merge` call in `View` and the `kill()` call in `ViewTreeObserver.merge` in the API 24 and API 37 framework jars that Robolectric uses). If you saved the floating observer and later call `remove...Listener` on it, you get:

```text
This ViewTreeObserver is not alive, call getViewTreeObserver() again
```

and the listener, which now lives in the window's observer, is never removed.

`ViewTreeObserver` has no lifecycle awareness of its own, so the usual fix has been manual `onDestroyView` cleanup or helpers that each team writes for itself.

## What's new in androidx.core 1.20.0

The 1.20.0-rc01 release notes (December 2, 2026) describe the change: "Added View extensions such as addOnGlobalLayoutListener and addOnPreDrawListener that take a LifecycleOwner or a View as a scope and remove the ViewTreeObserver listener when the owner is destroyed or the view is detached." The 1.20.0 notes list it as "Added ViewTreeObserverListeners".

The functions live in the `androidx.core.view` package, in a file compiled to the Java class `ViewTreeObserverListeners`. There are 16 of them: eight listener types, each with two scope overloads.

| Function | Listener type |
|---|---|
| `addOnGlobalLayoutListener` | `OnGlobalLayoutListener` |
| `addOnPreDrawListener` | `OnPreDrawListener` |
| `addOnDrawListener` | `OnDrawListener` |
| `addOnScrollChangedListener` | `OnScrollChangedListener` |
| `addOnGlobalFocusChangeListener` | `OnGlobalFocusChangeListener` |
| `addOnTouchModeChangeListener` | `OnTouchModeChangeListener` |
| `addOnWindowAttachListener` | `OnWindowAttachListener` |
| `addOnWindowFocusChangeListener` | `OnWindowFocusChangeListener` |

Each function has this shape (shown for global layout):

```kotlin
@MainThread
public fun View.addOnGlobalLayoutListener(
    scope: LifecycleOwner,
    listener: ViewTreeObserver.OnGlobalLayoutListener,
): ViewTreeObserverRegistration

@MainThread
public fun View.addOnGlobalLayoutListener(
    scope: View,
    listener: ViewTreeObserver.OnGlobalLayoutListener,
): ViewTreeObserverRegistration
```

The return type is a new `fun interface ViewTreeObserverRegistration` with a single `remove()` method, for when you want to stop listening before the scope ends. Its KDoc says `remove()` "does nothing if the listener was already removed".

The two scopes behave differently, according to the KDoc:

- **`LifecycleOwner` scope:** the listener is removed when the owner reaches `Lifecycle.State.DESTROYED`. If the owner is already destroyed, nothing is added. The KDoc names the main use case: "a fragment listening to its activity's decor view."
- **`View` scope:** the listener is removed the first time the scope view is detached from its window. Attaching it again does not add the listener back. If the scope view is not attached yet, the listener stays until the view is attached and then detached.

Requirements I read from the 1.20.0 artifacts on Google Maven: the AAR metadata sets `minCompileSdk=37` and `minAndroidGradlePluginVersion=9.1.0`, and the manifest has `minSdkVersion="24"`. The `core` POM depends on `lifecycle-runtime` 2.10.0, which is how the `LifecycleOwner` overloads are possible. One more detail: the `core-ktx` 1.20.0 sources jar has no Kotlin sources. Its POM just depends on `core`, and the extensions are in `core` itself.

## How it works inside

All 16 functions call one private helper, `addScopedListener`, with a scope object and two lambdas, `add` and `remove`. There are two scope classes:

- `LifecycleOwnerScope` reports `isEnded` when `lifecycle.currentState == DESTROYED`, and registers a `DefaultLifecycleObserver` whose `onDestroy` runs the removal.
- `AttachedViewScope` is never "already ended". It adds a `View.OnAttachStateChangeListener` whose `onViewDetachedFromWindow` runs the removal.

The helper is short and solves the floating-observer problem directly:

1. If the scope has ended, it returns a no-op registration and adds nothing.
2. It reads `viewTreeObserver` once, adds the listener to it, and stores that observer.
3. It calls `doOnAttach { observer = it.viewTreeObserver }`. If the view is already attached, this runs immediately. If not, it runs on the first attach, after the framework has merged the floating observer into the window's one. A source comment explains: "A view that is not attached has a floating observer. On the first attach the framework merges it into the window's observer and kills it, so follow the listener there."
4. The registration's `remove()` clears a nullable `pendingRemove` field first, so removal happens at most once, then cancels the scope observer and calls the `remove` lambda on the stored observer. If the stored observer is not alive, it uses the view's current `viewTreeObserver` instead. The comment says this covers a call that runs while the view is being attached, after the merge and before the attach callback above runs.

The stored observer matters in the other direction too. For a view that is already attached, the helper keeps the window's observer, so it can still remove the listener after the view is detached and `getViewTreeObserver()` starts returning a new floating observer.

## Code: three fragments and four tests

Versions used: `androidx.core:core-ktx:1.20.0`, `androidx.fragment:fragment-ktx:1.9.2`, Android Gradle Plugin 9.5.3 with its built-in Kotlin support, Gradle 9.9.4, compileSdk 37.2, Robolectric 4.18.1, OpenJDK 21. The module's `app/build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
}

android {
    namespace = "dev.example.vto"
    compileSdk {
        version = release(37) { minorApiLevel = 2 }
    }
    defaultConfig {
        minSdk = 24
        targetSdk = 37
    }
    testOptions.unitTests.isIncludeAndroidResources = true
}

dependencies {
    implementation("androidx.core:core-ktx:1.20.0")
    implementation("androidx.fragment:fragment-ktx:1.9.2")

    testImplementation("junit:junit:4.13.2")
    testImplementation("androidx.test.ext:junit:1.3.0")
    testImplementation("org.robolectric:robolectric:4.18.1")
}
```

The app module has two fragments. `LeakyFragment` is the old pattern. `ScopedFragment` uses the new API with `viewLifecycleOwner`:

```kotlin
package dev.example.vto

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.core.view.addOnGlobalLayoutListener
import androidx.fragment.app.Fragment

/** Old style: adds a listener to the activity's decor view and never removes it. */
class LeakyFragment : Fragment() {
    var calls = 0

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = TextView(inflater.context)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val decor = requireActivity().window.decorView
        decor.viewTreeObserver.addOnGlobalLayoutListener {
            calls++
            (view as TextView).text = "decor height: ${decor.height}"
        }
    }
}

/** core 1.20: the listener is removed when the fragment's view is destroyed. */
class ScopedFragment : Fragment() {
    var calls = 0

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = TextView(inflater.context)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val decor = requireActivity().window.decorView
        decor.addOnGlobalLayoutListener(viewLifecycleOwner) {
            calls++
            (view as TextView).text = "decor height: ${decor.height}"
        }
    }
}
```

`MainActivity` is a `FragmentActivity` that sets a `FrameLayout` with id `R.id.container` (declared in `res/values/ids.xml`) as its content. The tests run under Robolectric on API 24 and API 37. To keep the counts deterministic, the tests don't wait for real frames. Each "layout pass" is a direct call to `ViewTreeObserver.dispatchOnGlobalLayout()`. The reference documentation says this public method "can be called manually". The test file also defines a third fragment that makes a common mistake: it passes the fragment (`this`) as the scope instead of `viewLifecycleOwner`.

```kotlin
package dev.example.vto

import android.os.Build
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.view.ViewTreeObserver
import android.widget.FrameLayout
import androidx.core.view.addOnGlobalLayoutListener
import androidx.fragment.app.Fragment
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleOwner
import androidx.lifecycle.LifecycleRegistry
import androidx.test.ext.junit.runners.AndroidJUnit4
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.annotation.Config

@RunWith(AndroidJUnit4::class)
@Config(sdk = [24, 37])
class ScopedListenerTest {
    private val activity = Robolectric.buildActivity(MainActivity::class.java).setup().get()
    private val decor = activity.window.decorView

    private fun layoutPass() = decor.viewTreeObserver.dispatchOnGlobalLayout()

    @Test
    fun fragmentOnBackStack() {
        println("SDK_INT=${Build.VERSION.SDK_INT}")
        val fm = activity.supportFragmentManager
        val leaky = LeakyFragment()
        val scoped = ScopedFragment()
        val wrongOwner = WrongOwnerFragment()
        fm.beginTransaction()
            .add(R.id.container, leaky)
            .add(R.id.container, scoped)
            .add(R.id.container, wrongOwner)
            .commitNow()
        layoutPass()
        println("visible:      leaky=${leaky.calls} scoped=${scoped.calls} wrongOwner=${wrongOwner.calls}")

        // Replace all three. They stay on the back stack, but their views are destroyed.
        fm.beginTransaction().replace(R.id.container, Fragment()).addToBackStack(null).commit()
        fm.executePendingTransactions()
        println("views:        leaky=${leaky.view} scoped=${scoped.view} wrongOwner=${wrongOwner.view}")
        layoutPass()
        layoutPass()
        println("back stack:   leaky=${leaky.calls} scoped=${scoped.calls} wrongOwner=${wrongOwner.calls}")
    }

    @Test
    fun floatingObserver() {
        val child = View(activity)
        val cached = child.viewTreeObserver // not attached yet: a "floating" observer
        val oldStyle = ViewTreeObserver.OnGlobalLayoutListener { println("old-style listener ran") }
        cached.addOnGlobalLayoutListener(oldStyle)

        var newCalls = 0
        val registration = child.addOnGlobalLayoutListener(activity) { newCalls++ }

        activity.findViewById<FrameLayout>(R.id.container).addView(child)
        println("cached.isAlive=${cached.isAlive} same as window observer=${child.viewTreeObserver === decor.viewTreeObserver}")
        layoutPass()
        try {
            cached.removeOnGlobalLayoutListener(oldStyle)
        } catch (e: IllegalStateException) {
            println("old-style remove: ${e.message}")
        }
        registration.remove()
        registration.remove() // second call does nothing
        layoutPass()
        println("new-style calls=$newCalls")
    }

    @Test
    fun viewScope() {
        val container = activity.findViewById<FrameLayout>(R.id.container)
        val banner = View(activity)
        container.addView(banner)
        var calls = 0
        decor.addOnGlobalLayoutListener(scope = banner) { calls++ }
        layoutPass()
        container.removeView(banner) // banner detached: listener removed
        layoutPass()
        container.addView(banner) // attached again: listener NOT added back
        layoutPass()
        println("view scope calls=$calls")
    }

    @Test
    fun destroyedOwner() {
        val owner = object : LifecycleOwner {
            override val lifecycle = LifecycleRegistry.createUnsafe(this)
        }
        owner.lifecycle.currentState = Lifecycle.State.CREATED
        owner.lifecycle.currentState = Lifecycle.State.DESTROYED
        var calls = 0
        decor.addOnGlobalLayoutListener(owner) { calls++ }
        layoutPass()
        println("destroyed owner calls=$calls")
    }
}

/** Uses the fragment itself as the scope: lives until the fragment is destroyed, not its view. */
class WrongOwnerFragment : Fragment() {
    var calls = 0

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = View(inflater.context)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        // Bug on purpose: `this` instead of viewLifecycleOwner.
        requireActivity().window.decorView.addOnGlobalLayoutListener(this) { calls++ }
    }
}
```

Output from `gradle :app:testDebugUnitTest -i` (API 37; the API 24 run printed the same values). I added the `#` lines with the test names:

```text
# fragmentOnBackStack
SDK_INT=37
visible:      leaky=1 scoped=1 wrongOwner=1
views:        leaky=null scoped=null wrongOwner=null
back stack:   leaky=3 scoped=1 wrongOwner=3

# floatingObserver
cached.isAlive=false same as window observer=true
old-style listener ran
old-style remove: This ViewTreeObserver is not alive, call getViewTreeObserver() again
old-style listener ran
new-style calls=1

# viewScope
view scope calls=1

# destroyedOwner
destroyed owner calls=0
```

What the numbers show:

- **`fragmentOnBackStack`:** all three fragments are on the back stack with `view == null`. Two more layout passes still reach `LeakyFragment` (1 → 3) and `WrongOwnerFragment` (1 → 3). The fragment instance is still `CREATED`, so a scope of `this` has not ended. Only `ScopedFragment` stopped at 1, because its view lifecycle reached `DESTROYED`. The fragment lifecycle guide describes this ordering: after the view is detached, "the fragment's view Lifecycle is moved into the DESTROYED state and emits the ON_DESTROY event to its observers" before `onDestroyView()` is called.
- **`floatingObserver`:** the observer saved before attach is dead (`isAlive=false`), and the child now uses the decor view's observer. Removing through the dead reference throws, and the old-style listener runs again on the next layout pass. That is a listener you can no longer remove through the reference you kept. The new registration was created at the same time, before attach, and `remove()` worked. The second `remove()` was a no-op.
- **`viewScope`:** one call, then none after `banner` was detached, and none after it was attached again.
- **`destroyedOwner`:** an owner that is already `DESTROYED` gets no listener at all.

I also built the debug APK with `assembleDebug`. I did not run anything on a device or emulator.

## Trade-offs and limits

- **Pick the right owner.** In a fragment, the scope you almost always want is `viewLifecycleOwner`. Passing `this` compiles fine and is still a leak for as long as the fragment sits on the back stack, as the test shows. In an activity, `this` is fine because the activity and its window go away together.
- **Main thread only.** Every function, and `ViewTreeObserverRegistration.remove()`, is annotated `@MainThread`. Call them from UI code, not from a background coroutine.
- **Draw listeners have a sharp edge.** `ViewTreeObserver.removeOnDrawListener` cannot be called from inside `onDraw()`. The KDoc for `addOnDrawListener` warns: "Do not destroy [scope] or call [ViewTreeObserverRegistration.remove] from that callback."
- **A `View` scope is one-shot.** If the scope view can be detached and attached again (a `RecyclerView` item, a view moved between parents), the listener is gone after the first detach. Use a `LifecycleOwner` scope or add the listener again from your attach logic.
- **`OnPreDrawListener` still needs a return value.** For "run once before the next draw", `doOnPreDraw` and `OneShotPreDrawListener`, which already existed in `androidx.core`, are simpler.
- **The upgrade has a cost.** `core` 1.20.0 requires compileSdk 37 and AGP 9.1.0 or newer. If your project is not there yet, a small private helper that follows the same rules (remove on `ON_DESTROY`, re-read the observer after attach, check `isAlive`) is a reasonable bridge.
- **Robolectric is not a device.** My tests run the real framework `View` and `ViewTreeObserver` code from Robolectric's API 24 and API 37 images, but layout passes are triggered manually, and I did not measure memory or use LeakCanary.

## Takeaways

- `androidx.core` 1.20.0 adds `View.addOn...Listener(scope, listener)` for eight `ViewTreeObserver` listener types, scoped to a `LifecycleOwner` or to a view's attachment.
- The implementation also handles the floating observer: it follows the listener into the window's observer on attach, so `remove()` works where a cached `ViewTreeObserver` throws.
- In fragments, use `viewLifecycleOwner`. Using `this` keeps the listener alive while the fragment is on the back stack.
- Check the requirements first: compileSdk 37, AGP 9.1.0+, minSdk 24.

## References

- androidx.core release notes (1.20.0 on December 16, 2026; 1.20.0-rc01 on December 2, 2026): https://developer.android.com/jetpack/androidx/releases/core
- AndroidX versions overview: https://developer.android.com/jetpack/androidx/versions
- Google Maven, `androidx.core:core:1.20.0` (POM, AAR, sources jar): https://dl.google.com/android/maven2/androidx/core/core/1.20.0/
- Google Maven, `androidx.core:core-ktx:1.20.0`: https://dl.google.com/android/maven2/androidx/core/core-ktx/1.20.0/
- `ViewTreeObserverRegistration` reference: https://developer.android.com/reference/kotlin/androidx/core/view/ViewTreeObserverRegistration
- `androidx.core.view` package summary: https://developer.android.com/reference/kotlin/androidx/core/view/package-summary
- `View.getViewTreeObserver()` reference: https://developer.android.com/reference/android/view/View#getViewTreeObserver()
- `ViewTreeObserver` reference (`isAlive`, `dispatchOnGlobalLayout`, `removeOnDrawListener`): https://developer.android.com/reference/android/view/ViewTreeObserver
- Fragment lifecycle guide (view lifecycle and `onDestroyView`): https://developer.android.com/guide/fragments/lifecycle
