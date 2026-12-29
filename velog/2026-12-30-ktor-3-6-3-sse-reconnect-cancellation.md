---
title: "Ktor 3.6.3: viewModelScope보다 오래 살아남던 SSE 재연결 루프와, 그 뒤의 코루틴 실수 두 가지"
tags: [android, ktor, coroutines, server-sent-events]
english_post: /blog/ktor-3-6-3-sse-reconnect-cancellation/
---

Server-Sent Events(SSE)는 Android 앱이 서버에서 단방향 스트림을 받을 때 흔히 쓰는 방식입니다. 실시간 스코어, 주문 상태, LLM 백엔드가 보내는 토큰 같은 것들이죠. Ktor 클라이언트에서는 보통 `viewModelScope`에서 시작한 코루틴으로 스트림을 collect하고, 화면을 벗어나면 코루틴이 취소되면서 네트워크 트래픽도 멈출 거라고 기대합니다.

Ktor 3.6.3(changelog에는 "Published 16 December", Maven Central에 올라온 날은 2026년 12월 17일)은 그 기대가 깨지던 경우를 고쳤습니다. [KTOR-10196](https://youtrack.jetbrains.com/issue/KTOR-10196)의 제목은 "SSE: Canceling the collector or the session doesn't stop the reconnection loop"입니다. 플러그인의 자동 재연결을 켜 둔 상태에서, 사용자가 화면을 떠날 때 서버에 닿을 수 없으면 취소된 코루틴이 백그라운드에서 계속 재연결을 시도했습니다.

SSE를 쓰지 않더라도 이 버그는 자세히 볼 가치가 있습니다. 원인은 재시도 루프라면 어디서든 저지르기 쉬운 코루틴 실수 두 가지입니다. `withContext`로 다른 스코프의 `Job` 안에서 작업을 돌리는 것, 그리고 suspend 호출을 `Throwable`로 감싸서 잡는 것입니다. 이 글에서는 실제 AndroidX `ViewModel`로 버그를 재현하고, 순수 코루틴 코드 약 80줄로 두 실수를 따로 보여 준 다음, 3.6.3의 수정 내용을 설명하고, 당장 업그레이드할 수 없을 때 쓸 우회 방법을 소개합니다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| Ktor client | `ktor-client-okhttp` **3.6.2**(수정 전)와 **3.6.3**(수정 후), 내부 OkHttp 5.5.1 |
| kotlinx.coroutines | 1.11.0 (Ktor 3.6.3이 의존하는 버전) |
| AndroidX | `androidx.lifecycle:lifecycle-viewmodel` 2.11.1 (KMP 아티팩트, desktop JVM variant) |
| 빌드 | Kotlin Gradle plugin 2.5.0, Gradle 8.14.9, OpenJDK 21.0.13 |

모든 코드는 2 vCPU Linux VM의 데스크톱 JVM에서 실행했습니다. desktop `viewModelScope`에 필요한 `Dispatchers.Main`은 `kotlinx-coroutines-swing`이 제공합니다. 기기나 에뮬레이터에서는 아무것도 실행하지 않았고, 엔진은 OkHttp만 테스트했습니다. 이슈에 있는 재현 코드는 CIO 엔진을 쓰고, 문제의 코드는 `ktor-client-core`에 있으니 엔진과는 무관할 것으로 보이지만, 다른 엔진은 확인하지 않았습니다.

## 배경: SSE 플러그인은 어떻게 재연결하나

[Ktor SSE 클라이언트 문서](https://ktor.io/docs/client-server-sent-events.html)는 이렇게 설명합니다. "To enable automatic reconnection, set `maxReconnectionAttempts` to a value greater than 0." 그리고 "If the connection to the server is lost, the client will wait for the specified `reconnectionTime` before attempting to reconnect. It will make up to the specified `maxReconnectionAttempts` to reestablish the connection." 기본값은 0이고, 이는 재연결하지 않는다는 뜻입니다. 서버가 이벤트 ID를 보냈다면 재연결 요청에 `Last-Event-ID`가 붙기 때문에 서버가 이어서 보낼 수 있습니다.

루프는 `DefaultClientSSESession` 안에 있습니다. 현재 응답 본문이 끝나면 `incoming` flow가 `doReconnection()`을 호출하고, 이 함수가 기다렸다가 새 요청을 보내고 새 본문으로 바꿔 끼웁니다. sources jar를 확인해 보니 같은 모양의 루프가 3.1.0, 3.3.0, 3.5.0, 3.6.0, 3.6.2에 있었습니다. 이슈에 적힌 영향 버전은 3.6.1이고, 제가 실제로 실행한 것은 3.6.2뿐입니다.

이슈가 보고한 증상은 두 가지입니다.

- `incoming`을 collect하는 코루틴을 취소해도 "has no effect. The job never completes, and reconnection requests keep reaching the server."
- "Calling `session.cancel()` stops new requests, but collection of `incoming` never completes."

## ViewModel로 재현하기

아래 테스트 서버는 첫 연결에서 이벤트 하나를 보내고 연결을 닫습니다. 그 뒤로는 죽은 서버처럼 행동합니다. 들어오는 연결을 모두 받아들인 다음 응답 없이 바로 닫습니다. 연결이 끊긴 휴대폰이나 재시작 중인 백엔드와 비슷한 상황입니다. 클라이언트는 시도 횟수 제한 없이 200 ms마다 재연결하고, `ViewModel`이 `viewModelScope`에서 스트림을 collect합니다. `ViewModelStore.clear()`는 화면이 완전히 사라질 때 프레임워크가 호출하는 함수이고, `viewModelScope`를 취소합니다.

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

val ktor = providers.gradleProperty("ktorVersion").getOrElse("3.6.3")

dependencies {
    implementation("io.ktor:ktor-client-okhttp:$ktor")
    implementation("androidx.lifecycle:lifecycle-viewmodel:2.11.1")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-swing:1.11.0")
    runtimeOnly("org.slf4j:slf4j-nop:2.0.17")
}

kotlin { jvmToolchain(21) }
application { mainClass.set(providers.gradleProperty("main").getOrElse("MainKt")) }
```

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelStore
import androidx.lifecycle.viewModelScope
import io.ktor.client.HttpClient
import io.ktor.client.engine.okhttp.OkHttp
import io.ktor.client.plugins.sse.SSE
import io.ktor.client.plugins.sse.sse
import io.ktor.client.plugins.sse.sseSession
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.cancel
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.withTimeoutOrNull
import java.net.ServerSocket
import java.util.concurrent.atomic.AtomicInteger
import kotlin.concurrent.thread
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

// Connection 1 gets one event and is closed. After that the "server is down":
// every new connection is accepted and closed without a response.
class FlakyOrigin : AutoCloseable {
    private val socket = ServerSocket(0)
    val url = "http://127.0.0.1:${socket.localPort}/events"
    val connections = AtomicInteger()

    init {
        thread(isDaemon = true) {
            while (!socket.isClosed) {
                val s = runCatching { socket.accept() }.getOrNull() ?: break
                s.use {
                    if (connections.incrementAndGet() == 1) {
                        val reader = it.getInputStream().bufferedReader()
                        while (reader.readLine()?.isNotEmpty() == true) {}
                        it.getOutputStream().write(
                            ("HTTP/1.1 200 OK\r\nContent-Type: text/event-stream\r\n" +
                                "Connection: close\r\n\r\nid: 1\ndata: hello\n\n").toByteArray()
                        )
                    }
                }
            }
        }
    }

    override fun close() = socket.close()
}

fun sseClient() = HttpClient(OkHttp) {
    install(SSE) {
        reconnectionTime = 200.milliseconds
        maxReconnectionAttempts = Int.MAX_VALUE
    }
}

class FeedViewModel(private val client: HttpClient, private val url: String) : ViewModel() {
    val firstEvent = CompletableDeferred<Unit>()
    val job: Job = viewModelScope.launch {
        client.sse(url) { incoming.collect { firstEvent.complete(Unit) } }
    }
}

fun main() = runBlocking {
    // 1. Collector cancelled through viewModelScope (ViewModelStore.clear()).
    FlakyOrigin().use { origin ->
        val client = sseClient()
        val store = ViewModelStore()
        val vm = FeedViewModel(client, origin.url)
        store.put("feed", vm)
        vm.firstEvent.await()
        delay(1.seconds)

        val before = origin.connections.get()
        store.clear() // what the framework does when the screen is finished
        val completed = withTimeoutOrNull(3.seconds) { vm.job.join() } != null
        println("viewModelScope cancelled: job completed=$completed, " +
            "connection attempts in the 3 s after clear()=${origin.connections.get() - before}")
        client.close()
    }

    // 2. session.cancel() on a session obtained with sseSession().
    FlakyOrigin().use { origin ->
        val client = sseClient()
        val scope = CoroutineScope(Dispatchers.Default)
        val session = client.sseSession(origin.url)
        val first = CompletableDeferred<Unit>()
        val collector = scope.launch { session.incoming.collect { first.complete(Unit) } }
        first.await()
        delay(1.seconds)

        val before = origin.connections.get()
        session.cancel()
        val completed = withTimeoutOrNull(3.seconds) { collector.join() } != null
        println("session.cancel(): collector completed=$completed, " +
            "connection attempts in the 3 s after cancel()=${origin.connections.get() - before}")
        scope.cancel()
        client.close()
    }
}
```

출력(JVM 시작 메시지는 뺐습니다):

```text
$ gradle -q run -PktorVersion=3.6.2
viewModelScope cancelled: job completed=false, connection attempts in the 3 s after clear()=15
session.cancel(): collector completed=false, connection attempts in the 3 s after cancel()=0
$ gradle -q run -PktorVersion=3.6.3
viewModelScope cancelled: job completed=true, connection attempts in the 3 s after clear()=0
session.cancel(): collector completed=true, connection attempts in the 3 s after cancel()=0
```

3.6.2에서는 `clear()` 후에도 job이 끝나지 않았고, 그다음 3초 동안 클라이언트가 `reconnectionTime`마다 한 번씩, 15번 더 연결을 열었습니다. 3.6.3에서는 job이 끝나고 서버에는 더 이상 아무것도 오지 않습니다.

두 번째 경우는 출력 한 줄보다 심각합니다. 별도 프로브로 3.6.2에서 `session.cancel()` 이후 3초 동안 프로세스 CPU 시간을 재 보니 3,350 ms였습니다. 2 vCPU 머신에서 코어 하나 분량을 넘는 수치입니다. 그 시점의 스레드 덤프에서는 `Dispatchers.Default` 워커 하나가 `DefaultClientSSESession$doReconnection` 안에 있었습니다. 3.6.3에서 같은 프로브는 0 ms였습니다. 3.6.2에서 두 가지를 더 확인했습니다.

- collector를 취소한 뒤 `client.close()`를 호출하면 제 실행에서는 새 연결이 멈췄지만, job은 여전히 끝나지 않았습니다.
- 서버가 돌아오면 취소된 job도 끝납니다. 다음 재연결이 성공하고, flow의 다음 `emit`이 collector가 취소된 것을 알아채기 때문입니다. 제 프로브에서는 서버가 돌아온 뒤 161 ms가 걸렸습니다. 즉 누수는 서버에 닿을 수 없는 동안 계속되고, 터널 안의 휴대폰이라면 그 시간이 꽤 길 수 있습니다.

## 3.6.2는 무엇을 하고 있었나

3.6.2 소스의 `doReconnection()`을 그대로 옮겼습니다.

```kotlin
    private suspend fun doReconnection() {
        withContext(coroutineContext) {
            var retries = 1
            while (retries <= maxReconnectionAttempts) {
                try {
                    input.cancel()

                    delay(reconnectionTimeMillis)

                    val reconnectionRequest = getRequestForReconnection()
                    LOGGER.trace {
                        "Sending SSE request ${reconnectionRequest.url} (attempt ${retries + 1}/${maxReconnectionAttempts + 1})"
                    }

                    val reconnectionResponse = clientForReconnection.execute(reconnectionRequest).response
                    LOGGER.trace { "Receive response for reconnection SSE request to ${reconnectionRequest.url}" }
                    checkResponse(reconnectionResponse)

                    if (reconnectionResponse.status == HttpStatusCode.NoContent) {
                        needToReconnect = false
                    }

                    input = reconnectionResponse.rawContent
                    return@withContext
                } catch (cause: SSEClientException) {
                    throw cause
                } catch (cause: Throwable) {
                    if (retries == maxReconnectionAttempts) {
                        LOGGER.trace {
                            "Max retries ($maxReconnectionAttempts) reached for SSE reconnection, closing session"
                        }
                        throw cause
                    }
                    LOGGER.trace { "SSE reconnection attempt ${retries + 1} failed" }
                    retries++
                }
            }
        }
    }
```

`DefaultClientSSESession`은 그 자체가 `CoroutineScope`이므로, 두 번째 줄의 `coroutineContext`는 호출자가 아니라 세션의 컨텍스트입니다. 세션 컨텍스트에는 자기만의 `Job`이 들어 있습니다. 여기서 실수 두 가지가 나옵니다.

**실수 1: 남의 `Job`을 넣은 `withContext`.** kotlinx.coroutines 1.11.0의 `withContext` KDoc은 이 점을 분명히 말합니다. "It is incorrect to pass a Job element there, unless it is NonCancellable, as this breaks structured concurrency." 그렇게 했을 때 무슨 일이 생기는지도 적혀 있습니다. "If context contains a Job element, it will be the parent of the new coroutine, and the lifecycle of the new coroutine will not be tied to the currentCoroutineContext at all." 나열된 결과 중 하나가 "If the currentCoroutineContext is cancelled, the new coroutine will not be affected."입니다. `withContext`는 여전히 블록이 끝나기를 기다리므로, 호출자(`viewModelScope` 코루틴)는 취소된 상태로 묶여 버립니다. 세션의 루프가 돌아올 때까지 끝날 수 없습니다. 이것이 첫 번째 증상입니다.

**실수 2: `delay()`를 감싼 `catch (cause: Throwable)`.** 코루틴이 취소되면 `delay()`를 비롯한 suspend 호출은 `CancellationException`을 던집니다. 이 루프는 그것을 연결 실패처럼 잡아서 `retries`를 하나 올리고 다시 돕니다. `session.cancel()`로 세션의 `Job`이 취소되면 모든 `delay()`가 즉시 예외를 던집니다. 그러면 루프는 suspend하지 않은 채 `maxReconnectionAttempts`에 닿을 때까지 헛돕니다. 이것이 두 번째 증상이고, 제가 잰 CPU 사용량의 정체입니다. 요청이 더 나가지 않는 이유는 매번 `execute`에 닿기 전에 예외가 나기 때문일 뿐입니다.

## Ktor 없이 보는 같은 두 실수

두 실수 모두 HTTP와는 상관이 없으니 순수 코루틴 코드로 보여 드리겠습니다. `retryLoop`는 플러그인 루프와 같은 모양입니다. `reconnectOld`는 이를 3.6.2 방식으로, `reconnectNew`는 3.6.3 방식(다음 절에서 설명)으로 실행합니다. 각 방식은 별도 프로세스에서 돌립니다. suspend하지 않는 루프는 `Dispatchers.Default` 스레드를 붙잡고 있어서, 스레드가 두 개뿐인 환경에서는 다음 테스트를 굶겨 버리기 때문입니다.

```kotlin
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.cancel
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.delay
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.job
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.withContext
import kotlinx.coroutines.withTimeoutOrNull
import java.io.IOException
import java.util.concurrent.atomic.AtomicInteger
import kotlin.coroutines.CoroutineContext
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

class Counters {
    val attempts = AtomicInteger()
    val swallowed = AtomicInteger()
}

// Same shape as the plugin's loop: catch Throwable around delay() + a request.
// (The plugin stops after maxReconnectionAttempts; Int.MAX_VALUE is "forever".)
suspend fun retryLoop(c: Counters, checkCancellation: Boolean) {
    var retries = 1
    while (true) {
        try {
            delay(100.milliseconds)
            c.attempts.incrementAndGet()
            throw IOException("connection refused")
        } catch (cause: Throwable) {
            if (checkCancellation) currentCoroutineContext().ensureActive()
            if (cause is CancellationException) c.swallowed.incrementAndGet()
            retries++
        }
    }
}

// 3.6.2 shape: run the loop in the session's context, Job included.
suspend fun reconnectOld(session: CoroutineContext, c: Counters) =
    withContext(session) { retryLoop(c, checkCancellation = false) }

// 3.6.3 shape: stay a child of the caller, and also stop when the session ends.
suspend fun reconnectNew(session: CoroutineContext, c: Counters) = coroutineScope {
    val handle = session.job.invokeOnCompletion { cause ->
        val ce = cause as? CancellationException ?: CancellationException("session ended", cause)
        this@coroutineScope.cancel(ce)
    }
    try {
        withContext(session.minusKey(Job)) { retryLoop(c, checkCancellation = true) }
    } finally {
        handle.dispose()
    }
}

fun check(label: String, reconnect: suspend (CoroutineContext, Counters) -> Unit) = runBlocking {
    for (target in listOf("caller", "session")) {
        val c = Counters()
        val session = CoroutineScope(Job())
        val screen = CoroutineScope(Dispatchers.Default) // stands in for viewModelScope
        val caller = screen.launch { reconnect(session.coroutineContext, c) }
        delay(350.milliseconds)
        if (target == "caller") caller.cancel() else session.cancel()
        val before = c.attempts.get()
        val done = withTimeoutOrNull(1.seconds) { caller.join() } != null
        println("$label, cancel $target: completed=$done, " +
            "attempts after cancel=${c.attempts.get() - before}, swallowed=${c.swallowed.get()}")
    }
}

object Pitfalls {
    @JvmStatic
    fun main(args: Array<String>) {
        // One shape per process: leaked spinning loops would starve the next run.
        if (args.first() == "old") check("3.6.2 shape", ::reconnectOld)
        else check("3.6.3 shape", ::reconnectNew)
        kotlin.system.exitProcess(0)
    }
}
```

```text
$ gradle -q run -Pmain=Pitfalls --args=old
3.6.2 shape, cancel caller: completed=false, attempts after cancel=10, swallowed=0
3.6.2 shape, cancel session: completed=false, attempts after cancel=0, swallowed=2212136
$ gradle -q run -Pmain=Pitfalls --args=new
3.6.3 shape, cancel caller: completed=true, attempts after cancel=0, swallowed=0
3.6.3 shape, cancel session: completed=true, attempts after cancel=0, swallowed=0
```

3.6.2 방식에서는 호출자를 취소해도 루프에 아무 영향이 없었고, 루프는 1초 동안 시도를 10번 더 했습니다. 세션을 취소하면 루프가 바쁜 헛돌기로 바뀌어 1초 동안 `CancellationException`을 약 220만 개 삼켰습니다(여러 번 실행했을 때 60만~240만 개). 3.6.3 방식에서는 어느 쪽을 취소하든 호출자가 바로 끝납니다.

## 3.6.3의 수정

수정([태그 3.6.3의 소스](https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt), 태그 3.6.2와 비교)은 루프를 새 함수 `reconnect()`로 분리하고, 그것을 시작하는 방법을 바꿨습니다.

```kotlin
    private suspend fun doReconnection() = coroutineScope {
        val sessionContext = this@DefaultClientSSESession.coroutineContext
        val handle = sessionContext.job.invokeOnCompletion { cause ->
            val cause = cause as? CancellationException ?: CancellationException("SSE session was cancelled", cause)
            this@coroutineScope.cancel(cause)
        }
        try {
            withContext(sessionContext.minusKey(Job)) {
                reconnect()
            }
        } finally {
            handle.dispose()
        }
    }
```

`reconnect()` 안의 catch 블록은 이제 취소 여부부터 확인합니다.

```kotlin
            } catch (cause: SSEClientException) {
                throw cause
            } catch (cause: Throwable) {
                currentCoroutineContext().ensureActive()
                if (retries == maxReconnectionAttempts) {
                    LOGGER.trace {
                        "Max retries ($maxReconnectionAttempts) reached for SSE reconnection, closing session"
                    }
                    throw cause
                }
                LOGGER.trace { "SSE reconnection attempt ${retries + 1} failed" }
                retries++
            }
```

세 부분으로 나눠 볼 수 있습니다.

1. **`coroutineScope`가 루프를 호출자의 자식으로 만듭니다.** `viewModelScope`가 취소되면 루프도 취소됩니다. 첫 번째 증상은 이것으로 해결됩니다.
2. **`withContext(sessionContext.minusKey(Job))`는 세션의 다른 컨텍스트 요소는 유지하고 `Job`만 뺍니다.** 이제 새 코루틴의 부모는 호출자의 `Job`이고, KDoc이 요구하는 모양이 됩니다. 세션이 끝날 때도 멈춰야 하므로, 세션 `Job`의 `invokeOnCompletion`이 `coroutineScope`를 취소하고, `finally { handle.dispose() }`가 그 핸들러를 제거해서 재연결이 반복되어도 세션 `Job`에 핸들러가 쌓이지 않게 합니다. `withContext` KDoc은 같은 결과를 얻는 다른 방법(따라가려는 스코프에서 `async`를 띄우고 `await`하기)을 제안하는데, Ktor는 완료 핸들러로 해결했습니다.
3. **catch 블록 첫 줄의 `currentCoroutineContext().ensureActive()`.** 코루틴이 취소된 상태라면 이 호출이 `CancellationException`을 다시 던지므로, 루프가 취소를 실패한 시도로 세는 일이 없어집니다. 코루틴이 아직 활성 상태인데 다른 곳에서 온 `CancellationException`은 여전히 일반 실패로 처리됩니다. 이것이 `if (cause is CancellationException) throw cause`보다 `ensureActive()`를 권하는 흔한 근거입니다.

## 당장 업그레이드할 수 없다면

예전 3.x 버전에 묶여 있다면 `maxReconnectionAttempts`를 기본값 0으로 두고, 재연결을 직접 `Flow`로 구현하세요. `retryWhen`은 collector 자신이 취소된 경우에는 재시도하지 않으므로, collect하는 코루틴을 취소하면 루프도 멈춥니다. 플러그인이 자동으로 붙여 주던 `Last-Event-ID`는 사라지니 예제에서 다시 붙였습니다.

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.engine.okhttp.OkHttp
import io.ktor.client.plugins.sse.SSE
import io.ktor.client.plugins.sse.SSEClientException
import io.ktor.client.plugins.sse.sse
import io.ktor.http.HttpHeaders
import io.ktor.sse.ServerSentEvent
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.cancel
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.channelFlow
import kotlinx.coroutines.flow.retryWhen
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.withTimeoutOrNull
import kotlinx.io.IOException
import kotlin.time.Duration
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

class StreamEnded : IOException("server closed the event stream")

// Reconnect in your own Flow instead of inside the SSE plugin.
// The plugin keeps its default maxReconnectionAttempts = 0.
fun HttpClient.eventStream(url: String, retryDelay: Duration): Flow<ServerSentEvent> {
    var lastEventId: String? = null
    return channelFlow {
        sse(url, request = { lastEventId?.let { headers.append(HttpHeaders.LastEventID, it) } }) {
            incoming.collect { event ->
                event.id?.let { lastEventId = it }
                send(event)
            }
        }
        throw StreamEnded()
    }.retryWhen { cause, _ ->
        val retry = cause is StreamEnded ||
            (cause is SSEClientException && cause.cause is IOException)
        if (retry) delay(retryDelay)
        retry
    }
}

object Workaround {
    @JvmStatic
    fun main(args: Array<String>): Unit = runBlocking {
        FlakyOrigin().use { origin ->
            val client = HttpClient(OkHttp) { install(SSE) }
            val scope = CoroutineScope(Dispatchers.Default)
            val first = CompletableDeferred<Unit>()
            val job = scope.launch {
                client.eventStream(origin.url, 200.milliseconds).collect { first.complete(Unit) }
            }
            first.await()
            delay(1.seconds)

            val before = origin.connections.get()
            job.cancel()
            val completed = withTimeoutOrNull(3.seconds) { job.join() } != null
            println("own retry loop: job completed=$completed, " +
                "connection attempts in the 3 s after cancel()=${origin.connections.get() - before}, " +
                "attempts before cancel()=$before")
            scope.cancel()
            client.close()
        }
    }
}
```

```text
$ gradle -q run -PktorVersion=3.6.2 -Pmain=Workaround
own retry loop: job completed=true, connection attempts in the 3 s after cancel()=0, attempts before cancel()=5
$ gradle -q run -PktorVersion=3.6.3 -Pmain=Workaround
own retry loop: job completed=true, connection attempts in the 3 s after cancel()=0, attempts before cancel()=5
```

두 버전에서 똑같이 동작합니다. 별도 디버그 실행에서 첫 이벤트 이후의 재연결 요청에는 `Last-Event-ID: 1`이 붙어 있었습니다. 응답을 받기 전에 실패한 연결은 `java.io.IOException`을 cause로 가진 `SSEClientException`으로 올라왔고, 그래서 재시도 조건이 `cause.cause`를 봅니다. 두 가지를 덧붙이면 다음과 같습니다.

- `channelFlow`를 써서 SSE를 읽는 쪽과 collector 사이에 버퍼를 두었습니다. 3.6.3의 `sse { }`는 블록을 호출한 코루틴 안에서 실행하므로(`builders.kt`의 `serverSentEvents` 참고) 일반 `flow { }`로도 될 것으로 보이지만, 제가 실행한 것은 `channelFlow` 버전뿐입니다.
- 재시도 조건은 일부러 I/O cause가 없는 `SSEClientException`, 예를 들어 잘못된 상태 코드나 content type에서는 재시도하지 않습니다. 백오프와 횟수 제한은 서버 사정에 맞게 추가하세요.

## 트레이드오프와 한계

- **시도 횟수 제한이 피해를 줄입니다.** `maxReconnectionAttempts = 4`, 200 ms로 3.6.2에서 프로브를 돌려 보니 취소 후 연결 시도가 3번 더 있었고, `join()`은 550 ms 뒤에 돌아왔습니다. "영원히 재연결"을 원해서 큰 값이나 `Int.MAX_VALUE`를 넣었을 때 누수가 커집니다.
- **실행하지 않은 것.** 기기, TLS, HTTP/2에서는 아무것도 실행하지 않았습니다. Android(`HttpURLConnection`), CIO, Darwin 엔진도 테스트하지 않았습니다. 배터리나 라디오 wake-up도 측정하지 않았습니다. "누수된 시도 하나하나가 백그라운드 네트워크 요청"이라는 점은 연결 수에서 나온 것이지만, 휴대폰에서의 배터리 비용은 측정하지 않았습니다.
- **Android에서의 스레드 사용.** 헛도는 경우에는 `Dispatchers.Default` 워커 하나를 차지합니다. 코어가 적은 휴대폰에서는 `Default`를 쓰는 다른 모든 코루틴이 느려집니다. 이는 위의 측정에서 나온 추론이고, 기기에서 테스트한 것은 아닙니다.
- **수정은 호출자나 세션을 취소한다는 전제입니다.** `client.close()`를 호출하고 그것으로 collect가 끝나리라 기대하는 코드는 3.6.3에서도 확인해 보세요. 저는 취소 경로만 테스트했습니다.

## 정리

- SSE 클라이언트에서 `maxReconnectionAttempts > 0`을 쓴다면 Ktor 3.6.3으로 올리세요. 3.6.2에서는 서버에 닿을 수 없는 동안 `viewModelScope`를 취소해도 재연결 루프가 멈추지 않았고, `session.cancel()`은 바쁜 헛돌기를 일으켰습니다.
- 내 코드에서 `withContext(someScope.coroutineContext)`나 `withContext(job)`를 찾아보세요. `withContext`에 `Job`을 넘기면 블록이 호출자의 취소와 끊어집니다. KDoc은 이것이 지원되는 패턴이 아니라고 말합니다.
- suspend 호출을 감싼 재시도 루프라면, 넓은 `catch`의 첫 줄을 `currentCoroutineContext().ensureActive()`로 하거나 `IOException`처럼 좁은 타입을 잡으세요.
- 재연결을 직접 만든다면 취소를 건드리지 않는 `retryWhen` 같은 `Flow` 연산자로 만드세요.
- 이런 테스트는 비용이 적습니다. 연결을 받고 바로 닫는 `ServerSocket`, 카운터 하나, 그리고 `withTimeoutOrNull { job.join() }`이면 충분합니다.

## 참고 자료

- Ktor changelog, 3.6.3 ("Published 16 December"), KTOR-10196 포함: https://raw.githubusercontent.com/ktorio/ktor/main/CHANGELOG.md
- KTOR-10196, "SSE: Canceling the collector or the session doesn't stop the reconnection loop" (2026년 11월 25일 생성, 영향 버전 3.6.1, 3.6.3에서 수정): https://youtrack.jetbrains.com/issue/KTOR-10196
- 태그 3.6.2의 `DefaultClientSSESession.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.2/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt
- 태그 3.6.3의 `DefaultClientSSESession.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt
- Ktor 문서, 클라이언트의 Server-Sent Events (`maxReconnectionAttempts`, `reconnectionTime`): https://ktor.io/docs/client-server-sent-events.html
- Ktor 문서, 클라이언트 엔진 (Android용 OkHttp, Android 엔진): https://ktor.io/docs/client-engines.html
- kotlinx.coroutines `withContext` API 레퍼런스 ("It is incorrect to pass a Job element there"): https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/with-context.html
- Android Developers, "Use Kotlin coroutines with lifecycle-aware components" (ViewModel이 clear되면 `viewModelScope`가 취소됨): https://developer.android.com/topic/libraries/architecture/coroutines
- WHATWG HTML Standard, Server-sent events (`Last-Event-ID`, 재연결): https://html.spec.whatwg.org/multipage/server-sent-events.html
