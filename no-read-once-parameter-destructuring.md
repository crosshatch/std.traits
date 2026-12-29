---
name: no-read-once-parameter-destructuring
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content:
  - \(\{ [^(){}]+ \}[):]
  - \(\{$
subject: Function and callback parameters written as an object destructuring pattern.
assertion: "When the body reads every binding of the pattern exactly once, the parameter is a plain named parameter and each property is read from it, as in `(row) => row.id` and `(pair) => [pair.first, pair.second]`, not destructured, as in `({ id }) => id` and `({ first, second }) => [first, second]`. Destructuring stays when at least one binding is read more than once, is placed into an object literal by shorthand or has a default value, or when the pattern has a rest element. The reverse is not required: a plain parameter that reads several properties need not be destructured."
purpose: A destructure whose bindings are each read once saves nothing over property access and drops the name of the value being read, so the reader sees braces and fields with no word for what they belong to.
---

```diff
-Array.map(rows, ({ id }) => id)
+Array.map(rows, (row) => row.id)
```

```diff
-Array.map(traits, ({ content }) => Claim.fromTrait(content))
+Array.map(traits, (trait) => Claim.fromTrait(trait.content))
```

```diff
-Array.map(pairs, ({ first, second }) => [first, second])
+Array.map(pairs, (pair) => [pair.first, pair.second])
```

Kept: `({ pr }) => ({ pr, domain })` places the field by shorthand, and `({ content }) => content.name === name || content.subject === name` reads it twice.
