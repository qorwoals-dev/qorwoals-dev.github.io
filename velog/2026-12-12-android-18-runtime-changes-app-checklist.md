---
title: "Android 18 Beta 1 런타임 변경 사항: 앱·SDK 개발자를 위한 점검 목록"
tags: [android, android-18, art, kotlin]
english_post: /blog/android-18-runtime-changes-app-checklist/
---

Android 릴리스 노트는 보통 새로 쓸 수 있는 API 소개가 대부분이다. 그런데 Android 18 Beta 1 발표의 런타임 섹션은 성격이 다르다. ART와 메인 스레드 `MessageQueue` 내부의 변경 네 가지를 다루는데, 개발자가 opt-in 하는 기능이 아니다. 그중 두 가지는 `targetSdkVersion`과 상관없이 Android 18 기기에서 도는 모든 앱에 적용된다. 하나는 API 레벨 38을 타깃하는 순간부터 적용된다. 새로 호출할 API는 하나도 없다. 이미 배포된 코드의 동작이 바뀔 뿐이다.

이 글은 네 가지 변경을 점검 목록 형태로 정리한다. 항목마다 무엇이 바뀌었는지, 어떤 코드가 위험한지, 그런 코드를 어떻게 찾는지, 무엇으로 바꾸면 되는지를 다룬다. Kotlin 예제는 Android 17 프레임워크 클래스를 대상으로 Kotlin 2.3.21과 2.5.0에서 컴파일을 확인했다. Android 18 실기기에서는 돌려 보지 않았다. 기기 쪽 절차는 직접 검증한 내용이 아니라 공식 문서에 나온 방법이라고 보면 된다.

## 배경: 이 변경들은 어디서 나왔나

구글은 2026년 12월 4일 [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18)을 공개했다(빌드 DP21.261120.004, API 레벨 38). Beta 1부터 2주 간격의 베타 주기가 시작됐고, 구글은 2월을 Platform Stability 목표로 잡고 있다. 그 시점에 SDK·NDK API가 확정되고 앱에 영향을 주는 동작도 대부분 확정된다. 그러니 동작이 아직 바뀔 수 있고 버그 리포트가 반영될 여지가 있는 기간은 두 달 남짓이다.

