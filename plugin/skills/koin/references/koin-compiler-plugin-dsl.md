# Koin Compiler Plugin DSL — Reference

Exact imports and syntax for **Koin Compiler Plugin DSL** code — don't infer them from memory.

For depth, see https://insert-koin.io.

## Setup

Gradle and versions: `references/gradle.md`. Policy (style choice, DSL forms, configuration): `references/rules.md`.

## Imports

**The Compiler Plugin DSL lives in a single package** —
`org.koin.plugin.module.dsl`. One import covers most of the surface.

| Symbol | Import | Notes |
|---|---|---|
| `single<T>()`, `factory<T>()` (on `Module`) | `org.koin.plugin.module.dsl.*` | **Compiler Plugin DSL — reified, no lambda. Compiler resolves ctor.** |
| `scoped<T>()`, `factory<T>()` (on `ScopeDSL`) | `org.koin.plugin.module.dsl.*` | Scope-bound reified definitions |
| `viewModel<T>()` | `org.koin.plugin.module.dsl.*` | From `koin-core-viewmodel` |
| `worker<T>()` | `org.koin.plugin.module.dsl.*` | From `koin-androidx-workmanager` |
| `Scope.create(::T)` | `org.koin.plugin.module.dsl.create` | Explicit factory-function reference (alternative to `single<T>()`) |
| `module { }` (builder lambda) | `org.koin.dsl.module` | Module declaration block |
| `startKoin { modules(...) }` | `org.koin.core.context.startKoin` | **Classic startKoin — use this for Compiler Plugin DSL output.** The reified `startKoin<App>()` from `org.koin.plugin.module.dsl` is for `@KoinApplication` (annotations path) only. |
| `bind I::class` (infix), `binds arrayOf(A::class, B::class)` (infix), `.bind<T>()` (one interface) | `org.koin.dsl.bind`, `org.koin.dsl.binds` | Interface binding — infix by default; `binds` for several interfaces |
| `.withOptions { ... }` | `org.koin.core.module.dsl.withOptions` | Combine binding with other options |
| `bind<T>()` inside `withOptions { }` | `org.koin.core.module.dsl.bind` | The `BeanDefinition` form |
| `singleOf(::T)`, `factoryOf(::T)`, `viewModelOf(::T)` | `org.koin.core.module.dsl.*` | **Constructor DSL — supported, not for new code. Prefer `single<T>()`** |
| `named("x")`, `qualifier<T>()`, `Qualifier` | `org.koin.core.qualifier.*` | String qualifier; `qualifier<Auth>()` = the custom `@Auth` qualifier |
| `parametersOf(...)` | `org.koin.core.parameter.parametersOf` | Pass runtime params at retrieval |
| `KoinComponent`, `inject()`, `get()` | `org.koin.core.component.*` | For classes Koin doesn't construct — prefer constructor injection |

Entry-point APIs (`androidContext`, `koinViewModel()`…): `references/entry-points.md`.

## Definitions — form preference

For classes you own, always use the **reified** form. The Koin Compiler Plugin
resolves every constructor parameter automatically — no lambda needed.

| Form | Use when |
|---|---|
| `single<T>()` | Shared instance, class you own |
| `factory<T>()` | New instance per resolution, class you own |
| `viewModel<T>()` | Android ViewModel, class you own |
| `worker<T>()` | WorkManager Worker — reified Compiler Plugin DSL form (needs `koin-androidx-workmanager`) |
| `single { create(::T) }` | Explicit factory-function reference — equivalent to `single<T>()`, use when intent should be visible in review |
| `single { create(::buildT) }` | **Function builder** — types that can't be built from their constructor (`Retrofit.Builder()`, `Room.databaseBuilder()`, `OkHttpClient.Builder()`). Parameters injected like a constructor |
| `single { T(get(), get()) }` | **Last-resort fallback** — only when a function builder doesn't fit |
| `singleOf(::T)` / `factoryOf(::T)` | Constructor DSL — supported, keep existing code; new code uses `single<T>()` / `factory<T>()` |

```kotlin
val appModule = module {
    // Classes you own — reified Compiler Plugin DSL
    single<HttpClient>()
    single<Repository>()                           // auto-resolves ctor from graph
    factory<RequestId>()
    viewModel<HomeViewModel>()

    // Third-party types — function builder (defined below the module)
    single { create(::buildRetrofit) }

    // WorkManager
    worker<SyncWorker>()
}

fun buildRetrofit(client: OkHttpClient): Retrofit =
    Retrofit.Builder()
        .client(client)
        .baseUrl("https://api.example.com/")
        .build()
```

## Interface binding

Infix `bind` by default; `withOptions { bind<I>() }` only to combine the binding
with other options:

```kotlin
val appModule = module {
    single<RepositoryImpl>() bind Repository::class

    // Multiple interfaces
    single<RepositoryImpl>() binds arrayOf(Repository::class, Persistable::class)

    // Combined with other options
    single<RepositoryImpl>().withOptions {
        bind<Repository>()
        createdAtStart()
    }
}
```

`.bind<Repository>()` is equivalent — keep it where the project already uses it.

For several interfaces use `binds arrayOf(...)`, listing only types the class
implements: nothing checks them, and a wrong one fails at runtime with a
`ClassCastException`. A chain (`bind A::class bind B::class` or
`.bind<A>().bind<B>()`) does **not** compile: after the first `bind` the definition
is typed as `A`, and the second `bind` only accepts a supertype of `A`.

## Qualifiers

**Distinct types first** (`references/principles.md` rule 10). Two
implementations of one interface are injected by their own type — no qualifier:

