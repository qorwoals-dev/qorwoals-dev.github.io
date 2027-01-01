---
title: "Kotlin 2.5 CodePoint API: 이모지를 반으로 자르지 않기, 그리고 코드 포인트로도 부족한 경우"
tags: [android, kotlin, unicode, text]
english_post: /blog/kotlin-2-5-codepoint-api-surrogate-pairs-android/
---

앱에서 자주 보이는 작은 버그 세 가지가 있습니다. 프로필 화면이 이름의 첫 글자를 동그라미 안에 보여 주는데, 이름이 이모지로 시작하면 깨진 네모가 그려집니다. 목록 미리보기가 제목을 N글자로 자르면 서버에는 끝에 `?`가 붙어서 도착합니다. 직접 만든 지우기 버튼이 "마지막 글자"를 지우면 이모지 반쪽이 텍스트에 남습니다.

세 버그의 원인은 같습니다. Kotlin의 `Char`는 글자 하나가 아니라 UTF-16 코드 유닛 하나입니다. 2026년 12월 2일에 나온 Kotlin 2.5.0은 이 문제를 위한 실험적(experimental) API를 추가했습니다. 새 `kotlin.text.unicode` 패키지의 `CodePoint` value class와 관련 함수들입니다. 이 글에서는 이 API가 하는 일, 직접 써 보면서 걸린 import 함정 두 가지, 그리고 이 API로도 *해결되지 않는* 경우인 여러 코드 포인트로 만들어진 이모지를 다룹니다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| Kotlin (Gradle plugin, stdlib) | **2.5.0** (Kotlin/JVM, AGP 없음) |
| 빌드 | Gradle 8.14.9, OpenJDK 21.0.13 |
| API 상태 | `@ExperimentalUnicodeApi`, `@SinceKotlin("2.5")` |

아래 코드는 모두 데스크톱 JVM에서 실행했습니다. Android 기기에서는 돌려 보지 않았습니다. Android에 대한 설명은 2.5.0 stdlib 소스와 Android 레퍼런스 문서를 읽고 정리한 것이며, 테스트하지 않은 부분은 따로 표시했습니다.

빌드 파일에는 opt-in 하나만 추가했습니다. 그래서 파일마다 `@OptIn`을 붙이지 않아도 실험적 API를 쓸 수 있습니다. (저장소 설정은 `settings.gradle.kts`에 있습니다.)

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

kotlin {
    jvmToolchain(21)
    compilerOptions {
        optIn.add("kotlin.text.unicode.ExperimentalUnicodeApi")
    }
}

application {
    mainClass = providers.gradleProperty("main").orElse("LengthsKt")
}

tasks.named<JavaExec>("run") {
    jvmArgs("-Dstdout.encoding=UTF-8")
}
```

## 배경: "글자 수"를 세는 세 가지 방법

Kotlin과 Java 문자열은 텍스트를 UTF-16으로 저장합니다. 우리가 입력하는 글자는 대부분 16비트 유닛 하나, 즉 `Char` 하나에 들어갑니다. 하지만 기본 다국어 평면(BMP) 밖의 글자, 예를 들어 대부분의 이모지나 수학 문자 `𝐀`는 유닛 두 개가 필요합니다. 이것을 **서로게이트 쌍(surrogate pair)** 이라고 하며, high surrogate(`D800`–`DBFF`) 뒤에 low surrogate(`DC00`–`DFFF`)가 옵니다. `String.length`는 이 유닛 개수를 셉니다.

**코드 포인트(code point)** 는 유니코드가 글자 하나에 붙인 번호로, `U+0000`부터 `U+10FFFF`까지입니다. 코드 포인트 하나는 `Char` 한 개 또는 두 개입니다.

사람이 글자 하나로 보는 단위는 **grapheme cluster**입니다. 여기에는 코드 포인트가 여러 개 들어갈 수 있습니다. 기본 이모지 + 피부색 수정자, 국기를 만드는 regional indicator 문자 두 개, zero-width joiner(ZWJ)로 이은 여러 이모지가 그런 예입니다. 한글도 분해된 형태(NFD), 즉 자모 코드 포인트들로 저장될 수 있습니다.

아래 프로그램은 세 가지 개수를 모두 출력합니다. 새 패키지의 `codePointCount()`를 쓰고, grapheme은 `java.text.BreakIterator`로 셉니다.

```kotlin
import java.text.BreakIterator
import java.text.Normalizer
import kotlin.text.unicode.codePointCount

