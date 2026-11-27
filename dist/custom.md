# Custom and function schemas {#custom-and-function-schemas}


```ts
const SlackId = z.custom<`U${string}`>(v => typeof v === "string" && /^U[A-Z0-9]{8,}$/.test(v), {
  message: "Invalid Slack user ID",
});

const Sum = z.function()
  .args(z.number(), z.number())
  .returns(z.number())
  .implement((a, b) => a + b);
```

`z.custom` is an escape hatch: it validates with a predicate and supplies a compile-time type parameter that Zod cannot infer on its own. Prefer built-in schemas plus `.refine()` when possible so that error codes and JSON Schema output remain meaningful.

`z.function()` describes callable signatures; `.implement()` validates both arguments and return value at runtime.
