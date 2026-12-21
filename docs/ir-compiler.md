# IR compiler API compatibility & deprecations

The `:compiler` module is a Kotlin IR compiler plugin. It builds against Kotlin's **IR compiler API**,
which JetBrains explicitly treats as *unstable* — signatures can be deprecated and later removed between
Kotlin releases. This document tracks the deprecated API we currently rely on, so a future Kotlin bump
that *removes* one of these doesn't catch us by surprise.

## Compatibility policy

- traceweave targets a **single** Kotlin version, currently **2.5.0**. Older Kotlin versions are served by
  older traceweave releases (0.1.3 for Kotlin 2.3.0 and 2.4.0).
- A deprecation warning is **not** a reason to migrate immediately. We migrate when the deprecated API is
  actually *removed* from the Kotlin version we target.

## Currently-tracked deprecations

All in `compiler/src/main/kotlin/dev/one2/traceweave/compiler/TraceWeaveIrExtension.kt`, inside
`generate()`:

| API | Location | Deprecated since | Used for | Suggested replacement |
|---|---|---|---|---|
| `IrPluginContext.referenceFunctions(CallableId)` | `TraceWeaveIrExtension.kt` ~L106 | Kotlin 2.4.0 | Resolve the `TraceWeave.handle` runtime function symbol that traced call-sites are wrapped with | `finderForBuiltins()` / `finderForSource(fromFile)` |
| `IrPluginContext.referenceClass(ClassId)` | `TraceWeaveIrExtension.kt` ~L109 | Kotlin 2.4.0 | Resolve the `TraceWeave` singleton object (dispatch receiver for the `handle()` call) | `finderForBuiltins()` / `finderForSource(fromFile)` |

Both still compile and pass `:compiler:test` on 2.5.0 — they only emit `w: ... is deprecated` warnings.

## Opt-ins

| API | Location | Opt-in required since | Used for |
|---|---|---|---|
| `CommonConfigurationKeys.MESSAGE_COLLECTOR_KEY` | `TraceWeavePluginRegistrar.kt` | Kotlin 2.5.0 (`@MessageCollectorAccess`) | Report which functions were instrumented |

Kotlin discourages direct access to the message collector and suggests `CompilerConfiguration.report`.

## When one of these is removed

1. `:compiler:test` (or `:compiler:compileKotlin`) will fail to compile against the new Kotlin, not just
   warn.
2. Migrate the affected call to the suggested replacement (`finderForBuiltins()` for the runtime symbols).
3. Update the tables above.
