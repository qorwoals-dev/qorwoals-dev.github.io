---
title: "okhttp-httpengine 1.0.0-alpha01: OkHttp를 Android HttpEngine 위로 옮길 때, 어떤 설정이 조용히 무시되는지 테스트로 확인하기"
tags: [android, okhttp, networking, http3]
english_post: /blog/okhttp-httpengine-alpha-fallback-audit/
---

Android 14에는 플랫폼 내장 HTTP 클라이언트인 `android.net.http.HttpEngine`이 들어 있다. 일반 기기에서는 Chrome의 네트워크 스택인 Cronet 위에서 돌고, Mainline으로 업데이트되며, QUIC 기반 HTTP/3를 지원한다. 반면 많은 Android 앱이 직접, 또는 Retrofit 같은 라이브러리를 통해 쓰는 OkHttp는 HTTP/3를 지원하지 않는다. 지금까지 OkHttp 앱을 HttpEngine으로 옮기려면 네트워크 계층을 다시 짜거나 Cronet을 직접 연결해야 했다.

2026년 12월 21일, Google이 Google Maven에 **`com.google.net:okhttp-httpengine:1.0.0-alpha01`**을 올렸다. OkHttp `Interceptor` 하나로, 가능하면 호출을 플랫폼 `HttpEngine`으로 보내고 안 되면 OkHttp 자체 스택으로 폴백한다. 추가하기는 쉽다. 문제는 "안 되면"에 성격이 아주 다른 두 가지 경우가 섞여 있다는 점이다. 어떤 설정은 인터셉터가 감지해서 폴백하고, 그 사실을 알려 준다. 어떤 설정은 호출이 HttpEngine에서 실행될 때 그냥 무시된다. 폴백도 없고 로그도 남지 않는다. 인증서 피닝은 앞쪽이고, 커스텀 trust manager는 뒤쪽이다.

이 글에서는 알파 버전의 소스를 읽은 뒤, 평범한 JVM 단위 테스트에서 실제로 돌려 보며 어떤 `OkHttpClient` 설정이 감지되는지 확인한다. 같은 방식의 테스트를 출시 전에 내 클라이언트에 그대로 돌려 볼 수 있다.

## 배경

`HttpEngine` 문서에는 "Added in API level 34, also in S Extensions 7"이라고 되어 있다. Android 14 이상, 그리고 Mainline으로 SDK extension 7을 받은 Android 12–13 기기에서 쓸 수 있다는 뜻이다. Google에는 원래 `cronet-transport-for-okhttp`라는 OkHttp 브리지가 있었지만, `CronetEngine`을 직접 만들고 설정해서 넘겨야 했다. 새 라이브러리는 접근 방식이 다르다. README 기준으로 정리하면 다음과 같다.

- 플랫폼 `HttpEngine`을 직접 호출한다. Cronet 의존성이 없고, 앱에 내장한 Cronet이나 Play Services Cronet은 쓸 수 없다.
- `HttpEngine`은 라이브러리가 `OkHttpClient` 옵션(타임아웃, 리다이렉트, `cookieJar`, `authenticator`)을 보고 직접 만들고 설정한다. 엔진에 직접 접근할 수는 없다.
- 진입점은 인터셉터 하나뿐이다. 예전의 `CronetCallFactory`는 없어졌다.
- OkHttp 5.5.0 이상이 필요하다. README의 표현으로는 "이 프로젝트를 위해 최근 추가된 OkHttp `Interceptor` API에 의존하기 때문"이다. 소스를 보면 `chain.dns`, `chain.cache`, `chain.certificatePinner` 같은 `Interceptor.Chain` getter를 읽는다.

배포된 POM에는 `okhttp:5.5.0`과 `kotlin-stdlib:2.4.21`이 선언되어 있고, AAR 매니페스트의 `minSdk`는 24다. `HttpEngine`이 없는 기기에서는 인터셉터가 아무 일도 하지 않는다.

설정할 때 알파 버전에서만 해당하는 점이 두 가지 있다. 첫째, 실제로 HttpEngine에서 실행되는 첫 호출 전에 `Config.setContext(context)`를 불러야 한다. 안 부르면 `intercept`가 `IllegalStateException`을 던진다. README에 따르면 OkHttp가 context를 노출하게 되면 이 API는 사라진다. 둘째, `HttpEngineInterceptor`는 반드시 **마지막** application interceptor여야 한다. 그 뒤에 추가한 application interceptor는 호출이 HttpEngine에서 실행될 때 건너뛴다.

## 인터셉터가 결정하는 방식

