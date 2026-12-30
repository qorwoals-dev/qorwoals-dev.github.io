---
title: "flutter_staggered_grid_view 0.9: keep masonry card state across inserts with findChildIndexCallback"
tags: [flutter, flutter-staggered-grid-view, slivers, widget-state]
---

A masonry feed is the classic place for this bug. A user expands a card, likes a photo or starts an animation, new content arrives at the top, and the state jumps to a different card or disappears. Lazy lists and grids in Flutter tie element state to an *index* unless you tell them how to follow a *key*. `ListView.builder` and `GridView.builder` have had a parameter for that for a while: `findChildIndexCallback`. Until last week, the masonry constructors in `flutter_staggered_grid_view` did not.

Version 0.9.0, published on pub.dev on 2026-12-24, adds `findChildIndexCallback` to `MasonryGridView.builder`, `.count` and `.extent`, and to `SliverMasonryGrid.count` and `.extent`. The same release changes how `AlignedGridView` builds its rows and fixes `addAutomaticKeepAlives` and `addRepaintBoundaries`, which that widget used to ignore. With about 1.5 million downloads in the last 30 days (pub.dev score API), many apps will pick this up in a routine upgrade.

This post shows the three ways a masonry feed can behave when an item is inserted at the top, measured with `flutter test`. It also shows why `AlignedGridView` still cannot keep state across rows, and one behaviour change in 0.9.0 that can surprise you if you passed `addAutomaticKeepAlives: false`.

## Background: why lazy grids lose state

A lazy sliver (`SliverList`, `SliverGrid`, `SliverMasonryGrid`) does not reconcile its children like a `Column` does. Its element, `SliverMultiBoxAdaptorElement`, keeps a map from **index** to child element. On rebuild it asks the delegate for the widget at each index that is currently alive and tries to update the old element at that index with it. If the new widget has a different key, the old element is thrown away and a new one is inflated. If neither widget has a key, the old state is simply reused for whatever item is now at that index.

`SliverChildBuilderDelegate.findChildIndexCallback` is the escape hatch. Before updating, the element looks at the key of every live child and asks the delegate for its new index. If the callback returns a different index, the element (and its `State`) moves there. The Flutter API docs describe the callback as "Called to find the new index of a child based on its key in case of reordering", and warn that without it a child "may not map to its existing RenderObject" when the order changes, which "may result in state-loss".

Before 0.9.0, the convenience constructors of `MasonryGridView` built a `SliverChildBuilderDelegate` internally and gave you no way to pass the callback. You could only get it through `MasonryGridView.custom` or the plain `SliverMasonryGrid` constructor with your own delegate (shown below).

## What 0.9.0 changes

From the 0.9.0 changelog:

- **Added:** `findChildIndexCallback` on the builder, count and extent constructors of `MasonryGridView`, and on the count and extent constructors of `SliverMasonryGrid`, "to keep the state of the items with a key when their index changes, like `ListView.builder`".
- **Changed:** `AlignedGridView` and `SliverAlignedGrid` build one child per row, which includes the spacing before it, instead of separate children for rows and spacings.
- **Fixed:** `addAutomaticKeepAlives` and `addRepaintBoundaries` were ignored by `AlignedGridView` and `SliverAlignedGrid`. Semantic indexes are now those of the items, not of rows and spacings. `StaggeredGrid` reports a real intrinsic size, so it no longer collapses in an `IntrinsicHeight`. A few dry-layout and spacing fixes, and `SliverAlignedGrid` no longer needs a `Scrollable` ancestor.

Comparing the 0.8.0 and 0.9.0 archives confirms the shape of the masonry change. Each constructor gets a new `ChildIndexGetter? findChildIndexCallback` parameter and forwards it to the `SliverChildBuilderDelegate` it creates. Nothing in the render object changed for this feature. The masonry layout already re-checks cached tile placements against the children's extents, as you will see below.

## Setup