```kotlin
class AuthHttpClient(val cfg: Config) : HttpClient
class PublicHttpClient(val cfg: Config) : HttpClient

class UserRepository(private val client: AuthHttpClient)   // asks for the role it needs

val networkModule = module {
    single<AuthHttpClient>()
    single<PublicHttpClient>()
}
```

A qualifier only when consumers must depend on the shared type, or when the
types can't differ (one third-party class built twice):

**`@Named` is the canonical Compiler Plugin DSL qualifier.** Declare it on the **class
declaration** or on a **constructor parameter**, then use the plain reified
`single<T>()` in the module. The Compiler Plugin reads `@Named` off the class/param
and registers the binding with that qualifier.

A custom `@Qualifier` (`@Qualifier annotation class Auth`, then `@Auth` where
`@Named` goes) works the same way and is the type-safe alternative.

**Do not write `single<T>(named("x")) { ... }` in Compiler Plugin DSL output** — that's
classic DSL (a lambda-backed overload). The Compiler Plugin DSL form has no qualifier
argument on `single<T>()`; the qualifier lives on the class.

### `@Named` — the default pattern

```kotlin
// Qualifier on the class declaration — this is what the Compiler Plugin reads
@Named("auth")
class AuthHttpClient(val cfg: Config) : HttpClient

@Named("public")
class PublicHttpClient(val cfg: Config) : HttpClient

// Qualifier on a constructor parameter — resolves the matching qualified dependency
class Service(@Named("auth") val client: HttpClient)

val networkModule = module {
    single<AuthHttpClient>()     // registered with qualifier named("auth")
    single<PublicHttpClient>()   // registered with qualifier named("public")
    single<Service>()            // @Named("auth") on ctor param wires AuthHttpClient
}
```

For types you can't annotate (third-party classes), put the qualifier on a
function builder — `create(::fn)` registers the definition with it:

```kotlin
@Named("authConfig")   fun authConfig(): Config = Config("...")
@Named("publicConfig") fun publicConfig(): Config = Config("...")

val networkModule = module {
    single { create(::authConfig) }     // registered with qualifier named("authConfig")
    single { create(::publicConfig) }   // registered with qualifier named("publicConfig")
}
```

A custom `@Qualifier` works the same way. A variant built from qualified
arguments is a function builder too — the qualifier goes on the function and on
its parameter:

```kotlin
@Auth fun authApiClient(@Named("authConfig") config: Config): ApiClient = ApiClient(config)

val networkModule = module {
    single { create(::authApiClient) }   // registered with qualifier<Auth>(), gets the authConfig Config
}
```

`@Property("api.url")` on a constructor parameter works the same with
`single<T>()` (loading properties: official docs in `references/index.md`).

### Call-site lookup

```kotlin
val auth: HttpClient      = get(named("auth"))        // @Named("auth")
val publicCli: HttpClient = get(qualifier<Public>())  // custom @Qualifier annotation class Public
```

## Parameter resolution

The compiler resolves every constructor parameter from the graph. Modifiers on
the parameter type control the resolution:

| Parameter type | Resolves to |
|---|---|
| `T` | Required — compile error if missing |
| `T?` | Optional — `null` if no definition |
| `List<T>` | All definitions of `T` (or bound to `T`) — the same class twice needs a qualifier each (`references/principles.md` rule 10) |
| `Lazy<T>` | Deferred — resolved on first access; `T` still checked at compile time |
| Default-valued param | Skipped — Kotlin default used, even when the graph has a definition (`skipDefaultValues`, `references/gradle.md`) |

For runtime parameters, the **preferred form is `@InjectedParam` on the
constructor** — the Compiler Plugin reads it whether the module uses annotations
or Compiler Plugin DSL:

```kotlin
// Class side — @InjectedParam marks the runtime-supplied param
class SessionToken(@InjectedParam val userId: String, val api: AuthApi)
class DetailViewModel(val repo: Repo, @InjectedParam val itemId: String) : ViewModel()

// Module side — Compiler Plugin DSL, no lambda needed
val appModule = module {
    factory<SessionToken>()
    viewModel<DetailViewModel>()
}

// Call site — identical to annotations style
val token: SessionToken = get { parametersOf(userId) }
val vm: DetailViewModel by viewModel { parametersOf(itemId) }
```

**Compiler Plugin below 1.2.3** — when the definition sits in another Gradle
module than `startKoin`, `@InjectedParam` is lost and the build fails with
`[KOIN-D001]` on the parameter type (compiler plugin issues #115, #143; 1.2.2
still reports it for `factory<T>()` loaded under `startKoin<App>`). Propose
the upgrade; if declined, declare those definitions with the lambda form below.

Lambda-destructuring is a fallback only for classes you can't annotate
(third-party types with runtime params):

```kotlin
val appModule = module {
    factory { (url: String) -> ThirdPartyConnection(url, get()) }
}
```

## Scopes

Archetypes, custom scopes, runtime values: `references/scopes.md`.

## App entry point

DSL configuration (`references/rules.md` §5, mixing with an annotated module
included) — the classic `startKoin`, one app module that `includes(...)` the
children:

```kotlin
import org.koin.core.context.startKoin

val appModule = module {
    includes(homeModule, settingsModule, dataModule)
    // children in other Gradle modules: add a definition of the app's own here,
    // or the graph isn't checked (KOIN-W013, references/rules.md §6)
}

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@App)
            modules(appModule)
        }
    }
}
```

## Retrieval

Entry points (Android, Compose, …): `references/entry-points.md`. Anywhere
else, constructor injection.
