# Transformations {#transformations}


Transforms change the output type without changing the input type.

```ts
const Trimmed = z.string().trim();
const Ids = z.array(z.coerce.number());
const Upper = z.string().transform(s => s.toUpperCase());
type Out = z.output<typeof Upper>; // string (still), but computed
```

```ts
const Age = z.string().pipe(z.coerce.number().int().min(0));
```

Transforms run after all checks for that schema. `.transform` can be async; use `parseAsync` in that case. Because Zod schemas are immutable, a transform always returns a new schema, so it is safe to derive input-strict and output-transformed variants from one base schema.

When a transformed schema is nested in an object, `z.input<typeof Schema>` and `z.output<typeof Schema>` differ — use the former for form value types and the latter for API response types.
