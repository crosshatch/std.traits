---
name: content-filters-for-marked-trait-subjects
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
content: "^subject:"
subject: The content field of trait definitions that have a subject, judged against what the subject and assertion say the trait is about. A trait whose path names single files or one small directory of a project is out of scope.
assertion: "When every file the trait could find a violation in must contain some recognizable text, such as an API name, a keyword, a call or an import that the subject or assertion names, the trait has a content field whose patterns match that text. The patterns cover every spelling in which a violation can appear, so no violating file is filtered out: a pattern that is too narrow is a violation, and one that also matches unrelated files is not. A trait has no content field when its subject has no such text, as with naming, placement, structure or the absence of something."
purpose: A trait without a content filter is assessed against every file its path matches. Filtering on text the subject requires saves those model requests and the off-subject findings they produce, without hiding any violation.
---

```diff
 name: unwrap-presence-only-options
 path: "**/*.{ts,tsx,mts,cts}"
+content: Option\.(?:isSome|isNone)\(
 subject: Effect Option values that are only checked for presence with Option.isSome or Option.isNone and then read through .value.
```

Violation: the filter misses a spelling the assertion covers.

```diff
-content: Effect\.provide\(
+content:
+  - Effect\.provide\(
+  - Layer\.provide(?:Merge)?\(
 subject: "Effect layer provisioning: Effect.provide and Layer.provide calls."
```

Not a violation: no content field on `subject: Helpers defined inside a domain module whose logic doesn't depend on that domain.` No text marks such a helper.

Content patterns are JavaScript regular expressions in Unicode mode, matched anywhere in the file, and a file passes the filter when any one of them matches.
