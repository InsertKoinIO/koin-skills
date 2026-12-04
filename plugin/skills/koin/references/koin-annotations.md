# Koin Annotations + Compiler Plugin — Reference

Exact imports and syntax for **Koin Annotations + Compiler Plugin** code — don't infer them from memory.

For depth, see https://insert-koin.io.

## Setup

Gradle and versions: `references/gradle.md`. Policy (style choice, configuration): `references/rules.md`.

**JSR-330 support**: the Koin Compiler also handles `jakarta.inject.*` and
`javax.inject.*` directly — `@Inject`, `@Singleton`, `@Named`, `@Qualifier`
all work as-is. Custom `@Qualifier` annotations from Dagger / Hilt / Toothpick
can be **reused without changes** in Koin annotation output.

## Imports — lookup table

| Symbol | Import | Notes |
|---|---|---|
| `@Module`, `@Configuration`, `@ComponentScan` | `org.koin.core.annotation.*` | Module declaration triad |
| `@Singleton`, `@Single`, `@Factory`, `@KoinViewModel` | `org.koin.core.annotation.*` | Binding annotations |
| `@KoinWorker` | `org.koin.android.annotation.KoinWorker` | WorkManager Worker (Android) |
| `@KoinApplication` | `org.koin.core.annotation.*` | Application entry point |
| `@InjectedParam`, `@Named`, `@Property`, `@Qualifier`, `@Provided` | `org.koin.core.annotation.*` | Parameter / qualifier annotations |
| `@Scope`, `@Scoped` | `org.koin.core.annotation.*` | Custom scope annotations |
| `@ViewModelScope` | `org.koin.core.annotation.*` | ViewModel scope archetype (common) |
| `@ActivityScope`, `@ActivityRetainedScope`, `@FragmentScope` | `org.koin.android.annotation.*` | Android scope archetypes |
| `startKoin<App>`, `koinApplication<App>`, `koinConfiguration<App>` | `org.koin.plugin.module.dsl.*` | **Compiler-Plugin entry points** — reified, trigger auto-discovery. NOT `org.koin.core.context.startKoin` |
| `module<T>()`, `modules(A::class, B::class)` inside `startKoin { }` | `org.koin.plugin.module.dsl.*` | **Annotations-only escape hatch** (variants, conditional loading, test overrides) — "Manual module retrieval" below |

Entry-point APIs (`androidContext`, `koinViewModel()`…): `references/entry-points.md`.

**Avoid:** `org.koin.android.annotation.KoinViewModel` (legacy KSP location).
In Koin 4.x the annotations live under `org.koin.core.annotation.*`, except the
Android-only ones (`@KoinWorker`, `@ActivityScope`, `@ActivityRetainedScope`,
`@FragmentScope`) under `org.koin.android.annotation.*`.

## Bindings

| Annotation | Use for |
|---|---|
| `@Singleton` (preferred) | Shared instance for the whole graph (JSR-330 form) |
| `@Single` | Same as `@Singleton`; emit `@Singleton` instead |
| `@Factory` | New instance per resolution |
| `@KoinViewModel` | Android ViewModel (lifecycle-managed) |
| `@KoinWorker` | WorkManager Worker (requires `koin-androidx-workmanager`) |
| `@Scoped` | Lifetime tied to a Koin scope (see Scopes) |

```kotlin
@Singleton class HttpClient(val config: HttpConfig)
@Factory   class RequestId
@KoinViewModel class HomeViewModel(repo: Repository)
@KoinWorker class SyncWorker(ctx: Context, params: WorkerParameters, repo: Repo) : CoroutineWorker(ctx, params)
```

**Auto-bind**: a `@Singleton` / `@Factory` class is bound automatically to
every interface and abstract class it directly extends (framework types like
`ViewModel` and `KoinComponent` excluded) — do not emit explicit `binds`. Set
`binds` only to expose a specific subset:

```kotlin
@Singleton class RepositoryImpl : Repository, Persistable
// → bound to RepositoryImpl, Repository and Persistable
@Singleton(binds = [Repository::class]) class RepositoryImpl : Repository, Persistable
// → RepositoryImpl and Repository only
```

## Modules

| Annotation | Use for |
|---|---|
| `@Module` | Marks a class as a Koin module |
| `@Configuration` | Marks a module as a discovery root for `@KoinApplication` (not needed on modules pulled in via `includes`) |
| `@ComponentScan("com.example.pkg")` | Auto-discover annotated classes in a package |
| `@Module(includes = [Other::class])` | Compose modules explicitly |

Each Gradle module's **root** module carries the triad `@Module @Configuration
@ComponentScan`; a module pulled in by `includes` needs only `@Module` (+
`@ComponentScan` if it owns a package). A root missing one → runtime
`NoDefinitionFoundException`, no compile error (`references/rules.md` §5):

```kotlin
@Module                                // included — no @Configuration
@ComponentScan("com.acme.api")
class ApiModule

@Module(includes = [ApiModule::class])
@Configuration                         // root — discovered by @KoinApplication
@ComponentScan("com.acme.feature.foo")
class FooFeatureModule
```

## App entry point

```kotlin
import org.koin.plugin.module.dsl.startKoin

@KoinApplication
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin<App> {
            androidContext(this@App)
            // no modules(...) — Compiler Plugin auto-discovers triad-tagged modules
        }
    }
}
```

## Parameters & qualifiers

| Annotation | Where applied | Replaces |
|---|---|---|
| `@InjectedParam` | Constructor param | Runtime values via `parametersOf(...)` at call site |
| `@Named("auth")` | Class or param | String qualifier |
| `@Qualifier` | On your own annotation | Custom type-safe qualifier |
| `@Property("api.url")` | Constructor param | Inject Koin property value |
| `@Provided` | Param (also class, function) | A value given at runtime (`declare`), not by a definition. Skipped by the compile-time check: never declared → runtime failure. On a class: every use of that type is externally provided |

```kotlin
@Qualifier annotation class Auth
@Singleton @Auth class AuthClient(@Property("api.url") val url: String) : HttpClient

@Factory class Connection(@InjectedParam val url: String)
// at call site: get<Connection> { parametersOf("https://...") }

@Singleton class FeatureFlags(@Provided private val config: AppConfig)
// at start: startKoin<App> { koin.declare(config) }
```

`@InjectedParam` is a value per resolution; `@Provided` a value declared once
for the app or a scope ("Values known at startup" in
`references/entry-points.md`, "Scope with a runtime value" in
`references/scopes.md`).

## Scopes

Archetypes, custom scopes, runtime values: `references/scopes.md`.

## Retrieval

Entry points (Android, Compose, …): `references/entry-points.md`.

Anywhere else, constructor injection — never `KoinComponent`. `T?`, `List<T>`
and `Lazy<T>` parameters resolve as in "Parameter resolution" in
`references/koin-compiler-plugin-dsl.md`.

## Manual module retrieval (escape hatch)

```kotlin
import org.koin.plugin.module.dsl.module
import org.koin.plugin.module.dsl.modules

startKoin {
    module<MyModule>()                          // one module — conditional/test wiring
    modules(MyModule::class, OtherModule::class) // several
}
```

## Not covered here

- Compiler Plugin DSL output — see `references/koin-compiler-plugin-dsl.md`
- Multiplatform setup in depth — see https://insert-koin.io/docs/reference/koin-core/kmp-setup
- Property file loading, dynamic plugins, ktor integration — see https://insert-koin.io
