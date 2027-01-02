---
name: no-nested-parameter-destructuring
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content:
  - "\\(\\{[^(){}]*: \\{"
  - "^\\s+\\w+: \\{ [\\w, ]+ \\},?$"
  - "^\\s+\\w+: \\{$"
subject: Function and callback parameters written as an object destructuring pattern that contains another object or array pattern.
assertion: "A parameter pattern destructures one level only. A property whose own fields are needed is bound by name and its fields are read from it, as in `({ target, threshold }) => ... target.model ... target.file.path`, not destructured inside the pattern, as in `({ target: { model, file: { path } }, threshold })`."
purpose: A nested pattern makes the reader rebuild the shape of the argument from punctuation before reaching the body, and the formatter spreads it over several lines; a one-level pattern keeps the signature on one line and each read says where the value comes from.
---

```diff
-({ target: { model, file: { path, digest } }, threshold, traits }) => lookup(model, path, digest, threshold, traits)
+({ target, threshold, traits }) => lookup(target.model, target.file.path, target.file.digest, threshold, traits)
```
