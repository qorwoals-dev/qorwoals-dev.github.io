---
title: "Lifecycle 2.12가 SavedStateHandle을 SavedStateContainer 위로 다시 짰다: 깨지는 것, 고쳐진 것, 그리고 복원 구멍 하나"
tags: [android, jetpack, lifecycle, viewmodel]
english_post: /blog/lifecycle-2-12-savedstatehandle-savedstatecontainer-migration/
---

`SavedStateHandle`은 대부분의 안드로이드 앱이 쓰지만 깊이 생각해 보는 사람은 드문 API다. 현재 RC 단계인 Lifecycle 2.12는 이 클래스의 내부를 새로 짰다. 이제 키 하나하나가 `androidx.savedstate` 1.6에 새로 생긴 `SavedStateContainer` 안의 객체다. 릴리스 노트는 사용자 입장에서 보이는 변화를 한 문장으로 정리한다. 같은 키에 `getStateFlow`와 `getLiveData`를 함께 쓰면 이제 예외가 난다. 업그레이드하자마자 앱을 죽일 가능성이 가장 큰 변경이 이것이다. 마이그레이션이 절반쯤 된 ViewModel이 딱 이렇게 쓰고 있기 때문이다.

같은 Robolectric 테스트를 lifecycle 2.11.1(현재 stable)과 2.12.0-rc01에 각각 돌려서 실제로 무엇이 달라지는지 확인했다. 새 예외 말고도 동기화 버그 하나와 `SparseArray` 크래시 하나가 고쳐졌고, 저장 형식은 몇 배로 커졌다. 그리고 구멍이 하나 있었다. 핸들의 컨테이너에 직접 넣은 `SavedStateValue`는 프로세스가 죽었다 살아나면 복원되지 않는다.

## 배경: 무엇이 언제 바뀌었나

관련된 릴리스 노트 항목은 다음과 같다.

- **savedstate 1.6.0-alpha05 (2026년 10월 21일)**: `SavedStateContainer`가 "SaveableStateRegistry, SavedStateHandle, SavedStateRegistry의 공통 구현 기반"으로 도입됐다. `SavedStateRegistry`에는 `asContainer()`와 `getOrCreateContainer()`가 추가됐다.
- **lifecycle 2.12.0-alpha05 (같은 날)**: `SavedStateHandle`에 `asContainer()`, `getOrCreateContainer()`, `getOrCreateSavedStateHandle()`이 생겼다. `getStateFlow`와 `getLiveData`를 함께 쓰면 "IllegalArgumentException을 던진다"는 문장도 이때 들어갔다.
- **alpha07 (2026년 12월 2일)**: 컨테이너 접근자 이름이 `get`, `set`, `getOrPut`, `remove`로 바뀌었다.
- **lifecycle 2.12.0-rc01 / savedstate 1.6.0-rc01 (2026년 12월 16일)**: "SavedStateHandle에 SparseArray 값을 저장할 때 발생하던 IllegalArgumentException"이 고쳐졌다. Google Maven의 `lifecycle-viewmodel-savedstate-android-2.12.0-rc01.aar`는 `Last-Modified: Wed, 16 Dec 2026 17:11:22 GMT`이다.

현재 stable은 Lifecycle 2.11.1(2026년 11월 18일)이다. rc01 소스 jar의 `SavedStateHandle.kt`, `SavedStateHandle.android.kt`, `SavedStateHandleImpl.kt`, `SavedStateContainer.kt`를 `androidx-main`과 diff해 보니 모두 같았다. 따라서 아래 내용은 RC 이후로도 바뀌지 않았다.

## 이제는 어떻게 동작하나

`SavedStateContainer`는 `String` 키를 `SavedStateValue<T>` 객체에 대응시키는 맵이다. `SavedStateValue`는 작은 인터페이스로, `SavedStateProvider`이자 `SavedStateRestorer`이고 `value`를 노출한다. 컨테이너의 `saveState()`는 등록된 값마다 `SavedState`를 받아서 키별로 중첩해 담는다. `restoreState()`는 들어온 상태를 내부의 "unconsumed" 맵에 넣어 두고 각 값에 넘겨준다. 어떤 값이 나중에 등록되면 그때 `put()`이 unconsumed 맵에서 꺼내 복원해 준다. 아무도 등록하지 않은 키의 상태도 버리지 않고 다음 저장 때 다시 저장한다.

