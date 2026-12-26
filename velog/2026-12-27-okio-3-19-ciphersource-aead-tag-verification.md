---
title: "Okio 3.19에서 CipherSource는 AES-GCM 태그를 검증하게 됐다. CipherSink는 여전히 건너뛰고, 빈 메시지는 둘 다 터진다"
tags: [android, kotlin, okio, security]
english_post: /blog/okio-3-19-ciphersource-aead-tag-verification/
---

OkHttp가 Okio에 의존하기 때문에, Okio는 사실상 거의 모든 Android 앱에 들어 있다. 그리고 Okio에는 암호화를 다른 스트림처럼 다룰 수 있게 해 주는 JVM 전용 클래스 두 개가 있다. `CipherSource`와 `CipherSink`다. `javax.crypto.Cipher`만 넘기면 평소 쓰던 `BufferedSource`/`BufferedSink` 코드 그대로 암호화된 파일을 읽고 쓸 수 있다.

Okio **3.19.0**(changelog 날짜 2026년 12월 22일, Maven Central에는 12월 23일부터 올라와 있다)의 changelog 첫 항목은 이렇다.

> Fix: Unconditionally call `doFinal()` in `CipherSource`. We have received a bug report that skipping `doFinal()` could prevent AES/GCM and AES/CCM tags from being verified.

AES-GCM에서 인증 태그를 검사하는 곳은 `doFinal()`이다. `doFinal()`을 건너뛰면 아무도 인증하지 않은 평문을 돌려받을 수 있다는 뜻이다. 그런데 changelog에는 언제 건너뛰었는지, 어떤 provider가 해당되는지, `CipherSink`도 같은 문제가 있었는지가 나와 있지 않다. 그래서 JVM에서 작은 매트릭스를 돌려 봤다. Okio 3.18.2와 3.19.0, JCA provider 세 개, 위조 입력과 정상 입력을 조합했다. 결론부터 말하면 source 쪽은 고쳐졌다. sink 쪽은 3.19.0에서도 여전히 검사를 건너뛴다. 그리고 두 클래스 모두 빈 AES-GCM 메시지는 아예 복호화하지 못한다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Okio (`okio-jvm`) | 3.18.2 (2026년 9월 4일), 3.19.0 (2026년 12월 22일) |
| Conscrypt (`conscrypt-openjdk-uber`) | 2.10.0 |
| Bouncy Castle (`bcprov-jdk18on`) | 1.87 |
| Kotlin Gradle plugin / Gradle | 2.5.0 / 8.14.9 |
| JDK | OpenJDK 21.0.13 (SunJCE provider) |

아래 결과는 모두 JVM에서 실행한 것이다. Android의 플랫폼 provider가 같은 프로젝트로 만들어지기 때문에, Android 기본 provider 대신 Conscrypt의 OpenJDK 빌드를 썼다. 기기에서는 아무것도 돌리지 않았고, Android Keystore 키도 테스트하지 않았다. Keystore는 소스만 읽었다. 자세한 내용은 아래에 있다.

## 배경: 태그 검사는 어디서 일어나나

AES-GCM 같은 AEAD 암호는 암호화와 인증을 한 번에 처리한다. 암호문 끝에는 16바이트 태그가 붙는다. 복호화할 때 provider가 태그를 다시 계산하고, 맞지 않으면 `doFinal()`에서 `AEADBadTagException`을 던진다. 검사가 일어날 수 있는 곳은 이 `doFinal()` 호출 하나뿐이다.

`CipherSource`의 동작은 이렇다. upstream source에 데이터가 있는 동안에는 세그먼트 하나씩 `cipher.update()`를 호출하고, 호출하기 전에 `cipher.getOutputSize(n)`으로 공간을 얼마나 잡아야 하는지 묻는다. upstream이 바닥나면 `doFinal()`을 호출한다. 3.18.2까지는 이 `doFinal()`이 지름길 하나로 시작했다.

```diff
   private fun doFinal() {
     val outputSize = cipher.getOutputSize(0)
-    if (outputSize == 0) return
 
     // For block cipher, output size cannot exceed block size in doFinal.
-    val s = buffer.writableSegment(outputSize)
+    val s = buffer.writableSegment(outputSize.coerceAtLeast(1))
 
     val ciphered = cipher.doFinal(s.data, s.pos)
```

