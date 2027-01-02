---
name: interpolate-conditional-text-differences
path: "**/*.{ts,tsx}"
subject: Conditional expressions whose branches are string or template literals that repeat the same leading or trailing text.
assertion: Write the shared text once in a single template literal and interpolate a conditional for only the part that differs. Keep separate literals when the branches share no more than a word or two.
purpose: Text repeated in each branch has to be edited in each, and the copies can drift apart. Stating it once also shows exactly what differs between the cases.
---

```diff
-branch === undefined
-  ? `The commit checked out in ${submodule} is on none of its remote branches.`
-  : `The commit checked out in ${submodule} is not on ${branch}.`
+`The commit checked out in ${submodule} is ${
+  branch === undefined ? "on none of its remote branches." : `not on ${branch}.`
+}`
```
