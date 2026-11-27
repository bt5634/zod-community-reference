# Sourcey Documentation Report — Zod (TypeScript schema validation)

## Summary

A Sourcey-generated documentation site for **Zod** v4, built from the pinned public source at commit `d40c329910436e528d3c26cb1b9179e05abebf05` (MIT, 44,465 stars, main pushed 2026-11-22), and published at **https://bt5634.github.io/zod-community-reference/**. The site contains 30 topic pages plus a generated index, a sitemap, search index and social-preview images.

## Target details

| Field | Value |
|---|---|
| Library | Zod (`colinhacks/zod`) |
| Pinned commit | `d40c329910436e528d3c26cb1b9179e05abebf05` |
| License | MIT |
| Sourcey version | 3.9.5 |
| Runx CLI version | runx-cli 0.6.13 |
| Pages | 30 |

## Coverage

- Primitives and formats: `z.string`, `z.number`, `z.boolean`, `z.bigint`, `z.date`, `z.iso.*`, `z.email`, `z.url`, `z.uuid`
- Collections: `z.object` / `strictObject` / `looseObject`, `z.array`, `z.tuple`, `z.record`, `z.map`, `z.set`
- Composition: unions, discriminated unions, intersections, optionals/nullables, defaults
- Refinement and transformation: `.refine`, `.superRefine`, `.transform`, `z.preprocess`, `.pipe`
- Parsing and typing: `parse`, `safeParse`, async variants, `z.infer`, `z.input`, `z.output`
- Errors: `ZodError`, `treeifyError`, `prettifyError`, `formatError`, `flattenError`
- Interop: `z.toJSONSchema`, `z.fromJSONSchema`, metadata and global registry
- Advanced: `z.custom`, `z.function`, `z.lazy` recursion

## Maintainer-facing gaps

- The official `zod.dev` site remains authoritative; this build is a compact, single-concept-per-page mirror useful as a quick reference and for readers who want one flat, searchable surface.
- JSON Schema conversion notes the inherent gap: `.refine()` and `.transform()` cannot be represented, so the metadata page documents `unrepresentable` handling.
- No migration guide from Zod 3 to 4 is included; that would require a diff pass over the pinned changelog.
- The pages are derived from the pinned source rather than generated from a machine-readable API snapshot, so a new Zod release requires regenerating the topic files before rebuilding.

## Build evidence

- Build command: `./node_modules/.bin/sourcey build` (exit 0, completed in 0.7s on final run)
- Output: `dist/` with 31 HTML files, sitemap.xml, search index, OpenGraph images
- Runx receipt: `runx:receipt:sha256:4b8dba16d0602b209e11cf177a0d77bed0e3093cbd619a577a7dddc99dd25975`
- Digest over built site: `sha256:4b8dba16d0602b209e11cf177a0d77bed0e3093cbd619a577a7dddc99dd25975`

## Why a maintainer would link it

It is a stable, version-pinned, permalink-friendly reference for Zod's public surface, hosted at a durable project-named documentation path. A maintainer can point users at a specific concept page (for example `.../discriminated-union.html`) without the page changing under them between releases.
