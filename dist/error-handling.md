# Error handling {#error-handling}


A failed parse throws `ZodError` containing `issues`.

```ts
try {
  Schema.parse(input);
} catch (error) {
  if (error instanceof z.ZodError) {
    console.log(error.issues);
    // [{ code: 'too_small', path: ['age'], message: '...' }, ...]
  }
}
```

Each issue has a `code` (for example `invalid_type`, `too_small`, `unrecognized_keys`, `custom`), a `path` array of keys/indices, a `message`, and sometimes `expected`/`received` fields. Codes are stable and safe to branch on; messages are intended for humans and may change.

`error.flatten()` and `error.format()` are legacy renderers; prefer the dedicated formatting helpers on the next page for new code.