2.11.1의 `SavedStateHandle`은 맵을 네 개 따로 들고 있었다. 일반 값(`regular`), 읽기 전용 `flows`, `mutableFlows`, `liveDatas`다. `set()`을 하면 새 값을 그중 존재하는 곳에 모두 뿌렸다. 2.12에서는 키 하나가 정확히 하나의 `SavedStateValue`를 가지고, 그 객체의 타입이 곧 그 키에 접근하는 방식이다. 내부 구현은 일반 `set`/`get`용 `SimpleSavedStateValue`, `getStateFlow`와 `getMutableStateFlow`가 함께 쓰는 `StateFlowSavedStateValue`, `getLiveData`용 `LiveDataSavedStateValue`, `setSavedStateProvider`용 `SavedStateProviderSavedStateValue`로 나뉜다.

소스를 보면 세 가지 결과가 따라 나온다.

1. **키마다 주인은 하나다.** `StateFlowSavedStateValue`가 차지한 키는 `LiveDataSavedStateValue`가 될 수 없다. `getLiveData`는 `require(existing !is StateFlowSavedStateValue<*>)`로 검사하고, `getStateFlow`와 `getMutableStateFlow`는 반대 방향을 검사한다. 2.11.1에서는 `getMutableStateFlow`와 `getLiveData` 사이에만 상호 배제가 있었다.
2. **저장 형식이 바뀌었다.** 각 값이 자기 자신을 별도의 `SavedState`(안드로이드에서는 `Bundle`)로 저장한다. 그 안에는 `androidx.lifecycle.savedstate.value` 키 하나가 있고, 값은 원소 하나짜리 `ArrayList`다. 소스 주석에 따르면 이 리스트 래퍼는 `SparseArray`가 `bundleOf`를 통과하게 하려고 넣은 것이다.
3. **복원은 즉시 일어난다.** `SavedStateHandle.createHandle`은 복원된 `Bundle`을 맵으로 바꾸고, 모든 항목을 그 자리에서 `SimpleSavedStateValue`로 감싼다. 컨테이너의 unconsumed 맵은 거치지 않는다. 마지막 발견에서 이 점이 중요해진다.

## 테스트 프로젝트

| 구성 요소 | 버전 |
|---|---|
| `androidx.lifecycle:lifecycle-viewmodel-savedstate`, `lifecycle-livedata` | 2.11.1과 2.12.0-rc01 (한 가지 확인에는 2.12.0-alpha07도) |
| `androidx.savedstate:savedstate` (해석 결과) | lifecycle 2.11.1에서는 1.4.0, 2.12.0-rc01에서는 1.6.0-rc01 |
| `androidx.activity:activity-ktx` | 1.13.1 |
| AGP / 내장 Kotlin Gradle 플러그인 | 9.5.3 / 2.2.10 |
| Gradle | 9.9.4 |
| compileSdk / Robolectric SDK | 37.2 / 37 |
| Robolectric | 4.18.1 |
| JDK | OpenJDK 21.0.13 |

앱 모듈 하나짜리 프로젝트다. lifecycle 버전은 Gradle 프로퍼티로 고르고, `!!`로 strict 고정해서 전이 의존성이 버전을 바꾸지 못하게 했다. 2.12에만 있는 API를 쓰는 테스트는 별도 소스 디렉터리에 두고, 2.12일 때만 추가한다. 매니페스트에는 액티비티 `HostActivity` 하나만 선언했다. 모듈 빌드 파일은 다음과 같다.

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

이야기의 중심은 두 ViewModel이다. `MixedSearchViewModel`은 마이그레이션이 절반쯤 된 화면에서 흔히 보이는 모양이다. 같은 키를 두고 예전 View 기반 화면은 LiveData를 관찰하고, 새 Compose 화면은 StateFlow를 수집한다. `SearchViewModel`은 내가 대신 쓰겠다고 권하는 모양이다.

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

