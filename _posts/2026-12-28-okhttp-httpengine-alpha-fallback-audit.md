---
title: "okhttp-httpengine 1.0.0-alpha01: moving OkHttp onto Android's HttpEngine, and testing which settings it will quietly ignore"
tags: [android, okhttp, networking, http3]
---

Android 14 added `android.net.http.HttpEngine`, the platform's own HTTP client. On standard devices it runs on Cronet, Chrome's network stack, and it is updated through Mainline. It speaks HTTP/3 over QUIC. OkHttp, which a large share of Android apps use directly or through libraries such as Retrofit, does not. Until now, moving an OkHttp app onto HttpEngine meant rewriting the networking layer or wiring in Cronet yourself.

On December 21, 2026, Google published **`com.google.net:okhttp-httpengine:1.0.0-alpha01`** to Google Maven. It is a single OkHttp `Interceptor` that sends calls through the platform `HttpEngine` when it can and falls back to OkHttp's own stack when it can't. That's an easy thing to add. The catch is that "when it can't" splits into two very different groups. Some settings make the interceptor fall back, and it tells you so. Others are simply ignored when the call runs on HttpEngine: no fallback, no log line. Certificate pinning is in the first group. A custom trust manager is in the second.

This post reads the alpha's source, then runs it in a plain JVM unit test to show exactly which `OkHttpClient` settings it detects. You can run the same kind of test against your own client before shipping it.

## Background

`HttpEngine` is documented as "Added in API level 34, also in S Extensions 7". In practice that means Android 14+, plus Android 12–13 devices that have received SDK extension 7 through Mainline. Google already had an OkHttp bridge, `cronet-transport-for-okhttp`, but it needed a `CronetEngine` that you created and configured yourself. The new library takes a different approach. According to its README:

- It calls the platform `HttpEngine` directly. There is no Cronet dependency, and embedded or Play Services Cronet can't be used.
- It creates and configures its own `HttpEngine` from your `OkHttpClient` options (timeouts, redirects, `cookieJar`, `authenticator`). You can't reach the engine yourself.
- The only entry point is the interceptor. The old `CronetCallFactory` is gone.
- It requires OkHttp 5.5.0 or newer, "because it relies on OkHttp `Interceptor` APIs that were added recently for this project". The source reads `Interceptor.Chain` getters such as `chain.dns`, `chain.cache` and `chain.certificatePinner`.

The published POM declares `okhttp:5.5.0` and `kotlin-stdlib:2.4.21`, and the AAR's manifest says `minSdk 24`. On devices without `HttpEngine`, the interceptor does nothing.

Two alpha-only details matter for setup. First, you must call `Config.setContext(context)` before the first call that actually runs on HttpEngine; otherwise `intercept` throws `IllegalStateException`. The README says this goes away once OkHttp exposes its context. Second, `HttpEngineInterceptor` must be the **last** application interceptor. Any application interceptor added after it is skipped when a call runs on HttpEngine.

## How the interceptor decides

`HttpEngineInterceptor.intercept` (in `HttpEngineInterceptor.kt` at tag `v1.0.0-alpha01`) works in three steps:

1. `HttpEngineAvailability.isAvailable()` checks `Build.VERSION.SDK_INT >= 34`, or `SDK_INT >= 31` with `SdkExtensions.getExtensionVersion(S) >= 7`.
2. `collectUnsupportedReasons(chain, …)` builds a set of `UnsupportedReason`s for this call. If HttpEngine is unavailable, the set includes `HttpEngineUnavailable`, but every other check still runs.
3. It creates an `Interception(chain, reasons)`. `useHttpEngine` starts out `true` only if the set is empty. Your `setOnIntercept` callback sees the interception and can change that value. If the final value is `false`, the call goes to `chain.proceed(...)`, which is plain OkHttp.

