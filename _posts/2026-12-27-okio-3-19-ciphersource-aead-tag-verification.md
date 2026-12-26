---
title: "Okio 3.19 makes CipherSource check AES-GCM tags. CipherSink still skips the check, and empty messages crash both"
tags: [android, kotlin, okio, security]
---

Okio ships in almost every Android app, because OkHttp depends on it. It also has two small JVM-only classes that make encryption look like any other stream: `CipherSource` and `CipherSink`. You give them a `javax.crypto.Cipher`, and you can read or write an encrypted file with the same `BufferedSource`/`BufferedSink` code you use everywhere else.

Okio **3.19.0** (changelog date December 22, 2026; on Maven Central since December 23) starts its changelog with this item:

> Fix: Unconditionally call `doFinal()` in `CipherSource`. We have received a bug report that skipping `doFinal()` could prevent AES/GCM and AES/CCM tags from being verified.

With AES-GCM, `doFinal()` is where the provider checks the authentication tag. If `doFinal()` is skipped, you can get back plaintext nobody authenticated. The changelog doesn't say when it was skipped, which providers are affected, or whether `CipherSink` had the same problem. I ran a small matrix on the JVM to find out: Okio 3.18.2 vs 3.19.0, three JCA providers, forged and genuine inputs. Short version: the source side is fixed. The sink side still skips the check in 3.19.0. And neither class can decrypt an empty AES-GCM message at all.

## Versions used

| Component | Version |
|---|---|
| Okio (`okio-jvm`) | 3.18.2 (September 4, 2026) and 3.19.0 (December 22, 2026) |
| Conscrypt (`conscrypt-openjdk-uber`) | 2.10.0 |
| Bouncy Castle (`bcprov-jdk18on`) | 1.87 |
| Kotlin Gradle plugin / Gradle | 2.5.0 / 8.14.9 |
| JDK | OpenJDK 21.0.13 (SunJCE provider) |

Everything below ran on the JVM. I used Conscrypt's OpenJDK build as a stand-in for Android's default provider, because Android's platform provider is built from the same project. I didn't run anything on a device, and I didn't test Android Keystore keys. For the Keystore I only read its source; see below.

## Background: where the tag check happens

An AEAD cipher like AES-GCM encrypts and authenticates in one step. The ciphertext ends with a 16-byte tag. When you decrypt, the provider recomputes the tag and throws `AEADBadTagException` from `doFinal()` if it doesn't match. That `doFinal()` call is the only place the check can happen.

`CipherSource` works like this. While the upstream source has data, it calls `cipher.update()` on one segment at a time. Before each call it asks `cipher.getOutputSize(n)` how much room to reserve. When the upstream source is exhausted, it calls `doFinal()`. Until 3.18.2, `doFinal()` started with a shortcut:

```diff
   private fun doFinal() {
     val outputSize = cipher.getOutputSize(0)
-    if (outputSize == 0) return
 
     // For block cipher, output size cannot exceed block size in doFinal.
-    val s = buffer.writableSegment(outputSize)
+    val s = buffer.writableSegment(outputSize.coerceAtLeast(1))
 
     val ciphered = cipher.doFinal(s.data, s.pos)
```

That diff is the whole 3.19.0 change to `CipherSource.kt` (I diffed the two sources jars). For a padding block cipher like AES-CBC, "no output expected" really does mean nothing is left to do. For an AEAD cipher it doesn't. The cipher may expect no more plaintext and still have a tag to verify.

So when does `getOutputSize(0)` return 0 at the end of a stream? It depends on how the provider buffers plaintext while decrypting. I measured this with a 4,096-byte message (4,112 bytes of ciphertext). SunJCE's `update()` returned 0 bytes, and `getOutputSize(0)` was 4,096 afterwards: it holds all the plaintext until the tag is checked. Bouncy Castle's `update()` returned all 4,096 bytes right away, and `getOutputSize(0)` was 0. For 4,095 bytes it returned 4,080 bytes and kept 15 back. So Bouncy Castle streams unauthenticated plaintext. At the end it holds only the 16 tag bytes whenever the plaintext length is a multiple of 16, and that is exactly when the shortcut fires.

## The experiment

The program decrypts the same input three ways: through `CipherSource`, through `CipherSink`, and with one plain `cipher.doFinal(allBytes)` as the control. It does this for six inputs: a zero-byte file, a genuine empty message (just a tag), forged messages of 100, 4,095 and 4,096 bytes (one bit of the tag flipped), and a genuine 4,096-byte message.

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