프로세스 종료는 헬퍼로 흉내 냈다. 액티비티 상태를 저장해서 `Parcel`에 쓰고, 다시 읽어서 그 결과로 새 액티비티를 띄운다. 두 번째 액티비티는 새 `ViewModelStore`를 가지므로, 프로세스가 죽은 뒤처럼 ViewModel이 저장된 상태로부터 다시 만들어진다.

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

버전마다 `gradle clean :app:testDebugUnitTest :app:assembleDebug -Plifecycle=<version>`을 실행했다. 두 빌드 모두 성공했고, 테스트는 2.11.1에서 8개, 2.12.0-rc01에서 12개였으며 실패는 없었다. 같은 코드를 두 버전에서 돌리려고 테스트는 assert 대신 결과를 출력하게 했다. 아래는 Gradle 콘솔에서 그대로 복사한 2.11.1 출력이다.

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

같은 테스트를 2.12.0-rc01에서 돌린 결과다.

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

## 실행 결과가 보여 주는 것

**LiveData와 StateFlow를 섞으면 이제 ViewModel을 만드는 순간 실패한다.** 2.11.1에서는 `MixedSearchViewModel`이 동작하고, 핸들만으로 한 테스트도 순서와 상관없이 동작한다. LiveData로 쓴 값은 StateFlow에도 나타난다. 2.12.0-rc01에서는 두 순서 모두 두 번째 접근자를 부르는 순간, 즉 ViewModel 생성자 안에서 `IllegalArgumentException`이 난다. `getStateFlow`를 불렀어도 에러 메시지에는 `getMutableStateFlow`만 나온다. KDoc도 조금 어긋난다. `getStateFlow` 문서에는 이 제약이 없고, `getMutableStateFlow` 문서는 섞어 쓰면 "`IllegalStateException`이 발생한다"고 적혀 있다. 코드는 `require`를 쓰므로 실제로 나오는 것은 `IllegalArgumentException`이다. ViewModel 생성 주변에서 예외를 타입으로 잡고 있다면 코드가 실제로 던지는 타입으로 잡아야 한다.

해결책이 `SearchViewModel`이다. 키의 주인은 `MutableStateFlow`이고, LiveData를 쓰는 쪽은 `asLiveData()`(`lifecycle-livedata`)로 받고, 쓰기는 함수 하나를 거친다. 이 구조는 두 버전 모두에서 프로세스 종료를 견뎠다(`restored query=coroutines`).

**`getStateFlow`와 `getMutableStateFlow`가 이제 값을 공유한다.** 2.11.1에서 `getStateFlow`를 먼저, `getMutableStateFlow`를 나중에 부르면 둘은 서로 다른 flow다. mutable 쪽에 쓴 값은 핸들에는 반영되지만 읽기 전용 flow에는 오지 않는다(`readOnly.value=`가 비어 있다). 2.12.0-rc01에서는 둘 다 같은 `StateFlowSavedStateValue`를 보는 창이라서 읽기 전용 flow에도 `kotlin`이 보인다. 조용히 숨어 있던 버그가 없어진 것이다.

**`SparseArray`가 이제 저장을 통과한다.** 두 버전 모두 `SavedStateHandle.set`은 `SparseArray`를 받는다. 허용 타입 목록에 들어 있기 때문이다. 그런데 2.11.1에서는 실패가 나중에, 액티비티가 상태를 저장할 때 온다. `bundleOf`가 `Illegal value type android.util.SparseArray for key "pins"`를 던진다. `set` 호출은 `runCatching` 바깥에서 실행되므로 그 자체는 성공한 것이다. 실제 앱이라면 `onSaveInstanceState` 중에 이 예외가 났을 것이다. 2.12.0-alpha07도 돌려 봤는데, 같은 식으로 실패하면서 래퍼 키 이름을 댄다. `Illegal value type android.util.SparseArray for key "androidx.lifecycle.savedstate.value"`. rc01은 저장도 복원도 해낸다(`Point(1, 2)`).

