---
title: "Compose 1.13에서 value 기반 TextField가 deprecated 됐다: TextFieldState로 옮기는 실전 가이드"
tags: [android, jetpack-compose, kotlin, textfield]
english_post: /blog/compose-state-based-text-fields/
---

Jetpack Compose로 로그인 화면을 한 번이라도 만들어 봤다면 아마 이런 코드를 써 봤을 거다.

```kotlin
var text by remember { mutableStateOf("") }
TextField(value = text, onValueChange = { text = it })
```

Compose 1.13(2026년 11월 릴리스, BOM `2026.11.01`)부터 이 패턴은 퇴장 수순에 들어갔다. value 기반 `BasicTextField`, Material 2 `TextField`, 그리고 `VisualTransformation`이 deprecated 되었고, 그 자리를 `TextFieldState`를 받는 텍스트 필드가 대신한다. Material 3의 value 기반 `TextField`는 *아직* deprecated는 아니지만, 공식 가이드는 지금 state 기반으로 옮기라고 권한다.

이 글에서는 API가 왜 바뀌었는지, 새 구성 요소들이 어떻게 맞물리는지, 그리고 실제 앱에서 자주 쓰는 패턴을 어떻게 옮기는지 정리해 본다.

## 배경: `value` + `onValueChange`가 뭐가 문제였나

value 기반 API는 평범한 단방향 데이터 흐름처럼 보인다. 필드는 `value`를 보여 주고, 사용자가 입력하면 새 값을 `onValueChange`로 넘긴다. 우리가 그 값을 저장하면 리컴포지션이 일어나고 필드가 새 값을 그린다.

