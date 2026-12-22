---
title: "androidx.core 1.20: 스스로 해제되는 ViewTreeObserver 리스너"
tags: [android, androidx-core, lifecycle, memory-leaks]
english_post: /blog/androidx-core-1-20-lifecycle-scoped-viewtreeobserver-listeners/
---

`ViewTreeObserver`는 안드로이드 UI 코드에서 가장 오래된 메모리 누수 원인 중 하나다. 액티비티의 decor view처럼 내가 소유하지 않은 뷰에 `OnGlobalLayoutListener`를 붙여 놓고 해제하는 걸 잊는다. 아니면 해제는 했는데, 이미 내 리스너를 들고 있지 않은 observer 객체에서 해제를 시도한다. 그러면 리스너가 프래그먼트와 예전 뷰들을 계속 참조한 채로 계속 실행된다.

2026년 12월 16일 stable로 나온 `androidx.core` 1.20.0에 이 문제를 위한 작은 해결책이 들어갔다. `ViewTreeObserver` 리스너를 추가하고, `LifecycleOwner`가 destroy되거나 지정한 뷰가 detach될 때 자동으로 제거해 주는 `View` 확장 함수들이다. 이 글에서는 API를 설명하고, 1.20.0 소스를 읽고 구현이 어떻게 되어 있는지 따라가 본 뒤, API 24와 API 37에서 Robolectric으로 돌린 테스트 결과를 보여 준다.

## 배경: 이 리스너들은 왜 해제하기 어려운가

문제는 두 가지다.

**1. 리스너가 그것을 추가한 코드보다 오래 산다.** `requireActivity().window.decorView`를 관찰하는 프래그먼트는 액티비티 윈도우가 소유한 observer에 리스너를 등록한다. 프래그먼트가 교체되어 백 스택으로 가면 뷰는 destroy되지만, 윈도우와 리스너는 그대로 남는다. 람다가 `view`나 `this`를 캡처하고 있으면 예전 뷰 계층이 메모리에 남고, 아무도 볼 수 없는 UI를 위해 콜백이 계속 일을 한다.

**2. 내가 들고 있는 observer가 살아 있는 observer가 아닐 수 있다.** `View.getViewTreeObserver()`는 뷰가 attach되었는지에 따라 다른 객체를 돌려준다. 레퍼런스 문서에도 분명히 적혀 있다. "The returned ViewTreeObserver observer is not guaranteed to remain valid for the lifetime of this View. If the caller of this method keeps a long-lived reference to ViewTreeObserver, it should always check for the return value of ViewTreeObserver.isAlive()."

프레임워크 안에서는 이런 일이 일어난다. 윈도우에 attach되지 않은 뷰는 자기만의 "floating" observer를 만든다. 뷰가 attach되면 `View.dispatchAttachedToWindow`가 floating observer의 리스너들을 윈도우의 observer로 합치고(merge) floating observer를 죽인다(kill). (Robolectric이 쓰는 API 24와 API 37 프레임워크 jar에서 `View`의 `merge` 호출과 `ViewTreeObserver.merge` 안의 `kill()` 호출을 직접 확인했다.) floating observer를 저장해 뒀다가 나중에 거기서 `remove...Listener`를 호출하면 이런 예외가 난다.

```text
This ViewTreeObserver is not alive, call getViewTreeObserver() again
```

그리고 지금은 윈도우 observer에 들어가 있는 리스너는 영영 제거되지 않는다.

`ViewTreeObserver`에는 자체적인 lifecycle 개념이 없다. 그래서 지금까지는 `onDestroyView`에서 손으로 정리하거나, 팀마다 각자 헬퍼를 만들어 쓰는 게 보통이었다.

## androidx.core 1.20.0에서 새로 생긴 것

1.20.0-rc01 릴리스 노트(2026년 12월 2일)는 이 변경을 이렇게 설명한다. "Added View extensions such as addOnGlobalLayoutListener and addOnPreDrawListener that take a LifecycleOwner or a View as a scope and remove the ViewTreeObserver listener when the owner is destroyed or the view is detached." 1.20.0 노트에는 "Added ViewTreeObserverListeners"로 정리되어 있다.

함수들은 `androidx.core.view` 패키지에 있고, Java에서는 `ViewTreeObserverListeners` 클래스로 컴파일되는 파일에 들어 있다. 모두 16개로, 리스너 타입 8개에 각각 scope 오버로드가 2개씩 있다.