두 sources jar를 diff해 보면 3.19.0에서 `CipherSource.kt`가 바뀐 부분은 이게 전부다. AES-CBC 같은 패딩 블록 암호라면 "더 나올 출력이 없다"는 말이 정말 할 일이 없다는 뜻이다. AEAD 암호에서는 그렇지 않다. 더 나올 평문이 없어도 검증할 태그는 남아 있을 수 있다.

그렇다면 스트림 끝에서 `getOutputSize(0)`이 0을 돌려주는 건 언제일까? provider가 복호화하는 동안 평문을 어떻게 버퍼링하느냐에 달려 있다. 4,096바이트 메시지(암호문 4,112바이트)로 재 봤다. SunJCE는 `update()`에서 0바이트를 돌려줬고, 그 뒤 `getOutputSize(0)`은 4,096이었다. 태그를 확인할 때까지 평문 전체를 붙잡고 있다는 뜻이다. Bouncy Castle은 `update()`에서 4,096바이트를 바로 다 돌려줬고, `getOutputSize(0)`은 0이었다. 4,095바이트일 때는 4,080바이트를 돌려주고 15바이트를 남겼다. 즉 Bouncy Castle은 인증되지 않은 평문을 흘려보내고, 평문 길이가 16의 배수이면 끝에 16바이트 태그만 남는다. 지름길이 발동하는 게 정확히 이 경우다.

## 실험

프로그램은 같은 입력을 세 가지 방법으로 복호화한다. `CipherSource`를 통해서, `CipherSink`를 통해서, 그리고 대조군으로 `cipher.doFinal(allBytes)` 한 번으로. 입력은 여섯 가지다. 0바이트 파일, 정상적인 빈 메시지(태그만 있음), 100·4,095·4,096바이트의 위조 메시지(태그의 비트 하나를 뒤집음), 정상적인 4,096바이트 메시지.

```kotlin
plugins {
  kotlin("jvm") version "2.5.0"
  application
}

val okioVersion = providers.gradleProperty("okio").getOrElse("3.19.0")

dependencies {
  implementation("com.squareup.okio:okio:$okioVersion")
  implementation("org.conscrypt:conscrypt-openjdk-uber:2.10.0")
  implementation("org.bouncycastle:bcprov-jdk18on:1.87")
}

kotlin { jvmToolchain(21) }
application { mainClass.set("MainKt") }
```

