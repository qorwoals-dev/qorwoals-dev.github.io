---
title: "Compose 1.13 deprecates value-based text fields: a practical migration to TextFieldState"
tags: [android, jetpack-compose, kotlin, textfield]
---

If you have written a login screen in Jetpack Compose, you have almost certainly written this:

```kotlin
var text by remember { mutableStateOf("") }
TextField(value = text, onValueChange = { text = it })
```

As of Compose 1.13 (the November '26 release, BOM `2026.11.01`), that pattern is on its way out. The value-based `BasicTextField`, the Material 2 `TextField`, and `VisualTransformation` are now deprecated in favor of text fields that take a `TextFieldState`. The Material 3 value-based `TextField` is not deprecated *yet*, but the official guidance is to move to the state-based overloads now.

This post walks through why the API changed, how the new pieces fit together, and how to migrate the patterns you are most likely to have in a real app.

## Background: what was wrong with `value` + `onValueChange`?

The value-based API looks like normal unidirectional data flow: the field shows `value`, and when the user types, it calls `onValueChange` with a proposed new value. You store it, Compose recomposes, and the field shows the new value.

The problem is that a text field is not a normal widget. The software keyboard (IME) holds its own copy of the text and the cursor, and it talks to the field asynchronously. With the value-based API, there are three copies of the truth: the IME's, the field's internal one, and yours. If you do anything slow or asynchronous between `onValueChange` and writing the value back — for example, routing every keystroke through a `StateFlow` in a ViewModel — the copies can disagree for a frame and the field can lose or duplicate characters. The Android team wrote about this in [Effective state management for TextField in Compose](https://medium.com/androiddevelopers/effective-state-management-for-textfield-in-compose-d6e5b070fbe5).

The state-based API fixes this by making the field own a single mutable state object, `TextFieldState`, that both the IME and your code edit directly. Filtering happens *inside* the edit pipeline instead of after the fact.

The state-based fields are not new — they shipped in Compose Foundation 1.7 — but 1.13 is the release where the old API is formally deprecated. According to the [Compose Foundation release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation), the deprecations landed in `1.13.0-alpha03` (September 9, 2026).

## How the new pipeline works

The ["Configure text fields"](https://developer.android.com/develop/ui/compose/text/user-input) guide describes the pipeline in four steps:

1. Input arrives from the keyboard, paste, or your code.
2. An `InputTransformation` filters or edits it. **The result is saved in `TextFieldState`.**
3. An `OutputTransformation` formats it for display. **This result is *not* saved.**
4. The field renders the formatted text.

Three types do the work:

- **`TextFieldState`** — holds the text, selection, and undo history. You create it with `rememberTextFieldState()` (which is saveable across configuration changes and process death) and edit it with `state.edit { ... }`, `setTextAndPlaceCursorAtEnd(...)`, or `clearText()`.
- **`InputTransformation`** — runs on every proposed change with a `TextFieldBuffer` as its receiver. You can modify the buffer or call `revertAllChanges()` to reject the edit entirely.
- **`OutputTransformation`** — decorates the visible text (dashes in a card number, parentheses in a phone number). Unlike `VisualTransformation`, you do **not** write an `OffsetMapping`; the framework maps cursor positions for you.

## Migration, pattern by pattern

All snippets below follow the official [migration guide](https://developer.android.com/develop/ui/compose/text/migrate-state-based) and assume the Compose BOM `2026.11.01` (Compose 1.13, Material 3 1.5.0).

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation(platform("androidx.compose:compose-bom:2026.11.01"))
    implementation("androidx.compose.material3:material3")
}
```

The Compose November '26 release post lists Kotlin 2.2+ and `compileSdk 37.1` as requirements.

### 1. The basic field

```kotlin
@Composable
fun NameField() {
    TextField(
        state = rememberTextFieldState(),
        lineLimits = TextFieldLineLimits.SingleLine,
    )
}
```

`value`/`onValueChange` collapse into `state`, and `singleLine = true` becomes `lineLimits = TextFieldLineLimits.SingleLine`. Multi-line limits become `TextFieldLineLimits.MultiLine(minHeightInLines, maxHeightInLines)`.

One subtle difference the guide calls out: `SingleLine` *renders* line breaks as spaces, but pasted text still contains `\n` unless you strip it with an `InputTransformation`.

### 2. Filtering input

Before, you filtered inside `onValueChange`. Now, filtering is an `InputTransformation`, and the edit is applied immediately inside the input pipeline, so the keyboard and the field never disagree:

```kotlin
@Composable
fun AmountField() {
    TextField(
        state = rememberTextFieldState(),
        inputTransformation = InputTransformation {
            // Drop leading zeroes as the user types
            while (length > 0 && charAt(0) == '0') delete(0, 1)
        },
    )
}
```

You can chain transformations with `then`. The docs recommend putting the most selective filter first:

```kotlin
inputTransformation = InputTransformation.maxLengthReject(10).then {
    if (!asCharSequence().isDigitsOnly()) revertAllChanges()
}
```

### 3. Length limits: `maxLength` is now two functions

This is a 1.13-specific change that is easy to miss. `InputTransformation.maxLength(n)` is deprecated. It is replaced by two functions with explicit behavior:

- **`maxLengthTrim(n)`** — accepts the edit but truncates the excess characters.
- **`maxLengthReject(n)`** — if an edit would push the text past the limit, the *whole* edit is reverted. Pasting 5 characters into a field holding 8 of 10 does nothing.

Pick based on the UX you want: trimming is friendlier for paste, rejecting is more predictable for codes and IDs. Note that some older official snippets still show `maxLength(...)`; they will compile but produce a deprecation warning on 1.13.

`maxLengthReject` also tells accessibility services the maximum length. If your `OutputTransformation` adds visible characters (like dashes), the API docs suggest setting `maxTextLength` in a custom `InputTransformation` so the announced limit matches what users see.

### 4. Replacing `VisualTransformation`

This is where the new API pays for itself. A credit-card formatter with `VisualTransformation` needs a hand-written `OffsetMapping` with two functions full of off-by-one traps. With `OutputTransformation`:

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
    // state.text is always the clean 16-digit string, without dashes
}
```

Two things worth knowing:

- `state.text` never contains the dashes, so you can validate and submit it directly.
- Use small edits like `insert`. If you replace the whole text with `replace(0, length, formatted)`, the framework treats the replacement as one unbreakable unit and the cursor cannot be placed inside it.

### 5. Passwords

`PasswordVisualTransformation()` has no state-based equivalent. Instead, use a dedicated component: `SecureTextField`, `OutlinedSecureTextField`, or `BasicSecureTextField`, configured with `TextObfuscationMode`.

```kotlin
SecureTextField(state = rememberTextFieldState())
```

### 6. Setting text from code

Instead of overwriting a `var`, you call methods on the state:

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

For more complex edits that need to respect the selection — for example, wrapping the selected text in `**` for Markdown bold — use `state.edit { }`, which gives you `originalSelection` and lets you set `selection` directly, instead of rebuilding a `TextFieldValue` by hand.

### 7. Side effects (validation, search-as-you-type)

Side effects that used to live in `onValueChange` move to a `snapshotFlow`:

```kotlin
val query = rememberTextFieldState()
LaunchedEffect(query) {
    snapshotFlow { query.text.toString() }
        .collectLatest { text -> viewModel.search(text) }
}
TextField(state = query)
```

## The ViewModel question

The trickiest part of the migration is architectural. Many apps keep a `MutableStateFlow<UiState>` with `username` and `password` strings. `TextFieldState` is mutable, so it does not map neatly onto an immutable `UiState` copy.

The migration guide offers two options and is surprisingly opinionated about the first:

**Recommended:** hold `TextFieldState` objects directly in the ViewModel.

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

The guide argues that the usual "no UI types in the ViewModel" rule should not be applied to `TextFieldState`: like `MutableState`, it is a plain state holder backed by the Snapshot system, closer to a `StateFlow` than to a View. One catch: `rememberTextFieldState()` handles save/restore for you, but a `TextFieldState` created in a ViewModel does not. Use `savedStateHandle.saveable(saver = TextFieldState.Saver) { TextFieldState() }` if you need it to survive process death.

**Conforming:** if you cannot restructure the ViewModel, keep `UiState` as is, create the `TextFieldState` in the composable from the initial `UiState` value, and push changes back with `snapshotFlow` in a `LaunchedEffect`. The ViewModel still sees every change; it just stops being the source of truth for what the field displays.

## Trade-offs and limitations

- **Material 3 value-based `TextField` still works.** If your app is Material 3 only, nothing breaks in 1.13. The deprecation warnings hit `BasicTextField(value, ...)`, Material 2 fields, and `VisualTransformation`.
- **Less "pure" state.** Teams that like every piece of UI state in one immutable `UiState` will find `TextFieldState` awkward. The conforming approach exists, but it is more code.
- **Behavior differences.** `SingleLine` vs. pasted newlines, `maxLengthTrim` vs. `maxLengthReject`, and whole-text replacement in `OutputTransformation` all behave differently from what you may have assumed with the old API. Test paste and IME edge cases, not just typing.
- **Docs in transition.** Some official snippets still show the deprecated `maxLength`. Trust the release notes and the migration guide over older samples.

## Takeaways

- Compose 1.13 deprecates value-based `BasicTextField`, Material 2 `TextField`, and `VisualTransformation`. Material 3's value-based field is next in line.
- `TextFieldState` + `InputTransformation` + `OutputTransformation` is a single pipeline that fixes the keyboard-sync problem by design.
- `InputTransformation.maxLength` is deprecated; choose `maxLengthTrim` or `maxLengthReject` deliberately.
- `OutputTransformation` removes the need for `OffsetMapping`, and `state.text` stays clean.
- Holding `TextFieldState` in a ViewModel is officially fine; remember to handle saving yourself.

## References

- [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) — Android Developers Blog, Nov 18, 2026
- [Migrate to state-based text fields](https://developer.android.com/develop/ui/compose/text/migrate-state-based) — official migration guide
- [Configure text fields](https://developer.android.com/develop/ui/compose/text/user-input) — `InputTransformation`, `OutputTransformation`, `TextFieldState` API usage
- [Compose Foundation release notes](https://developer.android.com/jetpack/androidx/releases/compose-foundation) — 1.13.0-alpha03 deprecations
- [`maxLengthReject` API summary (composables.com)](https://composables.com/jetpack-compose/androidx.compose.foundation/foundation/functions/maxLengthReject/api)
- [Effective state management for TextField in Compose](https://medium.com/androiddevelopers/effective-state-management-for-textfield-in-compose-d6e5b070fbe5) — Android Developers on Medium
