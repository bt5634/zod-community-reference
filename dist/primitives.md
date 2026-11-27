# Primitives {#primitives}


Zod ships schema constructors for every JavaScript primitive.

```ts
z.string();
z.number();
z.bigint();
z.boolean();
z.symbol();
z.undefined();
z.null();
z.void();
z.any();     // disables type checking
z.unknown(); // unknown type, must be narrowed
z.never();   // no valid values
```

`z.any()` and `z.unknown()` both accept anything, but `z.any()` produces `any` in inference while `z.unknown()` produces `unknown`. Prefer `z.unknown()` at trust boundaries so downstream code must narrow before use. Coerced variants are available through `z.coerce` (see the Coercion page).