```kotlin
import java.security.Provider
import java.security.SecureRandom
import java.security.Security
import javax.crypto.Cipher
import javax.crypto.spec.GCMParameterSpec
import javax.crypto.spec.SecretKeySpec
import okio.Buffer
import okio.buffer
import okio.cipherSink
import okio.cipherSource
import org.bouncycastle.jce.provider.BouncyCastleProvider
import org.conscrypt.Conscrypt

val random = SecureRandom()
val key = SecretKeySpec(ByteArray(16).also(random::nextBytes), "AES")

fun gcm(provider: Provider, mode: Int, nonce: ByteArray): Cipher =
  Cipher.getInstance("AES/GCM/NoPadding", provider).apply {
    init(mode, key, GCMParameterSpec(128, nonce))
  }

/** A test input: what's on disk, given the provider and the nonce used to write it. */
class Case(val label: String, val ciphertext: (Provider, ByteArray) -> ByteArray)

fun sealed(size: Int, forgeTag: Boolean) = { p: Provider, nonce: ByteArray ->
  val plaintext = ByteArray(size).also(random::nextBytes)
  gcm(p, Cipher.ENCRYPT_MODE, nonce).doFinal(plaintext).also {
    if (forgeTag) it[it.lastIndex] = (it.last().toInt() xor 1).toByte()
  }
}

val cases = listOf(
  Case("0 B file (truncated)") { _, _ -> ByteArray(0) },
  Case("empty message, genuine", sealed(0, forgeTag = false)),
  Case("100 B, forged tag", sealed(100, forgeTag = true)),
  Case("4095 B, forged tag", sealed(4095, forgeTag = true)),
  Case("4096 B, forged tag", sealed(4096, forgeTag = true)),
  Case("4096 B, genuine", sealed(4096, forgeTag = false)),
)

/** Decrypt by reading through Okio's CipherSource. */
fun viaSource(ciphertext: ByteArray, c: Cipher) = outcome {
  Buffer().write(ciphertext).cipherSource(c).buffer().use { it.readByteArray().size }
}

/** Decrypt by writing through Okio's CipherSink. */
fun viaSink(ciphertext: ByteArray, c: Cipher) = outcome {
  val out = Buffer()
  out.cipherSink(c).buffer().use { it.write(ciphertext) }
  out.size.toInt()
}

/** No streaming: hand the whole ciphertext to the provider in one call. */
fun oneShot(ciphertext: ByteArray, c: Cipher) = outcome { c.doFinal(ciphertext).size }

fun outcome(block: () -> Int): String = try {
  "ok, ${block()} B"
} catch (e: Exception) {
  e::class.simpleName!!
}

fun main() {
  val providers = listOf(
    Security.getProvider("SunJCE"), // desktop JDK default
    Conscrypt.newProvider(),        // what AES/GCM resolves to on Android
    BouncyCastleProvider(),         // bundled bcprov, "BC"
  )
  println("okio ${Buffer::class.java.protectionDomain.codeSource.location.path.substringAfterLast('/')}")
  for (p in providers) {
    val probe = gcm(p, Cipher.DECRYPT_MODE, ByteArray(12)).update(ByteArray(1000))
    println("${p.name}: update(1000 B) while decrypting returned ${probe?.size ?: 0} B")
  }
  println("%-10s %-23s %-26s %-26s %s".format("provider", "input", "CipherSource", "CipherSink", "doFinal(all)"))
  for (p in providers) {
    for (case in cases) {
      val nonce = ByteArray(12).also(random::nextBytes)
      val ct = case.ciphertext(p, nonce)
      fun dec() = gcm(p, Cipher.DECRYPT_MODE, nonce)
      println("%-10s %-23s %-26s %-26s %s".format(
        p.name, case.label, viaSource(ct, dec()), viaSink(ct, dec()), oneShot(ct, dec()),
      ))
    }
  }
}
```

`gradle -q run -Pokio=3.18.2`를 실행한 다음 `-Pokio=3.19.0`으로 다시 실행했다. Okio 3.18.2 결과다.

```text
okio okio-jvm-3.18.2.jar
SunJCE: update(1000 B) while decrypting returned 0 B
Conscrypt: update(1000 B) while decrypting returned 0 B
BC: update(1000 B) while decrypting returned 976 B
provider   input                   CipherSource               CipherSink                 doFinal(all)
SunJCE     0 B file (truncated)    ok, 0 B                    ok, 0 B                    AEADBadTagException
SunJCE     empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
SunJCE     100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4096 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
Conscrypt  0 B file (truncated)    ok, 0 B                    ok, 0 B                    AEADBadTagException
Conscrypt  empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
Conscrypt  100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4096 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
BC         0 B file (truncated)    ok, 0 B                    ok, 0 B                    AEADBadTagException
BC         empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
BC         100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
BC         4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
BC         4096 B, forged tag      ok, 4096 B                 ok, 4096 B                 AEADBadTagException
BC         4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
```

Okio 3.19.0 결과다.

```text
okio okio-jvm-3.19.0.jar
SunJCE: update(1000 B) while decrypting returned 0 B
Conscrypt: update(1000 B) while decrypting returned 0 B
BC: update(1000 B) while decrypting returned 976 B
provider   input                   CipherSource               CipherSink                 doFinal(all)
SunJCE     0 B file (truncated)    AEADBadTagException        ok, 0 B                    AEADBadTagException
SunJCE     empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
SunJCE     100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4096 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
SunJCE     4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
Conscrypt  0 B file (truncated)    AEADBadTagException        ok, 0 B                    AEADBadTagException
Conscrypt  empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
Conscrypt  100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4096 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
Conscrypt  4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
BC         0 B file (truncated)    AEADBadTagException        ok, 0 B                    AEADBadTagException
BC         empty message, genuine  IllegalArgumentException   IllegalArgumentException   ok, 0 B
BC         100 B, forged tag       AEADBadTagException        AEADBadTagException        AEADBadTagException
BC         4095 B, forged tag      AEADBadTagException        AEADBadTagException        AEADBadTagException
BC         4096 B, forged tag      AEADBadTagException        ok, 4096 B                 AEADBadTagException
BC         4096 B, genuine         ok, 4096 B                 ok, 4096 B                 ok, 4096 B
```

