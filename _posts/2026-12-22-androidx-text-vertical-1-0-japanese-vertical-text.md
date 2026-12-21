---
title: "androidx.text:text-vertical 1.0: vertical Japanese text, ruby and tate-chu-yoko on Android"
tags: [android, jetpack-compose, typography, i18n]
---

On December 16, 2026, `androidx.text:text-vertical` and `androidx.text:text-vertical-compose` reached 1.0.0. They are new Jetpack libraries for vertical writing, the column-based layout used in Japanese novels, manga and newspapers. Before this library (its first alpha came out in August 2025), Jetpack had nothing for this. You wrote your own `Canvas` code or used a `WebView` with CSS `writing-mode`.

This post covers what the library does, how it works inside (I read the 1.0.0 sources), and one thing that matters if your app shows Korean text on older phones. I ran the layout code under Robolectric on API 28 and API 37 and built the Compose sample into an APK. I did not run anything on a real device or emulator.

## Versions and setup

| Item | Version |
|---|---|
| `androidx.text:text-vertical` / `text-vertical-compose` | **1.0.0** (Google Maven, December 16, 2026) |
| Android Gradle plugin / Gradle | 9.5.3 / 9.9.4 |
| Kotlin | 2.5.0 (Compose compiler plugin 2.5.0) |
| compileSdk | 37.2 (see below) |
| Tests | Robolectric 4.19-beta-1, `GraphicsMode.NATIVE`, `sdk = [28, 37]`, OpenJDK 21 |

Check the requirements before you add the dependency. The AAR metadata of both artifacts says `minCompileSdk=37` and `minAndroidGradlePluginVersion=9.1.0`, and the manifest says `minSdkVersion="24"`. So the library runs on Android 7.0 and newer, but you must compile against API 37 with AGP 9.1 or newer. My project also needed compileSdk 37.1 or newer. AGP reported that Compose UI 1.13.1, which I added for the sample, requires it. That is why the table says 37.2.

## Background: why a library?

Vertical Japanese text has a few rules that horizontal layout code does not handle:

