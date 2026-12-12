---
title: "Kotlin 2.5 full value classes on Android: what they compile to, and what R8 and Compose do with them"
tags: [android, kotlin, compose, r8]
---

Kotlin 2.5.0 came out on December 2, 2026. Most of its release notes are about stabilization: Kotlin/Wasm, name-based destructuring and the unused return value checker are now Stable. One new, still experimental feature stands out for app developers: **full value classes**. A `value class` can now have more than one property, so `value class Point(val x: Double, val y: Double)` compiles.

Most coverage of this feature is about Project Valhalla, the JVM's own value types, which arrive as a preview in JDK 28. Android doesn't run on HotSpot, though, so Valhalla won't help an Android app. This post asks what the feature gives you on Android. I compiled every example with the real 2.5.0 compiler, then checked three things: what the bytecode looks like, what R8 does with it, and how the Compose compiler judges its stability. One result surprised me: the Compose compiler treats a value class from another module as stable, which it doesn't do for a data class.

## Status first: experimental, don't ship it yet

The "What's new in Kotlin 2.5.0" page lists full value classes under "pre-stable features" and calls them Experimental. The JetBrains post "Value classes in Kotlin 2.5.0 and beyond" calls them Alpha, and says they are "not production-ready and breaking changes are expected". It asks people to try them in toy projects and "maybe wait a while before deploying them". The compiler agrees. Without the flag, it reports:

```text
error: the feature "full value classes" is experimental and should be enabled explicitly. This can be done by supplying the compiler argument '-Xfull-value-classes', but note that no stability guarantees are provided.
```

So treat everything below as a preview of where Kotlin's data modeling is heading. The design is in KEEP-0454 ("Experimental (phase I) in 2.5"), and the rules it sets will shape how you write Android models over the next few releases.

## Versions used

| Component | Version |
|---|---|
| Kotlin compiler (`kotlinc`) | 2.5.0 (`kotlin-compiler-2.5.0.zip` from the JetBrains/kotlin GitHub release) |
| JDK running the compiler and tests | OpenJDK 21.0.13 |
| R8 / D8 | 9.5.36 (Google Maven) |
| Compose compiler plugin | `kotlin-compose-compiler-plugin` 2.5.0 |
| Compose runtime (JVM artifact) | `runtime-desktop` 1.13.1 |
| kotlinx.serialization | 1.13.0 |
| Android framework jar for Parcelize | Robolectric `android-all` 17 |

I didn't build anything with Gradle or run it on a device or emulator. Every result below comes from command-line compiles, `javap`, and R8 runs on the JVM.

## From inline value classes to full value classes

Before 2.5.0, a Kotlin `value class` had to wrap exactly one property, and on the JVM it also needed `@JvmInline`. The compiler then erased the wrapper, so a `UserId(val raw: String)` became a plain `String` in the bytecode. That is why `Duration` and `UInt` cost nothing at runtime.

A full value class drops the one-property limit, but it isn't inlined. KEEP-0454 says MFVCs (multi-field value classes) "are **not** inlined by the Kotlin compiler", and that by default "an MFVC object is a reference-based box". What you get is a set of guarantees:

- It is shallowly immutable. Primary properties must be `val`, and nothing else can have a backing field.
- It has no identity. `===` and `synchronized` are compile errors.
- `equals`, `hashCode` and `toString` are generated and structural.
- It has no `copy()` or `componentN()`. Destructuring is name-based.

Here is everything the release notes show, compiled with `-Xfull-value-classes`:

