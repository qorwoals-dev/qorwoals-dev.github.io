---
title: "Android에서 본 Kotlin 2.5 미사용 반환값 검사기: 무엇을 잡고, 무엇을 놓치고, 어떻게 더 강하게 쓰나"
tags: [android, kotlin, static-analysis, gradle]
english_post: /blog/kotlin-2-5-unused-return-value-checker-android/
---

컴파일도 잘 되고 크래시도 안 나는 Kotlin 버그가 있다. `state.copy(isLoading = true)`를 써 놓고 결과를 대입하는 걸 잊는다. `query.trim()`이 문자열을 제자리에서 바꾼다고 착각한다. `list.sortedBy { ... }`를 호출해 놓고 정렬 안 된 원래 리스트를 계속 쓴다. 아무것도 실패하지 않는다. 화면에 엉뚱한 게 보일 뿐이고, 원인을 찾느라 오후가 날아간다.

2026년 12월 2일에 나온 Kotlin 2.5.0은 **미사용 반환값 검사기(unused return value checker)**를 Stable로 올리고 기본으로 켠다. 이 글은 이 기능을 Android 앱 입장에서 본다. 설정 없이 위 실수 중 무엇을 잡는가? 무엇을 놓치고, 왜 놓치는가? 멀티 모듈 Gradle 빌드에서는 어떻게 더 잘 쓸 수 있나? 예제는 모두 실제 2.5.0 컴파일러로 돌렸고, 아래 진단 메시지는 그 실행 결과를 그대로 옮긴 것이다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| Kotlin compiler (`kotlinc`) | 2.5.0 (`kotlin-compiler-2.5.0.zip` from the JetBrains/kotlin GitHub release) |
| Kotlin Gradle plugin | 2.5.0 (`kotlin("jvm")`), on Gradle 9.9.4 |
| JDK | OpenJDK 21.0.13 |
| kotlinx.coroutines | `kotlinx-coroutines-core-jvm` 1.11.0 |
| androidx.annotation | `annotation-jvm` 1.11.0 |
| Error Prone annotations | 2.53.0 |
| Guava | 33.8.0-jre |

AGP로 Android 앱 모듈을 빌드하지는 않았고, 기기에서 실행하지도 않았다. 아래 컴파일러 검사는 Kotlin 프론트엔드에서 돌기 때문에 Android 코드든 JVM 코드든 똑같다. AGP에 따라 달라지는 부분은 따로 밝혔다.

## 배경: 실험 기능에서 기본값으로

이 검사기는 Kotlin 2.3.0에서 Experimental로 처음 들어왔고, `-Xreturn-value-checker=check`로 켜야 했다. 설계는 KEEP-0412에 있다. KEEP은 이런 주장으로 시작한다. 대부분의 코드에서 `Unit`이 아닌 값을 반환하는 함수는 호출자가 그 결과를 쓰기를 기대한다. 결과를 버려도 되는 함수는 "about 15% of all functions"에 불과하다는 것이다. 그래서 장기 목표는 Swift처럼 기본값을 뒤집는 것이다. 무시해도 된다고 표시하지 않은 함수라면, `Unit`이 아닌 결과는 반드시 써야 한다.

생태계 전체가 한 번에 바뀔 수는 없으니 KEEP은 세 가지 모드를 정의한다. Kotlin 2.5.0은 그중 가운데 모드를 기본값으로 삼는다.

- **`check`** (2.5.0 기본값): 호출한 함수가 must-use로 *표시돼* 있을 때만 경고한다. Kotlin 표준 라이브러리 대부분과, 옵트인한 라이브러리나 파일이 여기에 해당한다.
- **`full`**: *내* 모듈의 모든 함수도 must-use로 취급하고, 이를 컴파일된 메타데이터에 기록한다. 그래서 이 모듈을 쓰는 하위 모듈에서도 경고가 나온다.
- **`disable`**: 끈다.