Step 2 compares references, not behaviour. The source uses `chain.dns !== Dns.SYSTEM`, `chain.socketFactory !== defaults.socketFactory`, `chain.hostnameVerifier !== defaults.hostnameVerifier`, and `chain.proxySelector !== ProxySelector.getDefault()`. Certificate pinning is flagged if *any* pin is configured, not only one for the current host, because a redirect could lead to a pinned host after it is too late to fall back. The source also lists, as TODOs, what it can't check yet. Custom non-null `SSLSocketFactory`/`X509TrustManager` and custom TLS `ConnectionSpec`s can't be checked because OkHttp doesn't expose them on `Interceptor.Chain`. Application interceptors added after this one can't be checked either.

So the settings fall into three groups:

| Group | Examples | What happens on HttpEngine |
|---|---|---|
| Detected → automatic fallback | `Cache`, certificate pins, custom `Dns`, custom `SocketFactory`, explicit `Proxy` (including `NO_PROXY`), custom `ProxySelector` / `proxyAuthenticator`, `retryOnConnectionFailure(false)`, cleartext-only specs, explicit `Accept-Encoding`, `only-if-cached`, duplex bodies | The call runs on OkHttp |
| Not detectable → silently ignored | custom `SSLSocketFactory` + `X509TrustManager` (custom CAs, mTLS), `RESTRICTED_TLS` or other TLS specs, `protocols(...)`, network interceptors, interceptors after this one, `ConnectionPool`, `pingInterval`, a global `ProxySelector.setDefault` | The call runs on HttpEngine without that setting |
| Supported with differences | timeouts, `EventListener`, exceptions, `Response` fields, trailers, retries | See below |

## Running the detection logic on the JVM

Step 2 is pure OkHttp code, and the callback runs even when HttpEngine is unavailable. A JVM test is an "unavailable device": in the SDK's `android.jar`, `Build.VERSION.SDK_INT` is just `0`. So an ordinary local unit test sees the same reason set the library would compute on a phone, with `HttpEngineUnavailable` added. Each call then goes through real OkHttp to a `MockWebServer`.

This is the harness I ran: a plain Kotlin/JVM Gradle project with the AAR's `classes.jar` and the `android.jar` from SDK Platform 37.0 r02 on the test classpath. I didn't have an Android SDK install or AGP here, so I haven't run it as an AGP local unit test, which uses a "mockable" variant of that jar.

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
}

dependencies {
    // classes.jar extracted from com.google.net:okhttp-httpengine:1.0.0-alpha01 (AAR)
    testImplementation(files("libs/okhttp-httpengine-1.0.0-alpha01-classes.jar"))
    // android.jar from SDK Platform 37.0 r02: what an Android module's local unit tests compile against
    testCompileOnly(files("libs/android-37.jar"))
    testRuntimeOnly(files("libs/android-37.jar"))
    testImplementation("com.squareup.okhttp3:okhttp:5.5.1")
    testImplementation("com.squareup.okhttp3:mockwebserver3:5.5.1")
    testImplementation("junit:junit:4.13.2")
}

kotlin { jvmToolchain(21) }

tasks.test {
    maxHeapSize = "512m"
    testLogging { showStandardStreams = true }
}
```

The test builds one client per configuration, puts `HttpEngineInterceptor` last, and records what the callback saw:

```kotlin
import com.google.net.okhttphttpengine.HttpEngineInterceptor
import java.io.File
import java.net.Proxy
import javax.net.ssl.SSLContext
import javax.net.ssl.TrustManagerFactory
import javax.net.ssl.X509TrustManager
import mockwebserver3.MockResponse
import mockwebserver3.MockWebServer
import okhttp3.Cache
import okhttp3.CertificatePinner
import okhttp3.ConnectionSpec
import okhttp3.Dns
import okhttp3.OkHttpClient
import okhttp3.Protocol
import okhttp3.Request
import org.junit.After
import org.junit.Before
import org.junit.Test

