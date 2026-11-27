# Recursive schemas {#recursive-schemas}


```ts
type Category = { name: string; children: Category[] };
const Category: z.ZodType<Category> = z.lazy(() =>
  z.object({ name: z.string(), children: z.array(Category) })
);
```

`z.lazy(() => schema)` defers schema construction so recursive types can be expressed. An explicit type annotation is required because TypeScript cannot infer the recursive type from a self-reference.

For serialization with JSON Schema conversion, assign an `id` via `.meta({ id: "Category" })` so the converter can emit a `$ref` instead of expanding infinitely. Keep recursion behind `z.array()` or `z.optional()` so the lazy thunk terminates at a concrete value.