**저장된 상태가 커졌다.** `Int` 키 20개를 넣었을 때 핸들의 `Bundle`은 `Parcel`에서 2.11.1 기준 416바이트, 2.12.0-rc01 기준 2,576바이트였다. 키 하나당 약 108바이트가 늘었다. `ArrayList` 래퍼가 들어가기 전인 alpha07은 2,336바이트였다. 이제 키마다 중첩 `Bundle`과 35자짜리 래퍼 키가 따라붙는다. 이 숫자는 기기가 아니라 Robolectric의 `Parcel`에서 잰 것이다. 래퍼가 기기에서도 같은 문자열과 컨테이너를 더하므로 비슷한 범위일 거라고 예상하지만, 기기에서 재 보지는 않았다. 키가 몇 개 안 되는 핸들이라면 상관없다. 작은 값을 수십 개 넣는 핸들이라면 바인더 트랜잭션 버퍼 한도(`TransactionTooLargeException` 문서 기준 "currently 1MB")에 더 빨리 다가간다.

복원 코드를 읽어 보면 래퍼 키가 없는 값은 그대로 통과한다. 그러니 기본 상태로 쓰이는 내비게이션 인자 같은 평평한 `Bundle`이나 2.11이 저장한 상태도 복원될 것이다. 이건 소스를 읽고 내린 판단이고, 두 경우 모두 테스트하지는 않았다.

## 컨테이너: 중첩 핸들은 잘 되고, 커스텀 값은 조심해야 한다

새 API로 ViewModel의 상태를 네임스페이스별로 나눌 수 있다. 2.12 전용 테스트 파일은 다음과 같다.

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

`getOrCreateSavedStateHandle("address")`와 `("payment")`는 각자 키 공간을 따로 가진 완전한 `SavedStateHandle`을 돌려준다. 둘 다 `zip` 키를 가질 수 있고, 둘 다 프로세스 종료 후 돌아왔다. 루트 핸들에는 컨테이너 키 두 개만 보인다. 서로 독립적인 부분들이 각자 핸들을 원하는 화면을 조립할 때 쓸모가 있다. 예전에는 키에 접두사를 손으로 붙여야 했다.

구멍은 직접 만든 `SavedStateValue`에 있다. `handle.asContainer().getOrPut("taps")`로 `Counter`를 등록해 3으로 만든 뒤 프로세스를 죽였다. 그러고 나면 앞에서 말한 즉시 복원 때문에 컨테이너에는 원시 `Bundle[{n=3}]`를 감싼 `SimpleSavedStateValue`가 들어 있다. `getOrPut`은 이 기존 객체를 그대로 돌려주고, 호출 지점에서 `Counter`로 캐스팅하다가 `ClassCastException`이 난다. `getOrPut` 대신 `set`을 쓰면 자리표시자가 교체되면서 저장된 3이 조용히 사라진다. `getOrCreateContainer`에는 이런 자리표시자를 자식 컨테이너로 되돌리는 특별한 코드가 있지만, 임의의 값에는 그런 처리가 없다.

같은 `Counter`를 `SavedStateRegistry.asContainer()`에 넣으면 제대로 된다(`taps=3`). 레지스트리는 unconsumed 맵을 거쳐 복원하기 때문이다. ViewModel 안에서는 위의 `savedStateValue` 헬퍼로 이 구멍을 피할 수 있다. 핸들에서 원시 상태를 읽어 새 인스턴스를 복원하고, 그 인스턴스로 자리표시자를 바꿔 끼운다. 나는 이걸 의도된 동작이 아니라 RC에 남은 구멍으로 본다. 핸들 컨테이너의 커스텀 값이 레지스트리 컨테이너와 다르게 동작한다는 말은 KDoc 어디에도 없다. 이슈로 올리지는 않았다.

## 트레이드오프와 마이그레이션 조언

아래는 위 실행 결과를 바탕으로 한 내 의견이다.