// Plain JVM unit test: Build.VERSION.SDK_INT is 0 here, so HttpEngine is "unavailable",
// every call falls back to OkHttp, and the callback still sees every detectable reason.
class FallbackAuditTest {
    private val server = MockWebServer()

    @Before fun setUp() = server.start()
    @After fun tearDown() = server.close()

    /** Builds a client the way the app would, runs one call, returns what the interceptor saw. */
    private fun reasonsFor(
        request: Request = Request(server.url("/")),
        configure: OkHttpClient.Builder.() -> Unit = {},
    ): List<String> {
        var seen = emptyList<String>()
        val engine = HttpEngineInterceptor.Builder()
            .setOnIntercept { seen = it.unsupportedReasons.map(Any::toString).sorted() }
            .build()
        val client = OkHttpClient.Builder().apply(configure).addInterceptor(engine).build()
        server.enqueue(MockResponse(body = "ok"))
        runCatching { client.newCall(request).execute().close() } // reasons are collected before the call runs
        return seen - "HttpEngineUnavailable" // always present on this JVM
    }

    @Test fun audit() {
        val tm = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm())
            .apply { init(null as java.security.KeyStore?) }
            .trustManagers.single() as X509TrustManager
        val ssl = SSLContext.getInstance("TLS").apply { init(null, arrayOf(tm), null) }

        val cases = linkedMapOf<String, OkHttpClient.Builder.() -> Unit>(
            "defaults" to {},
            "cache" to { cache(Cache(File("build/http-cache"), 10L * 1024 * 1024)) },
            "certificatePinner" to {
                certificatePinner(
                    CertificatePinner.Builder()
                        .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
                        .build(),
                )
            },
            "dns" to { dns { host -> Dns.SYSTEM.lookup(host) } },
            "proxy(NO_PROXY)" to { proxy(Proxy.NO_PROXY) },
            "retryOnConnectionFailure(false)" to { retryOnConnectionFailure(false) },
            "cleartext-only connectionSpecs" to { connectionSpecs(listOf(ConnectionSpec.CLEARTEXT)) },
            "Accept-Encoding added upstream" to {
                addInterceptor { chain ->
                    chain.proceed(chain.request().newBuilder().header("Accept-Encoding", "br").build())
                }
            },
            // The rest are silently ignored when a call does run on HttpEngine:
            "custom sslSocketFactory + trustManager" to { sslSocketFactory(ssl.socketFactory, tm) },
            "RESTRICTED_TLS connectionSpec" to { connectionSpecs(listOf(ConnectionSpec.RESTRICTED_TLS)) },
            "protocols(HTTP_1_1)" to { protocols(listOf(Protocol.HTTP_1_1)) },
            "network interceptor" to { addNetworkInterceptor { it.proceed(it.request()) } },
        )
        for ((name, configure) in cases) {
            println("%-40s %s".format(name, reasonsFor(configure = configure)))
        }
        val onlyIfCached = Request.Builder().url(server.url("/"))
            .header("Cache-Control", "only-if-cached").build()
        println("%-40s %s".format("request: only-if-cached", reasonsFor(onlyIfCached)))
        println("SDK_INT seen by the library: ${android.os.Build.VERSION.SDK_INT}")
    }
}
```

Output (OpenJDK 21.0.13, Gradle 8.14.9, Kotlin 2.5.0, OkHttp 5.5.1):

```text
defaults                                 []
cache                                    [CacheConfigured]
certificatePinner                        [CertificatePinning]
dns                                      [CustomDns]
proxy(NO_PROXY)                          [ExplicitProxy]
retryOnConnectionFailure(false)          [RetryOnConnectionFailureDisabled]
cleartext-only connectionSpecs           [TlsDisabled]
Accept-Encoding added upstream           [ExplicitAcceptEncodingHeader]
custom sslSocketFactory + trustManager   []
RESTRICTED_TLS connectionSpec            []
protocols(HTTP_1_1)                      []
network interceptor                      []
request: only-if-cached                  [OnlyIfCachedRequest]
SDK_INT seen by the library: 0
```

What this shows:

- **A client with pinning falls back for every call.** That's safe, but it also means the app gets no HTTP/3 at all. The README suggests `<pin-set>` in `network_security_config.xml` as the platform-native alternative, which HttpEngine enforces.
- **A custom trust manager produces no reason.** If your client trusts a private CA, or uses client certificates for mTLS, those calls will run on HttpEngine with the platform trust store and Network Security Config instead. The test can't catch this, because the library itself can't see it. You have to force fallback for those hosts yourself.
- **The `dns` case is a pass-through wrapper around `Dns.SYSTEM`**, and it's still flagged. Detection is by reference, so any wrapper counts, even one that changes nothing. By the same logic, a DNS-over-HTTPS `Dns` is flagged, and so is any wrapping socket factory. The README names `Network.getSocketFactory()` and `TrafficStats`-tagging wrappers as common triggers.
- **An upstream interceptor that adds `Accept-Encoding` causes fallback.** That covers `okhttp-brotli`'s `BrotliInterceptor`. It also covers Media3: `OkHttpDataSource` adds `Accept-Encoding: identity` unless the `DataSpec` has `FLAG_ALLOW_GZIP`, so by default media streams stay on OkHttp.
- **Network interceptors produce no reason.** HttpLoggingInterceptor as a network interceptor, APM/RUM SDKs and Android Studio's Network Inspector won't see calls that run on HttpEngine.

To check your own client, call your real client factory in place of `OkHttpClient.Builder().apply(configure)`, then assert on the set. Add an allow-list for reasons you've accepted.

## Forcing HttpEngine: guard it

`useHttpEngine = true` lets a callback override the reasons. The KDoc says that if HttpEngine is unavailable, this makes `intercept` throw `UnsupportedOperationException`. That's easy to miss when writing "always use the fast path for our API host", so I tested what it does to callers:

```kotlin
import com.google.net.okhttphttpengine.HttpEngineInterceptor
import com.google.net.okhttphttpengine.UnsupportedReason
import java.io.IOException
import java.util.concurrent.CountDownLatch
import java.util.concurrent.TimeUnit
import mockwebserver3.MockResponse
import mockwebserver3.MockWebServer
import okhttp3.Call
import okhttp3.Callback
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.Response
import org.junit.Test

