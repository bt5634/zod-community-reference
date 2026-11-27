# Metadata and registry {#metadata-and-registry}


```ts
const Email = z.email().meta({
  id: "email",
  title: "Email address",
  description: "A validated RFC-style email",
  examples: ["ada@example.com"],
});

Email.getMeta(); // the metadata object
```

`z.globalRegistry` is the default registry used by JSON Schema conversion. `.meta()` returns a new schema with metadata attached; `.describe(text)` is a shorthand for setting only the description.

Metadata feeds `z.toJSONSchema()` titles, descriptions, examples, and `$defs` names. It is also useful for generating documentation from schemas, which is why this docs set records the metadata surface explicitly.
