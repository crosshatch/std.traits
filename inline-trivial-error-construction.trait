---
name: inline-trivial-error-construction
path: "**/*.{ts,tsx,mts,cts}"
content: Error
subject: Unexported helper functions, at module level or local to a function, whose whole body constructs one error from their arguments, used at catch, mapError, fail and similar failure-handling sites. Exclude exported constructors defined in the module or directory that owns the error type, and a failing Effect value bound once and yielded at several exits of one operation.
assertion: The error is constructed directly at the callback or failure site instead of through a private helper whose only behavior is forwarding a cause or other arguments into an error constructor. A helper that captures a fixed field or two is still only forwarding. Keep the helper when it does more than forward, such as validating, normalizing or choosing between errors, when it applies a policy several sites must share, or when it is called from several sites and inlining would repeat a construction with several fixed fields at each of them.
purpose: Error construction stays visible where the failure is handled, without a private name that adds a jump and no behavior.
---

```diff
-const failure = (cause: unknown) => LockError.make({ cause })
-effect.pipe(Effect.mapError(failure))
+effect.pipe(Effect.mapError((cause) => LockError.make({ cause })))
```

A helper that captures a fixed field is still only forwarding:

```diff
-const fail = (problem: string) => FileError.make({ path, problem })
-if (!stat.isFile) return yield* fail("not a regular file")
+if (!stat.isFile) return yield* FileError.make({ path, problem: "not a regular file" })
```

Kept: an exported constructor in the error's own module, such as `Database.invalidData`, and a helper that normalizes its argument before constructing.
