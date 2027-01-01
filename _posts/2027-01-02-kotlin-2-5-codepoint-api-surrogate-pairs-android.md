---
title: "Kotlin 2.5's CodePoint API: stop cutting emoji in half, and know where code points are still not enough"
tags: [android, kotlin, unicode, text]
---

Here are three small bugs that show up in many apps. A profile screen shows the first letter of the user's name in a circle, and for a name that starts with an emoji it draws a broken box. A list preview cuts a title to N characters, and the server receives a `?` at the end. A custom backspace button removes "the last character" and leaves half an emoji in the text.

All three have the same cause. In Kotlin, a `Char` is one UTF-16 code unit, not one character. Kotlin 2.5.0 (released December 2, 2026) adds an experimental API for this: the `CodePoint` value class and its helpers in the new `kotlin.text.unicode` package. This post shows what the API does, the two import traps I hit while using it, and the case it does *not* solve: emoji that are built from several code points.

## Versions and what I ran

| Item | Version |
|---|---|
| Kotlin (Gradle plugin and stdlib) | **2.5.0** (Kotlin/JVM, no AGP) |
| Build | Gradle 8.14.9, OpenJDK 21.0.13 |
| API status | `@ExperimentalUnicodeApi`, `@SinceKotlin("2.5")` |

Everything below ran on the desktop JVM. I did not run it on an Android device. Where I say something about Android, it comes from reading the 2.5.0 stdlib sources and the Android reference docs, and I mark it as untested.

The build file only adds one opt-in, so every file can use the experimental API without `@OptIn`. (Repositories are declared in `settings.gradle.kts`.)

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

## Background: three ways to count "characters"

Kotlin and Java strings store text as UTF-16. Most characters you type fit in one 16-bit unit, one `Char`. Characters outside the Basic Multilingual Plane (BMP), such as most emoji and the math letters `𝐀`, need two units, called a **surrogate pair**: a high surrogate (`D800`–`DBFF`) followed by a low surrogate (`DC00`–`DFFF`). `String.length` counts these units.

A **code point** is the number Unicode gives to one character, from `U+0000` to `U+10FFFF`. One code point is one or two `Char`s.

What a person sees as one character is a **grapheme cluster**. It can be several code points: a base emoji plus a skin-tone modifier, two regional indicator letters that make a flag, or several emoji joined with zero-width joiners (ZWJ). Korean text can also be stored decomposed (NFD), as separate jamo code points.

This program prints all three counts. It uses `codePointCount()` from the new package and `java.text.BreakIterator` for graphemes:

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

Only the ASCII and normal (NFC) Hangul rows agree on every column. For the emoji rows, `length` is 4 to 8 times the number of visible characters, and even the code point count is up to 5 times too high. The decomposed Hangul row shows that the same visible text can have different lengths depending on how it was normalized.

## How the API is laid out

The [KEEP-0400 proposal](https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md) describes the design, and the [API reference](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/) lists the functions. The main parts are:

- **`CodePoint(code: Int)`**: a `@JvmInline value class`. The constructor checks that `code` is in `0..0x10FFFF` and throws `IllegalArgumentException` if it isn't. `Int.toCodePoint()` does not throw. It wraps the value modulo `0x110000`. `Char.toCodePoint()` always works.
- **Properties**: `size` (1 or 2 chars), `isBasic`, `isSupplementary`, `category`, `isLetter()`, `isDigit()`, `isWhitespace()`, and case mapping (`uppercase()` returns a `String`, `uppercaseCodePoint()` returns one code point).
- **Reading text**: `codePointAt(index)`, `codePointBefore(index)`, `codePointCount()`, `offsetByCodePoints(index, offset)`, `forEachCodePoint { }`, `asCodePointSequence()`, and a two-way `codePointIterator()`. They exist for `String`, `CharSequence` and `CharArray`. **Indexes are still `Char` offsets**, not code point numbers.
- **Writing text**: `appendCodePoint()` for any `Appendable`, plus `insertCodePointAt`, `setCodePointAt` and `deleteCodePointAt` for `StringBuilder`.

### Trap 1: the default import still returns `Int`

