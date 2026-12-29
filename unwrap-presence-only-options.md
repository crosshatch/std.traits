---
name: unwrap-presence-only-options
path: "**/*.{ts,tsx,mts,cts}"
content: Option\.(?:isSome|isNone)\(
subject: Effect Option values that are only checked for presence with Option.isSome or Option.isNone and then read through .value.
assertion: An Option used only to check presence and read its value is unwrapped once with Option.getOrUndefined, as in yield* lookup.pipe(Effect.map(Option.getOrUndefined)), and then tested with an explicit undefined check and read directly. It is not kept as an Option and repeatedly tested with Option.isSome or Option.isNone and read through .value. The Option is kept when it is passed on or returned as an Option, when its combinators such as Option.map, Option.match or Option.getOrElse are used, when only its presence is needed and its value is never read, or when Some(undefined) must stay distinct from None.
purpose: Presence checks stay short when the richer Option representation adds nothing.
---

```diff
-const result = yield* lookup
-if (Option.isSome(result)) use(result.value)
+const result = yield* lookup.pipe(Effect.map(Option.getOrUndefined))
+if (result !== undefined) use(result)
```

Fine: the Option is returned as an Option.

```ts
const cached = yield* read
return Option.isSome(cached) ? cached : yield* refresh
```
