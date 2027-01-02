---
name: batch-sql-statements-over-per-item-loops
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content:
  - \.delete\(
  - \.insert\(
  - \.update\(
  - \.select\(
  - DELETE FROM
  - delete from
  - INSERT INTO
  - insert into
subject: SQL operations reading, inserting, upserting, updating or deleting multiple records, one per item of a collection.
assertion: "Prefer one set-based statement over issuing one statement per item: a multi-row INSERT or upsert (with the conflict update reading from excluded), and a SELECT, UPDATE or DELETE with an IN predicate such as Drizzle inArray. Pass the complete key list directly to companion storage operations that already accept batches. Use bounded chunks when database parameter limits require them. A per-item loop is acceptable when each statement depends on the result of an earlier one in the same loop, or when the statements are schema definitions."
purpose: Reduce database round trips and redundant per-item orchestration, so a save of many rows costs a few statements instead of growing with the row count.
---

```diff
-yield* Effect.forEach(ids, (id) => db.delete(items).where(eq(items.id, id)))
+yield* db.delete(items).where(inArray(items.id, ids))
```

```diff
-for (const row of rows) {
-  yield* db.insert(items).values(row).onConflictDoUpdate({ target: items.key, set: { value: row.value } })
-}
+yield* db
+  .insert(items)
+  .values(rows)
+  .onConflictDoUpdate({ target: items.key, set: { value: sql`excluded.value` } })
```
