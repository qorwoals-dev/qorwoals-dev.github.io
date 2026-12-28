---
title: "Ktor 3.6.3과 Content-Length가 붙은 304: Android OkHttp 엔진에서 ETag 재검증이 멈추던 문제"
tags: [android, ktor, okhttp, http-caching]
english_post: /blog/ktor-3-6-3-304-not-modified-okhttp-httpcache/
---

Android 앱이 Ktor 클라이언트로 백엔드와 통신한다면 엔진은 OkHttp일 가능성이 높고, ETag도 쓰고 있을 가능성이 꽤 있습니다. Ktor의 `HttpCache` 플러그인을 쓰든, 오프라인 우선 저장소에서 `If-None-Match`를 직접 붙이든 말이죠. 2026년 12월 17일 Maven Central에 올라온 Ktor 3.6.3(changelog에는 12월 16일로 적혀 있습니다)은 버그 세 개를 고쳤는데, 셋 모두 같은 서버 응답에서 시작합니다. 헤더만 보면 본문이 뒤따를 것처럼 보이는 `304 Not Modified`입니다. Ktor 3.6.2 + OkHttp 조합(이슈에는 영향받는 버전으로 3.6.0이 적혀 있습니다)에서는 이 응답을 받으면 호출이 타임아웃까지 멈춥니다. `HttpCache`를 설치해 두었다면 캐시된 응답을 재검증할 때마다 똑같이 멈춥니다.

이 글에서는 이런 응답이 왜 합법적인지, OkHttp·Ktor 엔진·Ktor core·`ContentEncoding` 각 계층이 이 응답을 어떻게 처리했는지 설명합니다. 그리고 3.6.2에서 실패하고 3.6.3에서 고쳐지는 모습을 작은 JVM 하네스로 재현합니다. 3.6.3으로도 사라지지 않는 비용, 당장 업그레이드할 수 없는 앱을 위한 우회책, 업그레이드하면 멈춤 대신 예외로 바뀌는 `HttpCache` 함정 하나도 함께 다룹니다.

## 배경: 304에 Content-Length가 붙어도 된다

조건부 GET은 검증자(`If-None-Match: "v1"`)를 함께 보냅니다. 리소스가 바뀌지 않았다면 서버는 본문 없는 `304 Not Modified`로 답하고, 클라이언트는 갖고 있던 데이터를 다시 씁니다. RFC 9110 §8.6은 이렇게 말합니다.

> A server MAY send a Content-Length header field in a 304 (Not Modified) response to a conditional GET request (Section 15.4.5); a server MUST NOT send Content-Length in such a response unless its field value equals the decimal number of octets that would have been sent in the content of a 200 (OK) response to the same request.

즉 304에 붙은 `Content-Length: 42`는 "42바이트가 이어진다"가 아니라 "200이었다면 42바이트였을 것"이라는 뜻입니다. RFC 9112 §6.3은 프레이밍 규칙을 명시합니다.

> Any response to a HEAD request and any response with a 1xx (Informational), 204 (No Content), or 304 (Not Modified) status code is always terminated by the first empty line after the header fields, regardless of the header fields present in the message, and thus cannot contain a message body or trailer section.

`Content-Encoding`도 마찬가지입니다. KTOR-9934 리포트에 따르면 GitHub REST API는 조건부 요청에 `content-encoding: gzip`이 붙고 본문은 없는 304로 답합니다.

## 계층별로 무엇이 잘못됐나

3.6.3에서 고쳐진 Ktor 이슈 세 개는 문제를 계층별로 나눠 다룹니다.

**OkHttp 자체는 헤더를 따릅니다.** OkHttp 5.5.1의 `Response.promisesBody()`는 304라도 `Content-Length`나 chunked 인코딩이 있으면 `true`를 반환합니다. 소스 주석은 "If the Content-Length or Transfer-Encoding headers disagree with the response code, the response is malformed. For best compatibility, we honor the headers."라고 설명합니다. 그래서 `304` + `Content-Length: 42`이면 OkHttp는 42바이트를 기다리는 source를 가진 `ResponseBody`를 넘겨줍니다.

**Ktor의 OkHttp 엔진이 그 본문을 읽었습니다(KTOR-9937).** 3.6.2까지 `OkHttpEngine`은 항상 `body.source()`를 Ktor 응답 채널로 복사했습니다. keep-alive 연결에서는 42바이트가 끝내 오지 않으니 타임아웃까지 읽기가 막히고, 서버가 연결을 닫으면 `unexpected end of stream`으로 실패합니다. 3.6.3에서 엔진은 새 헬퍼 `Response.mayHaveBody()`(HEAD, 1xx, 204, 304이면 false)를 확인하고, 해당하면 읽지 않고 `ByteReadChannel.Empty`를 씁니다.

