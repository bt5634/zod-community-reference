# Tuples {#tuples}


```ts
const Point = z.tuple([z.number(), z.number()]);
Point.parse([1, 2]);
type Point = z.infer<typeof Point>; // [number, number]
```

A tuple validates a fixed sequence of positions. Rest elements:

```ts
const Row = z.tuple([z.string(), z.number()]).rest(z.unknown());
// [string, number, ...unknown[]]
```

For heterogeneous arrays with optional trailing positions, `z.tuple([...])` with `.rest()` is clearer than a union of array schemas because each index gets its own error path (`[0]`, `[1]`, ...). Use `z.array()` instead when every element shares one type.