문제는 텍스트 필드가 평범한 위젯이 아니라는 점이다. 소프트 키보드(IME)는 텍스트와 커서를 따로 들고 있고, 필드와 비동기로 통신한다. value 기반 API에서는 진실의 사본이 세 개 생긴다. IME의 것, 필드 내부의 것, 그리고 우리 코드의 것. `onValueChange`와 값을 다시 써 넣는 사이에 느리거나 비동기적인 작업이 끼면(예를 들어 매 키 입력을 ViewModel의 `StateFlow`로 돌리는 경우) 한 프레임 동안 사본끼리 어긋나고, 글자가 사라지거나 중복될 수 있다. 이 문제는 Android 팀의 글 [Effective state management for TextField in Compose](https://medium.com/androiddevelopers/effective-state-management-for-textfield-in-compose-d6e5b070fbe5)에 자세히 나와 있다.

state 기반 API는 필드가 하나의 가변 상태 객체 `TextFieldState`를 갖고, IME와 우리 코드가 둘 다 이 객체를 직접 편집하게 해서 문제를 해결한다. 필터링도 사후에 하는 게 아니라 편집 파이프라인 *안에서* 일어난다.

state 기반 필드 자체는 새로운 게 아니다. Compose Foundation 1.7에서 이미 나왔다. 1.13은 예전 API가 공식적으로 deprecated 된 릴리스다. [Compose Foundation 릴리스 노트](https://developer.android.com/jetpack/androidx/releases/compose-foundation)를 보면 이 deprecation은 `1.13.0-alpha03`(2026년 9월 9일)에 들어갔다.

## 새 파이프라인은 이렇게 동작한다

공식 문서 ["Configure text fields"](https://developer.android.com/develop/ui/compose/text/user-input)는 파이프라인을 네 단계로 설명한다.

1. 키보드, 붙여넣기, 또는 코드에서 입력이 들어온다.
2. `InputTransformation`이 입력을 거르거나 고친다. **이 결과는 `TextFieldState`에 저장된다.**
3. `OutputTransformation`이 화면 표시용으로 포맷한다. **이 결과는 저장되지 *않는다*.**
4. 필드가 포맷된 텍스트를 그린다.

핵심 타입은 세 개다.

- **`TextFieldState`** — 텍스트, 선택 영역, undo 기록을 들고 있다. `rememberTextFieldState()`로 만들고(구성 변경과 프로세스 종료를 넘어 저장된다), `state.edit { ... }`, `setTextAndPlaceCursorAtEnd(...)`, `clearText()`로 편집한다.
- **`InputTransformation`** — 변경이 제안될 때마다 `TextFieldBuffer`를 receiver로 받아 실행된다. 버퍼를 고치거나, `revertAllChanges()`로 편집 전체를 거부할 수 있다.
- **`OutputTransformation`** — 보이는 텍스트만 꾸민다(카드 번호의 대시, 전화번호의 괄호 등). `VisualTransformation`과 달리 `OffsetMapping`을 직접 짤 필요가 **없다**. 커서 위치 매핑은 프레임워크가 해 준다.

## 패턴별 마이그레이션

아래 코드는 모두 공식 [마이그레이션 가이드](https://developer.android.com/develop/ui/compose/text/migrate-state-based)를 따르며, Compose BOM `2026.11.01`(Compose 1.13, Material 3 1.5.0)을 기준으로 한다.

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.material3:material3")
}
```

Compose 11월 릴리스 글에 따르면 Kotlin 2.2 이상, `compileSdk 37.1`이 필요하다.

### 1. 기본 필드

```kotlin
@Composable
fun NameField() {
    TextField(
        state = rememberTextFieldState(),
        lineLimits = TextFieldLineLimits.SingleLine,
    )
}
```

`value`/`onValueChange`는 `state` 하나로 합쳐지고, `singleLine = true`는 `lineLimits = TextFieldLineLimits.SingleLine`이 된다. 여러 줄 제한은 `TextFieldLineLimits.MultiLine(minHeightInLines, maxHeightInLines)`로 쓴다.

가이드가 짚는 미묘한 차이 하나: `SingleLine`은 줄바꿈을 공백으로 *그려 줄* 뿐이고, 붙여넣은 텍스트에는 `InputTransformation`으로 지우지 않는 한 `\n`이 그대로 남는다.

### 2. 입력 필터링

예전에는 `onValueChange` 안에서 걸렀다. 이제는 필터링이 `InputTransformation`이고, 편집이 입력 파이프라인 안에서 즉시 적용되기 때문에 키보드와 필드가 어긋날 일이 없다.

```kotlin
@Composable
fun AmountField() {
    TextField(
        state = rememberTextFieldState(),
        inputTransformation = InputTransformation {
            // 입력하는 동안 앞자리 0을 제거
            while (length > 0 && charAt(0) == '0') delete(0, 1)
        },
    )
}
```

`then`으로 여러 transformation을 이어 붙일 수 있다. 문서는 가장 많이 걸러내는 필터를 앞에 두라고 권한다.

```kotlin
inputTransformation = InputTransformation.maxLengthReject(10).then {
    if (!asCharSequence().isDigitsOnly()) revertAllChanges()
}
```

### 3. 길이 제한: `maxLength`가 두 함수로 나뉘었다

1.13에서 바뀐 부분이라 놓치기 쉽다. `InputTransformation.maxLength(n)`이 deprecated 되고, 동작이 명확한 두 함수로 대체됐다.

- **`maxLengthTrim(n)`** — 편집은 받아들이되 넘치는 글자를 잘라낸다.
- **`maxLengthReject(n)`** — 편집이 제한을 넘기게 되면 그 편집 *전체*를 되돌린다. 10자 제한에 8자가 들어 있는 필드에 5자를 붙여넣으면 아무 일도 일어나지 않는다.

원하는 UX에 맞춰 고르면 된다. 붙여넣기에는 trim이 친절하고, 인증 코드나 ID처럼 정확해야 하는 입력에는 reject가 예측 가능하다. 참고로 일부 공식 예제는 아직 `maxLength(...)`를 쓰고 있다. 1.13에서도 컴파일은 되지만 deprecation 경고가 뜬다.

`maxLengthReject`는 접근성 서비스에 최대 길이도 알려 준다. `OutputTransformation`이 대시 같은 문자를 화면에 추가한다면, 안내되는 제한이 실제 보이는 길이와 맞도록 커스텀 `InputTransformation`에서 `maxTextLength`를 직접 지정하라고 API 문서가 안내한다.

### 4. `VisualTransformation` 대체하기

새 API의 진가가 드러나는 부분이다. `VisualTransformation`으로 카드 번호 포매터를 만들려면 off-by-one 함정이 가득한 `OffsetMapping` 함수 두 개를 손으로 짜야 했다. `OutputTransformation`으로는 이렇게 끝난다.

```kotlin
@Composable
fun CardNumberField() {
    val state = rememberTextFieldState()
    TextField(
        state = state,
        inputTransformation = InputTransformation.maxLengthReject(16).then {
            if (!asCharSequence().isDigitsOnly()) revertAllChanges()
        },
        outputTransformation = OutputTransformation {
            if (length > 4) insert(4, "-")
            if (length > 9) insert(9, "-")
            if (length > 14) insert(14, "-")
        },
    )
    // state.text는 항상 대시 없는 16자리 숫자 문자열이다
}
```

알아 둘 점 두 가지.

- `state.text`에는 대시가 절대 들어가지 않으니, 그대로 검증하고 서버로 보내면 된다.
- `insert`처럼 작은 단위로 편집하자. `replace(0, length, formatted)`로 전체를 갈아 끼우면 프레임워크가 그 부분을 쪼갤 수 없는 하나의 덩어리로 취급해서, 커서를 그 안에 둘 수 없게 된다.

### 5. 비밀번호

`PasswordVisualTransformation()`에는 state 기반 대응물이 없다. 대신 전용 컴포넌트 `SecureTextField`, `OutlinedSecureTextField`, `BasicSecureTextField`를 쓰고 `TextObfuscationMode`로 설정한다.

```kotlin
SecureTextField(state = rememberTextFieldState())
```

### 6. 코드에서 텍스트 바꾸기

`var`를 덮어쓰는 대신 state의 메서드를 호출한다.

```kotlin
@Composable
fun UsernameField(repository: UserRepository) {
    val username = rememberTextFieldState()
    LaunchedEffect(Unit) {
        username.setTextAndPlaceCursorAtEnd(repository.fetchUsername())
    }
    TextField(state = username)
}
```

선택 영역을 고려해야 하는 복잡한 편집(예: 선택한 텍스트를 Markdown 굵게 표시 `**`로 감싸기)은 `TextFieldValue`를 손으로 다시 만들 필요 없이 `state.edit { }`을 쓰면 된다. 이 안에서는 `originalSelection`을 읽고 `selection`을 직접 지정할 수 있다.

### 7. 부수 효과 (검증, 입력 즉시 검색)

예전에 `onValueChange`에 있던 부수 효과는 `snapshotFlow`로 옮긴다.

```kotlin
val query = rememberTextFieldState()
LaunchedEffect(query) {
    snapshotFlow { query.text.toString() }
        .collectLatest { text -> viewModel.search(text) }
}
TextField(state = query)
```

## ViewModel은 어떻게 하나

마이그레이션에서 가장 까다로운 부분은 아키텍처다. 많은 앱이 `username`, `password` 문자열을 담은 `MutableStateFlow<UiState>`를 쓴다. 그런데 `TextFieldState`는 가변 객체라서 불변 `UiState`의 copy와 깔끔하게 맞물리지 않는다.

마이그레이션 가이드는 두 가지 방법을 제시하는데, 첫 번째에 대해 꽤 분명한 입장을 취한다.

**권장 방식:** ViewModel에 `TextFieldState`를 그대로 둔다.

```kotlin
class LoginViewModel : ViewModel() {
    val usernameState = TextFieldState()
    val passwordState = TextFieldState()
}

@Composable
fun LoginForm(viewModel: LoginViewModel) {
    Column {
        TextField(state = viewModel.usernameState)
        SecureTextField(state = viewModel.passwordState)
    }
}
```

가이드는 "ViewModel에 UI 타입을 두지 말라"는 규칙을 `TextFieldState`에까지 적용할 필요는 없다고 말한다. `MutableState`처럼 Snapshot 시스템 위에 있는 단순한 상태 홀더라서, View보다는 `StateFlow`에 가깝다는 것이다. 다만 주의할 점이 있다. `rememberTextFieldState()`는 저장/복원을 알아서 해 주지만, ViewModel에서 만든 `TextFieldState`는 그렇지 않다. 프로세스 종료 후에도 살아남아야 한다면 `savedStateHandle.saveable(saver = TextFieldState.Saver) { TextFieldState() }`를 쓰자.

**호환 방식:** ViewModel 구조를 바꿀 수 없다면 `UiState`는 그대로 두고, 컴포저블에서 초기 `UiState` 값으로 `TextFieldState`를 만든 뒤 `LaunchedEffect` 안의 `snapshotFlow`로 변경 사항을 ViewModel에 밀어 넣는다. ViewModel은 여전히 모든 변경을 받지만, 필드에 무엇을 보여 줄지 결정하는 진실의 원천 역할은 더 이상 하지 않는다.

## 트레이드오프와 한계

- **Material 3 value 기반 `TextField`는 아직 동작한다.** Material 3만 쓰는 앱이라면 1.13에서 깨지는 건 없다. deprecation 경고는 `BasicTextField(value, ...)`, Material 2 필드, `VisualTransformation`에 뜬다.
- **덜 "순수한" 상태.** 모든 UI 상태를 하나의 불변 `UiState`에 넣는 걸 좋아하는 팀에게 `TextFieldState`는 어색하다. 호환 방식이 있긴 하지만 코드가 늘어난다.
- **동작 차이.** `SingleLine`과 붙여넣은 줄바꿈, `maxLengthTrim`과 `maxLengthReject`, `OutputTransformation`의 전체 치환은 예전 API에서 당연하게 여겼던 것과 다르게 동작한다. 타이핑만이 아니라 붙여넣기와 IME 엣지 케이스도 테스트하자.
- **문서도 과도기.** 일부 공식 예제는 아직 deprecated 된 `maxLength`를 쓴다. 예전 샘플보다 릴리스 노트와 마이그레이션 가이드를 믿자.

## 정리

- Compose 1.13에서 value 기반 `BasicTextField`, Material 2 `TextField`, `VisualTransformation`이 deprecated 됐다. Material 3의 value 기반 필드가 다음 차례다.
- `TextFieldState` + `InputTransformation` + `OutputTransformation`은 키보드 동기화 문제를 구조적으로 해결하는 하나의 파이프라인이다.
- `InputTransformation.maxLength`는 deprecated. `maxLengthTrim`과 `maxLengthReject` 중 의도에 맞게 고르자.
- `OutputTransformation` 덕분에 `OffsetMapping`이 필요 없고, `state.text`는 깨끗하게 유지된다.
- ViewModel에 `TextFieldState`를 두는 건 공식적으로 괜찮다. 저장 처리만 직접 챙기면 된다.

## 참고 자료

- [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) — Android Developers Blog, 2026년 11월 18일
- [Migrate to state-based text fields](https://developer.android.com/develop/ui/compose/text/migrate-state-based) — 공식 마이그레이션 가이드
- [Configure text fields](https://developer.android.com/develop/ui/compose/text/user-input) — `InputTransformation`, `OutputTransformation`, `TextFieldState` 사용법
- [Compose Foundation release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation) — 1.13.0-alpha03 deprecation 항목
- [`maxLengthReject` API 요약 (composables.com)](https://composables.com/jetpack-compose/androidx.compose.foundation/foundation/functions/maxLengthReject/api)
- [Effective state management for TextField in Compose](https://medium.com/androiddevelopers/effective-state-management-for-textfield-in-compose-d6e5b070fbe5) — Android Developers (Medium)
