---
name: precise-numeric-schemas
path: "**/*.{ts,tsx,mts,cts}"
content:
  - \bS(?:chema)?\.(?:Number|Finite|Int)\b
  - Config\.(?:number|int|Number|Int)\b
subject: Numeric fields of Effect Schema declarations in configuration and domain records, and numeric settings loaded with Effect Config.
assertion: A numeric field states both its kind and its bounds. It is S.Int when only whole numbers are valid, such as a count, an index or a one-based position, and S.Finite when fractions are valid, with a positive, non-negative or range check that matches the actual contract. A whole number that cannot be negative is S.Natural, not S.Int with a check for it. An integer field is not weakened to S.Finite, and S.Int gets no redundant finiteness check. A numeric setting is validated through Config.schema with such a schema instead of being read with Config.number and checked by hand afterwards. A number supplied by a platform, such as a process exit code, is constrained only after confirming what the platform can produce.
purpose: Invalid configuration and out-of-range numbers are rejected where they enter, before a fractional index or a negative limit reaches code that assumes otherwise.
---

```diff
-const limit = Config.number("LIMIT")
+const limit = Config.schema(S.Int.check(S.isGreaterThan(0)), "LIMIT")
```

```diff
 const Selection = S.Struct({
-  index: S.Finite
+  index: S.Natural
 })
```
