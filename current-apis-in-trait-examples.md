---
name: current-apis-in-trait-examples
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
subject: "Code that a trait definition shows or names: the fenced examples in its body, and the functions, types, options and lint rules its subject and assertion spell out."
assertion: Every API the trait shows or names exists, with that name and call shape, in the version of the library the project has installed. The corrected side of each example, meaning the added lines of a diff or code presented as the fix, is not a form one of the project's own lint rules rejects. Where the trait's requirement rests on how a library behaves, the installed version behaves that way. An example may abbreviate with a placeholder such as `// ...`, and the side it corrects may show rejected code.
purpose: Agents copy a trait's example as the fix. An example written for an older library version sends them to an API that no longer exists, one that a lint rule rejects trades one finding for another, and a requirement built on behaviour the library no longer has misleads every check. The check cannot look up the installed version, so a finding here is a prompt to verify against the library's source or the lint rules, and to dismiss it when the code is current.
---

Violation: the fix a trait shows is a form the project's `prefer-dedicated-schemas` lint rejects.

```diff
 const Selection = S.Struct({
-  index: S.Int.check(S.isGreaterThanOrEqualTo(0))
+  index: S.Natural
 })
```