fun graphemeCount(text: String): Int {
    val breaks = BreakIterator.getCharacterInstance()
    breaks.setText(text)
    var count = 0
    while (breaks.next() != BreakIterator.DONE) count++
    return count
}

fun main() {
    val samples = listOf(
        "ASCII" to "Kotlin",
        "Hangul (NFC)" to "한글",
        "Hangul (NFD)" to Normalizer.normalize("한글", Normalizer.Form.NFD),
        "Math bold" to "𝐀𝐁12",
        "Skin tone" to "👍🏽",
        "Flag" to "🇰🇷",
        "ZWJ family" to "👨‍👩‍👧",
    )
    println("sample        length  codePoints  graphemes")
    for ((label, s) in samples) {
        println("%-12s  %6d  %10d  %9d".format(label, s.length, s.codePointCount(), graphemeCount(s)))
    }
}
```

```text
sample        length  codePoints  graphemes
ASCII              6           6          6
Hangul (NFC)       2           2          2
Hangul (NFD)       6           6          2
Math bold          6           4          4
Skin tone          4           2          1
Flag               4           2          1
ZWJ family         8           5          1
```

모든 열이 일치하는 줄은 ASCII와 일반적인(NFC) 한글뿐입니다. 이모지 줄에서 `length`는 눈에 보이는 글자 수의 4~8배이고, 코드 포인트 개수도 최대 5배까지 많습니다. 분해된 한글 줄을 보면 같은 텍스트라도 어떻게 정규화됐는지에 따라 길이가 달라진다는 것을 알 수 있습니다.

## API 구성

설계는 [KEEP-0400 제안서](https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md)에, 함수 목록은 [API 레퍼런스](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/)에 있습니다. 주요 부분은 다음과 같습니다.

- **`CodePoint(code: Int)`**: `@JvmInline value class`입니다. 생성자는 `code`가 `0..0x10FFFF` 범위인지 검사하고, 아니면 `IllegalArgumentException`을 던집니다. `Int.toCodePoint()`는 예외를 던지지 않고 값을 `0x110000`으로 나눈 나머지로 감쌉니다(wrap). `Char.toCodePoint()`는 항상 성공합니다.
- **속성**: `size`(char 1개 또는 2개), `isBasic`, `isSupplementary`, `category`, `isLetter()`, `isDigit()`, `isWhitespace()`, 그리고 대소문자 변환(`uppercase()`는 `String`을, `uppercaseCodePoint()`는 코드 포인트 하나를 반환).
- **텍스트 읽기**: `codePointAt(index)`, `codePointBefore(index)`, `codePointCount()`, `offsetByCodePoints(index, offset)`, `forEachCodePoint { }`, `asCodePointSequence()`, 그리고 양방향 `codePointIterator()`. `String`, `CharSequence`, `CharArray`용이 각각 있습니다. **인덱스는 여전히 `Char` 오프셋**이며, 코드 포인트 번호가 아닙니다.
- **텍스트 쓰기**: 모든 `Appendable`용 `appendCodePoint()`, 그리고 `StringBuilder`용 `insertCodePointAt`, `setCodePointAt`, `deleteCodePointAt`.

### 함정 1: 기본 import는 여전히 `Int`를 반환한다

Kotlin/JVM에는 원래 `kotlin.text`에 `String.codePointAt(index): Int`가 있었고, 이 패키지는 기본으로 import됩니다. KEEP은 새 함수들이 "같은 이름의 기존 확장 함수와 충돌(conflict with already existing extensions with the same name)"하기 때문에 별도 패키지에 두었고, 따라서 "명시적으로 import해야 한다(must then be imported explicitly)"고 설명합니다. import를 빠뜨려도 코드는 컴파일되지만, 옛 함수가 호출됩니다.

```kotlin
// No kotlin.text.unicode imports in this file.
fun main() {
    val old = "👍".codePointAt(0) // kotlin.text, JVM-only, returns Int
    println("default import -> $old (${old::class.simpleName})")
}
```

```text
default import -> 128077 (Int)
```

명시적 import가 기본 import보다 우선하므로, `import kotlin.text.unicode.codePointAt`을 추가하면 같은 호출이 `CodePoint`를 반환합니다.

### 함정 2: `StringBuilder`에서는 Java 멤버가 이긴다

`java.lang.StringBuilder`에는 `codePointAt`, `codePointBefore`, `codePointCount`, `offsetByCodePoints`라는 **멤버** 함수가 있고, 모두 `int`를 반환합니다. Kotlin에서는 시그니처가 같으면 멤버가 확장 함수보다 항상 우선하며, 명시적으로 import한 확장 함수도 마찬가지입니다. 아래 코드는 맞아 보이지만 컴파일되지 않습니다.

```kotlin
import kotlin.text.unicode.codePointBefore

