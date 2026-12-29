---
name: trait-purposes-state-consequences
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
subject: The purpose field of trait definitions.
assertion: "The purpose names what following the trait gains or what breaking it costs: an effect on a reader, a user, an agent or the running system that the assertion does not already state. It does not restate the assertion as a fact or as a goal, and it does not rest on a bare quality such as consistency, clarity or cleanliness without saying what stays consistent or clear and what that spares someone."
purpose: The agent reads the purpose to decide cases the assertion did not foresee and whether a finding is a real violation. A purpose that repeats the assertion leaves it nothing to reason from, so the trait is applied by its letter alone.
---

```diff
 assertion: A file imports each sibling directory once, through its barrel.
-purpose: Each file has one import per directory it uses.
+purpose: A reader sees a file's dependencies on other directories at a glance, and moving a module within its directory changes no importer.
```

Not a violation: `Keep one definition of how each error is built, so changes to the error type happen in one place.` It says what stays single and what that spares.
