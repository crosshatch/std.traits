---
name: preserve-nonempty-collection-contracts
path: "**/*.{ts,tsx,mts,cts}"
content:
  - NonEmpty
  - \[0\]
  - \.at\(
  - \.length\b
  - \bhead
subject: Types of collections that construction or input validation guarantees to contain at least one element, in the code downstream of that guarantee.
assertion: The guarantee stays in the downstream types, as a nonempty collection type or as a required first element plus a collection of the rest. It is not widened to a possibly empty array that later code then checks for undefined, or fails on with a defect, only to recover what was already known. Validation at untrusted input boundaries stays.
purpose: Required elements are statically available, and code carries no runtime checks for states the input contract already excludes.
---

```diff
-const summarize = (batches: ReadonlyArray<Batch>) => {
-  const first = batches[0]
-  if (first === undefined) {
-    return yield* Effect.die("No batches")
-  }
-  return describe(first)
-}
+const summarize = (batches: Array.NonEmptyReadonlyArray<Batch>) => describe(Array.headNonEmpty(batches))
```
