---
name: trait-assertions-state-requirements
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
content: "^assertion:"
subject: The assertion field of trait definitions.
assertion: 'The assertion says what must be true of conforming code, as a statement such as "The module lives in Tables/" or as a firm instruction such as "Pass compatible functions directly". It is not advice or a preference the code may weigh: it does not rest on "Prefer", "Consider", "Try to", "should generally" or "where it reads better" without also saying when the alternative is a violation. "Prefer X over Y" is fine when the assertion states the cases in which Y is still allowed, so that every other use of Y is a violation.'
purpose: A check asks whether the assertion holds for a piece of code. A requirement can be judged true or false, while advice leaves the verdict to taste.
---

```diff
-assertion: Prefer passing functions directly where it reads better.
+assertion: Pass compatible functions directly instead of wrapping them in forwarding arrows.
```

```diff
-assertion: Consider using a namespace import for cohesive modules.
+assertion: Several members of one package that form one module API are imported as a namespace.
```

Not a violation: `Prefer one query command with a validated selector argument over separate thin command wrappers when options and behavior are otherwise the same. Keep separate commands when their interfaces differ.` It says when each form is required.

Reword the assertion so that every case is either required or allowed, without changing what conforms.
