# How the model lands in the database

Payload writes its own schema from the config, so every modeling choice is also a database choice. The adapter decides how much that costs.

## Adapters

| Adapter            | Package                     | Shape of a document                                             |
| ------------------ | --------------------------- | --------------------------------------------------------------- |
| Postgres           | `@payloadcms/db-postgres`   | A main table plus side tables (Drizzle); migrations required    |
| SQLite             | `@payloadcms/db-sqlite`     | Same relational layout as Postgres; no `point` field yet        |
| Cloudflare D1      | `@payloadcms/db-d1-sqlite`  | SQLite layout on D1                                             |
| MongoDB            | `@payloadcms/db-mongodb`    | One stored document per record, shaped like the config           |

Every Payload feature works on every adapter (bar SQLite's `point`). The trade-off is integrity versus flexibility: SQL enforces relationships and shape at the database and needs a migration for every schema change; MongoDB needs no DDL but leaves integrity to Payload. A model heavy on arrays, blocks, `hasMany` selects and localisation is cheap in MongoDB and table-heavy in SQL.

Two Postgres options worth setting early: `schemaName` keeps Payload's tables in their own schema when another tool (such as drizzle-kit) manages `public`, and `push: false` makes migrations the only thing that changes the schema, even in development.

## How fields map to tables (SQL adapters)

| Field or feature                         | Where it lives                                                    |
| ---------------------------------------- | ----------------------------------------------------------------- |
| Scalars, `group` fields                  | Columns on the collection's table (`articles`); groups flatten to `group_field` columns |
| Single relationship or upload            | A foreign-key column (`author_id`)                                |
| `hasMany` or polymorphic relationships   | The `<collection>_rels` table                                     |
| `array`                                  | `<collection>_<array>` table, with `_order` and `_parent_id`      |
| `blocks`                                 | One table per block type: `<collection>_blocks_<slug>`            |
| `select` with `hasMany`                  | `<collection>_<field>` table                                      |
| `text`/`number` with `hasMany`           | `<collection>_texts` / `<collection>_numbers`                     |
| Localised fields                         | `<collection>_locales`                                            |
| Versions (on by default in v4)           | Mirror tables: `_<collection>_v`, `_<collection>_v_blocks_<slug>` |
| `richText` (Lexical), `json`             | One JSON column; nothing inside it is relational                  |
| `join`, virtual fields                   | Nothing stored                                                    |

`dbName` renames a table (on a collection, array, block or select) and `enumName` renames a select's enum. Reach for them when generated names get too long (Postgres cuts identifiers at 63 bytes) or to keep a table name through a rename.

## Modeling consequences

- **Every block type is a table, twice.** Ten block types on a versioned collection is twenty tables read per document. Share block configs instead of near-duplicates, and consider `blocksAsJSON` on the Postgres adapter when you never query inside blocks.
- **Versions are on by default.** Each new collection or global gets its `_v` tables. Set `versions: false` for records with no edit history worth keeping (join records, logs, auth collections), and `versions: { drafts: true }` for anything editors publish.
- **Localisation multiplies storage.** Localise only fields whose words change per locale; a whole localised `blocks` field copies every block per locale.
- **`unique` inside arrays and blocks is collection-wide.** It's an index on the nested path across all documents, not "unique within this document".
- **Rich text hides data from SQL.** Anything you'll filter, sort, count or protect with a foreign key needs a real field.

## Changing a model safely

Every schema change on SQL becomes a migration. With `push` off:

1. Change the config.
2. Run `migrate:create`; read the generated SQL before trusting it.
3. Run `migrate`, then regenerate types.

What the generator can't infer, you write by hand in the migration:

- **Renames look like drop-and-add.** Renaming a field, block slug, array or collection drops the old column or table and its data. Write `ALTER ... RENAME` yourself, or set `dbName` to the old name.
- **Adding a `hasMany` number or text field can rename an existing array table** (`posts_numbers` → `posts_numbers_field`) to avoid a name clash. Move the rows in the migration.
- **Moving data between shapes** (a select to a taxonomy collection, an embedded group to a referenced record, blocks into rich text) is a data migration: create the new shape, copy, then drop the old one in a later release.
- **Required fields on existing tables** need a default or a backfill first.

For a column drop, ship the code that stops reading it first and drop it a release later (expand, then contract).

## Reaching below Payload

The Postgres adapter exposes Drizzle: `payload.db.drizzle`, plus `payload.db.tables`, `payload.db.relations` and `payload.db.enums`. `beforeSchemaInit` and `afterSchemaInit` hooks can add tables, columns, indexes or change foreign-key behaviour (for example `onDelete: "restrict"` on a taxonomy key, so a term in use can't be deleted). Prefer modeling in the Payload config; drop to Drizzle for constraints Payload can't express.
