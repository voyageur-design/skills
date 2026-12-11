# The editing experience: admin components, dashboard and views

A content model is only as good as the forms editors fill in. Payload's admin can be customised from a field's label up to whole new pages. Reach for configuration first, then components.

## Configuration before code

Most editing friction is fixed without a component:

- `label`, `admin.description` and `admin.placeholder` in the editor's language.
- `admin.condition` to show a field only when it applies.
- `row`, `collapsible` and unnamed `tabs` to group fields without nesting the data (a named tab stores its fields like a `group`).
- `admin.position: "sidebar"` for short at-a-glance fields (status, dates, owner).
- `admin.useAsTitle` (a stored field), `defaultColumns` and `listSearchableFields` for list views.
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
  admin: { components: { Block: "/blocks/admin/BlockViews#QuoteView" } },
  fields: [/* … */],
};
```

- Components are **React Server Components by default**. Add `"use client"` for state or browser APIs; Payload strips non-serialisable props before rendering a client component.
- Server components get default props such as `payload`, `user` and `i18n`, so they can query with the Local API. Pass `user` (access is enforced by default in v4).
- After adding or moving a component path, regenerate the import map (`generate:importmap`); a stale map is the usual cause of "component not found".
- Root slots (`beforeLogin`, `beforeDashboard`, `afterNavLinks`, `graphics.Logo`, `providers`, …) add to the shell without replacing it.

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

Widgets are server components receiving `WidgetServerProps` (`req`, with `req.payload`). Widths: `x-small`, `small`, `medium`, `large`, `x-large`, `full`. Built-ins: `welcome`, `activity`, `collections`, `collection-query`. Use the `card` class and theme variables (`var(--color-bg)`, `var(--color-text)`) to match the admin.

## Custom views

Add a page under the admin with `admin.components.views.<key>: { Component, path }`; the same `views` key exists on collections and globals for extra document or list tabs. Replace a built-in view by using its key (`dashboard`, `account`, `logout`, `edit`, `list`).

- **Custom views are public by default.** Check `initPageResult.req.user` (and roles) inside the view and render nothing useful without them.
- Routes cascade: `/reports` also matches `/reports/2026` unless you set `exact`.
- Wrap with the `DefaultTemplate` to keep the navigation and header.

## TanStack Start notes

Payload 4's admin UI is framework-agnostic: `@payloadcms/next` mounts it in Next.js and `@payloadcms/tanstack-start` in TanStack Start (catch-all admin and API routes plus a generated `importMap.js`). For components that should run on either:

- Import routing from `@payloadcms/ui` (`useRouter`, `usePathname`, `useSearchParams`, `useParams`, `PayloadLink`), never from `next/*`.
- Next.js-only advice in Payload guides (`revalidatePath`, `next/image`, `next/headers`) doesn't apply. Invalidate frontend caches from collection `afterChange` hooks with this app's own cache code, and use `req.context` to skip that work when a script or import does the writing.
- Live preview and draft preview are configured per collection (`admin.livePreview`, `admin.preview`); the frontend reads drafts with `draft: true` on its query.
