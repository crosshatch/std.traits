---
name: resource-aware-bulk-concurrency
path: "**/*.{ts,tsx,mts,cts}"
content: concurrency:\s*(?:"unbounded"|\d|[A-Za-z_])
subject: The concurrency chosen for an operation that runs once per element of a collection, such as Effect.forEach, Effect.all over a mapped array, or a Stream stage that runs an Effect per element. A fixed tuple or struct of independent Effects is out of scope.
assertion: Concurrency is bounded when the collection can be large or its size is controlled from outside, such as files in a workspace, rows in a store or entries in user input, and each element takes a limited resource such as a file handle, a process, a connection or a model request. Unbounded concurrency is for a collection that is predictably small, or for work whose resource use a limiter elsewhere already controls, in which case no second limiter is added. A bound keeps any ordering and consistency the results need.
purpose: Bulk work runs in parallel where that helps, without exhausting file handles, connections or request quotas on a large input and without throttling work that is already limited.
---

```diff
-yield* Effect.forEach(files, (file) => fs.readFileString(file), { concurrency: "unbounded" })
+yield* Effect.forEach(files, (file) => fs.readFileString(file), { concurrency: 16 })
```

Fine: the requests pass through a limiter that the model layer already applies, so the fibers waiting on it are cheap.

```ts
yield* Effect.forEach(questions, (question) => model.decide(question), { concurrency: "unbounded" })
```
