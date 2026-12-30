---
name: choose-import-style-by-api-cohesion
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content: from ["'][^."']
subject: "Imports from external dependencies: packages and their subpaths, not relative project paths."
assertion: Use a namespace import when several members of an external package form one cohesive module API and qualification clarifies their origin, such as Yaml.parse, Yaml.stringify and Yaml.YAMLParseError. Renaming two or more members of one package with aliases that embed the package name, such as parse as parseToml and stringify as stringifyToml, is a violation. When an umbrella package such as effect publishes each module at its own subpath, import the module as a namespace from that subpath, such as import * as Effect from "effect/Effect" or import * as S from "effect/Schema". Importing those modules by name from the package root, such as import { Effect, Schema as S } from "effect", is a violation. Members without a subpath of their own, such as pipe from effect, stay named imports, as do independent members of any other package. Member count alone never justifies a namespace.
purpose: Clarify API ownership, and load only the modules in use. A barrel import is cheap only when a bundler removes the rest, and a library cannot rely on its consumers having one.
---

```diff
-import { Array, Effect, pipe, Schema as S } from "effect"
-import { parse as parseYaml, stringify as stringifyYaml } from "yaml"
+import { pipe } from "effect"
+import * as Array from "effect/Array"
+import * as Effect from "effect/Effect"
+import * as S from "effect/Schema"
+import * as Yaml from "yaml"
```
