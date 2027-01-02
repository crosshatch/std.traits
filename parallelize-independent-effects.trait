---
name: parallelize-independent-effects
path: "**/*.{ts,tsx,mts,cts}"
content: yield\*
subject: Effect operations yielded one after another in one workflow that wait on something, such as requests, file reads, queries or child processes. Exclude yields that wait on nothing, such as service lookups, Ref.make, Semaphore.make and decoding an in-memory value, and yields that only register declarations for an engine to run later, such as Alchemy resource declarations.
assertion: Operations that do not depend on one another's results and can safely overlap are composed with Effect.all and an explicit concurrency option, unbounded for a predictably small group and bounded where resource or rate limits apply, instead of sequential yields. Independence includes side effects, not only return values. Sequencing stays where a step needs an earlier result, where steps share mutable state or one resource and a step changes what the next observes, where side effects must happen in order, where resource lifecycle or failure semantics depend on the order, and in a test that exercises an operation case by case and asserts on each result before the next call.
purpose: Independent operations do not wait on each other, while dependencies and the concurrency policy stay explicit.
---

```diff
-const before = yield* score(draft)
-const after = yield* score(revision)
+const [before, after] = yield* Effect.all([score(draft), score(revision)], { concurrency: "unbounded" })
```

Not a violation: two saves to the same file whose final contents depend on their order, or a read that first repairs a file's permissions followed by another read of that file.