값을 저장하거나, return/throw하거나, 인자로 넘기거나, 그 값에 대고 무언가를 호출하거나, 조건으로 쓰거나, 람다의 마지막 식으로 두면 "사용한" 것으로 본다. `Unit`, `Nothing`, `Nothing?` 타입 결과는 대상이 아니고, `++`/`--`나 `ok || return` 같은 단축 표현도 대상이 아니다.

Android에서 중요한 함정이 하나 있다. 기본 동작은 컴파일러 버전만이 아니라 **언어 버전**에 따라 정해진다. 컴파일러 도움말에는 `default` 모드가 "based on the current language version: Since Kotlin 2.5, checker is enabled by default."라고 나온다. 같은 파일을 `-language-version 2.4 -api-version 2.4`로 컴파일해 보니 경고가 하나도 나오지 않았다. 여기에 `-Xreturn-value-checker=check`를 더하니 경고가 다시 나왔다. 빌드에서 `languageVersion`을 예전 버전으로 고정해 두었다면, 직접 켜지 않는 한 검사기가 돌지 않는다.

## ViewModel에서 `check` 모드가 잡는 것

수상한 줄이 여섯 개 있는 ViewModel 모양의 클래스다. 실제 kotlinx.coroutines jar를 클래스패스에 두고, 아무 플래그 없이 컴파일했다.

```kotlin
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.onEach
import kotlinx.coroutines.flow.update

data class FeedState(val isLoading: Boolean = false, val items: List<String> = emptyList())

class FeedViewModel(private val scope: CoroutineScope) {
    private val _state = MutableStateFlow(FeedState())
    val state: StateFlow<FeedState> = _state

    fun onRefresh(raw: List<String>, query: String) {
        _state.value.copy(isLoading = true)          // bug: forgot `_state.value =`
        query.trim()                                  // bug: String is immutable
        raw.filter { it.contains(query) }             // bug: filtered list dropped
        raw.sortedBy { it.length }                    // bug: sortedBy returns a new list
        state.onEach { println(it) }                  // bug: forgot .launchIn(scope)
        _state.update { it.copy(isLoading = false) }  // fine: update returns Unit
        mutableListOf<String>().add("x")              // fine: add is @IgnorableReturnValue
    }
}
```

```text
$ kotlinc -cp kotlinx-coroutines-core-jvm-1.11.0.jar FeedViewModel.kt -d out
FeedViewModel.kt:15:15: warning: unused return value of 'trim'.
        query.trim()                                  // bug: String is immutable
              ^^^^
FeedViewModel.kt:16:13: warning: unused return value of 'filter'.
        raw.filter { it.contains(query) }             // bug: filtered list dropped
            ^^^^^^
FeedViewModel.kt:17:13: warning: unused return value of 'sortedBy'.
        raw.sortedBy { it.length }                    // bug: sortedBy returns a new list
            ^^^^^^^^
```

표준 라이브러리 실수 세 개는 설정 없이 잡힌다. `MutableList.add`는 표준 라이브러리가 무시해도 되는 함수로 표시해 두었기 때문에 조용하다.

버그 두 개는 그냥 통과한다.

1. **버려진 `copy()`.** `FeedState`는 내가 만든 data class이고, `check` 모드에서 내 코드는 표시되어 있지 않다. 그러니 자동 생성된 `copy`도 표시되지 않는다. Compose나 MVI 코드베이스에서 아마 가장 흔한 상태 버그일 것이다.
2. **수집되지 않는 flow.** `state.onEach { ... }`는 cold flow를 만들고 그대로 버린다. kotlinx.coroutines 1.11.0으로 돌려 보니, 시도한 코루틴 호출 중 어느 것도 경고를 내지 않았다. 별도 파일에서 `map`, `async`, `tryEmit`도 시도해 봤다. 이 라이브러리는 아직 API를 must-use로 표시하지 않았으니 검사기가 판단할 근거가 없다.

