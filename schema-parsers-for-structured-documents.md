---
name: schema-parsers-for-structured-documents
path: "**/*.{ts,tsx,mts,cts}"
content:
  - \.exec\(
  - \.match\(
  - \.matchAll\(
subject: Code that parses a structured domain document or string, such as a header line, an identifier with parts, or a delimited record, by matching a regular expression and reading its captures or by checking positions and slicing. Tests and searches for a fragment inside free-form text are out of scope.
assertion: When the string's segments can be described declaratively, it is decoded with an Effect Schema parser, such as S.TemplateLiteralParser, through S.decodeEffect, or through the Option or Result variant when a failed decode is an ordinary non-match instead of an error. Regex captures, match-position checks and slicing are not used to pull typed segments out of such a string. The parse keeps document boundaries, content it does not interpret, and domain errors that say what was wrong.
purpose: The document's structure is stated declaratively and validated, so each segment arrives typed and a malformed input is reported instead of yielding an undefined capture.
---

```diff
-const parts = /^name:(.*)$/u.exec(text)
-const name = parts?.[1]
+const [, name] = yield* pipe(text, S.decodeEffect(S.TemplateLiteralParser(["name:", S.String])))
```

When a line that does not match is an ordinary outcome, use the Option variant:

```ts
const heading = pipe(line, S.decodeOption(Heading))
```

Fine: finding a fragment inside free-form text, where there is no document structure to describe.

```ts
const reference = /#\d+\b/u.exec(reply)?.[0]
```
