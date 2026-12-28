---
title: "Ktor 3.6.3 and the 304 that carries a Content-Length: fixing ETag revalidation on Android's OkHttp engine"
tags: [android, ktor, okhttp, http-caching]
---

If your Android app talks to its backend through the Ktor client, there is a good chance it runs on the OkHttp engine, and a fair chance it uses ETags: either through Ktor's `HttpCache` plugin or through a hand-written `If-None-Match` in an offline-first repository. Ktor 3.6.3, published to Maven Central on 17 December 2026 (its changelog entry says 16 December), fixes three bugs that all start from the same server reply: a `304 Not Modified` whose headers say a body follows. On Ktor 3.6.2 with OkHttp (the issues list 3.6.0 as the affected version), that reply makes the call hang until a timeout. With `HttpCache` installed, every revalidation of a cached response does the same.

This post explains why such a reply is legal, what each layer (OkHttp, the Ktor engine, Ktor core, `ContentEncoding`) did with it, and shows a small JVM harness that reproduces the failures on 3.6.2 and the fixes on 3.6.3. It also covers a cost that 3.6.3 does not remove, a workaround for apps that cannot upgrade yet, and one `HttpCache` pitfall that the upgrade turns from a hang into an exception.

## Background: a 304 is allowed to carry Content-Length

A conditional GET sends a validator (`If-None-Match: "v1"`). If the resource has not changed, the server answers `304 Not Modified` with no body, and the client reuses what it has. RFC 9110 §8.6 says:

> A server MAY send a Content-Length header field in a 304 (Not Modified) response to a conditional GET request (Section 15.4.5); a server MUST NOT send Content-Length in such a response unless its field value equals the decimal number of octets that would have been sent in the content of a 200 (OK) response to the same request.

So `Content-Length: 42` on a 304 means "the 200 would have been 42 bytes", not "42 bytes follow". RFC 9112 §6.3 makes the framing rule explicit:

> Any response to a HEAD request and any response with a 1xx (Informational), 204 (No Content), or 304 (Not Modified) status code is always terminated by the first empty line after the header fields, regardless of the header fields present in the message, and thus cannot contain a message body or trailer section.

The same applies to `Content-Encoding`: the KTOR-9934 report says the GitHub REST API answers a conditional request with a 304 that has `content-encoding: gzip` and no body.

## What went wrong, layer by layer

The three Ktor issues fixed in 3.6.3 split the problem by layer.

**OkHttp itself honours the header.** In OkHttp 5.5.1, `Response.promisesBody()` returns `false` for 304 only when there is no `Content-Length` and no chunked encoding. The source comment explains: "If the Content-Length or Transfer-Encoding headers disagree with the response code, the response is malformed. For best compatibility, we honor the headers." So for `304` + `Content-Length: 42`, OkHttp hands out a `ResponseBody` whose source expects 42 bytes.

**Ktor's OkHttp engine read that body (KTOR-9937).** Up to 3.6.2, `OkHttpEngine` always copied `body.source()` into the Ktor response channel. On a keep-alive connection the 42 bytes never arrive, so the read blocks until a timeout; if the server closes the connection, it fails with `unexpected end of stream`. In 3.6.3, the engine checks a new `Response.mayHaveBody()` helper (false for HEAD, 1xx, 204 and 304) and uses `ByteReadChannel.Empty` instead of reading.

**Ktor core checked the length (KTOR-9936).** When the client saves a body, `SavedCall` calls `checkContentLength`. Before 3.6.3 that check was skipped only for HEAD requests, so other engines (the issue lists Apache, Apache5, CIO, Android and Java on the JVM) failed with `Content-Length mismatch: expected 42 bytes, but received 0 bytes`. In 3.6.3 a new overload takes the status code and returns early for 1xx, 204 and 304. The issue names the main impact directly: `HttpCache` revalidation fails when the server's 304 repeats the cached response's `Content-Length`.

**`ContentEncoding` tried to inflate nothing (KTOR-9934).** With `install(ContentEncoding) { gzip() }`, the plugin skipped decoding only when `Content-Length` was 0, or absent on a HEAD response. A 304 with `Content-Encoding: gzip` and no length went to the gzip decoder, which threw `Not enough data available, required 10 bytes but only 0 available`. In 3.6.3 the plugin has its own `mayHaveBody()` check with the same status rules.

