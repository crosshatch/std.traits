---
name: name-repeated-types-for-shared-abstractions
path: "**/*.{ts,tsx,mts,cts}"
subject: Non-trivial TypeScript type expressions, such as a full function signature or a multi-member object type, written out in full at two or more declarations in one module. Exclude short expressions such as a single instantiation of a generic like Option.Option<A> or Effect.Effect<A, E>.
assertion: When the repeated expression stands for the same abstraction, it is declared once as a descriptively named type and that name is used at each site, with generic parameters and their relationships preserved. Interchangeable roles in one contract, such as primary and fallback, before and after, or sibling handlers, are the same abstraction. Types that only happen to share their current structure and represent concepts that evolve independently stay separate.
purpose: A shared contract is stated once, so a change to it reaches every use, and copies of one signature cannot drift apart unnoticed.
---

For example, a loader signature repeated for a primary and a fallback source is named once.

```diff
-interface Sources<K, V> {
-  readonly primary: (keys: ReadonlyArray<K>) => Effect.Effect<Map<K, V>>
-  readonly fallback: (keys: ReadonlyArray<K>) => Effect.Effect<Map<K, V>>
-}
+type Loader<K, V> = (keys: ReadonlyArray<K>) => Effect.Effect<Map<K, V>>
+interface Sources<K, V> {
+  readonly primary: Loader<K, V>
+  readonly fallback: Loader<K, V>
+}
```