class ForceTest {
    private fun client(force: (HttpEngineInterceptor.Interception) -> Unit) = OkHttpClient.Builder()
        .addInterceptor(HttpEngineInterceptor.Builder().setOnIntercept(force).build())
        .build()

    @Test fun forcing() {
        MockWebServer().use { server ->
            server.start()
            val request = Request(server.url("/"))

            // Naive: "always use HttpEngine for our API host"
            val naive = client { it.useHttpEngine = true }
            try {
                naive.newCall(request).execute()
            } catch (t: Throwable) {
                println("execute(): ${t::class.qualifiedName}: ${t.message}")
                println("  is IOException: ${t is IOException}")
            }

            val done = CountDownLatch(2)
            Thread.setDefaultUncaughtExceptionHandler { thread, t ->
                println("uncaught on '${thread.name}': ${t::class.simpleName}")
                done.countDown()
            }
            naive.newCall(request).enqueue(object : Callback {
                override fun onFailure(call: Call, e: IOException) {
                    println("enqueue() onFailure: ${e.message}")
                    done.countDown()
                }
                override fun onResponse(call: Call, response: Response) = response.close()
            })
            done.await(5, TimeUnit.SECONDS)

            // Guarded: only force when the platform engine exists
            val guarded = client { interception ->
                if (interception.unsupportedReasons.none { it is UnsupportedReason.HttpEngineUnavailable }) {
                    interception.useHttpEngine = true
                }
            }
            server.enqueue(MockResponse(body = "ok"))
            guarded.newCall(request).execute().use { println("guarded: ${it.code} ${it.body.string()}") }
        }
    }
}
```

```text
execute(): java.lang.UnsupportedOperationException: Cannot use HttpEngine because it is not available on this device.
  is IOException: false
