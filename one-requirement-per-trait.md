---
name: one-requirement-per-trait
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
content: "^assertion:"
subject: The assertion of a trait definition.
assertion: The assertion states one practice. Each sentence states that practice, bounds its scope or gives an exception to it. Requirements that code can violate independently of one another, and that different changes would fix, are separate traits. Several clauses are still one practice when one fix satisfies them together, or when they are the cases of one rule, such as the forms a value may take or the places a rule applies.
purpose: A suspicion reports one score for the whole assertion and no reasoning. With several requirements in one assertion, nobody can tell which was broken, fixing one leaves the finding open, and one dismissal passes all of them.
---

```diff
-assertion: A numeric field states its kind and its bounds. A numeric setting is validated through Config.schema instead of being read with Config.number and checked by hand.
+assertion: A numeric field states its kind and its bounds.
```

The requirement about `Config.schema` becomes a trait of its own.

Not a violation: `Declare each view as a variant in Trait.ts. A field that only one stage uses belongs only to that stage's variants.` Both sentences describe where a view's fields are declared, and one change fixes either.
