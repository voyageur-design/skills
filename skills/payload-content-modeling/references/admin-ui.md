# The editing experience: admin components, dashboard and views

A content model is only as good as the forms editors fill in. Payload's admin can be customised from a field's label up to whole new pages. Reach for configuration first, then components.

Contents: [Configuration before code](#configuration-before-code) · [Custom components](#custom-components) · [Dashboard widgets](#dashboard-widgets-v4) · [Custom views](#custom-views) · [Framework-agnostic admin and edge runtimes](#framework-agnostic-admin-and-edge-runtimes)

## Configuration before code

Most editing friction is fixed without a component:

- `label`, `admin.description` and `admin.placeholder` in the editor's language.
- `admin.condition` to show a field only when it applies.
- `row`, `collapsible` and unnamed `tabs` to group fields without nesting the data (a named tab stores its fields like a `group`).
- `admin.position: "sidebar"` for short at-a-glance fields (status, dates, owner).
- `admin.useAsTitle` (a stored field or relationship-path virtual—never a computed `virtual: true` field), `defaultColumns` and `listSearchableFields` for list views.
- `defaultValue` for the design's copy, so a new record is already right.
- `filterOptions` so pickers offer only valid choices.

## Custom components

Components are **referenced by path string**, not imported, so the config stays loadable outside React. Paths resolve from `admin.importMap.baseDir`; append `#ExportName` for a named export.

```ts
// Field: replace how one field edits
{ name: "colourway", type: "select", options, admin: { components: { Field: "/admin/ColourwayPicker#ColourwayPicker" } } }

// Block: a styled preview in place of the default block form header and body
export const quoteBlock: Block = {
  slug: "quote",
  admin: { components: { Block: "/components/QuotePreview#QuotePreview" } },
  fields: [/* … */],
};
```

- Components are **React Server Components by default**. Add `"use client"` for state or browser APIs; Payload strips non-serialisable props before rendering a client component.
- Server components get default props such as `payload`, `user` and `i18n`, so they can query with the Local API. Pass `user` (access is enforced by default in v4).
- After adding or moving a component path, regenerate the import map (`generate:importmap`); a stale map is the usual cause of "component not found".
- Root slots (`beforeLogin`, `beforeDashboard`, `afterNavLinks`, `graphics.Logo`, `providers`, …) add to the shell without replacing it.
- In a custom Lexical `admin.components.Block` preview, wrap with `BlockCollapsible` from `useBlockComponentContext()` (`@payloadcms/richtext-lexical/client`) so Payload keeps the drag handle, Edit drawer, Remove action and error counts, and pass explicit relative field paths to `useField({ path: "caption" })` (the component renders at the block's `_components` path).

Custom components don't change the stored data, so they're safe to iterate on. If a component is compensating for a confusing model (computing values editors must copy, hiding half a group), fix the model instead.

## Dashboard widgets (v4)

v4's dashboard is modular: editors can add, resize, reorder and remove widgets, starting from a default layout you define. Use widgets for editorial work queues (drafts awaiting review, upcoming events, items missing images) instead of hand-built custom views.

```ts
import type { DashboardConfig } from "payload";

export const dashboard: DashboardConfig = {
  widgets: [
    {
      slug: "upcoming",
      label: "Coming up",
      Component: "/admin/dashboard/Upcoming#Upcoming",
      minWidth: "small",
      maxWidth: "medium",
      // fields?: Field[] — per-instance settings editors fill in an edit drawer
    },
  ],
  defaultLayout: () => [{ widgetSlug: "upcoming", width: "small" }],
};

// in buildConfig: admin: { dashboard }
```

Widgets are server components receiving `WidgetServerProps` (`req`, with `req.payload`, and `permissions`). Widths: `x-small`, `small`, `medium`, `large`, `x-large`, `full`. Built-ins: `welcome`, `activity`, `collections`, `collection-query`, and `upload-dropzone` (added automatically when the config has upload collections). Use the `card` class and theme variables (`var(--color-bg)`, `var(--color-text)`) to match the admin.

## Custom views

Add a page under the admin with `admin.components.views.<key>: { Component, path }`; the same `views` key exists on collections and globals for extra document or list tabs. Replace a built-in view by using its key (`dashboard`, `account`, `logout`, `edit`, `list`).

- **Custom views are public by default.** Check `initPageResult.req.user` (and roles) inside the view and render nothing useful without them.
- Routes cascade: `/reports` also matches `/reports/2026` unless you set `exact`.
- Wrap with `DefaultTemplate` from `@payloadcms/ui/rsc` (not v3's `@payloadcms/next/templates`) to keep the navigation and header.

## Framework-agnostic admin and edge runtimes

Payload 4's admin UI is framework-agnostic: `@payloadcms/next` mounts it in Next.js and `@payloadcms/tanstack-start` in TanStack Start (catch-all admin and API routes plus a generated `importMap.js`). For components that work in either:

- Import routing from `@payloadcms/ui` (`useRouter`, `usePathname`, `useSearchParams`, `useParams`, `PayloadLink`), never from `next/*`.
- Next.js-only advice in older Payload guides (`revalidatePath`, `next/image`, `next/headers`) doesn't apply outside Next.js. Invalidate frontend caches from collection `afterChange` hooks using your frontend's cache API, and use `req.context` to skip invalidation during bulk scripts or imports.
- On read-only runtimes (such as Cloudflare Workers), set `admin.importMap.autoGenerate: false` and `typescript.autoGenerate: false` so only Node dev/CLI writes generated files, and register conditionally loaded client components in `admin.dependencies` so the Node-generated import map includes them.
- Live preview and draft preview are configured per collection (`admin.livePreview`, `admin.preview`); the frontend reads drafts with `draft: true` on its query.
