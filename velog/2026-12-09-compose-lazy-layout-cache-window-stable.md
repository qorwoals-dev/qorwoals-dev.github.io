---
title: "Compose 1.13에서 LazyLayoutCacheWindow가 stable이 됐다: lazy 리스트를 더 부드럽게 만드는 prefetch 튜닝"
tags: [android, jetpack-compose, kotlin, performance]
english_post: /blog/compose-lazy-layout-cache-window-stable/
---

`LazyColumn`은 화면에 보이는 것만 compose한다. 그게 lazy의 핵심이지만 대가가 있다. 아이템이 화면 안으로 들어오는 순간, Compose는 그 아이템을 한 프레임 안에 compose하고 measure하고 place해야 한다. 텍스트 한 줄짜리 행이라면 별일 아니다. 하지만 리치 텍스트, 리액션, 이미지가 붙은 채팅 말풍선이나 동영상 썸네일이 있는 피드 카드라면 프레임 예산을 넘기기 쉽고, 그러면 화면이 끊긴다.

Lazy 레이아웃은 이 비용을 prefetch로 숨긴다. 아이템이 보이기 *전에* 미리 준비해 두는 것이다. Compose는 예전부터 어느 정도 prefetch를 해 왔지만, 최근까지는 이걸 거의 조절할 수 없었다. Compose 1.13(November '26 릴리스, BOM `2026.11.01`)에서 **`LazyLayoutCacheWindow`가 stable**이 됐고, 설정 위치도 lazy 레이아웃 자체의 `cacheWindow` 파라미터로 옮겨졌다. 이 글에서는 cache window가 무엇인지, 새 기본값이 어떻게 동작하는지, 어떻게 튜닝하는지, 그리고 experimental API를 쓰고 있었다면 어떻게 마이그레이션하는지 정리한다.

## 배경: "한 아이템 앞"에서 "윈도우"로

기본값이 중간에 바뀌었기 때문에 흐름을 먼저 짚고 가자.

- **아이템 기반 prefetch.** Compose 1.0 이전부터(릴리스 노트에서 1.0.0-beta07에 "next visible item prefetching"이 등장한다) `LazyColumn`과 `LazyRow`는 스크롤 방향의 다음 아이템 하나를 prefetch했다. Compose 1.7에서는 이를 명령형 콜백으로 커스터마이즈하는 experimental API인 `LazyListPrefetchStrategy`(1.7.0-alpha02)와 `LazyGridPrefetchStrategy`(1.7.0-beta02)가 추가됐다.
- **Compose 1.9: `LazyLayoutCacheWindow` 등장(experimental).** 아이템 개수를 세는 대신, 뷰포트 주변의 *거리*를 기술하는 방식이다. API 레퍼런스에서 `calculateAheadWindow`와 `calculateBehindWindow`는 "Added in 1.9.0"으로 표시돼 있다. 당시에는 윈도우를 `rememberLazyListState(cacheWindow = ...)`나 `rememberLazyGridState(...)`에 넘겼다.
- **Compose 1.13: stable이 되고 레이아웃으로 이동.** [Compose Foundation 릴리스 노트](https://developer.android.com/jetpack/androidx/releases/compose-foundation)를 보면:
  - **1.13.0-alpha01 (2026년 8월 12일):** "Make LazyLayoutCacheWindow stable". `LazyGridState`를 통해 cache window를 넘기는 방식이 deprecated됐고, lazy staggered grid에 cache window가 추가됐으며, `enableNonScrollCaching`이 `isNonScrollCachingEnabled`로 이름이 바뀌었다.
  - **1.13.0-alpha03 (2026년 9월 9일):** `LazyListState`를 통해 넘기는 방식이 deprecated됐고, `LazyListPrefetchStrategy`, `LazyListPrefetchScope`, `LazyListPrefetchResultScope`도 deprecated됐다. lazy 레이아웃별 기본 설정 객체가 추가됐고, 보이는 아이템의 평균 크기를 기준으로 하는 동적 기본 윈도우(뷰포트의 10%~50%)용 플래그가 도입됐다. 이게 지금 stable 문서가 설명하는 기본값이다.
  - **1.13.0-beta02 (2026년 10월 21일):** 이전에 prefetch된 아이템이 화면에 보이게 될 때 cache window가 아이템을 다시 prefetch하던 문제 수정.
  - **1.13.0 stable:** 2026년 11월 18일.
  - **1.13.1 (2026년 12월 2일):** cache window에서 `isNonScrollCachingEnabled` *하나만* 바꿨을 때 반영되지 않던 문제 수정.

[릴리스 포스트](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)는 이 변화를 두 가지로 요약한다. cache window 설정이 "스크롤 상태 홀더에서 레이아웃 컴포저블로 직접 옮겨졌다"는 것, 그리고 윈도우 기반 prefetch가 리스트·그리드·staggered grid의 기본 엔진으로서 "기존의 아이템 기반 prefetch를 대체한다"는 것이다.

## Cache window는 어떻게 동작하나

Cache window는 뷰포트 바깥에 픽셀 단위로 잡는 띠 모양의 영역이다. 스크롤 방향을 기준으로 양쪽이 있다.

- **Ahead window.** *스크롤하고 있는 방향*으로 이 영역 안에 들어오는 아이템은 화면에 나타나기 전에 미리 compose되고 measure된다. 실제로 화면에 들어올 때는 대부분의 작업이 이미 끝나 있다.
- **Behind window.** 반대쪽으로 방금 화면 밖으로 나간 아이템을 폐기하지 않고 유지한다. 사용자가 스크롤 방향을 바꾸면 recomposition이나 remeasure 없이 바로 보인다.

세 번째 스위치로 **`isNonScrollCachingEnabled`**가 있다. `true`면 스크롤이 아닌 유휴 시점에도 ahead window를 채운다. 최초 레이아웃, 캐시를 비워 버린 데이터 변경, 아이템 재정렬 같은 경우다. `false`면 사용자가 스크롤하는 동안에만 캐싱한다.

인터페이스는 작다. [API 레퍼런스](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/layout/LazyLayoutCacheWindow)와 [리스트 가이드](https://developer.android.com/develop/ui/compose/lists#cache-window) 기준:

```kotlin
// androidx.compose.foundation.lazy.layout
interface LazyLayoutCacheWindow {
    fun Density.calculateAheadWindow(viewport: Int): Int = 0
    fun Density.calculateBehindWindow(viewport: Int): Int = 0
    val isNonScrollCachingEnabled: Boolean get() = false
}
```

두 함수 모두 뷰포트 크기를 픽셀로 받아 윈도우 크기를 픽셀로 돌려준다. `Density`의 확장 함수라서 안에서 `Dp` 값을 변환할 수 있다.

### 기본 윈도우

아무것도 넘기지 않으면 `LazyColumn`은 `LazyListDefaults.cacheWindow(state)`를 쓴다. [레퍼런스](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListDefaults)의 설명은 명확하다.

- **보이는 아이템의 평균 크기**를 기준으로 앞쪽을 prefetch하되, **뷰포트의 10%~50%** 사이로 제한한다.
- 뷰포트 뒤쪽 아이템은 **유지하지 않는다**.
- 사용자가 스크롤하지 않을 때는 **캐싱하지 않는다**.

그리드와 staggered grid에도 같은 역할의 객체가 있다. `LazyGridDefaults.cacheWindow(state)`(보이는 *줄*의 평균을 쓴다)와 `LazyStaggeredGridDefaults.cacheWindow(state)`이며, 셋 다 1.13.0에서 추가됐다.

이 10~50% 제한에는 실질적인 결과가 따른다. 리스트 가이드의 마이그레이션 섹션에 이렇게 적혀 있다.

- **작은 아이템**(뷰포트의 10% 미만): 이제 여러 개를 한꺼번에 prefetch하므로 빠른 fling에서 도움이 된다.
- **큰 아이템**(뷰포트의 50% 초과): 50% 상한으로는 다음 아이템 하나를 통째로 덮을 수 없다. 미디어 피드나 긴 메시지 스레드에서는 prefetch가 늦게 시작될 수 있으니 ahead window를 튜닝하라고 가이드는 권한다.

## 설정

Compose 1.13 릴리스는 Kotlin 2.2 이상과 `compileSdk 37.1`을 요구한다.

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")
}
```

다른 값은 그대로 두고 `isNonScrollCachingEnabled`만 바꿀 생각이라면, 앞에서 말한 1.13.1 수정 때문에 `foundation`이 1.13.1 이상으로 잡히는지 확인하자(BOM 매핑을 보거나 버전을 직접 지정).

## 윈도우 설정하기

팩토리 함수는 두 개이고, 둘 다 `androidx.compose.foundation.lazy.layout`에 있다.

```kotlin
fun LazyLayoutCacheWindow(
    ahead: Dp = 0.dp,
    behind: Dp = 0.dp,
    isNonScrollCachingEnabled: Boolean = true,
): LazyLayoutCacheWindow

fun LazyLayoutCacheWindow(
    @FloatRange(from = 0.0) aheadFraction: Float = 0.0f,
    @FloatRange(from = 0.0) behindFraction: Float = 0.0f,
    isNonScrollCachingEnabled: Boolean = true,
): LazyLayoutCacheWindow
```

기본값을 조심하자. **팩토리 함수는 `isNonScrollCachingEnabled` 기본값이 `true`**인데, 인터페이스의 기본 getter와 내장 기본 윈도우는 `false`를 쓴다. 그래서 기본값에서 `LazyLayoutCacheWindow(aheadFraction = 0.5f)`로 바꾸기만 해도 유휴 시점 캐싱이 함께 켜진다. 보통은 원하는 동작이지만, 첫 레이아웃 직후에 할 일이 늘어난다는 뜻이기도 하다.

키가 크고 비싼 아이템이 있는 메시지 스레드 예시다. 한 화면 분량을 미리 prefetch하고, 작은 왕복 스크롤은 공짜가 되도록 뒤쪽도 조금 유지한다.

```kotlin
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.layout.LazyLayoutCacheWindow
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier

@Composable
fun MessageThread(messages: List<Message>, modifier: Modifier = Modifier) {
    val state = rememberLazyListState()
    LazyColumn(
        state = state,
        modifier = modifier.fillMaxSize(),
        cacheWindow = LazyLayoutCacheWindow(
            aheadFraction = 1.0f,  // one viewport ahead
            behindFraction = 0.3f, // keep 30% of a viewport behind
        ),
    ) {
        items(messages, key = { it.id }) { message ->
            MessageBubble(message)
        }
    }
}
```

`Message`와 `MessageBubble`은 각자의 타입으로 바꿔 읽으면 된다. 비율은 뷰포트에 비례하므로 태블릿이나 펼친 폴더블에서는 절대 크기로 더 큰 윈도우가 된다. 기기와 상관없이 고정 거리를 원하면 가이드의 그리드 예시처럼 `Dp` 오버로드를 쓰면 된다.

```kotlin
LazyVerticalGrid(
    columns = GridCells.Fixed(3),
    cacheWindow = LazyLayoutCacheWindow(
        ahead = 150.dp,
        behind = 50.dp,
        isNonScrollCachingEnabled = true,
    ),
) {
    items(itemsList) { item -> Text("Item $item") }
}
```

### 커스텀 윈도우

비율도 고정 거리도 맞지 않으면 인터페이스를 직접 구현한다. 리스트 가이드에는 보이는 아이템의 평균 크기로 예전 "한 아이템 앞" 동작을 흉내 내는 예시가 있다. 아래는 아이템이 화면 절반보다 큰 경우가 많은 피드용 변형이다. 평균 아이템 하나만큼은 prefetch하되, 뷰포트의 25%보다 작게 잡지 않고 뷰포트 두 개보다 크게 잡지도 않는다.

```kotlin
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyListState
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.layout.LazyLayoutCacheWindow
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.unit.Density

class AverageItemCacheWindow(
    private val state: LazyListState,
) : LazyLayoutCacheWindow {

    override fun Density.calculateAheadWindow(viewport: Int): Int {
        val visible = state.layoutInfo.visibleItemsInfo
        if (visible.isEmpty()) return viewport / 4
        val averageItem = visible.sumOf { it.size } / visible.size
        return averageItem.coerceIn(viewport / 4, viewport * 2)
    }

    // Keep the window off-screen only while scrolling, like the default.
    override val isNonScrollCachingEnabled: Boolean get() = false

    override fun equals(other: Any?): Boolean =
        other is AverageItemCacheWindow && other.state == state

    override fun hashCode(): Int = state.hashCode()
}

@Composable
fun Feed(posts: List<Post>) {
    val state = rememberLazyListState()
    val cacheWindow = remember(state) { AverageItemCacheWindow(state) }
    LazyColumn(state = state, cacheWindow = cacheWindow) {
        items(posts, key = { it.id }) { post -> PostCard(post) }
    }
}
```

두 가지는 공식 샘플을 그대로 따랐다. 윈도우를 `remember`로 만든다는 것, 그리고 같은 의미의 윈도우가 같다고 비교되도록 클래스에서 `equals`와 `hashCode`를 오버라이드한다는 것이다. behind window는 오버라이드하지 않았으므로 인터페이스 기본값인 `0`이 된다. 25% 하한과 2배 상한은 이 예시를 위해 내가 정한 값이지, 권장값이 아니다.

## Experimental API에서 마이그레이션하기

Compose 1.9~1.12에서 cache window를 도입했다면 아마 state에 넘겼을 것이다. 이제 그 방식은 deprecated다. 컴포저블로 옮기자.

```kotlin
// Before (experimental in 1.9–1.12, now deprecated)
val state = rememberLazyListState(
    cacheWindow = LazyLayoutCacheWindow(aheadFraction = 0.5f, behindFraction = 0.2f)
)
LazyColumn(state = state) { /* ... */ }

// Compose 1.13
val state = rememberLazyListState()
LazyColumn(
    state = state,
    cacheWindow = LazyLayoutCacheWindow(aheadFraction = 0.5f, behindFraction = 0.2f),
) { /* ... */ }
```

`rememberLazyGridState`와 `LazyVerticalGrid` / `LazyHorizontalGrid`도 마찬가지다. Staggered grid는 원래 컴포저블에서 윈도우를 받았기 때문에 옮길 게 없다.

`LazyListPrefetchStrategy`나 `LazyGridPrefetchStrategy`를 썼다면 일대일 대체재는 없다. 이제 내부의 모든 prefetch가 cache window를 거치므로 로직을 `calculateAheadWindow`로 옮겨야 한다. 가이드는 보이는 아이템 크기 기반 윈도우가 아이템 단위 스케줄링과 "정확히 같은 동작은 아니지만" 가장 가까운 방법이라고 설명한다.

## 효과는 어느 정도인가: Instagram Direct 사례

공개된 데이터 중 가장 구체적인 건 릴리스 포스트가 링크한 [Instagram Direct 사례 연구](https://developer.android.com/blog/posts/jetpack-compose-ai-native-ui-instagram-direct)(2026년 9월 30일)다. Meta는 "분당 큰 프레임 드롭"(LFDs/m)이라는 내부 지표로 스크롤 끊김을 추적한다. Meta 내부 테스트에서:

- cache window만 적용했을 때 vanilla Compose 대비 LFDs/m이 **약 8%** 줄었고,
- pausable composition과 **뷰포트 하나 크기**의 cache window를 함께 쓰면 **약 13%** 줄었다.

Pausable composition은 비싼 아이템을 한 번에 compose하지 않고 여러 프레임에 나눠 compose할 수 있게 해 준다. 사례 연구는 둘을 함께 쓰라고 조언하는데, 이유는 "cache window만 있으면 무거운 아이템이 여전히 한 번에 compose하려다 프레임 예산을 넘길 수 있기 때문"이다. 또 팀이 Direct의 콘텐츠 구조와 아이템 크기에 맞게 비율을 조정했고, 적절한 값을 찾으려면 "어느 정도 실험이 필요하다"고 적었다.

이건 한 회사의 한 화면에서, 내부 지표로 잰 숫자다. 이 메커니즘이 효과가 있다는 근거로 보면 되고, 내 앱에서 똑같이 재현될 숫자로 받아들이면 안 된다.

## 트레이드오프와 튜닝 시점

윈도우를 키우는 게 공짜는 아니다.

- **작업량.** ahead window 안의 모든 아이템은 사용자가 거기까지 스크롤하든 말든 compose되고 measure된다. 사람들이 거의 스크롤하지 않는 화면에 큰 ahead window를 주면 낭비이고, `isNonScrollCachingEnabled = true`면 그 작업이 첫 레이아웃 직후에도 일어난다.
- **메모리.** behind window는 composition을 살려 둔다. 이미지가 많은 카드 한 화면 분량을 유지하면 그 카드들이 쥐고 있는 것도 함께 유지된다.
- **메인 스레드 경합.** prefetch 작업도 어딘가에서는 실행돼야 한다. cache window는 작업을 분산할 뿐, 비싼 아이템을 싸게 만들어 주지는 않는다. 먼저 아이템 자체를 가볍게 만들자(안정적인 파라미터, `key`, `contentType`, 더 단순한 레이아웃).

권하는 순서는 이렇다.

1. 기본값으로 시작한다. 많은 리스트에서 이제 예전의 한 아이템 prefetch보다 낫다.
2. 아이템이 크거나(화면 절반 이상) 빠른 fling에서 jank가 보이면 ahead window를 늘린다.
3. 사용자가 위아래로 자주 왔다 갔다 한다면(채팅, 비교 리스트) 작은 behind window를 추가한다.
4. 변경할 때마다 느낌으로 판단하지 말고, 저사양 기기의 release 빌드에서 Macrobenchmark 프레임 타이밍 등으로 측정한다.

## 정리

- `LazyLayoutCacheWindow`는 Compose 1.13(BOM `2026.11.01`, Kotlin 2.2+, `compileSdk 37.1`)에서 stable이 됐고, 윈도우 기반 prefetch가 리스트·그리드·staggered grid의 기본값이다.
- 설정은 `LazyColumn`, `LazyRow`, `LazyVerticalGrid`, `LazyHorizontalGrid`, staggered grid의 새 `cacheWindow` 파라미터로 한다. `rememberLazyListState` / `rememberLazyGridState`에 넘기는 방식과 `Lazy*PrefetchStrategy` API는 deprecated다.
- 기본 윈도우는 앞쪽으로 뷰포트의 10~50%를 prefetch하고, 뒤쪽은 유지하지 않으며, 유휴 상태에서는 캐싱하지 않는다.
- 팩토리 함수는 `isNonScrollCachingEnabled` 기본값이 `true`, 내장 기본값은 `false`다. 이 플래그만 바꾼다면 foundation 1.13.1 이상을 쓰자.
- 큰 아이템과 왕복 스크롤에 맞춰 튜닝하고, 아이템 compose 비용을 줄이는 작업과 함께 하고, 반드시 측정하자.

*참고: 코드는 Compose 1.13 공식 리스트 가이드와 API 레퍼런스를 따랐으며, 이 글을 위해 컴파일하지는 않았다. `Message`, `MessageBubble`, `Post`, `PostCard`는 자리 표시용 타입이다.*

## References

- Jetpack Compose November '26 release (Compose 1.13): https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
- Compose Foundation release notes: https://developer.android.com/jetpack/androidx/releases/compose-foundation
- Lists and grids guide, "Improve scroll performance with LazyLayoutCacheWindow": https://developer.android.com/develop/ui/compose/lists#cache-window
- `LazyLayoutCacheWindow` API reference: https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/layout/LazyLayoutCacheWindow
- `LazyLayoutCacheWindow` factory functions: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation/functions/LazyLayoutCacheWindow
- `LazyListDefaults`: https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListDefaults
- `LazyGridDefaults`: https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/grid/LazyGridDefaults
- `LazyStaggeredGridDefaults`: https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/staggeredgrid/LazyStaggeredGridDefaults
- `LazyColumn` signature: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation/composable-functions/LazyColumn
- How Instagram Direct engineers built AI-native UI architecture with Jetpack Compose: https://developer.android.com/blog/posts/jetpack-compose-ai-native-ui-instagram-direct
