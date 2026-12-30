---
title: "flutter_staggered_grid_view 0.9: findChildIndexCallback으로 맨 위에 아이템이 추가돼도 masonry 카드 상태 지키기"
tags: [flutter, flutter-staggered-grid-view, slivers, widget-state]
english_post: /blog/flutter-staggered-grid-view-0-9-find-child-index-callback/
---

masonry 피드는 이 버그가 가장 자주 나오는 곳입니다. 사용자가 카드를 펼치거나, 사진에 좋아요를 누르거나, 애니메이션을 시작했는데 맨 위에 새 콘텐츠가 들어오면 그 상태가 다른 카드로 옮겨 가거나 사라집니다. Flutter의 lazy 리스트와 그리드는 *key*를 따라가는 방법을 알려 주지 않는 한 element 상태를 *index*에 묶어 둡니다. `ListView.builder`와 `GridView.builder`에는 이를 위한 파라미터 `findChildIndexCallback`이 오래전부터 있었습니다. 하지만 지난주까지 `flutter_staggered_grid_view`의 masonry 생성자에는 없었습니다.

2026-12-24에 pub.dev에 올라온 0.9.0은 `MasonryGridView.builder`, `.count`, `.extent`와 `SliverMasonryGrid.count`, `.extent`에 `findChildIndexCallback`을 추가했습니다. 같은 릴리스에서 `AlignedGridView`가 행을 만드는 방식이 바뀌었고, 이 위젯이 무시하던 `addAutomaticKeepAlives`와 `addRepaintBoundaries`도 이제 제대로 동작합니다. pub.dev score API 기준 최근 30일 다운로드가 약 150만 회이니, 일상적인 업그레이드로 이 버전을 받게 될 앱이 많을 것입니다.

이 글에서는 맨 위에 아이템을 하나 넣었을 때 masonry 피드가 보일 수 있는 세 가지 동작을 `flutter test`로 직접 측정합니다. 이어서 `AlignedGridView`가 왜 여전히 행을 넘어서는 상태를 지키지 못하는지, 그리고 `addAutomaticKeepAlives: false`를 넘기고 있었다면 0.9.0에서 놀랄 수 있는 동작 변화 하나를 살펴봅니다.

## 배경: lazy 그리드는 왜 상태를 잃는가

lazy sliver(`SliverList`, `SliverGrid`, `SliverMasonryGrid`)는 `Column`처럼 자식을 비교하지 않습니다. 이들의 element인 `SliverMultiBoxAdaptorElement`는 **index**에서 자식 element로 가는 map을 들고 있습니다. 다시 빌드할 때는 현재 살아 있는 각 index에 대해 delegate에 위젯을 요청하고, 그 index의 기존 element를 새 위젯으로 업데이트하려고 합니다. 새 위젯의 key가 다르면 기존 element는 버려지고 새 element가 만들어집니다. 양쪽 위젯 모두 key가 없으면, 기존 상태는 그 index에 지금 놓인 아이템에 그대로 재사용됩니다.

`SliverChildBuilderDelegate.findChildIndexCallback`이 바로 이 문제의 탈출구입니다. element는 업데이트 전에 살아 있는 모든 자식의 key를 보고 delegate에 새 index를 묻습니다. 콜백이 다른 index를 돌려주면 element(와 그 `State`)가 그 자리로 옮겨 갑니다. Flutter API 문서는 이 콜백을 "Called to find the new index of a child based on its key in case of reordering"이라고 설명하고, 콜백이 없으면 순서가 바뀔 때 자식이 "may not map to its existing RenderObject"이며 이는 "may result in state-loss"라고 경고합니다.

0.9.0 이전에는 `MasonryGridView`의 편의 생성자가 내부에서 `SliverChildBuilderDelegate`를 만들면서 이 콜백을 넘길 방법을 주지 않았습니다. 콜백을 쓰려면 `MasonryGridView.custom`이나 일반 `SliverMasonryGrid` 생성자에 직접 만든 delegate를 넘겨야 했습니다(아래에서 보여 줍니다).

## 0.9.0에서 바뀐 것

0.9.0 changelog의 내용입니다.

