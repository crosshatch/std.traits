---
name: schema-field-descriptions-in-annotate-key
path: "**/*.{ts,tsx,mts,cts}"
content: Struct\(
subject: Documentation of what a field means, on a field of an Effect Schema or VariantSchema struct that is exported or whose descriptions something may read, such as generated JSON Schema, a tool definition or a model request. Exclude schemas clearly used only for transcoding (encoding, decoding or validating values) and others that clearly feed nothing that reads descriptions.
assertion: A field's description is given with .annotateKey({ description }) on the field's schema, not with a TSDoc comment alone. A TSDoc comment may accompany the annotation when it agrees with it. When it is uncertain whether anything reads the schema's descriptions, the field is annotated. A field with no documentation at all is not a violation, and neither is a field whose schema already carries the description that applies.
purpose: A TSDoc comment is visible only in the source, while a key annotation travels with the schema into generated JSON Schema, tool definitions and model requests, so the description reaches everything that reads the field. Where nothing reads descriptions the annotation only repeats the comment.
---

```diff
-/** The workspace-relative path of the file that holds the trait. */
-file: WorkspacePath
+file: WorkspacePath.annotateKey({
+  description: "The workspace-relative path of the file that holds the trait."
+})
```

Kept: a module-private struct used only to decode a stored row, so a TSDoc comment alone is enough.

```ts
const Row = S.Struct({
  /** Digest stored in the journal. */
  expected: Digest
})
const decodeRow = S.decodeEffect(Row)
```