fun memberWins() {
    val sb = StringBuilder("hi👍")
    val last = sb.codePointBefore(sb.length) // resolves to the Java member
    println(last.size)
}
```

```text
e: src/main/kotlin/MemberWins.kt:6:18 Unresolved reference 'size' on receiver of type 'Int'.
```

이 함정은 `CodePoint`를 돌려받고 싶을 때만 문제가 됩니다. 멤버 `offsetByCodePoints`는 char 인덱스를 반환하므로 그대로 써도 괜찮습니다. 아래 지우기 예제에서도 이렇게 씁니다.

### Android에서는: `java.lang` 위의 얇은 래퍼

2.5.0 stdlib 소스 jar에서 JVM 소스 파일을 읽어 보았습니다. `codePointAt`, `codePointCount`, `isLetter()`, `lowercaseCodePoint()` 같은 대부분의 함수는 `@InlineOnly`이고, `java.lang.String`이나 `java.lang.Character`를 직접 호출합니다. 컴파일된 클래스 파일에는 Kotlin stdlib 호출이 아니라 `Character.isLetter(int)`가 들어 있습니다(이 글 뒤쪽의 바이트코드 참고). [KEEP](https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md)에도 Kotlin/JVM에서는 "유니코드 정보를 얻기 위해 `java.lang.Character`에 위임한다(delegates to the `java.lang.Character` to obtain Unicode information)"고 적혀 있습니다.

즉, 유니코드 테이블은 Kotlin이 아니라 런타임에서 옵니다. 제가 쓴 JDK 21의 [`Character` 문서](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html)에는 Unicode 15.0 기반이라고 나와 있습니다. 실제로 `U+1FAE8`(SHAKING FACE, Unicode 15.0에서 추가)은 정의되어 있지만, [DerivedAge.txt](https://www.unicode.org/Public/16.0.0/ucd/DerivedAge.txt)에 따르면 Unicode 16.0에서 추가된 `U+1FAE9`(FACE WITH BAGS UNDER EYES)는 정의되어 있지 않습니다. Android에서는 같은 호출이 기기 자체의 `java.lang.Character`로 가므로, 새로 추가된 글자에 대한 `isLetter()`나 `category` 결과가 OS 버전마다 다를 수 있습니다. *이 Android 관련 내용은 소스를 읽고 추론한 것이며, 기기에서 테스트하지는 않았습니다.*

## 버그 네 가지와 해결법

아래 프로그램은 서론의 버그들과 두 가지를 더 재현합니다. `units()`는 UTF-16 유닛을 그대로 출력하므로 깨진 서로게이트를 눈으로 확인할 수 있습니다.

```kotlin
import kotlin.text.unicode.CodePoint
import kotlin.text.unicode.appendCodePoint
import kotlin.text.unicode.codePointAt
import kotlin.text.unicode.deleteCodePointAt
import kotlin.text.unicode.forEachCodePoint
import kotlin.text.unicode.isDefined
import kotlin.text.unicode.isLetter
import kotlin.text.unicode.offsetByCodePoints
import kotlin.text.unicode.toCodePoint
import kotlin.text.unicode.uppercase