`HttpEngineInterceptor.intercept`(태그 `v1.0.0-alpha01`의 `HttpEngineInterceptor.kt`)는 세 단계로 동작한다.

1. `HttpEngineAvailability.isAvailable()`이 `Build.VERSION.SDK_INT >= 34`인지, 또는 `SDK_INT >= 31`이면서 `SdkExtensions.getExtensionVersion(S) >= 7`인지 확인한다.
2. `collectUnsupportedReasons(chain, …)`가 이 호출의 `UnsupportedReason` 집합을 만든다. HttpEngine을 쓸 수 없으면 집합에 `HttpEngineUnavailable`이 들어가지만, 나머지 검사도 전부 실행된다.
3. `Interception(chain, reasons)`를 만든다. `useHttpEngine`의 초깃값은 집합이 비어 있을 때만 `true`다. `setOnIntercept` 콜백이 이 객체를 받아서 값을 바꿀 수 있다. 최종 값이 `false`면 호출은 `chain.proceed(...)`, 즉 일반 OkHttp로 간다.

2단계는 동작을 비교하지 않고 참조를 비교한다. 소스는 `chain.dns !== Dns.SYSTEM`, `chain.socketFactory !== defaults.socketFactory`, `chain.hostnameVerifier !== defaults.hostnameVerifier`, `chain.proxySelector !== ProxySelector.getDefault()` 같은 식으로 검사한다. 인증서 피닝은 현재 호스트의 핀만이 아니라 핀이 *하나라도* 설정되어 있으면 걸린다. 리다이렉트로 피닝된 호스트에 도착하면 그때는 이미 폴백하기에 늦기 때문이다. 소스에는 아직 검사하지 못하는 항목도 TODO로 적혀 있다. null이 아닌 커스텀 `SSLSocketFactory`/`X509TrustManager`와 커스텀 TLS `ConnectionSpec`은 OkHttp가 `Interceptor.Chain`에 노출하지 않아서 검사할 수 없다. 이 인터셉터 뒤에 추가된 application interceptor도 마찬가지다.

그래서 설정은 세 그룹으로 나뉜다.

| 그룹 | 예 | HttpEngine에서 실행될 때 |
|---|---|---|
| 감지됨 → 자동 폴백 | `Cache`, 인증서 핀, 커스텀 `Dns`, 커스텀 `SocketFactory`, 명시적 `Proxy`(`NO_PROXY` 포함), 커스텀 `ProxySelector` / `proxyAuthenticator`, `retryOnConnectionFailure(false)`, cleartext 전용 spec, 명시적 `Accept-Encoding`, `only-if-cached`, duplex body | 호출이 OkHttp로 간다 |
| 감지 불가 → 조용히 무시됨 | 커스텀 `SSLSocketFactory` + `X509TrustManager`(사설 CA, mTLS), `RESTRICTED_TLS` 등 TLS spec, `protocols(...)`, network interceptor, 이 인터셉터 뒤의 interceptor, `ConnectionPool`, `pingInterval`, 전역 `ProxySelector.setDefault` | 해당 설정 없이 HttpEngine에서 실행된다 |
| 지원하지만 동작이 다름 | 타임아웃, `EventListener`, 예외, `Response` 필드, trailer, 재시도 | 아래 참고 |

## 감지 로직을 JVM에서 돌려 보기

2단계는 순수한 OkHttp 코드이고, 콜백은 HttpEngine을 쓸 수 없을 때도 호출된다. JVM 테스트 환경은 "HttpEngine이 없는 기기"와 같다. SDK의 `android.jar`에서 `Build.VERSION.SDK_INT`는 그냥 `0`이기 때문이다. 그래서 평범한 로컬 단위 테스트에서도, 라이브러리가 폰에서 계산할 이유 집합에 `HttpEngineUnavailable` 하나가 더해진 결과를 그대로 볼 수 있다. 각 호출은 이후 실제 OkHttp를 거쳐 `MockWebServer`로 간다.

내가 돌린 환경은 아래와 같다. 평범한 Kotlin/JVM Gradle 프로젝트에, AAR의 `classes.jar`와 SDK Platform 37.0 r02의 `android.jar`를 테스트 클래스패스에 넣었다. 이 환경에는 Android SDK 설치본도 AGP도 없어서, 같은 jar의 "mockable" 변형을 쓰는 AGP 로컬 단위 테스트로는 돌려 보지 못했다.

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

테스트는 설정마다 클라이언트를 하나씩 만들고, `HttpEngineInterceptor`를 마지막에 넣은 뒤, 콜백이 본 내용을 기록한다.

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

