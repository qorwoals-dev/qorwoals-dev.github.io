---
title: "androidx.text:text-vertical 1.0: 안드로이드에서 일본어 세로쓰기, 루비, 다테추요코"
tags: [android, jetpack-compose, typography, i18n]
english_post: /blog/androidx-text-vertical-1-0-japanese-vertical-text/
---

2026년 12월 16일, `androidx.text:text-vertical`과 `androidx.text:text-vertical-compose`가 1.0.0이 되었다. 일본 소설, 만화, 신문에서 쓰는 세로쓰기, 즉 글자를 세로 단(column)으로 배치하는 레이아웃을 위한 새 Jetpack 라이브러리다. 이 라이브러리가 나오기 전까지(첫 alpha는 2025년 8월) Jetpack에는 이런 기능이 없었다. 직접 `Canvas` 코드를 짜거나, `WebView`에서 CSS `writing-mode`를 쓰는 수밖에 없었다.

이 글에서는 라이브러리가 무엇을 하는지, 내부에서 어떻게 동작하는지(1.0.0 소스를 직접 읽었다), 그리고 구형 폰에서 한국어를 보여 주는 앱이라면 꼭 알아야 할 점 하나를 정리한다. 레이아웃 코드는 Robolectric으로 API 28과 API 37에서 실행했고, Compose 예제는 APK로 빌드까지 했다. 실제 기기나 에뮬레이터에서는 아무것도 실행하지 않았다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| `androidx.text:text-vertical` / `text-vertical-compose` | **1.0.0** (Google Maven, 2026년 12월 16일) |
| Android Gradle plugin / Gradle | 9.5.3 / 9.9.4 |
| Kotlin | 2.5.0 (Compose compiler plugin 2.5.0) |
| compileSdk | 37.2 (아래 설명 참고) |
| 테스트 | Robolectric 4.19-beta-1, `GraphicsMode.NATIVE`, `sdk = [28, 37]`, OpenJDK 21 |

의존성을 추가하기 전에 요구 사항부터 확인하자. 두 아티팩트의 AAR 메타데이터에는 `minCompileSdk=37`과 `minAndroidGradlePluginVersion=9.1.0`이, 매니페스트에는 `minSdkVersion="24"`가 적혀 있다. 즉 Android 7.0 이상에서 동작하지만, 빌드할 때는 API 37과 AGP 9.1 이상이 필요하다. 내 프로젝트는 여기에 더해 compileSdk 37.1 이상이 필요했다. 예제용으로 넣은 Compose UI 1.13.1이 그것을 요구한다고 AGP가 알려 주었다. 표에 37.2라고 적은 이유다.

## 배경: 왜 별도 라이브러리가 필요한가

일본어 세로쓰기에는 가로 레이아웃 코드가 처리하지 못하는 규칙이 몇 가지 있다.