// Shows each UTF-16 unit, so broken surrogates are visible.
fun String.units(): String = map { "%04X".format(it.code) }.joinToString(" ")

// Round-trips through UTF-8, like sending the text to a server.
fun String.viaUtf8(): String = String(toByteArray(Charsets.UTF_8), Charsets.UTF_8)

fun main() {
    // 1. Avatar initial
    val name = "😀Jaemin"
    println("first()           -> ${name.first().toString().units()}")
    println("codePointAt(0)    -> ${name.codePointAt(0)} (${name.codePointAt(0).toString().units()})")

    // 2. Truncating a preview to 7 "characters"
    val title = "Kotlin🚀 2.5"
    val cut = title.take(7)
    println("take(7)           -> ${cut.units()} | via UTF-8: ${cut.viaUtf8()}")
    val end = title.offsetByCodePoints(0, 7)
    println("7 code points     -> ${title.substring(0, end)} (end=$end)")

    // 3. Backspace
    val draft = StringBuilder("hi👍")
    draft.deleteAt(draft.length - 1)
    println("deleteAt(last)    -> ${draft.toString().units()}")
    val draft2 = StringBuilder("hi👍")
    val start = draft2.offsetByCodePoints(draft2.length, -1) // Java member, returns Int
    draft2.deleteCodePointAt(start)
    println("deleteCodePointAt -> $draft2")

    // 4. Filtering letters
    val mixed = "𝐀𝐁12"
    println("Char filter       -> '${mixed.filter { it.isLetter() }}'")
    val letters = buildString { mixed.forEachCodePoint { if (it.isLetter()) appendCodePoint(it) } }
    println("CodePoint filter  -> '$letters'")

    // 5. Case mapping can change length
    val sharpS = 'ß'.toCodePoint()
    println("ß uppercase       -> ${sharpS.uppercase()}")
    val deseret = CodePoint(0x10428)
    println("U+10428 uppercase -> U+%X".format(deseret.uppercase().codePointAt(0).code))

    // 6. Validation
    println("0x110000.toCodePoint() -> U+%X".format(0x110000.toCodePoint().code))
    println(runCatching { CodePoint(0x110000) }.exceptionOrNull()?.message)

    // 7. Unicode data comes from the runtime
    println("U+1FAE8 defined=${CodePoint(0x1FAE8).isDefined()}, U+1FAE9 defined=${CodePoint(0x1FAE9).isDefined()}")
}
```

```text
first()           -> D83D
codePointAt(0)    -> 😀 (D83D DE00)
take(7)           -> 004B 006F 0074 006C 0069 006E D83D | via UTF-8: Kotlin?
7 code points     -> Kotlin🚀 (end=8)
deleteAt(last)    -> 0068 0069 D83D
deleteCodePointAt -> hi
Char filter       -> ''
CodePoint filter  -> '𝐀𝐁'
ß uppercase       -> SS
U+10428 uppercase -> U+10400
0x110000.toCodePoint() -> U+0
CodePoint code value must be in range [0..0x10FFFF], but was 110000
U+1FAE8 defined=true, U+1FAE9 defined=false
```

출력을 하나씩 보면 다음과 같습니다.

1. **아바타 첫 글자.** `first()`는 짝 없는 high surrogate인 `D83D`를 반환합니다. 이것을 그리면 대체 문자 네모가 나옵니다. `codePointAt(0)`은 `😀` 전체를 반환합니다.
2. **자르기.** `take(7)`은 `Kotlin`과 `🚀`의 반쪽을 남깁니다. 메모리 안의 문자열은 그대로 존재하지만, 짝 없는 서로게이트는 올바른 UTF-8 형태가 없습니다. 여기서 서버 전송을 흉내 내려고 쓴 Java의 `toByteArray(Charsets.UTF_8)`는 이를 `?`로 바꿉니다. 다른 인코더는 다른 문자로 바꾸거나 예외를 던질 수 있지만, 어느 쪽도 원래 값을 보존하지는 못합니다. 코드 포인트 버전은 로켓 전체 뒤인 char 인덱스 8에서 끝납니다.
3. **지우기.** `deleteAt(length - 1)`은 low surrogate만 지우고 `D83D`를 남깁니다. 해결 방법은 마지막 코드 포인트가 시작하는 위치를 찾고(Java 멤버 `offsetByCodePoints(length, -1)`), `deleteCodePointAt(start)`를 호출하는 것입니다. 이 함수는 필요에 따라 char 한 개 또는 두 개를 지웁니다.
4. **필터링.** `Char.isLetter()`는 서로게이트 반쪽을 보게 되는데, 반쪽은 글자가 아니므로 수학 문자가 사라집니다. `CodePoint.isLetter()`는 이를 남깁니다. `appendCodePoint()`는 임시 `String`을 만들지 않고 다시 써 넣습니다. (`StringBuilder`에서는 `append(codePoint)`도 동작하지만, KEEP에 적혀 있듯이 `append(Any)`를 거치면서 `toString()`으로 `String`을 하나 할당합니다.)

마지막 몇 줄은 버그가 아니라 참고 사항입니다. 대소문자 변환은 길이를 바꿀 수 있습니다(`ß`가 `SS`가 되므로 `uppercase()`는 `String`을 반환합니다). BMP 밖의 글자에도 대소문자가 있습니다(Deseret `U+10428` → `U+10400`). 범위를 벗어난 값에 대해서는 검사하는 생성자와 감싸는 `toCodePoint()`가 다르게 동작합니다.

## 코드 포인트도 아직 "글자"는 아니다

`CodePoint`는 서로게이트 쌍이 잘리는 문제는 해결하지만, grapheme이 잘리는 문제는 해결하지 못합니다. ZWJ 가족 이모지로 시작하는 문자열에서 "2글자"만 남기는 세 가지 방법을 비교해 보겠습니다.

```kotlin
import java.text.BreakIterator
import kotlin.text.unicode.codePointCount
import kotlin.text.unicode.offsetByCodePoints

