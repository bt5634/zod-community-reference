# Strings {#strings}


`z.string()` validates strings and exposes a large chainable API.

```ts
const S = z.string()
  .min(2)
  .max(64)
  .regex(/^[a-z]+$/)
  .trim()
  .toLowerCase();

S.parse("  ADA  "); // "ada" (transforms run after checks)
```

Common checks: `.min`, `.max`, `.length`, `.regex`, `.includes`, `.startsWith`, `.endsWith`, `.trim`, `.toLowerCase`, `.toUpperCase`, `.normalize`. In Zod 4, format validators are top-level functions such as `z.email()`, `z.url()`, `z.uuid()`, `z.emoji()`, `z.base64()` and `z.hex()` rather than methods on `z.string()`.

```ts
z.email().parse("ada@example.com");
z.url().parse("https://example.com");
z.uuid().parse("123e4567-e89b-12d3-a456-426614174000");
```