프리뷰 SDK로 빌드할 때는 [Android 18 SDK 설정 문서](https://developer.android.com/about/versions/18/setup-sdk)에 나온 프리뷰 식별자를 쓴다.

```kotlin
android {
    compileSdkPreview = "Dev"
    defaultConfig {
        // Only when you're ready to opt in to target-38 behavior changes
        targetSdkPreview = "Dev"
    }
}
```

모든 앱에 적용되는 변경을 확인하는 데는 `targetSdkPreview`가 필요 없다. 지금 배포 중인 APK를 Android 18 Beta 1 기기나 에뮬레이터에 설치하기만 하면 된다.

| 변경 | 영향 범위 | 흔한 증상 |
|---|---|---|
| 모든 앱에 lock-free `MessageQueue` 적용 | Android 18의 모든 앱(타깃 무관) | `mMessages` 리플렉션 결과가 `null` |
| ART의 sealed 클래스 검증 | 클래스를 특이한 방식으로 로드·생성하는 앱 | 클래스 로드 시 `VerifyError` |
| value-based 클래스에 `synchronized` 금지 | Android 18에서 실행되면서 **동시에** Android 18을 타깃하는 앱 | `java.lang.Integer is not an identity class` 같은 예외 |
| 시간 기반 GC 트리거 기본 활성화 | Android 18의 모든 앱 | `Runtime.totalMemory()` 값이 달라짐 |

## 1. 이제 모든 앱의 MessageQueue가 lock-free다

### 무엇이 바뀌었나

Android 17은 API 37 이상을 타깃하는 앱에 새 `MessageQueue` 구현을 도입했다. [2026년 2월의 기술 해설 글](https://android-developers.googleblog.com/2026/02/under-hood-android-17s-lock-free.html)에서는 이 구현을 DeliQueue라고 부른다. 메시지를 넣는 쪽은 lock-free Treiber 스택에 push하고, Looper 스레드가 이를 자기만 소유한 min-heap으로 옮긴다. 이전 구현은 모니터 락 하나로 큐를 보호했기 때문에, 우선순위가 낮은 백그라운드 스레드가 메시지를 post하는 동안 UI 스레드가 막힐 수 있었다.

Android 18 Beta 1에서는 레거시 구현이 아예 제거됐다. 이제 `android.os.MessageQueue`는 `targetSdkVersion`과 상관없이 모든 앱에서 lock-free로 동작한다. 블로그는 Android 17 내부 베타 트레이스에서 나온 수치를 다시 인용한다. 메인 스레드가 락 경합에 쓰는 시간이 15% 줄었고, 앱의 프레임 누락이 4% 줄었고, 앱 시작부터 첫 프레임까지 걸리는 시간의 95번째 백분위가 9.1% 줄었다.

### 무엇이 깨지나

`MessageQueue`의 private 필드를 리플렉션으로 읽는 코드다. [MessageQueue 동작 변경 가이드](https://developer.android.com/about/versions/17/changes/messagequeue)는 `mMessages`를 대표 예로 든다. 바이너리 호환성 때문에 필드 자체는 남아 있지만, 큐에 메시지가 있어도 값은 항상 `null`이다. Android 17에서는 API 37을 타깃하는 앱만 영향을 받았다. Android 18에서는 아직 API 33을 타깃하는 앱이나 다른 앱에 포함된 SDK도 영향을 받는다.

흔히 문제가 되는 건 직접 만든 메인 스레드 watchdog, "큐 길이" 지표, 프레임 모니터, 오래된 테스트 유틸리티다. 전형적인 패턴은 이렇다.

```kotlin
// Unsupported: returns null on Android 18, so this "monitor" silently reports an empty queue.
val field = MessageQueue::class.java.getDeclaredField("mMessages").apply { isAccessible = true }
val head = field.get(Looper.getMainLooper().queue) as Message?
```

코드베이스와 의존성 전체에서 `mMessages`, `MessageQueue`에 대한 `getDeclaredField`, `Message.next`를 검색해 보자. SDK 안에 숨어 있는 경우도 있다.

### 대신 무엇을 쓰나

블로그는 공개 API인 `Looper` 로깅이나 `ProfilingManager`를 쓰라고 안내한다. `Looper.setMessageLogging(Printer)`는 공개 API다. 프레임워크 소스를 보면 Looper는 메시지를 처리하기 전에 `>>>>> Dispatching to`로 시작하는 줄을, 처리한 뒤에 `<<<<< Finished to`로 시작하는 줄을 출력한다. 메인 스레드 메시지 하나하나에 걸린 시간을 재기에는 이것으로 충분하다.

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

큐에서 정말 알고 싶었던 게 "메인 스레드가 한가한가"였다면, `MessageQueue`에 이를 위한 공개 API가 있다.

```kotlin
fun mainQueueLooksIdle(): Boolean = Looper.getMainLooper().queue.isIdle

fun runWhenMainThreadIdle(block: () -> Unit) {
    Looper.getMainLooper().queue.addIdleHandler {
        block()
        false // one-shot: remove this IdleHandler after it runs
    }
}
```

`Printer` 방식에는 비용이 있다.

- **Looper 하나에 Printer 하나.** `setMessageLogging`은 이전 Printer를 덮어쓴다. 라이브러리가 이미 Printer를 설치했다면 내가 그걸 덮어쓰거나, 라이브러리가 내 것을 덮어쓴다.
- **메시지마다 문자열 생성.** Printer가 설정되면 Looper는 dispatch할 때마다 `msg.target`, `msg.callback`, `msg.what`으로 로그 문자열을 만든다. 디버그나 사내 빌드에서는 문제없다. 전체 사용자에게 배포하기 전에는 비용을 측정하거나, 일부 세션에서만 샘플링해 켜는 편이 좋다.
- **큐 길이는 알 수 없다.** 대기 중인 메시지 수를 알려 주는 공개 API는 없다. 대시보드에 큐 길이를 그리고 있었다면, 그 지표를 대체할 공식 수단은 없다.

프로덕션 진단에는 [ProfilingManager](https://developer.android.com/topic/performance/tracing/profiling-manager/overview)로 실사용자 기기에서 시스템 트레이스를 수집할 수 있다. Android 17 해설 글에는 Perfetto에서 `monitor contention` 슬라이스를 찾는 방법이 나온다. (이 블로그에서도 앞서 [ProfilingManager 힙 덤프](/blog/profilingmanager-heap-dumps-memory-leaks/)를 다뤘다.)

### 테스트

동작 변경 가이드는 **Espresso 3.7.0 이상**과 **Robolectric 4.17 이상**을 요구한다. Espresso 3.7.0부터는 내부 구현 대신 `TestLooperManager`를 쓴다. 아직 `@LooperMode(LEGACY)`를 쓰고 있다면 `@LooperMode(PAUSED)`로 옮겨야 한다. 오늘 기준으로 Google Maven의 Espresso 최신 안정판은 3.7.0이고, Maven Central의 Robolectric 최신 안정판은 4.18.1이다.

## 2. 이제 ART가 sealed 계층을 검증한다

### 무엇이 바뀌었나

Java 17의 `sealed` 클래스 정보는 클래스 파일의 `PermittedSubclasses` 속성에 기록된다. 블로그에 따르면 `javac`와 D8/R8은 원래 컴파일 시점에 sealed 계층을 검증했고, minSdk 34 이상일 때 permitted subclass 메타데이터를 DEX에 기록했다. 다만 ART가 런타임에 이를 강제하지는 않았다. Android 18부터는 강제한다. ART는 클래스나 인터페이스를 로드할 때 다음을 확인한다.

- `sealed` 클래스가 `final`이 아닐 것
- sealed 타입을 직접 상속·구현하는 타입이 모두 permitted subclasses 목록에 있을 것
- sealed 상위 타입과 permitted 하위 타입이 같은 `ClassLoader`로 정의될 것
- sealed 상위 타입과 다른 패키지에 있는 하위 타입은 `public`일 것

검사를 통과하지 못한 클래스는 `VerifyError`로 거부된다. 블로그는 이 변경을 `targetSdkVersion`과 연결하지 않는다.

### Kotlin 개발자도 신경 써야 하는 이유

Java `sealed` 클래스에만 해당하는 이야기로 생각하기 쉽지만 그렇지 않다. 같은 Kotlin `sealed interface`를 Kotlin 2.5.0으로 `-jvm-target 11`과 `17`로 각각 컴파일해 봤다. JVM 타깃 17에서는 컴파일러가 모든 하위 타입을 나열한 `PermittedSubclasses` 속성을 만들었다. 타깃 11에서는 만들지 않았다. Kotlin 2.3.21도 JVM 타깃 17에서 같은 결과였다. 요즘 많은 Android 프로젝트가 그렇듯 Kotlin을 JVM 타깃 17 이상으로 컴파일한다면, Kotlin sealed 계층도 JVM 수준의 sealed 계층이 된다.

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

앱 전체를 표준 툴체인으로 한꺼번에 컴파일한다면 계층은 일관되고 달라지는 것도 없다. 블로그가 꼽은 문제 상황은 다음과 같다.

- DEX 코드를 동적으로 로드하거나 커스텀 `ClassLoader`를 쓰는 경우. 특히 sealed 타입과 하위 타입이 서로 다른 클래스 로더에 올라가는 경우
- sealed 계층을 바꾸는 바이트코드 계측(instrumentation)
- 런타임에 sealed 타입의 하위 클래스를 생성하는 코드. 블로그가 든 예가 **instrumented test에서 Mockito로 sealed 클래스나 인터페이스를 mock하는 경우**다.

대부분의 팀이 실제로 부딪힐 건 마지막 경우다. `UiState`의 mock은 런타임에 새로 만든 하위 타입이고, permitted 목록에 없다. 해결책은 대개 테스트 설계 측면에서도 더 낫다. 실제 permitted 하위 타입을 쓰거나, 상태 자체 대신 상태를 만들어 내는 협력 객체를 mock하면 된다.

```kotlin
// Instead of mock<UiState>(), build a real instance of a permitted subtype.
val readyState: UiState = UiState.Ready(items = listOf("a", "b"))
```

플러그인 시스템을 배포하거나 코드를 동적으로 로드되는 모듈로 나눠 놓았다면, sealed 계층 하나는 한 모듈 안에 두자. 계층이 바뀌면 의존하는 모듈도 함께 다시 컴파일해야 한다.

## 3. value-based 클래스에 `synchronized` 금지 (타깃 38)

### 무엇이 바뀌었나

[Java SE 25 문서](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/doc-files/ValueBased.html)가 정의하는 value-based 클래스는 `java.lang.Integer`나 `java.time.LocalDate`처럼 인스턴스의 정체성(identity)을 믿을 수 없는 클래스다. Java는 오래전부터 이런 인스턴스로 동기화하는 것을 "강하게 권장하지 않는다(strongly discouraged)"고 했고, 앞으로 "동기화가 실패할 수 있다"고 경고해 왔다. Android 18에서는 실제로 실패한다. 앞으로의 언어 기능과 메모리 레이아웃 최적화를 준비하기 위해, ART는 Android 18에서 **실행되면서 동시에** Android 18을 타깃하는 앱에서 value-based 인스턴스에 대한 모니터 동기화를 거부한다. 증상은 `java.lang.Integer is not an identity class` 같은 메시지의 예외다. 구글은 이 메시지가 디버깅용이라 바뀔 수 있다고 밝혀 두었다.

### Kotlin이 이미 잡아 주는 것과 못 잡는 것

Kotlin을 쓴다면 출발점이 조금 앞에 있다. Kotlin 2.3.21과 2.5.0 모두, `x`의 정적 타입이 `Int`, `Long`, `Char`, `Boolean`이거나 `@JvmInline value class`이면 `synchronized(x)`를 "synchronizing on 'Int' is forbidden" 같은 컴파일 오류로 막는다. 하지만 이 검사는 정적 타입에 의존한다. 다음 코드는 두 버전 모두에서 경고 없이 컴파일된다.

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

`java.time.Instant`, `java.util.Optional`, `java.lang.Integer` 타입 값도 확인해 봤는데, Kotlin 컴파일러는 어느 것도 잡지 않았다.

대체 방법은 익숙한 것들이다.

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

키별 락 버전은 기존 코드에 있던 실제 버그도 함께 고친다. `Long` 박싱 객체는 작은 값만 캐시되기 때문에, 같은 큰 `userId`로 두 번 호출해도 서로 다른 객체에 락을 걸 수 있었다. 반대로 캐시된 같은 박싱 객체에 우연히 락을 거는 무관한 코드와는 경합이 생겼다. (`UserSync`의 맵은 키 개수만큼 커진다. 키가 무한히 늘어날 수 있다면 크기를 제한하거나 제거 정책을 두자.)

### 놓친 곳 찾기

기기 쪽에서는 구글이 안내하는 방법이 있다. R8과 난독화까지 적용한, 실제로 배포하는 APK를 기기에 push하고 `dex2oat`를 돌린 뒤 logcat에서 `monitor-enter on value-class` 경고를 찾는다.

```bash
adb push app-release.apk /data/local/tmp/app.apk
adb shell dex2oat --dex-file=/data/local/tmp/app.apk --oat-file=/data/local/tmp/output.oat
adb logcat -d | grep "monitor-enter on value-class"
```

문서에 나온 출력 예는 `W dex2oat : void edt.b(): monitor-enter on value-class (Ljava/lang/Boolean;).`이다. 의존성 코드를 포함해, 컴파일러가 볼 수 있는 명시적 동기화를 찾아 준다.

JVM 단위 테스트에서 더 일찍 신호를 받을 수도 있다. HotSpot에 바로 이 용도의 진단 플래그가 있다. Android 모듈에서는 이렇게 설정한다.

```kotlin
// build.gradle.kts (module)
tasks.withType<Test>().configureEach {
    jvmArgs("-XX:+UnlockDiagnosticVMOptions", "-XX:DiagnoseSyncOnValueBasedClasses=2")
}
```

위의 "Before" 클래스들을 JDK 21에서 `=2`로 실행하자, 스택 트레이스와 함께 `Synchronizing on object ... of klass java.lang.Integer at LegacyCache.put(Locks.kt:9)`와 그에 대응하는 `java.lang.Long` 로그가 찍혔다. `=1`로 설정하면 JVM이 치명적 오류를 내며 종료된다. 이건 ART가 아니라 HotSpot이다. 테스트가 실제로 실행한 코드 경로와, 호스트 JDK가 value-based로 표시한 클래스만 잡는다. 증명이 아니라 값싼 조기 경보로 생각하자.

React Native를 쓴다면, 문서에 따르면 라이브러리 쪽 문제는 0.87.0에서 고쳐졌고 0.86.2에도 백포트됐다.

## 4. 시간 기반 GC가 기본값이 됐다

### 무엇이 바뀌었나

예전 ART는 주로 바이트 할당량 기준선(watermark)을 기준으로 concurrent GC를 예약했다. 그래서 시작 과정에서 쓰레기 객체를 한꺼번에 만들고 유휴 상태로 들어간 앱은 그 쓰레기를 계속 들고 있을 수 있었다. Android 17에서 Pixel 기기에 먼저 적용된 **시간 기반 GC 트리거**가 Android 18에서는 기본으로 켜진다. 이제 GC 시점은 할당 속도와 마지막 수집 이후 지난 시간에 맞춰 조정되고, 앱이 유휴 상태가 되면 ART가 메모리를 concurrent하게 회수할 수 있다. 구글은 Pixel 베타 테스트에서 `kswapd` CPU 시간, 저메모리로 인한 앱 종료, 메모리가 적은 기기의 콜드 스타트가 줄었고 배터리 영향은 중립이었다고 밝혔다.

### 무엇을 확인하나

코드를 바꿀 필요는 없다. 다만 버릴 만한 습관이 두 가지 있다.

- **유휴 시점의 `System.gc()` 호출.** 블로그에 따르면 시간 기반 GC가 몰아치는 작업이 끝난 뒤 메모리를 알아서 회수하고, 그 CPU 비용이 명시적 호출보다 낮다.
- **`Runtime.totalMemory()`를 "사용 중인 메모리"로 취급하기.** Android 18에서 `totalMemory()`는 힙 성장 한도(heap growth limit)를 반환하고, `dumpsys meminfo`의 `Heap Size`도 더 크게 보인다. 텔레메트리에서 `totalMemory()`를 그리고 있다면, Android 18에서 실제로는 없는 회귀가 보일 것이다. 대신 실제 사용량을 보고하자.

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

당분간은 대시보드를 OS 버전별로 나눠 보자. 지표 정의가 바뀐 것을 앱의 변화로 오해하지 않도록.

## 트레이드오프와 남은 질문

- **아직 Beta 1이다.** 구글은 Platform Stability가 되어야 동작이 "대부분 확정"된다고 말한다. 임계값, 메시지, 심지어 적용 범위도 바뀔 수 있으니 베타가 나올 때마다 문서를 다시 확인하자.
- **모든 변경이 타깃 버전에 묶여 있지는 않다.** `MessageQueue` 변경과 시간 기반 GC는 사용자가 OS를 업데이트하는 순간 지금 배포된 빌드에 적용된다. SDK를 배포한다면 호스트 앱이 타깃을 올릴 때까지 기다릴 수 없다.
- **sealed 클래스 규칙에는 블로그가 자세히 다루지 않은 경계 사례가 있다.** 예를 들어 어떤 minSdk와 툴체인 조합에서 permitted subclass 메타데이터가 DEX에 들어가는지 정확히 나와 있지 않다. 동적 클래스 로딩에 의존한다면 규칙으로 추론하기보다 Android 18 이미지에서 직접 테스트하자.
- **`dex2oat` 검사는 명시적 동기화만 찾는다.** 리플렉션이나 동적으로 생성된 코드에서 거는 락은 잡히지 않는다.

## 정리

- 지금 배포 중인 APK를 Android 18 Beta 1 이미지에 바로 설치해 보자. 네 가지 런타임 변경 중 두 가지는 `targetSdkVersion`과 상관없이 적용된다.
- `MessageQueue` 내부를 리플렉션하는 코드를 없애자. `Looper.setMessageLogging`, `MessageQueue.isIdle()`/`addIdleHandler`, ProfilingManager 트레이스를 쓰고, Espresso 3.7.0+와 Robolectric 4.17+로 올리자.
- JVM 타깃 17 이상으로 컴파일한 Kotlin sealed 타입은 JVM 수준에서도 sealed다. instrumented test에서 mock하지 말고, 계층 하나는 클래스 로더 하나 안에 두자.
- API 38을 타깃하기 전에, 박싱된 기본 타입이나 다른 value-based 객체일 수 있는 락을 모두 교체하자. 정적 타입이 드러나는 경우는 Kotlin이 잡아 주고, 나머지는 `dex2oat`와 `-XX:DiagnoseSyncOnValueBasedClasses`가 도와준다.
- 유휴 시점의 `System.gc()` 호출을 없애고, `totalMemory()` 대신 `totalMemory() - freeMemory()`를 보고하자.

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
