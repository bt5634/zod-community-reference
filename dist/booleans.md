# Booleans and nullish primitives {#booleans-and-nullish-primitives}


```ts
z.boolean().parse(true);   // ok
z.boolean().parse("true"); // throws
z.null().parse(null);
z.undefined().parse(undefined);
z.void().parse(undefined);
```

`z.boolean()` is strict: only the two boolean literals pass. When accepting checkbox values from HTML forms, model the field as `z.enum(["on", "off"])` or `z.coerce.boolean()` with an explicit whitelist rather than relying on truthiness.

`z.nullish()` matches both `null` and `undefined`; `z.optional()` matches `undefined` only. The distinction matters when a serializer omits keys versus writing `null`.
