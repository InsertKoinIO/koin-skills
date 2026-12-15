# Koin DSL → Koin 4.x Compiler Plugin DSL Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [Why Convert (optional)](#why-convert-optional)
3. [Core DSL Mapping](#core-dsl-mapping)
4. [Gradle Setup](#gradle-setup)
5. [Singleton](#singleton)
6. [Qualifiers and Named](#qualifiers-and-named)
7. [Scopes](#scopes)
8. [Parameters](#parameters)
9. [KMP Modules](#kmp-modules)
10. [Compose Integration](#compose-integration)
11. [Mixing Old and New DSL](#mixing-old-and-new-dsl)
12. [Switching from Koin Annotations](#switching-from-koin-annotations)
13. [Compile-Time Safety](#compile-time-safety)
14. [Common Pitfalls](#common-pitfalls)

---

## Progressive Migration

1. **Whole project, once (Step 3)** — Compiler Plugin + BOM. Every DSL form —
   Classic, Constructor, Compiler Plugin DSL — is now compile checked
   (`references/rules.md` §6). This is the compile-safety step; the project can
   stop here, in its current form.
2. **Optional, module by module (loop)** — on the user's choice, convert each
   module's definitions to Compiler Plugin DSL, validated before the next. Old
   and new forms coexist meanwhile ("Mixing Old and New DSL").

Nothing is rewritten in place in one pass.

## Why Convert (optional)

Style choice — no `get()` wiring, cycles through constructors reported at build,
`module { }` stays. Default: keep the current form; mention conversion as an option.

## Core DSL Mapping

| Old Koin DSL (3.x / 4.x manual) | New Compiler Plugin DSL |
|---|---|
| `single { MyClass(get()) }` | `single<MyClass>()` |
| `single { MyClass(get(), get()) }` | `single<MyClass>()` |
| `singleOf(::MyClass)` | `single<MyClass>()` |
| `factory { MyClass(get()) }` | `factory<MyClass>()` |
| `factoryOf(::MyClass)` | `factory<MyClass>()` |
| `viewModel { MyVM(get()) }` | `viewModel<MyVM>()` |
| `viewModelOf(::MyVM)` | `viewModel<MyVM>()` |
| `scoped { MyClass(get()) }` | `scoped<MyClass>()` |
| `scopedOf(::MyClass)` | `scoped<MyClass>()` |
| `worker { MyWorker(get(), get(), get()) }` | `worker<MyWorker>()` |
| `singleOf(::Impl) { bind<Interface>() }` | `single<Impl>() bind Interface::class` |
| `single { Impl(get()) } binds arrayOf(A::class, B::class)` | `single<Impl>() binds arrayOf(A::class, B::class)` |
| `singleOf(::Impl) { named("x") }` | `@Named("x")` on the class + `single<Impl>()` |
| `singleOf(::Impl) { createdAtStart() }` / `single(createdAtStart = true) { … }` | `single<Impl>().withOptions { createdAtStart() }` |
| `single(named("x")) { Dispatchers.IO }` | `@Named("x") fun ioDispatcher(): CoroutineDispatcher = Dispatchers.IO` + `single { create(::ioDispatcher) }` |
| `module { includes(other) }` | `module { includes(other) }` (unchanged) |

**Key principle**: `single<T>()` with a reified type parameter tells the compiler plugin
to resolve `T`'s constructor parameters from the DI graph. No `get()` calls needed.

**Note**: `single(::T)` constructor reference syntax is NOT supported. Use `single<T>()`.

## Gradle Setup

Gradle: `references/gradle.md`; from Koin 3.x: `references/koin3-to-koin4.md`.

## Singleton

```kotlin
// BEFORE: Old DSL
val dataModule = module {
    single { AppDatabase.create(androidContext()) }
    single { get<AppDatabase>().userDao() }
    singleOf(::UserRepository)
}
```

```kotlin
// AFTER: Compiler Plugin DSL
fun buildDatabase(context: Context): AppDatabase = AppDatabase.create(context)
fun buildUserDao(db: AppDatabase): UserDao = db.userDao()

val dataModule = module {
    // Custom creation logic — function builders (references/rules.md §1)
    single { create(::buildDatabase) }
    single { create(::buildUserDao) }
    // `create(…)` must be the lambda's only statement; legacy lambdas with more:
    // `koinCompiler { unsafeDslChecks = false }` until they're converted

    // Classes you own with standard constructors — use reified type
    single<UserRepository>()
    // Compiler resolves: UserRepository(get<ApiService>(), get<UserDao>())
}
```

## Qualifiers and Named

```kotlin
// BEFORE: Classic DSL
single { MyRepo(get(named("io"))) }

// AFTER: Compiler Plugin DSL — the qualifier moves to the constructor param
class MyRepo(@Named("io") private val dispatcher: CoroutineDispatcher)

single<MyRepo>()
```

Producers (`single(named("io")) { … }`) follow the `single(named("x"))` row of "Core DSL Mapping".

## Scopes

Try an archetype first (`activityScope { }`, `fragmentScope { }`, `viewModelScope { }`) — "Choose the scope" in `references/scopes.md`.

`scope<S> { }` stays; its definitions follow "Core DSL Mapping"; lifecycle unchanged (`references/scopes.md`).

## Parameters

Runtime values (not from the graph): `@InjectedParam` on the param — without it the
compiler resolves the param from the graph.

```kotlin
// BEFORE: Classic DSL
val module = module {
    factory { params -> Notification(params.get(), get()) }
}

// AFTER: Compiler Plugin DSL
class Notification(
    @InjectedParam private val title: String,
    private val sender: NotificationSender
)

val module = module {
    factory<Notification>()
}
// Call sites keep parametersOf: get<Notification> { parametersOf("title") }
```

`getOrNull()` → a `T?` param. A lambda that passed a graph value to a defaulted param changes silently: `single<T>()` skips defaulted params ("Parameter resolution" in `references/koin-compiler-plugin-dsl.md`) — drop the default or use a function builder.

## KMP Modules

Same Compiler Plugin DSL on every target; common and platform modules with `expect` / `actual`: `references/rules.md` §7.

## Compose Integration

No change on the Compose side — the modules change, not the call sites (`references/entry-points.md`).

## Mixing Old and New DSL

Conversion can be incremental. Old and new DSL syntax coexist in the same module:

```kotlin
val myModule = module {
    // Converted — Compiler Plugin DSL
    single<UserRepository>()
    factory<DetailPresenter>()
    viewModel<MainViewModel>()

    // Not yet converted — Classic DSL, compile checked too
    single { OkHttpClient.Builder().build() }
    single { Retrofit.Builder().client(get()).baseUrl(URL).build() }
}
```

Conversion order, when the user chose to convert:
1. Start with leaf classes (simple constructors, no custom logic)
2. Move to ViewModels
3. Then repositories and data layer
4. Third-party types and builders → function builder `single { create(::buildX) }`
   (`references/rules.md` §1); classic lambda only for a custom expression — it's
   compile-checked too

## Switching from Koin Annotations

Annotations → DSL is a style change on the same Compiler Plugin, done only on
the user's request (`references/rules.md` §1), step by step (`rules.md` §10).

- **Order** — top-down is recommended: app module and features first, core
  last. Neither style can include the other (`rules.md` §5), so converting a
  core module first breaks the `@Module(includes = [...])` of every annotated
  module above it. Until the last one is converted, `startKoin` loads the
  remaining annotated modules with `modules(T::class)`; run the paths that cross
  between the two.
- **Mapping**

| Annotations | Compiler Plugin DSL |
|---|---|
| `@Singleton` / `@Factory` / `@KoinViewModel` class | `single<T>()` / `factory<T>()` / `viewModel<T>()` + `bind I::class` for the interface it was auto-bound to, `binds arrayOf(A::class, B::class)` for several |
| `@KoinWorker` class | `worker<T>()` |
| `@Scope(S::class)` + `@Scoped` class | `scope<S> { scoped<T>() }` |
| `@Module` function | Top-level function builder + `single { create(::fn) }`, its qualifier kept on the function |
| `@KoinApplication` + `startKoin<App>` | Classic `startKoin { modules(appModule) }` |
| `@Configuration` / `@ComponentScan` | Removed — the app module `includes(...)` each module |
| `@InjectedParam`, `@Named`, `@Qualifier`, `@Property` | Kept on classes and functions — `koin-annotations` stays where they're used (`references/gradle.md`) |

## Compile-Time Safety

Full graph + call sites (`references/rules.md` §6); per-parameter behavior: "Parameter resolution" in `references/koin-compiler-plugin-dsl.md`.

`checkModules()` is deprecated and `verify()` is redundant with the plugin — remove existing ones once the Compiler Plugin is in place.

## Common Pitfalls

### Forgetting the compiler plugin in build.gradle.kts

Without `id("io.insert-koin.compiler.plugin")`, Compiler Plugin DSL code (`single<T>()`,
`create(::T)`, `startKoin<App>`…) compiles but **fails at runtime** with
`NotImplementedError` — they need the plugin. Apply the plugin in every Gradle module that declares Koin definitions
(`references/gradle.md`).
