---
title: "Android의 포스트 양자 TLS 롤아웃: OkHttp 앱의 핸드셰이크는 어떻게 바뀌나, Conscrypt 2.10으로 JVM에서 확인하기"
tags: [android, tls, okhttp, post-quantum]
english_post: /blog/android-post-quantum-tls-okhttp-handshake-checks/
---

2026년 12월 29일, Android 팀은 Android 기본 TLS 스택이 하이브리드 포스트 양자 키 교환인 X25519MLKEM768을 우선 사용하게 된다고 발표했습니다. `HttpsURLConnection`이나 기본 TLS 설정의 OkHttp를 쓰는 앱에 대해서는, ML-KEM 지원과 P-384 우선순위 변경이 "targeted to roll out in January 2027 through Google Play system updates"라고 적혀 있습니다. 새 APK를 배포할 필요가 없다는 뜻이고, 거꾸로 말하면 Android 12 이상 기기에서 앱이 보내는 핸드셰이크가 앱 업데이트 없이 바뀐다는 뜻입니다.

글은 개발자에게 서버, CDN, 로드 밸런서, 방화벽을 점검하고 인증서 체인과 핀을 감사하라고 권합니다. 이런 점검은 실제 바이트를 보면서 하는 편이 훨씬 쉽습니다. Android 플랫폼 TLS의 기반 라이브러리를 오픈소스로 빌드한 Conscrypt 2.10.0에는 포스트 양자 코드 경로가 이미 들어 있습니다. 그래서 JVM에서 그 위에 OkHttp 5.5.1을 올리고, TCP 스트림을 가로채 핸드셰이크를 파싱했습니다. 이 글에서는 와이어에서 무엇이 바뀌는지, 문제가 될 수 있는 서버 측 동작 두 가지, 그리고 Android가 신뢰를 중단할 예정인 P-256 CA 인증서를 찾아내는 OkHttp `EventListener`를 다룹니다.

## 발표 내용

Android Developers Blog 글("Securing Android's network connections for the quantum era", 2026년 12월 29일)에 나온 변경은 세 가지입니다.

- 하이브리드 포스트 양자 키 교환(X25519MLKEM768)이 지원되는 Android 12 이상 기기에서 TLS 1.3의 우선 키 교환 방식이 됩니다. 롤아웃 기간은 "through January 2027"입니다. 고전(classical) 폴백 순서도 "to prefer P-384 ahead of X25519 and P-256"으로 바뀝니다.
- ECDSA P-256을 쓰는 공개 CA의 루트·중간 인증서에 대한 신뢰는 "shortly after Chrome's transition in March 2027"에 단계적으로 중단됩니다. P-256 리프 인증서는 계속 허용됩니다.
- 비공개 ML-DSA 트러스트 앵커는 2027년 초, Merkle Tree Certificates 기반 포스트 양자 트러스트 스토어는 그해 후반에 추가할 계획입니다.

WebView, HttpEngine, Cronet, Chrome은 이미 ML-KEM을 우선 사용합니다. 대부분의 앱에 영향을 주는 것은 Conscrypt 쪽 변경이고, 글은 그 기본 순서를 정확히 밝힙니다. "X25519, P-256, P-384"에서 "X25519MLKEM768, P-384, X25519, P-256"으로 바뀝니다.

X25519MLKEM768은 IANA 레지스트리에서 TLS 그룹 0x11EC이며 RFC 10024에 정의되어 있습니다. 클라이언트 키 공유(key share)는 "1216 bytes (1184 bytes for the ML-KEM part and 32 bytes for X25519)"이고 서버 쪽은 1120바이트입니다. 일반 X25519 공유가 32바이트인 것과 비교됩니다. 아래 내용 대부분이 이 크기 차이에서 나옵니다.

## Conscrypt에 이미 들어 있는 것

공개된 Conscrypt 소스를 보면 구조가 드러납니다. `NativeSsl.java`(확인 시점에 2.10.0 태그와 `master`가 동일)는 BoringSSL 기본값을 상속하지 않고 Java 코드에 기본 목록 두 개를 고정해 둡니다.

