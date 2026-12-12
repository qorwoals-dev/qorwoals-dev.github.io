---
title: "Android에서 본 Kotlin 2.5 full value class: 무엇으로 컴파일되고, R8과 Compose는 어떻게 다루나"
tags: [android, kotlin, compose, r8]
english_post: /blog/kotlin-2-5-full-value-classes-android/
---

Kotlin 2.5.0이 2026년 12월 2일에 나왔다. 릴리스 노트는 대부분 안정화 소식이다. Kotlin/Wasm, 이름 기반 구조 분해(name-based destructuring), 사용하지 않은 반환값 검사기가 Stable이 됐다. 그 가운데 앱 개발자 눈에 띄는 새 기능이 하나 있는데, 아직 실험 단계인 **full value class**다. 이제 `value class`가 프로퍼티를 두 개 이상 가질 수 있다. 그래서 `value class Point(val x: Double, val y: Double)`가 컴파일된다.

이 기능을 다룬 글은 대부분 Project Valhalla 얘기다. Valhalla는 JVM 자체의 값 타입이고, JDK 28에서 preview로 들어온다. 하지만 Android는 HotSpot 위에서 돌지 않으니 Valhalla는 Android 앱과 상관이 없다. 이 글은 이 기능이 Android에서 무엇을 주는지 살펴본다. 예제는 모두 실제 2.5.0 컴파일러로 컴파일했고, 세 가지를 확인했다. 바이트코드가 어떻게 생겼는지, R8이 그것을 어떻게 처리하는지, Compose 컴파일러가 안정성(stability)을 어떻게 판단하는지다. 그중 하나는 예상 밖이었다. Compose 컴파일러는 다른 모듈의 value class를 stable로 보는데, data class는 그렇게 보지 않는다.

## 먼저 상태부터: 실험 기능이고, 아직 배포용이 아니다

"What's new in Kotlin 2.5.0" 페이지는 full value class를 "pre-stable features"로 분류하고 Experimental이라고 부른다. JetBrains 블로그 글 "Value classes in Kotlin 2.5.0 and beyond"는 Alpha라고 부르고, "not production-ready and breaking changes are expected"라고 적었다. 장난감 프로젝트에서 써 보고 "maybe wait a while before deploying them"이라고도 권한다. 컴파일러도 같은 입장이다. 플래그 없이 컴파일하면 이렇게 나온다.

```text
error: the feature "full value classes" is experimental and should be enabled explicitly. This can be done by supplying the compiler argument '-Xfull-value-classes', but note that no stability guarantees are provided.
```

그러니 아래 내용은 Kotlin 데이터 모델링이 어디로 가는지 미리 보는 것으로 받아들이면 된다. 설계는 KEEP-0454("Experimental (phase I) in 2.5")에 있다. 여기서 정한 규칙이 앞으로 몇 릴리스 동안 Android 모델 코드를 쓰는 방식을 바꿀 것이다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Kotlin compiler (`kotlinc`) | 2.5.0 (`kotlin-compiler-2.5.0.zip` from the JetBrains/kotlin GitHub release) |
| JDK running the compiler and tests | OpenJDK 21.0.13 |
| R8 / D8 | 9.5.36 (Google Maven) |
| Compose compiler plugin | `kotlin-compose-compiler-plugin` 2.5.0 |
| Compose runtime (JVM artifact) | `runtime-desktop` 1.13.1 |
| kotlinx.serialization | 1.13.0 |
| Android framework jar for Parcelize | Robolectric `android-all` 17 |

Gradle로 빌드하지 않았고, 기기나 에뮬레이터에서도 실행하지 않았다. 아래 결과는 모두 명령줄 컴파일, `javap`, JVM에서 실행한 R8로 얻었다.

## inline value class에서 full value class로

2.5.0 전까지 Kotlin `value class`는 프로퍼티를 정확히 하나만 감쌀 수 있었고, JVM에서는 `@JvmInline`도 붙여야 했다. 그러면 컴파일러가 래퍼를 지워서 `UserId(val raw: String)`는 바이트코드에서 그냥 `String`이 된다. `Duration`이나 `UInt`가 런타임 비용이 없는 이유가 이것이다.

full value class는 프로퍼티 한 개 제한을 없앤다. 대신 인라인되지 않는다. KEEP-0454는 MFVC(multi-field value class)가 "are **not** inlined by the Kotlin compiler"라고 적고, 기본적으로 "an MFVC object is a reference-based box"라고 한다. 대신 얻는 것은 다음과 같은 보장이다.

