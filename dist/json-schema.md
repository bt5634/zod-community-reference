# JSON Schema {#json-schema}


Zod 4 converts schemas to and from JSON Schema natively.

```ts
const schema = z.object({ name: z.string(), age: z.number().int() });
const jsonSchema = z.toJSONSchema(schema, { target: "draft-2020-12" });
```

Options include `target` (`draft-7`, `draft-2020-12`, `draft-4`, `openapi-3.0`), `io` (`input` or `output`), `metadata` (title/description from `.meta()`), and `unrepresentable` (how to handle refinements and transforms that JSON Schema cannot express).

```ts
const back = z.fromJSONSchema(jsonSchema);
```

Zod-specific checks such as `.refine()` and `.transform()` have no JSON Schema equivalent; use `unrepresentable: "throw"` to fail loudly or supply a fallback. `z.globalRegistry` and `.meta({ id, title, description })` let you control `$ref` generation and reusable component names.
