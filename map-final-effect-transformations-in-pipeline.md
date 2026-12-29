---
name: map-final-effect-transformations-in-pipeline
path: "**/*.{ts,tsx,mts,cts}"
content: yield\*
subject: In an Effect generator, a const bound to a yielded Effect's result whose only use is a pure transformation in the return statement that immediately follows, where that return yields nothing. This includes returns that pass the value to a function, read a property of it, or build an object, array, tuple or template from it. Exclude values used more than once or in any statement other than that return.
assertion: "The transformation stays in the Effect's pipeline and its result is returned directly: return yield* effect.pipe(Effect.map(f)). Pass f point-free or in its data-last form where one exists, such as Effect.map(Array.map(transform)), compose a nest with flow, use a dedicated combinator such as Effect.asSome where one fits, and otherwise use a lambda. When the binding and return are the generator's only statements, the composed Effect replaces the generator."
purpose: A final pure transformation attached to the Effect that produces its input reads as one step, without a temporary name that only carries the value across one line.
---

```diff
-const items = yield* load
-return Array.map(items, transform)
+return yield* load.pipe(Effect.map(Array.map(transform)))
```

```diff
-const added = yield* copyAssessments(directory)
-return Option.some(added)
+return yield* Effect.asSome(copyAssessments(directory))
```

```diff
-const digest = yield* hash(content)
-return { file, digest }
+return yield* hash(content).pipe(Effect.map((digest) => ({ file, digest })))
```
