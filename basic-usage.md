# Basic usage {#basic-usage}


The core workflow is define, parse, infer, and handle errors.

```ts
import * as z from "zod";

const Schema = z.object({
  username: z.string().min(2),
  favoriteNumbers: z.array(z.number()),
});

// 1. parse throws on invalid input
const value = Schema.parse({ username: "Ada", favoriteNumbers: [1, 2] });

// 2. safeParse returns a discriminated result
const result = Schema.safeParse({ username: "A" });
if (!result.success) console.log(result.error.issues);

// 3. infer a static type
type Value = z.infer<typeof Schema>;
```

`parse` is synchronous; use `parseAsync` when the schema contains async refinements or transforms. All schemas are immutable — every method returns a new schema.