- `DEFAULT_PQC_NAMED_GROUPS`: `X25519MLKEM768`, `X25519`, `P-256`, `P-384`
- `DEFAULT_CLASSICAL_NAMED_GROUPS`: `X25519`, `P-256`, `P-384`

주석에 그 이유가 있습니다. 목록을 바꾸면 "alters the TLS ClientHello ... on the wire, which can break handshakes with non-compliant middleboxes or servers"이기 때문입니다. Android 빌드에서는 `Platform.isPqcDefaultEnabled()`가 둘 중 어느 목록을 쓸지 정합니다. 이 메서드는 aconfig 플래그를 확인한 뒤 compat 변경 `ENABLE_TLS_PQC_DEFAULT_GROUPS`(ID 556729260)를 확인합니다. Javadoc에는 이 변경이 "enabled by default across all targetSdkVersions"라고 적혀 있습니다. 즉 `targetSdkVersion`을 올리지 않고 버텨도 이번 롤아웃은 피할 수 없습니다. Android 호환성 프레임워크 문서에 따르면, 공개 user 빌드에서는 `targetSdkVersion`으로 게이트되지 않은 변경은 디버그 가능한 앱이라도 켜고 끌 수 없습니다.

실험과 관련해 두 가지를 짚어 둡니다. 첫째, Conscrypt 2.10.0의 OpenJDK 빌드에서 `isPqcDefaultEnabled()`는 기본값이 `true`인 필드를 그대로 반환합니다. 그래서 JVM에서는 지금도 포스트 양자 기본값이 적용됩니다. 둘째, 공개 소스의 PQC 목록은 여전히 X25519가 두 번째이고, 블로그가 발표한 P-384 두 번째 순서가 아닙니다. 발표된 순서는 `Conscrypt.setNamedGroups`로 직접 지정해서 재현했습니다.

## 실험 환경

Android Gradle Plugin 없이 Kotlin/JVM으로 구성했습니다. Conscrypt를 첫 번째 보안 프로바이더로 넣으면 OkHttp가 Conscrypt 플랫폼을 선택합니다(간단히 확인해 보니 OkHttp 기본 소켓 팩토리가 `org.conscrypt.OpenSSLSocketFactoryImpl`로 출력됐습니다).

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

dependencies {
    implementation("com.squareup.okhttp3:okhttp:5.5.1")
    implementation("com.squareup.okhttp3:okhttp-tls:5.5.1")
    implementation("org.conscrypt:conscrypt-openjdk-uber:2.10.0")
    implementation("org.bouncycastle:bcpkix-jdk18on:1.87")
}

kotlin { jvmToolchain(21) }

application {
    mainClass = providers.gradleProperty("main").orElse("MainKt")
}
```

서버는 named group을 설정할 수 있는 Conscrypt `SSLServerSocket`이고, 인증서 체인은 공개 CA를 대신하는 일회용 BouncyCastle PKI로 만들었습니다. 릴레이가 양방향 바이트를 기록하고, 100줄 남짓한 파서가 각 ClientHello에서 `supported_groups`와 `key_share`를, ServerHello에서 선택된 그룹을 읽습니다. HelloRetryRequest는 고정된 random 값으로 구분합니다(RFC 9846 4.2.3절). 클라이언트 쪽 코드는 다음과 같습니다.

```kotlin
const val HOST = "api.example.test"

val CLIENT_GROUPS = linkedMapOf<String, Array<String>?>(
    "classical" to arrayOf("X25519", "P-256", "P-384"),
    "conscrypt-2.10-default" to null,
    "announced-jan-2027" to arrayOf("X25519MLKEM768", "P-384", "X25519", "P-256"),
)

