---
title: "LazyLayoutCacheWindow is stable in Compose 1.13: tuning prefetch for smoother lazy lists"
tags: [android, jetpack-compose, kotlin, performance]
---

A `LazyColumn` only composes what is on screen. That is the whole point of being lazy, but it has a cost: when an item scrolls into view, Compose has to compose, measure and place it inside a single frame. For a simple row of text that is cheap. For a chat bubble with rich text, reactions and an image, or a feed card with a video thumbnail, it can blow the frame budget and you see a stutter.

Prefetching is how lazy layouts hide that cost: prepare items *before* they become visible. Compose has always done some prefetching, but until recently you could barely control it. Compose 1.13 (the November '26 release, BOM `2026.11.01`) makes **`LazyLayoutCacheWindow` stable** and moves its configuration to a `cacheWindow` parameter on the lazy layouts themselves. This post explains what a cache window is, what the new defaults do, how to tune it, and how to migrate if you used the experimental APIs.

## Background: from "one item ahead" to a window

The history matters because the defaults changed along the way.

- **Item-based prefetch.** Since before Compose 1.0 (the release notes list "next visible item prefetching" in 1.0.0-beta07), `LazyColumn` and `LazyRow` prefetched the next item in the scroll direction. Compose 1.7 added experimental `LazyListPrefetchStrategy` (1.7.0-alpha02) and `LazyGridPrefetchStrategy` (1.7.0-beta02) APIs to customize this with imperative callbacks.
- **Compose 1.9: `LazyLayoutCacheWindow` arrives (experimental).** Instead of counting items, you describe a *distance* around the viewport. The API reference lists `calculateAheadWindow` and `calculateBehindWindow` as "Added in 1.9.0". At that time you passed the window to `rememberLazyListState(cacheWindow = ...)` or `rememberLazyGridState(...)`.
- **Compose 1.13: stable, and moved to the layout.** According to the [Compose Foundation release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation):
  - **1.13.0-alpha01 (August 12, 2026):** "Make LazyLayoutCacheWindow stable"; providing a cache window via `LazyGridState` deprecated; a cache window added to lazy staggered grids; `enableNonScrollCaching` renamed to `isNonScrollCachingEnabled`.
  - **1.13.0-alpha03 (September 9, 2026):** providing a cache window via `LazyListState` deprecated; `LazyListPrefetchStrategy`, `LazyListPrefetchScope` and `LazyListPrefetchResultScope` deprecated; default configuration objects added for each lazy layout; a flag introduced for a dynamic default window based on the average visible item size (10%–50% of the viewport), which is the default the stable docs now describe.
  - **1.13.0-beta02 (October 21, 2026):** fix for the cache window re-prefetching items when a previously prefetched item became visible.
  - **1.13.0 stable:** November 18, 2026.
  - **1.13.1 (December 2, 2026):** fix where changing *only* `isNonScrollCachingEnabled` on a cache window had no effect.

The [release post](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) summarizes the change in two points: cache window settings "have moved from the scroll state holder ... directly into the layout composables", and window-based prefetching "replaces legacy item-based prefetching" as the default engine for lists, grids and staggered grids.

## How a cache window works

A cache window is a band of off-screen space, measured in pixels, around the viewport. It has two sides, defined relative to the scroll direction:

- **Ahead window.** Items that fall inside this band *in the direction you are scrolling* are precomposed and premeasured before they appear. When they scroll in, most of the work is already done.
- **Behind window.** Items that have just scrolled off the *other* side are kept instead of being disposed. If the user reverses direction, they show up immediately without recomposition or remeasurement.

There is also a third switch, **`isNonScrollCachingEnabled`**. When it is `true`, the layout fills the ahead window during idle moments that are not scrolls: the initial layout, a dataset update that purged the cache, or item reordering. When it is `false`, caching only happens while the user scrolls.

The interface is small. From the [API reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/layout/LazyLayoutCacheWindow) and the [lists guide](https://developer.android.com/develop/ui/compose/lists#cache-window):

```kotlin
// androidx.compose.foundation.lazy.layout
interface LazyLayoutCacheWindow {
    fun Density.calculateAheadWindow(viewport: Int): Int = 0
    fun Density.calculateBehindWindow(viewport: Int): Int = 0
    val isNonScrollCachingEnabled: Boolean get() = false
}
```

Both functions receive the viewport size in pixels and return a window size in pixels. Because they are extensions on `Density`, you can convert `Dp` values inside them.

### The default window

If you do not pass anything, `LazyColumn` uses `LazyListDefaults.cacheWindow(state)`. The [reference](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyListDefaults) describes it precisely:

- prefetches ahead based on the **average size of the visible items**, clamped between **10% and 50% of the viewport**;
- does **not** retain items behind the viewport;
- does **not** cache while the user is not scrolling.

Grids and staggered grids have matching objects, `LazyGridDefaults.cacheWindow(state)` (which averages visible *lines*) and `LazyStaggeredGridDefaults.cacheWindow(state)`. All three were added in 1.13.0.

The clamp has a practical consequence, spelled out in the migration section of the lists guide:

- **Small items** (less than 10% of the viewport): Compose now prefetches *several* items ahead, which helps during fast flings.
- **Large items** (more than 50% of the viewport): the 50% cap cannot cover an entire upcoming item. Media feeds or long message threads may see prefetch start late, and the guide says you should tune the ahead window.

## Setup

The Compose 1.13 release requires Kotlin 2.2 or newer and `compileSdk 37.1`:

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")
}
```

If you plan to toggle `isNonScrollCachingEnabled` on an otherwise identical window, make sure you resolve `foundation` 1.13.1 or newer (check the BOM mapping, or pin the version), because of the 1.13.1 fix mentioned above.

## Configuring a window

There are two factory functions, both in `androidx.compose.foundation.lazy.layout`:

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

Watch the defaults: the **factories default `isNonScrollCachingEnabled` to `true`**, while the interface's default getter and the built-in default windows use `false`. Switching from the default to `LazyLayoutCacheWindow(aheadFraction = 0.5f)` therefore also turns on idle-time caching. That is usually what you want, but it means more work right after the first layout.

Here is a message thread with tall, expensive items. Prefetch a full screen ahead, and keep a little behind so small back-and-forth scrolls are free:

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

`Message` and `MessageBubble` stand in for your own types. Fractions scale with the viewport, so a tablet or an unfolded foldable gets a bigger window in absolute terms. If you would rather have a fixed distance on every device, use the `Dp` overload, as in the guide's grid example:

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

### A custom window

When neither fractions nor fixed distances fit, implement the interface. The lists guide shows a window that approximates the old "one item ahead" behavior by using the average visible item size. Here is a variation for a feed whose items are often taller than half the screen: prefetch at least one average item, never less than 25% of the viewport, and never more than two viewports.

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

Two details come straight from the official sample: the window is created with `remember`, and the class overrides `equals` and `hashCode` so that an equivalent window compares equal. The behind window is not overridden, so it stays at the interface default of `0`. The 25% floor and 2× cap are my own choices for this example, not recommended values.

## Migrating from the experimental APIs

If you adopted the cache window in Compose 1.9–1.12, you probably passed it to the state. That is now deprecated. Move it to the composable:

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

The same applies to `rememberLazyGridState` and `LazyVerticalGrid` / `LazyHorizontalGrid`. Staggered grids already took the window on the composable, so there is nothing to move there.

If you used `LazyListPrefetchStrategy` or `LazyGridPrefetchStrategy`, there is no one-to-one replacement. Internally, all prefetching now goes through the cache window, so port your logic to `calculateAheadWindow`. The guide notes that a window based on visible item sizes is "not exactly the same behavior" as item-by-item scheduling, but the closest you can get.

## What it is worth: the Instagram Direct numbers

The clearest public data comes from the [Instagram Direct case study](https://developer.android.com/blog/posts/jetpack-compose-ai-native-ui-instagram-direct) (September 30, 2026), which the release post links. Meta measures "large frame drops per minute" (LFDs/m), an internal stutter metric. In Meta's internal testing:

- a cache window on its own reduced LFDs/m by **about 8%** compared with vanilla Compose;
- pausable composition combined with a **one-viewport** cache window reduced it by **about 13%**.

Pausable composition lets an expensive item be composed across several frames instead of in one go. The case study's advice is to pair the two, because "with only the cache window, a heavy item could still try to compose in a single pass, potentially overrunning the frame budget." It also says the team tuned the fractions for Direct's content and item sizes, and that the right values "require some experimentation".

These are one company's internal numbers on one screen, with an internal metric. Treat them as evidence that the mechanism helps, not as a number you will reproduce.

## Trade-offs and when to tune

A bigger window is not free.

- **Work.** Everything in the ahead window gets composed and measured, whether or not the user scrolls that far. A huge ahead window on a screen people rarely scroll is wasted work, and with `isNonScrollCachingEnabled = true` that work also happens right after the first layout.
- **Memory.** The behind window keeps compositions alive. Retaining a viewport's worth of image-heavy cards keeps whatever they hold.
- **Main-thread contention.** Prefetch work still has to fit somewhere. A cache window spreads it out; it does not make expensive items cheap. Start by making items cheaper (stable parameters, `key`s, `contentType`, lighter layouts).

A reasonable process:

1. Start with the default. For many lists it is now better than the old one-item prefetch.
2. If items are tall (over half the screen) or you see jank on fast flings, raise the ahead window.
3. If users scroll back and forth a lot (chat, comparison lists), add a small behind window.
4. Measure each change on a release build on a low-end device, for example with Macrobenchmark frame timing, rather than judging by feel.

## Takeaways

- `LazyLayoutCacheWindow` is stable in Compose 1.13 (BOM `2026.11.01`, Kotlin 2.2+, `compileSdk 37.1`), and window-based prefetching is the default for lists, grids and staggered grids.
- Configure it with the new `cacheWindow` parameter on `LazyColumn`, `LazyRow`, `LazyVerticalGrid`, `LazyHorizontalGrid` and the staggered grids. Passing it to `rememberLazyListState` / `rememberLazyGridState` is deprecated, and so are the `Lazy*PrefetchStrategy` APIs.
- The default window prefetches 10%–50% of the viewport ahead, keeps nothing behind, and does not cache when idle.
- The factory functions default `isNonScrollCachingEnabled` to `true`; the built-in defaults use `false`. Use foundation 1.13.1+ if you toggle only that flag.
- Tune for tall items and back-and-forth scrolling, pair with cheap item composition, and measure.

*Note: the snippets follow the official Compose 1.13 lists guide and API reference; they were not compiled for this post. `Message`, `MessageBubble`, `Post` and `PostCard` are placeholders.*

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
