---
name: initialize-service-invariants-once
path: "**/*.{ts,tsx,mts,cts}"
content: Layer\.(effect|scoped|unwrap)|Context\.(Service|Tag)
subject: "Effect layer and service constructions, such as an effect given to Layer.effect or a service's make effect, whose returned methods rely on setup: loading a module, building a client, key or configuration, or creating a synchronization primitive such as a semaphore, lock or cache."
assertion: Setup that is the same for every call on one service instance runs once in the layer's initialization effect, and the returned methods capture its result. No method repeats that setup on each invocation. Work that depends on a method's arguments, data that is deliberately refreshed on each call, and resources whose lifetime belongs to a single operation stay inside the method.
purpose: Per-call setup repeats work, and for primitives such as semaphores and caches it silently breaks sharing, because each call gets its own. Doing it at initialization also shows what the service instance owns and for how long.
---

```diff
 export const layer = Effect.gen(function* () {
   const fs = yield* FileSystem.FileSystem
+  const lock = yield* Semaphore.make(1)
+  const { parse } = yield* Effect.promise(() => import("./parser.js"))
   return Index.of({
     read: Effect.fn("Index.read")(function* (file: string) {
-      const lock = yield* Semaphore.make(1)
-      const { parse } = yield* Effect.promise(() => import("./parser.js"))
       return yield* lock.withPermit(fs.readFileString(file).pipe(Effect.map(parse)))
     })
   })
 }).pipe(Layer.effect(Index))
```
