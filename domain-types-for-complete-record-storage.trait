---
name: domain-types-for-complete-record-storage
path: "**/*.{ts,tsx,mts,cts}"
subject: Storage operations that create or replace a complete domain record, such as a store's save, add or put. Exclude operations that update only part of a record.
assertion: The operation takes the record as its existing domain type, not as separate per-field parameters or a hand-written copy of its fields, and it persists every field of the record, including optional ones. A key the record does not contain may be passed beside it.
purpose: A storage signature that restates a record's fields drifts from the domain type, and one that lists them silently drops a field added later.
---

```diff
-const add = (name: TraitName, body: string) => persist({ name, body })
+const add = (trait: Trait) => persist(trait)
```
