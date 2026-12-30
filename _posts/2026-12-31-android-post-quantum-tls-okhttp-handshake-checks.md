---
title: "Android's post-quantum TLS rollout: what changes on the wire for OkHttp apps, tested on the JVM with Conscrypt 2.10"
tags: [android, tls, okhttp, post-quantum]
---

On December 29, 2026, the Android team announced that Android's default TLS stack will prefer a hybrid post-quantum key exchange, X25519MLKEM768. For apps that use `HttpsURLConnection` or OkHttp with its default TLS configuration, the post says ML-KEM support and P-384 prioritization are "targeted to roll out in January 2027 through Google Play system updates". You don't ship a new APK for this. The handshake your app sends changes under you, on Android 12 and higher devices.

The post asks developers to check their servers, CDNs, load balancers and firewalls, and to audit certificate chains and pins. That is easier when you can see the bytes. Conscrypt 2.10.0, the open-source build of the library behind Android's platform TLS, already ships the post-quantum code path, so I ran OkHttp 5.5.1 on top of it on the JVM, tapped the TCP stream and parsed the handshakes. This article covers what changes on the wire, two server-side behaviours that can hurt you, and an OkHttp `EventListener` that flags the P-256 CA certificates Android plans to stop trusting.

## What was announced

The Android Developers Blog post ("Securing Android's network connections for the quantum era", December 29, 2026) lists three changes:

- Hybrid post-quantum key exchange (X25519MLKEM768) becomes the preferred TLS 1.3 key exchange on supported Android 12+ devices "through January 2027". The classical fallback order changes "to prefer P-384 ahead of X25519 and P-256".
- Trust in public CA root and intermediate certificates that use ECDSA P-256 will be phased out "shortly after Chrome's transition in March 2027". P-256 leaf certificates remain accepted.
- Private ML-DSA trust anchors are planned for early 2027, and a post-quantum trust store based on Merkle Tree Certificates later in the year.

WebView, HttpEngine, Cronet and Chrome already prefer ML-KEM. The change that affects most apps is the Conscrypt one. For it, the post gives the exact default order: from "X25519, P-256, P-384" to "X25519MLKEM768, P-384, X25519, P-256".

X25519MLKEM768 is TLS group 0x11EC in the IANA registry, defined in RFC 10024. The client's key share is "1216 bytes (1184 bytes for the ML-KEM part and 32 bytes for X25519)", and the server's is 1120 bytes. For comparison, a plain X25519 share is 32 bytes. Most of what follows comes from that size difference.

## What is already in Conscrypt

The public Conscrypt source shows how this is wired. `NativeSsl.java` (identical in the 2.10.0 tag and on `master` when I checked) pins two default lists in Java instead of inheriting BoringSSL's defaults:

- `DEFAULT_PQC_NAMED_GROUPS`: `X25519MLKEM768`, `X25519`, `P-256`, `P-384`
- `DEFAULT_CLASSICAL_NAMED_GROUPS`: `X25519`, `P-256`, `P-384`

A comment explains why: changing them "alters the TLS ClientHello ... on the wire, which can break handshakes with non-compliant middleboxes or servers". In the Android build, the choice between the two lists goes through `Platform.isPqcDefaultEnabled()`. That method checks an aconfig flag and then the compat change `ENABLE_TLS_PQC_DEFAULT_GROUPS` (ID 556729260). Its Javadoc says the change is "enabled by default across all targetSdkVersions". In other words, keeping an old `targetSdkVersion` does not keep you out of this rollout. The Android compatibility-framework docs also say that on public user builds, changes not gated by `targetSdkVersion` can't be toggled, even for debuggable apps.

Two details matter for the experiment. First, in the OpenJDK build of Conscrypt 2.10.0, `isPqcDefaultEnabled()` just returns a field that defaults to `true`, so the JVM gives you the post-quantum default today. Second, the public PQC list still has X25519 in second place, not the P-384-second order the blog post announces. To see the announced order, I set it explicitly with `Conscrypt.setNamedGroups`.

## The harness

