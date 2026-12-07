---
title: "Compose 1.13에서 FlexBox가 stable이 됐다: FlowRow에서 진짜 flex 레이아웃으로 옮기기"
tags: [android, jetpack-compose, kotlin, layout]
english_post: /blog/compose-flexbox-stable-flowrow-migration/
---

Compose 앱이라면 `FlowRow`가 적어도 하나쯤은 있을 거다. 필터 칩 한 줄, 게시글 아래 태그 묶음, 작은 화면에서 줄바꿈돼야 하는 버튼 그룹 같은 것들. Flow 레이아웃은 그 한 가지 일은 잘했지만 딱 거기까지였다. "이 아이템은 줄어들어도 되고 저건 안 된다", "화면 크기에 따라 순서를 바꾸자", "이 아이템 하나만 교차축 정렬을 다르게" 같은 걸 표현할 방법이 없었다.

Compose 1.13(2026년 11월 릴리스, BOM `2026.11.01`)에서 `FlexBox`가 stable이 됐다. [릴리스 글](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)은 FlexBox가 **`FlowRow`와 `FlowColumn`을 대체(supersede)한다**고 밝히고, 새 코드에서는 Flow 레이아웃 대신 FlexBox를 쓰라고 권한다. 이 글에서는 FlexBox의 동작 모델을 정리하고, 자주 쓰는 `FlowRow` 패턴을 FlexBox로 옮기는 방법과 Flow 레이아웃에는 없던 기능들을 살펴본다.

## 배경: experimental에서 stable까지

FlexBox는 Compose 1.11에서 `Grid`와 함께 experimental API로 처음 소개됐다. [Compose Foundation 릴리스 노트](https://developer.android.com/jetpack/androidx/releases/compose-foundation)를 따라가 보면 stable까지의 과정은 이렇다.

- **1.12.0-beta01 (2026년 6월 17일):** `FlexBoxConfig`와 `FlexConfig`에 `then` 연산자와 조합용 팩토리 함수가 추가돼, 설정을 합치거나 덮어쓸 수 있게 됐다.
- **1.13.0-alpha01 (2026년 8월 12일):** FlexBox와 설정 API가 stable로 승격. `maxItemsInEachLine` 추가. grow 값을 명시하지 않으면 FlexBox 아이템에서 `Modifier.fillMaxWidth()`/`fillMaxHeight()`가 먹히지 않던 문제 수정. 역방향이나 커스텀 `order`를 쓸 때 포커스 이동 순서가 화면상 순서와 다르던 문제 수정.
- **1.13.0-alpha02 (2026년 8월 26일):** `ExperimentalFlexBoxApi` 어노테이션 제거. `FlexConfigScope`의 픽셀 단위 프로퍼티 이름에 `Px` 접미사가 붙었다.
- **1.13.0-beta01 (2026년 10월 7일):** `alignContent(FlexAlignContent.Stretch)` 관련 버그, 그리고 줄바꿈된 한 줄이 잘못 늘어나던 버그 수정.
- **1.13.0 stable:** 2026년 11월 18일. 이 글을 쓰는 시점의 최신 패치는 **1.13.1**(2026년 12월 2일)이다.

실무적으로 두 가지를 기억하자. 첫째, 1.11이나 1.12에서 FlexBox를 써 봤다면 `@OptIn(ExperimentalFlexBoxApi::class)`를 지워야 한다. 어노테이션 자체가 없어졌다. 둘째, 1.13 개발 기간에 실제 레이아웃 버그가 여럿 고쳐졌으니, 예전에 실험해 본 인상이 아니라 1.13.0 이상에서 다시 판단하는 게 맞다.

## 설정

Compose 1.13 릴리스는 **Kotlin 2.2 이상**과 **`compileSdk 37.1`**을 요구한다. FlexBox는 `androidx.compose.foundation:foundation-layout`에 들어 있고, BOM이 이미 가져온다.

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.foundation:foundation-layout")
    implementation("androidx.compose.material3:material3")
}
```

이 글에서 쓰는 import는 다음과 같다.

```kotlin
import androidx.compose.foundation.layout.FlexAlignItems
import androidx.compose.foundation.layout.FlexAlignSelf
import androidx.compose.foundation.layout.FlexBox
import androidx.compose.foundation.layout.FlexDirection
import androidx.compose.foundation.layout.FlexJustifyContent
import androidx.compose.foundation.layout.FlexWrap
```

## FlexBox의 사고방식

CSS의 `display: flex`를 안다면 FlexBox도 이미 아는 셈이다. [개요 문서](https://developer.android.com/develop/adaptive-apps/guides/flexbox)도 CSS에서 영감을 받았다고 적고 있다. 설정을 넣는 곳은 두 군데다.

- **컨테이너** 속성은 `FlexBox`의 `config` 람다에 넣는다. 리시버는 `FlexBoxConfigScope`다.
- **아이템** 속성은 각 자식의 `Modifier.flex { ... }`에 넣는다. 리시버는 `FlexConfigScope`다.

컨테이너는 축과 줄바꿈 규칙을 정한다.

| 컨테이너 (`config`) | 역할 | 기본값 |
|---|---|---|
| `direction(...)` | 주축: `Row`, `RowReverse`, `Column`, `ColumnReverse` | `Row` |
| `wrap(...)` | `NoWrap`, `Wrap`, `WrapReverse` | `NoWrap` |
| `justifyContent(...)` | 주축 방향 공간 배분: `Start`, `Center`, `End`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly` | `Start` |
| `alignItems(...)` | 한 줄 안에서의 교차축 정렬: `Start`, `End`, `Center`, `Stretch`, `Baseline` | `Start` |
| `alignContent(...)` | 여러 줄이 교차축 공간을 나누는 방식 (줄바꿈할 때만) | `Start` |
| `maxItemsInEachLine(n)` | 공간이 남아도 `n`개가 차면 새 줄 시작 (줄바꿈할 때만) | 제한 없음 |
| `rowGap`, `columnGap`, `gap(all)`, `gap(row, column)` | 아이템과 줄 사이 간격 | `0.dp` |