```kotlin
// Main.kt — kotlinc 2.5.0 -Xfull-value-classes
value class Point(val x: Double, val y: Double) {
    val length: Double get() = kotlin.math.sqrt(x * x + y * y)
}

value class Rect(val from: Point, val to: Point) {
    init {
        require(from.x != to.x && from.y != to.y) { "This is a line!" }
    }
    val area: Double
        get() {
            val (x, y) = from                       // name-based
            (val otherX = x, val otherY = y) = to   // name-based with renaming
            return kotlin.math.abs(x - otherX) * kotlin.math.abs(y - otherY)
        }
}

sealed interface UserResponse
value class UserFound(val name: String) : UserResponse
value object UserUnknown : UserResponse

sealed value class OrderedInterval<T : Comparable<T>> protected constructor(start: T, end: T) {
    init { require(start <= end) { "start > end" } }
}
value class IntInterval(val start: Int, val end: Int) : OrderedInterval<Int>(start, end)

fun describe(r: UserResponse): String = when (r) {
    is UserFound -> "found ${r.name}"
    UserUnknown -> "unknown"
}

fun main() {
    val a = Point(3.0, 4.0)
    val b = Point(3.0, 4.0)
    println(a)
    println("a == b: ${a == b}, hash equal: ${a.hashCode() == b.hashCode()}, length=${a.length}")
    println(Rect(Point(0.0, 0.0), Point(2.0, 3.0)).area)
    println(describe(UserFound("kim")) + ", " + describe(UserUnknown))
    println(UserUnknown)
    println(IntInterval(1, 5))
    println(runCatching { IntInterval(5, 1) }.exceptionOrNull())
    println(runCatching { Rect(Point(0.0, 0.0), Point(0.0, 3.0)) }.exceptionOrNull()?.message)
}
```

```text
Point(x=3.0, y=4.0)
a == b: true, hash equal: true, length=5.0
6.0
found kim, unknown
UserUnknown
IntInterval(start=1, end=5)
java.lang.IllegalArgumentException: start > end
This is a line!
```

Two pieces are new. `value object` is a singleton without identity, a good fit for the "no data" cases of a sealed UI state. An abstract or sealed `value class` can't store state, but its `init` block runs for every subclass, so it can enforce an invariant once for the whole hierarchy.

## The rules, as compiler errors

I wrote a file that breaks each rule on purpose. The 2.5.0 compiler rejected all of them (output trimmed to the messages):

```text
error: value class cannot have properties with backing fields.
error: value class cannot have delegated properties.
error: final value class primary constructor must only have final read-only ('val') property parameters.
error: value class cannot be open.
error: value class cannot extend identity classes.
error: identity equality for arguments of types 'Point' and 'Point' is prohibited.
error: synchronizing on 'Point' is forbidden.
error: unresolved reference 'copy' on receiver of type 'Point'.
error: unresolved reference 'component1' on receiver of type 'Point'.
error: identity equality for arguments of types 'Any' and 'Point' is prohibited.
```

The delegated-property error, which is what `val label by lazy { ... }` triggers, is the one Android code will hit most often. A cached derived value needs a field, so a value class can't have one. If something is expensive to compute, compute it before you build the value, or keep it somewhere else.

`System.identityHashCode(point)` gets only a warning ("identity-sensitive operation on an instance of value type 'Point' may cause unexpected behavior or errors"). A generic helper gets past the checks completely. `fun <T> T.isReferenceEqualTo(o: T) = this === o` compiles, and with two equal `Point`s it printed `false`. That matches the KEEP's warning that two boxes of the same value can be told apart through `Any` or a type parameter.

## What it compiles to on Android

On a non-Valhalla target, `javap` shows an ordinary class:

```text
public final class Point {
  private final double x;
  private final double y;
  public Point(double, double);
  public final double getX();
  public final double getY();
  public final double getLength();
  public java.lang.String toString();
  public int hashCode();
  public boolean equals(java.lang.Object);
}
```

The class flags are `ACC_PUBLIC, ACC_FINAL, ACC_SUPER`, the same as any Kotlin class. D8 9.5.36 turned the output into DEX at `--min-api 23` without complaint. As far as ART can tell, a full value class is just a final class with structural `equals`. Each `Point(...)` is still a heap allocation. The JetBrains post says it directly: "Android is a special case, since optimization of value classes depends on R8."

For contrast, I compiled the same file in Valhalla mode. The blog post says to pass `-Xjvm-preview`, but kotlinc 2.5.0 rejected that flag as unsupported and asked for `-Xjvm-enable-preview` instead (plus `-jvm-target 28`). With those flags, `Point` came out as class-file version 72 with flags `ACC_PUBLIC, ACC_FINAL` and no `ACC_SUPER`. JEP 401 says identity classes set a new `ACC_IDENTITY` flag that supersedes the legacy `ACC_SUPER`, and value classes don't set it. None of this applies to Android. It just shows that the identity-free representation is a JVM feature, not something Kotlin does on its own.

