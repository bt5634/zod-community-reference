# Refinements {#refinements}


Refinements add checks without changing the inferred type.

```ts
const Password = z.string()
  .min(8)
  .refine(v => /[A-Z]/.test(v), { message: "needs an uppercase letter" })
  .superRefine((v, ctx) => {
    if (!/[0-9]/.test(v)) ctx.addIssue({ code: "custom", message: "needs a digit" });
  });
```

`z.check()` can name a reusable check. To attach an issue to a nested field use `ctx.addIssue({ code: "custom", path: ["confirm"], message })` inside `.superRefine` on the parent object.

Refinements can be async (`.refine(async v => ...)`); then the schema must be parsed with `parseAsync` or `safeParseAsync`. Prefer built-in checks (`.min`, `.regex`, `.email`) where possible because they integrate better with JSON Schema conversion and error codes.