KEEP은 이를 생태계 전체의 마이그레이션이라고 부른다. 라이브러리마다 먼저 옵트인해야 그 호출자가 경고를 받는다. kotlinx.coroutines와 AndroidX가 옵트인하기 전까지, Android 프로젝트에서 `check` 모드가 지켜 주는 것은 주로 표준 라이브러리 호출이다.

## `full` 모드: 내 코드도 must-use로

같은 파일을 `-Xreturn-value-checker=full`로 컴파일하면 빠졌던 경고가 추가된다.

```text
$ kotlinc -Xreturn-value-checker=full -cp kotlinx-coroutines-core-jvm-1.11.0.jar FeedViewModel.kt -d out
FeedViewModel.kt:14:22: warning: unused return value of 'copy'.
        _state.value.copy(isLoading = true)          // bug: forgot `_state.value =`
                     ^^^^
```

(앞서 본 표준 라이브러리 경고 세 개도 함께 나오지만 여기서는 생략했다.)

`full` 모드는 다른 모듈이 보는 것도 바꾼다. 모듈화된 Android 앱에서 쓸모 있는 이유가 이것이다. KEEP은 컴파일러가 "sets the metadata flag for all declarations"라고 적고 있다. 그래서 `full` 모드로 빌드한 `:core:data` 모듈은 must-use 정보를 의존하는 모든 기능 모듈로 전달한다. 그 기능 모듈들이 아직 기본 `check` 모드여도 마찬가지다. 따로 두 번 컴파일해서 확인했다.

```kotlin
// :core:data — compiled with -Xreturn-value-checker=full (and, in a second run, check)
package core.data

data class Draft(val title: String, val body: String = "")

class DraftStore {
    private val drafts = mutableMapOf<Long, Draft>()

    fun put(id: Long, draft: Draft): Draft? = drafts.put(id, draft)
    fun normalize(draft: Draft): Draft = draft.copy(title = draft.title.trim())
}
```

```kotlin
// :feature:editor — compiled in the default check mode against :core:data's classes
package feature.editor

import core.data.Draft
import core.data.DraftStore

fun onTitleChanged(store: DraftStore, draft: Draft) {
    store.normalize(draft)        // forgot to use the normalized copy
    draft.copy(title = "x")       // same mistake, data-class copy
    store.put(1L, draft)          // returns the previous value
}
```

`:core:data`를 `check` 모드로 빌드했을 때는 기능 모듈이 경고 없이 컴파일됐다. `full` 모드로 빌드하자 기능 모듈에서 다음 경고가 나왔다.

```text
Feature.kt:8:11: warning: unused return value of 'normalize'.
Feature.kt:9:11: warning: unused return value of 'copy'.
Feature.kt:10:11: warning: unused return value of 'put'.
```

(소스 줄을 다시 보여 주는 부분은 지웠다.) 세 번째 경고가 비용을 보여 준다. `put`은 이전 값을 반환하는데, 호출자는 대개 그 값이 필요 없다. 모듈을 `full`로 바꾼다면, 표준 라이브러리가 `MutableList.add`에 하듯 이런 함수에 `@IgnorableReturnValue`를 붙여야 한다. KEEP이 라이브러리 작성자에게 옵트인 전에 해 달라고 요청하는 검토 작업이 바로 이것이다.

## 어노테이션으로 조금씩 옵트인하기

모듈 전체를 바꾸기 부담스럽다면 `@MustUseReturnValues`로 클래스나 파일 하나만 표시하고, `@IgnorableReturnValue`로 함수 하나씩 예외로 둘 수 있다. 둘 다 `kotlin` 패키지에 있어서 2.5.0에서는 import도 옵트인도 필요 없다. 시작하기 좋은 곳은 리포지토리 인터페이스다. 여기서 `Result`를 무시하면 실패를 조용히 무시하는 셈이기 때문이다.