// Keeps at most [max] code points. Never splits a surrogate pair.
fun String.takeCodePoints(max: Int): String =
    if (codePointCount() <= max) this
    else substring(0, offsetByCodePoints(0, max))

// Keeps at most [max] user-perceived characters (grapheme clusters).
fun String.takeGraphemes(max: Int): String {
    val breaks = BreakIterator.getCharacterInstance()
    breaks.setText(this)
    var end = 0
    repeat(max) {
        val next = breaks.next()
        if (next == BreakIterator.DONE) return this
        end = next
    }
    return substring(0, end)
}

fun main() {
    val text = "👨‍👩‍👧 trip"
    println("take(2)           -> '${text.take(2)}'")
    println("takeCodePoints(2) -> '${text.takeCodePoints(2)}'")
    println("takeGraphemes(2)  -> '${text.takeGraphemes(2)}'")
}
```

```text
take(2)           -> '👨'
takeCodePoints(2) -> '👨‍'
takeGraphemes(2)  -> '👨‍👩‍👧 '
```

`take(2)`는 서로게이트 쌍 하나를 남기므로 남자 이모지만 보입니다. 여기서 멀쩡해 보이는 것은 자른 위치가 우연히 쌍의 경계였기 때문입니다. `takeCodePoints(2)`는 남자 이모지와 보이지 않는 zero-width joiner를 남깁니다. UTF-16으로는 올바르지만 사용자가 입력한 것과는 다릅니다. grapheme 버전만 가족 이모지 전체와 공백을 남깁니다.

그러니 작업에 맞는 단위를 고르세요.

- **저장 한도와 프로토콜** (코드 포인트 단위로 길이를 재는 DB 컬럼, 코드 포인트를 세는 서버): `codePointCount()`와 `offsetByCodePoints()`를 씁니다.
- **사용자에게 보이는 모든 것** (글자 수 카운터, "최대 20자" 규칙, 커서 이동, 미리보기 자르기): grapheme cluster를 씁니다. JVM에서는 위처럼 `java.text.BreakIterator.getCharacterInstance()`를 씁니다. Android에서는 [`android.icu.text.BreakIterator`](https://developer.android.com/reference/android/icu/text/BreakIterator)에 같은 `getCharacterInstance()` API가 있고 API 레벨 24부터 쓸 수 있습니다. *Android 버전은 실행해 보지 않았습니다.*
- **저수준 검사** (글자인지, 어떤 카테고리인지, 조각을 모아 텍스트 만들기): `CodePoint`가 딱 맞는 단위이고, 가공되지 않은 `Int`를 주고받는 것보다 읽기 쉽습니다.

## 성능: inline 함수를 우선 쓰기

`forEachCodePoint`는 inline 함수이고 `CodePoint`는 value class이므로, 이 함수로 도는 루프는 평범한 `int`로 컴파일될 것으로 예상됩니다. `asCodePointSequence()`는 `Sequence<CodePoint>`를 반환하는데, KEEP은 이를 순회하면 "박싱이 일어날 가능성이 높다(would likely cause boxing)"고 경고합니다. 두 버전을 컴파일해서 `javap`로 확인했습니다.

```kotlin
import kotlin.text.unicode.asCodePointSequence
import kotlin.text.unicode.forEachCodePoint
import kotlin.text.unicode.isLetter

