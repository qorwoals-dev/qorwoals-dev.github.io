---
title: "kotlinx.coroutines 1.12: withContext(NonCancellable)은 nonCancellable로, future의 await()는 consume()으로"
tags: [android, kotlin, coroutines]
english_post: /blog/kotlinx-coroutines-1-12-noncancellable-consume/
---

2026년 12월 18일, `kotlinx.coroutines` 1.12.0-rc01이 Maven Central에 올라왔다. 변경 로그의 "Breaking changes and deprecations" 항목은 짧지만, 그중 두 가지는 대부분의 안드로이드 코드베이스에서 새 경고로 나타날 것이다.

- "`NonCancellable`을 대체하는, 구조화된 동시성(structured concurrency)에 맞는 `nonCancellable`을 도입했다" (#4768).
- "소스를 취소하던 `await` 오버로드의 이름을 `consume`으로 바꿨다" (#4329). 그리고 "해당되는 경우 `mayInterruptIfRunning` 파라미터를 추가했다" (#4814).

둘 다 이름만 바꾼 것처럼 보이지만 그렇지 않다. 첫 번째는 틀리기 쉬운 정리(cleanup) 패턴을 고친다. 흔히 쓰는 방식대로 작성하면 정작 중요한 예외를 삼켜 버릴 수 있는 패턴이다. 두 번째는 기다리는 대상을 취소한다는 사실을 이름이 감추고 있던 함수의 이름을 바꾼다. 이 글에서는 실제 AndroidX `ViewModel`을 JVM에서 돌려 두 가지를 직접 보여 주고, 무엇을 바꿔야 하는지 정리한다. 이번 릴리스의 부수 효과도 하나 다룬다. 이제 라이브러리가 Kotlin의 unused return value checker 대상으로 표시되어 있다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| kotlinx.coroutines | `kotlinx-coroutines-core`, `-swing`, `-guava` **1.12.0-rc01** (**1.11.0**과 비교) |
| AndroidX | `androidx.lifecycle:lifecycle-viewmodel` 2.11.1 (KMP 아티팩트의 데스크톱 JVM 변형) |
| Kotlin | Kotlin Gradle plugin 2.5.0 (2.2.10에서도 시도) |
| 빌드 / JDK | Gradle 8.14.3, OpenJDK 21.0.13 |

모든 실행은 데스크톱 JVM에서 했다. 여기서는 `kotlinx-coroutines-swing`이 `Dispatchers.Main`을 제공한다. 데스크톱용 `lifecycle-viewmodel`은 안드로이드와 똑같이 `Dispatchers.Main.immediate + SupervisorJob()`으로 `viewModelScope`를 만든다. 안드로이드 기기나 에뮬레이터에서는 돌려 보지 않았다. 1.12.0-rc01은 릴리스 후보라서 1.12.0 정식 버전 전에 세부 사항이 바뀔 수 있다.

## 배경: `withContext(NonCancellable + dispatcher)`의 함정

정리 작업이 suspend해야 할 때는 취소되지 않는 블록이 필요하다. 취소된 코루틴의 `finally` 블록도 실행은 되지만, 그 안에서 suspend 함수를 부르면 곧바로 `CancellationException`이 던져진다. 오래전부터 쓰인 해법이 `withContext(NonCancellable) { ... }`이다. 그런데 정리 작업에는 보통 디스패처도 필요하다. 파일을 쓴다면 `Dispatchers.IO` 같은 것이다. 그래서 많은 코드베이스가 둘을 합쳐 썼다.

```kotlin
finally {
    withContext(NonCancellable + Dispatchers.IO) { saveDraft(text) }
}
```

deprecated된 `NonCancellable` 객체에 새로 붙은 KDoc은 이 코드에 "DO NOT DO THIS"라고 표시하고 이유를 설명한다. `withContext`는 **즉각 취소(prompt cancellation)** 규칙을 따른다. 호출한 쪽의 디스패처로 돌아갈 때 *호출자의* job을 확인한다는 뜻이다. 블록은 `Dispatchers.IO`에서 실행됐으므로 `Dispatchers.Main`으로 돌아가려면 디스패치가 필요하다. 호출자가 취소된 상태라면 그 디스패치는 `CancellationException`을 던진다. KDoc의 표현을 빌리면 "`withContext`에 넘긴 블록이 성공적으로 끝났더라도" 그렇고, 그 결과 "`try` 블록에서 던져진 원래 예외를 덮어쓴다."

문서가 권하던 방식은 `NonCancellable`은 단독으로 두고 디스패처 전환은 그 *안에서* 하는 것이었다. `withContext(NonCancellable) { withContext(Dispatchers.IO) { ... } }`처럼 쓴다. 이렇게 하면 동작하지만 잊어버리기 쉽다. KDoc은 `withContext(NonCancellable)` 안에서 자식 코루틴을 바로 launch할 때도 비슷한 문제가 생긴다고 설명한다. 자식을 기다리느라 블록 끝에서 디스패치가 일어날 수 있고, 그러면 이 호출 역시 "`CancellationException`을 던질 수 있다." 이때의 해법은 본문을 `coroutineScope`로 감싸는 것이다.

## `nonCancellable`의 정체

새 함수는 공통(common) 코드에 있는 최상위 함수 `suspend fun <T> nonCancellable(block: suspend CoroutineScope.() -> T): T`이다. KDoc은 이 함수가 "호출자의 취소에 전혀 영향을 받지 않는다는 점만 빼면 모든 면에서" `coroutineScope`와 비슷하다고 설명한다. 1.12.0-rc01 소스를 보면 하는 일은 세 가지다.

1. `withContext(NonCancellable) { coroutineScope { block() } }`를 실행한다. 문서에 나온 안전한 패턴 그대로이고, 자식 코루틴 문제를 막는 `coroutineScope`까지 이미 들어 있다.
2. 호출자의 job에 작은 `StrongReferenceJobNode`를 등록한다. 소스 주석에 따르면 호출자에서 실행 중인 블록으로의 강한 참조를 유지하기 위한 것이다(이슈 #1061).
3. `callsInPlace(block, EXACTLY_ONCE)` contract를 선언하고, `@IgnorableReturnValue`가 붙어 있다.

KDoc은 "이 함수에는 즉각 취소 보장이 없다"고도 명시한다. 반환할 때 호출자가 취소됐는지 확인하지 않는다는 뜻이다. `finally` 안에서는 이게 바로 원하는 동작이다. 다른 곳에서는 함정이 되는데, 아래에서 보여 준다.

`NonCancellable` 자체에는 이제 `@Deprecated(..., level = DeprecationLevel.WARNING)`이 붙었고, 메시지는 "For asynchronous cleanup, use `nonCancellable` instead."이다. 이 어노테이션에는 `ReplaceWith`가 없어서 IDE의 자동 치환은 제공되지 않는다. 소스 주석에는 "WARNING in 1.12, ERROR in 1.13, HIDDEN in 1.14"라는 계획이 적혀 있다. 코드 주석에 적힌 계획일 뿐 약속은 아니다.

## 직접 보기: 정리 도중에 닫히는 ViewModel

시나리오는 이렇다. 화면이 텍스트를 제출한다. 업로드가 `IOException`으로 실패하고, ViewModel은 `finally`에서 `Dispatchers.IO`로 초안을 저장한다. 초안을 쓰는 도중에 사용자가 화면을 떠나서 ViewModel이 clear된다.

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

`settings.gradle.kts`에는 `mavenCentral()`과 `google()`, 그리고 플러그인용 `gradlePluginPortal()`만 선언했다. `Main.kt`는 다음과 같다.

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

`futureDemo()`는 두 번째 파일에 있고 뒤에서 보여 준다. `gradle run` 출력의 앞부분이다.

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

두 실행 결과에서 알 수 있는 것은 다음과 같다.

- **두 경우 모두 초안은 저장된다.** `NonCancellable`이 블록 자체를 보호하는 건 맞다.
- **예전 패턴은 `IOException`을 잃어버린다.** 블록이 메인 스레드로 돌아올 때 `withContext`가 취소된 ViewModel job을 보고 `CancellationException`을 던진다. 이 예외가 `try` 블록의 `IOException`을 대체한다. 저장 다음 줄은 실행되지 않고, `CoroutineExceptionHandler`도 호출되지 않으며, job은 평범한 취소로 끝난다. 이 핸들러에 크래시 리포터나 로거를 연결해 뒀다면 업로드 실패는 영영 보이지 않는다.
- **`nonCancellable`은 예외를 지킨다.** 제어가 메인 스레드로 돌아와 다음 줄이 실행되고, 코루틴은 `IOException: upload failed`로 실패하며, 핸들러가 이 예외를 받는다.

프로그램을 여덟 번 실행했는데, 실행마다 달라진 건 객체 해시와 워커 스레드 번호뿐이었다. 타이밍(업로드 30ms, 저장 50ms, 약 50ms 시점에 clear)은 양쪽으로 20ms 정도 여유가 있을 뿐이라서, 이건 데모이지 스트레스 테스트가 아니다.

**이 문제는 1.12에서 새로 생긴 게 아니다.** 같은 프로그램을 1.11.0에서 돌려 봤는데, 거기서도 예전 패턴은 `IOException`을 잃어버렸다. 1.11.0에서 중첩 형태 `withContext(NonCancellable) { withContext(Dispatchers.IO) { ... } }`로 바꾸면 위의 `nonCancellable`과 같은 출력이 나왔다. 아직 1.12로 올릴 수 없다면 지금 쓸 수 있는 해법은 이 중첩 형태다.

## 반대 방향의 함정

출력의 `isActive=false`를 보자. `nonCancellable`이 반환된 뒤에는 ViewModel이 이미 clear됐는데도 메인 스레드에서 코드가 계속 실행된다. 즉각 취소 보장이 없기 때문이다. KDoc이 직접 드는 함정 예시는 `finally`가 *아닌* 곳에서 `nonCancellable` 블록 바로 뒤에 `updateUi()`를 부르는 경우다. 그 시점에 UI는 이미 사라졌을 수 있다.

KDoc이 제시하는 해법은 블록 뒤에 `ensureActive()`를 부르는 것이다. 다만 `finally` 안에서는 조심해야 한다. 데모에서 `nonCancellable` 뒤에 `ensureActive()`를 넣어 봤더니 job은 다시 `JobCancellationException`으로 끝났다. `ensureActive()`가 `finally`에서 `CancellationException`을 던지기 때문에, `IOException`이 예전 패턴과 똑같이 사라졌다. 정리 코드 안에서는 예외를 던지는 대신 `isActive`를 확인하고 UI 작업을 건너뛰자.

## future의 `await()`는 이제 `consume()`

두 번째 변경은 연동(integration) 모듈에 영향을 준다. deprecation 메시지가 이유를 설명한다. "이름이 오해를 부른다. 이 함수는 값을 기다리기만 하는 게 아니라, 호출자가 취소되면 연산도 취소한다." kotlinx.coroutines의 다른 곳에서는 `Deferred.await()`가 호출자가 취소돼도 `Deferred`를 취소하지 않는다.

1.12.0-rc01 소스 jar에서 확인한 내용이다.

| 함수 | 1.12.0-rc01 |
|---|---|
| `ListenableFuture<T>.await()` (`kotlinx-coroutines-guava`) | Deprecated (WARNING). `consume(mayInterruptIfRunning = false)` 사용 |
| `CompletionStage<T>.await()` (`kotlinx-coroutines-core`, JVM) | Deprecated (WARNING). `consume(mayInterruptIfRunning = false)` 사용 |
| `Task<T>.await(cancellationTokenSource)` (`kotlinx-coroutines-play-services`) | Deprecated (WARNING). `consume(cancellationTokenSource)` 사용 |
| 인자 없는 `Task<T>.await()` (`kotlinx-coroutines-play-services`) | **Deprecated 아님.** 취소되면 기다리기를 멈추지만 task를 취소하지는 못한다 |

소스 주석에는 future 오버로드에 대해 "WARNING in 1.12, ERROR in 1.14, HIDDEN in 1.16"이라는 계획이 적혀 있다. `Task` 오버로드의 주석은 "removed in 1.16 (was experimental)"이다.

안드로이드에는 알아 둘 `await`가 하나 더 있다. AndroidX에도 `androidx.concurrent.futures` 패키지에 자체 `ListenableFuture<T>.await()`가 있다. 1.3.0에서는 `concurrent-futures-ktx`에 들어 있고, 1.4.0-beta01에서는 Kotlin 소스가 `concurrent-futures` 자체로 옮겨졌다. kotlinx.coroutines의 일부가 아니므로 이번 릴리스에서 deprecated되지 않는다. 하지만 두 버전의 소스 모두 동작은 같다. 호출자가 취소되면 future에 `cancel(false)`를 호출한다. 그런 동작을 원하지 않으면 `kotlinx.coroutines.NonCancellable`을 쓰라고 KDoc이 안내하기까지 한다. 어느 `await`가 불리는지는 import에 달려 있다.

데모의 두 번째 파일이다.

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

출력:

```text
await() -> future cancelled: true
consume() -> future cancelled: true
asDeferred().await() -> future cancelled: false
```

`@Suppress`를 빼면 컴파일러가 `'suspend fun <T> ListenableFuture<T>.await(): T' is deprecated. The name is misleading: ...`라고 보고한다. 그러니 마이그레이션은 원래 의도가 무엇이었느냐에 달려 있다.

- **호출자가 하나이고, 호출자가 떠나면 작업도 필요 없는 경우.** UI에서 시작하는 호출 대부분이 여기에 해당한다. `consume()`으로 바꾸면 된다. 동작은 그대로이고, 이제 이름이 하는 일을 그대로 말해 줄 뿐이다.
- **작업이 반드시 끝나야 하거나 여러 호출자가 공유하는 경우.** `asDeferred().await()`를 쓴다. Guava 쪽 KDoc은 `Futures.nonCancellationPropagating`도 제안한다.

## 부수 효과: kotlinx.coroutines가 unused return value checker 대상이 됐다

변경 로그에는 1.12.0-rc01이 "라이브러리 API를 unused return value checker 대상으로 표시했다"(#4771)는 항목도 있다. Kotlin 2.5.0은 이 checker를 기본으로 `check` 모드로 켜는데, 이 모드는 표시된 API에 대해서만 경고한다. KGP 2.5.0으로 같은 파일을 두 버전에 대해 컴파일해 봤다.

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

1.11.0에서는 경고가 하나도 없었다. 1.12.0-rc01에서는 다음과 같다.

```text
w: Checks.kt:9:11 Unused return value of 'async'.
w: Checks.kt:10:12 Unused return value of 'map'.
w: Checks.kt:11:12 Unused return value of 'onEach'.
w: Checks.kt:12:11 Unused return value of 'asStateFlow'.
w: Checks.kt:13:11 Unused return value of 'compareAndSet'.
w: Checks.kt:15:32 Unused return value of 'invokeOnCompletion'.
w: Checks.kt:16:20 Unused return value of 'trySend'.
```

`launch`와 `tryEmit`은 무시해도 되는 것으로 취급된다. 버려진 `async`, 그리고 만들어 놓고 collect하지 않은 `Flow` 연산자 체인(3, 4번 줄)은 이제 경고가 뜬다. 후자는 ViewModel에서 자주 나오는 전형적인 버그다. 두 가지를 덧붙인다. 기본값은 Kotlin *언어 버전*에 따라 정해진다. KGP 2.2.10을 쓰거나 `languageVersion`을 2.5 미만으로 고정했다면, checker를 직접 켜지 않는 한 이 경고는 보이지 않는다. 그리고 이 글의 코드가 결과를 일부러 버릴 때 쓴 `val _ = ...`는 KGP 2.2.10에서 컴파일되지 않았다. "unnamed local variables"가 실험적 기능이라는 오류가 났다. 그 두 곳의 `val _ =`를 빼면 데모는 2.2.10에서도 컴파일됐고 출력도 같았다.

## 그 밖에 알아 둘 항목

아래는 변경 로그에 있는 내용이고, 직접 테스트하지는 않았다.

- `CoroutineStart.ATOMIC`으로 시작한 코루틴은 이제 원래 `dispatch` 호출에서 던져진 예외를 다시 던진다(#4792). 변경 로그는 이것을 breaking change로 분류한다.
- "안드로이드에서 `Dispatchers.Main` 초기화 성능을 개선했다"(#4660).
- 많은 경우 `flow` 방출이 빨라졌다. 변경 로그는 "디스패치 없는 단순한 경우에 20%"라고 적고 있다(#4767). 이 수치는 변경 로그에서 가져온 것이고 내가 측정한 값이 아니다.
- 버퍼 없는 `SharedFlow`가 다른 emitter가 취소될 때 방출을 놓치던 문제(#4759), `runTest`가 `backgroundScope` 작업을 기다리지 않던 문제(#4685), `Dispatchers.Default.limitedParallelism()`이 `Dispatchers.Default`의 스레드를 고갈시킬 수 있던 문제(#4804)가 고쳐졌다.
- 라이브러리는 Kotlin 2.3.21로 빌드된다(#4676).

## 마이그레이션 체크리스트

1. `NonCancellable`을 검색한다. `withContext(NonCancellable)`과 `withContext(NonCancellable + X)`를 `nonCancellable { withContext(X) { ... } }`로 바꾼다. `finally` 안의 `NonCancellable + dispatcher` 조합은 업그레이드하기 전인 지금도 예외를 숨길 수 있는 형태다.
2. `nonCancellable` 블록 뒤에서 호출자가 아직 살아 있다고 가정하지 않는다. UI 상태를 건드리기 전에 `isActive`를 확인한다. 원래 오류를 `CancellationException`으로 덮어쓸 생각이 아니라면 `finally` 안에서 `ensureActive()`를 부르지 않는다.
3. `ListenableFuture`, `CompletableFuture`, `CompletionStage`에 대한 `.await()`를 검색하고 import를 확인한다. `kotlinx.coroutines.guava.await`와 `kotlinx.coroutines.future.await`라면 위에서 설명한 대로 `consume()`과 `asDeferred().await()` 중 하나를 고른다. `androidx.concurrent.futures.await`는 deprecated되지 않았지만 똑같이 취소한다.
4. 경고를 오류로 다루는 빌드라면, Kotlin 2.5에서 코루틴 API에 대한 unused return value 경고가 새로 생길 것을 예상해 둔다.

## 정리

- `finally` 안의 `withContext(NonCancellable + dispatcher)`는 진짜 예외를 `CancellationException`으로 바꿔치기할 수 있다. 내 실행에서는 1.11.0과 1.12.0-rc01 모두에서 그랬다.
- 1.12의 `nonCancellable { }`는 안전한 패턴을 하나로 묶은 것이다. `NonCancellable` 단독 사용, `coroutineScope`, 호출자로부터의 강한 참조를 합쳤다. 그리고 `NonCancellable`은 WARNING 수준으로 deprecated됐다.
- `nonCancellable`에는 즉각 취소 보장이 없다. 호출자가 취소됐어도 그 뒤의 코드는 실행된다.
- Guava와 JDK future의 `await()`, 그리고 `Task.await(cts)`는 `consume()`이 된다. 동작은 같고 이름이 더 정직해졌을 뿐이다. 작업이 취소되면 안 될 때는 `asDeferred().await()`를 쓴다.
- 1.12.0-rc01은 릴리스 후보다. 세부 사항에 기대기 전에 1.12.0 정식 릴리스 노트를 확인하자.

## 참고 자료

- kotlinx.coroutines CHANGES.md (1.12.0-rc01, 1.11.0 섹션): https://raw.githubusercontent.com/Kotlin/kotlinx.coroutines/master/CHANGES.md
- kotlinx.coroutines 릴리스: https://github.com/Kotlin/kotlinx.coroutines/releases
- Maven Central의 `kotlinx-coroutines-core-jvm` 1.12.0-rc01 (소스 jar: `NonCancellable.kt`, `Guidance.kt`, `future/Future.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-core-jvm/1.12.0-rc01/
- `kotlinx-coroutines-guava` 1.12.0-rc01 (`ListenableFuture.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-guava/1.12.0-rc01/
- `kotlinx-coroutines-play-services` 1.12.0-rc01 (`Tasks.kt`): https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-coroutines-play-services/1.12.0-rc01/
- AndroidX `concurrent-futures-ktx` 1.3.0 (`androidx/concurrent/futures/ListenableFuture.kt`): https://dl.google.com/android/maven2/androidx/concurrent/concurrent-futures-ktx/1.3.0/
- AndroidX `concurrent-futures` 1.4.0-beta01 (같은 파일): https://dl.google.com/android/maven2/androidx/concurrent/concurrent-futures/1.4.0-beta01/
- AndroidX `lifecycle-viewmodel` 2.11.1 데스크톱 소스 (`CloseableCoroutineScope.kt`, `viewModelScope` 디스패처): https://dl.google.com/android/maven2/androidx/lifecycle/lifecycle-viewmodel-desktop/2.11.1/
- Kotlin 문서, unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