- **Columns** run top to bottom, and new columns are added from right to left.
- **Orientation.** Kanji and kana stay upright. Latin letters and digits are usually turned 90° clockwise. Unicode describes this per character with the `Vertical_Orientation` property (UAX #50). `U` means upright and `R` means rotated 90° clockwise. `Tu` and `Tr` mean the character usually needs a different glyph in vertical text. If the font has none, `Tu` falls back to upright and `Tr` to rotated.
- **Tate-chu-yoko** (縦中横, "horizontal in vertical") sets a short run, such as a two-digit number, horizontally inside a single cell of the column.
- **Ruby** is small reading text next to the base text, for example furigana. **Emphasis marks** (傍点) are dots or sesame marks next to each character.

Android 16 (API 36) added `Paint.VERTICAL_TEXT_FLAG`. With this flag, `measureText` returns vertical advances and `drawText` draws from top to bottom. But the flag works at the level of measuring, shaping and drawing glyphs. The `Paint` reference says: "Do not set this flag for making Layout. The Layout class and its subclasses are designed for horizontal text only and does not work for vertical text." So the flag alone does not give you columns from `StaticLayout`, and it doesn't exist on older devices anyway. `text-vertical` adds the missing parts: line breaking into columns, orientation, ruby, emphasis, and a fallback for API 24–35.

## The API in one screen

The core artifact gives you `VerticalTextLayout`, a class you can draw on any `Canvas`, and these spans:

- `TextOrientationSpan.Upright`, `.Sideways`, `.CombineUpright` (tate-chu-yoko)
- `RubySpan(text, position, orientation, textScale = 0.5f)`
- `EmphasisSpan(style, isFilled, position, scale = 0.5f)` with `EmphasisStyle.Dot`, `Circle`, `DoubleCircle`, `Triangle`, `Sesame`
- `FontShearSpan(fontShear = 0.2679492f)`, a fake italic for vertical text. The default is tan(15°), and a source comment says the value comes from Chrome.

The paragraph-level `TextOrientation` enum (`Mixed`, `Upright`, `Sideways`) matches CSS `text-orientation`. `Mixed` is the default.

The Compose artifact adds `VerticalText`, `VerticalTextStyle` and a `buildVerticalText { }` DSL. This sample compiled into a debug APK with the setup above. I did not install it on a device:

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

The `remember` matters. The KDoc of the composable `buildVerticalText` overload says it "Builds a new Spanned on every call" and tells you to wrap it in `remember` "so recomposition does not create new span instances". `VerticalText` keeps only the most recent layout and reuses it when the inputs are equal, so stable input objects help it.

The project's build file:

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

## How it works inside

All of this comes from the 1.0.0 sources jar on Google Maven.

**1. Paragraphs.** The text is split at `'\n'` only. A source comment says `TODO support other paragraph separator`.

**2. Ruby runs.** Each `RubySpan` range becomes its own run, and the run is never split across columns. Two `RubySpan`s that overlap make layout fail with `require(rubySpans.size <= 1) { "RubySpan cannot be overlapped" }`.

**3. Orientation.** Each run is split again by orientation. A `TextOrientationSpan` wins over the paragraph mode. If several of them cover the same range, the code uses the last one that `getSpans` returns. For `Mixed` mode, the resolver works differently depending on the API level:

- **API 29 and newer:** it reads `UCharacter.getIntPropertyValue(cp, UProperty.VERTICAL_ORIENTATION)` from `android.icu`. `ROTATED` (`R`) becomes sideways. Everything else stays upright, including `Tr`, whose Unicode fallback would be rotated.
- **API 24–28:** it checks `Character.UnicodeBlock`. Eight blocks stay upright: CJK Unified Ideographs, CJK Unified Ideographs Extension A, CJK Compatibility Ideographs, Hiragana, Katakana, CJK Symbols and Punctuation, Halfwidth and Fullwidth Forms, and General Punctuation. Every other character is rotated.

**4. Column breaking.** Word boundaries come from `java.text.BreakIterator.getLineInstance(paint.textLocale)`. That is why the sample sets `localeList` on the style. Words are added to a column while the column height still fits. A word longer than a whole column is broken at grapheme boundaries. Ruby and tate-chu-yoko runs are never broken. If one doesn't fit, it moves to the next column.

**5. Measuring and drawing.** On API 36 and newer, the library sets `Paint.VERTICAL_TEXT_FLAG` for a moment and calls the normal `measureText`, `getRunCharacterAdvance` and `drawText`. Below API 36 it uses its own fallback:

- Every character with a non-zero width is assumed to be 1em tall (`textSize`). The source comment says this "is correct for most CJK characters and for Upright mode".
- Upright text is drawn one cluster at a time, centered on the column, with the OpenType feature `"vert" on`. If the font has vertical alternates, such as rotated brackets, they are used. (Rotated runs are drawn as normal horizontal text on a canvas turned 90°. That code path has no API-level branch.)
- The baseline offset is estimated from the font's metrics for "あ".
- Below API 34, it also uses horizontal font metrics. Below API 29, character advances are measured one character at a time, without shaping context.

**6. Tate-chu-yoko.** The combined text gets a cell 1em wide. If the text is up to 10% wider, the cell grows by 10%. If it is wider still, the text is squeezed with `textScaleX`.

`VerticalTextLayout.draw(canvas, x, y)` uses the **top-right** corner as its origin. `VerticalText` calls it with `x = size.width` and `y = 0`.

## Testing it: columns, ruby, and a Korean surprise

Robolectric with native graphics runs the real Android graphics code on the JVM. This test runs on API 28 and API 37. The first test calls the library's internal orientation resolver through reflection. It is a diagnostic, not something to ship. `getLineStart` and `getLineEnd` are public but marked `@RestrictTo(LIBRARY_GROUP)`, with a source comment saying the restriction should be removed in 1.1.0-alpha01. I use them here only to print the columns.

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

Output of `gradle :app:testDebugUnitTest -i`, filtered to the printed lines:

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

Here is what the output shows.

**Hangul is rotated on API 24–28.** In `Mixed` mode on API 28, "세로쓰기" resolves to `Rotate`, so it would be drawn sideways like Latin text. On API 37 it is `Upright`, together with the kana and kanji. This follows from the source: Hangul Syllables is not one of the eight upright blocks. UAX #50, on the other hand, lists Hangul syllables among the characters that are upright in East Asian vertical text. In a separate probe, the Hangul compatibility jamo "ㄱ" was also `Rotate` on API 28 and `Upright` on API 29. If you show vertical Korean on devices below Android 10, use `TextOrientation.Upright`, or wrap the Hangul ranges in `TextOrientationSpan.Upright` (`upright()` in the DSL). The second line of the output shows that this works on API 28.

**Punctuation also differs.** "…" (U+2026) is in the General Punctuation block, so on API 28 it is `Upright`. On API 37 the ICU property makes it `Rotate`. In the same probe, "—" (U+2014) and halfwidth katakana "ｱ" (U+FF71) changed from `Upright` to `Rotate` too. I did not check what this looks like on screen. The API 24–35 fallback turns on the font's `vert` feature, and that may replace some glyphs with vertical forms.

**Columns.** At 100px text and 500px height, each column holds five characters. The third column has only four, "はまだ無", because the break iterator did not allow a break between "い" and "。". So "い。" moved to the next column together. One caveat: under Robolectric, `java.text.BreakIterator` is the host JDK's version, not Android's. On a device, break positions could be different.

**Ruby is kept whole.** With 900px of height, "吾輩は猫である。" uses 800px. The 200px ruby run "名前" doesn't fit, so it starts the second column. The total width is 250px rather than 2 × 100px, because the column with ruby has to make room for the half-size reading.

**`rubyMap` can produce overlapping spans.** `text(…, rubyMap)` sorts keys by length but does not skip occurrences that a longer key already covers. "京" inside "東京" got its own `RubySpan`, and the layout then threw `IllegalArgumentException` on both API levels. Keep `rubyMap` keys from overlapping each other, or use `withRuby` for each word.

## Trade-offs and limitations

- **Display only.** `VerticalText` sets the semantics text for accessibility. It has no selection, no editing and no ellipsis. Its KDoc says "No value adds an ellipsis". All `TextOverflow` values except `Visible` simply clip.
- **Limited styling.** For an `AnnotatedString`, only color, font size, weight, style, background and letter spacing are used. Paragraph styles are ignored. Font weight is rounded to normal or bold: W600 and heavier become bold.
- **Spans are snapshots.** The KDoc says to treat a `Spannable` as immutable once you pass it in. Later span edits are not noticed.
- **The fallback is approximate.** Below API 36, every visible character is assumed to be 1em tall, and font metrics are estimated from "あ". Proportional or mixed-script text will be less exact there than on API 36+.
- **Some APIs are still restricted.** Per-column metrics, ranged `draw`, `contentHeight`, `TextStyle.toVerticalTextStyle()` and the `HorizontalText` composable are `@RestrictTo(LIBRARY_GROUP)` in 1.0.0. Source comments mark them for 1.1.0-alpha01.
- **One documentation mismatch.** The `EmphasisSpan` KDoc says it "will not have an effect in other contexts" than `VerticalTextLayout`. But the release notes say `RubySpan` and `EmphasisSpan` also work in horizontal layouts such as `StaticLayout`, and both classes are `ReplacementSpan`s with a horizontal implementation. I did not test horizontal rendering.
- **Build cost.** compileSdk 37 and AGP 9.1+ are required even if all you want is the span classes.

## Takeaways

- For vertical Japanese text, use `VerticalText` with `buildVerticalText` (wrapped in `remember`), or `VerticalTextLayout` with your own `Canvas`. You no longer need a `WebView` for this.
- Set the locale (`VerticalTextStyle.localeList`, or `TextPaint.textLocale`). Column breaking uses it.
- If you support Android 7–9 and show Korean, force `Upright` for Hangul. `Mixed` turns it sideways there.
- Never let `RubySpan` ranges overlap, including the ones `rubyMap` creates for you.
- Test on API 36+ and on an older device. The library has two separate measure and draw paths.

## References

- AndroidX release notes, Text (`text-vertical` 1.0.0, December 16, 2026): https://developer.android.com/jetpack/androidx/releases/text
- AndroidX releases overview: https://developer.android.com/jetpack/androidx/versions
- Google Maven, `androidx.text` group index: https://dl.google.com/android/maven2/androidx/text/group-index.xml
- `text-vertical` 1.0.0 POM and sources: https://dl.google.com/android/maven2/androidx/text/text-vertical/1.0.0/text-vertical-1.0.0.pom, https://dl.google.com/android/maven2/androidx/text/text-vertical/1.0.0/text-vertical-1.0.0-sources.jar
- `text-vertical-compose` 1.0.0 sources: https://dl.google.com/android/maven2/androidx/text/text-vertical-compose/1.0.0/text-vertical-compose-1.0.0-sources.jar
- AndroidX source tree (`text/`): https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/text/
- `Paint.VERTICAL_TEXT_FLAG` reference: https://developer.android.com/reference/android/graphics/Paint
- Unicode UAX #50, Unicode Vertical Text Layout: https://www.unicode.org/reports/tr50/
- CSS Writing Modes Level 3, `text-orientation`: https://www.w3.org/TR/css-writing-modes-3/#text-orientation
