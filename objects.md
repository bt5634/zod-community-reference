# Objects {#objects}


```ts
const Person = z.object({
  name: z.string(),
  age: z.number().optional(),
});

Person.parse({ name: "Ada" }); // age omitted
```

By default unknown keys are **stripped** from the output. Other modes:

- `z.strictObject({...})` — unknown keys throw an `unrecognized_keys` issue.
- `z.looseObject({...})` — unknown keys are preserved.
- `.catchall(z.unknown())` — validate extra keys with a schema.

Useful transformations: `.partial()`, `.required()`, `.pick(keys)`, `.omit(keys)`, `.extend({...})`, `.merge(other)`, `.passthrough()`. Keys can be validated with `z.record(z.string(), ...)` style object wrappers when names are dynamic.

```ts
const PublicUser = User.pick({ name: true, avatar: true });
const Patched = User.partial();
```
