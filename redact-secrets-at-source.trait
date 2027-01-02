---
name: redact-secrets-at-source
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content:
  - \bRedacted\b
  - "[Aa]pi_?[Kk]ey|API_KEY|[Tt]oken\\b|TOKEN\\b|[Ss]ecret|SECRET|[Pp]assword|PASSWORD|[Cc]redentials?\\b"
  - scrub|sanitiz|redact
subject: Handling of known secret values, such as API keys, tokens and passwords, and the formatting of errors and diagnostics that could contain them.
assertion: A known secret is wrapped in Redacted where it is read, such as from the environment, configuration or a credentials file, and is passed on as Redacted. It is unwrapped with Redacted.value only at the point of use, such as building a request header. Errors and diagnostics are formatted with the standard library's formatting. The code does not add bespoke recursive error formatters or scrub output by guessing at secret patterns, unless a concrete requirement that source redaction does not meet is stated at that code. Source redaction is not relied on for a secret that was already unwrapped into a third-party error message.
purpose: A secret is protected where its sensitivity is known, so diagnostics stay simple and nothing depends on a scrubber guessing what a secret looks like.
---

```diff
-const apiKey = yield* Config.string("OPENAI_API_KEY")
-return OpenAiClient.layer({ apiKey: Redacted.make(apiKey) })
+const apiKey = yield* Config.redacted("OPENAI_API_KEY")
+return OpenAiClient.layer({ apiKey })
```

```diff
-const scrub = (message: string) => message.replace(/sk-[A-Za-z0-9]{20,}/g, "<redacted>")
-yield* Effect.logError(scrub(describe(error)))
+yield* Effect.logError(error)
```

Fine: unwrapping where the value is sent.

```ts
headers: { authorization: `Bearer ${Redacted.value(token)}` }
```
