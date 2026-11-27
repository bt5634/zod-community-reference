# Formatting errors {#formatting-errors}


Zod 4 provides four helpers for turning a `ZodError` into a display-friendly shape.

```ts
z.treeifyError(error);    // nested tree mirroring the object shape
z.prettifyError(error);   // human-readable multi-line string
z.formatError(error);     // nested object keyed by field
z.flattenError(error);    // { formErrors, fieldErrors }
```

```ts
const result = Schema.safeParse(input);
if (!result.success) {
  render(z.flattenError(result.error).fieldErrors);
}
```

`flattenError` is convenient for form libraries that expect `Record<field, string[]>`. `treeifyError` preserves nested object/array structure and is better for complex payloads. `prettifyError` is intended for logs and CLI output rather than UI.
