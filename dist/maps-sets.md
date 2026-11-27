# Maps and sets {#maps-and-sets}


```ts
const M = z.map(z.string(), z.number());
const parsed = M.parse(new Map([["a", 1]]));

const S = z.set(z.string());
S.parse(new Set(["a", "b"]));
```

`z.map(keySchema, valueSchema)` validates both keys and values. `z.set(valueSchema)` validates every element and, because a `Set` cannot contain duplicates, provides an idiomatic uniqueness check.

Both constructors accept size checks: `.min(n)`, `.max(n)`, `.size(n)`. If your input is a JSON array of unique strings, parse with `z.array(z.string()).refine(a => new Set(a).size === a.length)` and convert to a `Set` with `.transform(a => new Set(a))`.
