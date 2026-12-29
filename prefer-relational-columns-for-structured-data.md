---
name: prefer-relational-columns-for-structured-data
path: "**/*.{ts,tsx,mts,cts,sql}"
content:
  - sqliteTable\(
  - pgTable\(
  - mysqlTable\(
  - CREATE TABLE
subject: "SQL table definitions that store structured records. How storage APIs accept and return records is out of scope: they still take complete domain objects and preserve their content."
assertion: Each field of a structured record has a column of its own instead of the whole record being stored in one serialized column, such as a JSON or text blob. A serialized column is used only when a concrete requirement warrants preserving the value as an artifact, such as an externally standardized, versioned payload that must be kept exactly as received.
purpose: Fields stay directly queryable, and later schema changes are migrations of columns instead of rewrites of serialized values.
---

```diff
 export const payments = sqliteTable("payments", {
   id: integer().primaryKey(),
-  record: text({ mode: "json" }).$type<Payment>().notNull()
+  payer: text().notNull(),
+  amount: integer().notNull(),
+  settled: integer({ mode: "boolean" }).notNull()
 })
```
