---
name: initializer-owned-resource-creation
path: "**/*.{ts,tsx,mts,cts}"
subject: Code that reads, writes or opens a resource that may validly not exist yet on first use, such as a cache file, a settings file, a database or their parent directory, together with the function that creates that resource.
assertion: The function that owns the resource creates it when absent, including any parent directory a filesystem resource needs, and a read of a resource that does not exist yet yields the normal empty state. Callers neither check existence before calling an operation that would create the resource, nor create it or its directory themselves when the operation they call already does, nor fail with a missing-resource error for that valid initial state. An absence that is a real error, such as a file the user named, and a check that only chooses between behaviors without failing are outside this rule.
purpose: First-use setup lives in one place, so callers cannot disagree about it, and a fresh installation behaves like an empty one instead of an error.
---

A caller repeats creation that the writer it calls already performs.

```diff
-yield* fs.makeDirectory(cacheDirectory, { recursive: true })
 yield* JsonFile.write(indexFile, text)
```

A read fails on a file that has simply not been written yet.

```diff
-if (!(yield* fs.exists(indexFile))) {
-  return yield* MissingIndexError.make({ indexFile })
-}
-const text = yield* fs.readFileString(indexFile)
+const text = yield* fs
+  .readFileString(indexFile)
+  .pipe(Effect.catchReason("PlatformError", "NotFound", () => Effect.succeed("[]")))
```

A writer that does not create its file's directory leaves that to its caller, which conforms.