Everything below ran with Flutter 3.50.4 stable (Dart 3.14.4) in two projects created with `flutter create --empty`, one pinned to each version. Only `flutter test` was used, no device.

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_staggered_grid_view: 0.9.0
```

The test card has one piece of local UI state, `expanded`, and counts how many `State` objects have been created:

```dart
import 'package:flutter/widgets.dart';

/// A card with local UI state: whether it is expanded.
class FeedCard extends StatefulWidget {
  const FeedCard({super.key, required this.id});

  final int id;

  @override
  State<FeedCard> createState() => FeedCardState();
}

class FeedCardState extends State<FeedCard> {
  static int created = 0;
  bool expanded = false;

  @override
  void initState() {
    super.initState();
    created++;
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => setState(() => expanded = !expanded),
      child: SizedBox(
        height: (expanded ? 200.0 : 80.0) + widget.id % 3 * 20,
        child: Text('card ${widget.id}'),
      ),
    );
  }
}
```

## Three ways to insert at the top

The test builds a two-column `MasonryGridView.count` with cards 1–4, expands card 2, then rebuilds with card 0 inserted at the top. It runs three variants: no keys, `ValueKey`s only, and `ValueKey`s plus the new callback.

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_staggered_grid_view/flutter_staggered_grid_view.dart';
import 'package:flutter_test/flutter_test.dart';

import 'feed_card.dart';

enum Mode { noKey, keyOnly, keyAndCallback }

Widget feed(List<int> ids, Mode mode) {
  return Directionality(
    textDirection: TextDirection.ltr,
    child: MasonryGridView.count(
      crossAxisCount: 2,
      itemCount: ids.length,
      findChildIndexCallback: mode == Mode.keyAndCallback
          ? (key) {
              final index = ids.indexOf((key as ValueKey<int>).value);
              return index < 0 ? null : index;
            }
          : null,
      itemBuilder: (context, index) => FeedCard(
        key: mode == Mode.noKey ? null : ValueKey(ids[index]),
        id: ids[index],
      ),
    ),
  );
}

List<String> expandedCards(WidgetTester tester) => [
      for (final state in tester.stateList<FeedCardState>(find.byType(FeedCard)))
        if (state.expanded) 'card ${state.widget.id}',
    ];

void main() {
  for (final mode in Mode.values) {
    testWidgets('insert at the top, $mode', (tester) async {
      FeedCardState.created = 0;
      await tester.pumpWidget(feed([1, 2, 3, 4], mode));
      await tester.tap(find.text('card 2'));
      await tester.pump();
      final before = FeedCardState.created;

      await tester.pumpWidget(feed([0, 1, 2, 3, 4], mode));

      print('$mode: expanded=${expandedCards(tester)}, '
          'new states=${FeedCardState.created - before}');
    });
  }
}
```

Output on 0.9.0:

```text
Mode.noKey: expanded=[card 1], new states=1
Mode.keyOnly: expanded=[], new states=5
Mode.keyAndCallback: expanded=[card 2], new states=1
```

Each line is a different bug, or the fix:

- **No keys.** Only one new `State` is created (for the new last index), so nothing looks expensive. But the expanded state stayed at index 1, which now holds card 1. The wrong card is expanded. This is the quiet failure, because nothing throws and the UI still looks plausible.
- **Keys, no callback.** Every live element at a shifted index has a key mismatch, so all of them are replaced: five new states for one inserted item. The expansion is gone. Any controller, animation or text field inside those cards would be reset too.
- **Keys and callback.** The existing four states move to their new indexes, only card 0 gets a new state, and card 2 is still expanded.

The callback in the test returns `ids.indexOf(...)`, which is linear. The element calls it once per live keyed child on every rebuild, so for a long feed it is worth keeping a `Map` from id to index next to the list. Return `null` for a key that is no longer in the list, as the API docs ask. That element is then not moved, and it is replaced by whatever item now sits at its old index.

## The layout follows the state

