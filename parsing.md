# Parsing {#parsing}


```ts
Schema.parse(input);              // returns data or throws ZodError
Schema.safeParse(input);          // { success: true, data } | { success: false, error }
await Schema.parseAsync(input);   // async checks/transforms
await Schema.safeParseAsync(input);
```

`parse` attaches the schema's path to each issue, so nested failures look like `{ message, path: ["user", "age"] }`. `safeParse` never throws for validation failures (it can still throw for bugs in custom refinements).

By default parsing strips unknown object keys. `z.strictObject` rejects them; `z.looseObject` preserves them. To abort on the first failure instead of collecting all issues, pass `{ abort: true }` where supported by the parser options.