fun lettersInline(s: String): Int {
    var n = 0
    s.forEachCodePoint { if (it.isLetter()) n++ }
    return n
}

fun lettersSequence(s: String): Int =
    s.asCodePointSequence().count { it.isLetter() }

fun main() {
    println(lettersInline("𝐀𝐁12") to lettersSequence("𝐀𝐁12"))
}
```

```text
  public static final int lettersInline(java.lang.String);
  45: invokevirtual #25                 // Method java/lang/String.codePointAt:(I)I
  62: invokestatic  #36                 // Method java/lang/Character.isLetter:(I)Z
  public static final int lettersSequence(java.lang.String);
  38: invokeinterface #76,  1           // InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
  50: invokevirtual #79                 // Method kotlin/text/unicode/CodePoint."unbox-impl":()I
  60: invokestatic  #36                 // Method java/lang/Character.isLetter:(I)Z
```

`lettersInline`은 `String.codePointAt(int)`와 `Character.isLetter(int)`를 직접 호출하고, `CodePoint` 객체는 없습니다. `lettersSequence`는 `Iterator.next()`에서 각 원소를 `Object`로 받아 `unbox-impl`을 호출합니다. 즉 iterator가 원소마다 박싱된 `CodePoint`를 넘겨줍니다. 텍스트 필드 정도에서는 상관없지만, 큰 텍스트를 파싱할 때는 `forEachCodePoint`나 `codePointIterator()`를 쓰세요. 차이를 벤치마크하지는 않았고, ART나 R8 결과물이 아니라 JVM 바이트코드만 확인했습니다.

## 트레이드오프와 한계

- **실험적 API.** 모든 선언에 opt-in이 필요하고, 이후 릴리스에서 이름이나 동작이 바뀔 수 있습니다. 앱에서는 작은 위험이지만, 라이브러리라면 이 타입이 공개 API에 나타날 경우 사용자도 opt-in해야 합니다.
- **import가 중요합니다.** 명시적 import가 없으면 조용히 옛 `Int` 함수가 호출되고, `StringBuilder`에서는 항상 Java 멤버가 이깁니다(함정 1, 2).
- **인덱스는 `Char` 단위 그대로입니다.** `codePointAt(i)`는 char 인덱스를 받습니다. `i`가 쌍의 가운데를 가리키면 짝 없는 서로게이트 코드 포인트를 얻게 됩니다. KEEP도 이 점을 경고합니다.
- **서로게이트 코드 포인트도 올바른 `CodePoint`입니다.** 2.5.0 생성자는 `D800`–`DFFF`를 포함한 `0..0x10FFFF` 전체를 받습니다. KEEP은 이 선택을 논의하는데, 짝 없는 서로게이트를 담을 수 있는 Kotlin 문자열과 호환되지만 이런 코드 포인트는 "UTF-8로 인코딩할 수 없다(unencodable in UTF-8)"고 설명합니다.
- **JVM에서는 유니코드 데이터가 번들되지 않습니다.** 결과는 런타임의 `java.lang.Character`에 달려 있습니다(데스크톱은 JDK 버전, Android는 OS 버전).
- **grapheme은 범위 밖입니다.** 사용자가 보는 글자 단위가 필요하면 여전히 `BreakIterator`나 ICU가 필요합니다.

## 정리

- `String.length`는 UTF-16 유닛을 셉니다. 이모지 하나가 2개에서 8개 이상일 수 있습니다.
- Kotlin 2.5.0은 `kotlin.text.unicode`에 `CodePoint`와 관련 함수를 추가했습니다(실험적, `ExperimentalUnicodeApi` opt-in 필요). 문제가 잘린 서로게이트 쌍일 때는 아바타 첫 글자, 자르기, 지우기, 글자 필터링을 고칠 수 있습니다.
- 함수는 명시적으로 import하세요. 그렇지 않으면 옛 `Int` 버전이 호출됩니다. `StringBuilder`에서는 어차피 Java의 `Int` 반환 멤버가 이깁니다.
- JVM(과 Android)에서 이 함수들은 `java.lang` 위의 얇은 inline 래퍼이므로, 유니코드 버전은 런타임이 결정합니다.
- 사용자가 세거나 보는 단위에는 grapheme cluster(`BreakIterator`)를 쓰세요. 코드 포인트는 아직 글자가 아닙니다.
- 반복이 많은 루프에서는 박싱을 피하기 위해 `asCodePointSequence()`보다 `forEachCodePoint`를 쓰세요.

## 참고 자료

- Kotlin 2.5.0 릴리스 발표 (2026년 12월 2일): https://blog.jetbrains.com/kotlin/2026/12/kotlin-2-5-0-released/
- What's new in Kotlin 2.5.0, "Support for Unicode code points": https://kotlinlang.org/docs/whatsnew25.html
- KEEP-0400, Unicode Code Point Support: https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md
- `kotlin.text.unicode` API 레퍼런스: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/
- `CodePoint` API 레퍼런스: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/-code-point/
- 추적 이슈 KT-23251: https://youtrack.jetbrains.com/issue/KT-23251
- Java 21 `Character` (Unicode 15.0): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html
- Unicode 16.0 DerivedAge.txt: https://www.unicode.org/Public/16.0.0/ucd/DerivedAge.txt
- Android `android.icu.text.BreakIterator` (API 레벨 24): https://developer.android.com/reference/android/icu/text/BreakIterator
