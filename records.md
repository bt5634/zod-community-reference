# Records {#records}


```ts
const Scores = z.record(z.string(), z.number());
Scores.parse({ alice: 10, bob: 7 });
type Scores = z.infer<typeof Scores>; // Record<string, number>
```

The first argument is the key schema (string, number, symbol, enum, or template literal), the second is the value schema. Keys are validated, not just typed:

```ts
z.record(z.enum(["en", "fr"]), z.string()); // only en/fr keys allowed
z.record(z.templateLiteral([z.literal("x-"), z.number()]), z.string());
```

For dictionaries built from a fixed set of keys, `z.object({...})` gives per-key error paths and is usually preferable. For dynamic keys with a homogeneous value type, `z.record` is the right tool.