## Equals has no identity shortcut, and R8 notices

Look at the generated `equals`. A data class's `equals` starts with `if (this === other) return true`. The value class version leaves that out, because identity has no meaning for it. It starts with `instanceof Point`. I wondered whether that difference matters to R8, so I tested it:

```kotlin
// R8Test2.kt — kotlinc 2.5.0 -Xfull-value-classes
value class VPoint(val x: Int, val y: Int)
data class DPoint(val x: Int, val y: Int)
class HPoint(val x: Int, val y: Int) {   // hand-written equals, no identity shortcut
    override fun equals(other: Any?): Boolean = other is HPoint && x == other.x && y == other.y
    override fun hashCode(): Int = 31 * x + y
}
class IPoint(val x: Int, val y: Int) {   // hand-written equals WITH identity shortcut
    override fun equals(other: Any?): Boolean =
        this === other || (other is IPoint && x == other.x && y == other.y)
    override fun hashCode(): Int = 31 * x + y
}

fun main(args: Array<String>) {
    val n = args.size
    println(VPoint(n, 1) == VPoint(n, 1))
    println(DPoint(n, 1) == DPoint(n, 1))
    println(HPoint(n, 1) == HPoint(n, 1))
    println(IPoint(n, 1) == IPoint(n, 1))
}
```

```bash
java -cp r8-9.5.36.jar com.android.tools.r8.R8 --release --classfile \
  --lib $JAVA_HOME --pg-conf rules2.pro --output r8out2.jar classes2.jar kotlin-stdlib.jar
# rules2.pro: -keep class R8Test2Kt { public static void main(java.lang.String[]); }
#             -dontobfuscate
#             -dontwarn org.jetbrains.annotations.**
```

I asked R8 for class-file output so I could read the result with `javap`. Here is `main`, condensed by hand from the `javap -c` listing:

```text
getstatic System.out; iconst_1; println(Z)          // VPoint: folded to true
new DPoint; ... new DPoint; ... DPoint.equals; println(Z)
getstatic System.out; iconst_1; println(Z)          // HPoint: folded to true
new IPoint; ... new IPoint; ... IPoint.equals; println(Z)
```

R8 removed both `VPoint` allocations and the class itself, and replaced the comparison with the constant `true`. It kept both allocations and the `equals` call for `DPoint`. The two hand-written classes show the reason: `HPoint` (no `===`) was folded and `IPoint` (with `===`) wasn't. R8 has no special support for value classes here. The generated `equals` just avoids an identity check, which in this case stopped R8 from optimizing. A DEX build (`--min-api 24`) gave the same picture: `VPoint` and `HPoint` were gone from the DEX string table, while `DPoint` and `IPoint` were still there.

Keep this result in proportion. It's one micro-example with one R8 version. When the objects were only read inside a function and never compared, R8 removed the data class allocations too. Don't take this as "value classes are faster on Android." It does show that the stricter semantics give the optimizer more room.

## Compose stability: the cross-module surprise

Section "MFVC and Compose" of KEEP-0454 argues that the Compose compiler could infer stability for value classes even across module boundaries, because their restrictions make it safe. I tested whether the 2.5.0 Compose plugin already does that. The model module was compiled **without** the Compose plugin, the way a plain `:core:model` module usually is:

```kotlin
// model/Model.kt — compiled with kotlinc 2.5.0 -Xfull-value-classes, no Compose plugin
package model

value class ExtPoint(val x: Float, val y: Float)
data class ExtDataPoint(val x: Float, val y: Float)
```

