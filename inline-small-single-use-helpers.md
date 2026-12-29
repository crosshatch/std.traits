---
name: inline-small-single-use-helpers
path: "**/*.{ts,tsx,mts,cts}"
subject: Small named helper functions that are not exported, at module level or local to a function, whose logic belongs to the operation or domain that uses them. Exclude domain-neutral utilities such as generic string, collection, schema, SQL or syntax-tree helpers, helpers that only forward arguments into an error constructor, and named constant values.
assertion: "A small helper with exactly one call or reference site in its file is written inline in the operation that uses it instead of being named separately. Each site counts on its own: two calls are two uses, and a helper with no uses is unused, not single-use. Small means one expression of at most about five lines, such as a one-line transformation or a short conditional. A body with statements of its own, a pipeline of more than three stages, logic with nested helpers and code longer than about ten lines are not small. Keep the helper when it is reused, when it is a type guard that narrows for its caller, when it is a named predicate whose name states the condition a branch or rule tests, when its name otherwise materially improves readability, or when it marks a meaningful domain or API boundary."
purpose: A reader follows local behavior in one place instead of jumping to a name that adds navigation without a boundary.
---

```diff
-const getName = (item: Item) => item.name
-const names = Array.map(items, getName)
+const names = Array.map(items, (item) => item.name)
```

Kept: a helper used by three operations, a generic utility such as `SqlUtil.sumOrZero` with one caller, and a single-use predicate such as `isTagKey(node.key)` that names what a lint rule matches.
