---
name: inline-single-use-lookup-tables
path: "**/*.ts"
subject: Small module-local lookup tables that map keys to primitive constants, written as an object literal, Record or Map, and read in one expression. Exclude membership Sets and plain lists, such as a Set of method names tested with has.
assertion: Inline the table at its lookup site when the mapping remains easy to read. Keep a separate binding when identity or reuse matters, when the table has more than a handful of entries, or when the name explains otherwise unclear values.
purpose: Keep small mappings next to the code that uses them.
---

```diff
-const labels = { add: "Added", remove: "Removed" }
-const label = labels[kind]
+const label = { add: "Added", remove: "Removed" }[kind]
```

Not in scope: `const hooks = new Set(["beforeEach", "afterEach"])`, a membership test, not a mapping.
