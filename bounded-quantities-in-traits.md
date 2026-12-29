---
name: bounded-quantities-in-traits
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
subject: Words of size, amount or degree in a trait's subject or assertion that decide whether code is in scope or conforms, such as small, large, few, many, several, simple, complex, short or long. Exceptions are out of scope, since observable-trait-exceptions covers them, and so are such words inside a quoted identifier, a trait name or a term of art such as a major version.
assertion: "Each such word comes with something a reader can apply to the code: a number, a size, a named construct, or an example that marks where the line falls. A word that only describes, and that scope and conformance do not turn on, needs nothing."
purpose: When a trait says small or simple without saying how small, the check and the agent each draw the line somewhere else. The same code then passes one run and fails the next, and a finding cannot be settled by pointing at the trait.
---

```diff
-subject: Small helpers that are used once.
+subject: Helpers of at most three statements that are used once.
```

Not a violation: `unbounded for a predictably small group, such as the members of a tuple`. The example marks the line.