| 함수 | 리스너 타입 |
|---|---|
| `addOnGlobalLayoutListener` | `OnGlobalLayoutListener` |
| `addOnPreDrawListener` | `OnPreDrawListener` |
| `addOnDrawListener` | `OnDrawListener` |
| `addOnScrollChangedListener` | `OnScrollChangedListener` |
| `addOnGlobalFocusChangeListener` | `OnGlobalFocusChangeListener` |
| `addOnTouchModeChangeListener` | `OnTouchModeChangeListener` |
| `addOnWindowAttachListener` | `OnWindowAttachListener` |
| `addOnWindowFocusChangeListener` | `OnWindowFocusChangeListener` |

모든 함수의 모양은 같다(global layout 기준).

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

반환 타입은 새로 생긴 `fun interface ViewTreeObserverRegistration`이고, 메서드는 `remove()` 하나뿐이다. scope가 끝나기 전에 미리 관찰을 멈추고 싶을 때 쓴다. KDoc에 따르면 `remove()`는 "does nothing if the listener was already removed", 즉 이미 제거된 경우 아무 일도 하지 않는다.

KDoc 기준으로 두 scope는 동작이 다르다.

- **`LifecycleOwner` scope:** owner가 `Lifecycle.State.DESTROYED`에 도달하면 리스너가 제거된다. owner가 이미 destroy된 상태면 아무것도 추가하지 않는다. KDoc은 대표적인 사용 사례로 "a fragment listening to its activity's decor view"를 든다.
- **`View` scope:** scope 뷰가 윈도우에서 처음 detach될 때 리스너가 제거된다. 다시 attach해도 리스너는 다시 붙지 않는다. scope 뷰가 아직 attach되지 않았다면, attach된 뒤 detach될 때까지 리스너가 유지된다.

Google Maven의 1.20.0 아티팩트에서 읽은 요구 사항도 있다. AAR 메타데이터는 `minCompileSdk=37`, `minAndroidGradlePluginVersion=9.1.0`이고, 매니페스트는 `minSdkVersion="24"`다. `core` POM은 `lifecycle-runtime` 2.10.0에 의존하는데, `LifecycleOwner` 오버로드가 가능한 이유가 이것이다. 하나 더, `core-ktx` 1.20.0 소스 jar에는 Kotlin 소스가 하나도 없다. POM이 `core`에 의존할 뿐이고, 확장 함수는 `core` 자체에 들어 있다.

## 내부 구현

16개 함수는 모두 하나의 private 헬퍼 `addScopedListener`를 호출한다. scope 객체 하나와 `add`, `remove` 람다 두 개를 넘긴다. scope 클래스는 두 종류다.

- `LifecycleOwnerScope`는 `lifecycle.currentState == DESTROYED`일 때 `isEnded`를 보고하고, `onDestroy`에서 제거를 실행하는 `DefaultLifecycleObserver`를 등록한다.
- `AttachedViewScope`는 "이미 끝난" 상태가 될 수 없다. `onViewDetachedFromWindow`에서 제거를 실행하는 `View.OnAttachStateChangeListener`를 추가한다.

헬퍼는 짧고, floating observer 문제를 정면으로 해결한다.

1. scope가 이미 끝났으면 아무것도 추가하지 않고 no-op registration을 돌려준다.
2. `viewTreeObserver`를 한 번 읽어 리스너를 추가하고, 그 observer를 저장해 둔다.
3. `doOnAttach { observer = it.viewTreeObserver }`를 호출한다. 뷰가 이미 attach되어 있으면 바로 실행되고, 아니면 첫 attach 때 실행된다. 이때는 프레임워크가 이미 floating observer를 윈도우 observer로 합친 뒤다. 소스 주석의 설명은 이렇다. "A view that is not attached has a floating observer. On the first attach the framework merges it into the window's observer and kills it, so follow the listener there."
4. registration의 `remove()`는 먼저 nullable 필드 `pendingRemove`를 비워서 제거가 최대 한 번만 일어나게 한다. 그다음 scope 쪽 observer를 취소하고, 저장해 둔 observer에 `remove` 람다를 호출한다. 저장된 observer가 살아 있지 않으면 대신 뷰의 현재 `viewTreeObserver`를 쓴다. 주석에 따르면, 뷰가 attach되는 도중(merge는 끝났지만 위의 attach 콜백은 아직 실행되기 전)에 호출되는 경우를 위한 처리다.

