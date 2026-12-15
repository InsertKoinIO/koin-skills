# Changelog

All notable changes to the **koin** plugin (successor of `koin-migration`) are documented in this file.
This project follows [Semantic Versioning](https://semver.org/).

## [2.0.5] - 2026-12-11

Patch release: the shared rules match what Koin 4.2.2 and the Compiler Plugin 1.2.3 / 1.2.4 do when built and run. Annotated modules are loaded with `modules(T::class)`, the plugin's skipped-check warnings and `checkModules()` / `verify()` are described as they are, and the Kotlin fallback and the ViewModel scope opt-in are corrected.
Update: `/plugin marketplace update koin-skills`.

### Fixed
- Loading an annotated module by hand (`rules.md` §5, `koin-annotations.md`, `testing.md`): the form is `modules(T::class)`, compile checked for one module or several. `module<T>()` and `modules(X().module())` with a single module give a green build with no warning (plugin 1.2.3 and 1.2.4): they are no longer written. `modules(A().module(), B().module())` is checked. The Koin KSP property `AppModule().module` stays banned
- Mixing styles (`rules.md` §5): `includes(AnnotatedModule().module())` in a DSL module compiles but isn't checked, and a DSL definition that uses a type of that module gets a false `KOIN-D004`. Both styles are loaded in the same `startKoin { }`
- Compile safety (`rules.md` §6, `gradle.md`): the plugin warns with `KOIN-W…` when it skips the graph check (`modules(*mods)` → `KOIN-W003`, a `startKoin` module with no DSL definition of its own, an app module that only `includes(...)` children counting for none → `KOIN-W013`), but from 1.2.4 those warnings show only with `koinCompiler { userLogs = true }`. A default build is green and silent, so "check that the check runs" stays
- `checkModules()` is deprecated, `verify()` is not (`rules.md` §6, `testing.md`, `di-migration`): no graph test with the plugin; without it, a `verify()` test is proposed. `koin-setup` "Done when" no longer asks for a "graph-check test"
- `di-migration` (Koin 3.x → 4.x): below Kotlin 2.3.20, the Koin 4.2.2 runtime works without the plugin on Kotlin 2.3.x (JVM and iOS tested on 2.3.10) and on Kotlin 2.2.x for the JVM and Android only. Kotlin 2.1 fails on the metadata version, and iOS on 2.2.x fails with "incompatible ABI version". Below 2.2, or 2.2.x with a native target, the project stays on its current Koin
- `scopes.md`: `viewModelScopeFactory()` and `viewModelScope { }` need an opt-in (`KoinViewModelScopeApi`, plus `KoinExperimentalAPI` for the DSL), given as a `compilerOptions { optIn }` in the module's build file, and the two missing imports are listed

## [2.0.4] - 2026-12-04

Patch release: the plugin fits the Anthropic directory's 500 KiB cap, migrated lifetimes follow each source framework, Kodein set bindings and `multiton` are flagged in the plan, and the Navigation 3 Activity delegate compiles.
Update: `/plugin marketplace update koin-skills`.

### Fixed
- Navigation 3 (`entry-points.md`): from an Android `Activity`, `by entryProvider<Any>()` — or the route type when `NavDisplay` is typed. `by entryProvider()` doesn't compile: nothing gives the delegate its type argument
- `di-migration` (Kodein): the set binding API is `bindSet<T>`, `inBindSet<T>`, `bindArgSet<A, T>` (and the legacy `inSet()`, `addInBindSet`), not `bindings.set { add(...) }`, so the inventory now finds them. Each element becomes its own definition bound to `T` and consumers inject `List<T>`, as for every other source — not a `single<List<T>>` / `single<Map<P, T>>`, whose erased key competes with the Compiler Plugin's `List<T>` resolution
- `di-migration` (Kodein): `multiton` maps to a cache class that builds the instances (a plain one is a warning: consumers change). With a reference maker (`softReference`, `weakReference`, `threadLocal`) and for `bindArgSet`, it is a blocker: the user picks an option
- `di-migration` (Hilt): `@InstallIn(ViewModelComponent::class)` holds the ViewModels' dependencies, not the ViewModel: unscoped bindings → `@Factory`, `@ViewModelScoped` → `@ViewModelScope`, and `@HiltViewModel` → `@KoinViewModel`. An unscoped binding in a component other than `SingletonComponent` → `@Factory`: only a scope annotation maps to a Koin scope
- `di-migration` (Toothpick): `bind(X).to(Y)` creates a new instance per injection → `@Factory`; `.singleton()` → `@Singleton`
- `di-migration` (Dagger, Hilt, Toothpick): `@Inject` fields and assisted classes → `by inject()` at an entry point, constructor injection in a normal class; `get { parametersOf(…) }` in a normal class is a service locator, asked first
- `di-migration` (KSP, DSL): no root module without `@Configuration` and no `single(named("x"))` left in the AFTER examples

### Changed
- `di-migration`: the per-source references can mark a row as a **Warning** or a **Blocker**. The plan (Step 2) names each one with its file; a blocked binding isn't migrated until the user chooses, and stays in the old container behind the bridge. A Blocker keeps a module out of the first targets, and Step 8 checks that none is left
- Plugin size: `plugin/` goes from 562 KiB to 459 KiB of text, under the Anthropic directory's 500 KiB cap. The migration guides and the shared references point to the file that owns a topic instead of restating it, Markdown tables are compacted, and the `plugin/LICENSE` copy is dropped (`plugin.json` still declares Apache-2.0). `./build.sh` fails above 500 KiB
- Startup values (`entry-points.md`) no longer read `BuildConfig`, and the version lookup (`rules.md`) no longer shows a download command

## [2.0.3] - 2026-12-04

Patch release: Kodein optional dependencies and several interface bindings map to code that compiles, and the plugin moves to `plugin/` so the Anthropic plugin directory accepts it.
Update: `/plugin marketplace update koin-skills`.

### Fixed
- `di-migration` (Kodein): `by instanceOrNull()` → a nullable constructor parameter by default; at an Android / framework entry point, `by lazy { getKoin().getOrNull() }`, or `scope.getOrNull()` in a component with its own scope. The unprefixed `by injectOrNull()` didn't compile there. An optional dependency Kodein still owns is bridged first, only where Kodein binds it: nothing checks a `T?` at compile time
- Several interfaces (Compiler Plugin DSL): `single<Impl>() binds arrayOf(A::class, B::class)`. The chained `bind A::class bind B::class`, shown until now in the cheat sheet and the DSL migration guide, doesn't compile: after the first `bind` the definition is typed as `A`. List only types the class implements: `binds` doesn't type-check them

### Changed
- Plugin folder: the plugin now lives in `plugin/` (marketplace source `./plugin`), and the build tooling stays at the repo root. Marketplace installs and `npx skills add` work as before. From a clone, use `claude --plugin-dir koin-skills/plugin` and copy skills from `koin-skills/plugin/skills/`
- Startup values (`entry-points.md`): `androidContext`, or `koin.declare` + `@Provided`. The properties row and the `BuildConfig` sample are gone, and a Dagger `@BindsInstance` argument maps to one of these two

## [2.0.2] - 2026-11-05

Patch release: versions resolved at task time, so a new Koin or Compiler Plugin release needs no skill update — and never a pre-release unless asked.
Update: `/plugin marketplace update koin-skills`.

### Changed
- Versions (`rules.md` §3): the latest **stable** `x.y.z` from the Maven Central `<version>` list, compared number by number — never the `<release>` / `<latest>` tag, which can point at a pre-release (`4.3.0-Beta1` today). Pre-releases only on request. The table is now the floor and the offline fallback, not the default
- Koin and Compiler Plugin checked as a pair against the plugin's release notes; project Kotlin older than the list → the newest plugin that lists it, newer → the latest plugin with a note; GitHub unreachable → said as unverified
- A project that already pins Koin and the plugin keeps its versions, unless the task is the upgrade or a version-specific workaround applies — then the upgrade is proposed first
- Version-specific workarounds name the release that fixed them ("below 1.2.3"): skipped on that release or later. The cross-module `@InjectedParam` `[KOIN-D001]` note (#115, #143) is now bounded to below 1.2.3
- Versions come from Maven Central, not from the Kotzilla MCP nor the reference files
- Compiler Plugin floor raised to `1.2.3` (false cross-module `KOIN-D001` fixed in 1.2.2 / 1.2.3)
- `koin-diagnose`: Step 0 reads the Compiler Plugin version; a `[KOIN-…]` error on a plugin below the latest stable is checked against the version-specific notes first
- `koin`: a Kotlin bump in a Compiler Plugin project checks the pair

## [2.0.1] - 2026-10-30

Patch release: Compiler Plugin DSL guidance from real migrations, distinct types before qualifiers, and checking that the compile-time check actually runs.
Update: `/plugin marketplace update koin-skills`.

### Changed
- Interface binding: infix `bind I::class` by default; `.bind<I>()` when the project already uses it; `withOptions { }` only alongside other options
- Qualifiers: distinct types first (one type per role, or a thin wrapper); when a qualifier is still needed, an annotation on the class, the constructor parameter or the function builder. Third-party types: `@Named fun x(): T` + `single { create(::x) }`; `named("x")` is Classic DSL only
- Multibinding: binding the same class twice needs a qualifier; generic parameterizations are erased; a redefinition in the same module silently overrides
- `koin-setup`: Step 6 proposes a graph-check test

### Added
- "Check that the check runs": modules passed as `modules(*mods)` are not checked at compile time; an `initApp()` wrapper calling `startKoin { }` is
- Multi-module DSL apps: the graph is checked where `startKoin` is compiled; `module<T>()` / `modules(T::class)` only inside `startKoin { }`
- Gradle: an `implementation` boundary can cause a false KOIN-D001; fix with `api` or a direct dependency
- `di-migration`: "Switching from Koin Annotations" to the Compiler Plugin DSL (optional, top-down); defaulted constructor parameters edge case

## [2.0.0] - 2026-10-21

New plugin **`koin`**, the official Koin skills, succeeding `koin-migration` (1.0.0, migration only).
Install: `/plugin marketplace add InsertKoinIO/koin-skills` then `/plugin install koin@koin-skills`.

### Added
- Four skills:
  - `koin-setup`: set up Koin in a new or legacy project, or next to a DI container the user keeps
  - `koin`: write Koin code in the project's style, and push back on DI mistakes
  - `di-migration`: migrate from Hilt, Dagger, Toothpick, Kodein, **Metro**, Koin 3.x, Koin DSL or Koin KSP, progressively, module by module
  - `koin-diagnose`: Koin errors and crashes, and app behavior (static suspects, proof with Kotzilla)
- Shared references used by every skill: rules, DI principles, Gradle, entry points, scopes, testing, Annotations, Compiler Plugin DSL, bridging, Kotzilla
- Bridging with an existing container (`bridging.md`): `koin-dagger-bridge` for Hilt (`dagger<T>()` on an `@EntryPoint`, both styles), Dagger 2, Toothpick, Kodein and Metro; two containers at startup
- Kotzilla MCP Server bundled with the plugin (`plugin:koin:kotzilla`), inactive until the user signs in through `/mcp`
- Scopes: "Choose the scope": no scope, then a scope archetype (ViewModel preferred, Activity, retained Activity, Fragment), a custom scope only when none fits; scope with a runtime value; scope test recipe
- Startup values (`androidContext`, `koin.declare` + `@Provided`, `@Property`); keyed ViewModels in Compose
- One multibinding pattern for every source: each element a `@Named` definition bound to `T`, consumers inject `List<T>`

### Changed
- Kotzilla is always proposed with its purpose, never forced: a decline holds for the whole conversation, the user signs in and approves installs, and every skill works without it
- Compile safety: the Compiler Plugin checks every DSL form, Classic included (full graph at the entry point + every call site). Converting to Compiler Plugin DSL is optional; the compile-safety proposal is "add the Compiler Plugin", not a rewrite
- DSL terminology aligned with insert-koin.io: **Compiler Plugin DSL** `single<T>()` (was "Safe DSL"), **Constructor DSL** `singleOf(::T)` (was "Autowire DSL"), **Classic DSL** `single { T(get()) }`
- Minimum versions: Kotlin 2.3.20, Koin 4.2.2, Compiler Plugin 1.2.1, with the latest checked on Maven Central
- Graph verification is compile-time; `checkModules()` / `verify()` no longer emitted
- Compose: `koin-compose` + `koin-compose-viewmodel`; `KoinContext` removed (deprecated)
- Repo: sources in `src/`, complete skills generated in `skills/` (committed, the installed plugin); release asset `koin-plugin.zip`; evals moved to a separate repo

### Fixed
- Annotated modules load with `startKoin { module<T>() }` or `modules(T::class)`; `modules(module<T>())` doesn't compile
- Android scope archetypes and `@KoinWorker` are in `org.koin.android.annotation`; `.bind<T>()` is `org.koin.dsl.bind`; custom qualifiers use `qualifier<T>()`
- `koin-dagger-bridge` is Hilt-only and one-way (Koin reads Hilt); the old framework is removed only at the end of a migration
- Dagger `@Component.Factory` / `@Component.Builder` inputs map to startup values, not `@InjectedParam`
- `Provider<T>` maps to `Lazy<T>`; `Scope.get()` per call is a service locator and needs the user's OK
- Compiler Plugin DSL without the Compiler Plugin fails at runtime, not "compiles without checks"

## [1.0.0] - 2026-04-14

Initial release.

### Migration paths
- Hilt (+ Dagger) → Koin 4.x + Koin Compiler Plugin (annotations output)
- Dagger 2 (no Hilt) → Koin 4.x + Koin Compiler Plugin (annotations output)
- Toothpick → Koin 4.x + Koin Compiler Plugin (annotations output)
- Koin KSP Annotations → Koin Compiler Plugin (annotations preserved)
- Kodein → Koin 4.x + Koin Compiler Plugin (Safe DSL output)
- Koin 3.x → Koin 4.x Safe DSL + Koin Compiler Plugin
- Classic Koin DSL → Safe DSL + Koin Compiler Plugin

Greenfield projects and manual-DI / service-locator code are intentionally out
of scope — this skill is for framework-to-framework migration. The same output
rules apply if you follow the official Koin docs at https://insert-koin.io.

### Non-negotiable rules
- **Always target the Koin Compiler Plugin** — never Koin KSP (`koin-ksp-compiler`)
- **Minimum versions**: Kotlin ≥ `2.3.20` (K2 only), Koin ≥ `4.2.1`, Koin Compiler Plugin ≥ `1.0.0-RC1`. At Step 3, always try to resolve newer Koin and Compiler Plugin versions via Kotzilla MCP / Maven Central / GitHub releases — minimums are not targets. Confirm with the user before bumping the Compiler Plugin (RC API may shift).
- **Output style per source** (see table above) — do not emit annotations for Kodein migrations
- **Prefer `@Singleton` over `@Single`** — both are Koin Annotations, `@Singleton` reads more naturally and matches JSR-330
- **Module access**: `modules(module<AppModule>())` (reified helper), never `AppModule().module` (old KSP pattern)
- **App wiring (annotations)**: `@KoinApplication` + the **triad** on every module — `@Module` + `@Configuration` + `@ComponentScan("own.package")`; missing any silently breaks cross-Gradle-module discovery (runtime `NoDefinitionFoundException`, not a compile error)
- **App wiring (DSL)**: plain `startKoin { modules(appModule, ...) }`, no `@Configuration`
- **Safe DSL forms** — prefer `single<T>()` (reified, compiler resolves ctor) or `single { create(::T) }`; classic lambda `single { T(get()) }` is fallback only for third-party types
- **Safe DSL qualifiers** — `@Named` on the class declaration + reified `single<T>()`; do **not** write `single<T>(named("x")) { ... }` for classes you own (that's classic DSL, fallback only)
- **Kodein qualifiers** — always `@Named`, never custom `@Qualifier` annotations (preserves Kodein's string-tag semantics)

### Workflow
- **8-step per-module loop** — Inventory → Plan → Gradle → Generate → Wire → Update Sites → **Validate** → Final Cleanup
- **Ranked module selection** — leaf modules, few bindings, simple types, feature over core, self-contained call sites; defer `AppModule`, `@EntryPoint`, Workers, custom components
- **Per-module validation** runs after every module, not only at the end — build green + runtime smoke test + MCP verification + commit before next module
- **Progressive migration** — new Koin module alongside the old container; never rewrite in place; remove the old framework only when the last binding has moved

### Bridging (Koin + legacy DI coexisting)
- **Hilt (library)** — `koin-android-dagger`
- **Hilt (annotations)** — `@Singleton fun` inside a `@Module @Configuration` class using `EntryPointAccessors.fromApplication(...)`; bridge module **must** carry `@Configuration`
- **Hilt (Safe DSL)** — `Scope.dagger<T>()` helper via `EntryPoints.get(...)`
- **Dagger 2 (no Hilt)** — `AppComponent` instance on `Application` + `@Singleton fun` delegations in a `@Module @Configuration` bridge module
- **Toothpick / Kodein** — analogous function-style bridges in the per-source references
- **Dual-container Application** — `@HiltAndroidApp @KoinApplication`; `super.onCreate()` **before** `startKoin<App>` so the legacy graph is live when Koin bridges call it
- **Compile-time graph check** — relax the Koin Compiler Plugin's strict verification in Gradle for the migration window; re-enable when the last bridge call is removed
- **Convention plugin gotcha** — `libs.koin.compiler.gradlePlugin` needs `implementation`, not `compileOnly`, when applied via a convention plugin that uses `configure<KoinGradleExtension> { }`

### References (cheat sheets)
- `references/koin-annotations.md` — imports, triad, bindings, modules, scopes, parameters, retrieval for **Koin Annotations + Compiler Plugin** output
- `references/koin-safe-dsl.md` — imports, definition forms, interface binding, qualifiers, scopes, retrieval for **Safe DSL + Compiler Plugin** output
- `references/<source>-to-koin.md` — per-framework mappings for every supported source, with progressive-migration recipes and bridge helpers

### Kotzilla MCP integration
Use the Kotzilla MCP Server (`https://mcp.kotzilla.io/mcp`) for:
- **Knowledge** — DI / data / architecture patterns, best practices, current Koin versions
- **Fixes** — runtime crashes, missing bindings, scope/lifecycle issues; ask for the fix, not the explanation
- **Observability & performance** — DI graph, scope lifecycle, mobile vitals (startup, screen rendering, navigation latency, background work)

Install: `claude mcp add kotzilla --transport http https://mcp.kotzilla.io/mcp`.
Free account at https://kotzilla.io.

### Plugin / evals
- `.claude-plugin/plugin.json` with full marketplace metadata (homepage, repository, license, keywords)
- Apache 2.0 LICENSE
- `evals/evals.json` — scenario tests covering every migration path
- `build.sh` — validates plugin layout, zips `.skill` and `.zip` marketplace bundle
- `release.sh` — local GitHub Release publishing with changelog-driven notes