각 아이템은 주축 방향 크기를 스스로 정한다.

| 아이템 (`Modifier.flex`) | 역할 | 기본값 |
|---|---|---|
| `basis(...)` | 남는 공간을 나누기 전의 시작 크기: `FlexBasis.Auto`, `Dp`, 또는 컨테이너 대비 비율 `Float` | `Auto` (최대 intrinsic 크기) |
| `grow(f)` | *남는* 공간에서 가져갈 몫 | `0f` |
| `shrink(f)` | *모자란* 공간에서 내놓을 몫 | `1f` |
| `alignSelf(...)` | 이 아이템만 `alignItems`를 덮어씀 | `Auto` |
| `order(n)` | 화면상 순서. 작을수록 앞, 안정 정렬 | `0` |

[알고리즘](https://developer.android.com/develop/adaptive-apps/guides/flexbox)은 다섯 단계다. `basis`로 각 아이템의 기본 크기를 구하고, `order`로 정렬하고, 기본 크기 + gap이 현재 줄에 들어가는지 보며 줄을 만든다(줄바꿈이 켜져 있으면 새 줄, 아니면 넘쳐서 잘린다). 그다음 줄마다 주축 방향으로 늘리거나 줄이거나 정렬하고, 마지막으로 교차축 방향으로 정렬하거나 늘린다.

[아이템 동작 가이드](https://developer.android.com/develop/adaptive-apps/guides/flexbox/item-behavior)의 규칙 두 개는 외워 두면 좋다. "왜 크기가 이상하지?" 싶은 상황 대부분이 이걸로 설명된다.

1. `grow`는 모든 basis를 더하고 **남은** 공간만 나눈다. 남은 공간이 `E`라면 아이템은 basis에 더해 `(grow / totalGrow) * E`를 받는다. grow하는 아이템이 하나뿐이면 값과 상관없이 `E`를 전부 가져간다.
2. 아이템은 **최소 intrinsic 크기** 아래로 내려가지 않는다. `Text`가 50dp가 필요한데 `basis(10.dp)`를 주면 50dp로 배치된다. `shrink`에도 같은 하한이 적용된다.

## 자주 쓰는 FlowRow 패턴 옮기기

### 1. 줄바꿈되는 칩 한 줄

가장 흔한 Flow 레이아웃은 간격을 두고 줄바꿈되는 칩 묶음이다.

```kotlin
// Before: FlowRow
FlowRow(
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp),
) {
    tags.forEach { tag -> AssistChip(onClick = {}, label = { Text(tag) }) }
}
```

FlexBox에서 줄바꿈은 직접 켜야 하고(기본값이 `NoWrap`), 간격은 arrangement가 아니라 gap이다.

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

`wrap(FlexWrap.Wrap)`을 빼먹는 게 가장 하기 쉬운 실수다. 그러면 `Row`처럼 전부 한 줄에 머문다. 아이템들은 최소 intrinsic 크기까지 줄어들고(`shrink` 기본값이 `1f`라서), 그래도 안 들어가는 부분은 넘쳐서 컨테이너 가장자리에서 잘린다.

### 2. 열 개수가 정해진 같은 너비 그리드

[Flow 레이아웃 가이드](https://developer.android.com/develop/ui/compose/layouts/flow)는 `maxItemsInEachRow`와 `Modifier.weight(1f)`로 같은 크기의 그리드를 만든다. `FlowRow`에서 weight는 줄 단위로 계산된다. 각 아이템은 `weight * (remainingSpace / totalWeight)`를 받는다.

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

FlexBox에서는 `maxItemsInEachLine`과 `grow`를 쓴다. 내용과 상관없이 열 너비를 같게 하려면 모든 아이템의 basis를 0으로 시작해서 줄 전체 너비가 "남는 공간"이 되게 하고, `grow(1f)`로 똑같이 나누면 된다. CSS의 `flex: 1 1 0`과 같은 발상이다.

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

주의할 점이 두 가지 있다. 앞에서 본 최소 intrinsic 규칙 때문에, `basis(0.dp)`가 완벽히 같은 너비를 만드는 건 어떤 아이템도 자기 몫보다 큰 최소 intrinsic 너비를 갖지 않을 때뿐이다. 한 칸에 끊을 수 없는 긴 단어가 있으면 그 칸이 더 넓어진다. 그리고 `FlowRow` 버전과 마찬가지로, 다 채워지지 않은 마지막 줄은 늘어난다. 열 번째 아이템을 추가하면 그 줄에서 grow하는 유일한 아이템이 되어 전체 너비를 차지한다. 3분의 1 너비를 유지하고 싶다면 `grow` 없이 비율 basis(예: `basis(0.3f)`, 컨테이너 주축 크기 대비 비율)를 주고, 사용하는 gap 크기와 함께 결과를 확인하자.

### 3. FlowRow로는 못 하던 것들

옮길 이유는 칩이 아니라 그 주변에 있다.

**아이템별 shrink.** 제목은 공간을 양보하지만 버튼은 절대 줄어들지 않는 헤더 줄:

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

아이템 가이드에도 `Text` 두 개로 정확히 이 동작을 보여 주는 예제가 있다. 컨테이너가 좁아지면 `shrink(1f)`인 아이템은 공간을 내주고, `shrink(0f)`인 아이템은 크기를 유지한다.

**선언 순서를 바꾸지 않고 재배치.** `order(-1)`은 아이템을 앞쪽으로 옮긴다. 1.13 개발 중에 포커스 이동이 화면상 순서를 따르도록 고쳐졌기 때문에, 키보드와 접근성 탐색도 사용자가 보는 순서와 일치한다.

```kotlin
FlexBox {
    Text("World")
    Text("Hello", modifier = Modifier.flex { order(-1) }) // rendered first
}
```

**아이템별 교차축 정렬.** `alignSelf`는 자식 하나에 대해서만 컨테이너의 `alignItems`를 덮어쓴다. `FlexAlignSelf.Baseline`이나 `AlignmentLine`을 받는 오버로드도 있다.

**반응형 설정.** `FlexBoxConfigScope`는 들어오는 `constraints`를 노출하고 `Density`를 상속하며, 이 람다는 컴포지션이 아니라 레이아웃 단계에서 실행된다. 그래서 `BoxWithConstraints` 없이도 사용 가능한 너비에 맞춰 설정을 바꿀 수 있다.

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

자식의 basis가 컨테이너 크기에 따라 달라져야 한다면, `FlexConfigScope`에도 `flexBoxMainAxisMaxPx` 같은 읽기 전용 값이 있다.

## 트레이드오프와 쓰지 말아야 할 때

- **FlexBox는 lazy가 아니다.** 개요 문서가 분명히 말한다. 큰 레이아웃 *안에서* *적은 수의* 아이템을 배치하는 용도다. 긴 목록이나 큰 카탈로그는 계속 `LazyColumn`, `LazyRow`, lazy 그리드를 쓰자.
- **화면 전체 구조는 `Grid`를 보자.** 같은 문서는 전체 화면 레이아웃에는 `Grid`(역시 1.13에서 stable)를 권한다. FlexBox는 그 안의 조각을 위한 도구다.
- **FlowRow는 대체됐을 뿐 제거된 게 아니다.** 릴리스 글은 새 코드에 FlexBox를 권하지만, Flow 레이아웃의 제거 일정은 발표하지 않았다. 지금 당장 모든 `FlowRow`를 다시 쓸 필요는 없다. 화면을 손볼 때, 혹은 shrink·order·아이템별 정렬이 필요할 때 옮기면 된다.
- **기본값이 FlowRow와 다르다.** 기본적으로 줄바꿈 없음, `shrink` 기본값 `1f`(아이템이 줄어들 수 있음), `basis` 기본값은 최대 intrinsic 크기. 옮긴 레이아웃이 이상하면 이 세 가지부터 확인하자.
- **ConstraintLayout 사용자에게도 옮길 이유가 생겼다.** 1.13 릴리스는 `androidx.constraintlayout:constraintlayout-compose`도 deprecated 했고, Compose 네이티브 대안 중 하나로 FlexBox를 꼽았다.

## 정리

- `FlexBox`는 Compose 1.13(BOM `2026.11.01`, Kotlin 2.2+, `compileSdk 37.1`)에서 stable이다. 예전 `ExperimentalFlexBoxApi` opt-in은 지우자.
- 컨테이너 설정은 `config`에, 아이템 설정은 `Modifier.flex`에. 줄바꿈은 기본으로 꺼져 있다.
- `spacedBy`를 쓴 `FlowRow` → `wrap(FlexWrap.Wrap)` + `gap`. `maxItemsInEachRow` + `weight(1f)` → `maxItemsInEachLine` + `basis(0.dp)` + `grow(1f)`.
- `grow`는 남는 공간만 나누고, 어떤 아이템도 최소 intrinsic 크기 아래로 줄지 않는다.
- 옮기는 이유는 새 기능 — shrink 제어, `order`, `alignSelf`, 레이아웃 단계의 반응형 설정 — 이어야 한다. 옮기는 것 자체가 목적일 필요는 없다.

*참고: 코드 조각은 Compose 1.13 공식 FlexBox 가이드와 API 레퍼런스를 따랐지만, 이 글을 위해 직접 컴파일해 보지는 않았다.*

## 참고 자료

- Jetpack Compose November '26 release (Compose 1.13): https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
- Compose Foundation release notes: https://developer.android.com/jetpack/androidx/releases/compose-foundation
- FlexBox overview: https://developer.android.com/develop/adaptive-apps/guides/flexbox
- Get started with FlexBox: https://developer.android.com/develop/adaptive-apps/guides/flexbox/get-started
- Set container behavior: https://developer.android.com/develop/adaptive-apps/guides/flexbox/container-behavior
- Set item behavior: https://developer.android.com/develop/adaptive-apps/guides/flexbox/item-behavior
- `FlexBoxConfigScope` API: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation-layout/interfaces/FlexBoxConfigScope/api
- `FlexConfigScope` API: https://composables.com/jetpack-compose/androidx.compose.foundation/foundation-layout/interfaces/FlexConfigScope/api
- Flow layouts in Compose: https://developer.android.com/develop/ui/compose/layouts/flow