A fair question for a masonry layout is whether moving elements confuses the tile placement, because a masonry tile's position depends on every tile before it. `SliverMasonryGrid` keeps a placement cache and validates each cached tile against the child's actual extent before trusting it. This test prints the tile geometry before and after the insert:

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_test/flutter_test.dart';

import 'masonry_state_test.dart' show Mode, feed;

void main() {
  testWidgets('tiles are placed again after the insert', (tester) async {
    void printTiles(String label, List<int> ids) {
      for (final id in ids) {
        final rect = tester.getRect(find.byKey(ValueKey(id)));
        print('$label card $id: column ${rect.left ~/ 400}, '
            'top ${rect.top}, height ${rect.height}');
      }
    }

    await tester.pumpWidget(feed([1, 2, 3, 4], Mode.keyAndCallback));
    await tester.tap(find.text('card 2'));
    await tester.pump();
    printTiles('before', [1, 2, 3, 4]);

    await tester.pumpWidget(feed([0, 1, 2, 3, 4], Mode.keyAndCallback));
    printTiles('after ', [0, 1, 2, 3, 4]);
  });
}
```

```text
before card 1: column 0, top 0.0, height 100.0
before card 2: column 1, top 0.0, height 240.0
before card 3: column 0, top 100.0, height 80.0
before card 4: column 0, top 180.0, height 100.0
after  card 0: column 0, top 0.0, height 80.0
after  card 1: column 1, top 0.0, height 100.0
after  card 2: column 0, top 80.0, height 240.0
after  card 3: column 1, top 100.0, height 80.0
after  card 4: column 1, top 180.0, height 100.0
```

Card 2 kept its expanded height (240) and moved from column 1 to column 0, under the new card 0, which is where a fresh masonry layout puts it. The state follows the item and the layout is recomputed around it. Keep this in mind for UX: with masonry, inserting one item can move *every* card to a different column. The state now survives that, but the visual jump does not go away.

## The pitfall: the key must be on the top-level widget

The delegate only sees the key of the widget your `itemBuilder` returns. It reads `child.key` and wraps the child in a `KeyedSubtree` with a salted copy of that key. If you return `Padding(child: FeedCard(key: ...))`, the outer `Padding` has no key and the callback is never consulted for that child. I checked this with the same insert: with the key nested inside a `Padding`, card 2's state was not preserved. Put the key on the outermost widget you return, or wrap the subtree in a `KeyedSubtree(key: ...)` yourself.

## Already on 0.8.0? Use the custom delegate

The callback is not new in Flutter. It is only new on these constructors. On 0.8.0 the same behaviour is available through `MasonryGridView.custom`:

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_staggered_grid_view/flutter_staggered_grid_view.dart';
import 'package:flutter_test/flutter_test.dart';

import 'feed_card.dart';

Widget feed(List<int> ids) {
  return Directionality(
    textDirection: TextDirection.ltr,
    child: MasonryGridView.custom(
      gridDelegate: const SliverSimpleGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
      ),
      childrenDelegate: SliverChildBuilderDelegate(
        (context, index) => FeedCard(key: ValueKey(ids[index]), id: ids[index]),
        childCount: ids.length,
        findChildIndexCallback: (key) {
          final index = ids.indexOf((key as ValueKey<int>).value);
          return index < 0 ? null : index;
        },
      ),
    ),
  );
}

void main() {
  testWidgets('0.8.0: custom delegate with findChildIndexCallback',
      (tester) async {
    FeedCardState.created = 0;
    await tester.pumpWidget(feed([1, 2, 3, 4]));
    await tester.tap(find.text('card 2'));
    await tester.pump();

    await tester.pumpWidget(feed([0, 1, 2, 3, 4]));
    final expanded = tester
        .stateList<FeedCardState>(find.byType(FeedCard))
        .where((state) => state.expanded)
        .map((state) => state.widget.id);
    print('expanded=$expanded, states created=${FeedCardState.created}');
  });
}
```