**Ktor core가 길이를 검사했습니다(KTOR-9936).** 클라이언트가 본문을 저장할 때 `SavedCall`이 `checkContentLength`를 호출합니다. 3.6.3 전에는 이 검사가 HEAD 요청에서만 생략됐기 때문에, 다른 엔진들(이슈에는 JVM의 Apache, Apache5, CIO, Android, Java가 나열돼 있습니다)은 `Content-Length mismatch: expected 42 bytes, but received 0 bytes`로 실패했습니다. 3.6.3에는 상태 코드를 받는 오버로드가 추가돼 1xx, 204, 304이면 바로 반환합니다. 이슈는 가장 큰 영향을 직접 짚습니다. 서버의 304가 캐시된 응답의 `Content-Length`를 그대로 반복하면 `HttpCache` 재검증이 실패한다는 것입니다.

**`ContentEncoding`이 빈 데이터를 풀려고 했습니다(KTOR-9934).** `install(ContentEncoding) { gzip() }` 상태에서 플러그인은 `Content-Length`가 0이거나, HEAD 응답에 길이가 없을 때만 디코딩을 건너뛰었습니다. `Content-Encoding: gzip`이 있고 길이는 없는 304는 gzip 디코더로 넘어가 `Not enough data available, required 10 bytes but only 0 available`을 던졌습니다. 3.6.3에서는 플러그인에도 같은 상태 규칙을 쓰는 `mayHaveBody()` 검사가 들어갔습니다.

## JVM에서 재현하기

이슈 설명만 믿기보다 실패와 수정을 하나씩 직접 보고 싶어서, 같은 클라이언트 코드를 Ktor 3.6.2와 3.6.3에 돌리는 하네스를 만들었습니다. 기기는 필요 없습니다. OkHttp 엔진은 JVM과 Android에서 같은 아티팩트입니다. Ktor 엔진 문서는 Android용 엔진으로 OkHttp와 Android를, 멀티플랫폼 엔진으로 CIO를 안내하는데, 여기서는 OkHttp와 CIO를 돌렸습니다.

서버는 raw socket입니다. 실제 오리진이 보낼 수 있는 바이트를 그대로 보내는 것이 핵심이기 때문입니다.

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

`/article`은 흔한 API처럼 동작합니다. 첫 GET에는 ETag와 `Cache-Control: no-cache`가 붙은 200을 줍니다(그래서 클라이언트는 매번 재검증해야 합니다). `If-None-Match`가 일치하면 `Content-Length: 42`를 반복하는 304를 줍니다. `/plain-304`는 캐시 없이 받는 같은 304이고, `/gzip-304`는 `Content-Encoding: gzip`이 붙은 GitHub 스타일의 304입니다.

클라이언트는 엔진마다 시나리오 세 개를 돌립니다. 멈춤이 예외로 드러나도록 각 시나리오에 3초짜리 `HttpTimeout` 요청 타임아웃을 걸었습니다.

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

빌드 파일은 Gradle 프로퍼티로 Ktor 버전을 바꿉니다.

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

3.6.2 출력입니다(포트와 시간은 실행할 때마다 달라집니다).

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

3.6.3 출력입니다.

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

3.6.2의 실패는 각각 해당 이슈와 정확히 일치합니다. OkHttp에서는 plain 304와 모든 `HttpCache` 재검증이 3초를 꽉 채워 기다립니다. CIO에서는 `Content-Length mismatch`로 바로 실패합니다. gzip 304에서는 두 엔진 모두 `ContentEncoding`에서 실패합니다. 3.6.3에서는 모든 호출이 반환됩니다. plain 304는 본문이 빈 304로 돌아오고, `HttpCache`는 304를 받을 때마다 42바이트가 모두 들어 있는 캐시된 200으로 바꿔 줍니다. 서버 로그 줄(`3 conditional GETs`)을 보면 재검증이 실제로 네트워크까지 갔고, 확인 없이 캐시에서 바로 응답한 것이 아님을 알 수 있습니다.

## 3.6.3으로도 사라지지 않는 비용: 연결 재사용

3.6.3의 OkHttp `server:` 줄을 보세요. 요청 네 번(채우기 1번, 재검증 3번)에 TCP 연결이 세 개 쓰였습니다. KTOR-9937에도 적혀 있습니다. "After such a response, OkHttp does not reuse the connection, because it considers the declared body unread."

