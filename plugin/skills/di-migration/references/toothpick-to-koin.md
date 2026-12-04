# Toothpick → Koin 4.x + Koin Compiler Plugin Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [Core Concept Mapping](#core-concept-mapping)
3. [Gradle Changes](#gradle-changes)
4. [Scope Tree → Koin Scopes](#scope-tree)
5. [Module Conversion](#module-conversion)
6. [Scope Lifecycle](#scope-lifecycle)
7. [Providers and Lazy](#providers-and-lazy)
8. [ViewModel Migration](#viewmodel-migration)
9. [Testing](#testing)
10. [Migration Checklist](#migration-checklist)

---

## Progressive Migration

Do **not** rewrite Toothpick scopes in place. Create a new Koin module alongside
the existing Toothpick scope tree, move bindings one feature/scope at a time,
keep both running until the root `Toothpick.openRootScope()` is gone.

Koin definitions read bindings still owned by Toothpick through a
`Scope.toothpick<T>()` helper, co-located in the consumer module —
`references/bridging.md`.

---

## Core Concept Mapping

| Toothpick Concept | Koin Compiler Plugin Equivalent |
|---|---|
| `KTP.openScope(name)` | `getKoin().createScope<T>(id)` |
| `KTP.closeScope(name)` | `scope.close()` |
| `scope.getInstance(Class)` | `scope.get<Class>()` or `by inject()` |
| `@Inject` fields + `Toothpick.inject(this, scope)` | Entry point → `by inject()` delegate (`@Inject @Named("main") lateinit var` → `by inject(named("main"))`); normal class → constructor injection; the `inject` call removed |
| `@Inject` constructor, `@InjectConstructor` | `@Factory` on the class (new instance per injection) |
| `@Singleton` | `@Singleton` |
| `@ProvidesSingleton` | `@Singleton` on `@Module` function |
| `@ScopeAnnotation`, `ScopeSingleton` | A scope archetype (`@ActivityScope`, `@FragmentScope`, `@ViewModelScope`) when the scope follows that lifecycle; otherwise `@Scope(T::class)` + `@Scoped` |
| `Module` (Toothpick) | `@Module` class with annotated functions |
| `bind(X).to(Y)` | `@Factory` on Y implementing X (auto-bind, "Bindings" in `references/koin-annotations.md`); with `.singleton()` → `@Singleton` |
| `bind(X).toInstance(obj)` | `@Singleton` function in `@Module` returning obj |
| `bind(X).toProvider(P)` | `@Factory` function in `@Module` |
| `bind(X).withName(Named("n"))` | `@Named("n")` on binding |
| `Releasable` | Not needed — `scope.close()` handles cleanup |
| `smoothie` (Android lifecycle) | Koin scope archetypes: `@ActivityScope`, `@FragmentScope` |
| `@Named`, `@Qualifier` (javax / jakarta), incl. custom `@Qualifier` annotations | **Reuse as-is** |


## Gradle Changes

Remove at Step 8, after the last binding moved:

- Plugin `org.jetbrains.kotlin.kapt` if only Toothpick used it
- `com.github.stephanenicolas.toothpick`: `toothpick-runtime`, `smoothie-androidx`,
  `toothpick-compiler` (kapt), `toothpick-testing-junit5`

## Scope Tree

Toothpick's distinguishing feature is its hierarchical scope tree.
Each scope can see bindings from its parent scopes. In Koin, this maps to
`@Singleton` for global bindings + `@Scope` for lifecycle-bound bindings.

### Toothpick scope tree

```kotlin
// BEFORE: Toothpick scope hierarchy
// Application scope (root)
//   └── Activity scope
//         └── Fragment scope

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        val appScope = KTP.openRootScope()
        appScope.installModules(AppModule())
    }
}

class MainActivity : AppCompatActivity() {
    @Inject lateinit var analytics: Analytics

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val scope = KTP.openScopes(application, this)
        scope.installModules(ActivityModule())
        Toothpick.inject(this, scope)
    }

    override fun onDestroy() {
        super.onDestroy()
        KTP.closeScope(this)
    }
}

class DetailFragment : Fragment() {
    @Inject lateinit var presenter: DetailPresenter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val scope = KTP.openScopes(application, activity, this)
        scope.installModules(FragmentModule())
        Toothpick.inject(this, scope)
    }

    override fun onDestroy() {
        super.onDestroy()
        KTP.closeScope(this)
    }
}
```

### Koin equivalent with annotations

```kotlin
// AFTER: Koin — annotated classes + scoping

// Application-level singletons (replaces root scope)
@Singleton
class Analytics(private val context: Application)

@Singleton
class ApiService(/* ... */)

@Singleton
class AppDatabase(private val context: Application)

// Activity-scoped bindings — @ActivityScope archetype (org.koin.android.annotation)
@ActivityScope
class ActivityNavigator(private val analytics: Analytics)

// Fragment-scoped bindings — use @FragmentScope archetype
@FragmentScope
class DetailPresenter(private val api: ApiService, private val db: AppDatabase)

// Fragment — scoped injection
class DetailFragment : Fragment(), AndroidScopeComponent {
    override val scope: Scope by fragmentScope()
    private val presenter: DetailPresenter by inject()
}
```

App start (root module, `startKoin<App>`): "App entry point" in `references/koin-annotations.md`.

Key differences:
- Child-sees-parent lookup → root bindings `@Singleton`, visible everywhere
- `openScopes` / `inject` / `closeScope` → `AndroidScopeComponent` + `activityScope()` / `fragmentScope()`

## Module Conversion

### Toothpick Module with bind()

```kotlin
// BEFORE: Toothpick
class NetworkModule : Module() {
    init {
        bind(OkHttpClient::class.java)
            .toInstance(OkHttpClient.Builder().build())
        bind(Retrofit::class.java)
            .toProviderInstance(RetrofitProvider())
            .providesSingleton()
        bind(ApiService::class.java)
            .to(ApiServiceImpl::class.java)
            .singleton()
    }
}

class RetrofitProvider @Inject constructor(
    private val client: OkHttpClient
) : Provider<Retrofit> {
    override fun get(): Retrofit =
        Retrofit.Builder()
            .client(client)
            .baseUrl(BASE_URL)
            .build()
}
```

AFTER: `toInstance` / `toProviderInstance(…).providesSingleton()` → `@Singleton`
function builders in a `@Module` (`references/principles.md` rule 1); the
`Provider` class (`RetrofitProvider`) is deleted, its `get()` body becomes the
function. `.to(ApiServiceImpl).singleton()` → `@Singleton` on `ApiServiceImpl`.

### Named bindings

```kotlin
// BEFORE: Toothpick
class DispatcherModule : Module() {
    init {
        bind(CoroutineDispatcher::class.java)
            .withName(Named("io"))
            .toInstance(Dispatchers.IO)
        bind(CoroutineDispatcher::class.java)
            .withName(Named("main"))
            .toInstance(Dispatchers.Main)
    }
}
```

AFTER: `@Named("io")` / `@Named("main")` on each `@Singleton` function — `withName` row.

## Scope Lifecycle

`installModules(object : Module() { bind(X).singleton() })` in an Activity →
`@ActivityScope` on X.

### Custom scope (e.g., user session)

```kotlin
// BEFORE: Toothpick
object ScopeNames {
    const val USER_SESSION = "USER_SESSION"
}

// Open on login
val sessionScope = KTP.openScope(ScopeNames.USER_SESSION)
sessionScope.installModules(SessionModule())

// Close on logout
KTP.closeScope(ScopeNames.USER_SESSION)
```

AFTER: `@Scope(SessionScope::class) @Scoped` on each binding (the
`USER_SESSION` name → a plain `class SessionScope`); one owner opens it at login
and closes it at logout — "Scope with a runtime value" in `references/scopes.md`.

## Providers and Lazy

```kotlin
// BEFORE: Toothpick
class MyService @Inject constructor(
    private val heavyDep: Lazy<HeavyDependency>,     // toothpick Lazy
    private val providerDep: Provider<LightDependency> // javax Provider
) {
    fun doWork() {
        val heavy = heavyDep.get()        // resolved on first access
        val light = providerDep.get()     // new instance each call
    }
}
```

`toothpick.Lazy.get()` → `kotlin.Lazy.value`.
`() -> T` and `Provider<T>` parameters aren't resolved by the Compiler Plugin;
`scope.get<T>()` is a service locator that needs the user's OK — see "Lazy and
Provider" in `references/dagger-to-koin.md`.

## ViewModel Migration

Toothpick doesn't have built-in ViewModel support. Projects typically use a custom
ViewModelProvider.Factory:

```kotlin
// BEFORE: Toothpick + manual factory
class MainViewModel @Inject constructor(
    private val repo: UserRepository
) : ViewModel()

class ViewModelFactory @Inject constructor(
    private val viewModelProviders: Map<Class<out ViewModel>, Provider<ViewModel>>
) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T =
        viewModelProviders[modelClass]?.get() as T
}

// In Activity
class MainActivity : AppCompatActivity() {
    @Inject lateinit var factory: ViewModelFactory

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        KTP.openScopes(application, this)
        Toothpick.inject(this, KTP.openScope(this))
        val viewModel = ViewModelProvider(this, factory)[MainViewModel::class.java]
    }
}
```

AFTER: factory and map deleted; `@KoinViewModel`, `by viewModel()` / `koinViewModel()`.

## Testing

`ToothPickRule` + `installTestModules` → `KoinTestRule` with the modules the
test needs, fakes as overrides — `references/testing.md`.

## Migration Checklist

Step 8 plus: no `KTP.*`, `Toothpick.inject`, `@InjectConstructor`, Toothpick
`Module` subclass, custom `ViewModelProvider.Factory`, `Releasable` or smoothie
left.