enqueue() onFailure: canceled due to java.lang.UnsupportedOperationException: Cannot use HttpEngine because it is not available on this device.
uncaught on 'OkHttp Dispatcher': UnsupportedOperationException
guarded: 200 ok
```

`UnsupportedOperationException` is not an `IOException`. A synchronous caller that only catches `IOException` won't catch it. With `enqueue`, OkHttp 5.5.1 reports `onFailure` with a "canceled due to …" `IOException` and then rethrows the original exception on its dispatcher thread. On Android, an uncaught exception on a background thread crashes the process by default. Every device below the HttpEngine threshold (API 30 and lower, or API 31–33 without extension 7) would hit this. Only force when `HttpEngineUnavailable` is absent, as in the guarded client.

## A production setup

This is how I would wire it. The code compiles against `android.jar` 37 in the same project; I haven't run it on a device.

```kotlin
import android.content.Context
import com.google.net.okhttphttpengine.Config
import com.google.net.okhttphttpengine.HttpEngineInterceptor
import com.google.net.okhttphttpengine.UnsupportedReason
import okhttp3.OkHttpClient

object NetworkModule {
    // Hosts whose calls must stay on OkHttp's own stack:
    // gRPC/ConnectRPC needs trailers; the SSE endpoint cancels its callTimeout after headers.
    private val okHttpOnlyHosts = setOf("grpc.example.com", "events.example.com")

