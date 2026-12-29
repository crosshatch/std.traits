---
name: assertions-decidable-from-current-code
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
subject: Subjects and assertions of traits that assess files. Traits that assess tool calls are out of scope, since the call is the action judged.
assertion: Whether something is in scope and whether it conforms can be decided from the files as they stand, with no knowledge of an earlier version. The subject and assertion do not turn on what was added, renamed, upgraded or removed, on code being new or existing, or on things happening in the same change. A requirement about a change is restated as the state that change leaves behind. A file that itself records a change, such as a changeset or a migration, may be held to what it records.
purpose: A check sees a file's current contents and not its history. An assertion about a change gives the model nothing to compare, so it guesses, and the agent cannot confirm or dismiss the finding from the code.
---

```diff
-assertion: When a public name is renamed, internal modules are renamed to the new term in the same change.
+assertion: Internal modules use the same term as the public name they implement.
```

Not a violation: `Each entry names a version the project still installs.` It describes the file as it is.