- **단(column)** 은 위에서 아래로 흐르고, 새 단은 오른쪽에서 왼쪽으로 추가된다.
- **글자 방향.** 한자와 가나는 똑바로 선다. 라틴 문자와 숫자는 보통 시계 방향으로 90° 눕힌다. 유니코드는 문자마다 `Vertical_Orientation` 속성(UAX #50)으로 이를 정의한다. `U`는 똑바로, `R`은 시계 방향 90° 회전이다. `Tu`와 `Tr`은 세로쓰기에서 보통 다른 글리프가 필요한 문자로, 폰트에 그 글리프가 없으면 `Tu`는 똑바로, `Tr`은 회전으로 대체한다.
- **다테추요코**(縦中横, "세로 속의 가로")는 두 자리 숫자 같은 짧은 문자열을 단 안의 한 칸에 가로로 넣는 기법이다.
- **루비**는 본문 옆에 붙는 작은 읽기 표시다. 후리가나가 대표적이다. **방점**(傍点)은 각 글자 옆에 찍는 점이나 깨점이다.

Android 16(API 36)에서 `Paint.VERTICAL_TEXT_FLAG`가 추가되었다. 이 플래그를 켜면 `measureText`는 세로 advance를 돌려주고, `drawText`는 위에서 아래로 그린다. 하지만 이 플래그는 글리프를 측정하고, 셰이핑하고, 그리는 수준에서만 동작한다. `Paint` 레퍼런스에도 "Do not set this flag for making Layout. The Layout class and its subclasses are designed for horizontal text only and does not work for vertical text."라고 적혀 있다. 그러니 플래그만으로는 `StaticLayout`에서 단을 얻을 수 없고, 구형 기기에는 플래그 자체가 없다. `text-vertical`은 빠진 부분을 채운다. 단 나누기, 글자 방향, 루비, 방점, 그리고 API 24–35용 대체 구현이다.

## API 한눈에 보기

코어 아티팩트는 어떤 `Canvas`에든 그릴 수 있는 `VerticalTextLayout` 클래스와 다음 span들을 제공한다.

- `TextOrientationSpan.Upright`, `.Sideways`, `.CombineUpright`(다테추요코)
- `RubySpan(text, position, orientation, textScale = 0.5f)`
- `EmphasisSpan(style, isFilled, position, scale = 0.5f)`, 스타일은 `EmphasisStyle.Dot`, `Circle`, `DoubleCircle`, `Triangle`, `Sesame`
- `FontShearSpan(fontShear = 0.2679492f)`: 세로쓰기용 가짜 이탤릭. 기본값은 tan(15°)이고, 소스 주석에 따르면 Chrome에서 가져온 값이다.

문단 단위의 `TextOrientation` enum(`Mixed`, `Upright`, `Sideways`)은 CSS `text-orientation`에 대응한다. 기본값은 `Mixed`다.

Compose 아티팩트는 `VerticalText`, `VerticalTextStyle`, 그리고 `buildVerticalText { }` DSL을 추가한다. 아래 예제는 위 환경에서 디버그 APK로 빌드되는 것까지 확인했다. 기기에 설치해 보지는 않았다.

```kotlin
package dev.example.vertical

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.text.intl.LocaleList
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.text.vertical.EmphasisStyle
import androidx.text.vertical.compose.VerticalText
import androidx.text.vertical.compose.VerticalTextStyle
import androidx.text.vertical.compose.buildVerticalText

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { NovelPage() }
    }
}

@Composable
fun NovelPage() {
    val density = LocalDensity.current
    // buildVerticalText creates new span objects on every call, so remember it.
    val page = remember(density) {
        buildVerticalText(density) {
            withRuby("わがはい") { text("吾輩") }
            text("は猫である。名前はまだ無い。")
            text("令和8年")
            combineUpright("12")
            text("月、")
            withEmphasis(style = EmphasisStyle.Sesame) { text("どこで") }
            text("生れたかとんと見当がつかぬ。Android ")
            upright("API")
            text(" 37 で読む。")
        }
    }
    VerticalText(
        text = page,
        modifier = Modifier.height(320.dp).padding(16.dp),
        style = VerticalTextStyle(
            fontSize = 22.sp,
            localeList = LocaleList("ja-JP"),
        ),
        maxColumns = 8,
    )
}
```

`remember`가 중요하다. composable 버전 `buildVerticalText`의 KDoc은 이 함수가 "Builds a new Spanned on every call"이라고 하며, "so recomposition does not create new span instances" 하도록 `remember`로 감싸라고 안내한다. `VerticalText`는 가장 최근 레이아웃 하나만 들고 있다가 입력이 같을 때 재사용하므로, 입력 객체가 안정적일수록 유리하다.

프로젝트의 빌드 파일은 다음과 같다.

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "dev.example.vertical"
    compileSdk {
        version = release(37) { minorApiLevel = 2 }
    }
    defaultConfig {
        applicationId = "dev.example.vertical"
        minSdk = 24
        targetSdk = 37
    }
    buildFeatures { compose = true }
    testOptions { unitTests.isIncludeAndroidResources = true }
}

