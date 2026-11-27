# Dates and ISO formats {#dates-and-iso-formats}


```ts
const D = z.date().min(new Date("2020-01-01")).max(new Date("2030-01-01"));
D.parse(new Date());
```

`z.date()` requires an actual `Date` instance. For wire formats, use the ISO helpers:

```ts
z.iso.datetime(); // ISO 8601 date-time, with offset options
z.iso.date();     // YYYY-MM-DD
z.iso.time();     // HH:mm:ss
z.iso.duration(); // ISO 8601 duration
```

To accept either representation, use a union of `z.date()` and `z.iso.datetime().pipe(z.coerce.date())`. Note that `new Date("not-a-date")` produces an Invalid Date object; `z.date()` rejects invalid dates.
