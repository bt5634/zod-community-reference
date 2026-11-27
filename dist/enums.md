# Enums {#enums}


```ts
const Color = z.enum(["red", "green", "blue"]);
Color.parse("red");
type Color = z.infer<typeof Color>; // "red" | "green" | "blue"

Color.options;  // readonly tuple of strings
Color.enum.red; // "red"
```

For TypeScript enums use `z.nativeEnum(MyEnum)` (numeric and string enums are supported). Zod also supports `z.enum` over an imported const tuple via `z.enum(CONST_TUPLE)`. Enum schemas can be narrowed with `.exclude(["blue"])` and `.extract(["red"])`.

Use `z.discriminatedUnion` (see Unions) rather than a plain union when every branch shares a literal discriminant key — error messages are more precise and parsing is faster.