fun client(
    roots: List<X509Certificate>,
    groups: Array<String>? = null,
    configure: OkHttpClient.Builder.() -> Unit = {},
): OkHttpClient {
    val certs = HandshakeCertificates.Builder().apply { roots.forEach { addTrustedCertificate(it) } }.build()
    val factory = certs.sslSocketFactory()
    if (groups != null) Conscrypt.setNamedGroups(factory, groups)
    return OkHttpClient.Builder()
        .sslSocketFactory(factory, certs.trustManager)
        .dns { listOf(InetAddress.getLoopbackAddress()) } // HOST is a test name
        .proxy(Proxy.NO_PROXY)
        .apply(configure)
        .build()
}
```

`classical`은 현재 Android 기본값, `conscrypt-2.10-default`는 JVM 빌드의 기본 동작, `announced-jan-2027`은 블로그 글에 나온 순서입니다. 클라이언트마다 서버 네 개를 호출합니다. Conscrypt PQ 기본값 서버, 고전 서버(`X25519`, `P-256`, `P-384`), `X25519`와 `P-256`만 받는 서버, `P-384`를 먼저 선호하는 고전 서버입니다.

## 발견 1: ClientHello가 282바이트에서 약 1,500바이트로 커진다

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1

[classical -> PQ server (Conscrypt default)] HTTP 200
  ClientHello 277 B (TLS record 282 B)  groups=[x25519, secp256r1, secp384r1]
    key_share=x25519(32 B)
  ServerHello 122 B  group=x25519

[classical -> classical server] HTTP 200
  ClientHello 277 B (TLS record 282 B)  groups=[x25519, secp256r1, secp384r1]
    key_share=x25519(32 B)
  ServerHello 122 B  group=x25519

[classical -> X25519+P-256 server] HTTP 200
  ClientHello 277 B (TLS record 282 B)  groups=[x25519, secp256r1, secp384r1]
    key_share=x25519(32 B)
  ServerHello 122 B  group=x25519

[classical -> P-384-first server] HTTP 200
  ClientHello 277 B (TLS record 282 B)  groups=[x25519, secp256r1, secp384r1]
    key_share=x25519(32 B)
  ClientHello 342 B (TLS record 347 B)  groups=[x25519, secp256r1, secp384r1]
    key_share=secp384r1(97 B)
  HelloRetryRequest 88 B  group=secp384r1
  ServerHello 187 B  group=secp384r1

[conscrypt-2.10-default -> PQ server (Conscrypt default)] HTTP 200
  ClientHello 1499 B (TLS record 1504 B)  groups=[X25519MLKEM768, x25519, secp256r1, secp384r1]
    key_share=X25519MLKEM768(1216 B), x25519(32 B)
  ServerHello 1210 B  group=X25519MLKEM768

[conscrypt-2.10-default -> classical server] HTTP 200
  ClientHello 1499 B (TLS record 1504 B)  groups=[X25519MLKEM768, x25519, secp256r1, secp384r1]
    key_share=X25519MLKEM768(1216 B), x25519(32 B)
  ServerHello 122 B  group=x25519

[conscrypt-2.10-default -> X25519+P-256 server] HTTP 200
  ClientHello 1499 B (TLS record 1504 B)  groups=[X25519MLKEM768, x25519, secp256r1, secp384r1]
    key_share=X25519MLKEM768(1216 B), x25519(32 B)
  ServerHello 122 B  group=x25519

[conscrypt-2.10-default -> P-384-first server] HTTP 200
  ClientHello 1499 B (TLS record 1504 B)  groups=[X25519MLKEM768, x25519, secp256r1, secp384r1]
    key_share=X25519MLKEM768(1216 B), x25519(32 B)
  ClientHello 344 B (TLS record 349 B)  groups=[X25519MLKEM768, x25519, secp256r1, secp384r1]
    key_share=secp384r1(97 B)
  HelloRetryRequest 88 B  group=secp384r1
  ServerHello 187 B  group=secp384r1

[announced-jan-2027 -> PQ server (Conscrypt default)] HTTP 200
  ClientHello 1564 B (TLS record 1569 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=X25519MLKEM768(1216 B), secp384r1(97 B)
  ServerHello 1210 B  group=X25519MLKEM768

[announced-jan-2027 -> classical server] HTTP 200
  ClientHello 1564 B (TLS record 1569 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=X25519MLKEM768(1216 B), secp384r1(97 B)
  ClientHello 279 B (TLS record 284 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=x25519(32 B)
  HelloRetryRequest 88 B  group=x25519
  ServerHello 122 B  group=x25519

[announced-jan-2027 -> X25519+P-256 server] HTTP 200
  ClientHello 1564 B (TLS record 1569 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=X25519MLKEM768(1216 B), secp384r1(97 B)
  ClientHello 279 B (TLS record 284 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=x25519(32 B)
  HelloRetryRequest 88 B  group=x25519
  ServerHello 122 B  group=x25519

[announced-jan-2027 -> P-384-first server] HTTP 200
  ClientHello 1564 B (TLS record 1569 B)  groups=[X25519MLKEM768, secp384r1, x25519, secp256r1]
    key_share=X25519MLKEM768(1216 B), secp384r1(97 B)
  ServerHello 187 B  group=secp384r1
```

