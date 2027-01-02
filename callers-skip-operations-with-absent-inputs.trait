---
name: callers-skip-operations-with-absent-inputs
path: "**/*.{ts,tsx,mts,cts}"
subject: A function parameter typed to accept undefined or null whose absence makes the function skip its work, for example by returning its input or another argument unchanged.
assertion: "The parameter is required, and a caller that may lack the value decides whether to call the function, as in `directory === undefined ? operation : withSnapshot(operation, directory)`. An absent value stays in the parameter's type when the function does something of its own in that case, such as applying a default."
purpose: A function's signature and name say what it does, so a call cannot silently do nothing.
---

```diff
-const withSnapshot = (operation: Effect.Effect<void>, directory: string | undefined) =>
-  directory === undefined ? operation : save(operation, directory)
+const withSnapshot = (operation: Effect.Effect<void>, directory: string) => save(operation, directory)

-withSnapshot(run(args), args.snapshot)
+args.snapshot === undefined ? run(args) : withSnapshot(run(args), args.snapshot)
```
