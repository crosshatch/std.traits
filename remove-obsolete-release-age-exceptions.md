---
name: remove-obsolete-release-age-exceptions
path: "**/pnpm-workspace.yaml"
content: minimumReleaseAgeExclude
subject: Entries of a dependency release-age exception list, such as pnpm's minimumReleaseAgeExclude, that name a package version.
assertion: Each entry names a version the project still installs. When a dependency is upgraded, the entry for its superseded version is removed in the same change, and an older entry stays only while that version is still required.
purpose: The release-age check is waived only for versions in use, so a forgotten entry cannot keep exempting a package nobody chose to trust.
---

```diff
 catalog:
-  left-pad: ^1.3.0
+  left-pad: ^1.4.0

 minimumReleaseAgeExclude:
-  - "left-pad@1.3.0"
+  - "left-pad@1.4.0"
```
