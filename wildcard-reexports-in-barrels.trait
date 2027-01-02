---
name: wildcard-reexports-in-barrels
path: "**/index.{ts,tsx,mts,cts}"
content: "^export (?:type )?\\{[^}]*\\} from "
subject: Barrel modules, such as a directory's index.ts, that re-export the modules of their directory.
assertion: 'A barrel re-exports each module with a wildcard: export * from "./Module.ts", or export * as Module from "./Module.ts" when the barrel exposes the module as a namespace. It does not list individual symbols, as in export { a, b } from "./Module.ts", when the list names every export of that module. A symbol list stays only where it deliberately leaves out an export that is used only inside the directory. A name collision between modules is resolved explicitly, with a namespace re-export or a rename, not left to ambiguous wildcards.'
purpose: A directory's whole API is reachable through its barrel without a symbol list that has to be kept in step with each module.
---

```diff
-export { layer, layerAgent } from "./layer.ts"
+export * from "./layer.ts"
```

Fine: check.ts also exports prepare, which only its own directory uses, so the list restricts the API on purpose.

```ts
export { check } from "./check.ts"
```

Fine: Server.ts, Check.ts and Evolve.ts each export layer, so the barrel exposes them as namespaces.

```ts
export * as Server from "./Server.ts"
export * as Check from "./Check.ts"
```