OkHttp 소스를 보면 원리가 나옵니다. Ktor 3.6.3도 `ResponseBody`를 닫기는 합니다. 호출의 job이 끝난 뒤 엔진 디스패처에서 도는 코루틴에서 닫습니다. 남은 바이트가 있는 fixed-length source를 닫으면 OkHttp는 `ExchangeCodec.DISCARD_STREAM_TIMEOUT_MILLIS`(100 ms) 동안 그 바이트를 버리려고 시도합니다. 실패하면 `noNewExchanges()`를 호출하고, 그 연결은 다시 쓰이지 않습니다. 호출 자체는 바로 반환되지만 다음 요청은 새 연결을 엽니다. 휴대폰에서 HTTPS를 쓴다면 304를 받을 때마다 TCP와 TLS 핸드셰이크를 새로 한다는 뜻입니다.

대조 실험으로 서버 코드 한 줄을 바꿔 재검증 304가 `Content-Length`를 보내지 않게 하고(해당 분기의 마지막 문자열을 `"\r\n"`으로 변경) 3.6.3을 다시 돌렸습니다. OkHttp 줄은 이렇게 바뀌었습니다.

```text
  server: 3 conditional GETs, 1 connections
```

그러니 완전히 고치려면 양쪽 모두 손봐야 합니다. 클라이언트는 업그레이드해서 더는 멈추지 않게 하고, 서버를 직접 운영한다면 304 응답에 `Content-Length`를 보내지 마세요. RFC 9110이 허용하긴 하지만, OkHttp는 그 연결을 더는 쓸 수 없는 것으로 처리합니다. CIO의 연결 수(두 버전 모두 4개)는 분석하지 않았기 때문에 CIO의 재사용 여부에 대해서는 아무 주장도 하지 않습니다.

## 당장 업그레이드할 수 없다면: OkHttp 네트워크 인터셉터

3.6.3은 3.6.x 안의 패치 업그레이드이고, 이것이 올바른 해결책입니다. 사정상 한동안 3.6.2에 묶여 있어야 한다면, 네트워크 인터셉터로 Ktor가 기대하는 응답을 만들어 줄 수 있습니다. 304와 204에서 본문과 오해를 부르는 헤더를 떼어 내는 방식입니다.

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

3.6.2에서도 네 호출이 모두 성공합니다. `revalidate`의 110 ms에 주목하세요. 여기서는 인터셉터 안, 즉 호출 경로 위에서 본문을 닫습니다. 그래서 3.6.3이 백그라운드로 옮긴 100 ms 버리기 대기를 호출자가 그대로 기다립니다. 연결은 이후 여전히 버려집니다. 임시 조치일 뿐입니다. 이 인터셉터는 앱이 받는 모든 304와 204에서 `Content-Length`와 `Content-Encoding`을 지우므로, 업그레이드하면 제거하세요. 로컬 서버를 상대로만 돌려 봤고, HTTP/2나 OkHttp 자체 `Cache`와 함께 쓰는 경우는 테스트하지 않았습니다.

## 3.6.3도 고치지 않는 함정: HttpCache와 직접 붙인 ETag

오프라인 우선 Android 코드는 ETag를 Room이나 DataStore에 저장해 두고 `If-None-Match`를 직접 보내는 경우가 많습니다. 같은 `HttpClient`에 `HttpCache`까지 설치돼 있으면, 플러그인이 모든 304를 가로채 자기 저장소에서 응답하려고 합니다.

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

3.6.2에서는 OkHttp 본문 읽기에서 멈춥니다(여기서는 `report` 안의 10초 `withTimeout`이 끊었습니다). 3.6.3에서는 즉시 `InvalidCacheStateException`으로 실패합니다. 3.6.3 소스에서 `refreshNotModifiedResponse`는 `findAndRefresh`가 그 304에 맞는 캐시 항목을 찾지 못하면 이 예외를 던집니다. 저장한 적 없는 본문을 플러그인이 만들어 낼 수는 없으니 합리적인 동작입니다. 다만 업그레이드하고 나면, 이 예외를 본 적 없던 코드가 이 예외를 보게 됩니다. 클라이언트마다 검증자를 관리하는 주체를 하나로 정하세요. `HttpCache`가 ETag를 관리하게 하든지, 직접 관리하면서 해당 엔드포인트에는 `HttpCache`가 없는 클라이언트를 쓰든지 둘 중 하나입니다.

## 트레이드오프와 검증 범위

