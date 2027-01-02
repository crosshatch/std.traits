---
name: test-model-behavior-with-real-integrations
path: "**/*.{ts,tsx,mts,cts}"
content:
  - \b(?:it|test)(?:\.\w+)*\(
  - "[Mm]odel|[Aa]gent|LLM"
subject: Tests whose assertions depend on a model's judgment or output quality, such as classification correctness or generated content, whether the model is real or mocked. Tests of how code builds model requests or handles model responses are out of scope.
assertion: Model-dependent behavior is tested with real-model integration tests that use meaningful inputs and expected outcomes, not with mocked model answers that predetermine the behavior under test. A mock is used only to validate independent deterministic behavior, such as utility logic, protocol handling, failure handling, or what the code does with a given answer. A mock-driven outcome is not presented as evidence of model quality.
purpose: Evidence about model behavior comes from the model, so a predetermined mock answer is never mistaken for model quality.
---

Allowed: a mocked model returning a fixed answer to test request plumbing, such as batching, request shape, missing-answer normalization and error propagation.

```ts
it.effect("splits assertions into batches and fills missing answers", () =>
  Effect.gen(function* () {
    const model = mockModel(() => ({ a: "pass" })) // omits "b"
    const result = yield* assess(["a", "b"]).pipe(Effect.provide(model))
    assert.lengthOf(model.requests, 1)
    assert.strictEqual(result.b._tag, "Missing")
  })
)
```

Violation, even though the model is mocked: the mock returns "fail" for a known-bad input and the test then asserts that the checker detects the violation. The mock predetermines the outcome.

```ts
it.effect("detects a violation", () =>
  Effect.gen(function* () {
    const model = mockModel(() => ({ a: "fail" }))
    const result = yield* check(knownBadFile).pipe(Effect.provide(model))
    assert.isTrue(result.a.fail)
  })
)
```

Not a violation: a fake model returns a fixed label so the test can assert what the code then does with that label, such as which file is written, whether approval is requested or which result is returned. The input's content does not influence the outcome, and the test claims nothing about what a real model would answer.