- **업그레이드 전에 `getLiveData`와 `getStateFlow`/`getMutableStateFlow`를 함께 쓰는 키를 찾아보자.** 크래시는 ViewModel을 만들 때 나므로, 그런 화면은 처음 여는 순간 죽는다. ViewModel마다 `SavedStateHandle()`로 생성만 해 보는 단위 테스트로도 잡을 수 있다.
- **StateFlow를 주인으로 삼고** LiveData는 `asLiveData()`로 파생하자. 그 반대가 아니다. 대부분의 코드베이스가 가는 방향과도 맞고, 2.11과 2.12에서 똑같이 동작한다.
- 2.12로 올린 뒤에는 복합 화면에서 **키 접두사 대신 중첩 핸들을 쓰자.**
- 복원 경로가 바뀌기 전까지는 **핸들 컨테이너에 넣는 커스텀 `SavedStateValue`를 조심하자.** 레지스트리 컨테이너에 등록하거나 위 같은 헬퍼를 쓰고, 프로세스 종료 경로를 꼭 테스트하자.
- 작은 값을 많이 저장한다면 **저장 상태 크기를 지켜보자.** `Parcelable`이나 직렬화 객체 하나는 래퍼 하나 값이지만, 원시 값 스무 개는 래퍼 스무 개 값이다.
- **RC다.** 모두 rc01 결과다. 2.12.0이 나오면 같은 매트릭스를 다시 돌려 보자.

한계: 모든 실행은 기기나 에뮬레이터가 아니라 JVM 위의 Robolectric에서 했다. Parcel 크기도 Robolectric 기준이다.

## 정리

- Lifecycle 2.12.0-rc01(2026년 12월 16일)은 `SavedStateHandle`의 각 키를 `SavedStateContainer`(savedstate 1.6.0-rc01) 안의 `SavedStateValue` 하나로 저장한다.
- 한 키에 `getLiveData`와 `getStateFlow`를 함께 쓰면 이제 순서와 상관없이 `IllegalArgumentException`이 난다. 2.11.1에서는 됐다. 키의 주인을 `getMutableStateFlow`로 두고 LiveData는 거기서 파생하자.
- 덤으로 고쳐진 것: `getStateFlow`와 `getMutableStateFlow`가 값 하나를 공유하고, `SparseArray` 값이 저장 시점에 더는 크래시를 내지 않는다(2.11.1에서는 냈다).
- 값마다 래퍼 `Bundle` 안에 저장된다. 내 측정에서는 int 20개가 Parcel 기준 416바이트에서 2,576바이트로 늘었다.
- `getOrCreateSavedStateHandle()`로 상태를 깔끔하게 중첩할 수 있다. 다만 `handle.asContainer()`에 넣은 커스텀 `SavedStateValue`는 우회책 없이는 프로세스 종료 후 복원되지 않는다.

## 참고 자료

- Lifecycle release notes (2.12.0-rc01, alpha07, alpha05; 2.11.1): https://developer.android.com/jetpack/androidx/releases/lifecycle
- SavedState release notes (1.6.0-rc01, alpha07, alpha05): https://developer.android.com/jetpack/androidx/releases/savedstate
- `SavedStateHandle` reference: https://developer.android.com/reference/kotlin/androidx/lifecycle/SavedStateHandle
- `SavedStateContainer` reference: https://developer.android.com/reference/kotlin/androidx/savedstate/SavedStateContainer
- `SavedStateValue` reference: https://developer.android.com/reference/kotlin/androidx/savedstate/SavedStateValue
- `SavedStateHandle.kt` (공통 KDoc): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/SavedStateHandle.kt
- `SavedStateHandle.android.kt` (상호 배제 검사, `createHandle`): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/androidMain/kotlin/androidx/lifecycle/SavedStateHandle.android.kt
- `SavedStateHandleImpl.kt` (컨테이너 기반 구현): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/lifecycle/lifecycle-viewmodel-savedstate/src/commonMain/kotlin/androidx/lifecycle/internal/SavedStateHandleImpl.kt
- `SavedStateContainer.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/savedstate/savedstate/src/commonMain/kotlin/androidx/savedstate/SavedStateContainer.kt
- `TransactionTooLargeException` reference (바인더 버퍼 크기): https://developer.android.com/reference/android/os/TransactionTooLargeException
