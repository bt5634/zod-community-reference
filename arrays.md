# Arrays {#arrays}


```ts
const Tags = z.array(z.string()).min(1).max(10);
Tags.parse(["a", "b"]);
```

Checks: `.min`, `.max`, `.length`, `.nonempty`, `.refine(arr => ...)`. Zod also provides set-like operations on collections in recent releases (`.includes(value)`, `.startsWith([...])`, `.overwrite(...)`).

For element coercion or transformation, put the transform on the element schema:

```ts
z.array(z.coerce.number()).parse(["1", "2"]); // [1, 2]
```

If you need to reject duplicate elements, use `.refine(a => new Set(a).size === a.length, "duplicate entries")` or `z.set(z.string())` followed by a conversion.
