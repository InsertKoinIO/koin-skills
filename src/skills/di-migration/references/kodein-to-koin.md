# Kodein → Koin 4.x + Koin Compiler Plugin Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [Concept Mapping](#concept-mapping)
3. [Gradle Setup](#gradle-setup)
4. [Module / DI Container](#module-container)
5. [Set Bindings and Multiton](#set-bindings-and-multiton)
6. [Qualifiers / Tags](#qualifiers)
7. [Constructor Parameters](#constructor-parameters)
8. [Retrieval / Injection Sites](#retrieval)
9. [KMP Considerations](#kmp)
10. [Testing](#testing)

---

## Progressive Migration

Do **not** rewrite existing Kodein modules in place. Instead:

1. Set Koin up **alongside** the existing container — Step 3 (Gradle) and Step 5 (wiring) of the `di-migration` workflow
2. Keep the existing Kodein `DI` container running for everything not yet migrated
3. Move definitions from Kodein modules into the Koin module **one feature at a time**
4. At each call site, swap `by instance()` / `direct.instance()` for `by inject()` / `get()` only for the bindings already moved
5. Remove the Kodein dependency once the last binding has moved over (Step 8)

This keeps the project building and runnable at every step and limits the blast radius
of each migration commit.

Koin definitions read bindings still owned by Kodein through a
`Scope.kodein<T>()` helper, co-located in the consumer module —
`references/bridging.md`.

---

## Concept Mapping

Default target for Kodein: **Compiler Plugin DSL** — no source annotations to
map, and the `module { }` shape Kodein users come from. Definition forms:
`references/rules.md` §1 and `references/koin-compiler-plugin-dsl.md`.

| Kodein Construct | Koin Compiler Plugin DSL Equivalent |
|---|---|
| `DI { ... }` container | One app `module { includes(...) }` loaded by `startKoin { modules(appModule) }` |
| `DI.Module("name") { ... }` | `val appModule = module { ... }` |
| `bind<T>() with singleton { ... }` / `bindSingleton<T> { }` | `single<T>()` |
| `bind<T>() with provider { ... }` / `bindProvider<T> { }` | `factory<T>()` |
| `bind<I>() with singleton { Impl() }` | `single<Impl>() bind I::class` |
| `bind<VM>() with provider { VM() }` (ViewModel) | `viewModel<VM>()` |
| `bind<W>() with provider { W(...) }` (Worker) | `worker<W>()` — requires `io.insert-koin:koin-androidx-workmanager` |
| `bindInstance<T> { ... }` | `single { create(::buildT) }` (function builder); classic lambda only for a custom expression |
| `bind<T>() with scoped(scope).singleton { }` | `scope<S> { scoped<T>() }` |
| `bind<T>(tag = "x")` | `@Named("x")` on the class + `single<T>()` (reified) — always `@Named` for Kodein migrations |
| `instance()` / `by instance()` | `get()` / `by inject()` |
| `factory<P, T>()` / `bindFactory<P, T> { }` (one runtime arg) | `@InjectedParam` on the param + `factory<T>()` — retrieve with `get { parametersOf(p) }` (destructuring lambda only for classes you can't annotate, `references/koin-compiler-plugin-dsl.md`) |
| `bindSet<T>` / `inBindSet<T>` / `bindArgSet<A, T>` (set bindings) | "Set Bindings and Multiton" below — equivalent, warning or blocker per row |
| `multiton` / `bindMultiton<A, T>` (one instance per argument) | "Set Bindings and Multiton" below — warning or blocker |
| `subDI(parentDI) { ... }` | Child module included by the app module (`includes(child)`); a Koin scope if the child DI had its own lifetime (`references/scopes.md`) |
| `DIAware` interface on a class | Constructor injection (see Retrieval below) |
| `androidXModule(app)` | `androidContext(this@App)` in `startKoin { }` |
| `closestDI()` from Android `Context` | `getKoin()` (Android), `koinInject()` (Compose) |
| `withDI(di) { by rememberInstance() }` | `koinInject()`; ViewModels `koinViewModel()` |

---

## Gradle Setup

Step 8, after the last binding moved — remove Kodein:

```kotlin
// REMOVE
implementation("org.kodein.di:kodein-di:<version>")
implementation("org.kodein.di:kodein-di-framework-android-x:<version>")
implementation("org.kodein.di:kodein-di-framework-compose:<version>")
```

---

## Module Container

**Kodein**

```kotlin
val appModule = DI.Module("app") {
    bind<Repository>() with singleton { RepositoryImpl(instance()) }
    bind<HttpClient>() with singleton { HttpClient() }
}

val di = DI {
    import(appModule)
}
```

`DI.Module` → `val xModule = module { }`, `DI { import(...) }` → an app module
that `includes(...)` them — "App entry point" in `references/koin-compiler-plugin-dsl.md`.

---

## Set Bindings and Multiton

Same model as every other source: each element is its own definition bound to
`T`, consumers inject `List<T>` — "Multibindings" in `references/dagger-to-koin.md`.
A row is an **Equivalent**, a **Warning** (the code compiles, but consumer
signatures or element types change: list it in the plan, Step 2) or a
**Blocker** (no Koin form keeps the behavior: the user picks an option, and the
binding stays in Kodein behind the bridge, `references/bridging.md`, until then).

| Kodein | Koin | Status |
|---|---|---|
| `bindSet<T> { add { singleton { X() } } }`, `addSingleton` / `addProvider` / `addInstance`; `inBindSet<T>` from another module; legacy `bind<T>().inSet() with …`, `addInBindSet`, `bind() from setBinding<T>()` | One definition per element, bound to `T`, each with a distinct `@Named`: `single<X>() bind T::class` (`provider` → `factory`). Consumers inject `List<T>` | Equivalent |
| `bindSingleton(tag = "x")` / `bindProvider(tag = "x")` inside a set | Same, `@Named("x")` on the element. It is in `List<T>` and can also be retrieved alone | Equivalent |
| Consumer `Set<T>` (`by instance()`) | A `List<T>` constructor parameter, `.toSet()` where set semantics matter. The order isn't Kodein's | **Warning**: consumer signatures change |
| Map: `bindSet<Pair<K, V>>` + `.toMap()` | `Pair` is erased: no `Pair` or `Map` definition. The element carries its key (`interface ConfigEntry { val key: String }`, or a wrapper `class XEntry(val key: K, val value: V)` for a third-party `V`); consumers inject `List<ConfigEntry>` and call `associateBy { it.key }` | **Warning**: element types change |
| `bindArgSet<A, T>` (elements taking an argument, `instance(arg = …)`) | None: `getAll<T>()` takes no parameters. Options: (1) the argument moves from the constructor to a method (`fun handle(q: Query)`) — back to a plain set; (2) an aggregator class that takes the elements' dependencies and builds each element with the argument | **Blocker**: the user decides |
| `multiton { a: A -> T(a) }` / `bindMultiton<A, T>` | A cache class (below): one instance per argument, kept for good. Other options: a custom scope per key (`getOrCreateScope<ConnScope>("conn-$key")`, closable, so the lifetime changes — `references/scopes.md`), or `single<T>` + `@Named` per key when the keys are known at build time | **Warning**: consumers go from `factory(key)` to `pool.get(key)` |
| `multiton` with `ref = softReference` / `weakReference` / `threadLocal` | None | **Blocker**: the user decides |

**Set → `List`**

```kotlin
// BEFORE: Kodein
val pluginModule = DI.Module("plugins") {
    bindSet<Plugin>()
    inBindSet<Plugin> {
        add { singleton { PluginA() } }
        add { provider { PluginB(instance()) } }
    }
}
class PluginRegistry(di: DI) { val plugins: Set<Plugin> by di.instance() }
```

```kotlin
// AFTER: Koin (Compiler Plugin DSL)
@Named("pluginA") class PluginA : Plugin
@Named("pluginB") class PluginB(private val http: HttpClient) : Plugin

class PluginRegistry(val plugins: List<Plugin>)          // was Set<Plugin>

val pluginModule = module {
    single<PluginA>() bind Plugin::class
    factory<PluginB>() bind Plugin::class
    single<PluginRegistry>()
}
```

**Multiton → cache class.** The cache builds the instances itself: it takes
their dependencies as constructor parameters, and the element has no Koin
definition.

```kotlin
class ConnectionPool(private val http: HttpClient) {
    private val cache = ConcurrentHashMap<String, Connection>()
    fun get(url: String): Connection = cache.computeIfAbsent(url) { Connection(it, http) }
}

val dataModule = module { single<ConnectionPool>() }
```

`computeIfAbsent` is atomic, like Kodein's default `sync = true`. In
`commonMain` (KMP), guard a `mutableMapOf` with an `atomicfu`
`SynchronizedObject`; with `sync = false`, a plain `HashMap` is enough.

---

## Qualifiers

**Kodein** uses `tag` to disambiguate:

```kotlin
bind<HttpClient>(tag = "auth") with singleton { HttpClient(authConfig) }
bind<HttpClient>(tag = "public") with singleton { HttpClient(publicConfig) }

val auth: HttpClient by instance(tag = "auth")
```

`tag = "x"` → `@Named("x")` on the class or the consumer parameter, plain
`single<T>()`; stay on `@Named`, no custom `@Qualifier` — "Qualifiers" in
`references/koin-compiler-plugin-dsl.md`.

---

## Constructor Parameters

**Kodein** uses `factory<P, T>` for one runtime arg (`multiton` caches per argument: "Set Bindings and Multiton"):

```kotlin
bind<Connection>() with factory { url: String -> Connection(url) }

val conn: Connection = di.direct.factory<String, Connection>()("http://...")
```

AFTER: the `factory<P, T>()` row above; multiple args: one `@InjectedParam`
each, in `parametersOf` order.

---

## Retrieval

| Kodein | Koin |
|---|---|
| `class X(override val di: DI) : DIAware` | Normal class → constructor injection. Android / framework entry point → its Koin API (`references/entry-points.md`). `KoinComponent` only with the user's OK (`references/rules.md` §8) |
| `val r: Repo by instance()` | `val r: Repo by inject()` |
| `val r: Repo = di.direct.instance()` | `val r: Repo = get()` |
| `val r: Repo by instance(tag = "x")` | `val r: Repo by inject(named("x"))` |
| `val r: () -> Repo by provider()` (new instance per call when bound to `provider`) | `factory<Repo>()` + a `Scope` constructor parameter, `scope.get<Repo>()` on each call — a service locator, user's OK first (`references/rules.md` §8; "Lazy and Provider" in `references/dagger-to-koin.md`). `Lazy<Repo>` only matches Kodein `provider()` over a `singleton` binding — semantics differ for `provider` bindings. |
| `val r: Repo? by instanceOrNull()` | Default: nullable constructor parameter, `class X(private val repo: Repo?)` — the Compiler Plugin DSL resolves `T?` as optional (`references/koin-compiler-plugin-dsl.md`); Classic DSL: `getOrNull()` in the lambda. A `T?` is not checked at compile time: while Kodein still owns `Repo`, bridge it first (`references/bridging.md`), otherwise it resolves to `null`. Declare that bridge only in the configurations where Kodein binds `Repo`: it calls `instance()`, which throws where the binding is missing. Android / framework entry point: `val r: Repo? by lazy { getKoin().getOrNull<Repo>() }`; in a component with its own scope (`activityScope()`, `fragmentScope()`): `val r: Repo? by lazy { scope.getOrNull<Repo>() }`. Not `by injectOrNull()`: it's a `Koin` / `Scope` member, not a `ComponentCallbacks` / `KoinComponent` extension |

Constructor injection everywhere else — `references/principles.md` rule 1–2.

---

## KMP

KMP as in any DSL project — shared `initApp()` (`references/rules.md` §5),
`expect`/`actual` per §7; an `expect fun platformX()` + `single { create(::platformX) }`
also works.

---

## Testing

**Kodein**

```kotlin
val testDI = DI {
    import(appModule, allowOverride = true)
    bind<Repository>(overrides = true) with singleton { FakeRepository() }
}
```

`allowOverride` / `overrides = true` → the fake in a module loaded after the app's:
`modules(appModule, module { single<FakeRepository>() bind Repository::class })` —
`references/testing.md`.

Graph verification: the **Koin Compiler Plugin** checks the full graph and the
resolution call sites at compile time, catching missing bindings. Don't add
`checkModules { }` (deprecated) or `verify()` (redundant with the plugin).