```kotlin
// Ui.kt — compiled with the Compose compiler plugin 2.5.0 and reportsDestination enabled
import androidx.compose.runtime.Composable
import kotlinx.collections.immutable.ImmutableList
import model.ExtDataPoint
import model.ExtPoint

value class Point(val x: Float, val y: Float)
data class DataPoint(val x: Float, val y: Float)
value class Tags(val items: List<String>)
value class SafeTags(val items: ImmutableList<String>)
value class Profile(val name: String, val avatar: Point)

@Composable fun ShowPoint(p: Point) {}
@Composable fun ShowDataPoint(p: DataPoint) {}
@Composable fun ShowTags(t: Tags) {}
@Composable fun ShowSafeTags(t: SafeTags) {}
@Composable fun ShowProfile(p: Profile) {}
@Composable fun ShowExtPoint(p: ExtPoint) {}
@Composable fun ShowExtDataPoint(p: ExtDataPoint) {}
```

The composables report said:

```text
restartable skippable fun ShowPoint(
  unused stable p: Point
)
restartable skippable fun ShowDataPoint(
  unused stable p: DataPoint
)
restartable skippable fun ShowTags(
  unused t: Tags
)
restartable skippable fun ShowSafeTags(
  unused stable t: SafeTags
)
restartable skippable fun ShowProfile(
  unused stable p: Profile
)
restartable skippable fun ShowExtPoint(
  unused stable p: ExtPoint
)
restartable skippable fun ShowExtDataPoint(
  unused unstable p: ExtDataPoint
)
```

Within the same module, value and data classes behave the same: `Point` and `DataPoint` are stable. `Tags` wraps a `List` and isn't (its class report says `Uncertain(List)`). Wrapping `ImmutableList` instead fixes it. Across modules, they differ. `ExtDataPoint` is **unstable**, because the Compose compiler distrusts classes from modules it didn't compile. `ExtPoint` is **stable**, and it needed no `@Immutable` and no stability configuration file.

Today, many apps keep domain models in a separate, Compose-free module and then add `@Immutable` annotations or a `stability_config.conf` to work around this. Value classes could fix this at the language level. Two caveats: I compiled against the JVM `runtime-desktop` artifact, not an Android build, and the KEEP describes this as a direction, not a promise.

## Serialization and Parcelize

kotlinx.serialization 1.13.0 handled a full value class like any other class:

```kotlin
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json

@Serializable @JvmInline
value class InlineUserId(val raw: String)   // inline value class (stable feature)

@Serializable
value class FullUserId(val raw: String)     // full value class with one property

@Serializable
data class Session(val a: InlineUserId, val b: FullUserId)

fun main() {
    println(Json.encodeToString(Session.serializer(), Session(InlineUserId("u1"), FullUserId("u1"))))
}
```

```text
{"a":"u1","b":{"raw":"u1"}}
```

That output contains a migration trap. With `-Xfull-value-classes` on, a one-property `value class` **without** `@JvmInline` is a full value class. It serializes as an object, not a bare string, and its JVM signatures change too (`getA-PFjh6xM()` for the inline property, plain `getB()` for the full one). The KEEP calls this Stage 0 → Stage 1 change ("inline → full") a breaking change. So don't delete `@JvmInline` from an existing ID type just because the flag is on. Kotlin 2.5.20 is set to add the `inline` modifier as a replacement for the annotation.

`@Parcelize value class Coord(val lat: Double, val lng: Double) : Parcelable` compiled against the Android 17 framework jar. The generated `writeToParcel` writes the two doubles. I didn't run a parcel round trip.

## Construction order: a classic Kotlin trap, fixed

KEEP-0454 moves the initialization of primary properties to *before* the `super()` call, to match Valhalla's rules. That has a visible effect when a sealed parent reads an abstract property during `init`:

```kotlin
sealed value class Shape {
    abstract val area: Double
    init {
        println("Shape.init sees area = $area")
        require(area > 0.0) { "area must be positive" }
    }
}

value class Square(val side: Double) : Shape() {
    override val area: Double get() = side * side
}

fun main() {
    println(runCatching { Square(2.0) })
}
```

```text
Shape.init sees area = 4.0
Success(Square(side=2.0))
```

I ran the same code with a plain `sealed class` and `class`. It printed `Shape.init sees area = 0.0` and then failed with `IllegalArgumentException`. That's the old "leaking this in the constructor" bug. In the value class bytecode, `putfield side` comes before `invokespecial Shape.<init>`. D8 accepted it, but I didn't run it on ART.

## Destructuring and the missing `copy()`

