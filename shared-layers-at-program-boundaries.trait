---
name: shared-layers-at-program-boundaries
path: "**/*.{ts,tsx,mts,cts}"
content:
  - Effect\.provide\(
  - Layer\.provide(?:Merge)?\(
subject: "Effect layer provisioning: Effect.provide and Layer.provide calls, and service layers that provide other layers."
assertion: "Shared, program-wide services are provided once at the outermost program boundary, such as the CLI entry point. This includes infrastructure such as HTTP clients, crypto, key-value storage, clocks and platform services. Service layers, inner modules and handlers declare these dependencies and let the outer program satisfy them instead of providing them locally, even as defaults. Local provision stays for a dependency whose scope or configuration belongs to that operation: a layer built from that call's arguments or loaded configuration, an operation's own private storage, a deliberate override of a service for one operation, or a request resolver re-providing its callers' context."
purpose: Who owns and shares each dependency is explicit, and a program-wide service is built once instead of at every place that provides it.
---

```diff
-export class WorkspaceCheck extends Context.Service<WorkspaceCheck>()("WorkspaceCheck", { make }) {
-  static readonly layer = this.make.pipe(
-    Layer.effect(this),
-    Layer.provide([FetchHttpClient.layer, KeyValueStore.layerMemory])
-  )
-}
+export class WorkspaceCheck extends Context.Service<WorkspaceCheck>()("WorkspaceCheck", { make }) {
+  static readonly layer = this.make.pipe(Layer.effect(this))
+}
+
+// main.ts
+Cli.pipe(Effect.provide([NodeServices.layer, FetchHttpClient.layer, KeyValueStore.layerMemory]))
```

Fine: a layer built from the operation's own input.

```ts
const config = yield* loadConfig(path)
yield* run.pipe(Effect.provide(WorkspaceModels.layer(config)))
```
