---
name: payload-content-modeling
description: Content modeling for Payload CMS 4 and other headless CMSes. Use when designing, reviewing or refactoring collections, globals, blocks, Lexical rich-text blocks or fields; choosing between relationships, joins, virtual fields, embedded groups, arrays or blocks; planning content reuse, taxonomies, hierarchies (`hierarchy`, `folders`, `tags`) or omnichannel content; evaluating SQL/MongoDB schema and migration impact; designing Payload 4 admin UX (block previews, dashboard widgets, custom views, framework-agnostic components); or checking whether a schema is page-shaped or presentation-driven.
license: MIT
metadata:
  author: voyageur-design
  version: "1.0.0"
---

# Payload content modeling

Principles for structured content that stays flexible, reusable and maintainable. The principles hold for any headless CMS; each reference ends with how to build it in Payload 4. Written against Payload `4.0.0-beta.13` (December 2026); verify APIs against `node_modules/payload/dist` in the target project.

## Workflow

1. **Read project conventions first.** If the project documents its own content model or schema conventions, read them before designing fields: project rules override the general advice here.
2. **Walk the field-shape ladder** below for each piece of content and load the matching reference when a decision needs detail.
3. **Check Payload 4 defaults and database impact** (versions, `readVersions`, table count, migrations) before locking in field or block names.
4. **Run the redesign test** in [references/separation-of-concerns.md](references/separation-of-concerns.md) on every field and block slug before finishing.

## Core principles

1. **Content is data, not pages.** Name and shape fields for what the content _is_, never for how one page shows it.
2. **Single source of truth.** A fact lives in one record; everything else references or derives it.
3. **Future-proof.** Design for channels that don't exist yet: an email, a feed, an API consumer, an LLM reading JSON.
4. **Editor-centric.** Model for the people filling the forms: few fields, plain names, sensible defaults.

## Deciding a field's shape

Walk this ladder for each piece of content and stop at the first rung that fits:

1. **Does it exist on its own, get reused, or have its own lifecycle?** Make it a collection and point at it with a `relationship` (or `upload` for media). → [references/reference-vs-embedding.md](references/reference-vs-embedding.md)
2. **Is there exactly one of it site-wide?** A global.
3. **Is it a fixed set of fields that always travel with the parent?** A `group` (one) or `array` (many of the same shape).
4. **Does the editor compose an ordered mix of different shapes?** A `blocks` field. → [references/blocks.md](references/blocks.md)
5. **Is it prose, with structured things dropped into the flow of the text?** A `richText` field with Lexical `BlocksFeature`. → [references/lexical.md](references/lexical.md)
6. **Is it a fixed vocabulary?** A `select`, until editors need to manage the terms; then a collection. → [references/taxonomy-classification.md](references/taxonomy-classification.md)
7. **Is it derivable from other fields?** Don't store it: a virtual field or a query.

## References

Load the file that matches the decision in front of you:

- [references/separation-of-concerns.md](references/separation-of-concerns.md): content versus presentation, naming, semantic selects.
- [references/reference-vs-embedding.md](references/reference-vs-embedding.md): relationship, upload, join and virtual fields versus group, array and block; metadata on links; override patterns.
- [references/content-reuse.md](references/content-reuse.md): the reuse spectrum, shared field factories, native versus scoped slugs, config-level blocks, over-abstraction.
- [references/taxonomy-classification.md](references/taxonomy-classification.md): flat, hierarchical and faceted taxonomies; v4 `hierarchy`, `folders` and `tags`; querying.
- [references/blocks.md](references/blocks.md): the standard `blocks` field, block design rules, block references, `filterOptions`, naming for types and tables.
- [references/lexical.md](references/lexical.md): rich text versus blocks, `BlocksFeature` blocks and inline blocks, the stored JSON, rendering and views.
- [references/database.md](references/database.md): how the model lands in Postgres, SQLite or MongoDB; migrations; renames; versions, enums and localization tables.
- [references/admin-ui.md](references/admin-ui.md): custom components, Lexical block previews, dashboard widgets, custom views, framework-agnostic admin and edge runtimes.

## Payload 4 defaults to remember

These changed from v3 and bend modeling decisions:

- **Versions are on by default** for every collection and global (drafts off), and `access.readVersions` inherits `access.read`. Opt out with `versions: false`, gate revision history with `readVersions` or root `baseAccess`, and opt into drafts with `versions: { drafts: true }` (adds `_status`; avoid naming a custom select `status` on Postgres, since `_status` claims `enum_<collection>_status`).
- **Default query `depth` is 1.** Pass `depth` per query when a model needs deeper population.
- **Local API calls enforce access by default** (`overrideAccess` defaults to `false`).
- **Every block generates a top-level TypeScript interface** named from `interfaceName` or PascalCase of `slug`. Identical shapes share it; different shapes on the same slug get a hash suffix; colliding explicit `interfaceName`s throw.
- **`blockReferences` is gone:** list config-level block slugs straight in `blocks`.
- **`upload.imageSizes` is gone:** declare image variants via `upload.transformers` (`sharpTransformer`) or resize at the edge (`crop: false, focalPoint: true`).

For low-level field, hook, access and query APIs, use the `payload` skill shipped inside `node_modules/payload/skills/payload` when available. When docs and installed types disagree, `node_modules/payload/dist` wins; v4 docs live in `payloadcms/payload` under `docs/` at the installed tag.
