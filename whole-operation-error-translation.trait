---
name: whole-operation-error-translation
path: "**/*.{ts,tsx,mts,cts}"
content:
  - mapError
  - catchTag
  - Effect\.catch
subject: Reusable Effect functions whose operation-specific error is meant to stand for every recoverable failure of the operation, as its documentation says or as the same translation on several stages shows. Exclude a function that turns one stage's failure into its own case or reason of an error while other failures propagate under their existing types, and an error that only represents a rejection raised from a successful value, such as with Effect.filterOrFail.
assertion: Every recoverable failure of the operation becomes that error. When the translation is the same for every stage, it wraps the whole function once, as a transformation argument of Effect.fn or one pipe around the body, instead of being repeated stage by stage or applied to only some stages. Stages translate separately only when each needs different context, such as a distinct message or field, or when the translation needs a value computed inside the function, and then no stage that can fail is left out. Failures of work the caller supplies and internal invariant violations stay outside the translation.
purpose: Callers handle one error for the operation. A translation applied stage by stage lets a forgotten stage fail with a different type.
---

```diff
-const save = Effect.fn("save")(function* (path: string, value: Config) {
-  const text = yield* S.encodeEffect(ConfigJson)(value).pipe(Effect.mapError((cause) => SaveError.make({ path, cause })))
-  yield* fs.writeFileString(path, text)
-})
+const save = Effect.fn("save")(
+  function* (path: string, value: Config) {
+    const text = yield* S.encodeEffect(ConfigJson)(value)
+    yield* fs.writeFileString(path, text)
+  },
+  (effect, path) => effect.pipe(Effect.mapError((cause) => SaveError.make({ path, cause })))
+)
```
