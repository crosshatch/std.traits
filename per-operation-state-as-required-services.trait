---
name: per-operation-state-as-required-services
path: "**/*.{ts,tsx,mts,cts}"
content: Context\.Reference
subject: State that Effect code shares for the length of one operation, such as a snapshot or lookup taken once for a CLI command, a request or a tool call.
assertion: State shared for the length of one operation is a Context.Service whose layer takes the value once and is provided at the operation's boundary, such as the command or tool handler, and the code inside reads the service. It is not an optional Context.Reference whose default falls back to recomputing and which is filled and invalidated by hand. Code that changes what the state describes and carries on provides a fresh value to what follows. Context.Reference stays for settings with a real default, such as a policy, a limit or a logger.
purpose: A required service shows the dependency in types, so a missing boundary fails to compile instead of silently recomputing, and the state has one explicit place where it is taken.
---

```diff
-class Memo extends Context.Reference<Cached | undefined>("Memo", { defaultValue: () => undefined }) {}
-export const listing = Effect.gen(function* () {
-  const memo = yield* Memo
-  return yield* memo === undefined ? read : memo.cached
-})
+export class CurrentListing extends Context.Service<CurrentListing, Listing>()("CurrentListing") {}
+export const layer = Layer.effect(CurrentListing, read)
+
+// at the command or tool handler
+handler.pipe(Effect.provide(layer))
```
