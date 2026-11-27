# Type inference {#type-inference}


```ts
const User = z.object({ name: z.string(), created: z.coerce.date() });
type User = z.infer<typeof User>;
// { name: string; created: Date }

type In = z.input<typeof User>;   // { name: string; created: unknown }
type Out = z.output<typeof User>; // { name: string; created: Date }
```

`z.infer` is an alias for `z.output`. `z.input` is the type accepted *before* transforms and coercions run — important when generating form value types from a schema that normalizes data.

To require that a TypeScript type matches a schema, use `z.satisfies<MyType>()(schema)` (available in recent Zod versions) or `satisfies z.ZodType<MyType>`. A schema is both a runtime validator and a static type declaration; keeping them in one place removes drift.