출력(OpenJDK 21.0.13, Gradle 8.14.9, Kotlin 2.5.0, OkHttp 5.5.1):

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

결과에서 읽을 수 있는 것:

- **피닝을 설정한 클라이언트는 모든 호출이 폴백한다.** 안전하긴 하지만 그 앱은 HTTP/3를 전혀 못 쓴다는 뜻이기도 하다. README는 플랫폼 방식의 대안으로 `network_security_config.xml`의 `<pin-set>`을 권하며, HttpEngine은 이를 적용한다.
- **커스텀 trust manager는 이유가 하나도 안 나온다.** 사설 CA를 신뢰하거나 mTLS용 클라이언트 인증서를 쓰는 클라이언트라면, 그 호출은 플랫폼 trust store와 Network Security Config를 쓰는 HttpEngine에서 실행된다. 라이브러리 자체가 이를 볼 수 없으니 이 테스트로도 잡을 수 없다. 해당 호스트는 직접 폴백을 강제해야 한다.
- **`dns` 케이스는 `Dns.SYSTEM`을 그대로 호출하는 래퍼**인데도 걸린다. 참조로 비교하기 때문에, 아무것도 바꾸지 않는 래퍼라도 감지된다. 같은 원리로 DNS-over-HTTPS `Dns`도 걸리고, 소켓 팩토리를 감싸기만 해도 걸린다. README는 흔한 예로 `Network.getSocketFactory()`와 `TrafficStats` 태깅 래퍼를 든다.
- **앞단 인터셉터가 `Accept-Encoding`을 붙이면 폴백한다.** `okhttp-brotli`의 `BrotliInterceptor`가 여기에 해당한다. Media3도 마찬가지다. `OkHttpDataSource`는 `DataSpec`에 `FLAG_ALLOW_GZIP`이 없으면 `Accept-Encoding: identity`를 붙이므로, 기본 설정에서는 미디어 스트림이 OkHttp에 남는다.
- **network interceptor는 이유가 안 나온다.** network interceptor로 등록한 HttpLoggingInterceptor, APM/RUM SDK, Android Studio의 Network Inspector는 HttpEngine에서 실행된 호출을 보지 못한다.

내 클라이언트를 점검하려면 `OkHttpClient.Builder().apply(configure)` 자리에 실제 클라이언트 팩토리를 호출하고, 결과 집합을 assert하면 된다. 이미 감수하기로 한 이유는 허용 목록으로 빼 두자.

## HttpEngine 강제 사용: 반드시 조건을 걸자

콜백에서 `useHttpEngine = true`로 이유를 무시하고 덮어쓸 수 있다. KDoc에는 HttpEngine을 쓸 수 없는 기기에서 이렇게 하면 `intercept`가 `UnsupportedOperationException`을 던진다고 적혀 있다. "우리 API 호스트는 항상 빠른 경로로" 같은 코드를 짤 때 놓치기 쉬워서, 호출하는 쪽에 어떤 일이 생기는지 직접 확인했다.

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

`UnsupportedOperationException`은 `IOException`이 아니다. `IOException`만 잡는 동기 호출 코드로는 잡히지 않는다. `enqueue`에서는 OkHttp 5.5.1이 "canceled due to …" `IOException`으로 `onFailure`를 호출한 뒤, 원래 예외를 dispatcher 스레드에서 다시 던진다. Android에서 백그라운드 스레드의 uncaught exception은 기본적으로 프로세스를 종료시킨다. HttpEngine 조건에 못 미치는 모든 기기(API 30 이하, 또는 extension 7이 없는 API 31–33)에서 이 일이 생긴다. guarded 클라이언트처럼 `HttpEngineUnavailable`이 없을 때만 강제하자.

## 프로덕션 구성 예

내가 연결한다면 이렇게 하겠다. 이 코드는 같은 프로젝트에서 `android.jar` 37을 대상으로 컴파일만 확인했고, 기기에서 실행하지는 않았다.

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

콜백은 호출마다 호출하는 스레드에서 실행되므로 가볍고 thread-safe하게 유지해야 한다. `InterceptionLogger::logToLogcat`은 출시 빌드에 넣지 말자. README에 따르면 모든 전체 URL을 로그로 남기고 호출마다 스택 트레이스를 수집한다.

## HttpEngine에서 실행될 때 여전히 다른 점

아래 항목은 README와 KDoc 내용이다. 이번 환경에는 기기가 없어서 직접 관찰하지는 못했다.

