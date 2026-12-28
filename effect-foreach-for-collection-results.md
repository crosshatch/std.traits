---
name: effect-foreach-for-collection-results
path: "**/*.{ts,tsx,mts,cts}"
content: \.push\(
subject: Loops in Effect code that run an Effect for each item of a collection and push each result into a mutable array. Exclude a loop that returns or fails early, uses the results of earlier iterations, or fills more than one collection.
assertion: The traversal is an Effect.forEach that returns the collected results, not a loop with an accumulator array. It keeps the loop's order and concurrency. Items the loop skips are filtered out before the traversal or flattened out of its results.
purpose: Effect.forEach states the traversal, the collected result and its concurrency in one expression. A loop with an accumulator spreads them over several statements and hides whether the order matters.
---

```diff
-const results = []
-for (const item of items) {
-  results.push(yield* process(item))
-}
+const results = yield* Effect.forEach(items, process)
```
