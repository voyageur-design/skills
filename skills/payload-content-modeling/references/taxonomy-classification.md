# Taxonomy and classification

Taxonomies drive filtering, navigation and related content. Well-designed ones scale; badly designed ones become a maintenance burden.

Contents: [Kinds of classification](#kinds-of-classification) · [Design principles](#design-principles) · [Select or collection?](#select-or-collection) · [Payload implementation](#payload-implementation) · [Querying taxonomies](#querying-taxonomies) · [Common mistakes](#common-mistakes)

## Kinds of classification

### Flat

A list of terms with no hierarchy. **Use for** tags and simple categories ("javascript", "react", "tutorial").

### Hierarchical

Terms with parents and children. **Use for** product categories and site sections (Electronics > Phones > Smartphones).

### Faceted

Several independent dimensions. **Use for** filtering on more than one axis at once (colour **and** size **and** material).

## Design principles

1. **Mutual exclusivity where it helps.** A category is the one primary classification; if items routinely need several, they are tags.
2. **User-centric names.** Use your audience's words ("Resources"), not internal jargon ("Content assets").
3. **Balanced depth.** Three or four levels at most.
4. **Scale.** Will it still work at ten times the content?

## Select or collection?

| Use a `select` when                                   | Use a collection when                                         |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| The terms change only when the code changes           | Editors add, rename or retire terms                           |
| Terms carry no data beyond a label                    | Terms have descriptions, images, slugs or their own pages     |
| The set is small and closed (kind, tone, audience)    | The set grows, or needs governance and access control         |
| Code branches on the value                            | The frontend lists or links the terms                         |

A `select` with `hasMany: true` gets its own table in SQL adapters; a collection of terms uses the relationship table. Moving from one to the other later is a data migration, so choose deliberately.

## Payload implementation

```ts
// Flat
export const Tags: CollectionConfig = {
  slug: "tags",
  admin: { useAsTitle: "title" },
  fields: [
    { name: "title", type: "text", required: true },
    { name: "slug", type: "slug", useAsSlug: "title" },
  ],
};

// Hierarchical, with v4's native hierarchy: adds a self-referential `parent`
// relationship, circular-reference checks, and virtual `_h_slugPath` / `_h_titlePath`
export const Categories: CollectionConfig = {
  slug: "categories",
  admin: { useAsTitle: "title" },
  hierarchy: { parentFieldName: "parent", slugField: "slug" },
  fields: [
    { name: "title", type: "text", required: true },
    { name: "slug", type: "slug", useAsSlug: "title" },
    // Reverse side: what's filed here, nothing stored
    { name: "products", type: "join", collection: "products", on: "category" },
  ],
};

// Presets: `folders: true` (single parent, header picker) and `tags: true` (hasMany)
export const Folders: CollectionConfig = {
  slug: "folders",
  folders: true,
  admin: { useAsTitle: "name" },
  fields: [{ name: "name", type: "text", required: true }],
};
// Link other collections to a folder or tag preset with `createFolderField({ relationTo: "folders" })`
// and `createTagField({ relationTo: "tags" })` from `payload`.

// Faceted: one relationship (or select) per independent dimension
{ name: "colour", type: "relationship", relationTo: "colours" }
{ name: "size", type: "relationship", relationTo: "sizes" }
{ name: "material", type: "relationship", relationTo: "materials" }
```

Key `hierarchy` behaviour in Payload 4:

- **Self-referential only.** Documents nest under parents in the same collection. Other collections link into the hierarchy via relationship fields (or `createFolderField` / `createTagField`), and `collectionSpecific: true` scopes which collections an item accepts.
- **Paths are virtual and opt-in.** `_h_slugPath` and `_h_titlePath` compute on read only when requested via `context: { computeHierarchyPaths: true }`, `?computeHierarchyPaths=true`, or selecting the path field in `select`. Set `slugField` when the collection has a dedicated slug field; otherwise `_h_slugPath` slugifies the title. Moving a parent requires no descendant rewrites.
- **Deleting a parent cascade-deletes its descendants.** Payload registers a `beforeDelete` hook that removes child hierarchy docs automatically; add a guard hook if non-empty branches should reject deletes.
- **`@payloadcms/plugin-nested-docs`** is the alternative that **stores** `breadcrumbs` on every doc and updates children on move—useful when full URL paths (`/electronics/phones/smartphones`) must be persisted and queried in SQL. Check which approach a project already uses before adding the other.

## Querying taxonomies

Local API. In v4 `depth` defaults to 1 and `overrideAccess` to `false`, so a call without `user` (or `req`) runs as an anonymous visitor. Pass the user when acting for one; pass `overrideAccess: true` only for trusted server work such as scripts and migrations.

```ts
// Items in one category, as the signed-in user
await payload.find({
  collection: "products",
  where: { category: { equals: categoryId } },
  user,
});

// Items in a category or its direct children
const children = await payload.find({
  collection: "categories",
  where: { parent: { equals: categoryId } },
  depth: 0,
  pagination: false,
  user,
});
await payload.find({
  collection: "products",
  where: { category: { in: [categoryId, ...children.docs.map((c) => c.id)] } },
  user,
});

// Filter through a relationship's own fields
await payload.find({
  collection: "products",
  where: { "category.slug": { equals: "phones" } },
  user,
});
```

For a full tree, read the categories once (`pagination: false`) and assemble it in code, or read `_h_titlePath` for breadcrumbs. A category page that lists its items can read the `join` field instead of a second query.

## Common mistakes

- **Over-categorising:** a term for everything, most of them empty. Start minimal and add terms as content arrives.
- **Uneven granularity:** "Technology" beside "React 18 Server Components". Write down what earns a new term.
- **No governance:** anyone can create terms, so duplicates multiply. Restrict `create` and `update` access on the taxonomy collection, make the slug unique, and validate.
- **Presentational facets:** "Featured" or "Homepage" as a category. That's curation; model it as a relationship from the place doing the featuring.
