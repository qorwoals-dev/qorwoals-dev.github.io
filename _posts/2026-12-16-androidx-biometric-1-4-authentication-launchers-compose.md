---
title: "AndroidX Biometric 1.4.0: moving from BiometricPrompt callbacks to authentication launchers and Compose"
tags: [android, biometric, jetpack-compose, kotlin]
---

If your app asks for a fingerprint or face before a payment, a passkey sign-in or a vault unlock, you probably use `androidx.biometric`. Until this month, the stable version was 1.1.0. Its `BiometricPrompt` is tied to a `FragmentActivity` or `Fragment` and reports results through three separate callback methods. In a Compose app that usually means some glue code: an Activity that extends `FragmentActivity`, a prompt object created in `onCreate`, and state that has to survive rotation.

AndroidX Biometric **1.4.0** went stable on December 2, 2026. On December 15 the Android Developers Blog announced it, together with the new **`biometric-compose`** artifact. The new API looks a lot like the Activity Result API: you register a launcher, build a typed request, and get exactly one final result.

In this post I go through the new API, map the old code to it, and point out a few rules you only find in the KDoc or the source. I compiled every Kotlin example here against the real 1.4.0 artifacts. I had no device to run the prompts on, so the on-device behavior described below comes from the docs and the library source, and I say where.

## Versions used

| Component | Version |
|---|---|
| `androidx.biometric:biometric` and `androidx.biometric:biometric-compose` | 1.4.0 (December 2, 2026) |
| Kotlin compiler (with the bundled Compose compiler plugin) | 2.5.0 |
| Compose UI / Foundation / Runtime | 1.13.1 (Compose BOM 2026.12.00) |
| Compose Material3 | 1.5.0 |
| `androidx.activity:activity-compose` | 1.13.0 |
| Android platform used to compile (`android.jar`) | API 36.1 |
| JDK | OpenJDK 21.0.13 |

I didn't use the Android Gradle plugin. I resolved the AARs from Google Maven, pulled out their `classes.jar` files, and compiled with `kotlinc` against `android.jar`. That checks API names, types and overloads. It doesn't check Android Lint, resource merging, or anything that happens at runtime on a device.

## Background: what changed and why

The old API works like this. You create `BiometricPrompt(activity, executor, callback)`, build a `PromptInfo`, and call `authenticate()`. The callback has `onAuthenticationSucceeded`, `onAuthenticationError` and `onAuthenticationFailed`. Even an intentional tap on the negative button ("Use password") comes back as an error, `ERROR_NEGATIVE_BUTTON`. Developers also had to know rules that the types didn't enforce. For example, a `CryptoObject` only makes sense with strong (Class 3) biometrics.

The blog post lists three goals for 1.4.0:

- direct use from composables and from any `ComponentActivity`
- request builders that reject invalid combinations at compile time
- richer prompts: bulleted lists and up to four custom fallback buttons

The release notes show this was a long redesign. `registerForAuthenticationResult()` arrived in 1.4.0-alpha03 (March 2025), `biometric-compose` in alpha05 (December 2025), and multiple fallbacks in alpha06 (March 2026). Version 1.2.0 never left alpha, and there is no 1.3.0, so 1.4.0 is the first new stable release since 1.1.0.

Three practical details from the published artifacts:

- **minSdk is 24.** That's in the AAR manifest. The alpha05 notes mention a move from 21 to 23, but the stable artifact says 24, in line with the AndroidX-wide minSdk change from July 2026.
- **You need compileSdk 36.1 or newer and AGP 8.9.1 or newer.** The AAR metadata says `minCompileSdk=36`, `minCompileMinorSdk=1`, and `minAndroidGradlePluginVersion=8.9.1`.
- **`biometric-ktx` is gone.** Its last version is 1.4.0-alpha02. The blog says to remove it, because the Kotlin APIs now live in the main artifacts. (At the time of writing, the "Declaring dependencies" snippet on the release-notes page still mentions `biometric-ktx` and an `alpha02` version. Don't copy it.)

```kotlin
// build.gradle.kts (app module)
dependencies {
    implementation("androidx.biometric:biometric:1.4.0")
    // Compose apps: this also pulls in biometric 1.4.0
    implementation("androidx.biometric:biometric-compose:1.4.0")
}
```

## How the new API is built

There are four pieces.

**1. A request type.** `AuthenticationRequest` has two subclasses:

- `AuthenticationRequest.Biometric`: biometrics, with optional fallbacks
- `AuthenticationRequest.Credential`: PIN, pattern or password only. Annotated `@RequiresApi(R)`, so API 30 and up.

In Kotlin you build them with `biometricRequest(title, vararg fallbacks) { ... }` and `credentialRequest(title) { ... }`. Java callers use the nested `Builder` classes.

**2. Strength as a type.** `Biometric.Strength.Class2` is an `object`. `Biometric.Strength.Class3` is a class with an optional `cryptoObject` parameter. The only way to attach a `CryptoObject` to a biometric request is through `Class3`. That is the compile-time check the blog post talks about. The default strength is `Class2`.

**3. Fallbacks as values.** `Biometric.Fallback.DeviceCredential` lets the user switch to the screen lock. `Biometric.Fallback.CustomOption(text, iconType)` is your own button. There are four icon constants: `ICON_TYPE_PASSWORD`, `ICON_TYPE_QR_CODE`, `ICON_TYPE_ACCOUNT` and `ICON_TYPE_GENERIC`.

**4. One result.** `AuthenticationResult` is a sealed interface with three cases:

- `Success(crypto, authType)`
- `Error(errorCode, errString)`
- `CustomFallbackSelected(fallback)`

The `AuthenticationResultCallback` delivers it through `onAuthResult`, which its KDoc says is called "once and only once per authentication session". Failed attempts, such as a fingerprint that isn't recognized, go to a separate `onAuthAttemptFailed()`. It has a default empty body. Its KDoc advises against showing your own message there, because the system prompt already says "Not recognized".

To get a launcher, call one of these:

- `ComponentActivity.registerForAuthenticationResult(...)` or `Fragment.registerForAuthenticationResult(...)` (Kotlin file facade `AuthenticationUtils`)
- `rememberAuthenticationLauncher(...)` from `androidx.biometric.compose`

Each has an overload that takes an `Executor`. Without one, callbacks run on the main thread.

## Before and after: an Activity

Here is the old version: a `FragmentActivity`, three callbacks, and the negative button arriving as an error code.

```kotlin
package com.example.bank

import android.os.Bundle
import android.widget.Button
import androidx.biometric.BiometricManager.Authenticators.BIOMETRIC_STRONG
import androidx.biometric.BiometricPrompt
import androidx.core.content.ContextCompat
import androidx.fragment.app.FragmentActivity

// Before: BiometricPrompt needs a FragmentActivity (or Fragment)
// and reports results through three callback methods.
class LegacyPaymentActivity : FragmentActivity() {
    private lateinit var prompt: BiometricPrompt

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        prompt = BiometricPrompt(
            this,
            ContextCompat.getMainExecutor(this),
            object : BiometricPrompt.AuthenticationCallback() {
                override fun onAuthenticationSucceeded(
                    result: BiometricPrompt.AuthenticationResult,
                ) = approvePayment()

                override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
                    // The "Use password" button also lands here,
                    // as ERROR_NEGATIVE_BUTTON.
                    if (errorCode == BiometricPrompt.ERROR_NEGATIVE_BUTTON) askForPassword()
                }

                override fun onAuthenticationFailed() {
                    // One attempt failed; the prompt stays open.
                }
            },
        )
        val promptInfo = BiometricPrompt.PromptInfo.Builder()
            .setTitle("Confirm payment")
            .setNegativeButtonText("Use password")
            .setAllowedAuthenticators(BIOMETRIC_STRONG)
            .build()
        setContentView(
            Button(this).apply {
                text = "Pay"
                setOnClickListener { prompt.authenticate(promptInfo) }
            },
        )
    }

    private fun approvePayment() {}
    private fun askForPassword() {}
}
```

And here is the same flow with 1.4.0:

```kotlin
package com.example.bank

import android.os.Bundle
import android.widget.Button
import androidx.activity.ComponentActivity
import androidx.biometric.AuthenticationRequest.Biometric
import androidx.biometric.AuthenticationRequest.Companion.biometricRequest
import androidx.biometric.AuthenticationResult
import androidx.biometric.AuthenticationResultCallback
import androidx.biometric.registerForAuthenticationResult

private val UsePassword = Biometric.Fallback.CustomOption("Use password")

// After: a plain ComponentActivity, a launcher registered as a field,
// and one result callback.
class PaymentActivity : ComponentActivity() {
    private val authLauncher = registerForAuthenticationResult(
        resultCallback = object : AuthenticationResultCallback {
            override fun onAuthResult(result: AuthenticationResult) {
                when (result) {
                    is AuthenticationResult.Success -> approvePayment()
                    is AuthenticationResult.CustomFallbackSelected -> askForPassword()
                    is AuthenticationResult.Error -> showError(result.errString)
                }
            }

            override fun onAuthAttemptFailed() {
                // Optional: count failed attempts for analytics.
            }
        },
    )

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(
            Button(this).apply {
                text = "Pay"
                setOnClickListener {
                    authLauncher.launch(
                        biometricRequest(title = "Confirm payment", UsePassword) {
                            setMinStrength(Biometric.Strength.Class3())
                        },
                    )
                }
            },
        )
    }

    private fun approvePayment() {}
    private fun askForPassword() {}
    private fun showError(message: CharSequence) {}
}
```

The `when` has no `else` branch and still compiles, because `AuthenticationResult` is sealed. If a future version adds a new result type, you'll get a compiler error instead of a silent gap. The "Use password" tap is now a `CustomFallbackSelected`. The KDoc of `ERROR_NEGATIVE_BUTTON` says this constant is not used for `AuthenticationResult.Error` in the new API.

Two rules from the KDoc of `registerForAuthenticationResult`:

- **Register unconditionally,** typically as a field initializer, just like `registerForActivityResult`.
- **Register only once per Activity or Fragment.** If you call it more than once, "only the callback registered by the last invocation will be saved and receive authentication results".

The source adds one more detail. If you call `launch()` before the lifecycle reaches `STARTED`, the request waits and runs on `ON_START`. If the lifecycle is already `DESTROYED`, the call is logged and dropped.

## In Compose: a transfer confirmation with a list and two fallbacks

This is the case the blog post uses as its example: a banking prompt that shows the transaction details and offers recovery options.

```kotlin
package com.example.bank

import androidx.biometric.AuthenticationRequest.Biometric
import androidx.biometric.AuthenticationRequest.BodyContent
import androidx.biometric.AuthenticationRequest.Companion.biometricRequest
import androidx.biometric.AuthenticationResult
import androidx.biometric.PromptContentItemBulletedText
import androidx.biometric.compose.rememberAuthenticationLauncher
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

// Top-level values: the result hands back the same instance you passed in.
val PasswordFallback = Biometric.Fallback.CustomOption(
    text = "Use password",
    iconType = Biometric.Fallback.ICON_TYPE_PASSWORD,
)
val QrFallback = Biometric.Fallback.CustomOption(
    text = "Scan QR code",
    iconType = Biometric.Fallback.ICON_TYPE_QR_CODE,
)

sealed interface TransferAuth {
    data object Approved : TransferAuth
    data object PasswordRequested : TransferAuth
    data object QrRequested : TransferAuth
    data class Failed(val code: Int, val message: String) : TransferAuth
}

@Composable
fun ConfirmTransferButton(
    amount: String,
    recipient: String,
    onAuth: (TransferAuth) -> Unit,
) {
    val launcher = rememberAuthenticationLauncher { result ->
        val outcome = when (result) {
            is AuthenticationResult.Success -> TransferAuth.Approved
            is AuthenticationResult.CustomFallbackSelected ->
                if (result.fallback === QrFallback) TransferAuth.QrRequested
                else TransferAuth.PasswordRequested
            is AuthenticationResult.Error ->
                TransferAuth.Failed(result.errorCode, result.errString.toString())
        }
        onAuth(outcome)
    }

    Button(
        onClick = {
            launcher.launch(
                // Order matters: before API 36.1 only the first fallback is shown.
                biometricRequest("Confirm transfer", PasswordFallback, QrFallback) {
                    setMinStrength(Biometric.Strength.Class3())
                    setContent(
                        BodyContent.VerticalList(
                            description = "Please check the details",
                            items = listOf(
                                PromptContentItemBulletedText("Amount: $amount"),
                                PromptContentItemBulletedText("To: $recipient"),
                            ),
                        ),
                    )
                },
            )
        },
    ) {
        Text("Send $amount")
    }
}
```

A few things here come from reading the library source rather than from running it:

- **Passing a new lambda on every recomposition is fine.** `rememberAuthenticationLauncher` stores your callback with `rememberUpdatedState`, so the latest lambda gets the result.
- **The launcher identifies itself with a key from `rememberSaveable`,** and keeps its state in a ViewModel. That's how a prompt stays connected across rotation and foldable changes, as the blog post promises. I couldn't test this without a device.
- **`CustomFallbackSelected.fallback` is the same `CustomOption` instance you put in the request.** `CustomOption` doesn't override `equals`, so I keep the options as top-level values and compare them with `===`. Comparing `fallback.text` works too.
- **The composable needs a `LocalViewModelStoreOwner`.** If there isn't one, it fails with a `checkNotNull` error.

**Upgrade to 1.4.0, not an earlier release.** 1.4.0-rc01 fixed a bug where a finished or disposed `rememberAuthenticationLauncher` re-subscribed on `ON_START` and caught results meant for later requests.

## Rules the types don't enforce

Not every rule is checked by the compiler. I compiled a small check against the 1.4.0 JAR and ran it on a plain JVM. The request classes don't call Android APIs when you build them, so this works without a device:

```kotlin
import androidx.biometric.AuthenticationRequest.Biometric
import androidx.biometric.AuthenticationRequest.Biometric.Fallback
import androidx.biometric.AuthenticationRequest.Companion.biometricRequest

fun main() {
    println("max fallbacks: ${Biometric.getMaxFallbackOptions()}")

    val ok = biometricRequest("Pay", Fallback.CustomOption("Use password"), Fallback.DeviceCredential) {
        setMinStrength(Biometric.Strength.Class3())
    }
    println("ok: ${ok.authFallbacks.size} fallbacks, class3=${ok.minStrength is Biometric.Strength.Class3}")

    val noFallbacks = biometricRequest("Pay") {}
    println("defaults: fallbacks=${noFallbacks.authFallbacks.size}, class2=${noFallbacks.minStrength == Biometric.Strength.Class2}, confirm=${noFallbacks.isConfirmationRequired}")

    runCatching {
        biometricRequest("Pay", Fallback.DeviceCredential, Fallback.DeviceCredential) {}
    }.onFailure { println("${it::class.simpleName}: ${it.message}") }

    runCatching {
        val five = Array(5) { Fallback.CustomOption("Option $it") }
        biometricRequest("Pay", *five) {}
    }.onFailure { println("${it::class.simpleName}: ${it.message}") }
}
```

Output:

```text
max fallbacks: 4
ok: 2 fallbacks, class3=true
defaults: fallbacks=0, class2=true, confirm=true
IllegalArgumentException: At most one DeviceCredential can be provided as a fallback option.
IllegalArgumentException: Maximum fallback option count exceeded. A maximum of 4 fallbacks are allowed.
```

So the request throws when you build it, before anything reaches the screen. Note the defaults: with no fallbacks you get a default "Cancel" button, the strength is `Class2`, and confirmation is required.

The KDoc and source also list version-dependent behavior. None of it throws:

- **Multiple fallbacks need API 36.1.** On older versions only the first fallback is shown, as the negative button without an icon. The rest are ignored. Put the most important option first.
- **`VerticalList` and `ContentViewWithMoreOptionsButton` need API 35.** On older devices the body is ignored. Don't put information there that the user must see. The "more options" button also needs the `SET_BIOMETRIC_DIALOG_ADVANCED` permission.
- **`Class3` plus `DeviceCredential` isn't supported on API 28 and 29.** Below API 28, that combination can't carry a `CryptoObject`.
- **Credential-only requests need API 30.**

## Crypto: the compile-time part

For a key that requires authentication, attach the `CryptoObject` through `Class3`:

```kotlin
package com.example.bank

import androidx.biometric.AuthenticationRequest.Biometric
import androidx.biometric.AuthenticationRequest.Companion.biometricRequest
import androidx.biometric.AuthenticationResult
import androidx.biometric.AuthenticationResultLauncher
import androidx.biometric.BiometricPrompt
import javax.crypto.Cipher

// The CryptoObject can only be attached to Strength.Class3.
fun launchDecrypt(launcher: AuthenticationResultLauncher, cipher: Cipher) {
    launcher.launch(
        biometricRequest("Unlock your vault", Biometric.Fallback.CustomOption("Cancel")) {
            setMinStrength(Biometric.Strength.Class3(BiometricPrompt.CryptoObject(cipher)))
        },
    )
}

// In the result callback, the unlocked Cipher comes back on Success.
fun decryptOnSuccess(result: AuthenticationResult, encrypted: ByteArray): ByteArray? =
    result.success()?.crypto?.cipher?.doFinal(encrypted)
```

If you try to pair crypto with weak biometrics, the code doesn't compile:

```kotlin
setMinStrength(Biometric.Strength.Class2(BiometricPrompt.CryptoObject(cipher)))
```

```text
error: unresolved reference 'Class2'.
```

The message is a bit cryptic. `Class2` is an `object`, so it has no constructor that takes a `CryptoObject`. In the old API, the same mistake compiled and only failed at runtime. 1.4.0 also adds a `CryptoObject(KeyAgreement)` constructor, annotated `@RequiresApi(BAKLAVA_1)` (API 36.1).

## Trade-offs and when to migrate

- **You don't have to migrate all at once.** `BiometricPrompt` and `PromptInfo` are not deprecated in 1.4.0, and the blog post says existing code keeps working next to the new launchers. You can move one screen at a time.
- **No more `FragmentActivity` in your code, but the dependency stays.** The `biometric` POM still depends on `fragment` and `appcompat`, and the library still contains fragment-based UI internally (for example `FingerprintDialogFragment`).
- **The official guide hasn't caught up.** The "Show a biometric authentication dialog" guide (last updated December 4, 2026) still shows only the `BiometricPrompt` constructor. For now, the KDoc and the source are the most complete documentation for the new API.
- **One launcher per host.** The KDoc warns against registering several launchers in one Activity or Fragment. In Compose, each `rememberAuthenticationLauncher` call gets its own saveable key. I didn't test several launchers on one screen.
- **What I couldn't check.** I didn't check the device behavior described in the blog post: rotation continuity, Wear OS credential handling, and the four-button fallback page. I described those from the docs and the source.

## Takeaways

- Biometric 1.4.0 (stable December 2, 2026) brings an Activity-Result-style API: `registerForAuthenticationResult` for Activities and Fragments, `rememberAuthenticationLauncher` for Compose, one sealed `AuthenticationResult`, and `onAuthAttemptFailed` for failed attempts.
- Check your build before upgrading: compileSdk 36.1 or newer, AGP 8.9.1 or newer, minSdk 24. Remove `biometric-ktx`.
- Use `Class3(cryptoObject)` for crypto. Weak biometrics with crypto no longer compile.
- Fallback limits (at most four, at most one `DeviceCredential`) throw when you build the request, so test those paths. Multiple fallbacks only show up on API 36.1. List the essential one first.
- Keep fallback options as stable values, register launchers unconditionally, and use 1.4.0 rather than the betas or rc01.

## References

- Android Developers Blog, "Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android" (December 15, 2026): https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android
- AndroidX Biometric release notes (1.4.0, December 2, 2026, and earlier alphas): https://developer.android.com/jetpack/androidx/releases/biometric
- API reference, `androidx.biometric`: https://developer.android.com/reference/kotlin/androidx/biometric/package-summary
- API reference, `androidx.biometric.compose`: https://developer.android.com/reference/kotlin/androidx/biometric/compose/package-summary
- Android Developers, Show a biometric authentication dialog: https://developer.android.com/identity/sign-in/biometric-auth
- Google Maven, `androidx.biometric` group index: https://dl.google.com/android/maven2/androidx/biometric/group-index.xml
- Google Maven, `biometric` 1.4.0 sources: https://dl.google.com/android/maven2/androidx/biometric/biometric/1.4.0/biometric-1.4.0-sources.jar
- Google Maven, `biometric-compose` 1.4.0 sources: https://dl.google.com/android/maven2/androidx/biometric/biometric-compose/1.4.0/biometric-compose-1.4.0-sources.jar
