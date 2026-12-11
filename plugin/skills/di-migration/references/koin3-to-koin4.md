# Koin 3.x → Koin 4.x + Koin Compiler Plugin Upgrade Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

This file holds only what changes between Koin 3.x and 4.x. Converting the DSL
itself (Classic / Constructor → Compiler Plugin DSL) is optional and owned by
`references/dsl-to-compiler.md`.

## Progressive Migration

1. **Whole project, once (Step 3)** — Koin 4.x BOM + Compiler Plugin, Koin KSP
   removed. Existing definitions keep their form and are now compile checked,
   every DSL form included (`references/rules.md` §6).
2. **Module by module (loop)** — update each module's 4.x API changes and call
   sites (below), validated before the next one. Converting its definitions to
   Compiler Plugin DSL is optional, on the user's choice.

Nothing is rewritten in place in one pass.

## Gradle

```kotlin
// BEFORE — Koin 3.x
dependencies {
    implementation("io.insert-koin:koin-android:3.5.x")
    implementation("io.insert-koin:koin-androidx-compose:3.5.x")
    implementation("io.insert-koin:koin-annotations:1.x")        // optional KSP annotations
    ksp("io.insert-koin:koin-ksp-compiler:1.x")
}
```

AFTER: `references/gradle.md`. Remove KSP for Koin (`references/ksp-to-compiler.md`
if annotations were used). `koin-androidx-compose` → `koin-compose` /
`koin-compose-viewmodel` (one API on every target).

**Kotlin below 2.3.20 and can't be bumped** — Koin 4.2.2 is built with Kotlin
2.3.20 (metadata 2.3.0):

- **Kotlin 2.3.x** (JVM and iOS tested on 2.3.10), or **Kotlin 2.2.x in a JVM /
  Android project** — upgrade the Koin runtime to 4.x via the BOM without the
  Compiler Plugin (it brings `kotlin-stdlib` 2.3.20), and keep the existing
  `singleOf(::T)` / lambda definitions. No compile-time check: propose a
  `verify()` test (`references/rules.md` §6).
- **Kotlin 2.2.x with a KMP native target** (iOS: "incompatible ABI version"),
  **or Kotlin below 2.2** — Koin 4.2 can't be used: stay on the current Koin
  and say so.

Add the Compiler Plugin once Kotlin is bumped (`references/rules.md` §3, Kotlin
bump); converting to Compiler Plugin DSL stays optional.

## API changes

| Koin 3.x | Koin 4.x | Owner |
|---|---|---|
| Classic / Constructor DSL | Unchanged, compile checked — Compiler Plugin DSL (`single<T>()`…) optional | `references/dsl-to-compiler.md` |
| `getViewModel<VM>()` in Compose (`org.koin.androidx.compose`) | `koinViewModel<VM>()` (`org.koin.compose.viewmodel`) | `references/entry-points.md` (ViewModel, Compose) |
| `get<T>()` in a composable | `koinInject<T>()` | `references/entry-points.md` (Compose) |
| `KoinApplication(application = { … })` composable | Android: start in `Application`, nothing in the tree · Compose-started app: `KoinApplication(configuration = koinConfiguration { … })` | `references/entry-points.md` (Compose app start) |
| `KoinContext { }` | Removed (deprecated) | — |
| `scope(named<MyActivity>()) { scoped { … } }` | `scope<MyActivity> { scoped<T>() }`, or an archetype: `activityScope { }` / `fragmentScope { }` / `viewModelScope { }` | `references/scopes.md` |
| `checkModules()` tests | Not emitted — compile-time verification replaces them (`checkModules()` is deprecated, `verify()` still exists) | `references/rules.md` §6, `references/testing.md` |