## Reproducing it on the JVM

I wanted to see each failure and each fix rather than trust the issue text, so I wrote a harness that runs the same client code against Ktor 3.6.2 and 3.6.3. It does not need a device: the OkHttp engine is the same artifact on the JVM and on Android. Ktor's engine documentation lists OkHttp and Android as the engines for Android, and CIO as multiplatform; I ran OkHttp and CIO.

The server is a raw socket, because the point is to send exactly the bytes a real origin may send:

```kotlin
import java.io.BufferedReader
import java.io.InputStreamReader
import java.net.InetAddress
import java.net.ServerSocket
import java.net.Socket
import java.util.concurrent.atomic.AtomicInteger
import kotlin.concurrent.thread

// A tiny HTTP/1.1 origin that writes raw bytes, so it can send a 304
// with the Content-Length of the 200 it stands for (RFC 9110 §8.6).
class FakeOrigin : AutoCloseable {
    val body = "{\"id\":7,\"title\":\"Hello, conditional GETs\"}" // 42 bytes
    val conditionalHits = AtomicInteger()
    val connections = AtomicInteger()
    private val server = ServerSocket(0, 50, InetAddress.getLoopbackAddress())
    val baseUrl = "http://127.0.0.1:${server.localPort}"

    init {
        check(body.toByteArray().size == 42)
        thread(isDaemon = true) {
            while (!server.isClosed) {
                val socket = runCatching { server.accept() }.getOrNull() ?: break
                connections.incrementAndGet()
                thread(isDaemon = true) { serve(socket) }
            }
        }
    }

    private fun serve(socket: Socket): Unit = socket.use {
        val reader = BufferedReader(InputStreamReader(it.getInputStream(), Charsets.ISO_8859_1))
        val out = it.getOutputStream()
        while (true) { // keep-alive: answer requests until the client closes
            val requestLine = reader.readLine() ?: return
            val headers = generateSequence { reader.readLine()?.takeIf(String::isNotEmpty) }
                .associate { line -> line.substringBefore(':').lowercase() to line.substringAfter(':').trim() }
            val path = requestLine.split(' ')[1]
            val etagMatches = headers["if-none-match"] == "\"v1\""
            if (path == "/article" && etagMatches) conditionalHits.incrementAndGet()
            val response = when {
                path == "/plain-304" ->
                    "HTTP/1.1 304 Not Modified\r\nETag: \"v1\"\r\nContent-Length: 42\r\n\r\n"
                path == "/gzip-304" ->
                    "HTTP/1.1 304 Not Modified\r\nETag: \"v1\"\r\nContent-Encoding: gzip\r\n\r\n"
                etagMatches -> // /article, revalidation
                    "HTTP/1.1 304 Not Modified\r\nETag: \"v1\"\r\nCache-Control: no-cache\r\n" +
                        "Content-Length: 42\r\n\r\n"
                else -> // /article, first fetch
                    "HTTP/1.1 200 OK\r\nETag: \"v1\"\r\nCache-Control: no-cache\r\n" +
                        "Content-Type: application/json\r\nContent-Length: 42\r\n\r\n$body"
            }
            out.write(response.toByteArray(Charsets.ISO_8859_1))
            out.flush()
        }
    }

    override fun close() = server.close()
}
```

`/article` behaves like a typical API: the first GET gets a 200 with an ETag and `Cache-Control: no-cache` (so the client must revalidate every time), and a matching `If-None-Match` gets a 304 that repeats `Content-Length: 42`. `/plain-304` is the same 304 without the cache, and `/gzip-304` is the GitHub-style 304 with `Content-Encoding: gzip`.

The client side runs three scenarios per engine, each with a 3-second `HttpTimeout` request timeout so a hang shows up as an exception:

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.engine.HttpClientEngineFactory
import io.ktor.client.engine.cio.CIO
import io.ktor.client.engine.okhttp.OkHttp
import io.ktor.client.plugins.HttpTimeout
import io.ktor.client.plugins.cache.HttpCache
import io.ktor.client.plugins.compression.ContentEncoding
import io.ktor.client.request.get
import io.ktor.client.request.header
import io.ktor.client.statement.HttpResponse
import io.ktor.client.statement.bodyAsText
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.withTimeout
import kotlin.time.measureTimedValue

