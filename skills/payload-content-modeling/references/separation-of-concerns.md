# Separating content from presentation

The most important rule in structured content: model what content **is**, not how it **looks**.

## Why it matters

When content is tied to presentation:

- A redesign needs a content migration.
- The content can't feed other channels (email, feeds, apps, voice, LLMs).
- Editors make design decisions instead of content decisions.
- An A/B test needs duplicated content.

## Meaning over appearance

Presentation-shaped names, and the question each one invites:

```
BigHeroText       → What if we want a small hero?
RedButton         → What if the brand colour changes?
ThreeColumnLayout → What if mobile needs one column?
LeftSidebar       → Position is a frontend concern
MobileImage       → Device-specific content is fragile
```

Meaning-shaped names that survive a redesign:

```
Headline          → The main message, rendered however
CallToAction      → An action we want people to take
Features          → A list of things; the frontend picks the columns
RelatedContent    → A relationship; position depends on context
Image             → One image, with responsive crops at render time
```

## The redesign test

Ask of every field and block name: "If we redesigned the site completely, would this name still make sense?"

- `threeColumnFeatures` fails (what if it's two columns?); `features` passes.
- `blueHighlightBox` fails (what if we go purple?); `callout` passes.
- `homepageHero` fails if the same content could open a landing page; `intro` or `feature` passes.

## When presentation genuinely is content

Some choices belong to the editor because they carry meaning: a callout that is a _warning_, a figure that _deserves more room_, a section that is the page's _lead_. Keep them, but as a small closed vocabulary of intent (`tone`, `emphasis`, `wide`), never raw style values (`fontSize`, `backgroundColor`, a colour picker). The frontend maps intent to style, so the design system stays in one place.

## Payload implementation

```ts
// Presentation-shaped: avoid
{ name: "bigHeroText", type: "text" }
{ name: "fontSize", type: "number" }
{ name: "backgroundColor", type: "text" }

// Meaning-shaped
{ name: "headline", type: "text", required: true }
{
  name: "emphasis",
  type: "select",
  defaultValue: "standard",
  options: [
    { label: "Standard", value: "standard" },
    { label: "Prominent", value: "prominent" },
  ],
}
{
  name: "tone",
  type: "select",
  defaultValue: "note",
  options: [
    { label: "Note", value: "note" },
    { label: "Important", value: "important" },
  ],
}
```

Payload-specific points:

- **Block slugs are stored data.** A block's `slug` is saved on every instance as `blockType` and names its database table, so a presentational slug is expensive to fix later. Name blocks for their role (`callout`, `quote`, `eventCard`), not their look.
- **Labels can be friendly; names stay semantic.** `label` and `admin.description` are for editors and can mention how something appears ("Run wider than the text column"); `name` is the API contract.
- **Preview look in the admin, not in the data.** If editors need to see roughly how a block renders, give it an `admin.components.Block` preview or `admin.images` thumbnail (see [admin-ui.md](admin-ui.md)) instead of adding style fields.
- **Per-channel copy is content.** When email needs a shorter headline than the web, add a purposeful optional field (`shortTitle`, `summary`) with a fallback, not a `mobileTitle`.
