---
name: pipe-over-nested-transformations
path: "**/*.{ts,tsx,mts,cts}"
content: \w\(\s*[\w.]+\(
subject: "Expressions that pass one value through two or more functions by nesting calls that each take a single argument, as in f(g(value)). Exclude an outer call that only wraps or consumes the result and does not transform it: assertions and expectations, constructors and case factories such as Option.some, new Set or Error.make, logging, and yielding or returning helpers."
assertion: The value comes first and the transformations follow in the order they run, as pipe(value, g, f) or value.pipe(g, f), instead of nested calls read inside out. A single call, and nesting whose outer call is one of the excluded wrappers, stays as written. Keep the nested form when a step is a type guard whose narrowing the surrounding code relies on, or when passing a function by name would lose an overload or type argument the call needs.
purpose: A pipeline reads in evaluation order and makes each step visible, while nested calls have to be read from the inside out.
---

```diff
-const ownerName = ownerNameOf(unwrapExpression(callee.object))
+const ownerName = pipe(callee.object, unwrapExpression, ownerNameOf)
```

Wrappers around a single transformation stay nested:

```ts
assert.isTrue(isReady(state))
return Option.some(parse(text))
```
