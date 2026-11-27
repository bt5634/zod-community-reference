# Unions and intersections {#unions-and-intersections}


```ts
const StringOrNumber = z.union([z.string(), z.number()]);
StringOrNumber.parse(42);

const Base = z.object({ id: z.string() });
const Both = z.intersection(Base, z.object({ active: z.boolean() }));
```

`z.union` tries each option and reports the most relevant issues. When all branches share a string-literal discriminant, prefer:

```ts
z.discriminatedUnion("kind", [
  z.object({ kind: z.literal("a"), a: z.string() }),
  z.object({ kind: z.literal("b"), b: z.number() }),
]);
```

`z.xor(a, b)` requires exactly one of two schemas to match. Unions of objects with unknown keys can be ambiguous; discriminators remove the ambiguity and improve both speed and diagnostics.