fun main() = runBlocking {
    println("Ktor ${System.getProperty("ktor.version")}")
    val engines = listOf<Pair<String, HttpClientEngineFactory<*>>>("OkHttp" to OkHttp, "CIO" to CIO)
    for ((name, engine) in engines) {
        // 1. A bare conditional GET answered by "304 + Content-Length: 42"
        FakeOrigin().use { origin ->
            HttpClient(engine) { install(HttpTimeout) { requestTimeoutMillis = 3_000 } }.use { client ->
                report("$name plain 304") {
                    client.get("${origin.baseUrl}/plain-304") { header("If-None-Match", "\"v1\"") }
                }
            }
        }
        // 2. HttpCache: fill once, then revalidate three times
        FakeOrigin().use { origin ->
            HttpClient(engine) {
                install(HttpCache)
                install(HttpTimeout) { requestTimeoutMillis = 3_000 }
            }.use { client ->
                report("$name cache fill") { client.get("${origin.baseUrl}/article") }
                report("$name revalidate #1") { client.get("${origin.baseUrl}/article") }
                report("$name revalidate #2") { client.get("${origin.baseUrl}/article") }
                report("$name revalidate #3") { client.get("${origin.baseUrl}/article") }
            }
            println("  server: ${origin.conditionalHits} conditional GETs, ${origin.connections} connections")
        }
        // 3. ContentEncoding + "304 + Content-Encoding: gzip", no Content-Length
        FakeOrigin().use { origin ->
            HttpClient(engine) {
                install(ContentEncoding) { gzip() }
                install(HttpTimeout) { requestTimeoutMillis = 3_000 }
            }.use { client ->
                report("$name gzip 304") {
                    client.get("${origin.baseUrl}/gzip-304") { header("If-None-Match", "\"v1\"") }
                }
            }
        }
    }
}

suspend fun report(label: String, call: suspend () -> HttpResponse) {
    val (result, took) = measureTimedValue {
        runCatching { withTimeout(10_000) { call().let { it.status.value to it.bodyAsText() } } }
    }
    val outcome = result.fold(
        onSuccess = { (status, body) -> "status=$status body=${body.length} chars" },
        onFailure = { e -> "${e::class.simpleName}: ${e.message?.lineSequence()?.first()}" },
    )
    println("  $label: $outcome (${took.inWholeMilliseconds} ms)")
}
```

The build switches Ktor versions with a Gradle property:

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

val ktorVersion = providers.gradleProperty("ktorVersion").getOrElse("3.6.3")

dependencies {
    implementation("io.ktor:ktor-client-okhttp:$ktorVersion")
    implementation("io.ktor:ktor-client-cio:$ktorVersion")
    implementation("io.ktor:ktor-client-encoding:$ktorVersion")
    runtimeOnly("org.slf4j:slf4j-nop:2.0.20")
}

kotlin { jvmToolchain(21) }

application {
    mainClass.set("MainKt")
    applicationDefaultJvmArgs = listOf("-Dktor.version=$ktorVersion")
}

tasks.register<JavaExec>("runWorkaround") {
    classpath = sourceSets["main"].runtimeClasspath
    mainClass.set("WorkaroundKt")
    jvmArgs("-Dktor.version=$ktorVersion")
}

tasks.register<JavaExec>("runPitfall") {
    classpath = sourceSets["main"].runtimeClasspath
    mainClass.set("PitfallKt")
    jvmArgs("-Dktor.version=$ktorVersion")
}
```

```bash
gradle -q run -PktorVersion=3.6.2
gradle -q run -PktorVersion=3.6.3
```

Output on 3.6.2 (ports and timings change on every run):

