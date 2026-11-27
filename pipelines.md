# Pipelines {#pipelines}


`.pipe()` chains two schemas: the output of the first must satisfy the second.

```ts
const HexToNumber = z.string().regex(/^0x[0-9a-f]+$/i)
  .pipe(z.string().transform(s => parseInt(s.slice(2), 16)))
  .pipe(z.number().int());

HexToNumber.parse("0xff"); // 255
```

Pipelines are the recommended way to combine parsing with validation: the first stage normalizes or coerces, and the later stage enforces the final type. This keeps error paths meaningful — a failure in stage two is reported against the transformed value.

`z.preprocess(fn, schema)` is a shortcut for preprocessing arbitrary input before a schema; unlike a transform, the preprocessing function runs even when the input is of the wrong type.
