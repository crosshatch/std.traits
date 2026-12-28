---
name: flow-for-forwarding-callbacks
path: "**/*.{ts,tsx,mts,cts}"
content: =>\s*(?:pipe\(|\w+\.pipe\()
subject: Arrow functions with one plain identifier parameter whose whole body pipes that parameter itself through transformations, as pipe(input, ...) or input.pipe(...), and uses it nowhere else. Exclude arrows that pipe a property of the parameter, a destructured part of it, or a value built from it, and pipelines that are not an arrow's body.
assertion: The function is written as flow of its stages, or as the stage itself when there is only one, instead of an arrow that names the parameter only to pipe it. Keep the arrow when the caller passes further arguments that the first stage would accept, such as the index Effect.forEach or Array.map passes reaching a decoder's options parameter, and when flow would lose types the parameter's annotation or the function's type parameters supply.
purpose: flow states the composition without a parameter that exists only to be forwarded. The exceptions matter because flow hands every argument to its first stage, so a rewrite can silently change behavior.
---

```diff
-Stream.map((batch) => batch.pipe(Result.getOrThrow, Record.keys))
+Stream.map(flow(Result.getOrThrow, Record.keys))
```

Kept as an arrow: Effect.forEach also passes the index, which the decoder would take as its options.

```ts
Effect.forEach(items, (fields) => pipe(fields, S.decodeEffect(Trait), Effect.flatMap(resolve)))
```

Not in scope: the piped value is a property, not the parameter.

```ts
Effect.flatMap((result) => pipe(result.structuredContent, S.decodeUnknownEffect(Reply)))
```
