# Why Zod {#why-zod}


Zod is designed around three ideas:

1. **Types from values.** `z.infer<typeof schema>` derives a static type from the same declaration that performs runtime validation, so there is one source of truth.
2. **Composability.** Schemas are values. Objects, unions, arrays and pipelines compose with ordinary function calls.
3. **Complete errors.** Every failure produces `ZodIssue` objects with a code, path, and message that can be rendered or fed back to a caller.

```ts
const Email = z.email();
const Signup = z.object({ email: Email, password: z.string().min(8) });
const result = Signup.safeParse(input); // { success: false, error } | { success: true, data }
```

Typical uses: API input boundaries, form validation, config loading, structured-output validation for LLM calls, and converting schemas to JSON Schema for OpenAPI.