dependencies {
    implementation("androidx.text:text-vertical:1.0.0")
    implementation("androidx.text:text-vertical-compose:1.0.0")
    implementation("androidx.activity:activity-compose:1.13.1")
    implementation("androidx.compose.foundation:foundation:1.13.1")

    testImplementation("junit:junit:4.13.2")
    testImplementation("org.robolectric:robolectric:4.19-beta-1")
}
```

## 내부 동작

아래 내용은 모두 Google Maven에 올라온 1.0.0 소스 jar에서 확인했다.

**1. 문단.** 텍스트는 `'\n'`에서만 나뉜다. 소스에 `TODO support other paragraph separator`라는 주석이 있다.

**2. 루비 run.** `RubySpan` 범위는 각각 독립된 run이 되고, 절대로 두 단에 걸쳐 나뉘지 않는다. 두 `RubySpan`이 겹치면 `require(rubySpans.size <= 1) { "RubySpan cannot be overlapped" }`에서 레이아웃이 실패한다.

**3. 글자 방향.** 각 run은 방향에 따라 다시 나뉜다. `TextOrientationSpan`이 있으면 문단 모드보다 우선한다. 같은 범위에 여러 개가 겹치면 `getSpans`가 돌려준 마지막 것을 쓴다. `Mixed` 모드에서는 API 레벨에 따라 판정 방식이 다르다.

- **API 29 이상:** `android.icu`의 `UCharacter.getIntPropertyValue(cp, UProperty.VERTICAL_ORIENTATION)`을 읽는다. `ROTATED`(`R`)만 눕히고 나머지는 모두 세운다. 유니코드 기준으로는 회전으로 대체되는 `Tr`도 여기서는 세운다.
- **API 24–28:** `Character.UnicodeBlock`을 본다. 똑바로 세우는 블록은 여덟 개다. CJK Unified Ideographs, CJK Unified Ideographs Extension A, CJK Compatibility Ideographs, Hiragana, Katakana, CJK Symbols and Punctuation, Halfwidth and Fullwidth Forms, General Punctuation. 그 밖의 문자는 모두 눕힌다.

**4. 단 나누기.** 단어 경계는 `java.text.BreakIterator.getLineInstance(paint.textLocale)`로 구한다. 예제에서 스타일에 `localeList`를 지정한 이유다. 단 높이에 들어가는 동안 단어를 계속 채우고, 한 단보다 긴 단어는 grapheme 경계에서 자른다. 루비와 다테추요코 run은 절대 자르지 않으며, 들어가지 않으면 다음 단으로 넘긴다.

**5. 측정과 그리기.** API 36 이상에서는 `Paint.VERTICAL_TEXT_FLAG`를 잠깐 켜고 평소처럼 `measureText`, `getRunCharacterAdvance`, `drawText`를 호출한다. API 36 미만에서는 자체 대체 구현을 쓴다.

- 폭이 0이 아닌 모든 문자의 높이를 1em(`textSize`)으로 가정한다. 소스 주석은 이 가정이 "is correct for most CJK characters and for Upright mode"라고 설명한다.
- 똑바로 선 텍스트는 클러스터 단위로 단 가운데에 맞춰 그리고, OpenType 기능 `"vert" on`을 켠다. 폰트에 회전된 괄호 같은 세로용 대체 글리프가 있으면 그것이 쓰인다. (눕힌 run은 캔버스를 90° 돌린 뒤 일반 가로 텍스트로 그린다. 이 경로에는 API 레벨 분기가 없다.)
- 베이스라인 위치는 "あ"의 폰트 메트릭으로 추정한다.
- API 34 미만에서는 가로 폰트 메트릭을 쓴다. API 29 미만에서는 문자 advance를 한 글자씩 따로 재기 때문에 셰이핑 문맥이 반영되지 않는다.

**6. 다테추요코.** 합친 텍스트는 폭 1em짜리 칸을 받는다. 텍스트가 최대 10% 넓으면 칸을 10% 넓히고, 그보다 넓으면 `textScaleX`로 글자를 좁힌다.

`VerticalTextLayout.draw(canvas, x, y)`는 **오른쪽 위** 모서리를 원점으로 쓴다. `VerticalText`는 `x = size.width`, `y = 0`으로 이를 호출한다.

## 테스트: 단 나누기, 루비, 그리고 한글에서 생긴 의외의 결과

Robolectric의 네이티브 그래픽 모드는 실제 안드로이드 그래픽 코드를 JVM에서 돌린다. 아래 테스트는 API 28과 API 37에서 실행된다. 첫 번째 테스트는 라이브러리 내부의 방향 판정 함수를 리플렉션으로 호출한다. 진단용일 뿐, 배포할 코드가 아니다. `getLineStart`와 `getLineEnd`는 public이지만 `@RestrictTo(LIBRARY_GROUP)`이 붙어 있고, 소스 주석에는 1.1.0-alpha01에서 이 제한을 풀 예정이라고 적혀 있다. 여기서는 단 내용을 출력하는 용도로만 썼다.

```kotlin
package dev.example.vertical