- 얕은 불변(shallow immutable)이다. 주 생성자 프로퍼티는 `val`이어야 하고, 그 밖의 프로퍼티는 backing field를 가질 수 없다.
- identity가 없다. `===`과 `synchronized`는 컴파일 오류다.
- `equals`, `hashCode`, `toString`이 구조적으로 생성된다.
- `copy()`와 `componentN()`이 없다. 구조 분해는 이름 기반이다.

릴리스 노트에 나온 예제를 모두 모아 `-Xfull-value-classes`로 컴파일했다.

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

새로 생긴 것이 두 가지다. `value object`는 identity가 없는 싱글턴이라 sealed UI 상태의 "데이터 없음" 경우에 잘 맞는다. abstract나 sealed `value class`는 상태를 저장할 수 없지만, `init` 블록이 모든 하위 클래스를 만들 때 실행된다. 그래서 계층 전체의 불변식을 한곳에서 강제할 수 있다.

## 컴파일 오류로 보는 규칙

규칙을 일부러 하나씩 어기는 파일을 만들었다. 2.5.0 컴파일러는 모두 거부했다(메시지만 남기고 줄였다).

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

Android 코드에서 가장 자주 만날 오류는 위임 프로퍼티 오류다. `val label by lazy { ... }`를 쓰면 바로 이 오류가 난다. 파생값을 캐시하려면 필드가 필요한데, value class에는 둘 수 없다. 계산이 무거운 값은 value를 만들기 전에 계산하거나 다른 곳에 보관해야 한다.

`System.identityHashCode(point)`는 경고만 받는다("identity-sensitive operation on an instance of value type 'Point' may cause unexpected behavior or errors"). 제네릭 헬퍼는 검사를 완전히 피해 간다. `fun <T> T.isReferenceEqualTo(o: T) = this === o`는 컴파일되고, 같은 값의 `Point` 두 개를 넣으니 `false`가 나왔다. KEEP이 경고한 대로, 같은 값의 박스 두 개를 `Any`나 타입 파라미터를 거치면 구별할 수 있다.

## Android에서는 무엇으로 컴파일되나

Valhalla가 아닌 타깃에서 `javap`로 보면 평범한 클래스다.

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

클래스 플래그는 `ACC_PUBLIC, ACC_FINAL, ACC_SUPER`로, 다른 Kotlin 클래스와 같다. D8 9.5.36은 이 결과를 `--min-api 23`으로 아무 문제 없이 DEX로 바꿨다. ART 입장에서 full value class는 구조적 `equals`를 가진 final 클래스일 뿐이다. `Point(...)`를 호출할 때마다 여전히 힙 할당이 일어난다. JetBrains 블로그도 분명히 말한다. "Android is a special case, since optimization of value classes depends on R8."

비교를 위해 같은 파일을 Valhalla 모드로도 컴파일했다. 블로그 글은 `-Xjvm-preview`를 넘기라고 하지만, kotlinc 2.5.0은 이 플래그를 지원하지 않는다며 거부했고 대신 `-Xjvm-enable-preview`(그리고 `-jvm-target 28`)를 요구했다. 이 플래그로 컴파일하니 `Point`는 class 파일 버전 72에 플래그는 `ACC_PUBLIC, ACC_FINAL`이었고 `ACC_SUPER`가 없었다. JEP 401에 따르면 identity 클래스는 레거시 `ACC_SUPER`를 대체하는 새 `ACC_IDENTITY` 플래그를 설정하고, value class는 설정하지 않는다. Android에는 해당 없는 얘기다. identity 없는 표현은 Kotlin이 혼자 만드는 게 아니라 JVM 기능이라는 점을 보여 줄 뿐이다.

## equals에 identity 지름길이 없고, R8이 이를 알아챈다

생성된 `equals`를 보자. data class의 `equals`는 `if (this === other) return true`로 시작한다. value class 버전에는 이 줄이 없다. identity가 의미 없기 때문이다. 바로 `instanceof Point`로 시작한다. 이 차이가 R8에 영향을 주는지 궁금해서 실험했다.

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

`javap`로 결과를 읽으려고 R8에 class 파일 출력을 요청했다. 아래는 `main`의 `javap -c` 출력을 손으로 요약한 것이다.

```text
getstatic System.out; iconst_1; println(Z)          // VPoint: folded to true
new DPoint; ... new DPoint; ... DPoint.equals; println(Z)
getstatic System.out; iconst_1; println(Z)          // HPoint: folded to true
new IPoint; ... new IPoint; ... IPoint.equals; println(Z)
```