    fun okHttpClient(
        appContext: Context,
        recordFallback: (host: String, reasons: List<String>) -> Unit,
    ): OkHttpClient {
        Config.setContext(appContext) // required in 1.0.0-alpha01, to be removed before 1.0.0
        val engine = HttpEngineInterceptor.Builder()
            .setOnIntercept { interception ->
                val host = interception.chain.request().url.host
                if (host in okHttpOnlyHosts) interception.useHttpEngine = false
                val reasons = interception.unsupportedReasons
                if (reasons.any { it !is UnsupportedReason.HttpEngineUnavailable }) {
                    recordFallback(host, reasons.map(Any::toString)) // counts only, no URLs
                }
            }
            .build()
        return OkHttpClient.Builder()
            // ...existing application interceptors (auth, headers) go first...
            .addInterceptor(engine) // must be the last application interceptor
            .build()
    }
}
```

The callback is called for every call, on the calling thread, so keep it cheap and thread-safe. Don't ship `InterceptionLogger::logToLogcat`. The README warns that it logs every full URL and captures a stack trace for each call.

## What still differs when a call runs on HttpEngine

These come from the README and KDoc. I couldn't observe them because there was no device in this setup:

- **Exceptions.** `UnknownHostException`, `ConnectException`, `SocketTimeoutException`, `SocketException` and `NoRouteToHostException` are mapped from HttpEngine errors. TLS and certificate failures, malformed responses and several network errors come back as a plain `IOException` (with the original `HttpException` as `cause`), not as `SSLHandshakeException` or `ProtocolException`. Check any retry logic that skips retries on `SSLException`.
- **Response fields.** `handshake`, `networkResponse` and `cacheResponse` are `null`, and the two timestamps are `0`. Code that checks `networkResponse != null` will get it wrong.
- **Trailers are dropped.** That silently breaks gRPC and ConnectRPC over OkHttp, with no fallback.
- **`EventListener`.** Only `callStart`, `callEnd`, `callFailed`, `canceled` and `followUpDecision` are emitted, and `callEnd` fires when headers arrive. Latency metrics recorded in `callEnd` become time-to-first-byte.
- **Timeouts.** `connectTimeout` is emulated by polling and applies to each stage, including DNS and TLS. A stall can take up to about twice the timeout to trip. `call.timeout().cancel()` after headers isn't observed, which matters for `okhttp-sse`.
- **Retries.** OkHttp's retries on 408 and on 503 with `Retry-After: 0` aren't implemented in alpha01. They are planned before 1.0.0.
- **Request headers.** Without an explicit `User-Agent`, the default becomes `Cronet/<version>` instead of `okhttp/<version>`. Duplicate request header names collapse to the last value.
- **Separate pools.** HttpEngine has its own connection pool, so `evictAll()` and the pool counters don't include it, and fallback calls can't share connections with HttpEngine calls.

## When to adopt it

It fits a client that already looks like the default: no cache, no pins, no custom DNS or TLS, application-level interceptors only. That kind of client gets HTTP/3 and Mainline-updated networking for one interceptor and almost no APK size cost. The library is an alpha, and HTTP response caching isn't supported yet. A client with a `Cache` falls back for every call, so many real apps would see no change today. Wait for a later alpha, or give HttpEngine a second client that has no cache. I haven't measured any performance claims (HTTP/3 latency, QUIC on lossy networks). Measure on your own traffic before and after.

## Takeaways

- `okhttp-httpengine` 1.0.0-alpha01 (Google Maven, Dec 21, 2026) adds HttpEngine support with one interceptor. It must be the last application interceptor, and alpha01 needs `Config.setContext` first.
- Fallback reasons are found by reference checks on `Interceptor.Chain`. Pins, cache, custom DNS or socket factory, proxies and explicit `Accept-Encoding` are detected. Custom trust managers, TLS specs, protocols and network interceptors are not, and they are silently ignored on HttpEngine.
- The callback runs even where HttpEngine is unavailable, so a plain JVM unit test shows the reasons for your real client. Run it in CI.
- Never set `useHttpEngine = true` without checking `HttpEngineUnavailable`. It throws a non-`IOException`, which crashes `enqueue` callers on older devices.
- Before rollout, force fallback for gRPC/ConnectRPC hosts, mTLS or private-CA hosts and long-lived SSE streams, and review `catch (SSLException)` blocks and `EventListener` metrics.

## References

- okhttp-httpengine README at tag v1.0.0-alpha01: https://raw.githubusercontent.com/google/okhttp-httpengine/v1.0.0-alpha01/README.md
- `HttpEngineInterceptor.kt` (intercept flow, `collectUnsupportedReasons`, KDoc on `useHttpEngine`): https://raw.githubusercontent.com/google/okhttp-httpengine/v1.0.0-alpha01/library/src/main/java/com/google/net/okhttphttpengine/HttpEngineInterceptor.kt
- `HttpEngineAvailability.kt`: https://raw.githubusercontent.com/google/okhttp-httpengine/v1.0.0-alpha01/library/src/main/java/com/google/net/okhttphttpengine/HttpEngineAvailability.kt
- `UnsupportedReason.kt`: https://raw.githubusercontent.com/google/okhttp-httpengine/v1.0.0-alpha01/library/src/main/java/com/google/net/okhttphttpengine/UnsupportedReason.kt
- Published POM on Google Maven: https://dl.google.com/android/maven2/com/google/net/okhttp-httpengine/1.0.0-alpha01/okhttp-httpengine-1.0.0-alpha01.pom
- API reference: https://developer.android.com/develop/connectivity/cronet/okhttp-httpengine/reference/com/google/net/okhttphttpengine/package-summary
- `android.net.http.HttpEngine`: https://developer.android.com/reference/android/net/http/HttpEngine
- Cronet overview: https://developer.android.com/develop/connectivity/cronet
- Network Security Config: https://developer.android.com/privacy-and-security/security-config
- Media3 `OkHttpDataSource` (adds `Accept-Encoding: identity`): https://raw.githubusercontent.com/androidx/media/release/libraries/datasource_okhttp/src/main/java/androidx/media3/datasource/okhttp/OkHttpDataSource.java
