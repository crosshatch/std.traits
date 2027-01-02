---
name: inline-single-use-effect-values
path: "**/*.{ts,tsx,mts,cts}"
content: Effect\.gen\(
subject: Unexported module-level constants that hold an Effect value, such as an Effect.gen block, and are not functions.
assertion: An unexported Effect constant referenced exactly once is written inline at that one use, as the head of the pipeline that consumes it, whatever its length. It stays a separate constant when it is referenced more than once, when it is exported, or when its type is also named through typeof.
purpose: A value with one consumer reads in one place, without a second name for the reader to follow from the definition that uses it.
---

```diff
-const read = Effect.gen(function* () {
-  const { root } = yield* GitRoot
-  return yield* list(root)
-}).pipe(Effect.withSpan("GitFiles.listing"))
-
-export const layer = Layer.effect(CurrentListing, read)
+export const layer = Effect.gen(function* () {
+  const { root } = yield* GitRoot
+  return yield* list(root)
+}).pipe(Effect.withSpan("GitFiles.listing"), Layer.effect(CurrentListing))
```