- **예외.** `UnknownHostException`, `ConnectException`, `SocketTimeoutException`, `SocketException`, `NoRouteToHostException`은 HttpEngine 오류에서 매핑된다. 반면 TLS·인증서 실패, 잘못된 응답, 일부 네트워크 오류는 `SSLHandshakeException`이나 `ProtocolException`이 아니라 일반 `IOException`(원래의 `HttpException`이 `cause`)으로 온다. `SSLException`이면 재시도하지 않는 식의 로직이 있다면 점검해야 한다.
- **Response 필드.** `handshake`, `networkResponse`, `cacheResponse`는 `null`이고 두 타임스탬프는 `0`이다. `networkResponse != null`을 확인하는 코드는 잘못된 결과를 얻는다.
- **trailer가 버려진다.** 그래서 OkHttp 위의 gRPC와 ConnectRPC가 폴백도 없이 조용히 깨진다.
- **`EventListener`.** `callStart`, `callEnd`, `callFailed`, `canceled`, `followUpDecision`만 발생하고, `callEnd`는 헤더가 도착하는 시점에 불린다. `callEnd`에서 기록하던 지연 시간 지표는 time-to-first-byte가 된다.
- **타임아웃.** `connectTimeout`은 폴링으로 흉내 내며, DNS와 TLS를 포함한 단계마다 따로 적용된다. 멈춘 요청이 타임아웃되기까지 최대 약 두 배가 걸릴 수 있다. 헤더 수신 후의 `call.timeout().cancel()`은 반영되지 않아서 `okhttp-sse`에 영향이 있다.
- **재시도.** 408과 `Retry-After: 0`인 503에 대한 OkHttp의 재시도는 alpha01에 구현되어 있지 않다. 1.0.0 전에 추가할 계획이다.
- **요청 헤더.** `User-Agent`를 명시하지 않으면 기본값이 `okhttp/<version>` 대신 `Cronet/<version>`이 된다. 같은 이름의 요청 헤더가 여러 개면 마지막 값만 전송된다.
- **별도의 커넥션 풀.** HttpEngine은 자체 커넥션 풀을 쓴다. `evictAll()`과 풀 카운터에는 HttpEngine 커넥션이 포함되지 않고, 폴백한 호출은 HttpEngine 호출과 커넥션을 공유하지 못한다.

## 언제 도입할까

기본값에 가까운 클라이언트에 잘 맞는다. 캐시도, 핀도, 커스텀 DNS나 TLS도 없고, application interceptor만 쓰는 클라이언트다. 이런 클라이언트는 인터셉터 하나로 HTTP/3와 Mainline으로 업데이트되는 네트워크 스택을 얻고, APK 크기는 거의 늘지 않는다. 다만 아직 알파이고, HTTP 응답 캐시를 지원하지 않는다. `Cache`가 있는 클라이언트는 모든 호출이 폴백하므로, 실제 앱 상당수는 지금 당장은 아무것도 달라지지 않는다. 이후 알파를 기다리거나, 캐시 없는 두 번째 클라이언트를 HttpEngine용으로 따로 두는 방법이 있다. HTTP/3 지연 시간이나 손실 많은 네트워크에서의 QUIC 같은 성능 주장은 직접 측정하지 않았다. 내 트래픽으로 도입 전후를 측정해 보자.

## 정리

- `okhttp-httpengine` 1.0.0-alpha01(Google Maven, 2026년 12월 21일)은 인터셉터 하나로 HttpEngine을 붙인다. 마지막 application interceptor여야 하고, alpha01에서는 먼저 `Config.setContext`를 불러야 한다.
- 폴백 이유는 `Interceptor.Chain`에 대한 참조 비교로 찾는다. 핀, 캐시, 커스텀 DNS·소켓 팩토리, 프록시, 명시적 `Accept-Encoding`은 감지된다. 커스텀 trust manager, TLS spec, protocols, network interceptor는 감지되지 않고 HttpEngine에서 조용히 무시된다.
- HttpEngine이 없는 환경에서도 콜백이 호출되므로, 평범한 JVM 단위 테스트로 실제 클라이언트의 폴백 이유를 확인할 수 있다. CI에서 돌리자.
- `HttpEngineUnavailable`을 확인하지 않고 `useHttpEngine = true`를 설정하면 안 된다. `IOException`이 아닌 예외가 나서, 구형 기기에서 `enqueue` 호출 쪽이 크래시한다.
- 배포 전에 gRPC/ConnectRPC 호스트, mTLS·사설 CA 호스트, 오래 유지되는 SSE 스트림은 폴백을 강제하고, `catch (SSLException)` 블록과 `EventListener` 지표를 점검하자.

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
