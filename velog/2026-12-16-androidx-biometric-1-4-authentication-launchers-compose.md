---
title: "AndroidX Biometric 1.4.0: BiometricPrompt 콜백에서 인증 런처와 Compose로 옮기기"
tags: [android, biometric, jetpack-compose, kotlin]
english_post: /blog/androidx-biometric-1-4-authentication-launchers-compose/
---

결제, 패스키 로그인, 금고 잠금 해제 전에 지문이나 얼굴 인증을 요구하는 앱이라면 대개 `androidx.biometric`을 쓴다. 이번 달 전까지 이 라이브러리의 stable 버전은 1.1.0이었다. 여기 들어 있는 `BiometricPrompt`는 `FragmentActivity`나 `Fragment`에 묶여 있고, 결과를 세 개의 콜백 메서드로 나눠서 알려 준다. Compose 앱에서는 보통 이런 연결 코드가 필요했다.

- `FragmentActivity`를 상속하는 Activity
- `onCreate`에서 만드는 prompt 객체
- 화면 회전에도 살아남아야 하는 상태

AndroidX Biometric **1.4.0**은 2026년 12월 2일에 stable이 됐다. 12월 15일에는 Android Developers Blog가 새 **`biometric-compose`** 아티팩트와 함께 이 버전을 발표했다. 새 API는 Activity Result API와 꽤 닮았다. 런처를 등록하고, 타입이 있는 요청을 만들고, 최종 결과를 딱 한 번 받는다.

이 글에서는 새 API의 구조를 살펴보고, 기존 코드를 새 API로 옮기는 방법을 보여 준다. KDoc이나 소스를 봐야만 알 수 있는 규칙도 몇 가지 짚는다. 글에 나오는 Kotlin 예제는 모두 실제 1.4.0 아티팩트에 대고 컴파일했다. 다만 프롬프트를 띄워 볼 기기는 없었다. 그래서 기기에서의 동작은 문서와 라이브러리 소스를 근거로 설명했고, 해당하는 곳마다 그렇다고 밝혀 두었다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| `androidx.biometric:biometric`, `androidx.biometric:biometric-compose` | 1.4.0 (2026년 12월 2일) |
| Kotlin 컴파일러 (번들된 Compose 컴파일러 플러그인 포함) | 2.5.0 |
| Compose UI / Foundation / Runtime | 1.13.1 (Compose BOM 2026.12.00) |
| Compose Material3 | 1.5.0 |
| `androidx.activity:activity-compose` | 1.13.0 |
| 컴파일에 쓴 Android 플랫폼 (`android.jar`) | API 36.1 |
| JDK | OpenJDK 21.0.13 |

Android Gradle plugin은 쓰지 않았다. Google Maven에서 AAR을 받아 `classes.jar`를 꺼낸 뒤, `android.jar`와 함께 `kotlinc`로 컴파일했다. 이렇게 하면 API 이름, 타입, 오버로드는 확인할 수 있다. 하지만 Android Lint나 리소스 병합, 기기에서 실행할 때 일어나는 일은 확인하지 못한다.

## 배경: 무엇이 왜 바뀌었나

예전 API는 이렇게 쓴다. `BiometricPrompt(activity, executor, callback)`을 만들고, `PromptInfo`를 빌드하고, `authenticate()`를 호출한다. 콜백에는 `onAuthenticationSucceeded`, `onAuthenticationError`, `onAuthenticationFailed`가 있다. 사용자가 일부러 negative 버튼("비밀번호 사용")을 눌러도 결과는 `ERROR_NEGATIVE_BUTTON`이라는 에러로 돌아온다. 타입이 막아 주지 않는 규칙도 개발자가 알아서 지켜야 했다. 예를 들어 `CryptoObject`는 강한(Class 3) 생체 인증과 함께 쓸 때만 의미가 있다.

블로그 글은 1.4.0의 목표를 세 가지로 정리한다.

- composable과 모든 `ComponentActivity`에서 바로 쓸 수 있게 하기
- 잘못된 옵션 조합을 컴파일 시점에 막는 요청 빌더
- 더 풍부한 프롬프트: 글머리표 목록, 최대 네 개의 커스텀 fallback 버튼

릴리스 노트를 보면 재설계에 오랜 시간이 걸렸다. `registerForAuthenticationResult()`는 1.4.0-alpha03(2025년 3월)에, `biometric-compose`는 alpha05(2025년 12월)에, 다중 fallback은 alpha06(2026년 3월)에 들어왔다. 1.2.0은 끝내 alpha를 벗어나지 못했고 1.3.0은 아예 없다. 그래서 1.4.0이 1.1.0 이후 처음 나온 새 stable 버전이다.