```kotlin
@MustUseReturnValues
interface ProfileRepository {
    suspend fun save(name: String): Result<Unit>
    fun cacheKey(id: Long): String

    @IgnorableReturnValue
    fun prefetch(id: Long): Boolean
}

class FakeProfileRepository : ProfileRepository {
    override suspend fun save(name: String): Result<Unit> = Result.success(Unit)
    override fun cacheKey(id: Long): String = "profile:$id"
    override fun prefetch(id: Long): Boolean = true
}

suspend fun onSaveClicked(repo: ProfileRepository, name: String) {
    repo.save(name)                         // Result<Unit> silently dropped
    repo.prefetch(42)                       // explicitly ignorable
    runCatching { name.toInt() }            // stdlib
    val _ = repo.cacheKey(42)               // explicit discard
    repo.save(name).onFailure { println(it) } // used as receiver
    FakeProfileRepository().cacheKey(1)     // inherited from the interface
}
```

```text
Repo.kt:17:10: warning: unused return value of 'save'.
Repo.kt:19:5: warning: unused return value of 'runCatching'.
Repo.kt:22:29: warning: unused return value of 'cacheKey'.
```

눈여겨볼 점이 네 가지 있다.

- `Result<Unit>`은 `Unit`이 아니므로 버리면 경고가 나온다. 리포지토리 호출에서 딱 원하는 동작이다.
- `suspend` 함수도 일반 함수와 똑같이 동작한다.
- `FakeProfileRepository`에는 어노테이션이 없지만, 오버라이드한 함수가 인터페이스에서 must-use 상태를 **상속**한다. KEEP의 규칙은 무시 가능 여부가 "is copied from the base class/interface by default"라는 것이다. 또 명시적으로 무시 가능한 함수를 must-use 함수로 오버라이드할 수는 없다고 한다. 반대는 허용된다. must-use 범위 안에서 오버라이드에 `@IgnorableReturnValue`를 붙일 수 있다.
- `val _ = ...`는 일부러 값을 버리는 표준 방법이다. 그 호출 지점 하나에서만 경고를 막고, 코드 리뷰에서 의도가 드러난다.

## Java 상호 운용: Error Prone은 되고, `androidx.annotation.CheckResult`는 안 된다

Android 코드베이스 상당수에는 아직 Java 코드가 있고, Guava에 의존하는 곳도 많다. 검사기는 Java 어노테이션 다섯 개를 `@MustUseReturnValues`와 같게 취급한다. Error Prone, FindBugs, JetBrains, Spring, jOOQ의 `CheckReturnValue`다. Error Prone의 `@CanIgnoreReturnValue`는 `@IgnorableReturnValue`로 취급한다. AndroidX의 `@CheckResult`는 목록에 없고, 컴파일러로 확인해도 그렇다.

```java
// LegacyPrefs.java
package legacy;

import com.google.errorprone.annotations.CanIgnoreReturnValue;
import com.google.errorprone.annotations.CheckReturnValue;

@CheckReturnValue
public class LegacyPrefs {
    public String read(String key) { return ""; }

    @CanIgnoreReturnValue
    public boolean write(String key, String value) { return true; }
}
```

```java
// LegacyFormatter.java
package legacy;

import androidx.annotation.CheckResult;

public class LegacyFormatter {
    @CheckResult
    public String format(String s) { return s.trim(); }
}
```

```kotlin
import com.google.common.collect.ImmutableList
import legacy.LegacyFormatter
import legacy.LegacyPrefs

fun interop(prefs: LegacyPrefs, formatter: LegacyFormatter, tags: ImmutableList<String>) {
    prefs.read("token")          // Error Prone @CheckReturnValue on the class
    prefs.write("token", "abc")  // Error Prone @CanIgnoreReturnValue
    formatter.format(" hi ")     // androidx.annotation.CheckResult
    tags.reverse()               // Guava
}
```

```text
Interop.kt:6:11: warning: unused return value of 'read'.
Interop.kt:9:10: warning: unused return value of 'reverse'.
```