## 매트릭스가 말해 주는 것

**1. 0바이트 파일은 모든 provider에서 "빈 평문"으로 복호화됐다.** Android에서 가장 중요한 경우인데 changelog에는 언급이 없다. upstream source가 비어 있으면 `CipherSource`는 곧바로 `doFinal()`로 간다. `getOutputSize(0)`이 0이므로 3.18.2는 오류 없이 빈 결과를 돌려줬다. Bouncy Castle뿐 아니라 SunJCE와 Conscrypt에서도 그랬다. 0바이트로 잘린 파일(원자적이지 않은 쓰기 도중의 크래시, 비워진 캐시, 공격자가 내용을 지운 경우)이 정상적인 빈 평문으로 돌아온 것이다. 3.19.0의 `CipherSource`는 직접 `doFinal()`을 호출했을 때와 똑같이 `AEADBadTagException`을 던진다.

**2. Bouncy Castle에서는 평문 길이가 16의 배수일 때마다 위조 태그가 통과했다.** 4,095바이트 위조는 거부됐고 4,096바이트 위조는 받아들여졌다. 위에서 잰 버퍼링 동작과 일치한다. 3.19.0은 `CipherSource`에서 이 문제를 고쳤다.

**3. `CipherSink`는 수정되지 않았다.** 3.19.0에서도 `CipherSink.doFinal()`은 `if (outputSize == 0) return null`로 시작한다. 3.19.0 태그와 `master`의 `CipherSink.kt`는 3.18.2 파일과 똑같다. 그래서 sink로 복호화하면 3.19.0에서도 0바이트 파일은 세 provider 모두에서, 4,096바이트 Bouncy Castle 위조는 그대로 받아들여진다. 암호화는 이 지름길의 영향을 받지 않는다. AES-GCM은 `doFinal()`에서 항상 16바이트 태그를 출력하므로 거기서 `getOutputSize(0)`이 0이 될 일이 없다. 따로 확인해 보니(결과는 생략) 세 provider 모두 0, 100, 4,096, 20,000바이트를 `CipherSink`와 `CipherSource`로 암호화한 결과를 일반 `doFinal()`로 문제없이 복호화할 수 있었다.

**4. 두 클래스 모두 빈 메시지를 복호화하지 못한다. 정상 메시지여도 마찬가지다.** 빈 내용을 Okio로 암호화할 수는 있지만, Okio로 다시 복호화할 수는 없다. 평문이 비어 있는 GCM 메시지는 16바이트 태그뿐이다. `update()`가 `getOutputSize(16)`을 묻고, 0을 받아서 `Buffer.writableSegment(0)`에 넘기면 `IllegalArgumentException: unexpected capacity`가 난다. 3.19.0의 `coerceAtLeast(1)` 수정은 `doFinal()`에만 들어갔고 `update()`에는 들어가지 않았다. 빈 메시지가 아니어도 upstream의 첫 read가 16바이트 이하를 돌려주면 똑같은 일이 생긴다.

```kotlin
import javax.crypto.Cipher
import javax.crypto.spec.GCMParameterSpec
import javax.crypto.spec.SecretKeySpec
import okio.Buffer
import okio.Source
import okio.buffer
import okio.cipherSource
import org.conscrypt.Conscrypt

/** A source that never returns more than [max] bytes per read, like a slow socket. */
class Trickle(private val delegate: Source, private val max: Long) : Source by delegate {
  override fun read(sink: Buffer, byteCount: Long) = delegate.read(sink, minOf(max, byteCount))
}

fun main() {
  val key = SecretKeySpec(ByteArray(16), "AES")
  val spec = GCMParameterSpec(128, ByteArray(12))
  val ciphertext = Cipher.getInstance("AES/GCM/NoPadding")
    .apply { init(Cipher.ENCRYPT_MODE, key, spec) }
    .doFinal(ByteArray(5000)) // genuine, untampered

  for (provider in listOf(Cipher.getInstance("AES/GCM/NoPadding").provider, Conscrypt.newProvider())) {
    for (max in listOf(1L, 16L, 17L, 8192L)) {
      val cipher = Cipher.getInstance("AES/GCM/NoPadding", provider)
        .apply { init(Cipher.DECRYPT_MODE, key, spec) }
      val result = try {
        val bytes = Trickle(Buffer().write(ciphertext), max).buffer()
          .cipherSource(cipher).buffer().readByteArray()
        "ok, ${bytes.size} B"
      } catch (e: IllegalArgumentException) {
        "IllegalArgumentException: ${e.message}"
      }
      println("%-9s first read <= %4d B -> %s".format(provider.name, max, result))
    }
  }
}
```

