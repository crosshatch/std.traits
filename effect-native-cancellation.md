---
name: effect-native-cancellation
path: "**/*.{ts,tsx,mts,cts}"
content:
  - AbortController
  - AbortSignal
  - \bsignal\b
subject: "Cancellation in Effect code: AbortController instances, AbortSignal parameters and abort listeners."
assertion: "Effect code cancels work through fiber interruption and scopes. It creates no AbortController, takes no AbortSignal parameter and races no abort listener to cancel its own work. A non-Effect API that needs an AbortSignal is given an Effect-managed one: the signal Effect.tryPromise passes to its callback, or yield* Effect.abortSignal. A signal supplied from outside is adapted to interruption once, where the non-Effect caller hands it over."
purpose: Interruption already cancels Effect work and releases its resources. A second cancellation mechanism run by hand can fall out of step with it and leave work running that interruption would have stopped.
---

```diff
-const controller = new AbortController()
-const response = yield* Effect.tryPromise(() => fetch(url, { signal: controller.signal }))
+const response = yield* Effect.tryPromise((signal) => fetch(url, { signal }))
```
