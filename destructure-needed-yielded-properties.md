---
name: destructure-needed-yielded-properties
path: "**/*.{ts,tsx,mts,cts}"
content: = yield\*
subject: Local bindings whose whole initializer is an object result yielded from an Effect or a context service. Excludes test files, and bindings whose initializer only contains a yield inside a larger expression such as a conditional.
assertion: When only data properties of a yielded object are read, destructure them from the yielded result instead of binding the object. Keep the object bound when it is used as a whole, when its methods are called (agent.run(...), fs.readFileString(...)), when a property read is a getter that computes on access, so that destructuring would run it earlier or when it is not needed, or when the same effect is yielded more than once in a scope and each result needs its own name, such as before and after snapshots. If a property name collides with another binding such as a parameter, rename that binding instead of aliasing the property.
purpose: Make dependencies explicit at the binding site without unnecessary intermediate names.
---

```diff
-const paths = yield* WorkspacePaths
-const lockPath = paths.lock
+const { lock } = yield* WorkspacePaths
```
