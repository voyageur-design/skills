# Content reuse

Good models reuse content widely and duplicate as little as possible.

## The reuse spectrum

```
Full duplication ←————————————————→ Full reference
(copy everything)                    (link to one source)
```

Most real content sits in between. Pick the point per piece of content, not per project.

## Pattern 1: shared records

Reusable content becomes its own collection and is referenced wherever it appears.

**Use for:** testimonials, FAQs, calls to action, people, venues.

```ts
export const Testimonials: CollectionConfig = {
  slug: "testimonials",
  admin: { useAsTitle: "author" },
  fields: [
    { name: "quote", type: "textarea", required: true },
    { name: "author", type: "text", required: true },
    { name: "organization", type: "relationship", relationTo: "organizations" },
  ],
};

// Dropped into a page builder as a block that points at the record
export const testimonialBlock: Block = {
  slug: "testimonial",
  fields: [{ name: "testimonial", type: "relationship", relationTo: "testimonials", required: true }],
};
```

## Pattern 2: shared field sets

Extract fields that several collections share into a function or constant, and spread or call it.

**Use for:** SEO metadata, links, slugs, dates, audit or import metadata.

```ts
// A factory, so each caller can set its own name, label or default
export const linkField = (overrides: Partial<GroupField> = {}): GroupField => ({
  name: "link",
  type: "group",
  fields: [
    { name: "label", type: "text", required: true },
    { name: "url", type: "text" },
    { name: "doc", type: "relationship", relationTo: ["pages", "articles"] },
  ],
  ...overrides,
});

export const Pages: CollectionConfig = {
  slug: "pages",
  fields: [{ name: "title", type: "text", required: true }, linkField({ name: "cta" })],
};
```

A shared field set copies the _shape_, not the content: each record still holds its own values. Keep them together in one folder (for example `src/fields/`), and annotate extracted field/block constants with their Payload type (`Field`, `GroupField`, `Block`, or `satisfies`) so string literals like `type: "text"` don't widen to `string`. Many fields already have plugin or native forms (`@payloadcms/plugin-seo`, the native `slug` field `{ name: "slug", type: "slug", useAsSlug: "title" }`); reach for those before writing your own. Note that native `slug` enforces collection-wide uniqueness—when a slug only needs to be unique within a parent (like a lesson within a course), use a `text` field with a `beforeValidate` hook and a compound unique index (`indexes`).

## Pattern 3: shared blocks

A block used in several fields is defined once. Two ways in Payload 4:

- **Import the config** (`blocks: [heroBlock]`). Each field gets its own copy, so it can be extended per field, and its access control sees the parent document.
- **Reference by slug**: define it in the root config's `blocks` array and list the slug (`blocks: ["hero"]`, or `BlocksFeature({ blocks: ["hero"] })` in Lexical). Smaller config and client bundle; the block is identical everywhere, and its access control runs once without the parent's data.

See [blocks.md](blocks.md).

## Pattern 4: taxonomy references

Centralise classification so every content type tags against the same terms. See [taxonomy-classification.md](taxonomy-classification.md).

## Pattern 5: fragments

Small structured shapes that sit inside larger records: a bio, an address, contact details. Embed them with a `group` (via a shared field factory) when they belong to one record; promote them to a collection when several records must show the same values.

## Pattern 6: site-wide singletons

Content with exactly one instance (site settings, navigation, footer, a default call to action) is a **global**. Reference a global's values from the frontend loader; don't copy them into each page.

## Anti-pattern: over-abstraction

Not everything needs to be reusable. If content is used in one place, embedding is simpler.

Signs of over-abstraction:

- References used exactly once.
- Editors opening several documents to build one page.
- Queries that populate rarely shared content on every read.
- A shared field set with so many options that each caller turns half of it off.
