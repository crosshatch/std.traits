---
name: separate-validation-from-test-scripts
path: "**/package.json"
content: '"(?:check|test(?::[\w:-]+)?)"\s*:'
subject: Package scripts that validate the repository or run its tests.
assertion: "The check script is the aggregate validation pipeline: formatting, lint and type checks, builds and the tests that apply. A test script, and each test:* script, only runs the suite or mode its name states, without also running a build or unrelated validation. A colon-qualified suffix names the suite and mode, as in test:e2e or test:unit:watch."
purpose: A targeted test run does not pay for the full validation and build each time, and one script still runs everything before a change is shared.
---

```diff
 "scripts": {
-  "test": "pnpm lint && pnpm build && vitest run"
+  "check": "pnpm lint && pnpm build && pnpm test",
+  "test": "vitest run"
 }
```
