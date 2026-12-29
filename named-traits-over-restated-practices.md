---
name: named-traits-over-restated-practices
path:
  - "**/*traits/*.md"
  - "**/*.trait.md"
subject: Trait definitions whose requirement includes a practice that another trait of the same project already states, such as a project trait that applies a general practice to one module. Traits that only touch the same code without sharing a requirement are out of scope.
assertion: "The trait names the other trait for the shared practice and states only what it adds: a narrower scope, a specific location, a further constraint or an exception. It does not repeat the other trait's requirement, rationale or example in its own words. The reference says in a few words what the named trait covers, so the trait can still be read alone."
purpose: Two statements of one practice drift apart, and both are assessed against the same code, so one violation is reported twice. The check reads one trait at a time and cannot see the others, so a finding here is a prompt to look for the trait that states the general practice, and to dismiss it when there is none.
---

```diff
-assertion: Declare each Trait view as a variant of the VariantSchema in Trait/Trait.ts. Do not build a view as a parallel schema through mapFields, pick/omit, extension of another Trait schema or a separate S.Struct.
+assertion: Each Trait view is one of the related shapes that centralized-domain-schema-variants covers, and its variant is declared in the VariantSchema in Trait/Trait.ts, not in the module that uses the view.
```