```text
Ktor 3.6.2
  OkHttp plain 304: HttpRequestTimeoutException: Request timeout has expired [url=http://127.0.0.1:38953/plain-304, request_timeout=3000 ms] (3080 ms)
  OkHttp cache fill: status=200 body=42 chars (30 ms)
  OkHttp revalidate #1: HttpRequestTimeoutException: Request timeout has expired [url=http://127.0.0.1:44789/article, request_timeout=3000 ms] (3008 ms)
  OkHttp revalidate #2: HttpRequestTimeoutException: Request timeout has expired [url=http://127.0.0.1:44789/article, request_timeout=3000 ms] (3008 ms)
  OkHttp revalidate #3: HttpRequestTimeoutException: Request timeout has expired [url=http://127.0.0.1:44789/article, request_timeout=3000 ms] (3004 ms)
  server: 3 conditional GETs, 3 connections
  OkHttp gzip 304: ClosedByteChannelException: Not enough data available, required 10 bytes but only 0 available (13 ms)
  CIO plain 304: IllegalStateException: Content-Length mismatch: expected 42 bytes, but received 0 bytes (68 ms)
  CIO cache fill: status=200 body=42 chars (9 ms)
  CIO revalidate #1: IllegalStateException: Content-Length mismatch: expected 42 bytes, but received 0 bytes (8 ms)
  CIO revalidate #2: IllegalStateException: Content-Length mismatch: expected 42 bytes, but received 0 bytes (5 ms)
  CIO revalidate #3: IllegalStateException: Content-Length mismatch: expected 42 bytes, but received 0 bytes (7 ms)
  server: 3 conditional GETs, 4 connections
  CIO gzip 304: ClosedByteChannelException: Not enough data available, required 10 bytes but only 0 available (8 ms)
```

Output on 3.6.3:

```text
Ktor 3.6.3
  OkHttp plain 304: status=304 body=0 chars (443 ms)
  OkHttp cache fill: status=200 body=42 chars (60 ms)
  OkHttp revalidate #1: status=200 body=42 chars (15 ms)
  OkHttp revalidate #2: status=200 body=42 chars (10 ms)
  OkHttp revalidate #3: status=200 body=42 chars (12 ms)
  server: 3 conditional GETs, 3 connections
  OkHttp gzip 304: status=304 body=0 chars (10 ms)
  CIO plain 304: status=304 body=0 chars (95 ms)
  CIO cache fill: status=200 body=42 chars (14 ms)
  CIO revalidate #1: status=200 body=42 chars (13 ms)
  CIO revalidate #2: status=200 body=42 chars (10 ms)
  CIO revalidate #3: status=200 body=42 chars (11 ms)
  server: 3 conditional GETs, 4 connections
  CIO gzip 304: status=304 body=0 chars (9 ms)
```

Each 3.6.2 failure matches its issue. With OkHttp, the plain 304 and every `HttpCache` revalidation wait for the full 3 seconds. With CIO they fail quickly with the `Content-Length mismatch`. Both engines fail in `ContentEncoding` on the gzip 304. On 3.6.3, every call returns: the plain 304 comes back as a 304 with an empty body, and `HttpCache` turns each 304 into the cached 200 with all 42 bytes. The server log line shows that the revalidations really reached the network (`3 conditional GETs`) and were not served from the cache without checking.

## The cost 3.6.3 does not remove: connection reuse

Look at the OkHttp `server:` line on 3.6.3: four requests (one fill, three revalidations) used three TCP connections. KTOR-9937 notes this: "After such a response, OkHttp does not reuse the connection, because it considers the declared body unread."

The OkHttp source shows the mechanism. Ktor 3.6.3 still closes the `ResponseBody`, in a coroutine that runs on the engine dispatcher after the call's job completes. Closing a fixed-length source with bytes remaining makes OkHttp try to discard them for `ExchangeCodec.DISCARD_STREAM_TIMEOUT_MILLIS` (100 ms). If that fails, it calls `noNewExchanges()`, and the connection is not used again. Your call returns at once, but the next request opens a new connection. Over HTTPS on a phone, that means a new TCP and TLS handshake after every 304.

