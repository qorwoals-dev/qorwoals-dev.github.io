---
title: "Ktor 3.6.3: the SSE reconnect loop that outlived viewModelScope, and the two coroutine mistakes behind it"
tags: [android, ktor, coroutines, server-sent-events]
---

Server-Sent Events are a common way for Android apps to receive a one-way stream: live scores, order status, or tokens from an LLM backend. With Ktor's client you collect the stream from a coroutine, usually one started in `viewModelScope`, and you expect that leaving the screen cancels the coroutine and stops the network traffic.

Ktor 3.6.3 (the changelog says "Published 16 December"; the artifacts reached Maven Central on December 17, 2026) fixes a case where that did not happen. [KTOR-10196](https://youtrack.jetbrains.com/issue/KTOR-10196) reads: "SSE: Canceling the collector or the session doesn't stop the reconnection loop." If you turned on the plugin's automatic reconnection and the server was unreachable when the user left the screen, the cancelled coroutine kept trying to reconnect in the background.

The bug is worth a closer look even if you never use SSE. The cause is two coroutine mistakes that are easy to make in any retry loop: running work in another scope's `Job` with `withContext`, and catching `Throwable` around a suspending call. This post reproduces the bug with a real AndroidX `ViewModel`, shows both mistakes in about 80 lines of plain coroutines code, explains the 3.6.3 fix, and gives a workaround if you can't upgrade yet.

## Versions and what I ran

| Item | Version |
|---|---|
| Ktor client | `ktor-client-okhttp` **3.6.2** (before) and **3.6.3** (after), OkHttp 5.5.1 underneath |
| kotlinx.coroutines | 1.11.0 (what Ktor 3.6.3 depends on) |
| AndroidX | `androidx.lifecycle:lifecycle-viewmodel` 2.11.1 (KMP artifact, desktop JVM variant) |
| Build | Kotlin Gradle plugin 2.5.0, Gradle 8.14.9, OpenJDK 21.0.13 |

Everything ran on the desktop JVM on a 2-vCPU Linux VM. `kotlinx-coroutines-swing` provides `Dispatchers.Main`, which the desktop `viewModelScope` needs. I did not run anything on a device or emulator, and I only tested the OkHttp engine. The issue's own reproduction uses the CIO engine, and the buggy code is in `ktor-client-core`, so the engine should not matter, but I did not check the others.

## Background: how the SSE plugin reconnects

The [Ktor SSE client docs](https://ktor.io/docs/client-server-sent-events.html) describe the switch: "To enable automatic reconnection, set `maxReconnectionAttempts` to a value greater than 0." Then: "If the connection to the server is lost, the client will wait for the specified `reconnectionTime` before attempting to reconnect. It will make up to the specified `maxReconnectionAttempts` to reestablish the connection." The default is 0, which means no reconnection. The reconnect request carries `Last-Event-ID` if the server sent event IDs, so the server can resume.

The loop lives in `DefaultClientSSESession`. When the current response body ends, the `incoming` flow calls `doReconnection()`, which waits, sends a new request, and swaps in the new body. I checked the sources jars: the same loop shape is in 3.1.0, 3.3.0, 3.5.0, 3.6.0 and 3.6.2. The issue lists 3.6.1 as the affected version, and I only ran 3.6.2.

The issue reports two symptoms:

- Cancelling the coroutine that collects `incoming` "has no effect. The job never completes, and reconnection requests keep reaching the server."
- "Calling `session.cancel()` stops new requests, but collection of `incoming` never completes."

## Reproducing it with a ViewModel

The test server below sends one event on the first connection and closes it. After that it acts as if it is down: it accepts every connection and closes it without a response. This is close to a phone that has lost connectivity, or a backend that is restarting. The client reconnects every 200 ms with no limit on attempts, and a `ViewModel` collects the stream in `viewModelScope`. `ViewModelStore.clear()` is what the framework calls when the screen goes away for good, and it cancels `viewModelScope`.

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

Output (JVM start-up noise removed):

```text
$ gradle -q run -PktorVersion=3.6.2
viewModelScope cancelled: job completed=false, connection attempts in the 3 s after clear()=15
session.cancel(): collector completed=false, connection attempts in the 3 s after cancel()=0
$ gradle -q run -PktorVersion=3.6.3
viewModelScope cancelled: job completed=true, connection attempts in the 3 s after clear()=0
session.cancel(): collector completed=true, connection attempts in the 3 s after cancel()=0
```

On 3.6.2 the job did not complete after `clear()`, and the client opened 15 more connections in the next three seconds, one per `reconnectionTime`. On 3.6.3 the job completes and nothing more reaches the server.

The second case is worse than the line suggests. A separate probe measured the process's CPU time during the three seconds after `session.cancel()` on 3.6.2: 3,350 ms, which is more than one core's worth on this 2-vCPU machine. A thread dump taken at that point showed a `Dispatchers.Default` worker inside `DefaultClientSSESession$doReconnection`. On 3.6.3 the same probe measured 0 ms. I also checked two more details on 3.6.2:

- After the collector is cancelled, `client.close()` stopped the new connections in my run, but the job still did not complete.
- If the server comes back, the cancelled job does complete: the next reconnect succeeds, and the flow's next `emit` sees that the collector is cancelled. In my probe that took 161 ms after the server was back. So the leak lasts as long as the server stays unreachable, which on a phone in a tunnel can be a long time.

## What 3.6.2 does

This is `doReconnection()` from the 3.6.2 sources, unchanged:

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

`DefaultClientSSESession` is itself a `CoroutineScope`, so `coroutineContext` on the second line is the session's context, not the caller's. The session's context has its own `Job`. That gives two mistakes.

**Mistake 1: `withContext` with someone else's `Job`.** The `withContext` KDoc in kotlinx.coroutines 1.11.0 is direct about this: "It is incorrect to pass a Job element there, unless it is NonCancellable, as this breaks structured concurrency." It also says what happens if you do: "If context contains a Job element, it will be the parent of the new coroutine, and the lifecycle of the new coroutine will not be tied to the currentCoroutineContext at all." One of the listed consequences is "If the currentCoroutineContext is cancelled, the new coroutine will not be affected." `withContext` still waits for the block to finish, so the caller (the `viewModelScope` coroutine) is cancelled but stuck. It can't complete until the session's loop returns. That is the first symptom.

**Mistake 2: `catch (cause: Throwable)` around `delay()`.** When a coroutine is cancelled, `delay()` and other suspending calls throw `CancellationException`. This loop catches it as if it were a failed connection, adds one to `retries`, and goes around again. Once the session's `Job` is cancelled (by `session.cancel()`), every `delay()` throws immediately. The loop then spins without suspending until it reaches `maxReconnectionAttempts`. That is the second symptom, and the CPU I measured. It only stops sending requests because each pass throws before it gets to `execute`.

## The same two mistakes, without Ktor

Both mistakes have nothing to do with HTTP, so here they are in plain coroutines code. `retryLoop` has the plugin's shape. `reconnectOld` runs it the 3.6.2 way, and `reconnectNew` the 3.6.3 way (described in the next section). Each shape runs in its own process, because a loop that never suspends holds a `Dispatchers.Default` thread, and with only two threads it would starve the next test.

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

With the 3.6.2 shape, cancelling the caller has no effect on the loop, which made 10 more attempts in one second. Cancelling the session turns the loop into a busy spin that swallowed about 2.2 million `CancellationException`s in one second (between 0.6 and 2.4 million across my runs). With the 3.6.3 shape, both kinds of cancellation finish the caller at once.

## The 3.6.3 fix

The fix ([source at tag 3.6.3](https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt), compared with tag 3.6.2) splits the loop into a new `reconnect()` function and changes how it is started:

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

Inside `reconnect()`, the catch block now checks for cancellation first:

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

There are three parts:

1. **`coroutineScope` makes the loop a child of the caller.** If `viewModelScope` is cancelled, the loop is cancelled too. This fixes the first symptom.
2. **`withContext(sessionContext.minusKey(Job))` keeps the session's other context elements but not its `Job`.** The new coroutine's parent is now the caller's `Job`, which is what the KDoc asks for. To still stop when the session ends, `invokeOnCompletion` on the session's `Job` cancels the `coroutineScope`, and `finally { handle.dispose() }` removes that handler so it doesn't pile up on the session's `Job` across reconnects. The `withContext` KDoc suggests a different way to get the same result (an `async` in the scope you want to follow, then `await`). The Ktor change does it with a completion handler.
3. **`currentCoroutineContext().ensureActive()` at the top of the catch block.** If the coroutine was cancelled, this throws `CancellationException` again, and the loop never counts cancellation as a failed attempt. A `CancellationException` from somewhere else, while the coroutine is still active, is still treated as an ordinary failure. That is the usual argument for `ensureActive()` over `if (cause is CancellationException) throw cause`.

## If you can't upgrade yet

If you are stuck on an older 3.x release, leave `maxReconnectionAttempts` at its default of 0 and reconnect in your own `Flow`. `retryWhen` does not retry when the collector itself is cancelled, so cancelling the collecting coroutine stops the loop. You lose the plugin's automatic `Last-Event-ID`, so the example adds it back:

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

It behaves the same on both versions. In a separate debug run, reconnects after the first event carried `Last-Event-ID: 1`. A connection that fails before any response arrived as `SSEClientException` with a `java.io.IOException` cause, which is why the retry predicate looks at `cause.cause`. Two notes:

- I used `channelFlow`, which puts a buffer between the SSE reader and your collector. In 3.6.3, `sse { }` runs its block in the calling coroutine (see `serverSentEvents` in `builders.kt`), so a plain `flow { }` should also work, but I only ran the `channelFlow` version.
- The predicate deliberately does not retry on an `SSEClientException` without an I/O cause, such as a wrong status code or content type. Add backoff and a limit that make sense for your server.

## Trade-offs and limits

- **A limit on attempts bounds the damage.** With `maxReconnectionAttempts = 4` and 200 ms, a probe on 3.6.2 made 3 more connection attempts after cancellation, and `join()` returned after 550 ms. The leak gets worse with high or `Int.MAX_VALUE` limits, which is what people set when they want "reconnect forever".
- **What I didn't run.** I didn't run anything on a device, over TLS, or with HTTP/2. I didn't test the Android (`HttpURLConnection`), CIO or Darwin engines. I didn't measure battery or radio wake-ups. "Every leaked attempt is a network request in the background" follows from the connection counts, but its battery cost on a phone is not measured.
- **Thread usage on Android.** The spinning case occupies a `Dispatchers.Default` worker. On a phone with few cores that slows down every other coroutine that uses `Default`. This follows from the measurement above, not from a device test.
- **The fix assumes you cancel either the caller or the session.** Code that calls `client.close()` and expects that to end collection should be checked on 3.6.3 too. I only tested the cancel paths.

## Takeaways

- Upgrade to Ktor 3.6.3 if you use `maxReconnectionAttempts > 0` with the SSE client. In 3.6.2, a cancelled `viewModelScope` did not stop the reconnect loop while the server was unreachable, and `session.cancel()` caused a busy spin.
- Search your own code for `withContext(someScope.coroutineContext)` and `withContext(job)`. Passing a `Job` to `withContext` disconnects the block from the caller's cancellation. The KDoc says this is not a supported pattern.
- In any retry loop around suspending calls, make the first line of a broad `catch` `currentCoroutineContext().ensureActive()`, or catch a narrower type such as `IOException`.
- If you write your own reconnection, build it from `Flow` operators like `retryWhen`, which leave cancellation alone.
- Tests for this are cheap: a `ServerSocket` that accepts and closes, a counter, and `withTimeoutOrNull { job.join() }`.

## References

- Ktor changelog, 3.6.3 ("Published 16 December"), listing KTOR-10196: https://raw.githubusercontent.com/ktorio/ktor/main/CHANGELOG.md
- KTOR-10196, "SSE: Canceling the collector or the session doesn't stop the reconnection loop" (created November 25, 2026; affected 3.6.1; fixed in 3.6.3): https://youtrack.jetbrains.com/issue/KTOR-10196
- `DefaultClientSSESession.kt` at tag 3.6.2: https://raw.githubusercontent.com/ktorio/ktor/3.6.2/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt
- `DefaultClientSSESession.kt` at tag 3.6.3: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/plugins/sse/DefaultClientSSESession.kt
- Ktor docs, Server-Sent Events in the client (`maxReconnectionAttempts`, `reconnectionTime`): https://ktor.io/docs/client-server-sent-events.html
- Ktor docs, client engines (OkHttp and Android engines for Android): https://ktor.io/docs/client-engines.html
- kotlinx.coroutines `withContext` API reference ("It is incorrect to pass a Job element there"): https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/with-context.html
- Android Developers, "Use Kotlin coroutines with lifecycle-aware components" (`viewModelScope` is cancelled when the ViewModel is cleared): https://developer.android.com/topic/libraries/architecture/coroutines
- WHATWG HTML Standard, Server-sent events (`Last-Event-ID`, reconnection): https://html.spec.whatwg.org/multipage/server-sent-events.html