```text
== okio 3.19.0
SunJCE    first read <=    1 B -> IllegalArgumentException: unexpected capacity
SunJCE    first read <=   16 B -> IllegalArgumentException: unexpected capacity
SunJCE    first read <=   17 B -> ok, 5000 B
SunJCE    first read <= 8192 B -> ok, 5000 B
Conscrypt first read <=    1 B -> IllegalArgumentException: unexpected capacity
Conscrypt first read <=   16 B -> IllegalArgumentException: unexpected capacity
Conscrypt first read <=   17 B -> ok, 5000 B
Conscrypt first read <= 8192 B -> ok, 5000 B
```

3.18.2에서도 똑같은 여덟 줄이 나왔다. 실패하는 쪽으로 닫히므로(fail closed) 보안 문제는 아니다. 하지만 신뢰성 문제다. 복호화가 되느냐 마느냐가 네트워크나 파일 시스템이 바이트를 어떻게 쪼개 주느냐에 달려 있기 때문이다.

호출하는 쪽에서 알아 둘 점이 하나 더 있다. `AEADBadTagException`은 `IOException`이 아니라 `GeneralSecurityException`이다. Okio 읽기를 `catch (e: IOException)`으로 감싼 코드는 태그 검사 실패를 잡지 못한다.

## Android 앱에서는 무슨 의미인가

- **기본 provider.** Android는 특정 알고리즘에 어떤 provider가 쓰일지 보장하지 않지만, 대부분의 기기에서 기본 provider는 플랫폼 Conscrypt다. 내 실행에서 Conscrypt는 SunJCE처럼 버퍼링했고, 그래서 위조 태그 행은 항상 거부됐다. 0바이트 파일 행은 그렇지 않았다. 3.18.2에서, 그리고 3.19.0에서도 `CipherSink`를 거치면 빈 파일이 빈 평문으로 복호화됐다.
- **Android Keystore 키.** JVM에서는 돌려 볼 수 없었다. AOSP의 `AndroidKeyStoreAuthenticatedAESCipherSpi`를 보면 GCM 복호화는 streamer를 `BufferAllOutputUntilDoFinalStreamer`로 감싸고("to avoid leaking unauthenticated plaintext"), `engineGetOutputSize`는 `consumed - produced + inputLen - tagLength`를 0 아래로 내려가지 않게 잘라서 돌려준다. 이 소스로 보면 Keystore 키도 0바이트 경우까지 포함해 Conscrypt 행처럼 동작할 것으로 예상한다. 기기에서 확인하지는 않았다.
- **Bouncy Castle.** Android 암호화 가이드는 "BC" provider를 명시적으로 요청하지 말라고 하고, 그 알고리즘 상당수가 deprecated라고 말한다. `bcprov`를 앱에 넣어 가장 앞에 등록하는 앱은 얘기가 다르다. JVM에서 `Security.insertProviderAt(BouncyCastleProvider(), 1)` 뒤에 그냥 `Cipher.getInstance("AES/GCM/NoPadding")`을 호출하면 BC가 선택됐다.
- **실제로 어떤 Okio가 도는가.** OkHttp 5.5.1의 Gradle 메타데이터는 Okio 3.18.1을 요구하므로, 지금 대부분의 앱은 3.18.x로 해석된다. `com.squareup.okio:okio:3.19.0`을 직접 선언하면 Gradle이 그 버전을 고른다.

## 네 문제를 모두 피하는 패턴

