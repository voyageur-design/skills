# Taxonomy and classification

Taxonomies drive filtering, navigation and related content. Well-designed ones scale; badly designed ones become a maintenance burden.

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

// Hierarchical, with v4's native hierarchy: adds a `parent` relationship,
// circular-reference checks, and computed `_h_slugPath` / `_h_titlePath`
export const Categories: CollectionConfig = {
  slug: "categories",
  admin: { useAsTitle: "title" },
  hierarchy: { parentFieldName: "parent" },
  fields: [
    { name: "title", type: "text", required: true },
    { name: "slug", type: "slug", useAsSlug: "title" },
    // Reverse side: what's filed here, nothing stored
    { name: "products", type: "join", collection: "products", on: "category" },
  ],
};

// Faceted: one relationship (or select) per independent dimension
{ name: "colour", type: "relationship", relationTo: "colours" }
{ name: "size", type: "relationship", relationTo: "sizes" }
{ name: "material", type: "relationship", relationTo: "materials" }
```

`hierarchy` paths are computed on read, only when asked for (a context flag, a query parameter, or selecting the path fields), and moving a parent doesn't rewrite its descendants. `relationTo` can be an array for polymorphic parents (folders containing pages). `@payloadcms/plugin-nested-docs` is the older alternative that stores breadcrumbs; if a project already uses it, check which one a collection uses before adding the other.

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
