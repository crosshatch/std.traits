---
name: effect-layer-export-naming
path: "**/*.{ts,tsx,mts,cts}"
content:
  - \bLayer\.
  - \.toLayer\(
subject: Names of exported Effect layers, as module exports or static members of a service class.
assertion: A module's primary layer for its service is exported as layer and referenced through the module, as in UserConfigLock.layer. The export name includes a service or role only when the module provides layers for several and the short name would be ambiguous. An implementation or backend qualifier follows the service or role, and From<InputSource> is appended when the layer is built from a particular source, giving layer[FromInputSource] or layer<ServiceOrRole>[Implementation][FromInputSource]. Names such as XLive, XLayer, layerFooConfig and layerFooEnv are not used.
purpose: "A layer is found by its module, and its name says only what the module does not: which role it fills and what it is built from."
---

```ts
// Module's core service
layer
layerFromFs
layerFromConfig
layerFromEnv

// Several services or roles in one module
layerFoo
layerFooFromConfig
layerStoreRedis
layerStoreRedisFromConfig
```

```diff
-import { layerUserConfigLockFromFs } from "./UserConfigLock/layerUserConfigLockFromFs.ts"
+import * as UserConfigLock from "./UserConfigLock/index.ts"

-layerUserConfigLockFromFs
+UserConfigLock.layerFromFs
```