- **Added:** `MasonryGridView`의 builder, count, extent 생성자와 `SliverMasonryGrid`의 count, extent 생성자에 `findChildIndexCallback`이 추가되었습니다. 목적은 "to keep the state of the items with a key when their index changes, like `ListView.builder`"입니다.
- **Changed:** `AlignedGridView`와 `SliverAlignedGrid`가 행과 간격을 별도의 자식으로 만들던 방식에서, 앞쪽 간격을 포함한 행 하나당 자식 하나를 만드는 방식으로 바뀌었습니다.
- **Fixed:** `AlignedGridView`와 `SliverAlignedGrid`가 `addAutomaticKeepAlives`와 `addRepaintBoundaries`를 무시하던 문제가 고쳐졌습니다. semantic index도 이제 행과 간격이 아니라 아이템 기준입니다. `StaggeredGrid`가 실제 intrinsic 크기를 보고하므로 `IntrinsicHeight` 안에서 더 이상 0으로 접히지 않습니다. 그 밖에 dry layout과 간격 관련 수정이 몇 가지 있고, `SliverAlignedGrid`는 더 이상 `Scrollable` 조상이 필요 없습니다.

0.8.0과 0.9.0 아카이브를 비교해 보면 masonry 쪽 변경의 형태가 확인됩니다. 각 생성자에 `ChildIndexGetter? findChildIndexCallback` 파라미터가 새로 생겼고, 생성자가 만드는 `SliverChildBuilderDelegate`에 그대로 전달됩니다. 이 기능을 위해 render object가 바뀐 부분은 없습니다. 아래에서 보듯이 masonry 레이아웃은 원래부터 캐시해 둔 타일 배치를 자식의 extent와 다시 대조합니다.

## 실험 환경

아래 내용은 모두 Flutter 3.50.4 stable(Dart 3.14.4)에서 `flutter create --empty`로 만든 프로젝트 두 개에서 실행했습니다. 각각 한 버전에 고정했고, 기기 없이 `flutter test`만 사용했습니다.

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_staggered_grid_view: 0.9.0
```

테스트용 카드는 `expanded`라는 로컬 UI 상태 하나를 가지고, 지금까지 만들어진 `State` 객체 수를 셉니다.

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

## 맨 위에 넣는 세 가지 방법

이 테스트는 카드 1–4로 2열 `MasonryGridView.count`를 만들고, 카드 2를 펼친 뒤, 맨 위에 카드 0을 넣어 다시 빌드합니다. key 없음, `ValueKey`만, `ValueKey`와 새 콜백을 함께 쓰는 세 가지 경우를 실행합니다.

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

0.9.0에서의 출력입니다.

```text
Mode.noKey: expanded=[card 1], new states=1
Mode.keyOnly: expanded=[], new states=5
Mode.keyAndCallback: expanded=[card 2], new states=1
```

각 줄은 서로 다른 버그이거나, 그 해결책입니다.

- **key 없음.** 새 `State`는 하나(새로 생긴 마지막 index)만 만들어지므로 비용이 커 보이지 않습니다. 하지만 펼침 상태는 index 1에 남아 있고, 그 자리에는 이제 카드 1이 있습니다. 엉뚱한 카드가 펼쳐집니다. 예외도 없고 UI도 그럴듯해 보이니 가장 조용한 실패입니다.
- **key는 있고 콜백은 없음.** 밀려난 index의 살아 있는 element는 모두 key가 맞지 않아 교체됩니다. 아이템 하나를 넣었는데 새 상태가 5개 생깁니다. 펼침 상태는 사라집니다. 카드 안에 controller, 애니메이션, 텍스트 필드가 있었다면 그것도 모두 초기화됩니다.
- **key와 콜백 모두 있음.** 기존 상태 4개가 새 index로 옮겨 가고, 카드 0만 새 상태를 받으며, 카드 2는 계속 펼쳐져 있습니다.

테스트의 콜백은 `ids.indexOf(...)`를 돌려주므로 선형 시간입니다. element는 매 rebuild마다 살아 있는 key 달린 자식 하나당 한 번씩 이 콜백을 호출하므로, 긴 피드라면 리스트 옆에 id에서 index로 가는 `Map`을 두는 편이 좋습니다. 리스트에서 사라진 key에는 API 문서가 요구하는 대로 `null`을 돌려주세요. 그러면 그 element는 옮겨지지 않고, 원래 index에 지금 놓인 아이템으로 교체됩니다.

## 레이아웃도 상태를 따라간다

masonry 레이아웃이라면 element를 옮길 때 타일 배치가 꼬이지 않는지 물어볼 만합니다. masonry 타일의 위치는 앞에 있는 모든 타일에 따라 달라지기 때문입니다. `SliverMasonryGrid`는 배치 캐시를 두고, 캐시된 타일을 믿기 전에 자식의 실제 extent와 대조합니다. 다음 테스트는 아이템을 넣기 전후의 타일 위치를 출력합니다.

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

카드 2는 펼쳐진 높이(240)를 유지한 채 1열에서 0열로, 새 카드 0 아래로 옮겨 갔습니다. 처음부터 masonry 레이아웃을 새로 계산해도 이 자리에 놓입니다. 상태는 아이템을 따라가고, 레이아웃은 그 주변으로 다시 계산됩니다. UX 측면에서 기억해 둘 점이 있습니다. masonry에서는 아이템 하나를 넣는 것만으로 *모든* 카드의 열이 바뀔 수 있습니다. 이제 상태는 살아남지만, 화면이 튀는 현상까지 사라지지는 않습니다.

## 함정: key는 최상위 위젯에 있어야 한다

delegate는 `itemBuilder`가 돌려준 위젯의 key만 봅니다. `child.key`를 읽고, 자식을 그 key의 salted 사본을 가진 `KeyedSubtree`로 감쌉니다. `Padding(child: FeedCard(key: ...))`를 돌려주면 바깥 `Padding`에 key가 없으므로 그 자식에 대해서는 콜백이 호출되지 않습니다. 같은 삽입으로 확인해 보니, key를 `Padding` 안쪽에 두었을 때는 카드 2의 상태가 유지되지 않았습니다. 돌려주는 가장 바깥 위젯에 key를 두거나, 직접 `KeyedSubtree(key: ...)`로 감싸세요.

## 아직 0.8.0이라면: custom delegate

콜백 자체는 Flutter에 원래 있던 기능이고, 이 생성자들에 새로 생겼을 뿐입니다. 0.8.0에서도 `MasonryGridView.custom`으로 같은 동작을 얻을 수 있습니다.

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

처음 상태 4개와 카드 0의 상태 1개이고, 카드 2는 계속 펼쳐져 있습니다. 0.8.0에서 `MasonryGridView.count`에 `findChildIndexCallback`을 바로 넘기면 컴파일되지 않습니다.

```text
  error • The named parameter 'findChildIndexCallback' isn't defined. Try correcting the name to an existing named parameter's name, or defining a named parameter with the name 'findChildIndexCallback' • test/masonry_state_test.dart:15:7 • undefined_named_parameter