```text
expanded=(2), states created=5
```

That is four initial states plus one for card 0, and card 2 stays expanded. Passing `findChildIndexCallback` directly to `MasonryGridView.count` on 0.8.0 does not compile:

```text
  error • The named parameter 'findChildIndexCallback' isn't defined. Try correcting the name to an existing named parameter's name, or defining a named parameter with the name 'findChildIndexCallback' • test/masonry_state_test.dart:15:7 • undefined_named_parameter
```

So if you publish a package that uses the new parameter, raise the lower bound to `^0.9.0`.

## AlignedGridView: state is per row

`AlignedGridView` did not get the callback, and the 0.9.0 source explains why. The aligned grid is a `SliverList` whose children are **rows**. Each row is a `UniformTrack` holding `crossAxisCount` items. In 0.9.0 each item is wrapped in an `IndexedSemantics` keyed by a `ValueKey` of the item's key, with the comment "The state of an item with a key follows it in its row." Within a row, keyed items are matched like children of any multi-child widget. Across rows there is no matching, because the list only knows row indexes.

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_staggered_grid_view/flutter_staggered_grid_view.dart';
import 'package:flutter_test/flutter_test.dart';

import 'feed_card.dart';

Widget feed(List<int> ids) {
  return Directionality(
    textDirection: TextDirection.ltr,
    child: AlignedGridView.count(
      crossAxisCount: 2,
      itemCount: ids.length,
      itemBuilder: (context, index) =>
          FeedCard(key: ValueKey(ids[index]), id: ids[index]),
    ),
  );
}

void main() {
  testWidgets('AlignedGridView keeps state only inside a row', (tester) async {
    State stateOf(int id) => tester.state(find.byKey(ValueKey(id)));

    await tester.pumpWidget(feed([1, 2, 3, 4]));
    final before = {for (final id in [1, 2, 3, 4]) id: stateOf(id)};

    await tester.pumpWidget(feed([0, 1, 2, 3, 4]));
    for (final id in [1, 2, 3, 4]) {
      print('card $id kept: ${identical(before[id], stateOf(id))}');
    }
  });
}
```

```text
card 1 kept: true
card 2 kept: false
card 3 kept: true
card 4 kept: false
```

With two columns, inserting one item at the top moves card 1 from index 0 to 1 (same row) and card 3 from 2 to 3 (same row), so they keep their state. Cards 2 and 4 cross into the next row and get new states. The output was identical on 0.8.0 and 0.9.0. If your aligned grid has per-item state that must survive inserts, keep that state outside the card (for example, a set of expanded ids in your model or state-management layer) instead of in the card's `State`.

## Behaviour change: addAutomaticKeepAlives now works

In 0.8.0, `AlignedGridView` accepted `addAutomaticKeepAlives` and `addRepaintBoundaries` but built its row list with the delegate defaults, so both were effectively always `true`. 0.9.0 passes them through, now per row. That matters if your cards use `AutomaticKeepAliveClientMixin`:

```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_staggered_grid_view/flutter_staggered_grid_view.dart';
import 'package:flutter_test/flutter_test.dart';

final disposed = <int>[];

class KeptCard extends StatefulWidget {
  const KeptCard({super.key, required this.id});

  final int id;

  @override
  State<KeptCard> createState() => _KeptCardState();
}

class _KeptCardState extends State<KeptCard>
    with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true;

  @override
  void dispose() {
    disposed.add(widget.id);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    super.build(context);
    return SizedBox(height: 100, child: Text('card ${widget.id}'));
  }
}

