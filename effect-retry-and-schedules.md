---
name: effect-retry-and-schedules
path: "**/*.{ts,tsx,mts,cts}"
content:
  - retry
  - attempt
  - backoff
  - Effect\.sleep
subject: Code in Effect programs that runs an operation again after it fails, or waits between attempts.
assertion: "Retrying uses Effect.retry with a Schedule, never a hand-written loop, recursion or attempt counter with sleeps. The retry says which failures it applies to, such as with its while option, so a failure that will not go away is not retried. Running an operation again for a reason other than its failure, such as after asking the user for input, is not a retry. A loop is allowed only where Effect.retry cannot express the wait: a durable wait recorded in a workflow's journal, so that a restarted run goes on from it instead of waiting again, or a wait that an event cuts short, such as a person pressing Try now or the connection coming back. Such a loop still says which failures it applies to and spaces its attempts."
purpose: Effect.retry states the attempts, the delays and the failures retried in one place that works with interruption. A hand-written loop scatters them and is easy to get wrong.
---

```diff
-for (let attempt = 0; attempt < 3; attempt++) {
-  const result = yield* Effect.result(request)
-  if (Result.isSuccess(result)) return result.success
-  yield* Effect.sleep(Duration.millis(100 * 2 ** attempt))
-}
+return yield* request.pipe(
+  Effect.retry({ times: 3, while: isTransient, schedule: Schedule.exponential("100 millis") })
+)
```

Kept: each attempt and each wait is a step the workflow records, so a run restarted in the middle goes on from there.

```ts
for (let n = 0; ; n++) {
  const result = yield* Effect.result(step(`charge-${n}`))
  if (Result.isSuccess(result)) return result.success
  if (n >= 3 || !isTransient(result.failure)) return yield* Effect.fail(result.failure)
  yield* DurableClock.sleep({ name: `charge-wait-${n}`, duration: Duration.minutes(2 ** n) })
}
```
