---
name: nonredundant-trait-applicability-metadata
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
content: "^subject:"
subject: The subject field of trait definitions. Overlap between a subject and its assertion is out of scope.
assertion: The parts of a subject are complementary. Its opening sentence identifies what to assess, and later sentences add circumstances and independent exceptions without repeating the opening sentence or restating its negation. A sentence that adds no restriction is omitted, and a restriction to kinds of file is expressed in the path field, not the subject.
purpose: Applicability is decided from the subject on every check. A subject that states each limit once is easier to apply and cheaper to read.
---

```diff
-subject: Imports from local project modules. Not imports from external packages.
+subject: Imports from local project modules.
```

```diff
-subject: Retry behavior in Effect programs. In TypeScript or TSX files.
+subject: Retry behavior in Effect programs.
+path: "**/*.{ts,tsx,mts,cts}"
```

Not a violation: `subject: Utility choices beyond inline comparisons. Exception: When every native choice is required to preserve behavior.` The exception adds scope the opening sentence does not state.