void main() {
  for (final keepAlives in [true, false]) {
    testWidgets('addAutomaticKeepAlives: $keepAlives', (tester) async {
      disposed.clear();
      final controller = ScrollController();
      await tester.pumpWidget(Directionality(
        textDirection: TextDirection.ltr,
        child: AlignedGridView.count(
          controller: controller,
          crossAxisCount: 2,
          itemCount: 200,
          addAutomaticKeepAlives: keepAlives,
          itemBuilder: (context, index) => KeptCard(id: index),
        ),
      ));
      // The cards built for the first frame, including the cache extent.
      final firstScreen = tester
          .widgetList<KeptCard>(find.byType(KeptCard, skipOffstage: false))
          .map((card) => card.id)
          .toSet();

      controller.jumpTo(5000);
      await tester.pump();
      final lost = disposed.where(firstScreen.contains).length;
      print('addAutomaticKeepAlives: $keepAlives -> '
          '$lost of ${firstScreen.length} first-screen cards disposed');
    });
  }
}
```

On 0.8.0:

```text
addAutomaticKeepAlives: true -> 0 of 18 first-screen cards disposed
addAutomaticKeepAlives: false -> 0 of 18 first-screen cards disposed
```

On 0.9.0:

```text
addAutomaticKeepAlives: true -> 0 of 18 first-screen cards disposed
addAutomaticKeepAlives: false -> 18 of 18 first-screen cards disposed
```

If you set `addAutomaticKeepAlives: false` on an aligned grid at some point (perhaps copied from a `ListView` that needed it) and your cards still kept their state, that was only because the flag was ignored. After upgrading, those cards are disposed when they scroll out of the cache extent. Search your code for `addAutomaticKeepAlives: false` near `AlignedGridView` and `SliverAlignedGrid` before you bump the version. Because keep-alive is now per row, one card that wants to be kept alive also keeps the other cards in its row.

## Trade-offs and limitations

- **Keys are required.** The callback only helps children with keys, and only keys on the widget returned by the builder.
- **Only live children move.** The callback applies to elements that currently exist. Items that were scrolled away and garbage-collected have no state to carry over unless they are kept alive.
- **Masonry reflow is still visible.** State survives, but tiles can change columns on any insert above them.
- **Aligned grids are row-based.** No callback, and per-item state crosses rows only if you store it outside the widget.
- **What I did not test.** The changelog's intrinsic-size, dry-layout, semantics and spacing fixes are cited from the changelog only. All runs used the test renderer in an 800×600 test view, not a device, and there was no scrolling-performance measurement.

## Takeaways

1. On `flutter_staggered_grid_view` 0.9.0, any masonry feed whose items have local state and can be inserted, removed or reordered should pass `findChildIndexCallback` and put a key on the item widget.
2. Without keys the state silently attaches to the wrong item. With keys but no callback, every shifted item is rebuilt from scratch.
3. On 0.8.0, use `MasonryGridView.custom` with your own `SliverChildBuilderDelegate` to get the same result.
4. `AlignedGridView` keeps keyed state only within a row. Hoist state out of the card if it must survive inserts.
5. Before upgrading, check for `addAutomaticKeepAlives: false` on aligned grids: 0.9.0 now honours it.

## References

- flutter_staggered_grid_view changelog (0.9.0, 0.8.0): https://pub.dev/packages/flutter_staggered_grid_view/changelog
- flutter_staggered_grid_view package page: https://pub.dev/packages/flutter_staggered_grid_view
- `MasonryGridView.builder` API docs (0.9.0, including `findChildIndexCallback`): https://pub.dev/documentation/flutter_staggered_grid_view/latest/flutter_staggered_grid_view/MasonryGridView/MasonryGridView.builder.html
- `AlignedGridView` API docs: https://pub.dev/documentation/flutter_staggered_grid_view/latest/flutter_staggered_grid_view/AlignedGridView-class.html
- `SliverChildBuilderDelegate.findChildIndexCallback`: https://api.flutter.dev/flutter/widgets/SliverChildBuilderDelegate/findChildIndexCallback.html
- `ListView.builder` (same parameter in the framework): https://api.flutter.dev/flutter/widgets/ListView/ListView.builder.html
- `AutomaticKeepAliveClientMixin`: https://api.flutter.dev/flutter/widgets/AutomaticKeepAliveClientMixin-mixin.html