저장해 둔 observer는 반대 방향에서도 중요하다. 이미 attach된 뷰라면 헬퍼는 윈도우 observer를 들고 있다. 그래서 뷰가 detach되어 `getViewTreeObserver()`가 새 floating observer를 돌려주기 시작한 뒤에도 리스너를 제거할 수 있다.

## 코드: 프래그먼트 세 개와 테스트 네 개

사용한 버전: `androidx.core:core-ktx:1.20.0`, `androidx.fragment:fragment-ktx:1.9.2`, Android Gradle Plugin 9.5.3(내장 Kotlin 지원 사용), Gradle 9.9.4, compileSdk 37.2, Robolectric 4.18.1, OpenJDK 21. 모듈의 `app/build.gradle.kts`는 다음과 같다.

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

app 모듈에는 프래그먼트가 두 개 있다. `LeakyFragment`는 예전 방식이고, `ScopedFragment`는 `viewLifecycleOwner`와 함께 새 API를 쓴다.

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

`MainActivity`는 `FragmentActivity`이고, `R.id.container`(`res/values/ids.xml`에 선언) id를 가진 `FrameLayout`을 content로 설정한다. 테스트는 Robolectric으로 API 24와 API 37에서 돌린다. 호출 횟수를 결정적으로 만들기 위해 실제 프레임을 기다리지 않는다. 각 "layout pass"는 `ViewTreeObserver.dispatchOnGlobalLayout()`을 직접 호출하는 것이다. 레퍼런스 문서에도 이 public 메서드는 "can be called manually"라고 되어 있다. 테스트 파일에는 흔한 실수를 하는 세 번째 프래그먼트도 있다. scope로 `viewLifecycleOwner` 대신 프래그먼트 자신(`this`)을 넘긴다.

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

`gradle :app:testDebugUnitTest -i`의 출력이다(API 37 기준, API 24에서도 같은 값이 나왔다). 테스트 이름이 적힌 `#` 줄은 내가 추가했다.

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

숫자가 보여 주는 것:

- **`fragmentOnBackStack`:** 세 프래그먼트 모두 백 스택에 있고 `view == null`이다. 그런데도 layout pass 두 번이 `LeakyFragment`(1 → 3)와 `WrongOwnerFragment`(1 → 3)에 도달했다. 프래그먼트 인스턴스는 아직 `CREATED` 상태라서, `this`를 scope로 쓰면 scope가 끝나지 않은 것이다. `ScopedFragment`만 1에서 멈췄다. 뷰 lifecycle이 `DESTROYED`에 도달했기 때문이다. 프래그먼트 lifecycle 가이드도 이 순서를 설명한다. 뷰가 detach된 뒤 "the fragment's view Lifecycle is moved into the DESTROYED state and emits the ON_DESTROY event to its observers"가 일어나고, 그다음에 `onDestroyView()`가 호출된다.
- **`floatingObserver`:** attach 전에 저장한 observer는 죽어 있고(`isAlive=false`), 자식 뷰는 이제 decor view의 observer를 쓴다. 죽은 참조로 제거를 시도하면 예외가 나고, 예전 방식 리스너는 다음 layout pass에서 또 실행된다. 들고 있던 참조로는 더 이상 제거할 수 없는 리스너가 된 것이다. 새 registration도 같은 시점, 즉 attach 전에 만들었지만 `remove()`가 제대로 동작했다. 두 번째 `remove()`는 아무 일도 하지 않았다.
- **`viewScope`:** 한 번 호출된 뒤, `banner`가 detach된 후에는 호출되지 않았고, 다시 attach된 후에도 호출되지 않았다.
- **`destroyedOwner`:** 이미 `DESTROYED`인 owner에는 리스너가 아예 추가되지 않는다.

`assembleDebug`로 debug APK도 빌드했다. 실기기나 에뮬레이터에서는 아무것도 실행하지 않았다.

## 트레이드오프와 한계

