---
name: model-cohesive-data-as-explicit-objects
path: "**/*.{ts,tsx,mts,cts}"
subject: Domain operations that pick, omit or copy the same group of related fields of a domain value in more than one place, for example with Struct.pick, Struct.omit, a destructure that lists them, or an object literal that reassigns them one by one, in order to pass that group on or replace it. Exclude serialization boundaries that flatten or extract fields for a wire, storage or display format, and a single such site.
assertion: The domain type holds the related fields as one named nested object, so operations pass, construct or replace that object directly instead of listing its fields at each site. Nesting is kept where it makes passing the data shorter, and a type is not flattened only to have a flat shape. Field-by-field flattening and extraction stay at the serialization boundary that needs the other representation.
purpose: Fields that travel together stay together, so adding or renaming one changes the type and not every operation that forwards the group.
---

```diff
-const updated = { ...Struct.omit(existing, ["when", "mime", "skip"]), ...scope }
+const updated = { ...existing, applicability: scope }
```