```

따라서 새 파라미터를 쓰는 패키지를 배포한다면 하한을 `^0.9.0`으로 올려야 합니다.

## AlignedGridView: 상태는 행 단위

`AlignedGridView`에는 콜백이 추가되지 않았고, 그 이유는 0.9.0 소스에서 알 수 있습니다. aligned 그리드는 자식이 **행**인 `SliverList`입니다. 각 행은 `crossAxisCount`개의 아이템을 담은 `UniformTrack`입니다. 0.9.0에서는 각 아이템을 아이템 key의 `ValueKey`를 key로 가진 `IndexedSemantics`로 감싸며, 소스 주석에는 "The state of an item with a key follows it in its row."라고 적혀 있습니다. 한 행 안에서는 key 달린 아이템이 일반 multi-child 위젯의 자식처럼 매칭됩니다. 하지만 리스트는 행 index만 알기 때문에 행을 넘어서는 매칭은 없습니다.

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

2열에서 맨 위에 아이템 하나를 넣으면, 카드 1은 index 0에서 1로(같은 행), 카드 3은 2에서 3으로(같은 행) 움직이므로 상태를 유지합니다. 카드 2와 4는 다음 행으로 넘어가면서 새 상태를 받습니다. 출력은 0.8.0과 0.9.0에서 똑같았습니다. aligned 그리드에서 아이템별 상태가 삽입 후에도 살아남아야 한다면, 그 상태를 카드의 `State`가 아니라 카드 바깥(예: 모델이나 상태 관리 계층의 펼쳐진 id 집합)에 두세요.

## 동작 변화: addAutomaticKeepAlives가 이제 동작한다

0.8.0의 `AlignedGridView`는 `addAutomaticKeepAlives`와 `addRepaintBoundaries`를 받기는 했지만, 행 리스트를 delegate 기본값으로 만들었기 때문에 둘 다 사실상 항상 `true`였습니다. 0.9.0은 이 값을 이제 행 단위로 전달합니다. 카드가 `AutomaticKeepAliveClientMixin`을 쓴다면 이 차이가 중요합니다.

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

0.8.0에서:

```text
addAutomaticKeepAlives: true -> 0 of 18 first-screen cards disposed
addAutomaticKeepAlives: false -> 0 of 18 first-screen cards disposed
```

0.9.0에서:

```text
addAutomaticKeepAlives: true -> 0 of 18 first-screen cards disposed
addAutomaticKeepAlives: false -> 18 of 18 first-screen cards disposed
```

어느 시점에 aligned 그리드에 `addAutomaticKeepAlives: false`를 넣었는데(예를 들어 그 설정이 필요했던 `ListView`에서 복사해 왔는데) 카드 상태가 그대로 유지되고 있었다면, 그건 플래그가 무시되고 있었기 때문일 뿐입니다. 업그레이드하면 그런 카드는 cache extent 밖으로 스크롤될 때 dispose됩니다. 버전을 올리기 전에 `AlignedGridView`와 `SliverAlignedGrid` 근처의 `addAutomaticKeepAlives: false`를 검색해 보세요. 또 keep-alive가 이제 행 단위이므로, keep-alive를 원하는 카드 하나가 같은 행의 다른 카드까지 살려 둡니다.

## 트레이드오프와 한계

- **key가 필요합니다.** 콜백은 key가 있는 자식에게만, 그리고 builder가 돌려준 위젯에 붙은 key에만 도움이 됩니다.
- **살아 있는 자식만 옮겨집니다.** 콜백은 현재 존재하는 element에만 적용됩니다. 스크롤로 밀려나 정리된 아이템은 keep-alive가 아닌 한 옮길 상태가 없습니다.
- **masonry 재배치는 여전히 눈에 보입니다.** 상태는 살아남지만, 위쪽에 삽입이 일어나면 타일의 열이 바뀔 수 있습니다.
- **aligned 그리드는 행 기반입니다.** 콜백이 없고, 아이템별 상태가 행을 넘어 살아남으려면 위젯 바깥에 저장해야 합니다.
- **테스트하지 않은 것.** changelog의 intrinsic 크기, dry layout, semantics, 간격 수정은 changelog만 근거로 인용했습니다. 모든 실행은 기기가 아니라 800×600 테스트 뷰의 테스트 렌더러에서 했고, 스크롤 성능은 측정하지 않았습니다.

## 정리

1. `flutter_staggered_grid_view` 0.9.0에서, 아이템에 로컬 상태가 있고 삽입·삭제·재정렬이 일어날 수 있는 masonry 피드라면 `findChildIndexCallback`을 넘기고 아이템 위젯에 key를 다세요.
2. key가 없으면 상태가 조용히 엉뚱한 아이템에 붙습니다. key는 있지만 콜백이 없으면 밀려난 아이템이 모두 처음부터 다시 만들어집니다.
3. 0.8.0에서는 직접 만든 `SliverChildBuilderDelegate`를 `MasonryGridView.custom`에 넘기면 같은 결과를 얻습니다.
4. `AlignedGridView`는 key 달린 상태를 한 행 안에서만 지킵니다. 삽입 후에도 살아남아야 하는 상태는 카드 밖으로 끌어올리세요.
5. 업그레이드 전에 aligned 그리드의 `addAutomaticKeepAlives: false`를 확인하세요. 0.9.0부터는 이 값이 실제로 적용됩니다.

## 참고 자료

- flutter_staggered_grid_view changelog (0.9.0, 0.8.0): https://pub.dev/packages/flutter_staggered_grid_view/changelog
- flutter_staggered_grid_view 패키지 페이지: https://pub.dev/packages/flutter_staggered_grid_view
- `MasonryGridView.builder` API 문서 (0.9.0, `findChildIndexCallback` 포함): https://pub.dev/documentation/flutter_staggered_grid_view/latest/flutter_staggered_grid_view/MasonryGridView/MasonryGridView.builder.html
- `AlignedGridView` API 문서: https://pub.dev/documentation/flutter_staggered_grid_view/latest/flutter_staggered_grid_view/AlignedGridView-class.html
- `SliverChildBuilderDelegate.findChildIndexCallback`: https://api.flutter.dev/flutter/widgets/SliverChildBuilderDelegate/findChildIndexCallback.html
- `ListView.builder` (프레임워크의 같은 파라미터): https://api.flutter.dev/flutter/widgets/ListView/ListView.builder.html
- `AutomaticKeepAliveClientMixin`: https://api.flutter.dev/flutter/widgets/AutomaticKeepAliveClientMixin-mixin.html
