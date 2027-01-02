---
name: user-messages-on-cli-domain-errors
path: "**/*.{ts,tsx,mts,cts}"
content:
  - effect/cli
  - CliError
subject: Domain errors that reach an effect/cli command runner and are shown to the user. Exclude message-only failures raised in a command handler that have no error class of their own.
assertion: The domain error supplies its display text itself by defining CliError.userMessage, and propagates to the runner unchanged. It is not caught and wrapped into CliError.UserError or another error only so that it renders. A wrapper is fine when it adds behavior the runner sees and the annotation cannot give, such as a distinct Runtime.errorExitCode.
purpose: The runner formats the error, while its tag and fields survive for any caller that recovers from it.
---

```diff
 class AccountNotFoundError extends Schema.TaggedErrorClass<AccountNotFoundError>()("AccountNotFoundError", {
   account: Schema.String
-}) {}
+}) {
+  override get [CliError.userMessage]() {
+    return `Unknown account: ${this.account}`
+  }
+}

-yield* Accounts.find(account).pipe(
-  Effect.mapError((cause) => new CliError.UserError({ cause, userMessage: `Unknown account: ${cause.account}` }))
-)
+yield* Accounts.find(account)
```