As a control, I changed one line of the server so the revalidation 304 sends no `Content-Length` (the branch's final string becomes `"\r\n"`) and ran 3.6.3 again. The OkHttp line became:

```text
  server: 3 conditional GETs, 1 connections
```

So the full fix needs both sides. Upgrade the client so it stops hanging, and if you control the server, don't send `Content-Length` on 304 responses. RFC 9110 permits it, but OkHttp then treats the connection as unusable. I did not analyse CIO's connection counts (four connections in both versions), so I make no claim about CIO reuse.

## If you cannot upgrade yet: an OkHttp network interceptor

Moving to 3.6.3 is a patch-level change within 3.6.x, and it is the right fix. If something pins you to 3.6.2 for a while, a network interceptor can give Ktor the response it expects. It drops the body and the misleading headers on 304 and 204:

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.HttpClientConfig
import io.ktor.client.engine.okhttp.OkHttp
import io.ktor.client.engine.okhttp.OkHttpConfig
import io.ktor.client.plugins.HttpTimeout
import io.ktor.client.plugins.cache.HttpCache
import io.ktor.client.plugins.compression.ContentEncoding
import io.ktor.client.request.get
import io.ktor.client.request.header
import kotlinx.coroutines.runBlocking
import okhttp3.Interceptor
import okhttp3.ResponseBody.Companion.toResponseBody

// Only for apps that cannot move to Ktor 3.6.3 yet: give 304/204 responses
// an empty body and drop the headers that make Ktor 3.6.2 expect bytes.
val bodylessResponseFix = Interceptor { chain ->
    val response = chain.proceed(chain.request())
    if (response.code != 304 && response.code != 204) return@Interceptor response
    response.body.close() // waits up to 100 ms, then gives up on the connection
    response.newBuilder()
        .removeHeader("Content-Length")
        .removeHeader("Content-Encoding")
        .body("".toResponseBody(null))
        .build()
}

fun patchedClient(block: HttpClientConfig<OkHttpConfig>.() -> Unit) = HttpClient(OkHttp) {
    engine { addNetworkInterceptor(bodylessResponseFix) }
    install(HttpTimeout) { requestTimeoutMillis = 3_000 }
    block()
}

fun main() = runBlocking {
    println("Ktor ${System.getProperty("ktor.version")} + bodylessResponseFix")
    FakeOrigin().use { origin ->
        patchedClient {}.use { client ->
            report("plain 304") {
                client.get("${origin.baseUrl}/plain-304") { header("If-None-Match", "\"v1\"") }
            }
        }
        patchedClient { install(HttpCache) }.use { client ->
            report("cache fill") { client.get("${origin.baseUrl}/article") }
            report("revalidate") { client.get("${origin.baseUrl}/article") }
        }
        patchedClient { install(ContentEncoding) { gzip() } }.use { client ->
            report("gzip 304") {
                client.get("${origin.baseUrl}/gzip-304") { header("If-None-Match", "\"v1\"") }
            }
        }
    }
}
```

```bash
gradle -q runWorkaround -PktorVersion=3.6.2
```

```text
Ktor 3.6.2 + bodylessResponseFix
  plain 304: status=304 body=0 chars (392 ms)
  cache fill: status=200 body=42 chars (19 ms)
  revalidate: status=200 body=42 chars (110 ms)
  gzip 304: status=304 body=0 chars (6 ms)
```

All four calls succeed on 3.6.2. Note the 110 ms on `revalidate`: here the body is closed inside the interceptor, on the calling path, so the caller waits through the same 100 ms discard window that 3.6.3 moves into the background. The connection is still dropped afterwards. This is a temporary measure. It also strips `Content-Length` and `Content-Encoding` from every 304 and 204 the app sees, so remove it when you upgrade. I ran it only against this local server; I did not test it with HTTP/2 or with OkHttp's own `Cache`.

## A pitfall that 3.6.3 does not fix: HttpCache plus a hand-written ETag

Offline-first Android code often stores an ETag in Room or DataStore and sends `If-None-Match` itself. If the same `HttpClient` also has `HttpCache` installed, the plugin sees every 304 and tries to answer it from its own storage:

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.engine.okhttp.OkHttp
import io.ktor.client.plugins.cache.HttpCache
import io.ktor.client.request.get
import io.ktor.client.request.header
import kotlinx.coroutines.runBlocking

// HttpCache plus a hand-written If-None-Match for a URL it has never cached.
fun main() = runBlocking {
    println("Ktor ${System.getProperty("ktor.version")}")
    FakeOrigin().use { origin ->
        HttpClient(OkHttp) { install(HttpCache) }.use { client ->
            report("manual ETag") {
                client.get("${origin.baseUrl}/plain-304") { header("If-None-Match", "\"v1\"") }
            }
        }
    }
}
```

```text
Ktor 3.6.2
  manual ETag: TimeoutCancellationException: Timed out waiting for 10000 ms (10006 ms)
```

```text
Ktor 3.6.3
  manual ETag: InvalidCacheStateException: The entry for url: http://127.0.0.1:46563/plain-304 was removed from cache (242 ms)
```

On 3.6.2 the call hangs on the OkHttp body read (here my 10-second `withTimeout` in `report` ends it). On 3.6.3 it fails at once with `InvalidCacheStateException`. In the 3.6.3 source, `refreshNotModifiedResponse` throws it when `findAndRefresh` finds no cached entry for the 304. That is reasonable: the plugin cannot invent a body it never stored. But after the upgrade, code that never saw this exception will see it. Pick one owner for validators per client. Either let `HttpCache` manage ETags, or keep your own and use a client without `HttpCache` for those endpoints.

## Trade-offs and limits of what I checked

- **What ran:** OpenJDK 21.0.13.1, Gradle 8.14.9, Kotlin Gradle plugin 2.5.0 (Kotlin/JVM, no AGP), Ktor 3.6.2 and 3.6.3 with the OkHttp and CIO engines. The 3.6.3 `ktor-client-okhttp` POM depends on OkHttp 5.5.1 and kotlinx-coroutines 1.11.0. Dependencies were resolved from Google's Maven Central mirror. Every output block above was copied from a real run; I removed only the JVM's `Picked up JAVA_TOOL_OPTIONS` lines.
- **What did not run:** nothing ran on an Android device or emulator, over TLS, or over HTTP/2. I did not test the Android (`HttpURLConnection`) engine. The issue reports the `Content-Length mismatch` for it on the JVM, which is not the same as Android's platform implementation.
- **Behaviour without `HttpTimeout`:** on 3.6.2 with OkHttp, how long the hang lasts depends on whatever socket or call timeouts your client has. I only measured it with a 3-second request timeout.
- **Timings** in the outputs come from one run on a loopback socket. They show "hangs for the timeout" against "returns at once", not real network latency. The first call in each run includes client warm-up.

## Takeaways

- A `304` with `Content-Length` (or `Content-Encoding`) is valid HTTP. On Ktor 3.6.2 with OkHttp it hangs until a timeout, and with `HttpCache` installed every revalidation does the same.
- Ktor 3.6.3 fixes it in three places: the OkHttp engine no longer reads bodies for HEAD/1xx/204/304, `checkContentLength` skips those statuses, and `ContentEncoding` no longer decodes them. Upgrade if your app uses ETags or `HttpCache`.
- OkHttp still drops the connection after such a 304, so each revalidation costs a new connection. If you own the server, leave `Content-Length` off 304 responses.
- Don't combine `HttpCache` with hand-written `If-None-Match` on the same client. After 3.6.3 that fails fast with `InvalidCacheStateException`.
- A small raw-socket origin on the JVM is enough to test these framing edge cases for your own client setup before they show up in production.

## References

- Ktor changelog, 3.6.3 section (KTOR-9937, KTOR-9936, KTOR-9934): https://raw.githubusercontent.com/ktorio/ktor/main/CHANGELOG.md
- KTOR-9937, OkHttp: reading a 304 response with non-zero Content-Length hangs until timeout: https://youtrack.jetbrains.com/issue/KTOR-9937
- KTOR-9936, "Content-Length mismatch" on a 304 response with non-zero Content-Length: https://youtrack.jetbrains.com/issue/KTOR-9936
- KTOR-9934, ContentEncoding fails on 304, 204 and HEAD responses with Content-Encoding: https://youtrack.jetbrains.com/issue/KTOR-9934
- Ktor 3.6.3 `OkHttpEngine.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-okhttp/jvm/src/io/ktor/client/engine/okhttp/OkHttpEngine.kt
- Ktor 3.6.3 `SavedCall.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/call/SavedCall.kt
- OkHttp 5.5.1 `HttpHeaders.kt` (`promisesBody`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/HttpHeaders.kt
- OkHttp 5.5.1 `Http1ExchangeCodec.kt` (discard on close, `noNewExchanges`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http1/Http1ExchangeCodec.kt
- OkHttp 5.5.1 `ExchangeCodec.kt` (`DISCARD_STREAM_TIMEOUT_MILLIS = 100`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/ExchangeCodec.kt
- RFC 9110, HTTP Semantics, §8.6 Content-Length: https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 9112, HTTP/1.1, §6.3 Message Body Length: https://www.rfc-editor.org/rfc/rfc9112.html
- Ktor docs, client caching (`HttpCache`): https://ktor.io/docs/client-caching.html
- Ktor docs, client engines: https://ktor.io/docs/client-engines.html
- Ktor docs, content encoding: https://ktor.io/docs/client-content-encoding.html
- Ktor docs, timeout: https://ktor.io/docs/client-timeout.html
