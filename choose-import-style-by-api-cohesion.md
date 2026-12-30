---
name: choose-import-style-by-api-cohesion
path: "**/*.{ts,tsx,mts,cts,js,jsx,mjs,cjs}"
content: from ["'][^."']
subject: "Imports from external dependencies: packages and their subpaths, not relative project paths."
assertion: Use a namespace import when several members of an external package form one cohesive module API and qualification clarifies their origin, such as Yaml.parse, Yaml.stringify and Yaml.YAMLParseError. Renaming two or more members of one package with aliases that embed the package name, such as parse as parseToml and stringify as stringifyToml, is a violation. When an umbrella package such as effect publishes each module at its own subpath, import the module as a namespace from that subpath, such as import * as Effect from "effect/Effect", import * as S from "effect/Schema" or import * as HttpClient from "effect/http/HttpClient". Importing those modules by name from the package root or a nested barrel, such as import { Effect, Schema as S } from "effect" or import { HttpClient } from "effect/http", is a violation. A module whose members read better unqualified, such as effect/Function or effect/Types, is imported by name from its own subpath, such as import { pipe } from "effect/Function", and neither as a namespace nor from the package root. Independent members of any other package stay named imports. Member count alone never justifies a namespace.
purpose: Clarify API ownership without repeating a qualifier that adds nothing, as Function.pipe would, and load only the modules in use. A barrel import is cheap only when a bundler removes the rest, and a library cannot rely on its consumers having one.
---

```diff
-import { Array, Effect, pipe, Schema as S } from "effect"
-import { HttpClient } from "effect/http"
-import { parse as parseYaml, stringify as stringifyYaml } from "yaml"
+import * as Array from "effect/Array"
+import * as Effect from "effect/Effect"
+import { pipe } from "effect/Function"
+import * as HttpClient from "effect/http/HttpClient"
+import * as S from "effect/Schema"
+import * as Yaml from "yaml"
```
