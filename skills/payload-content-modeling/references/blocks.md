# Blocks

A `blocks` field holds an ordered list of items, each of which can be a different shape. It's the standard way to let editors compose a page (a layout builder) or a structured body.

Contents: [When blocks are the right shape](#when-blocks-are-the-right-shape) · [Designing a block](#designing-a-block) · [Payload implementation](#payload-implementation) · [Block options](#block-options-worth-knowing) · [Block references](#block-references-define-once-use-by-slug) · [Conditional blocks](#conditional-blocks) · [Validation and storage](#validation-and-uniqueness) · [Rendering](#rendering)

## When blocks are the right shape

- The editor chooses **which** kinds of content appear and **in what order**.
- Each kind has its own fields.
- The frontend renders each kind with its own component.

Pick something else when:

- Every item has the same shape: an `array`.
- There's a fixed set of sections in a fixed order: named fields or `group`s. Editors can't forget one, and the frontend needs no switch.
- The content is mostly prose with occasional structured inserts: Lexical rich text with `BlocksFeature` (see [lexical.md](lexical.md)).
- The item is reused across records: a collection, with a block that holds a relationship to it.

## Designing a block

- **Name it for its role.** The slug is saved on every instance as `blockType`, becomes the default TypeScript interface name (PascalCase), and names its SQL table. `callout`, not `yellowBox`.
- **Keep it small.** A handful of fields, with defaults. A block with fifteen options is several blocks.
- **Hold content, or point at content.** A block should either own content unique to this spot (a pull quote) or reference a record that already exists (an event card), not copy a record's fields.
- **No layout knobs.** Column counts, spacing and colours are the frontend's job. Keep the few intent switches that carry meaning (`wide`, `tone`); see [separation-of-concerns.md](separation-of-concerns.md).
- **One way to do each thing.** If a block replaces a built-in (a Quote block replacing Lexical's blockquote), remove the built-in.
- **Plan for the absence of data.** Optional relationships get deleted; the frontend should render nothing rather than crash.

## Payload implementation

```ts
import type { Block, CollectionConfig } from "payload";

export const quoteBlock: Block = {
  slug: "quote",
  labels: { singular: "Quote", plural: "Quotes" },
  admin: {
    group: "Text", // groups the block in the picker drawer
    images: { thumbnail: "/blocks/quote.png" }, // 3:2 thumbnail; `icon` (20×20) for Lexical menus
    disableBlockName: true, // hide the per-instance name field
  },
  fields: [
    { name: "text", type: "textarea", required: true },
    { name: "person", type: "relationship", relationTo: "people" },
  ],
};

export const Pages: CollectionConfig = {
  slug: "pages",
  versions: { drafts: true },
  fields: [
    { name: "title", type: "text", required: true },
    {
      name: "layout",
      type: "blocks",
      blocks: [heroBlock, quoteBlock, galleryBlock],
      minRows: 1,
      maxRows: 20,
    },
  ],
};
```

Each stored item is `{ id, blockType, blockName?, ...fields }`. `blockType` is the slug; `blockName` is an optional per-instance label editors can set; the block's `labels` are shared by every instance.

### Block options worth knowing

| Option                 | What it does                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| `slug`                 | Stored as `blockType`; default interface and table name                                         |
| `interfaceName`        | Renames the generated top-level interface (same-shape blocks share it; different shapes on the same slug get a hash suffix; colliding explicit `interfaceName`s throw) |
| `dbName`               | Renames the SQL table (useful for long slugs, nested blocks, or keeping a table through a rename) |
| `labels`               | Singular and plural names in the admin                                                          |
| `admin.group`          | Groups blocks in the picker                                                                     |
| `admin.images`         | `thumbnail` for the picker drawer, `icon` for Lexical menus                                     |
| `admin.components`     | `Block` replaces the block's whole admin rendering; `Label` its header (see [admin-ui.md](admin-ui.md)) |
| `admin.disableBlockName` | Hides the per-instance name field                                                             |

### Block references (define once, use by slug)

```ts
export default buildConfig({
  blocks: [heroBlock, quoteBlock],
  collections: [
    { slug: "pages", fields: [{ name: "layout", type: "blocks", blocks: ["hero", "quote"] }] },
  ],
});
```

A referenced block is identical everywhere and can't be extended per field; its access control runs once and can't see the parent document. v4 removed `blockReferences`; the `blocks` array takes slugs and configs alike. Import the config instead when a field needs its own variant.

### Conditional blocks

`filterOptions` on the blocks field can be sync or async and returns the allowed slugs (or `true` for all) from the document's data or related records. It re-runs as the form changes, and a disallowed block already in the field fails validation on save. Use it when a document's kind decides which blocks make sense, instead of separate fields per kind.

### Validation and uniqueness

`minRows`/`maxRows` and a field-level `validate` check the list as a whole (for example, "at most one hero"). `unique: true` on a field **inside** a block creates a collection-wide index, not a per-document one; check per-document uniqueness in `validate` instead.

### Storage cost

In Postgres and SQLite, every block type in every field gets its own table (`pages_blocks_quote`), plus a mirror for versions (`_pages_v_blocks_quote`), and nested arrays or blocks get tables of their own. A field with many block types reads many tables. `blocksAsJSON` on the SQL adapters (Postgres and SQLite) stores blocks in a JSON column instead, trading SQL-level querying for speed. See [database.md](database.md).

### Rendering

The frontend switches on `blockType`. Keep a registry (slug → component) aligned with your block configs so adding a block is a single entry in the CMS config and a matching entry in the frontend. Generated types give a discriminated union on `blockType`, so an exhaustive `switch` fails type-checking when a block is added and not rendered.
