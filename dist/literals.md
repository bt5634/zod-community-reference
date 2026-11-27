# Literals {#literals}


```ts
z.literal("tuna");
z.literal(123);
z.literal(true);
z.literal(10n);
z.literal(["red", "blue"]); // literal value, not a union
```

A literal schema accepts exactly one value and infers that precise type — useful as the discriminant of a discriminated union:

```ts
const Event = z.discriminatedUnion("type", [
  z.object({ type: z.literal("click"), x: z.number() }),
  z.object({ type: z.literal("view"), path: z.string() }),
]);
```

Multiple literal alternatives are usually better expressed with `z.enum([...])`, which produces a single issue listing the allowed values.
