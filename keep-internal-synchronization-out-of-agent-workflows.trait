---
name: keep-internal-synchronization-out-of-agent-workflows
path: "**/*.{ts,tsx,mts,cts}"
content:
  - Tool\.make
  - Toolkit\.
  - McpServer
subject: Model-facing tools, their descriptions and the workflows they prescribe, where the application keeps derived internal state such as caches, indexes or snapshots.
assertion: Routine synchronization and invalidation of derived internal state happens automatically inside the application. No tool exists only to refresh, rebuild, reindex or invalidate that state, and no tool description tells the agent to call a maintenance step between normal operations for results to be correct. A manual maintenance control is exposed only when it serves a real user-facing task or a necessary recovery action. Instructions to call a tool that performs the user-facing task itself, such as checking files after an edit, are not maintenance.
purpose: Fewer tools and instructions in the agent's context, and correctness that does not depend on the agent remembering infrastructure bookkeeping.
---

```diff
-Tool.make("refreshIndex", { description: "Call after every edit so that check sees current files." })
+// check reads current files and invalidates what changed by digest.
```

How the state is kept in sync is the application's choice: a content digest, a file watcher or a recomputation are all fine, and the service that owns the state owns that mechanism.

Not in scope: `check` being called after edits, or a recovery tool such as resuming paused work at the user's request.
