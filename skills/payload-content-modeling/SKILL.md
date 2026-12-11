---
name: payload-content-modeling
description: Content modeling for Payload CMS 4 and other headless CMSes. Use when designing or refactoring collections, globals, blocks or fields; choosing between a relationship, an embedded group or array, a block or a Lexical rich-text block; planning reuse, taxonomies or omnichannel content; or reviewing whether a schema is page-shaped or presentation-driven.
---

# Payload content modeling

Principles for structured content that stays flexible, reusable and maintainable. The principles hold for any headless CMS; each reference ends with how to build it in Payload 4. Written against Payload `4.0.0-beta.13` (December 2026); check APIs against the version you have installed.

## Core principles

1. **Content is data, not pages.** Name and shape fields for what the content _is_, never for how one page shows it.
2. **Single source of truth.** A fact lives in one record; everything else references or derives it.
3. **Future-proof.** Design for channels that don't exist yet: an email, a feed, an API consumer, an LLM reading JSON.
4. **Editor-centric.** Model for the people filling the forms: few fields, plain names, sensible defaults.

## Deciding a field's shape

Walk this ladder for each piece of content and stop at the first rung that fits:

1. **Does it exist on its own, get reused, or have its own lifecycle?** Make it a collection and point at it with a `relationship` (or `upload` for media). → `references/reference-vs-embedding.md`
2. **Is there exactly one of it site-wide?** A global.
3. **Is it a fixed set of fields that always travel with the parent?** A `group` (one) or `array` (many of the same shape).
4. **Does the editor compose an ordered mix of different shapes?** A `blocks` field. → `references/blocks.md`
5. **Is it prose, with structured things dropped into the flow of the text?** A `richText` field with Lexical `BlocksFeature`. → `references/lexical.md`
6. **Is it a fixed vocabulary?** A `select`, until editors need to manage the terms; then a collection. → `references/taxonomy-classification.md`
7. **Is it derivable from other fields?** Don't store it: a virtual field or a query.

Before finishing a model, check every field name with the redesign test in `references/separation-of-concerns.md`.

## References

Load the one that matches the decision in front of you:

- `references/separation-of-concerns.md`: content versus presentation, naming, semantic selects.
- `references/reference-vs-embedding.md`: relationship, upload, join and virtual fields versus group, array and block; override patterns.
- `references/content-reuse.md`: the reuse spectrum, shared field factories, config-level blocks, over-abstraction.
- `references/taxonomy-classification.md`: flat, hierarchical and faceted taxonomies; v4 `hierarchy`; querying.
- `references/blocks.md`: the standard `blocks` field, block design rules, block references, `filterOptions`, naming for types and tables.
- `references/lexical.md`: rich text versus blocks, `BlocksFeature` blocks and inline blocks, the stored JSON, rendering.
- `references/database.md`: how the model lands in Postgres, SQLite or MongoDB; migrations; renames; versions and localization tables.
- `references/admin-ui.md`: custom components, block previews, dashboard widgets and custom views, TanStack Start notes.

## Payload 4 defaults to remember

These changed from v3 and bend modeling decisions:

- Versions are **on by default** for every collection and global (drafts off). Opt out with `versions: false`; opt into drafts with `versions: { drafts: true }`, which adds `_status`. Never add your own publish-status field.
- Default query `depth` is **1**. Pass `depth` per query when a model needs deeper population.
- Local API calls enforce access by default (`overrideAccess` defaults to `false`).
- Every block generates its own top-level TypeScript interface; `interfaceName` only renames it, and clashing names throw.
- `blockReferences` is gone: list config-level block slugs straight in `blocks`.

For field, hook, access and query APIs, use the `payload` skill that ships inside the `payload` package (`node_modules/payload/skills/payload`), if your agent has it. If the project documents its own content model or conventions, read that first: it overrides the general advice here. When the docs and the installed types disagree, the types in `node_modules/payload/dist` win; the v4 docs live in the `payloadcms/payload` repo under `docs/`, at the tag matching your installed version.
