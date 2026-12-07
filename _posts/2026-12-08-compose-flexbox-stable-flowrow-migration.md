---
title: "FlexBox is stable in Compose 1.13: moving from FlowRow to a real flex layout"
tags: [android, jetpack-compose, kotlin, layout]
---

Most Compose apps have at least one `FlowRow`: a row of filter chips, a set of tags under a post, a group of buttons that should wrap on a small phone. Flow layouts did that one job well, but they stopped there. You could not say "this item may shrink, that one may not", reorder items for a different screen size, or give a single item its own cross-axis alignment.

Compose 1.13 (the November '26 release, BOM `2026.11.01`) makes `FlexBox` stable. The [release post](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) says FlexBox **supersedes `FlowRow` and `FlowColumn`** and recommends it over the Flow layouts for new code. This post explains the model behind FlexBox, maps common `FlowRow` patterns to it, and shows what you get that Flow layouts never had.

## Background: from experimental to stable

FlexBox was first introduced in Compose 1.11 as an experimental API, alongside `Grid`. According to the [Compose Foundation release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation), the path to stable looked like this:

- **1.12.0-beta01 (June 17, 2026):** `then` operators and combination factory functions for `FlexBoxConfig` and `FlexConfig`, so configurations can be merged and overridden.
- **1.13.0-alpha01 (August 12, 2026):** FlexBox and its configuration APIs promoted to stable; `maxItemsInEachLine` added; a fix so that `Modifier.fillMaxWidth()` and `fillMaxHeight()` work on FlexBox items without an explicit grow factor; a fix so focus traversal follows visual order with reverse directions or custom `order`.
- **1.13.0-alpha02 (August 26, 2026):** the `ExperimentalFlexBoxApi` annotation removed; pixel-based properties in `FlexConfigScope` renamed with a `Px` suffix.
- **1.13.0-beta01 (October 7, 2026):** fixes for `alignContent(FlexAlignContent.Stretch)` and for single wrapped lines being stretched incorrectly.
- **1.13.0 stable:** November 18, 2026. The latest patch at the time of writing is **1.13.1** (December 2, 2026).

Two practical consequences. First, if you tried FlexBox in 1.11 or 1.12, delete your `@OptIn(ExperimentalFlexBoxApi::class)` annotations: the annotation no longer exists. Second, several real layout bugs were fixed during the 1.13 cycle, so judge FlexBox on 1.13.0 or later, not on an older experiment.

## Setup

The Compose 1.13 release requires **Kotlin 2.2 or newer** and **`compileSdk 37.1`**. FlexBox lives in `androidx.compose.foundation:foundation-layout`, which the BOM already pulls in:

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.foundation:foundation-layout")
    implementation("androidx.compose.material3:material3")
}
```

Imports used in this post:

```kotlin
import androidx.compose.foundation.layout.FlexAlignItems
import androidx.compose.foundation.layout.FlexAlignSelf
import androidx.compose.foundation.layout.FlexBox
import androidx.compose.foundation.layout.FlexDirection
import androidx.compose.foundation.layout.FlexJustifyContent
import androidx.compose.foundation.layout.FlexWrap
```

## How FlexBox thinks

If you know CSS `display: flex`, you already know FlexBox: the [overview page](https://developer.android.com/develop/adaptive-apps/guides/flexbox) says it is inspired by it. There are two places to put configuration:

- **Container** properties go in the `config` lambda of `FlexBox`. The receiver is `FlexBoxConfigScope`.
- **Item** properties go in `Modifier.flex { ... }` on each child. The receiver is `FlexConfigScope`.

The container decides the axis and the wrapping rules:

| Container (`config`) | What it does | Default |
|---|---|---|
| `direction(...)` | Main axis: `Row`, `RowReverse`, `Column`, `ColumnReverse` | `Row` |
| `wrap(...)` | `NoWrap`, `Wrap`, `WrapReverse` | `NoWrap` |
| `justifyContent(...)` | Space along the main axis: `Start`, `Center`, `End`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly` | `Start` |
| `alignItems(...)` | Cross-axis alignment inside a line: `Start`, `End`, `Center`, `Stretch`, `Baseline` | `Start` |
| `alignContent(...)` | How multiple lines share cross-axis space (only when wrapping) | `Start` |
| `maxItemsInEachLine(n)` | Start a new line after `n` items, even if space remains (only when wrapping) | no limit |
| `rowGap`, `columnGap`, `gap(all)`, `gap(row, column)` | Spacing between items and lines | `0.dp` |

Each item decides how it sizes itself on the main axis:

| Item (`Modifier.flex`) | What it does | Default |
|---|---|---|
| `basis(...)` | Starting size before free space is distributed: `FlexBasis.Auto`, a `Dp`, or a `Float` fraction of the container | `Auto` (max intrinsic size) |
| `grow(f)` | Share of the *extra* space | `0f` |
| `shrink(f)` | Share of the *missing* space | `1f` |
| `alignSelf(...)` | Overrides `alignItems` for this item | `Auto` |
| `order(n)` | Visual order; lower first, stable sort | `0` |

The [algorithm](https://developer.android.com/develop/adaptive-apps/guides/flexbox) runs in five steps: compute each item's base size from `basis`; sort by `order`; build lines by checking whether each base size plus the gap fits in the current line (start a new line if wrapping, otherwise overflow and clip); grow, shrink or align items along the main axis inside each line; then align or stretch along the cross axis.

Two rules from the [item behavior guide](https://developer.android.com/develop/adaptive-apps/guides/flexbox/item-behavior) are worth memorizing, because they explain most "why is this the wrong size?" surprises:

1. `grow` distributes only the space left **after** all bases are added up. With extra space `E`, an item gets `(grow / totalGrow) * E` on top of its basis. A single growing item takes all of `E`, whatever its value.
2. An item never goes below its **minimum intrinsic size**. If a `Text` needs 50dp and you set `basis(10.dp)`, it is laid out at 50dp. The same floor applies to `shrink`.

## Migrating common FlowRow patterns

### 1. A wrapping row of chips

The most common Flow layout is a set of chips that wrap with spacing:

```kotlin
// Before: FlowRow
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp),
) {
    tags.forEach { tag -> AssistChip(onClick = {}, label = { Text(tag) }) }
}
```

In FlexBox, wrapping is opt-in (the default is `NoWrap`), and spacing is a gap, not an arrangement:

```kotlin
// After: FlexBox
FlexBox(
    config = {
        wrap(FlexWrap.Wrap)
        gap(8.dp) // sets both rowGap and columnGap
    }
) {
    tags.forEach { tag -> AssistChip(onClick = {}, label = { Text(tag) }) }
}
```

Forgetting `wrap(FlexWrap.Wrap)` is the easiest migration mistake to make: without it, everything stays on one line like a `Row`. Items shrink (the default `shrink` is `1f`) down to their minimum intrinsic size, and whatever still does not fit overflows and is clipped at the container edge.

### 2. An equal-width grid with a fixed number of columns

The [Flow layouts guide](https://developer.android.com/develop/ui/compose/layouts/flow) builds an equal-size grid with `maxItemsInEachRow` and `Modifier.weight(1f)`. In a `FlowRow`, weight is computed per line: each item gets `weight * (remainingSpace / totalWeight)`.

```kotlin
// Before: FlowRow
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(4.dp),
    maxItemsInEachRow = 3,
) {
    repeat(9) {
        Spacer(Modifier.height(80.dp).weight(1f).background(Color.LightGray))
    }
}
```

The FlexBox equivalent uses `maxItemsInEachLine` and `grow`. To make the columns equal regardless of content, start every item from a zero basis so that *all* the line's width counts as extra space, and let `grow(1f)` split it evenly. This is the same idea as `flex: 1 1 0` in CSS:

```kotlin
// After: FlexBox
FlexBox(
    config = {
        wrap(FlexWrap.Wrap)
        maxItemsInEachLine(3)
        gap(4.dp)
    }
) {
    repeat(9) {
        Box(
            Modifier
                .height(80.dp)
                .background(Color.LightGray)
                .flex {
                    basis(0.dp)
                    grow(1f)
                }
        )
    }
}
```

Two caveats. Because of the intrinsic-minimum rule above, `basis(0.dp)` only gives perfectly equal columns when no item has a minimum intrinsic width larger than its share; a long unbreakable word in one cell will make that cell wider. And just like the `FlowRow` version, an incomplete last line stretches: if you add a tenth item, it is the only growing item on its line and takes the whole width. If you want it to stay one-third wide, give items a fractional basis instead (for example `basis(0.3f)`, a fraction of the container's main size) without `grow`, and check the result with your gap size.

### 3. Things FlowRow could not do

The reason to migrate is not the chips. It is everything around them.

**Per-item shrink.** A header row where the title gives up space but the buttons never do:

```kotlin
FlexBox(
    config = { alignItems(FlexAlignItems.Center) }
) {
    Text(
        text = title,
        maxLines = 1,
        overflow = TextOverflow.Ellipsis,
        modifier = Modifier.flex { shrink(1f) },
    )
    TextButton(onClick = onShare, modifier = Modifier.flex { shrink(0f) }) {
        Text("Share")
    }
    TextButton(onClick = onEdit, modifier = Modifier.flex { shrink(0f) }) {
        Text("Edit")
    }
}
```

The item guide demonstrates exactly this behavior with two `Text`s: as the container shrinks, the item with `shrink(1f)` gives up space while the one with `shrink(0f)` keeps its size.

**Reordering without changing declaration order.** `order(-1)` moves an item toward the start. Because the 1.13 cycle fixed focus traversal to follow the visual order, keyboard and accessibility navigation stay consistent with what the user sees:

```kotlin
FlexBox {
    Text("World")
    Text("Hello", modifier = Modifier.flex { order(-1) }) // rendered first
}
```

**Per-item cross-axis alignment.** `alignSelf` overrides the container's `alignItems` for a single child, including `FlexAlignSelf.Baseline` and overloads that take an `AlignmentLine`.

**Responsive configuration.** `FlexBoxConfigScope` exposes the incoming `constraints` and extends `Density`, and its lambda runs during layout, not composition. That means you can adapt the configuration to the available width without `BoxWithConstraints`:

```kotlin
FlexBox(
    config = {
        wrap(FlexWrap.Wrap)
        gap(8.dp)
        // constraints.maxWidth is in pixels; Density gives us roundToPx().
        maxItemsInEachLine(if (constraints.maxWidth >= 600.dp.roundToPx()) 4 else 2)
    }
) {
    products.forEach { ProductCard(it, Modifier.flex { basis(0.dp); grow(1f) }) }
}
```

`FlexConfigScope` has similar read-only values for items, such as `flexBoxMainAxisMaxPx`, if a child's basis needs to depend on the container size.

## Trade-offs and when not to use it

- **FlexBox is not lazy.** The overview page is explicit: it is meant for a *small number* of items inside a larger layout. For long lists or big catalogs, keep using `LazyColumn`, `LazyRow` and the lazy grids.
- **For whole-screen structure, look at `Grid`.** The same docs recommend `Grid` (also stable in 1.13) for overall screen layout. FlexBox is the tool for the pieces inside it.
- **FlowRow is superseded, not removed.** The release post recommends FlexBox for new code; it does not announce a removal date for Flow layouts. There is no need to rewrite every `FlowRow` today. Migrate when you touch a screen, or when you need shrink, order or per-item alignment.
- **The defaults differ from FlowRow.** No wrapping by default, `shrink` defaults to `1f` (items can shrink), and `basis` defaults to the maximum intrinsic size. When a migrated layout looks off, check these three first.
- **ConstraintLayout users have a new reason to move.** The 1.13 release also deprecates `androidx.constraintlayout:constraintlayout-compose` and lists FlexBox among the Compose-native replacements.

## Takeaways

- `FlexBox` is stable in Compose 1.13 (BOM `2026.11.01`, Kotlin 2.2+, `compileSdk 37.1`). Remove old `ExperimentalFlexBoxApi` opt-ins.
- Container settings go in `config`; item settings go in `Modifier.flex`. Wrapping is off by default.
- `FlowRow` with `spacedBy` → `wrap(FlexWrap.Wrap)` + `gap`. `maxItemsInEachRow` + `weight(1f)` → `maxItemsInEachLine` + `basis(0.dp)` + `grow(1f)`.
- `grow` shares only extra space, and nothing shrinks below its minimum intrinsic size.
- Migrate for the new capabilities — shrink control, `order`, `alignSelf`, layout-time responsive config — not just for the sake of it.

*Note: the snippets follow the official FlexBox guides and API reference for Compose 1.13; they were not compiled for this post.*

## References

- Jetpack Compose November '26 release (Compose 1.13): https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
- Compose Foundation release notes: https://developer.android.com/jetpack/androidx/releases/compose-foundation
- FlexBox overview: https://developer.android.com/develop/adaptive-apps/guides/flexbox
- Get started with FlexBox: https://developer.android.com/develop/adaptive-apps/guides/flexbox/get-started
- Set container behavior: https://developer.android.com/develop/adaptive-apps/guides/flexbox/container-behavior
- Set item behavior: https://developer.android.com/develop/adaptive-apps/guides/flexbox/item-behavior
- `FlexBoxConfigScope` API: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation-layout/interfaces/FlexBoxConfigScope/api
- `FlexConfigScope` API: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation-layout/interfaces/FlexConfigScope/api
- Flow layouts in Compose: https://developer.android.com/develop/ui/compose/layouts/flow
