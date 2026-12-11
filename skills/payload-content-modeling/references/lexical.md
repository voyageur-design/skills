# Rich text with Lexical blocks

Payload's rich text is Lexical. It stores a document as a JSON tree of nodes (paragraphs, headings, lists, links), and `BlocksFeature` lets editors drop structured blocks into that tree. It's the structured answer to "a body of prose with things in it".

Contents: [Rich text or a blocks field?](#rich-text-or-a-blocks-field) · [Keeping prose structured](#keeping-prose-structured) · [Payload implementation](#payload-implementation) · [What gets stored](#what-gets-stored) · [Rendering](#rendering)

## Rich text or a blocks field?

| Use Lexical rich text with blocks when                     | Use a `blocks` field when                                  |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| The content is mostly prose (an article, an event write-up) | The content is mostly sections (a landing page)            |
| Blocks sit between paragraphs, in the flow of the text     | Each item is a full-width section with its own layout      |
| Writers want to type, not assemble                         | Editors want to reorder, collapse and scan sections        |
| You never query inside individual blocks                   | You may filter or index on block fields (SQL adapters)     |

They combine well: a page's `layout` blocks field can include a "Rich text" block whose field is a Lexical editor with its own small set of blocks.

## Keeping prose structured

- **Curate the features.** Start from `defaultFeatures`, remove what you don't want writers to use (heading sizes, raw uploads, blockquote), and add only what the channels can render. Every node type is something email, RSS and every frontend must handle.
- **Replace built-ins with semantic blocks.** If a pull quote needs an attribution, remove the blockquote feature and add a `quote` block. Then there's one way to do it.
- **Inline blocks are for things that live inside a sentence**: a mention, a footnote marker, a variable placeholder. Anything that takes a full line is a regular block.
- **Links to records are references.** Use `LinkFeature({ enabledCollections })` for internal links and `RelationshipFeature` for record cards, so links follow slug changes instead of storing URLs.
- **Rich text is not a dumping ground.** Data the site lists, filters or reuses (an event's date, a person's role) belongs in real fields, not in a paragraph.

## Payload implementation

```ts
import {
  BlocksFeature,
  lexicalEditor,
  LinkFeature,
  RelationshipFeature,
} from "@payloadcms/richtext-lexical";

// Filter out default features you want to drop (like `blockquote` or `upload`)
// or replace explicitly. Features with the same `key` deduplicate (last wins),
// while two different features registering the same Lexical node type throw.
const REPLACED = new Set(["blockquote", "upload", "relationship", "link"]);

export const bodyEditor = lexicalEditor({
  features: ({ defaultFeatures }) => [
    ...defaultFeatures.filter((feature) => !REPLACED.has(feature.key)),
    LinkFeature({ enabledCollections: ["articles", "pages"] }),
    RelationshipFeature({ enabledCollections: ["people", "products"], maxDepth: 1 }),
    BlocksFeature({
      blocks: [figureBlock, quoteBlock, calloutBlock, "embed"], // configs or config-level slugs
      inlineBlocks: [mentionBlock],
    }),
  ],
});

// On a field
{ name: "body", type: "richText", editor: bodyEditor }
```

A single `editor` on the root config sets the default for every `richText` field; give a field its own `editor` only when it needs a different feature set. Lexical blocks are ordinary `Block` configs, so everything in [blocks.md](blocks.md) (naming, `admin.images`, `admin.components.Block`, config-level references) applies.

### What gets stored

A block node lives in the tree with its values under `fields`:

```json
{
  "type": "block",
  "version": 2,
  "fields": {
    "id": "65298b13db4ef8c744a7faaa",
    "blockType": "callout",
    "blockName": "",
    "tone": "important",
    "text": "Registration closes Friday."
  }
}
```

Inline blocks are the same with `"type": "inlineBlock"`. Generated types emit `SerializedBlockNode<YourBlock>` and `SerializedInlineBlockNode<YourBlock>`, typed from each block's interface.

Consequences for the model:

- **The whole tree is one JSON column**, in every adapter. Block fields inside rich text get no tables, no relationship rows and no indexes. You can't `where` on them, a `join` can't see relationships inside them, and nothing stops a referenced record being deleted.
- **Relationships and uploads inside the tree are populated on read**, subject to `depth` (one level by default in v4) and each feature's `maxDepth`. Deep inserts silently arrive as bare IDs when depth runs out.
- **Changing a block's fields changes no schema**, so no migration is generated. Old documents keep the old shape until re-saved; renders must tolerate missing or extra fields, or a script must rewrite stored trees.
- **Renaming a block slug strands every stored instance**: the old `blockType` no longer matches a converter. Migrate the JSON or keep a converter for the old slug.

### Rendering

Render on the frontend with JSX converters from `@payloadcms/richtext-lexical/react`: spread `defaultConverters` and add one entry per block slug under `blocks` and `inlineBlocks`. Payload has no default for custom blocks.

```tsx
import type {
  DefaultNodeTypes,
  SerializedBlockNode,
  SerializedInlineBlockNode,
} from "@payloadcms/richtext-lexical";
import { type JSXConvertersFunction, RichText } from "@payloadcms/richtext-lexical/react";

type NodeTypes =
  | DefaultNodeTypes
  | SerializedBlockNode<Callout>
  | SerializedInlineBlockNode<Mention>;

const converters: JSXConvertersFunction<NodeTypes> = ({ defaultConverters }) => ({
  ...defaultConverters,
  blocks: {
    callout: ({ node }) => <Callout tone={node.fields.tone}>{node.fields.text}</Callout>,
  },
  inlineBlocks: {
    mention: ({ node }) => <Mention person={node.fields.person} />,
  },
});

<RichText converters={converters} data={doc.body} />;
```

For non-React channels, use `convertLexicalToHTML` (`@payloadcms/richtext-lexical/html` or `/html-async`), `convertLexicalToPlaintext` (`@payloadcms/richtext-lexical/plaintext`) or `convertLexicalToMarkdown` (`@payloadcms/richtext-lexical`); v4 removed the legacy HTML converters. Lexical **views** (`views` on `lexicalEditor`) let the admin and frontend share one node/block map, and let editors switch between named views above the field. Reach for them when the admin should show a near-real render.

If another channel (email, a native app) walks the stored tree itself, every new block needs handling there too. Validating each node against the generated types keeps that code honest.
