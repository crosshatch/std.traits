---
name: keep-decoded-configuration-on-context
path: "**/*.{ts,tsx,mts,cts}"
content:
  - Context\.(Service|Reference)
  - Layer\.(effect|succeed|sync)
subject: Effect context services and the layers that build them, in a codebase where decoded configuration is itself available from the context, either as its own service or as a field of one.
assertion: Decoded configuration stays whole in one place on the context, and code reads unchanged settings through it. A service's shape does not carry fields that only repeat individual settings copied out of the configuration, and a layer does not build a service by copying them across. Values derived from configuration, such as a normalized path, a compiled matcher or a semaphore sized by a setting, are real runtime state and stay as their own fields. A service whose values come from somewhere other than the decoded configuration, such as environment variables or fixed defaults, is not copying.
purpose: One source of truth for settings, and a visible line between what the user configured and what the program derived from it.
---

```diff
-return { concurrency: config.concurrency, semaphore }
+return { config, semaphore }
```

With configuration as its own service, the other service keeps only what it derived:

```diff
-Layer.effect(Checker, Effect.gen(function* () {
-  const { concurrency, threshold } = yield* CurrentConfig
-  return { concurrency, threshold, semaphore: yield* Semaphore.make(concurrency) }
-}))
+Layer.effect(Checker, Effect.gen(function* () {
+  const { concurrency } = yield* CurrentConfig
+  return { semaphore: yield* Semaphore.make(concurrency) }
+}))
```