Conscrypt, SunJCE, 그리고 (소스로 보면) Keystore는 복호화하는 동안 `update()`에서 아무것도 돌려주지 않는다. 태그가 확인될 때까지 provider가 어차피 평문 전체를 들고 있으므로, 이런 provider에서는 Okio로 AES-GCM 복호화를 스트리밍해도 메모리가 절약되지 않는다. 그래서 I/O는 Okio로 하고 암호 연산은 한 번에 하라는 게 내 제안이다(의견이다).

```kotlin
import java.security.SecureRandom
import javax.crypto.Cipher
import javax.crypto.SecretKey
import javax.crypto.spec.GCMParameterSpec
import javax.crypto.spec.SecretKeySpec
import okio.FileSystem
import okio.Path

private const val NONCE_BYTES = 12
private const val TAG_BITS = 128

/** Writes nonce || ciphertext+tag. The whole plaintext is sealed in one doFinal call. */
fun FileSystem.writeSealed(path: Path, key: SecretKey, plaintext: ByteArray) {
  val nonce = ByteArray(NONCE_BYTES).also(SecureRandom()::nextBytes)
  val cipher = Cipher.getInstance("AES/GCM/NoPadding")
  cipher.init(Cipher.ENCRYPT_MODE, key, GCMParameterSpec(TAG_BITS, nonce))
  val sealed = cipher.doFinal(plaintext)
  write(path) {
    write(nonce)
    write(sealed)
  }
}

/** Reads the whole file, then lets the provider verify the tag before returning anything. */
fun FileSystem.readSealed(path: Path, key: SecretKey): ByteArray {
  val file = read(path) { readByteArray() }
  require(file.size >= NONCE_BYTES + TAG_BITS / 8) { "$path is truncated (${file.size} B)" }
  val cipher = Cipher.getInstance("AES/GCM/NoPadding")
  cipher.init(Cipher.DECRYPT_MODE, key, GCMParameterSpec(TAG_BITS, file, 0, NONCE_BYTES))
  return cipher.doFinal(file, NONCE_BYTES, file.size - NONCE_BYTES)
}

fun main() {
  val fs = FileSystem.SYSTEM
  val key = SecretKeySpec(ByteArray(32).also(SecureRandom()::nextBytes), "AES")
  val path = FileSystem.SYSTEM_TEMPORARY_DIRECTORY / "sealed.bin"

  fun attempt(label: String) = println("%-16s %s".format(label, try {
    "ok, ${fs.readSealed(path, key).size} B"
  } catch (e: Exception) {
    "${e::class.simpleName}: ${e.message}"
  }))

  fs.writeSealed(path, key, ByteArray(4096))
  attempt("genuine 4096 B")

  val bytes = fs.read(path) { readByteArray() }
  bytes[bytes.lastIndex] = (bytes.last().toInt() xor 1).toByte()
  fs.write(path) { write(bytes) }
  attempt("forged tag")

  fs.writeSealed(path, key, ByteArray(0))
  attempt("genuine empty")

  fs.write(path) { }
  attempt("0 B file")
  fs.delete(path)
}
```

```text
genuine 4096 B   ok, 4096 B
forged tag       AEADBadTagException: Tag mismatch
genuine empty    ok, 0 B
0 B file         IllegalArgumentException: /tmp/sealed.bin is truncated (0 B)
```

명시적인 길이 검사는 이중 안전장치다. 바이트가 모자라면 `doFinal`도 예외를 던지기 때문이다(위의 `doFinal(all)` 열 참고). 그래도 메시지가 더 분명하고, 파일에서 nonce를 잘라 내기 전에 검사가 끝난다. 메모리에 다 올리기에는 너무 큰 파일이라면 GCM 스트림 하나 대신 Tink의 Streaming AEAD처럼 세그먼트마다 인증하는 청크 포맷을 쓰자. 그리고 임시 파일에 쓴 뒤 rename해서, 크래시가 나도 반쯤 쓰인 파일이 남지 않게 하자.

## Android 관점에서 본 3.19.0의 나머지 변경

다른 changelog 항목 중 무엇이 JVM까지 닿는지 보려고 `okio-jvm` 3.18.2와 3.19.0 sources jar를 diff했다. 이 항목들은 테스트하지 않았다.

