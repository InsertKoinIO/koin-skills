# Dagger 2 → Koin 4.x + Koin Compiler Plugin Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [Core Concept Mapping](#core-concept-mapping)
3. [Gradle Changes](#gradle-changes)
4. [Component → Module Conversion](#component-to-module)
5. [Subcomponents → Scopes](#subcomponents-to-scopes)
6. [Qualifiers](#qualifiers)
7. [Multibindings](#multibindings)
8. [Component Dependencies](#component-dependencies)
9. [Lazy and Provider](#lazy-and-provider)

---

## Progressive Migration

Do **not** rewrite existing Dagger components in place. Create a new empty Koin
module alongside the Dagger graph, move definitions one feature at a time, keep
both running side by side until the last `@Component` is gone.

Dagger 2 has no generic entry-point accessor: Koin reads Dagger bindings through
a `@Singleton fun` over your own `@Component` methods, co-located in the
consumer's `@Module` — `koin-dagger-bridge` is Hilt-only. Pattern, startup
ordering and cleanup: `references/bridging.md`.

---

## Core Concept Mapping

| Dagger 2 Concept | Koin Compiler Plugin Equivalent |
|---|---|
| `@Component` | `@Module` + `@KoinApplication` + `startKoin<T>()` |
| `@Subcomponent` | A scope archetype (`@ActivityScope`…) when it follows that lifecycle; otherwise `@Scope(T::class)` + `@Scoped` |
| `@Module` + `@Provides` | `@Module` class with `@Singleton`/`@Factory` functions |
| `@Module` + `@Binds` | `@Singleton` on impl, auto-bound to the interface ("Bindings" in `references/koin-annotations.md`); the `@Binds` module deleted |
| `@Inject constructor` | `@Factory` on class (new instance per injection) |
| `@Singleton` | `@Singleton` |
| `@Reusable` | `@Singleton` (closest approximation) |
| `@Component.Factory` / `@Component.Builder` | `startKoin { }`; each `@BindsInstance` argument → a startup value: `androidContext` or `koin.declare` + `@Provided` ("Values known at startup" in `references/entry-points.md`) |
| `@Subcomponent.Factory` argument | A value declared into the scope when it opens ("Scope with a runtime value" in `references/scopes.md`) |
| `MembersInjector`, `@Inject lateinit var` fields | Entry point → `by inject()` (`references/entry-points.md`); normal class → constructor injection; `appComponent.inject(this)` calls deleted |
| `@Named`, `@Qualifier` (javax / jakarta), incl. custom `@Qualifier` annotations | **Reuse as-is** — "Qualifiers" below |

## Gradle Changes

Remove at Step 8, after the last binding moved:

- Plugin `org.jetbrains.kotlin.kapt` / `com.google.devtools.ksp` if only Dagger used it
- `com.google.dagger:dagger`, `com.google.dagger:dagger-compiler` (kapt or ksp)

## Component to Module

### Simple Component

```kotlin
// BEFORE: Dagger
@Singleton
@Component(modules = [NetworkModule::class, DatabaseModule::class])
interface AppComponent {
    fun inject(activity: MainActivity)
    fun inject(service: SyncService)

    @Component.Factory
    interface Factory {
        fun create(@BindsInstance context: Context): AppComponent
    }
}
```

```kotlin
// AFTER: Koin — the component becomes a root module, discovered at start
@Module(includes = [NetworkModule::class, DatabaseModule::class])
@Configuration
@ComponentScan("com.myapp.app")          // focused package (references/rules.md §7)
class AppModule
```

`@BindsInstance context` → `androidContext(this@App)` in `startKoin<App>` — "App
entry point" in `references/koin-annotations.md`.

### Module with @Provides

`@Provides` functions keep their body: drop `@Provides`, the module becomes a
Koin `@Module` class; the function takes the lifetime from the mapping table —
function builder, `references/principles.md` rule 1.

## Subcomponents to Scopes

Dagger subcomponents and their custom `@Scope` annotations model a lifecycle
hierarchy. In Koin: the scope archetype when the subcomponent follows an
Activity, Fragment or ViewModel (an `@ActivityScope` subcomponent →
Koin's `@ActivityScope` from `org.koin.android.annotation` + `AndroidScopeComponent` in the Activity — import it explicitly where the project declares its own `@ActivityScope`), otherwise a custom
`@Scope` ("Choose the scope" in `references/scopes.md`). A session subcomponent
→ a custom scope:

```kotlin
// BEFORE: Dagger
@Subcomponent(modules = [SessionModule::class])
@SessionScope
interface SessionComponent {
    fun inject(fragment: DashboardFragment)

    @Subcomponent.Factory
    interface Factory {
        fun create(): SessionComponent
    }
}

// Parent component exposes factory
@Component(...)
interface AppComponent {
    fun sessionComponentFactory(): SessionComponent.Factory
}
```

AFTER: `@Scope(SessionScopeId::class) @Scoped` on each binding (`SessionScopeId` a
plain class; the Dagger `@SessionScope` annotation goes when the subcomponent's
last binding has moved); one owner opens it at login —
declaring any `@Subcomponent.Factory` argument (`@BindsInstance userId`) into it
— and closes it at logout: "Scope with a runtime value" in `references/scopes.md`.

## Qualifiers

Custom `@Qualifier` annotations (javax/jakarta) stay as they are, on the
function and the parameter; only `@Provides` goes.

```kotlin
// BEFORE
@Qualifier @Retention(AnnotationRetention.RUNTIME) annotation class IoDispatcher
@Provides @Singleton @IoDispatcher fun provideIo(): CoroutineDispatcher = Dispatchers.IO
class MyRepo @Inject constructor(@IoDispatcher private val dispatcher: CoroutineDispatcher)
```

## Multibindings

Koin has no Set / Map multibinding. One pattern for every source: each element
is its own definition bound to `T`, with a distinct `@Named`: required when
elements share a class (function builders returning `T`), and it keeps a plain
`get<T>()` from silently returning the last element — rule 10 in
`references/principles.md`. Consumers inject `List<T>`: every definition of
`T`, empty when there is none.

| Source | Koin |
|---|---|
| `@IntoSet` / `@ContributesIntoSet` element | `@Singleton` / `@Factory` + `@Named("<element>")` on the class, auto-bound to `T` |
| `@ElementsIntoSet` (several at once) | One definition per element, as above |
| `Set<T>` consumer | `List<T>` parameter (`.toSet()` if a `Set` is needed) |
| `@IntoMap` + `@StringKey` / `@ClassKey` (not a ViewModel) | Elements as above; consumer `List<T>` + `associateBy { it.key }` (`T` exposes its key). Key not on `T` → one `@Module` function taking the named elements, returning the `Map` |
| `@IntoMap @ViewModelKey` | `@KoinViewModel` — below |
| `@Multibinds` (declared, maybe empty) | Deleted — `List<T>` is empty when no element |

### Set multibinding

```kotlin
// BEFORE: Dagger
@Module
abstract class PluginModule {
    @Binds @IntoSet
    abstract fun bindA(a: PluginA): Plugin

    @Binds @IntoSet
    abstract fun bindB(b: PluginB): Plugin
}
```

```kotlin
// AFTER: Koin — each element bound to Plugin, consumers take List<Plugin>
@Singleton @Named("pluginA")
class PluginA : Plugin { /* ... */ }

@Singleton @Named("pluginB")
class PluginB : Plugin { /* ... */ }

@Singleton
class PluginRegistry(private val plugins: List<Plugin>)   // was Set<Plugin>
```

### Map multibinding (ViewModel factory pattern)

```kotlin
// BEFORE: Dagger
@Module
abstract class ViewModelModule {
    @Binds @IntoMap
    @ViewModelKey(HomeViewModel::class)
    abstract fun bindHome(vm: HomeViewModel): ViewModel
}
```

```kotlin
// AFTER: Koin — just annotate each ViewModel directly
@KoinViewModel
class HomeViewModel(private val repo: HomeRepository) : ViewModel()

@KoinViewModel
class DetailViewModel(private val repo: DetailRepository) : ViewModel()
// No map needed — Koin resolves by type
```

## Component Dependencies

```kotlin
// BEFORE: Dagger — component depends on another
@Component(dependencies = [NetworkComponent::class])
interface FeatureComponent {
    fun inject(activity: FeatureActivity)
}
```

```kotlin
// AFTER: Koin — module includes
@Module(includes = [NetworkModule::class])
@ComponentScan("com.myapp.feature")
class FeatureModule
```

## Lazy and Provider

```kotlin
// BEFORE: Dagger
class MyClass @Inject constructor(
    private val lazyService: Lazy<HeavyService>,     // dagger.Lazy
    private val providerService: Provider<LightService>  // javax.inject.Provider
)
```

```kotlin
// AFTER: Koin — unscoped @Inject constructor → @Factory
@Factory
class MyClass(
    private val lazyService: Lazy<HeavyService>,   // kotlin.Lazy — resolved on first access
    private val scope: Scope                        // org.koin.core.scope.Scope — passed as-is
) {
    fun work() = scope.get<LightService>().run()   // fresh instance per call (@Factory LightService)
}
```

The Compiler Plugin resolves `Lazy<T>`, `List<T>`, `T?` and `Scope` parameters —
not `() -> T` or `Provider<T>`. `Provider<T>` used to defer creation → `Lazy<T>` (the default);
used for a fresh instance per call → `@Factory` on the type and `scope.get<T>()`
at the use site. That second form is a **service locator** in a normal class:
the dependency isn't compile-checked — state the cost and get the user's OK
first (`references/rules.md` §8).