ML-KEM이 없으면 ClientHello는 282바이트짜리 TLS 레코드입니다. 하이브리드 그룹이 맨 앞에 오면 1,504바이트(Conscrypt 2.10 순서), 또는 1,569바이트(발표된 순서)가 됩니다. 정확한 값은 SNI, ALPN, 확장에 따라 달라지지만 크기의 자릿수는 달라지지 않습니다.

크기는 키 공유로 설명됩니다. BoringSSL 클라이언트 코드(`ssl/extensions.cc`의 `ssl_setup_key_shares`)는 목록의 첫 그룹을 예측한 다음, 코드 주석 표현으로 "try to include one post-quantum and one classical initial key share"합니다. Conscrypt 2.10 순서에서는 고전 공유가 X25519(32바이트)입니다. 발표된 순서에서는 P-384가 첫 고전 그룹이 되므로 P-384(97바이트)가 됩니다. 서버가 X25519MLKEM768을 고르면 ServerHello는 122바이트에서 1,210바이트로 커지는데, RFC 10024의 1,120바이트 서버 공유와 맞아떨어집니다.

네트워크에서 이게 중요한 이유가 있습니다. 1,500바이트 이더넷 MTU에서 IPv4의 TCP 페이로드는 1,460바이트이고, TCP 옵션이나 IPv6를 쓰면 더 줄어듭니다. 1,504바이트 레코드는 더 이상 세그먼트 하나에 들어가지 않습니다. 블로그 글이 말하는 "multi-packet TLS ClientHello"가 이것입니다. 허술한 미들박스에서 어떤 일이 생기는지는 발견 4에서 봅니다.

## 발견 2: 발표된 순서는 고전 서버에서 왕복 한 번을 더 쓸 수 있다

HelloRetryRequest 줄을 비교해 보세요. 발표된 순서에서 클라이언트는 ML-KEM과 P-384 공유만 보내고 X25519 공유는 보내지 않습니다. ML-KEM을 지원하지 않으면서 X25519를 선호하는 서버는 HelloRetryRequest로 응답하고, 왕복이 한 번 더 듭니다. "classical server"는 P-384를 지원하고 P-384 공유도 받았는데도 재시도를 요청했습니다.

서버가 그룹을 고르는 방식 때문입니다. BoringSSL의 `tls1_get_shared_group`은 서버 자신의 그룹 목록을 순서대로 돌면서 클라이언트가 지원하는 첫 그룹을 고릅니다. 클라이언트가 그 그룹의 공유를 이미 보냈는지는 따지지 않고, 보내지 않았다면 서버가 요청합니다. 다른 TLS 스택은 다르게 고를 수 있습니다. 저는 Conscrypt를 통한 BoringSSL만 테스트했으니, 일반 규칙이 아니라 "내 엣지를 확인하라"는 신호로 받아들이세요.