Java 파일을 Kotlin 파일과 함께 컴파일하든, `javac`로 미리 클래스 파일로 컴파일해 두든 결과는 같았다. Guava의 `reverse()`가 잡히는 이유는 `com.google.common.collect` 패키지에 Error Prone `@CheckReturnValue`가 패키지 단위로 붙어 있기 때문이다(`package-info.class`로 확인했다). `formatter.format(...)`은 잡히지 않는다.

그래서 `@CheckResult` 검사는 여전히 **Android Lint**의 몫이다. Lint 문서는 이 어노테이션을 "a method's result or return value is actually used"인지 확인하는 수단으로 설명한다. 두 도구는 서로를 보완한다. Lint는 AndroidX 어노테이션을 알고, 컴파일러는 Kotlin 어노테이션과 메타데이터를 안다. Kotlin 호출자와 Lint 양쪽에서 검사받아야 하는 Java 코드를 직접 관리한다면, KEEP의 목록으로 볼 때 Kotlin 컴파일러가 존중하는 어노테이션은 Error Prone의 `@CheckReturnValue`다. Lint도 Error Prone 어노테이션을 읽는지는 시험해 보지 않았다.

## Gradle 설정

Kotlin 2.5.0은 Gradle DSL 프로퍼티 두 개를 추가했다. 문서에서는 `ExperimentalKotlinGradlePluginApi` 옵트인과 함께 쓰는 예를 보여 준다.

```kotlin
// build.gradle.kts of a module — Kotlin Gradle plugin 2.5.0
import org.jetbrains.kotlin.gradle.ExperimentalKotlinGradlePluginApi
import org.jetbrains.kotlin.gradle.dsl.ReturnValueCheckerMode

@OptIn(ExperimentalKotlinGradlePluginApi::class)
kotlin {
    returnValueCheckerMode = ReturnValueCheckerMode.Full
    returnValueCheckerModeForTests = ReturnValueCheckerMode.Disabled
}
```

이 블록을 그대로 Gradle 9.9.4 위의 `kotlin("jvm")` 2.5.0 프로젝트에서 확인했다. `compileKotlin`은 버려진 `copy()`를 보고했고(`w: ...Main.kt:2:28 Unused return value of 'copy'.`), `compileTestKotlin`은 같은 코드에 아무것도 보고하지 않았다. `returnValueCheckerModeForTests`를 설정하지 않으면 `returnValueCheckerMode` 값을 따른다.

AGP를 돌리지 않고 Android 모듈에 대해 확인할 수 있었던 것은 다음과 같다.

- 두 프로퍼티는 KGP의 `KotlinBaseExtension`에 선언되어 있고, `KotlinAndroidExtension`이 그 인터페이스를 상속한다. 그래서 Android 모듈의 `kotlin {}` 확장에서도 이 블록이 타입 검사를 통과한다.
- KGP 2.5.0에는 어떤 컴파일을 "main"으로 볼지 정하는 Android 전용 헬퍼(`isMainAndroidCompilation`)가 들어 있다. AGP 9 built-in Kotlin의 변형(유닛 테스트, 계측 테스트, test fixtures)이 여기에 어떻게 대응되는지는 확인하지 못했으니, 각자 빌드의 태스크 출력을 확인하자.

**KGP 버전을 확인하자.** AGP 문서에 따르면 built-in Kotlin을 쓰면서 KGP 버전을 선언하지 않으면 AGP 9.0~9.5는 KGP **2.2.10**을, AGP 9.6(현재 alpha)은 2.4.20을 쓴다. 어느 쪽이든 검사기가 기본으로 켜지지 않는다. `org.jetbrains.kotlin.plugin.compose` 같은 다른 Kotlin Gradle 플러그인을 2.5.0으로 선언하면 KGP가 그 버전으로 맞춰진다. buildscript 클래스패스에 `kotlin-gradle-plugin:2.5.0`을 추가해도 된다.

다른 경고는 그대로 두고 이 경고에서만 CI를 실패시키려면, 이 진단 하나만 에러로 올리면 된다. `-Xrender-internal-diagnostic-names`로 보면 이름은 `RETURN_VALUE_NOT_USED`다.

