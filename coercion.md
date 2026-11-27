# Coercion {#coercion}


`z.coerce` wraps a schema constructor and applies JavaScript's coercion before validation.

```ts
z.coerce.string().parse(42);      // "42"
z.coerce.number().parse("12.5");  // 12.5
z.coerce.boolean().parse(1);      // true
z.coerce.bigint().parse("10");    // 10n
z.coerce.date().parse("2026-01-01");
```

Coercion is intentionally equivalent to calling the global constructor (`String`, `Number`, `Boolean`, `BigInt`, `Date`). It is convenient for query strings and environment variables, but it accepts surprising inputs (for example `z.coerce.boolean().parse("false") === true`). For strict input, parse as a string and refine explicitly.