Name-based destructuring matters more than it looks:

```kotlin
value class Size(val width: Int, val height: Int) {
    // no copy(): write the "wither" you need by hand for now
    fun withWidth(width: Int) = Size(width, height)
}
data class DSize(val width: Int, val height: Int)

fun main() {
    val v = Size(width = 1080, height = 2400)
    val (height, width) = v          // matched by NAME for value classes
    println("value class: width=$width height=$height")

    val d = DSize(width = 1080, height = 2400)
    val (h, w) = d                   // matched by POSITION for data classes
    println("data class:  w=$w h=$h")

    println(v.withWidth(720))
}
```

```text
value class: width=1080 height=2400
data class:  w=2400 h=1080
Size(width=720, height=2400)
```

If you write the variables in the "wrong" order, a data class silently swaps them. A value class doesn't. The cost is that there's no `copy()`. That hurts in a typical `MutableStateFlow<UiState>` reducer, which looks like `_state.update { it.copy(loading = false) }`. JetBrains plans "copy properties" as an Alpha in Kotlin 2.6.0. Until then, write helpers by hand, or keep big UI-state classes as data classes.

## Trying it in an Android module

The flag goes in the usual place. I didn't test this in a real AGP project:

```kotlin
// build.gradle.kts (module) — not built for this article
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xfull-value-classes")
        // Optional: warn on == between unrelated data/value classes and enums
        freeCompilerArgs.add("-Xstrict-equality-for-structural-classes")
    }
}
```

The second flag goes well with value classes. With it on, `Point(1.0, 2.0) == DPoint(1.0, 2.0)` produced "comparison is always unsuccessful because 'Point' and 'DPoint' are incompatible types with structural equality."

## Trade-offs

- **Experimental/Alpha.** Expect source and binary changes. Don't put full value classes in a library's public API yet.
- **No runtime win guaranteed on Android.** Each instance is still an allocation. Any gain comes from R8's normal optimizations, and only when the code shape allows them.
- **No cached fields, no `by lazy`.** Expensive derived values need to live somewhere else.
- **No `copy()` until 2.6.0 (planned).** Large, often-updated UI state is still easier with data classes.
- **Inline → full is a breaking change.** It changes both serialized JSON and JVM signatures.
- **Identity can still leak through generics.** `===` in generic code compiles and can return `false` for equal values.

Good candidates now, in a test branch: small immutable domain values with more than one property, such as coordinates, money (amount and currency), date ranges, and IDs made of two parts. Also sealed result types (`value object` for the empty case), and especially models that live in a non-Compose module and show up as Compose parameters.

## Takeaways

- Kotlin 2.5.0 full value classes are immutable, identity-free classes with any number of properties. They're experimental, behind `-Xfull-value-classes`.
- On Android they compile to plain final classes. Valhalla doesn't apply, and JetBrains points to R8 for optimization.
- Their `equals` has no identity shortcut. In my R8 9.5.36 test, that let R8 fold away a comparison it kept for the equivalent data class.
- The Compose 2.5.0 compiler inferred a value class from a non-Compose module as stable, but the equivalent data class as unstable.
- Destructuring is by name, there's no `copy()`, and removing `@JvmInline` changes JSON and the ABI.

## References

- What's new in Kotlin 2.5.0 (released December 2, 2026): https://kotlinlang.org/docs/whatsnew25.html
- JetBrains Kotlin blog, "Value classes in Kotlin 2.5.0 and beyond": https://blog.jetbrains.com/kotlin/2026/11/value-classes-in-kotlin-2-5-0-and-beyond/
- KEEP-0454, Better Immutability in Kotlin: Multi-Field Value Classes: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md
- KEEP-0468, Explicit Inline Single-Field Value Classes on All Platforms: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0468-inline-value-classes.md
- KEEP-0456, More Specific `equals`: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0456-equals.md
- JEP 401, Value Objects (Preview): https://openjdk.org/jeps/401
- Kotlin compiler 2.5.0 on Maven Central: https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-compiler/2.5.0/
- R8 on Google Maven: https://dl.google.com/dl/android/maven2/com/android/tools/r8/maven-metadata.xml