서버 목록에서 P-384를 맨 앞으로 옮기는 것은 해결책이 아닙니다. P-384 우선 서버는 P-384 공유를 보내지 않는 classical 클라이언트와 Conscrypt 2.10 클라이언트에 HelloRetryRequest를 보냈습니다. 추가 왕복이 오늘의 기기 쪽으로 옮겨갈 뿐입니다. 모든 클라이언트에 왕복 한 번으로 응답한 것은 X25519MLKEM768을 우선한 서버뿐이었습니다. 엣지에서 이를 활성화한 다음, Google system services 베타에 등록한 기기로 핸드셰이크를 캡처해 HelloRetryRequest가 있는지 확인하세요. 모바일 네트워크에서는 추가 왕복 한 번이 time-to-first-byte에 그대로 드러납니다.

## 발견 3: TLS 1.2는 아무 경고 없이 보호에서 빠진다

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
default specs: HTTP 200, negotiated group = X25519MLKEM768
TLS 1.2 only: HTTP 200, negotiated group = X25519
```

하이브리드 그룹은 TLS 1.3에만 존재합니다. BoringSSL 서버 코드 주석에도 "Post-quantum key agreements don't fit in the u8-length-prefixed ECPoint field in TLS 1.2 and below."라고 쓰여 있습니다. 커스텀 `ConnectionSpec`으로 `TlsVersion.TLS_1_2`만 허용한 OkHttp 클라이언트는 ML-KEM을 지원하는 서버와도 일반 X25519로 협상했습니다. TLS 1.2만 지원하는 서버나 프록시도 마찬가지입니다. 블로그가 "dependencies still limited to TLS 1.2"를 제거하라고 하는 이유가 이것입니다. 연결은 되지만 보호는 받지 못합니다.

## 발견 4: 두 번의 read로 도착하는 ClientHello

ClientHello를 검사하는 로드 밸런서, SNI 라우터, 봇 필터는 먼저 TLS 레코드 전체를 읽어야 합니다. 흔한 버그는 `read()` 한 번에 레코드가 다 온다고 가정하는 것입니다. 아래 장난감 게이트웨이에는 두 버전이 모두 들어 있습니다.

```kotlin
    // The bug: assumes one read() returns the whole ClientHello record.
    private fun readOnce(input: InputStream): ByteArray {
        val buf = ByteArray(16 * 1024)
        val n = input.read(buf)
        return buf.copyOf(n)
    }

    // The fix: read the 5-byte record header, then exactly the declared length.
    private fun readRecord(input: InputStream): ByteArray {
        val data = DataInputStream(input)
        val header = ByteArray(5).also { data.readFully(it) }
        val length = ((header[3].toInt() and 0xff) shl 8) or (header[4].toInt() and 0xff)
        return header + ByteArray(length).also { data.readFully(it) }
    }
```

앞단 릴레이는 클라이언트 바이트를 1,460바이트 단위로 20ms 간격을 두고 전달합니다. TCP 세그먼트 두 개가 도착하는 상황과 비슷합니다.

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
naive gateway, classical: HTTP 200 | forwarded: 282-byte record
naive gateway, conscrypt-2.10-default: SSLHandshakeException: connection closed | rejected: got 1460 of 1504 bytes
fixed gateway, classical: HTTP 200 | forwarded: 282-byte record
fixed gateway, conscrypt-2.10-default: HTTP 200 | forwarded: 1504-byte record
```

순진한 게이트웨이는 282바이트 hello에서는 문제가 없습니다. 그런데 첫 포스트 양자 hello에서 실패하고, 클라이언트는 `SSLHandshakeException: connection closed`만 받습니다. 시뮬레이션이긴 하지만, 블로그 글이 테스트하라고 한 바로 그 실패 유형입니다. `readRecord`처럼 선언된 레코드 길이만큼 다 도착할 때까지 읽으면 해결됩니다. 완전한 구현이라면 ClientHello가 TLS 레코드 여러 개에 나뉘어 오는 경우도 처리해야 합니다.

## 발견 5: 체인에서 P-256 CA 인증서 찾기

