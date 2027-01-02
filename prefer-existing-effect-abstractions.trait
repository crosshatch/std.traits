---
name: prefer-existing-effect-abstractions
path: "**/*.{ts,tsx,mts,cts}"
content: from ["']effect
subject: Custom utilities and infrastructure in code that uses Effect, such as hand-written directory resolution, caches, queues, concurrency limiters and schema refinements. Exclude retry and polling logic, schemas for arbitrary JSON objects, user-facing failures in Effect CLI command handlers, and parsing of structured strings with regular expressions or slicing.
assertion: Where Effect or one of its platform packages provides an abstraction whose semantics meet the requirements, the code uses it instead of a custom equivalent. Custom code stays where a concrete requirement is not covered by the built-in. Settle a finding by checking the installed Effect APIs and source, not from memory.
purpose: Redundant infrastructure has to be maintained and tested, and it misses behavior the library has already established.
---

For example, UserDirectories from effect/persistence replaces hand-written platform and XDG directory resolution, and a suitable built-in schema replaces a custom refinement.

```diff
-const Port = S.Number.check(S.makeFilter((n) => Number.isInteger(n) && n > 0))
+const Port = S.Int.check(S.isGreaterThan(0))
```
