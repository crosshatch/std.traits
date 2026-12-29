---
name: observable-trait-exceptions
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
content: "^(?:subject|assertion):"
subject: "Exceptions, exclusions and conditions in the subject and assertion of trait definitions: the cases a trait says it does not apply to or allows."
assertion: 'Each exception names something that can be observed in the code or its surroundings: a construct, where a value comes from or goes, who uses it, a count or size, or a named situation with an example. It does not rest on an unstated judgment, as wording such as "when appropriate", "where needed", "if reasonable", "as necessary", "intentionally" or "meaningfully" does when nothing says what makes the case so. A judgment word is fine once the trait states the test for it, in the same sentence or in the body.'
purpose: An exception a checker can confirm or rule out from the code is applied the same way on every check. One it has to guess at turns conforming code into findings and lets violations through.
---

```diff
-assertion: Barrels use wildcard re-exports. Preserve intentionally selective exports.
+assertion: Barrels use wildcard re-exports. A symbol list stays only where it leaves out an export that is used only inside the directory.
```

```diff
-subject: Option values. Retain Option when appropriate.
+subject: Option values that are only checked for presence and then read through .value.
```

Not a violation: `Keep separate commands when their semantics differ, such as one that writes and one that only reads.` The example states the test.

Replace the vague wording with the condition that was meant. If no observable condition exists, remove the exception or ask what it was for.
