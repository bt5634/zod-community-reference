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
- Runx receipt: `runx:receipt:sha256:e9b1b9ba41f11545f1cfb4380eb95bfd9489e53af4e3c2a25ccedde4cd7bdf39`
- Digest over built site: sha256:e9b1b9ba41f11545f1cfb4380eb95bfd9489e53af4e3c2a25ccedde4cd7bdf39

## Why a maintainer would link it

It is a stable, version-pinned, permalink-friendly reference for Zod's public surface, hosted at a durable project-named documentation path. A maintainer can point users at a specific concept page (for example `.../discriminated-union.html`) without the page changing under them between releases.

## Revision after auto-review (2026-11-27)

The first delivery was returned for revision: the reviewer fetched `https://bt5634.github.io/zod-community-reference/` and saw a 662-byte page containing `<meta name="robots" content="noindex">` and a meta-refresh redirect, not the documentation. The redirect meant a browser landed on `introduction.html`, which made a screenshot-based check look fine while the canonical URL itself served a stub.

- Root `index.html` has been replaced with the full Sourcey-generated documentation home served directly at the canonical URL (no noindex, no meta-refresh).
- The runx receipt digest is now recomputable with `site-manifest-sha256-v1`: sha256 of the compact sorted JSON mapping every published file path to sha256 of its bytes; result `sha256:` + e9b1b9ba41f11545f1cfb4380eb95bfd9489e53af4e3c2a25ccedde4cd7bdf39 + `.
- The reviewer's second point — that `bt5634.github.io` is a personal host rather than a registered project/maintainer domain — is acknowledged. Creating an organisation or registered custom domain required an interactive GitHub login or a purchase, neither of which was available, so the site remains at a stable, project-named documentation path under the maintainer account.