배포된 아티팩트에서 확인한 실무 정보 세 가지:

- **minSdk는 24다.** AAR 매니페스트에 그렇게 적혀 있다. alpha05 노트에는 21에서 23으로 올린다고 되어 있지만, stable 아티팩트의 값은 24다. 2026년 7월부터 적용된 AndroidX 전체의 minSdk 변경과 맞는 값이다.
- **compileSdk 36.1 이상, AGP 8.9.1 이상이 필요하다.** AAR 메타데이터에 `minCompileSdk=36`, `minCompileMinorSdk=1`, `minAndroidGradlePluginVersion=8.9.1`이 들어 있다.
- **`biometric-ktx`는 이제 필요 없다.** 마지막 버전은 1.4.0-alpha02다. Kotlin API가 메인 아티팩트로 들어왔으니 블로그도 이 의존성을 지우라고 안내한다. (이 글을 쓰는 시점에 릴리스 노트의 "Declaring dependencies" 예제에는 아직 `biometric-ktx`와 `alpha02` 버전이 남아 있다. 그대로 복사하지 말자.)

```kotlin
// build.gradle.kts (app module)
dependencies {
    implementation("androidx.biometric:biometric:1.4.0")
    // Compose apps: this also pulls in biometric 1.4.0
    implementation("androidx.biometric:biometric-compose:1.4.0")
}
```

## 새 API의 구조

네 가지 요소로 이뤄져 있다.

**1. 요청 타입.** `AuthenticationRequest`에는 하위 클래스가 두 개 있다.

- `AuthenticationRequest.Biometric`: 생체 인증. fallback을 선택적으로 붙일 수 있다.
- `AuthenticationRequest.Credential`: PIN, 패턴, 비밀번호만 쓴다. `@RequiresApi(R)`가 붙어 있으니 API 30 이상에서만 쓸 수 있다.

Kotlin에서는 `biometricRequest(title, vararg fallbacks) { ... }`와 `credentialRequest(title) { ... }`로 만든다. Java에서는 중첩된 `Builder` 클래스를 쓴다.

**2. 타입으로 표현한 강도.** `Biometric.Strength.Class2`는 `object`다. `Biometric.Strength.Class3`는 `cryptoObject`를 선택 인자로 받는 클래스다. 생체 인증 요청에 `CryptoObject`를 붙이는 방법은 `Class3`를 거치는 것뿐이다. 블로그가 말하는 컴파일 시점 검사가 바로 이것이다. 기본 강도는 `Class2`다.

**3. 값으로 표현한 fallback.** `Biometric.Fallback.DeviceCredential`을 넣으면 사용자가 화면 잠금으로 전환할 수 있다. `Biometric.Fallback.CustomOption(text, iconType)`은 앱이 직접 정의하는 버튼이다. 아이콘 상수는 네 가지다: `ICON_TYPE_PASSWORD`, `ICON_TYPE_QR_CODE`, `ICON_TYPE_ACCOUNT`, `ICON_TYPE_GENERIC`.

**4. 결과는 하나.** `AuthenticationResult`는 sealed interface이고 경우는 세 가지다.

- `Success(crypto, authType)`
- `Error(errorCode, errString)`
- `CustomFallbackSelected(fallback)`

결과는 `AuthenticationResultCallback`의 `onAuthResult`로 전달된다. KDoc에 따르면 이 메서드는 인증 세션마다 "once and only once" 호출된다. 지문을 인식하지 못한 것 같은 실패한 시도는 별도의 `onAuthAttemptFailed()`로 간다. 이 메서드는 기본 구현이 비어 있다. 시스템 프롬프트가 이미 "Not recognized"를 보여 주므로, KDoc은 여기서 따로 메시지를 띄우지 말라고 권한다.

런처는 다음 중 하나로 얻는다.

- `ComponentActivity.registerForAuthenticationResult(...)` 또는 `Fragment.registerForAuthenticationResult(...)` (Kotlin 파일 파사드는 `AuthenticationUtils`)
- `androidx.biometric.compose`의 `rememberAuthenticationLauncher(...)`

둘 다 `Executor`를 받는 오버로드가 있다. Executor를 넘기지 않으면 콜백은 메인 스레드에서 실행된다.

## 전과 후: Activity

기존 방식부터 보자. `FragmentActivity`, 콜백 세 개, 그리고 에러 코드로 들어오는 negative 버튼.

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

같은 흐름을 1.4.0으로 쓰면 이렇다.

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

