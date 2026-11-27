# Optional, nullable, default, catch {#optional-nullable-default-catch}


```ts
z.optional(z.string());   // string | undefined
z.string().optional();    // same
z.nullable(z.string());   // string | null
z.nullish(z.string());    // string | null | undefined

z.string().default("anonymous"); // missing -> "anonymous"
z.string().catch("fallback");    // invalid -> "fallback"
```

`.default(value)` fills in `undefined`; with a function, the default is computed per parse. `.catch(value)` swallows validation failures and substitutes a value — use it deliberately, since it hides bad input.

`z.optional()` only controls whether a key may be missing. It does not make the value nullable. For form data where empty strings mean "absent", preprocess with `z.preprocess(v => v === "" ? undefined : v, z.string().optional())`.