인증서 변경은 서버가 내미는 체인에 관한 것입니다. P-256 리프 인증서는 계속 허용되지만, 글은 리프도 P-384로 옮기기를 "strongly encourage[s]"합니다. 공개 P-256 루트와 중간 인증서는 Chrome의 2027년 3월 전환 직후 신뢰를 잃을 예정입니다. OkHttp를 쓰면 앱 안에서 이를 쉽게 확인할 수 있습니다. 핸드셰이크가 끝나면 OkHttp는 `Handshake.peerCertificates`를 정리된(cleaned) 체인으로 바꿉니다. 이 체인은 설정된 트러스트 매니저로부터 `CertificateChainCleaner`가 만든 것이고(`ConnectPlan.kt` 참고), 트러스트 앵커에서 끝납니다. `EventListener`로 이 체인을 순회하면 됩니다.

```kotlin
import okhttp3.Call
import okhttp3.EventListener
import okhttp3.Handshake
import java.security.PublicKey
import java.security.cert.X509Certificate
import java.security.interfaces.ECPublicKey
import java.security.interfaces.RSAPublicKey

fun describeKey(key: PublicKey): String = when (key) {
    is ECPublicKey -> "EC P-${key.params.curve.field.fieldSize}"
    is RSAPublicKey -> "RSA ${key.modulus.bitLength()}"
    else -> key.algorithm
}

/**
 * Logs the verified certificate chain of every new TLS connection and flags CA
 * certificates (intermediates and the root) that use ECDSA P-256.
 */
class P256ChainAudit(private val report: (String) -> Unit) : EventListener() {
    override fun secureConnectEnd(call: Call, handshake: Handshake?) {
        if (handshake == null) return
        // OkHttp replaces the server-sent chain with the cleaned chain, which ends at the trust anchor.
        val chain = handshake.peerCertificates.filterIsInstance<X509Certificate>()
        report("${call.request().url.host} ${handshake.tlsVersion} ${handshake.cipherSuite}")
        chain.forEachIndexed { i, cert ->
            val role = when {
                i == 0 -> "leaf"
                cert.subjectX500Principal == cert.issuerX500Principal -> "root"
                else -> "intermediate"
            }
            val key = describeKey(cert.publicKey)
            val flag = if (role != "leaf" && key == "EC P-256") "  <-- P-256 CA" else ""
            report("  %-12s %-10s %s%s".format(role, key, cert.subjectX500Principal.name, flag))
        }
    }
}
```

P-256 CA 체인 오리진과 P-384 CA 체인 오리진(둘 다 리프는 P-256)에 대해 실행한 결과입니다.

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
api.example.test TLS_1_3 TLS_AES_128_GCM_SHA256
  leaf         EC P-256   CN=api.example.test
  intermediate EC P-256   CN=P256 CA Intermediate  <-- P-256 CA
  root         EC P-256   CN=P256 CA Root  <-- P-256 CA
HTTP 200
api.example.test TLS_1_3 TLS_AES_128_GCM_SHA256
  leaf         EC P-256   CN=api.example.test
  intermediate EC P-384   CN=P384 CA Intermediate
  root         EC P-384   CN=P384 CA Root
HTTP 200
```

이 리스너는 OkHttp와 `java.security` API만 쓰므로, 같은 클래스를 Android 앱의 디버그 빌드에 `OkHttpClient.Builder().eventListener(...)`로 넣을 수 있습니다. 다만 저는 JVM에서 컴파일하고 실행했을 뿐, 기기에서 돌려 보지는 않았습니다.

나머지 절반은 핀입니다. `CertificatePinner`로 P-256 중간 인증서의 공개 키를 핀하고, 오리진을 P-384 체인으로 바꿨습니다.

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
P-256 chain: HTTP 200
P-384 chain: SSLPeerUnverifiedException: Certificate pinning failure!
```

공개 P-256 중간 인증서를 핀한 앱은 CA가 인증서를 교체할 때 이렇게 됩니다. 블로그는 이런 핀을 "before March 2027"에 제거하거나 갱신하라고 권합니다.

## 트레이드오프와 한계