```kotlin
kotlin {
    compilerOptions {
        freeCompilerArgs.add("-Xwarning-level=RETURN_VALUE_NOT_USED:error")
    }
}
```

이 설정을 추가하자 Gradle 빌드가 `e: ...Main.kt:2:28 Unused return value of 'copy'.`로 실패했다.

## 트레이드오프와 한계

- **효과는 라이브러리에 달려 있다.** `check` 모드에서는 옵트인한 코드에 대해서만 경고가 나온다. 내 테스트에서 kotlinx.coroutines 1.11.0과 `@CheckResult`가 붙은 AndroidX 스타일 API는 경고를 하나도 내지 않았다.
- **`full` 모드는 검토 작업을 뜻한다.** 위의 `put`처럼 호출자가 대개 결과를 무시하는 함수는 호출 지점마다 경고가 나기 시작한다. `val _ =`를 여기저기 뿌리지 말고 그런 함수에 `@IgnorableReturnValue`를 붙이자.
- **언어 버전이 중요하다.** `languageVersion`을 2.5 미만으로 고정했다면 검사기가 기본으로 꺼져 있다.
- **기본은 경고다.** 이미 경고를 무시하는 프로젝트라면, `RETURN_VALUE_NOT_USED`를 에러로 올리기 전에는 달라지는 게 없다.
- **고차 함수 지원은 부분적이다.** 문서는 `let` 같은 함수를 위한 `returnsResultOf()` contract를 설명한다. contract는 아직 Experimental이고, 문서는 이 contract가 2.4.0 이하 컴파일러가 읽지 못하는 바이너리를 만든다고 경고한다. 이 부분은 시험해 보지 않았다.

## 정리

- Kotlin 2.5.0은 미사용 반환값 검사기를 `check` 모드로 켠다. `trim()`, `filter`, `sortedBy`처럼 버려진 표준 라이브러리 결과를 설정 없이 잡는다.
- Android에서는 흔한 버그 두 개를 기본으로 놓친다. 내 상태 클래스의 버려진 `copy()`와 수집되지 않는 `Flow`다. 내 코드와 kotlinx.coroutines 1.11.0이 must-use로 표시되어 있지 않기 때문이다.
- `full` 모드(또는 `@MustUseReturnValues`)가 첫 번째 문제를 해결하고, 멀티 모듈 앱에서는 메타데이터를 통해 그 모듈을 쓰는 모든 모듈로 경고를 전달한다.
- Error Prone과 Guava 어노테이션은 존중되지만 `androidx.annotation.CheckResult`는 아니다. 그러니 Lint는 계속 쓰자.
- 빌드가 실제로 KGP 2.5.0과 언어 버전 2.5를 쓰는지 확인하자. 그다음 `RETURN_VALUE_NOT_USED`를 에러로 올리는 것을 고려하자.

## References

- What's new in Kotlin 2.5.0 (released December 2, 2026): https://kotlinlang.org/docs/whatsnew25.html
- Kotlin docs, Unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
- KEEP-0412, Unused return value checker: https://github.com/Kotlin/KEEP/blob/main/proposals/KEEP-0412-unused-return-value-checker.md
- What's new in Kotlin 2.3.0 (checker introduced as Experimental): https://kotlinlang.org/docs/whatsnew23.html
- Kotlin compiler options reference (`-Xreturn-value-checker`, `-Xwarning-level`): https://kotlinlang.org/docs/compiler-reference.html
- Android Developers, Migrate to built-in Kotlin (default KGP versions in AGP 9.x): https://developer.android.com/build/migrate-to-built-in-kotlin
- Android Developers, Improve code inspection with annotations (`@CheckResult`): https://developer.android.com/studio/write/annotations
- Error Prone `@CheckReturnValue`: https://errorprone.info/api/latest/com/google/errorprone/annotations/CheckReturnValue.html
- Kotlin compiler 2.5.0 release: https://github.com/JetBrains/kotlin/releases/tag/v2.5.0