`when`에 `else` 분기가 없어도 컴파일되는 건 `AuthenticationResult`가 sealed이기 때문이다. 나중 버전에 새 결과 타입이 생기면 조용히 빠지는 대신 컴파일 에러가 난다. "비밀번호 사용"을 누르면 이제 `CustomFallbackSelected`가 온다. `ERROR_NEGATIVE_BUTTON`의 KDoc에도 새 API에서는 이 상수를 `AuthenticationResult.Error`에 쓰지 않는다고 적혀 있다.

`registerForAuthenticationResult`의 KDoc에서 짚을 규칙 두 가지:

- **조건 없이 등록하자.** `registerForActivityResult`처럼 보통 필드 초기화 식에서 등록한다.
- **Activity나 Fragment 하나에 한 번만 등록하자.** 여러 번 호출하면 "only the callback registered by the last invocation will be saved and receive authentication results"라고 한다.

소스를 보면 하나 더 알 수 있다. 라이프사이클이 `STARTED`에 도달하기 전에 `launch()`를 부르면, 요청은 기다렸다가 `ON_START`에서 실행된다. 이미 `DESTROYED` 상태라면 로그만 남기고 요청을 버린다.

## Compose에서: 목록과 fallback 두 개가 있는 송금 확인

블로그가 예로 든 상황이다. 은행 앱이 거래 내용을 보여 주고, 복구 방법을 함께 제시하는 프롬프트다.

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

아래 내용은 직접 실행해 본 게 아니라 라이브러리 소스를 읽고 확인한 것이다.

- **리컴포지션마다 새 람다를 넘겨도 괜찮다.** `rememberAuthenticationLauncher`가 콜백을 `rememberUpdatedState`로 보관하기 때문에, 결과는 가장 최근 람다로 간다.
- **런처는 `rememberSaveable`로 만든 키로 자신을 식별하고, 상태는 ViewModel에 둔다.** 블로그가 약속한 대로 화면 회전이나 폴더블 전환 중에도 프롬프트가 이어지는 건 이 구조 덕분이다. 기기가 없어서 직접 테스트하지는 못했다.
- **`CustomFallbackSelected.fallback`은 요청에 넣은 바로 그 `CustomOption` 인스턴스다.** `CustomOption`은 `equals`를 오버라이드하지 않는다. 그래서 나는 옵션을 최상위 값으로 두고 `===`로 비교했다. `fallback.text`로 비교해도 된다.
- **이 composable은 `LocalViewModelStoreOwner`가 있어야 동작한다.** 없으면 `checkNotNull` 에러로 실패한다.

**업그레이드는 그 이전 릴리스 말고 1.4.0으로 하자.** 1.4.0-rc01에서 고친 버그가 있다. 완료되었거나 dispose된 `rememberAuthenticationLauncher`가 `ON_START`에서 다시 구독해, 이후 요청의 결과를 가로채던 문제다.

## 타입이 막아 주지 않는 규칙

모든 규칙을 컴파일러가 확인해 주지는 않는다. 그래서 1.4.0 JAR에 대고 작은 검사 코드를 컴파일하고 일반 JVM에서 실행해 봤다. 요청 클래스는 만들 때 Android API를 호출하지 않으므로 기기 없이도 돌아간다.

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

출력:

```text
max fallbacks: 4
ok: 2 fallbacks, class3=true
defaults: fallbacks=0, class2=true, confirm=true
IllegalArgumentException: At most one DeviceCredential can be provided as a fallback option.
IllegalArgumentException: Maximum fallback option count exceeded. A maximum of 4 fallbacks are allowed.
```

요청을 만드는 순간 예외가 나므로, 화면에 뜨기 전에 문제를 알 수 있다. 기본값도 눈여겨보자. fallback이 없으면 기본 "Cancel" 버튼이 붙고, 강도는 `Class2`이며, 확인(confirmation)이 필요하다.

KDoc과 소스에는 버전에 따라 달라지는 동작도 적혀 있다. 이 중 어느 것도 예외를 던지지 않는다.

- **fallback 여러 개는 API 36.1부터다.** 그 이전 버전에서는 첫 번째 fallback만 아이콘 없는 negative 버튼으로 표시되고, 나머지는 무시된다. 가장 중요한 옵션을 맨 앞에 두자.
- **`VerticalList`와 `ContentViewWithMoreOptionsButton`은 API 35부터다.** 그 이전 기기에서는 본문이 그냥 무시된다. 사용자가 반드시 봐야 하는 정보를 여기에만 넣지 말자. "more options" 버튼은 `SET_BIOMETRIC_DIALOG_ADVANCED` 권한도 필요하다.
- **`Class3`와 `DeviceCredential` 조합은 API 28, 29에서 지원되지 않는다.** API 28 미만에서는 이 조합에 `CryptoObject`를 붙일 수 없다.
- **자격 증명 전용 요청은 API 30부터다.**

