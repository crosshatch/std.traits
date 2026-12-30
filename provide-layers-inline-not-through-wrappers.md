---
name: provide-layers-inline-not-through-wrappers
path: "**/*.{ts,tsx,mts,cts}"
content: provideServiceEffect
subject: Reusable helpers, exported or shared within a module, whose whole job is to provide a service to an effect by wrapping Effect.provideServiceEffect.
assertion: "A module that owns a service exposes the service and its layer, and callers provide that layer inline with Effect.provide, together with the other layers or context the code depends on. The module does not also offer a reusable wrapper built on Effect.provideServiceEffect that provides the same service under a name of its own. Where code must rebuild a layer that an enclosing provide already built, it passes { local: true } to Effect.provide at that site. A single Effect.provideServiceEffect call written inline where it is used is fine."
purpose: One way to provide a service keeps the Effect vocabulary a reader already knows, instead of a project-specific name to look up for each service.
---

```diff
 export const layer = Layer.effect(CurrentListing, read)
-export const relisted = Effect.provideServiceEffect(CurrentListing, read)

-yield* Trait.discover.pipe(GitFiles.relisted)
+yield* Trait.discover.pipe(Effect.provide(GitFiles.layer, { local: true }))
```
