---
name: concise-high-value-tests
path: "**/*.test.{ts,tsx,mts,cts}"
subject: Test cases and the assertions in them.
assertion: Each test protects behaviour that static types cannot establish. A test does not chain commands or operations through a journey across unrelated features, assert the same fact twice, or repeat a scenario another test already covers. A test that only restates what the type checker guarantees, such as that a constructor returns the fields it was given, is removed. A scenario test may walk one fixture through successive steps of the same feature and assert the state after each, including error cases met along the way, when building the fixture again for each step would cost more than it clarifies. Its title names the feature, not every step. Several operations in one test are fine when each exercises the titled behaviour, and a table-driven loop asserting one property over many inputs is concise, not repetitive. A narrow process-level test is kept when the behaviour is observable only by spawning the process.
purpose: Tests cost time to run, read and update. Keeping only those that guard important behaviour types cannot establish, without repeating setup or assertions, preserves development speed.
---

Kept: a narrow process-level test of behaviour observable only by spawning a process.

```ts
it.effect("exits with code 2 on an invalid trait file", () =>
  Effect.gen(function* () {
    const exitCode = yield* runCli(["check", "--trait", "broken"])
    assert.strictEqual(exitCode, 2)
  })
)
```

Kept: a scenario that walks one repository through the steps of one feature.

```ts
it.effect("records rulings on inherited traits and drops stale ones", () =>
  Effect.gen(function* () {
    const root = yield* TempRepo.make(files)
    yield* expectState(root, { pending: [a] })
    yield* give({ root, path: a, enabled: true })
    yield* expectState(root, { enabled: [a] })
    yield* fs.remove(path.join(root, a))
    yield* expectState(root, { removed: [a] })
  })
)
```

Violation: a journey across unrelated commands with repeated assertions.

```ts
it.effect("full workflow", () =>
  Effect.gen(function* () {
    assert.strictEqual((yield* runCli(["init"])).exitCode, 0)
    assert.strictEqual((yield* runCli(["add", "a"])).exitCode, 0)
    assert.strictEqual((yield* runCli(["add", "b"])).exitCode, 0)
    assert.include((yield* runCli(["list"])).stdout, "a")
    assert.include((yield* runCli(["list"])).stdout, "b")
    assert.strictEqual((yield* runCli(["check"])).exitCode, 0)
  })
)
```