Kotlin/JVM already had `String.codePointAt(index): Int` in `kotlin.text`, which is imported by default. The KEEP explains that the new functions "conflict with already existing extensions with the same name", which is why they live in a separate package that "must then be imported explicitly". If you forget the import, your code still compiles, but you get the old function:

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

An explicit import beats a default import, so after `import kotlin.text.unicode.codePointAt` the same call returns a `CodePoint`.

### Trap 2: on `StringBuilder`, the Java member wins

`java.lang.StringBuilder` has its own **member** functions `codePointAt`, `codePointBefore`, `codePointCount` and `offsetByCodePoints`, all returning `int`. In Kotlin, a member always wins over an extension with the same signature, even an explicitly imported one. This code looks right but does not compile:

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

This only matters when you want a `CodePoint` back. The member `offsetByCodePoints` returns a char index, and that is fine to use, as the backspace example below does.

### On Android: thin wrappers over `java.lang`

I read the JVM source files in the 2.5.0 stdlib sources jar. Most functions, such as `codePointAt`, `codePointCount`, `isLetter()` and `lowercaseCodePoint()`, are `@InlineOnly` and call `java.lang.String` or `java.lang.Character` directly. After compiling, your class file contains `Character.isLetter(int)`, not a Kotlin stdlib call (see the bytecode later in this post). The [KEEP](https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md) says this too: on Kotlin/JVM the API "delegates to the `java.lang.Character` to obtain Unicode information."

