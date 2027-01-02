---
name: accurate-service-operation-error-unions
path: "**/*.{ts,tsx,mts,cts}"
subject: Errors exposed by each operation in an explicit Effect service contract.
assertion: "Each operation exposes only the errors it can actually produce, not a shared catch-all error union. This includes an error class with a tagged-union reason that covers a whole module or concept: when an operation can fail with only some of the reason's cases, and the remaining cases belong to other operations, the operation exposes an error class of its own whose reason lists only its cases. Operations that fail in the same ways share one error class."
purpose: Allow callers to reason about and handle only failures that are possible for the operation.
---

```diff
-readonly read: (id: Id) => Effect.Effect<Item, ReadError | WriteError>
+readonly read: (id: Id) => Effect.Effect<Item, ReadError>
```

A store error whose reason is `NotFound | Unreadable | Conflict`, where only `write` can produce `Conflict`:

```diff
-readonly read: (name: TraitName) => Effect.Effect<Trait, TraitStoreError>
-readonly write: (trait: Trait) => Effect.Effect<void, TraitStoreError>
+readonly read: (name: TraitName) => Effect.Effect<Trait, TraitReadError>
+readonly write: (trait: Trait) => Effect.Effect<void, TraitWriteError>
```