R8은 `VPoint` 할당 두 개와 클래스 자체를 지우고, 비교를 상수 `true`로 바꿨다. `DPoint`는 할당 두 개와 `equals` 호출이 그대로 남았다. 직접 작성한 두 클래스가 이유를 보여 준다. `===`이 없는 `HPoint`는 접혔고, `===`이 있는 `IPoint`는 접히지 않았다. 여기서 R8이 value class를 특별히 지원하는 것은 아니다. 생성된 `equals`가 identity 검사를 하지 않을 뿐인데, 이 경우에는 그 검사가 R8의 최적화를 막고 있었다. DEX 빌드(`--min-api 24`)에서도 결과가 같았다. `VPoint`와 `HPoint`는 DEX 문자열 테이블에서 사라졌고, `DPoint`와 `IPoint`는 남아 있었다.

이 결과를 부풀리면 안 된다. R8 버전 하나로 돌린 마이크로 예제 하나다. 객체를 함수 안에서 읽기만 하고 비교하지 않으면 R8은 data class 할당도 지웠다. 이것을 "Android에서 value class가 더 빠르다"로 받아들이지 말자. 의미가 더 엄격하면 최적화기가 움직일 여지가 커진다는 것을 보여 주는 정도다.

## Compose 안정성: 모듈 경계에서의 반전

KEEP-0454의 "MFVC and Compose" 절은 value class의 제약 덕분에 Compose 컴파일러가 모듈 경계를 넘어서도 안정성을 추론할 수 있다고 주장한다. 2.5.0 Compose 플러그인이 이미 그렇게 하는지 확인했다. model 모듈은 흔한 `:core:model` 모듈처럼 Compose 플러그인 **없이** 컴파일했다.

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

composables 리포트는 이렇게 나왔다.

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

같은 모듈 안에서는 value class와 data class가 똑같이 동작한다. `Point`와 `DataPoint`는 stable이다. `List`를 감싼 `Tags`는 stable이 아니다(클래스 리포트에 `Uncertain(List)`로 나온다). `ImmutableList`로 바꾸면 해결된다. 모듈을 넘어가면 달라진다. Compose 컴파일러는 자기가 컴파일하지 않은 모듈의 클래스를 믿지 않기 때문에 `ExtDataPoint`는 **unstable**이다. 반면 `ExtPoint`는 **stable**이다. `@Immutable`도, stability 설정 파일도 필요 없었다.

지금 많은 앱이 도메인 모델을 Compose와 무관한 별도 모듈에 두고, 이 문제를 피하려고 `@Immutable` 어노테이션이나 `stability_config.conf`를 덧붙인다. value class는 이 문제를 언어 차원에서 풀 수 있다. 단서가 두 가지 있다. 나는 Android 빌드가 아니라 JVM용 `runtime-desktop` 아티팩트를 대상으로 컴파일했다. 그리고 KEEP은 이것을 약속이 아니라 방향으로 설명한다.

## 직렬화와 Parcelize

kotlinx.serialization 1.13.0은 full value class를 다른 클래스와 똑같이 처리했다.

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

이 출력에 마이그레이션 함정이 들어 있다. `-Xfull-value-classes`를 켜면 `@JvmInline`이 **없는** 프로퍼티 한 개짜리 `value class`는 full value class가 된다. 그러면 문자열 하나가 아니라 객체로 직렬화되고, JVM 시그니처도 달라진다(inline 프로퍼티는 `getA-PFjh6xM()`, full 쪽은 그냥 `getB()`). KEEP은 이 Stage 0 → Stage 1 변경("inline → full")을 호환성을 깨는 변경으로 본다. 그러니 플래그를 켰다고 기존 ID 타입에서 `@JvmInline`을 지우면 안 된다. Kotlin 2.5.20에서는 이 어노테이션 대신 쓸 `inline` 수정자가 추가될 예정이다.

`@Parcelize value class Coord(val lat: Double, val lng: Double) : Parcelable`은 Android 17 프레임워크 jar를 대상으로 컴파일됐다. 생성된 `writeToParcel`은 double 두 개를 쓴다. parcel 왕복은 실행해 보지 않았다.

## 생성 순서: 오래된 Kotlin 함정이 사라지다

KEEP-0454는 Valhalla 규칙에 맞춰 주 생성자 프로퍼티 초기화를 `super()` 호출 *앞으로* 옮긴다. sealed 부모가 `init`에서 abstract 프로퍼티를 읽으면 그 차이가 드러난다.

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

같은 코드를 평범한 `sealed class`와 `class`로 바꿔 실행했더니 `Shape.init sees area = 0.0`이 출력되고 `IllegalArgumentException`으로 실패했다. "생성자에서 this가 새는" 오래된 버그다. value class 바이트코드에서는 `putfield side`가 `invokespecial Shape.<init>`보다 먼저 나온다. D8은 이 코드를 받아들였지만, ART에서 실행해 보지는 않았다.

