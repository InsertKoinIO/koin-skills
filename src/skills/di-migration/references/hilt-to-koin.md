# Hilt → Koin 4.x + Koin Compiler Plugin Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [Annotation Mapping](#annotation-mapping)
3. [Gradle Changes](#gradle-changes)
4. [Module Conversion](#module-conversion)
5. [Component Conversion](#component-conversion)
6. [ViewModel Migration](#viewmodel-migration)
7. [Scope Mapping](#scope-mapping)
8. [Multibindings](#multibindings)
9. [WorkManager](#workmanager)

---

## Progressive Migration

Do **not** rewrite existing Hilt/Dagger modules in place. Instead:

1. Set Koin up **alongside** the existing container — Step 3 (Gradle) and Step 5 (wiring) of the `di-migration` workflow
2. Add the **`koin-dagger-bridge`** bridge so Koin definitions can read bindings still in Hilt
3. Move definitions from Hilt modules into the Koin module one feature at a time
4. Inject from either container at the call sites until migration is complete
5. Remove Hilt entry points, modules, and dependencies only after every binding has moved (Step 8)

Bridging (`dagger<T>()` on a Hilt `@EntryPoint`, `EntryPointAccessors` fallback,
co-location, startup order): `references/bridging.md`. `koin-dagger-bridge` is
one direction — Koin reads Hilt, Hilt doesn't resolve Koin definitions. A Hilt
binding that needs one already moved: "The other direction" in
`references/bridging.md` — leaf-first avoids it.

---

## Annotation Mapping

| Hilt Annotation | Koin Compiler Plugin Equivalent |
|---|---|
| `@HiltAndroidApp` | `@KoinApplication` + `startKoin<App>()` — "Component Conversion" |
| `@AndroidEntryPoint` | Remove — `@Inject lateinit var` fields → `by inject()` |
| `@Inject constructor(...)` | `@Factory` on the class (new instance per injection) |
| `@Module` | `@Module` class with `@ComponentScan` or `includes` |
| `@InstallIn(…)`, scope annotations (`@Singleton`, `@ActivityScoped`…) | "Scope Mapping" below |
| `@HiltViewModel` | `@KoinViewModel`; a `SavedStateHandle` parameter stays, resolved automatically |
| `by viewModels()` / `hiltViewModel()` | `by viewModel()` (Koin's, no "s") / `koinViewModel()` |
| `hiltViewModel(parentEntry)` (shared by a nav graph) | `backStackEntry.sharedKoinViewModel<VM>(navController)` — "Navigation" in `references/entry-points.md` |
| `@Provides` | `@Singleton` / `@Factory` on a function in `@Module` |
| `@Binds` | `@Singleton` on impl class, auto-bound to the interface ("Bindings" in `references/koin-annotations.md`); the `@Binds` module deleted |
| `@Named`, `@Qualifier` (javax / jakarta), incl. custom `@Qualifier` annotations | **Reuse as-is** |
| `@AssistedInject` / `@Assisted` | `@InjectedParam` on runtime parameters; `@AssistedFactory` deleted. ViewModel → "ViewModel Migration"; other class → `@Factory`; at an entry point `get` / `inject { parametersOf(…) }`, in a normal class a `Scope` parameter + `scope.get { parametersOf(…) }` is a service locator: state the cost and get the user's OK first (`references/rules.md` §8) |
| `@HiltWorker` | `@KoinWorker` |

## Gradle Changes

Remove at Step 8, after the last binding moved:

- Plugin `com.google.dagger.hilt.android` (or `dagger.hilt.android.plugin`);
  `com.google.devtools.ksp` if only Hilt used it
- `com.google.dagger:hilt-android`, `com.google.dagger:hilt-compiler`,
  `androidx.hilt:hilt-navigation-compose`, `androidx.hilt:hilt-work`,
  `androidx.hilt:hilt-compiler`, `io.insert-koin:koin-dagger-bridge`

## Module Conversion

`@Provides` functions keep their body: drop `@Provides` (and `@InstallIn`), the
module becomes a Koin `@Module` class; the function takes the lifetime from the
mapping table — function builder, `references/principles.md` rule 1.

## Component Conversion

`@HiltAndroidApp` → `@KoinApplication` + `startKoin<App> { androidContext(this@App) }`
on the same `Application`; Hilt first while both run ("Two containers at startup"
in `references/bridging.md`); each Gradle module's root module carries the triad
(`@Module @Configuration @ComponentScan`, "Modules" in `references/koin-annotations.md`).

## ViewModel Migration

A ViewModel with runtime parameters:

```kotlin
// BEFORE: Hilt — needs @AssistedInject + @AssistedFactory
@HiltViewModel(assistedFactory = PlayerViewModel.Factory::class)
class PlayerViewModel @AssistedInject constructor(
    private val repo: PlayerRepository,
    @Assisted private val playerId: String
) : ViewModel() {
    @AssistedFactory
    interface Factory {
        fun create(playerId: String): PlayerViewModel
    }
}
```

```kotlin
// AFTER: Koin — much simpler with @InjectedParam
@KoinViewModel
class PlayerViewModel(
    private val repo: PlayerRepository,
    @InjectedParam private val playerId: String
) : ViewModel()

// Usage:
val viewModel: PlayerViewModel by viewModel { parametersOf("player_123") }
// Or in Compose:
val viewModel = koinViewModel<PlayerViewModel> { parametersOf("player_123") }
```

## Scope Mapping

| Hilt scope | Koin |
|---|---|
| `SingletonComponent`, `@Singleton` | `@Singleton` on each binding, scoped or not |
| `ActivityRetainedComponent`, `@ActivityRetainedScoped` | `@ActivityRetainedScope` |
| `ActivityComponent`, `@ActivityScoped` | `@ActivityScope` (`org.koin.android.annotation`) |
| `FragmentComponent`, `@FragmentScoped` | `@FragmentScope` |
| `ViewModelComponent`, `@ViewModelScoped` | `@ViewModelScope` |
| `ServiceComponent`, `@ServiceScoped` | `@Scope(MyService::class)` + `@Scoped` |
| Custom `@DefineComponent` | `@Scope(CustomType::class)` + `@Scoped` |
| Unscoped binding in any component but `SingletonComponent` (no instance shared across its lifetime) | `@Factory`, no scope |

Koin side (archetype annotations, DSL, component usage, custom scopes): `references/scopes.md`.

## Multibindings

Same as Dagger — each element its own `@Named` definition bound to `T`,
consumers inject `List<T>`: "Multibindings" in `references/dagger-to-koin.md`.
`Set<@JvmSuppressWildcards T>` → `List<T>`.

## WorkManager

```kotlin
// BEFORE: Hilt
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val api: ApiService
) : CoroutineWorker(context, params)
```

AFTER: `@KoinWorker` + `workManagerFactory()` — "WorkManager" in `references/entry-points.md`.