- **실행한 것:** OpenJDK 21.0.13.1, Gradle 8.14.9, Kotlin Gradle plugin 2.5.0(Kotlin/JVM, AGP 없음), OkHttp·CIO 엔진을 쓴 Ktor 3.6.2와 3.6.3. 3.6.3의 `ktor-client-okhttp` POM은 OkHttp 5.5.1과 kotlinx-coroutines 1.11.0에 의존합니다. 의존성은 Google의 Maven Central 미러에서 받았습니다. 위의 출력 블록은 모두 실제 실행 결과를 복사한 것이고, JVM의 `Picked up JAVA_TOOL_OPTIONS` 줄만 지웠습니다.
- **실행하지 않은 것:** Android 기기나 에뮬레이터, TLS, HTTP/2에서는 아무것도 돌리지 않았습니다. Android(`HttpURLConnection`) 엔진도 테스트하지 않았습니다. 이슈는 JVM에서 이 엔진의 `Content-Length mismatch`를 보고하는데, 이는 Android 플랫폼 구현과 같지 않습니다.
- **`HttpTimeout`이 없을 때:** 3.6.2 + OkHttp에서 멈춤이 얼마나 이어지는지는 클라이언트에 설정된 소켓/호출 타임아웃에 따라 다릅니다. 저는 3초 요청 타임아웃으로만 측정했습니다.
- **출력의 시간 값**은 loopback 소켓에서 한 번 실행한 결과입니다. "타임아웃까지 멈춤"과 "즉시 반환"을 구분해 보여 줄 뿐 실제 네트워크 지연을 나타내지 않습니다. 각 실행의 첫 호출에는 클라이언트 워밍업 시간이 포함돼 있습니다.

## 정리

- `Content-Length`(또는 `Content-Encoding`)가 붙은 `304`는 유효한 HTTP입니다. Ktor 3.6.2 + OkHttp에서는 이 응답에 타임아웃까지 멈추고, `HttpCache`를 설치했다면 재검증할 때마다 멈춥니다.
- Ktor 3.6.3은 세 군데를 고쳤습니다. OkHttp 엔진은 HEAD/1xx/204/304 본문을 더는 읽지 않고, `checkContentLength`는 이 상태들을 건너뛰며, `ContentEncoding`은 이들을 디코딩하지 않습니다. 앱이 ETag나 `HttpCache`를 쓴다면 업그레이드하세요.
- OkHttp는 이런 304를 받은 뒤 여전히 연결을 버리므로 재검증마다 새 연결 비용이 듭니다. 서버를 직접 운영한다면 304 응답에서 `Content-Length`를 빼세요.
- 같은 클라이언트에서 `HttpCache`와 직접 붙인 `If-None-Match`를 섞지 마세요. 3.6.3부터는 `InvalidCacheStateException`으로 바로 실패합니다.
- JVM 위의 작은 raw socket 오리진만 있어도, 이런 프레이밍 경계 사례를 프로덕션에서 터지기 전에 내 클라이언트 설정으로 시험해 볼 수 있습니다.

## 참고 자료

- Ktor changelog, 3.6.3 섹션 (KTOR-9937, KTOR-9936, KTOR-9934): https://raw.githubusercontent.com/ktorio/ktor/main/CHANGELOG.md
- KTOR-9937, OkHttp: reading a 304 response with non-zero Content-Length hangs until timeout: https://youtrack.jetbrains.com/issue/KTOR-9937
- KTOR-9936, "Content-Length mismatch" on a 304 response with non-zero Content-Length: https://youtrack.jetbrains.com/issue/KTOR-9936
- KTOR-9934, ContentEncoding fails on 304, 204 and HEAD responses with Content-Encoding: https://youtrack.jetbrains.com/issue/KTOR-9934
- Ktor 3.6.3 `OkHttpEngine.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-okhttp/jvm/src/io/ktor/client/engine/okhttp/OkHttpEngine.kt
- Ktor 3.6.3 `SavedCall.kt`: https://raw.githubusercontent.com/ktorio/ktor/3.6.3/ktor-client/ktor-client-core/common/src/io/ktor/client/call/SavedCall.kt
- OkHttp 5.5.1 `HttpHeaders.kt` (`promisesBody`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/HttpHeaders.kt
- OkHttp 5.5.1 `Http1ExchangeCodec.kt` (close 시 discard, `noNewExchanges`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http1/Http1ExchangeCodec.kt
- OkHttp 5.5.1 `ExchangeCodec.kt` (`DISCARD_STREAM_TIMEOUT_MILLIS = 100`): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/http/ExchangeCodec.kt
- RFC 9110, HTTP Semantics, §8.6 Content-Length: https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 9112, HTTP/1.1, §6.3 Message Body Length: https://www.rfc-editor.org/rfc/rfc9112.html
- Ktor 문서, 클라이언트 캐싱(`HttpCache`): https://ktor.io/docs/client-caching.html
- Ktor 문서, 클라이언트 엔진: https://ktor.io/docs/client-engines.html
- Ktor 문서, content encoding: https://ktor.io/docs/client-content-encoding.html
- Ktor 문서, 타임아웃: https://ktor.io/docs/client-timeout.html
