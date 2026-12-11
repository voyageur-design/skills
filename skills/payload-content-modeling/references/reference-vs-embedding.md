# Referencing versus embedding

Should content be linked (referenced) or held inside its parent (embedded)? The answer decides reuse, query cost and how editors work.

Contents: [Trade-offs](#trade-offs) · [When to reference](#reference-when-the-content) · [When to embed](#embed-when-the-content) · [Payload implementation](#payload-implementation) · [Reference plus overrides](#the-hybrid-reference-plus-overrides)

## Trade-offs

| Aspect         | Reference                        | Embedded                          |
| -------------- | -------------------------------- | --------------------------------- |
| Reuse          | Shared across records            | Copied per record                 |
| Single source  | Update once, reflected anywhere  | Each copy updated separately      |
| Querying       | Needs population (a join)        | Inline, cheaper                   |
| Editing        | A separate form or drawer        | Everything in one form            |
| Independence   | Exists and publishes on its own  | Exists only inside its parent     |

## Reference when the content

- **is reused**: one author across many articles;
- **needs central management**: product details updated once;
- **has its own lifecycle**: drafts and publishing independent of the parent;
- **must stay in sync**: a price change shows everywhere;
- **has its own URL or appears in its own listing.**

Examples: people, products, venues, testimonials, taxonomy terms, shared calls to action.

## Embed when the content

- **is unique to this record**: a page-specific intro;
- **makes no sense alone**: SEO metadata, an address;
- **should be a snapshot**: what was true when the record was published;
- **is simpler to edit in one place.**

Examples: SEO fields, page-specific sections, social links, configuration options.

## Payload implementation

Reference fields:

- `relationship`: points at documents in one collection, or several (`relationTo: ["articles", "pages"]` stores `{ relationTo, value }`). Even a 1-element array (`relationTo: ["articles"]`) stores `{ relationTo, value }` in `_rels` so adding more target collections later needs no storage migration. `hasMany: true` for lists. `filterOptions` narrows the picker. `maxDepth` caps population.
- `upload`: a relationship to an upload collection, with a media picker. Also takes `hasMany`.
- `join`: the **reverse** side, a virtual list of documents whose relationship points here (`collection`, `on`, optional `where`, `defaultSort`, `defaultLimit`, `orderable`). Stores nothing, so the relationship lives on one side only. Use it instead of a two-way pair of relationships that can drift.
- A string-path virtual field (`virtual: "author.name"`) exposes one value from a related document without storing a copy, and stays queryable (and valid for `admin.useAsTitle`, unlike computed `virtual: true` fields).

Embedding fields: `group` (one fixed shape), `array` (many of one shape), `blocks` (many of several shapes; see [blocks.md](blocks.md)), and blocks inside Lexical rich text (see [lexical.md](lexical.md)).

```ts
// Reference: a Person is reusable
{ name: "author", type: "relationship", relationTo: "people", required: true }

// Reverse lookup on the Person, computed, nothing stored
{ name: "articles", type: "join", collection: "articles", on: "author" }

// Embedded: SEO belongs to this record
{
  name: "meta",
  type: "group",
  fields: [
    { name: "title", type: "text" },
    { name: "description", type: "textarea" },
  ],
}
```

Points that change the decision in Payload:

- **Depth is the population knob.** v4 populates one level by default. A model that needs two hops on every read is a hint the inner record should be denormalised with a virtual path or fetched with an explicit `depth`.
- **Relationships inside rich text are not relationships to the database.** Lexical stores its links, relationship nodes and blocks as JSON in one column. They are populated on read, but a `join` or a `where` on another collection can't see them, and nothing stops the target being deleted. If you need "which articles embed this event", use a real relationship field.
- **Links that carry their own metadata need a wrapper.** If a link has dates, a role, a tier or a per-context note, store an `array` of `{ target, ...metadata }` when it only belongs to one parent (contributors on an article with a credit role), or a join collection (`memberships`, `enrollments`) when it needs its own lifecycle, dates or queries across parents.
- **Each referenced document publishes on its own.** With drafts on, an editor can publish a page whose referenced record is still a draft; decide whether that's acceptable or guard it in a hook. If you restrict a picker to published records with `filterOptions`, allow the document's currently saved ID too (`{ or: [{ _status: { equals: "published" } }, { id: { equals: savedId } }] }`) so unpublishing a target later doesn't block saving the parent.
- **Deleting a referenced document** behaves differently by storage. In Postgres and SQLite a single relationship's column is set to `null` (which can leave a `required` field empty) and `hasMany` rows are removed; MongoDB and Lexical JSON keep the stale ID. Guard deletes that matter with a `beforeDelete` hook, or a foreign key with `onDelete: "restrict"` (set in the Postgres adapter's `beforeSchemaInit`; see [database.md](database.md)).

## The hybrid: reference plus overrides

Keep the canonical record, and let one context override a little of it:

```ts
{
  name: "featuredProduct",
  type: "group",
  fields: [
    { name: "product", type: "relationship", relationTo: "products", required: true },
    {
      name: "titleOverride",
      type: "text",
      admin: { description: "Optional. Replaces the product's title here only." },
    },
  ],
}
```

Resolve the fallback once, where the data leaves the CMS, instead of in every template: a field-level `afterRead` hook on a virtual `title` field, or the frontend's data loader (`titleOverride ?? product.title`). Keep override fields few and clearly optional, or the snapshot quietly becomes the source of truth.