- **모두 JVM에서 실행했습니다.** Maven Central의 Conscrypt 2.10.0을 썼고, Google Play 시스템 업데이트로 배포될 플랫폼 Conscrypt가 아닙니다. 발표된 순서도 직접 지정했습니다. 실제 1월 롤아웃은 다른 BoringSSL, 다른 기본값, 다른 확장을 쓸 수 있으므로 바이트 수는 예시로만 보세요.
- **HelloRetryRequest 결과는 서버의 선택 정책에 달려 있습니다.** Conscrypt/BoringSSL 서버만 테스트했습니다. 같은 JVM에 JDK 21 SunJSSE 서버를 추가하려 했지만, Conscrypt가 우선 프로바이더인 상태에서 실패했습니다. 하네스 문제를 결과처럼 보고하지 않으려고 이 경우는 뺐습니다.
- **게이트웨이는 장난감입니다.** 실제 미들박스는 다른 방식으로도 실패할 수 있습니다. 큰 QUIC Initial 패킷을 버리거나, HelloRetryRequest를 잘못 처리하거나, "알 수 없는" 그룹을 차단할 수 있습니다. 블로그 글은 봇·DoS 방어 솔루션을 특히 언급합니다.
- **감사는 기기 하나가 검증한 체인만 봅니다.** 체인을 다르게 내보내는 CDN이라면 호스트 이름과 지역별로 확인해야 합니다.
- **성능은 측정하지 않았습니다.** ML-KEM의 CPU 비용과 HRR 지연은 벤치마크하지 않았습니다.

## 정리

1. 1월 변경에는 앱 업데이트가 필요 없습니다. Google Play 시스템 업데이트로 Android 12 이상의 OkHttp·`HttpsURLConnection` 앱에 적용될 예정이고, compat 변경은 `targetSdkVersion`으로 게이트되지 않습니다.
2. ClientHello는 약 1.5KB가 된다고 보세요. 이를 파싱하는 모든 것은 TCP 세그먼트 여러 개에 걸친 ClientHello를 처리해야 합니다.
3. 엣지에서 X25519MLKEM768을 활성화하세요. 그 전까지는 클라이언트가 ML-KEM + P-384 공유를 보낼 때 고전 서버가 HelloRetryRequest를 강제하는지 확인하세요. 그룹 순서를 바꾸면 재시도가 다른 클라이언트로 옮겨갈 뿐입니다.
4. 클라이언트나 서버를 TLS 1.2로 제한하지 마세요. 하이브리드 그룹은 TLS 1.3에서만 동작합니다.
5. 2027년 3월 전에 체인의 공개 P-256 CA 인증서와 핀의 P-256 중간 인증서를 찾아내세요. OkHttp의 정리된 체인을 보는 `EventListener` 하나면 목록을 얻을 수 있습니다.

## 참고 자료

- Android Developers Blog, "Securing Android's network connections for the quantum era" (2026년 12월 29일): https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era
- Conscrypt `NativeSsl.java` (2.10.0), 기본 named group: https://raw.githubusercontent.com/google/conscrypt/2.10.0/common/src/main/java/org/conscrypt/NativeSsl.java
- Conscrypt Android `Platform.java`, `ENABLE_TLS_PQC_DEFAULT_GROUPS`: https://raw.githubusercontent.com/google/conscrypt/master/platform/src/main/java/org/conscrypt/Platform.java
- BoringSSL `ssl/extensions.cc` (`tls1_get_shared_group`, `ssl_setup_key_shares`): https://raw.githubusercontent.com/google/boringssl/main/ssl/extensions.cc
- RFC 10024, Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3: https://www.rfc-editor.org/rfc/rfc10024.html
- RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3: https://www.rfc-editor.org/rfc/rfc9846.html
- IANA TLS Supported Groups 레지스트리: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8
- OkHttp 5.5.1 `ConnectPlan.kt` (정리된 인증서 체인): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/ConnectPlan.kt
- Android 호환성 프레임워크, 테스트 및 디버깅: https://developer.android.com/guide/app-compatibility/test-debug
- Google system services 공개 베타: https://developers.google.com/android/guides/beta-program