| 항목 | JVM/Android에 해당? |
|---|---|
| ZIP64 헤더를 쓰지만 64비트가 필요 없는 엔트리에서 `openZip`이 offset/압축 크기를 올바르게 읽음 | 예 (`ZipFiles.kt`) |
| `listRecursively()` / `deleteRecursively()`가 깨진 symlink와 순환을 견딤 | 예 (공용 `FileSystem.kt`) |
| `Throttler`가 속도 증가를 즉시 반영 | 예 (`Throttler.kt`) |
| `ByteString.base64Url()` 바이너리 호환성 수정 | 아니오. 수정은 `nonAppleMain`에 있고 JVM `ByteString`은 바뀌지 않았다. |
| segmented 키를 쓰는 HMAC, HMAC 상태 초기화 | `jvmMain` 변경 없음. changelog도 상태 초기화 버그는 JVM에 영향이 없었다고 한다. |
| changelog에 없음: `DefaultSocket.close()`가 Android 10, 11의 Conscrypt `RuntimeException("bio == null")`을 무시 | 예 (`jvmMain/okio/internal/DefaultSocket.kt`) |

## 이 테스트의 한계

모든 실행은 JVM에서 했다. "Android는 Conscrypt 행처럼 동작한다"는 같은 라이브러리라는 점에 근거한 예상이지 기기 측정값이 아니다. Keystore에 대한 결론은 AOSP 소스를 읽고 내린 것이다. changelog가 함께 언급한 AES/CCM은 이 글의 매트릭스에 넣지 않았다. `CipherSink`의 빈틈과 `update()` 크래시는 이 글을 쓰기 전에 upstream에 제보하지 않았다.

## 정리

- `CipherSource`로 복호화한다면 Okio 3.19.0으로 올리자. 이제 `doFinal()`을 항상 호출하므로 0바이트 파일과, 길이가 16의 배수인 Bouncy Castle 위조가 모두 거부된다.
- 3.19.0에서도 AEAD 데이터를 `CipherSink`로 복호화하지 말자. `getOutputSize(0)`이 0이면 여전히 `doFinal()`을 건너뛴다.
- 두 클래스 모두 빈 메시지나 16바이트 이하의 첫 read를 처리하지 못한다. 둘 다 `IllegalArgumentException`을 던진다.
- 메모리에 들어가는 파일이라면 Okio로 바이트를 읽고 `Cipher.doFinal`은 직접 호출하자. 버퍼링하는 provider에서는 스트리밍 복호화를 해도 어차피 메모리가 절약되지 않는다.
- 복호화 코드 주변에서는 `IOException`뿐 아니라 `GeneralSecurityException`도 잡자.

## References

- Okio changelog (3.19.0, 3.18.x): https://raw.githubusercontent.com/square/okio/master/CHANGELOG.md
- Okio 3.19.0 `CipherSource.kt`: https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/jvmMain/kotlin/okio/CipherSource.kt
- Okio 3.18.2 `CipherSource.kt`: https://raw.githubusercontent.com/square/okio/parent-3.18.2/okio/src/jvmMain/kotlin/okio/CipherSource.kt
- Okio 3.19.0 `CipherSink.kt`: https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/jvmMain/kotlin/okio/CipherSink.kt
- Okio 3.19.0 `nonAppleMain` `ByteString.kt` (base64Url 수정): https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/nonAppleMain/kotlin/okio/ByteString.kt
- Maven Central의 Okio 3.19.0: https://central.sonatype.com/artifact/com.squareup.okio/okio/3.19.0
- AOSP `AndroidKeyStoreAuthenticatedAESCipherSpi.java`: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/keystore/java/android/security/keystore2/AndroidKeyStoreAuthenticatedAESCipherSpi.java
- Android 암호화 가이드 (provider, deprecated Bouncy Castle 알고리즘): https://developer.android.com/privacy-and-security/cryptography
- Conscrypt README (Android 플랫폼 provider): https://raw.githubusercontent.com/google/conscrypt/master/README.md
- `javax.crypto.Cipher` (Java 21): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/Cipher.html
- Tink Streaming AEAD: https://developers.google.com/tink/streaming-aead