import android.os.Build
import android.text.SpannableString
import android.text.Spanned
import android.text.TextPaint
import androidx.compose.ui.unit.Density
import androidx.text.vertical.RubySpan
import androidx.text.vertical.TextOrientation
import androidx.text.vertical.VerticalTextLayout
import androidx.text.vertical.compose.buildVerticalText
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config
import org.robolectric.annotation.GraphicsMode

@RunWith(RobolectricTestRunner::class)
@GraphicsMode(GraphicsMode.Mode.NATIVE)
@Config(sdk = [28, 37])
class VerticalTextTest {
    private val sdk = Build.VERSION.SDK_INT

    // Diagnostic only: calls the library's internal orientation resolver by reflection.
    private fun runs(s: String, mode: TextOrientation): String {
        val f = Class.forName("androidx.text.vertical.OrientationsKt")
            .methods.first { it.name == "forEachOrientation" }
        val out = StringBuilder()
        val consumer: (Int, Int, Any) -> Unit = { a, b, r -> out.append("[${s.substring(a, b)}:$r]") }
        f.invoke(null, s, 0, s.length, mode, consumer)
        return out.toString()
    }

    @Test
    fun orientation() {
        println("API $sdk Mixed   ${runs("세로쓰기と縦書きAPI…", TextOrientation.Mixed)}")
        println("API $sdk Upright ${runs("세로쓰기", TextOrientation.Upright)}")
    }

    private fun VerticalTextLayout.columns(text: CharSequence) =
        (0 until lineCount).joinToString(" | ") { text.substring(getLineStart(it), getLineEnd(it)) }

    @Test
    fun columns() {
        val paint = TextPaint().apply { textSize = 100f }
        val plain = "吾輩は猫である。名前はまだ無い。"
        val layout = VerticalTextLayout(plain, paint = paint, height = 500f)
        println("API $sdk plain: ${layout.columns(plain)}  width=${layout.width}")

        val ruby = SpannableString(plain).apply {
            setSpan(RubySpan("なまえ"), 8, 10, Spanned.SPAN_EXCLUSIVE_EXCLUSIVE) // 名前
        }
        val rubyLayout = VerticalTextLayout(ruby, paint = paint, height = 900f)
        println("API $sdk ruby:  ${rubyLayout.columns(ruby)}  width=${rubyLayout.width}")
    }