## 암호화: 컴파일 시점에 막히는 부분

인증이 필요한 키를 쓰려면 `CryptoObject`를 `Class3`를 통해 붙인다.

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

약한 생체 인증에 crypto를 붙이려고 하면 컴파일 자체가 안 된다.

```kotlin
setMinStrength(Biometric.Strength.Class2(BiometricPrompt.CryptoObject(cipher)))
```

```text
error: unresolved reference 'Class2'.
```

메시지가 조금 알아보기 어렵다. `Class2`는 `object`라서 `CryptoObject`를 받는 생성자가 없다는 뜻이다. 예전 API에서는 같은 실수가 컴파일은 되고 런타임에야 실패했다. 1.4.0에는 `CryptoObject(KeyAgreement)` 생성자도 추가됐는데, `@RequiresApi(BAKLAVA_1)`(API 36.1)이 붙어 있다.

## 트레이드오프와 마이그레이션 시점

- **한 번에 다 옮길 필요는 없다.** 1.4.0에서 `BiometricPrompt`와 `PromptInfo`는 deprecated가 아니다. 블로그도 기존 코드가 새 런처와 함께 계속 동작한다고 말한다. 화면 하나씩 옮기면 된다.
- **코드에서 `FragmentActivity`는 사라지지만 의존성은 남는다.** `biometric` POM은 여전히 `fragment`와 `appcompat`에 의존하고, 라이브러리 내부에도 fragment 기반 UI(예: `FingerprintDialogFragment`)가 남아 있다.
- **공식 가이드는 아직 따라오지 못했다.** "Show a biometric authentication dialog" 가이드(2026년 12월 4일 마지막 업데이트)는 여전히 `BiometricPrompt` 생성자만 보여 준다. 지금은 KDoc과 소스가 새 API에 대한 가장 자세한 문서다.
- **호스트 하나에 런처 하나.** KDoc은 Activity나 Fragment 하나에 런처를 여러 개 등록하지 말라고 경고한다. Compose에서는 `rememberAuthenticationLauncher` 호출마다 고유한 saveable 키가 생긴다. 한 화면에 런처 여러 개를 두는 경우는 테스트하지 않았다.
- **확인하지 못한 것.** 블로그가 설명하는 기기 동작은 직접 확인하지 못했다. 회전 중 연속성, Wear OS 자격 증명 처리, 버튼 네 개짜리 fallback 페이지가 그렇다. 이 부분은 문서와 소스를 근거로 설명했다.

## 정리

- Biometric 1.4.0(2026년 12월 2일 stable)은 Activity Result 스타일 API를 제공한다.
  - Activity와 Fragment용 `registerForAuthenticationResult`
  - Compose용 `rememberAuthenticationLauncher`
  - sealed `AuthenticationResult` 하나
  - 실패한 시도를 위한 `onAuthAttemptFailed`
- 업그레이드 전에 빌드 설정을 확인하자: compileSdk 36.1 이상, AGP 8.9.1 이상, minSdk 24. `biometric-ktx`는 지운다.
- crypto는 `Class3(cryptoObject)`로 붙인다. 약한 생체 인증과 crypto 조합은 이제 컴파일되지 않는다.
- fallback 제한(최대 네 개, `DeviceCredential`은 하나까지)은 요청을 만들 때 예외를 던지므로 그 경로를 테스트하자. 여러 fallback은 API 36.1에서만 보이니, 꼭 필요한 옵션을 맨 앞에 둔다.
- fallback 옵션은 안정적인 값으로 두고, 런처는 조건 없이 등록하고, beta나 rc01 대신 1.4.0을 쓰자.

## References

- Android Developers Blog, "Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android" (December 15, 2026): https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android
- AndroidX Biometric release notes (1.4.0, December 2, 2026, and earlier alphas): https://developer.android.com/jetpack/androidx/releases/biometric
- API reference, `androidx.biometric`: https://developer.android.com/reference/kotlin/androidx/biometric/package-summary
- API reference, `androidx.biometric.compose`: https://developer.android.com/reference/kotlin/androidx/biometric/compose/package-summary
- Android Developers, Show a biometric authentication dialog: https://developer.android.com/identity/sign-in/biometric-auth
- Google Maven, `androidx.biometric` group index: https://dl.google.com/android/maven2/androidx/biometric/group-index.xml
- Google Maven, `biometric` 1.4.0 sources: https://dl.google.com/android/maven2/androidx/biometric/biometric/1.4.0/biometric-1.4.0-sources.jar
- Google Maven, `biometric-compose` 1.4.0 sources: https://dl.google.com/android/maven2/androidx/biometric/biometric-compose/1.4.0/biometric-compose-1.4.0-sources.jar