I ran `gradle -q run -Pokio=3.18.2` and then `-Pokio=3.19.0`. Here is Okio 3.18.2:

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

And Okio 3.19.0:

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

## What the matrix says

**1. A zero-byte file used to decrypt to "nothing", with every provider.** This is the case that matters most on Android, and the changelog doesn't mention it. If the upstream source is empty, `CipherSource` goes straight to `doFinal()`. `getOutputSize(0)` is 0, so 3.18.2 returned an empty result with no error. That happened with SunJCE and Conscrypt too, not just Bouncy Castle. A file truncated to zero bytes (a crash in the middle of a non-atomic write, a cleared cache, an attacker deleting the contents) came back as a valid empty plaintext. In 3.19.0 `CipherSource` throws `AEADBadTagException`, the same as calling `doFinal()` yourself.

**2. With Bouncy Castle, forged tags passed whenever the plaintext length was a multiple of 16.** The 4,095-byte forgery was rejected and the 4,096-byte one was accepted. That matches the buffering measurement above. 3.19.0 fixes this for `CipherSource`.

**3. `CipherSink` didn't get the fix.** In 3.19.0, `CipherSink.doFinal()` still begins with `if (outputSize == 0) return null`. The `CipherSink.kt` at the 3.19.0 tag and on `master` is identical to the 3.18.2 file. So the 3.19.0 run still accepts the zero-byte file on all three providers and the 4,096-byte Bouncy Castle forgery when decryption goes through a sink. Encryption isn't affected by this shortcut, because AES-GCM always outputs the 16-byte tag at `doFinal()`, so `getOutputSize(0)` is never 0 there. In a separate check (not shown), encrypting 0, 100, 4,096 and 20,000 bytes through both `CipherSink` and `CipherSource` with all three providers produced ciphertext that a plain `doFinal()` decrypted correctly.

**4. Neither class can decrypt an empty message, even a genuine one.** You can encrypt empty content with Okio, but you can't decrypt it back with Okio. A GCM message with an empty plaintext is just the 16-byte tag. `update()` asks `getOutputSize(16)`, gets 0, and passes it to `Buffer.writableSegment(0)`, which throws `IllegalArgumentException: unexpected capacity`. The `coerceAtLeast(1)` fix in 3.19.0 was applied to `doFinal()` only, not to `update()`. The same thing happens with non-empty messages whenever the first read from upstream returns 16 bytes or fewer:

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

3.18.2 printed the same eight lines. It fails closed, so it isn't a security problem. It is a reliability problem: whether decryption works depends on how the network or file system happened to split the bytes.

One more detail for callers: `AEADBadTagException` is a `GeneralSecurityException`, not an `IOException`. Code that wraps Okio reads in `catch (e: IOException)` won't catch a failed tag check.

## What this means for an Android app

- **Default provider.** Android doesn't guarantee which provider you get for a given algorithm, but its platform Conscrypt is the default provider on most devices. In my runs Conscrypt buffers like SunJCE, so the forged-tag rows were always rejected. The zero-byte-file row was not: on 3.18.2, and on 3.19.0 through `CipherSink`, an empty file decrypted to an empty plaintext.
- **Android Keystore keys.** I couldn't run these on a JVM. In AOSP's `AndroidKeyStoreAuthenticatedAESCipherSpi`, GCM decryption wraps its streamer in `BufferAllOutputUntilDoFinalStreamer` ("to avoid leaking unauthenticated plaintext"), and `engineGetOutputSize` returns `consumed - produced + inputLen - tagLength`, clamped at 0. From that source, I'd expect Keystore keys to behave like the Conscrypt rows, including the zero-byte case. I haven't verified that on a device.
- **Bouncy Castle.** Android's crypto guide says requesting the "BC" provider explicitly is discouraged and that many of its algorithms are deprecated. Apps that bundle `bcprov` and register it first are a different story. On the JVM, after `Security.insertProviderAt(BouncyCastleProvider(), 1)`, a plain `Cipher.getInstance("AES/GCM/NoPadding")` resolved to BC.
- **Which Okio you actually run.** OkHttp 5.5.1's Gradle metadata requires Okio 3.18.1, so most apps resolve 3.18.x today. Declaring `com.squareup.okio:okio:3.19.0` directly is enough for Gradle to pick it.

## A pattern that avoids all four problems