The setup is Kotlin/JVM with no Android Gradle Plugin. Conscrypt is inserted as the first security provider, which makes OkHttp pick its Conscrypt platform (a quick check printed `org.conscrypt.OpenSSLSocketFactoryImpl` as OkHttp's default socket factory).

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

The servers are Conscrypt `SSLServerSocket`s with configurable named groups. Their certificate chains come from a throwaway BouncyCastle PKI that stands in for a public CA. A relay records the bytes going each way, and a roughly 100-line parser reads `supported_groups` and `key_share` from each ClientHello, the selected group from each ServerHello, and detects a HelloRetryRequest by its fixed random value (RFC 9846 section 4.2.3). This is the client side:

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

`classical` is today's Android default, `conscrypt-2.10-default` is what the JVM build does out of the box, and `announced-jan-2027` is the order from the blog post. Each client calls four servers: Conscrypt's PQ default, a classical server (`X25519`, `P-256`, `P-384`), one that only accepts `X25519` and `P-256`, and a classical server that prefers `P-384`.

## Finding 1: the ClientHello grows from 282 to about 1,500 bytes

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

Without ML-KEM, the ClientHello is a 282-byte TLS record. With the hybrid group first, it is 1,504 bytes (Conscrypt 2.10 order) or 1,569 bytes (announced order). Exact numbers depend on SNI, ALPN and extensions; the order of magnitude won't.

The key shares explain the size. BoringSSL's client code (`ssl_setup_key_shares` in `ssl/extensions.cc`) predicts the first group in the list and then, in its own words, will "try to include one post-quantum and one classical initial key share". With the Conscrypt 2.10 order, the classical share is X25519 (32 bytes). With the announced order, it is P-384 (97 bytes), because P-384 is now the first classical group. When the server picks X25519MLKEM768, its ServerHello grows from 122 to 1,210 bytes, which matches RFC 10024's 1,120-byte server share.

On the network this matters because a 1,500-byte Ethernet MTU leaves 1,460 bytes of TCP payload over IPv4, and less with TCP options or IPv6. A 1,504-byte record no longer fits in one segment. This is the "multi-packet TLS ClientHello" in the blog post. Finding 4 shows what that does to a careless middlebox.

## Finding 2: the announced order can cost a round trip on a classical server

Compare the HelloRetryRequest lines. With the announced order, the client sends ML-KEM and P-384 shares, but no X25519 share. A server without ML-KEM that prefers X25519 replies with a HelloRetryRequest, costing a full extra round trip. The "classical server" supports P-384 and had a P-384 share right there, and still asked for a retry.

That follows from how the server chooses. BoringSSL's `tls1_get_shared_group` walks the server's own group list in order and takes the first group the client supports. Whether the client already sent a share for that group doesn't matter. If it didn't, the server asks for one. Other TLS stacks may select differently; I only tested BoringSSL via Conscrypt, so treat this as "check your edge", not as a rule.

Moving P-384 to the front of the server list is not the fix: the P-384-first server sent a HelloRetryRequest to the classical and Conscrypt 2.10 clients, which offer no P-384 share, so it moves the extra round trip onto today's devices instead. Only the server that preferred X25519MLKEM768 answered every client in one round trip. Enable it on your edge, then capture a handshake from a device in the Google system services beta and look for a HelloRetryRequest; on mobile networks an extra round trip shows up in time-to-first-byte.

## Finding 3: TLS 1.2 opts you out without telling you

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
default specs: HTTP 200, negotiated group = X25519MLKEM768
TLS 1.2 only: HTTP 200, negotiated group = X25519
```

The hybrid group only exists in TLS 1.3. BoringSSL's server code says: "Post-quantum key agreements don't fit in the u8-length-prefixed ECPoint field in TLS 1.2 and below." An OkHttp client restricted to `TlsVersion.TLS_1_2` (via a custom `ConnectionSpec`) negotiated plain X25519 against a server that supports ML-KEM. The same applies to a server or proxy that only speaks TLS 1.2. The blog post's advice to remove "dependencies still limited to TLS 1.2" is about this. The connection works, without the protection.

## Finding 4: a ClientHello that arrives in two reads

A load balancer, SNI router or bot filter that inspects the ClientHello must read the whole TLS record first. The classic bug is assuming one `read()` returns it. This toy gateway has both versions:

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

The relay in front of it forwards the client's bytes in 1,460-byte chunks with a 20 ms pause, roughly how two TCP segments arrive:

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
naive gateway, classical: HTTP 200 | forwarded: 282-byte record
naive gateway, conscrypt-2.10-default: SSLHandshakeException: connection closed | rejected: got 1460 of 1504 bytes
fixed gateway, classical: HTTP 200 | forwarded: 282-byte record
fixed gateway, conscrypt-2.10-default: HTTP 200 | forwarded: 1504-byte record
```

The naive gateway is fine with 282-byte hellos. It fails on the first post-quantum one, and the client only sees `SSLHandshakeException: connection closed`. It's a simulation, but it is the failure mode the blog post asks you to test for. The fix is to read until the declared record length has arrived, as `readRecord` does. A complete implementation would also handle a ClientHello split across several TLS records.

## Finding 5: auditing chains for P-256 CA certificates

The certificate change concerns the chain your server presents. P-256 leaf certificates stay accepted, though the post "strongly encourage[s]" moving them to P-384 too. Public P-256 roots and intermediates are planned to lose trust shortly after Chrome's March 2027 transition. OkHttp makes this easy to check from inside the app. After the handshake, OkHttp replaces `Handshake.peerCertificates` with the cleaned chain, built by its `CertificateChainCleaner` from the configured trust manager (see `ConnectPlan.kt`), so the list ends at the trust anchor. An `EventListener` can walk it:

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

Against one origin with a P-256 CA chain and one with a P-384 CA chain (both with a P-256 leaf):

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

The listener uses only OkHttp and `java.security` APIs, so the same class can go into a debug build of an Android app as `OkHttpClient.Builder().eventListener(...)`. I compiled and ran it on the JVM, not on a device.

Pins are the other half. I pinned the P-256 intermediate's public key with `CertificatePinner` and then moved the origin to the P-384 chain:

```text
OkHttp 5.5.1, Conscrypt 2.10.0, Java 21.0.13.1
P-256 chain: HTTP 200
P-384 chain: SSLPeerUnverifiedException: Certificate pinning failure!
```

That is what will happen to an app that pins a public P-256 intermediate when its CA rotates. The blog post asks you to remove or update such pins "before March 2027".

## Trade-offs and limitations

- **All of this ran on the JVM**, with Conscrypt 2.10.0 from Maven Central, not the platform Conscrypt that Google Play system updates will deliver. The announced order was set by hand. The real January rollout may use a different BoringSSL, different defaults or other extensions, so the byte counts are illustrative.
- **The HelloRetryRequest result depends on the server's selection policy.** I only tested Conscrypt/BoringSSL servers. An attempt to add a JDK 21 SunJSSE server in the same JVM failed with Conscrypt as the preferred provider. I dropped that case rather than report a harness artefact.
- **The gateway is a toy.** Real middleboxes can fail in other ways too: dropping large QUIC Initial packets, mishandling a HelloRetryRequest, or blocking "unknown" groups. The blog post names bot and DoS protection specifically.
- **The audit sees only the chain one device verified.** CDNs that serve different chains need checking per hostname and region.
- **No performance measurements.** I didn't benchmark ML-KEM's CPU cost or the HRR's latency.

## Takeaways

1. The January change needs no app update. It is targeted to reach OkHttp and `HttpsURLConnection` apps on Android 12+ through Google Play system updates, and the compat change isn't gated by `targetSdkVersion`.
2. Expect ClientHellos of about 1.5 KB. Anything that parses them must handle a ClientHello spread over more than one TCP segment.
3. Enable X25519MLKEM768 on your edge. Until then, check whether your classical server forces a HelloRetryRequest when the client offers ML-KEM + P-384 shares; reordering groups only moves the retry to other clients.
4. Don't restrict clients or servers to TLS 1.2. The hybrid group only works in TLS 1.3.
5. Find P-256 public CA certificates in your chains and P-256 intermediates in your pins before March 2027. An `EventListener` over OkHttp's cleaned chain gives you that list.

## References

- Android Developers Blog, "Securing Android's network connections for the quantum era" (December 29, 2026): https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era
- Conscrypt `NativeSsl.java` (2.10.0), default named groups: https://raw.githubusercontent.com/google/conscrypt/2.10.0/common/src/main/java/org/conscrypt/NativeSsl.java
- Conscrypt Android `Platform.java`, `ENABLE_TLS_PQC_DEFAULT_GROUPS`: https://raw.githubusercontent.com/google/conscrypt/master/platform/src/main/java/org/conscrypt/Platform.java
- BoringSSL `ssl/extensions.cc` (`tls1_get_shared_group`, `ssl_setup_key_shares`): https://raw.githubusercontent.com/google/boringssl/main/ssl/extensions.cc
- RFC 10024, Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3: https://www.rfc-editor.org/rfc/rfc10024.html
- RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3: https://www.rfc-editor.org/rfc/rfc9846.html
- IANA TLS Supported Groups registry: https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml#tls-parameters-8
- OkHttp 5.5.1 `ConnectPlan.kt` (cleaned certificate chain): https://raw.githubusercontent.com/square/okhttp/parent-5.5.1/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/connection/ConnectPlan.kt
- Android compatibility framework, testing and debugging: https://developer.android.com/guide/app-compatibility/test-debug
- Google system services public beta: https://developers.google.com/android/guides/beta-program