This means the Unicode tables come from the runtime, not from Kotlin. On my JDK 21, whose [`Character` docs](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html) say it is based on Unicode 15.0, `U+1FAE8` (SHAKING FACE, added in Unicode 15.0) is defined, but `U+1FAE9` (FACE WITH BAGS UNDER EYES, added in Unicode 16.0 according to [DerivedAge.txt](https://www.unicode.org/Public/16.0.0/ucd/DerivedAge.txt)) is not. On Android, the same calls go to the device's own `java.lang.Character`, so `isLetter()` or `category` for a new character can differ between OS versions. *This Android point is reasoned from the sources. I did not test it on devices.*

## Four bugs and their fixes

This program reproduces the bugs from the introduction, plus two more. `units()` prints the raw UTF-16 units, so you can see a broken surrogate:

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

What the output shows:

1. **Avatar initial.** `first()` returns `D83D`, a lone high surrogate. Drawing it gives a replacement box. `codePointAt(0)` returns the whole `😀`.
2. **Truncation.** `take(7)` keeps `Kotlin` plus half of `🚀`. The string still exists in memory, but a lone surrogate has no valid UTF-8 form. Java's `toByteArray(Charsets.UTF_8)`, used here to imitate sending the text to a server, replaces it with `?`. Other encoders may substitute a different character or throw, but none of them can keep it. The code point version ends at char index 8, after the full rocket.
3. **Backspace.** `deleteAt(length - 1)` removes only the low surrogate and leaves `D83D`. The fix finds where the last code point starts (the Java member `offsetByCodePoints(length, -1)`) and calls `deleteCodePointAt(start)`, which removes one or two chars as needed.
4. **Filtering.** `Char.isLetter()` sees surrogate halves, which are not letters, so the math letters disappear. `CodePoint.isLetter()` keeps them. `appendCodePoint()` writes them back without building a temporary `String`. (On a `StringBuilder`, `append(codePoint)` would also work, but it goes through `append(Any)` and allocates a `String` from `toString()`, as the KEEP notes.)

The last lines are reminders, not bugs. Case mapping can change length (`ß` becomes `SS`, so `uppercase()` returns a `String`). Characters outside the BMP have case too (Deseret `U+10428` → `U+10400`). The validating constructor and the wrapping `toCodePoint()` behave differently for out-of-range values.

## Code points are still not characters

`CodePoint` fixes split surrogate pairs. It does not fix split graphemes. Here are three ways to keep "2 characters" of a string that starts with a ZWJ family emoji:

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

`take(2)` keeps one surrogate pair, so you see the man alone. It looks fine here only because the cut happened to land on a pair boundary. `takeCodePoints(2)` keeps the man and an invisible zero-width joiner, which is valid UTF-16 but not what the user typed. Only the grapheme version keeps the whole family plus the space.

So pick the unit that matches the job:

- **Storage limits and protocols** (a database column measured in code points, or a server that counts code points): use `codePointCount()` and `offsetByCodePoints()`.
- **Anything the user sees** (character counters, "max 20 characters" rules, cursor movement, preview truncation): use grapheme clusters. On the JVM that is `java.text.BreakIterator.getCharacterInstance()`, as above. On Android, [`android.icu.text.BreakIterator`](https://developer.android.com/reference/android/icu/text/BreakIterator) has the same `getCharacterInstance()` API and is available from API level 24. *I did not run the Android version.*
- **Low-level checks** (is this a letter, which category, building text from parts): `CodePoint` is the right size, and it is clearer than passing raw `Int`s around.

## Performance: prefer the inline helpers

`forEachCodePoint` is an inline function, and `CodePoint` is a value class, so a loop over it should compile down to plain `int`s. `asCodePointSequence()` returns a `Sequence<CodePoint>`, and the KEEP warns that iterating it "would likely cause boxing". I compiled both versions and checked with `javap`:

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

`lettersInline` calls `String.codePointAt(int)` and `Character.isLetter(int)` directly, with no `CodePoint` object. `lettersSequence` gets each element from `Iterator.next()` as an `Object` and calls `unbox-impl` on it, so the iterator hands back a boxed `CodePoint` for every element. For a text field this does not matter. For parsing large text, use `forEachCodePoint` or `codePointIterator()`. I did not benchmark the difference, and I only looked at JVM bytecode, not ART or R8 output.

## Trade-offs and limits

- **Experimental.** Every declaration needs the opt-in, and names or behavior can change in a later release. For an app this is a small risk. For a library, it means your users must also opt in if the types appear in your public API.
- **Imports matter.** Without the explicit import you silently get the old `Int` functions, and on `StringBuilder` the Java members always win (traps 1 and 2).
- **Indexes stay in `Char` units.** `codePointAt(i)` takes a char index. If `i` points to the middle of a pair, you get a lone surrogate code point. The KEEP warns about this.
- **Surrogate code points are valid `CodePoint`s.** The 2.5.0 constructor accepts the full range `0..0x10FFFF`, including `D800`–`DFFF`. The KEEP discusses this choice: it keeps compatibility with Kotlin strings, which can hold unpaired surrogates, but such code points are "unencodable in UTF-8".
- **Unicode data is not bundled on the JVM.** Results depend on the runtime's `java.lang.Character` (JDK version on desktop, OS version on Android).
- **Graphemes are out of scope.** For user-visible characters you still need `BreakIterator` or ICU.

## Takeaways

- `String.length` counts UTF-16 units. An emoji can be 2 to 8 or more of them.
- Kotlin 2.5.0 adds `CodePoint` and helpers in `kotlin.text.unicode` (experimental, opt-in with `ExperimentalUnicodeApi`). They fix avatar initials, truncation, backspace and letter filtering when the problem is a split surrogate pair.
- Import the functions explicitly, or you get the old `Int` versions. On `StringBuilder`, Java's `Int`-returning members win anyway.
- On the JVM (and Android), these are thin inline wrappers over `java.lang`, so the Unicode version comes from the runtime.
- For anything a user counts or sees, use grapheme clusters (`BreakIterator`). Code points are still not characters.
- Prefer `forEachCodePoint` over `asCodePointSequence()` in hot loops to avoid boxing.

## References

- Kotlin 2.5.0 release announcement (Dec 2, 2026): https://blog.jetbrains.com/kotlin/2026/12/kotlin-2-5-0-released/
- What's new in Kotlin 2.5.0, "Support for Unicode code points": https://kotlinlang.org/docs/whatsnew25.html
- KEEP-0400, Unicode Code Point Support: https://raw.githubusercontent.com/Kotlin/KEEP/main/proposals/stdlib/KEEP-0400-unicode-codepoints.md
- `kotlin.text.unicode` API reference: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/
- `CodePoint` API reference: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text.unicode/-code-point/
- Tracking issue KT-23251: https://youtrack.jetbrains.com/issue/KT-23251
- Java 21 `Character` (Unicode 15.0): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html
- Unicode 16.0 DerivedAge.txt: https://www.unicode.org/Public/16.0.0/ucd/DerivedAge.txt
- Android `android.icu.text.BreakIterator` (API level 24): https://developer.android.com/reference/android/icu/text/BreakIterator