    @Test
    fun overlappingRubyMap() {
        val text = buildVerticalText(Density(1f)) {
            text("東京と京都", rubyMap = mapOf("東京" to "とうきょう", "京" to "きょう"))
        }
        val spans = text.getSpans(0, text.length, RubySpan::class.java)
        println("API $sdk spans: " + spans.joinToString { "${it.text}@${text.getSpanStart(it)}-${text.getSpanEnd(it)}" })
        val result = runCatching { VerticalTextLayout(text, paint = TextPaint(), height = 1000f) }
        println("API $sdk layout: ${result.exceptionOrNull() ?: "ok"}")
    }
}
```

`gradle :app:testDebugUnitTest -i` 출력 중 테스트가 찍은 줄만 추린 결과다.

```text
API 28 Mixed   [세로쓰기:Rotate][と縦書き:Upright][API:Rotate][…:Upright]
API 28 Upright [세로쓰기:Upright]
API 28 spans: とうきょう@0-2, きょう@1-2, きょう@3-4
API 28 layout: java.lang.IllegalArgumentException: RubySpan cannot be overlapped
API 28 plain: 吾輩は猫で | ある。名前 | はまだ無 | い。  width=400.0
API 28 ruby:  吾輩は猫である。 | 名前はまだ無い。  width=250.0
API 37 Mixed   [세로쓰기と縦書き:Upright][API…:Rotate]
API 37 Upright [세로쓰기:Upright]
API 37 spans: とうきょう@0-2, きょう@1-2, きょう@3-4
API 37 layout: java.lang.IllegalArgumentException: RubySpan cannot be overlapped
API 37 plain: 吾輩は猫で | ある。名前 | はまだ無 | い。  width=400.0
API 37 ruby:  吾輩は猫である。 | 名前はまだ無い。  width=250.0
```

결과에서 알 수 있는 점은 다음과 같다.

**API 24–28에서는 한글이 눕는다.** API 28의 `Mixed` 모드에서 "세로쓰기"는 `Rotate`로 판정된다. 라틴 문자처럼 옆으로 누워 그려진다는 뜻이다. API 37에서는 가나, 한자와 함께 `Upright`다. 소스를 보면 당연한 결과다. Hangul Syllables 블록이 똑바로 세우는 여덟 블록에 들어 있지 않기 때문이다. 반면 UAX #50은 동아시아 세로쓰기에서 똑바로 서는 문자로 한글 음절을 꼽는다. 따로 돌린 확인에서는 한글 호환 자모 "ㄱ"도 API 28에서 `Rotate`, API 29에서 `Upright`였다. Android 10 미만 기기에서 한국어를 세로로 보여 줘야 한다면 `TextOrientation.Upright`를 쓰거나, 한글 범위를 `TextOrientationSpan.Upright`(DSL에서는 `upright()`)로 감싸자. 출력 두 번째 줄을 보면 API 28에서도 이 방법이 통한다.

**문장 부호도 달라진다.** "…"(U+2026)은 General Punctuation 블록이라 API 28에서는 `Upright`다. API 37에서는 ICU 속성에 따라 `Rotate`가 된다. 같은 확인에서 "—"(U+2014)와 반각 가타카나 "ｱ"(U+FF71)도 `Upright`에서 `Rotate`로 바뀌었다. 화면에서 실제로 어떻게 보이는지는 확인하지 않았다. API 24–35 대체 구현은 폰트의 `vert` 기능을 켜기 때문에, 일부 글리프는 세로용 글리프로 바뀔 수 있다.

**단 나누기.** 글자 크기 100px, 높이 500px이면 한 단에 다섯 글자가 들어간다. 그런데 세 번째 단에는 "はまだ無" 네 글자뿐이다. break iterator가 "い"와 "。" 사이에서 줄을 나누지 않았기 때문에 "い。"가 통째로 다음 단으로 넘어갔다. 단, Robolectric에서 `java.text.BreakIterator`는 안드로이드 것이 아니라 호스트 JDK 구현이다. 실제 기기에서는 나뉘는 위치가 다를 수 있다.

**루비는 쪼개지지 않는다.** 높이가 900px일 때 "吾輩は猫である。"가 800px을 차지한다. 200px짜리 루비 run "名前"은 들어가지 않으니 두 번째 단의 맨 앞으로 간다. 전체 폭이 2 × 100px이 아니라 250px인 이유는, 루비가 붙은 단이 절반 크기의 읽기 표시를 넣을 자리만큼 넓어지기 때문이다.

**`rubyMap`은 겹치는 span을 만들 수 있다.** `text(…, rubyMap)`은 키를 길이순으로 정렬하지만, 이미 더 긴 키가 차지한 위치를 건너뛰지는 않는다. "東京" 안의 "京"에도 별도의 `RubySpan`이 붙었고, 그 결과 두 API 레벨 모두에서 레이아웃이 `IllegalArgumentException`을 던졌다. `rubyMap`의 키끼리 겹치지 않게 하거나, 단어마다 `withRuby`를 쓰자.

## 트레이드오프와 한계

- **표시 전용.** `VerticalText`는 접근성을 위해 semantics 텍스트를 설정한다. 하지만 선택, 편집, 말줄임표는 없다. KDoc에도 "No value adds an ellipsis"라고 적혀 있다. `Visible`을 뺀 모든 `TextOverflow` 값은 그냥 잘라 낸다.
- **스타일 제한.** `AnnotatedString`에서는 색, 글자 크기, 굵기, 스타일, 배경, 자간만 반영되고 문단 스타일은 무시된다. 굵기는 보통이나 굵게 둘 중 하나로 반올림된다. W600 이상이면 굵게다.
- **span은 스냅샷이다.** KDoc은 `Spannable`을 넘긴 뒤에는 불변으로 다루라고 한다. 나중에 span을 바꿔도 반영되지 않는다.
- **대체 구현은 근사치다.** API 36 미만에서는 보이는 모든 문자를 1em 높이로 가정하고, 폰트 메트릭을 "あ"로 추정한다. 비례폭 글꼴이나 여러 문자 체계가 섞인 텍스트는 API 36 이상보다 덜 정확하다.
- **아직 제한된 API가 있다.** 단별 메트릭, 범위 지정 `draw`, `contentHeight`, `TextStyle.toVerticalTextStyle()`, `HorizontalText` composable은 1.0.0에서 `@RestrictTo(LIBRARY_GROUP)`이다. 소스 주석은 1.1.0-alpha01에서 풀 예정이라고 표시해 두었다.
- **문서 불일치 하나.** `EmphasisSpan`의 KDoc은 `VerticalTextLayout` 밖에서는 "will not have an effect in other contexts"라고 한다. 하지만 릴리스 노트는 `RubySpan`과 `EmphasisSpan`이 `StaticLayout` 같은 가로 레이아웃에서도 동작한다고 하고, 두 클래스 모두 가로용 구현을 가진 `ReplacementSpan`이다. 가로 렌더링은 테스트하지 않았다.
- **빌드 비용.** span 클래스만 쓰고 싶어도 compileSdk 37과 AGP 9.1 이상이 필요하다.

## 정리

- 일본어 세로쓰기에는 `buildVerticalText`(`remember`로 감싸서)와 `VerticalText`를 쓰거나, `VerticalTextLayout`을 직접 `Canvas`에 그리면 된다. 이제 이것 때문에 `WebView`를 쓸 필요는 없다.
- 로케일을 지정하자(`VerticalTextStyle.localeList` 또는 `TextPaint.textLocale`). 단 나누기가 이 값을 쓴다.
- Android 7–9를 지원하면서 한국어를 보여 준다면, 한글은 `Upright`로 강제하자. 그 버전들에서 `Mixed`는 한글을 눕힌다.
- `RubySpan` 범위가 겹치지 않게 하자. `rubyMap`이 대신 만들어 주는 span도 마찬가지다.
- API 36 이상 기기와 구형 기기에서 모두 테스트하자. 측정과 그리기 경로가 둘로 나뉘어 있다.

## 참고 자료

- AndroidX 릴리스 노트, Text(`text-vertical` 1.0.0, 2026년 12월 16일): https://developer.android.com/jetpack/androidx/releases/text
- AndroidX 릴리스 개요: https://developer.android.com/jetpack/androidx/versions
- Google Maven, `androidx.text` 그룹 인덱스: https://dl.google.com/android/maven2/androidx/text/group-index.xml
- `text-vertical` 1.0.0 POM과 소스: https://dl.google.com/android/maven2/androidx/text/text-vertical/1.0.0/text-vertical-1.0.0.pom, https://dl.google.com/android/maven2/androidx/text/text-vertical/1.0.0/text-vertical-1.0.0-sources.jar
- `text-vertical-compose` 1.0.0 소스: https://dl.google.com/android/maven2/androidx/text/text-vertical-compose/1.0.0/text-vertical-compose-1.0.0-sources.jar
- AndroidX 소스 트리(`text/`): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/text/
- `Paint.VERTICAL_TEXT_FLAG` 레퍼런스: https://developer.android.com/reference/android/graphics/Paint
- Unicode UAX #50, Unicode Vertical Text Layout: https://www.unicode.org/reports/tr50/
- CSS Writing Modes Level 3, `text-orientation`: https://www.w3.org/TR/css-writing-modes-3/#text-orientation

