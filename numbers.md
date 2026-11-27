# Numbers {#numbers}


`z.number()` accepts finite JavaScript numbers by default.

```ts
z.number().min(0).max(100);
z.number().int();
z.number().positive();
z.number().negative();
z.number().nonnegative();
z.number().multipleOf(5);
z.number().finite();
z.number().safe(); // within Number.MIN_SAFE_INTEGER..MAX_SAFE_INTEGER
```

`NaN` is always rejected. For integers beyond the safe range use `z.bigint()`; for whole-number input as text use `z.coerce.number().int()` or a regex-checked string. `z.number()` rejects `Infinity` unless `.finite()` semantics are explicitly relaxed via `z.float32()`/`.finite()` variants in newer releases.