- **owner를 제대로 고르자.** 프래그먼트에서 원하는 scope는 거의 항상 `viewLifecycleOwner`다. `this`를 넘겨도 컴파일은 잘 되지만, 테스트에서 봤듯이 프래그먼트가 백 스택에 있는 동안은 여전히 누수다. 액티비티에서는 `this`로 충분하다. 액티비티와 그 윈도우는 함께 사라지기 때문이다.
- **메인 스레드 전용.** 모든 함수와 `ViewTreeObserverRegistration.remove()`에 `@MainThread`가 붙어 있다. 백그라운드 코루틴이 아니라 UI 코드에서 호출하자.
- **draw 리스너는 조심해야 한다.** `ViewTreeObserver.removeOnDrawListener`는 `onDraw()` 안에서 호출할 수 없다. `addOnDrawListener`의 KDoc도 경고한다. "Do not destroy [scope] or call [ViewTreeObserverRegistration.remove] from that callback."
- **`View` scope는 일회성이다.** scope 뷰가 detach됐다가 다시 attach될 수 있다면(`RecyclerView` 아이템, 부모를 옮겨 다니는 뷰), 첫 detach 이후 리스너는 사라진다. `LifecycleOwner` scope를 쓰거나, attach 로직에서 리스너를 다시 추가하자.
- **`OnPreDrawListener`는 여전히 반환값이 필요하다.** "다음 draw 전에 한 번만 실행"이 목적이라면, 이전부터 `androidx.core`에 있던 `doOnPreDraw`와 `OneShotPreDrawListener`가 더 간단하다.
- **업그레이드에는 비용이 있다.** `core` 1.20.0은 compileSdk 37과 AGP 9.1.0 이상을 요구한다. 프로젝트가 아직 거기까지 못 갔다면, 같은 규칙(`ON_DESTROY`에서 제거, attach 후 observer 다시 읽기, `isAlive` 확인)을 따르는 작은 private 헬퍼로 버티는 것도 괜찮은 방법이다.
- **Robolectric은 실기기가 아니다.** 테스트는 Robolectric의 API 24, API 37 이미지에 들어 있는 실제 프레임워크 `View`, `ViewTreeObserver` 코드를 실행하지만, layout pass는 손으로 발생시켰고 메모리 측정이나 LeakCanary는 사용하지 않았다.

## 정리

- `androidx.core` 1.20.0은 `ViewTreeObserver` 리스너 타입 8개에 대해 `View.addOn...Listener(scope, listener)`를 추가했다. scope는 `LifecycleOwner` 또는 뷰의 attach 상태다.
- 구현은 floating observer 문제도 처리한다. attach 시점에 리스너를 따라 윈도우 observer로 옮겨 가기 때문에, 캐시해 둔 `ViewTreeObserver`가 예외를 던지는 상황에서도 `remove()`가 동작한다.
- 프래그먼트에서는 `viewLifecycleOwner`를 쓰자. `this`를 쓰면 프래그먼트가 백 스택에 있는 동안 리스너가 살아 있다.
- 먼저 요구 사항을 확인하자: compileSdk 37, AGP 9.1.0+, minSdk 24.

## 참고 자료

- androidx.core 릴리스 노트(1.20.0: 2026년 12월 16일, 1.20.0-rc01: 2026년 12월 2일): https://developer.android.com/jetpack/androidx/releases/core
- AndroidX 버전 개요: https://developer.android.com/jetpack/androidx/versions
- Google Maven, `androidx.core:core:1.20.0`(POM, AAR, 소스 jar): https://dl.google.com/android/maven2/androidx/core/core/1.20.0/
- Google Maven, `androidx.core:core-ktx:1.20.0`: https://dl.google.com/android/maven2/androidx/core/core-ktx/1.20.0/
- `ViewTreeObserverRegistration` 레퍼런스: https://developer.android.com/reference/kotlin/androidx/core/view/ViewTreeObserverRegistration
- `androidx.core.view` 패키지 요약: https://developer.android.com/reference/kotlin/androidx/core/view/package-summary
- `View.getViewTreeObserver()` 레퍼런스: https://developer.android.com/reference/android/view/View#getViewTreeObserver()
- `ViewTreeObserver` 레퍼런스(`isAlive`, `dispatchOnGlobalLayout`, `removeOnDrawListener`): https://developer.android.com/reference/android/view/ViewTreeObserver
- 프래그먼트 lifecycle 가이드(뷰 lifecycle과 `onDestroyView`): https://developer.android.com/guide/fragments/lifecycle