With Conscrypt, SunJCE and (from the source) the Keystore, `update()` returns nothing while you decrypt. The provider holds the whole plaintext until the tag checks out anyway, so streaming AES-GCM decryption through Okio doesn't save memory on those providers. My suggestion (this is opinion) is to keep Okio for I/O and do the crypto in one call:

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

The explicit length check is belt and braces, because `doFinal` on too few bytes also throws (see the `doFinal(all)` column above). It gives a clearer message, and it runs before the nonce is sliced out of the file. If your files are too large to hold in memory, use a chunked format that authenticates each segment, such as Tink's Streaming AEAD, instead of a single GCM stream. Also write to a temporary file and rename it, so a crash can't leave a half-written file behind.

## The rest of 3.19.0, from an Android point of view

I diffed the `okio-jvm` 3.18.2 and 3.19.0 sources jars to see which other changelog items reach the JVM. I didn't test these.

| Item | Reaches JVM/Android? |
|---|---|
| `openZip` reads the right offset/compressed size for ZIP64 entries that don't need 64 bits | Yes (`ZipFiles.kt`) |
| `listRecursively()` / `deleteRecursively()` survive broken symlinks and cycles | Yes (shared `FileSystem.kt`) |
| `Throttler` applies rate increases immediately | Yes (`Throttler.kt`) |
| `ByteString.base64Url()` binary-compat fix | No. The fix is in `nonAppleMain`; the JVM `ByteString` didn't change. |
| HMAC with a segmented key; HMAC state reset | No `jvmMain` change. The changelog says the reset bug didn't affect the JVM. |
| Not in the changelog: `DefaultSocket.close()` ignores Conscrypt's `RuntimeException("bio == null")` on Android 10 and 11 | Yes (`jvmMain/okio/internal/DefaultSocket.kt`) |

## Limits of this test

All runs were on the JVM. "Android behaves like the Conscrypt rows" is an expectation based on the same library, not a device measurement. The Keystore conclusion comes from reading AOSP source. AES/CCM, which the changelog also names, isn't part of the article's matrix. I didn't file the `CipherSink` gap or the `update()` crash upstream before writing this.

## Takeaways

- Upgrade to Okio 3.19.0 if you decrypt with `CipherSource`. It now always calls `doFinal()`, so a zero-byte file and a Bouncy Castle forgery whose length is a multiple of 16 are both rejected.
- Don't decrypt AEAD data through `CipherSink`, even on 3.19.0. It still skips `doFinal()` when `getOutputSize(0)` is 0.
- Neither class handles empty messages or a first read of 16 bytes or fewer. Both throw `IllegalArgumentException`.
- For files that fit in memory, read the bytes with Okio and call `Cipher.doFinal` yourself. With buffering providers, streaming decryption doesn't save memory anyway.
- Catch `GeneralSecurityException` as well as `IOException` around decryption.

## References

- Okio changelog (3.19.0, 3.18.x): https://raw.githubusercontent.com/square/okio/master/CHANGELOG.md
- Okio 3.19.0 `CipherSource.kt`: https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/jvmMain/kotlin/okio/CipherSource.kt
- Okio 3.18.2 `CipherSource.kt`: https://raw.githubusercontent.com/square/okio/parent-3.18.2/okio/src/jvmMain/kotlin/okio/CipherSource.kt
- Okio 3.19.0 `CipherSink.kt`: https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/jvmMain/kotlin/okio/CipherSink.kt
- Okio 3.19.0 `nonAppleMain` `ByteString.kt` (base64Url fix): https://raw.githubusercontent.com/square/okio/parent-3.19.0/okio/src/nonAppleMain/kotlin/okio/ByteString.kt
- Okio 3.19.0 on Maven Central: https://central.sonatype.com/artifact/com.squareup.okio/okio/3.19.0
- AOSP `AndroidKeyStoreAuthenticatedAESCipherSpi.java`: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/keystore/java/android/security/keystore2/AndroidKeyStoreAuthenticatedAESCipherSpi.java
- Android cryptography guide (providers, deprecated Bouncy Castle algorithms): https://developer.android.com/privacy-and-security/cryptography
- Conscrypt README (platform provider on Android): https://raw.githubusercontent.com/google/conscrypt/master/README.md
- `javax.crypto.Cipher` (Java 21): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/Cipher.html
- Tink Streaming AEAD: https://developers.google.com/tink/streaming-aead
