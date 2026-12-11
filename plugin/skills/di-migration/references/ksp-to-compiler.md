# Koin KSP Annotations → Koin Compiler Plugin Migration Reference

> **Setup & versions** — Gradle: `references/gradle.md` · versions: `references/rules.md` §3 · exact syntax: `references/koin-annotations.md` / `references/koin-compiler-plugin-dsl.md`.

## Table of Contents
1. [Progressive Migration](#progressive-migration)
2. [What Changes Overview](#what-changes-overview)
3. [KSP Removal Checklist](#ksp-removal-checklist)
4. [Generated `.module` → discovery](#generated-module--discovery)
5. [New Features](#new-features)
6. [KMP Migration](#kmp-migration)
7. [Multi-Module Projects](#multi-module-projects)
8. [Compile-Time Safety](#compile-time-safety)
9. [Verification Checklist](#verification-checklist)

---

## Progressive Migration

1. **Whole project, once (Step 3)** — KSP for Koin out, Compiler Plugin + BOM
   in, for every Gradle module together: Koin KSP and the Compiler Plugin can't
   share a build. The existing annotations keep working.
2. **Module by module (loop)** — per Gradle module: imports, `.module` call
   sites, scope annotations and the discovery triad, validated before the next.

Nothing is rewritten in place in one pass.

## What Changes Overview

| Aspect | KSP-based (Before) | Compiler Plugin (After) |
|---|---|---|
| Gradle plugin | `com.google.devtools.ksp` | `io.insert-koin.compiler.plugin` |
| Compiler dependency | `ksp("io.insert-koin:koin-ksp-compiler")` | Included via plugin — no separate KSP pass, faster builds |
| Annotations library | `io.insert-koin:koin-annotations:1.x/2.x` | `io.insert-koin:koin-annotations` via `koin-bom` |
| Generated files | `build/generated/ksp/*.kt` files | **None** |
| Module import | `import org.koin.ksp.generated.module` | No special import needed |
| KMP setup | Per-target `ksp(...)` + task hacks | Single plugin declaration |
| Kotlin version | K1 and K2 | **K2 only** (Kotlin ≥ 2.3.20) |
| @KoinViewModel import | `org.koin.android.annotation.KoinViewModel` | `org.koin.core.annotation.KoinViewModel` |

### What stays the same (no code changes)

- `@Single`, `@Singleton`, `@Factory`, `@Scoped` — migrated output emits `@Singleton` instead of `@Single`
- `@KoinViewModel` — import moves to `org.koin.core.annotation`; class, `@InjectedParam` and call sites unchanged
- `@Named("qualifier")`, `@Qualifier`
- `@InjectedParam`, `@Property("key")`, `@PropertyValue`
- `@Module`, `@Module(includes = [...])`
- `@ComponentScan("package")`
- `binds = [Interface::class]` parameter
- `createdAtStart = true` parameter

What changes beyond imports: generated `.module` → discovery (below); a `@Scope`
used alone gets `@Scoped` next to it — `@Scope` alone is not a definition
(`references/scopes.md`).

## KSP Removal Checklist

Sub-steps of Step 3 (Gradle, whole project) and the per-module loop.

### 1. Verify Prerequisites

Kotlin ≥ 2.3.20 and versions per `references/rules.md` §3; can't bump Kotlin → stay on KSP and say so.

### 2. Update Gradle Configuration (Step 3, all modules)

**In each module's `build.gradle.kts`:**

```kotlin
// REMOVE these:
plugins {
    // id("com.google.devtools.ksp") version "..."  ← REMOVE unless another processor (Room, Moshi…) uses it — keeping both can conflict
}

dependencies {
    // ksp("io.insert-koin:koin-ksp-compiler:...")  ← REMOVE
}

// REMOVE the ksp { } block:
// ksp {
//     arg("KOIN_USE_COMPOSE_VIEWMODEL", "true")
//     arg("KOIN_DEFAULT_MODULE", "false")
//     arg("KOIN_CONFIG_CHECK", "true")
// }
```

Add Koin per `references/gradle.md` — Compiler Plugin, `koin-bom`, only the artifacts the project needs (KMP: shared artifacts in `commonMain`, no per-target configuration). Versions: `references/rules.md` §3.

### 3. Update Imports and Module Loading (per module)

`@KoinViewModel` import ("What stays the same"), then "Generated `.module` → discovery".

### 4. DSL modules, if any

Keep their form — they're compile checked too; converting is optional: `references/dsl-to-compiler.md`.

### 5. Remove Generated File References

1. Delete `build/generated/ksp/` directories
2. Remove the KSP wiring:
   ```kotlin
   // REMOVE these lines from build.gradle.kts:
   // sourceSets.named("commonMain").configure {
   //     kotlin.srcDir("build/generated/ksp/metadata/commonMain/kotlin")
   // }
   // add("ksp<Target>", "io.insert-koin:koin-ksp-compiler:…")  ← every per-target line (KMP)
   // tasks.matching { it.name.startsWith("ksp") ... }.configureEach { ... }
   ```

### 6. Clean Build and Verify

```bash
./gradlew clean build
```

### 7. Keep Compile-Time Safety On

Compile safety is on by default — keep it on; options: `references/gradle.md`.

## Generated `.module` → discovery

```kotlin
// BEFORE (KSP) — generated extension
import org.koin.ksp.generated.module

startKoin {
    modules(AppModule().module)
}
```

AFTER: each root `@Module` gains `@Configuration` (triad); `@KoinApplication` + `startKoin<App>`: "App entry point" in `references/koin-annotations.md`; explicit loading: `references/rules.md` §5. Adding parentheses (`AppModule().module()`) compiles, but a single module isn't compile checked: don't stop there.

## New Features

- Top-level `@Singleton` / `@Factory` functions are found by `@ComponentScan` (KSP couldn't) — optional, not a migration step.
- `@Monitor` (the plugin wraps each public function in Kotzilla trace calls): keep existing ones; never add it unless the user accepted Kotzilla (`references/kotzilla.md`) — without the SDK on the classpath the plugin warns `KOIN-M001` and monitoring is off.

## KMP Migration

No per-target KSP (checklist step 5); common / platform modules: `references/rules.md` §7.

## Multi-Module Projects

Checklist step 2 in every module; each Gradle module's root carries the triad (`references/rules.md` §5). Keep existing `@Configuration("label")` / `@KoinApplication(configurations = [...])` labels as they are.

## Compile-Time Safety

Full graph + call sites (`references/rules.md` §6); per-parameter behavior: "Parameter resolution" in `references/koin-compiler-plugin-dsl.md`.

## Verification Checklist

- [ ] `com.google.devtools.ksp` plugin removed (or only kept for non-Koin processors)
- [ ] `ksp("io.insert-koin:koin-ksp-compiler")` dependency removed
- [ ] `ksp { }` block removed or cleaned of Koin-specific args
- [ ] `koin-annotations` resolved by the `koin-bom` — no pinned version
- [ ] `@KoinViewModel` import changed to `org.koin.core.annotation`
- [ ] `import org.koin.ksp.generated.module` and every `AppModule().module` removed
- [ ] Per-target KSP declarations and source set hacks removed (KMP projects)
- [ ] `build/generated/ksp/` directory deleted
- [ ] Every `@Scope` paired with `@Scoped` (or a scope archetype)
