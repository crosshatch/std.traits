---
name: inline-small-single-use-helpers
path: "**/*.{ts,tsx,mts,cts}"
subject: Small named helper functions that are not exported, at module level or local to a function, whose logic belongs to the operation or domain that uses them. Exclude domain-neutral utilities such as generic string, collection, schema or SQL helpers, helpers that only forward arguments into an error constructor, and named constant values.
assertion: "A small helper with exactly one call or reference site in its file is written inline in the operation that uses it instead of being named separately. Each site counts on its own: two calls are two uses, and a helper with no uses is unused, not single-use. Small means a few lines, such as a one-line transformation; multi-step logic, logic with nested helpers of its own and code longer than about ten lines are not small. Keep the helper when it is reused, when its name materially improves readability, or when it marks a meaningful domain or API boundary."
purpose: A reader follows local behavior in one place instead of jumping to a name that adds navigation without a boundary.
---

```diff
-const getName = (item: Item) => item.name
-const names = Array.map(items, getName)
+const names = Array.map(items, (item) => item.name)
```

The same helper used by three operations stays, and so does a generic utility such as `SqlUtil.sumOrZero` with one caller.