## 구조 분해와 사라진 `copy()`

이름 기반 구조 분해는 보기보다 중요하다.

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

변수를 "잘못된" 순서로 쓰면 data class는 조용히 값을 뒤바꾼다. value class는 그러지 않는다. 대가는 `copy()`가 없다는 것이다. `_state.update { it.copy(loading = false) }` 같은 전형적인 `MutableStateFlow<UiState>` reducer에서 이것이 아프다. JetBrains는 Kotlin 2.6.0에서 "copy properties"를 Alpha로 낼 계획이다. 그전까지는 헬퍼를 직접 쓰거나, 큰 UI 상태 클래스는 data class로 두자.

## Android 모듈에서 켜 보기

플래그는 평소 위치에 넣는다. 실제 AGP 프로젝트에서는 시험하지 않았다.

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

두 번째 플래그는 value class와 잘 어울린다. 이것을 켜니 `Point(1.0, 2.0) == DPoint(1.0, 2.0)`에 대해 "comparison is always unsuccessful because 'Point' and 'DPoint' are incompatible types with structural equality."라는 경고가 나왔다.

## 트레이드오프

- **Experimental/Alpha.** 소스와 바이너리 변경을 예상해야 한다. 아직 라이브러리 공개 API에 full value class를 넣지 말자.
- **Android에서 런타임 이득이 보장되지 않는다.** 인스턴스마다 여전히 할당이 일어난다. 이득이 있다면 R8의 일반 최적화에서 오고, 그것도 코드 모양이 허락할 때만이다.
- **캐시 필드도, `by lazy`도 없다.** 계산이 무거운 파생값은 다른 곳에 둬야 한다.
- **2.6.0(예정) 전까지 `copy()`가 없다.** 크고 자주 갱신되는 UI 상태는 여전히 data class가 편하다.
- **inline → full은 호환성을 깨는 변경이다.** 직렬화된 JSON과 JVM 시그니처가 모두 바뀐다.
- **identity가 제네릭으로 새어 나갈 수 있다.** 제네릭 코드의 `===`은 컴파일되고, 같은 값에 `false`를 돌려줄 수 있다.

지금 테스트 브랜치에서 써 볼 만한 후보는 프로퍼티가 둘 이상인 작은 불변 도메인 값이다. 좌표, 금액(액수와 통화), 날짜 범위, 두 부분으로 된 ID 같은 것들이다. sealed 결과 타입(빈 경우는 `value object`)도 좋고, 무엇보다 Compose와 무관한 모듈에 있으면서 Compose 파라미터로 쓰이는 모델이 좋다.

## 정리

- Kotlin 2.5.0 full value class는 프로퍼티 개수 제한이 없는, identity 없는 불변 클래스다. 실험 기능이라 `-Xfull-value-classes`를 켜야 한다.
- Android에서는 평범한 final 클래스로 컴파일된다. Valhalla는 해당 없고, JetBrains는 최적화를 R8에 맡긴다.
- `equals`에 identity 지름길이 없다. R8 9.5.36 실험에서는 그 덕분에 R8이 같은 모양의 data class라면 남겨 두었을 비교를 접어 없앴다.
- Compose 2.5.0 컴파일러는 Compose와 무관한 모듈의 value class를 stable로 추론했고, 같은 모양의 data class는 unstable로 봤다.
- 구조 분해는 이름 기반이고, `copy()`가 없으며, `@JvmInline`을 지우면 JSON과 ABI가 바뀐다.

## References

- What's new in Kotlin 2.5.0 (released December 2, 2026): https://kotlinlang.org/docs/whatsnew25.html
- JetBrains Kotlin blog, "Value classes in Kotlin 2.5.0 and beyond": https://blog.jetbrains.com/kotlin/2026/11/value-classes-in-kotlin-2-5-0-and-beyond/
- KEEP-0454, Better Immutability in Kotlin: Multi-Field Value Classes: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0454-better-immutability-value-classes-MFVC.md
- KEEP-0468, Explicit Inline Single-Field Value Classes on All Platforms: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0468-inline-value-classes.md
- KEEP-0456, More Specific `equals`: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0456-equals.md
- JEP 401, Value Objects (Preview): https://openjdk.org/jeps/401
- Kotlin compiler 2.5.0 on Maven Central: https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-compiler/2.5.0/
- R8 on Google Maven: https://dl.google.com/dl/android/maven2/com/android/tools/r8/maven-metadata.xml
