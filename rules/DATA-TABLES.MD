# Data Tables Rule

Admin grids use **TanStack Table** (headless, presentational) with list state in
**nuqs** URL params. One shared table shell, one column factory per feature, and
a toolbar that owns filtering (`rules/DATA-TABLE-TOOLBAR.MD`).

## Anatomy

```
features/<feature>/
  components/
    <Feature>View.tsx        # URL state + queries + toolbar + table + modals
    <Feature>Columns.tsx     # column factory (data only)
  services/queries.ts
shared/components/table/
  DataTable.tsx              # presentational shell
  DataTableSkeleton.tsx      # loading mirror of the shell
  DataToolbar.tsx            # filters, sort, view mode
  DataToolbarFields.tsx      # date range / select / multi-select
  TableRowActions.tsx        # 2 inline actions + overflow menu
  StatusToggleButton.tsx     # clickable status cell
```

- The **view** owns URL state, queries, mutations, and modals. It passes
  `columns`, `data`, pagination handlers, and row handlers down.
- Column definitions live in a factory so cells receive callbacks as props and
  stay free of hooks and query calls.
- The shared shell contains no feature logic: no fetching, no mutations.

## Page shell

- Every admin table page renders a title, a description, an optional primary
  action ("Add new"), then the toolbar, then the table, then pagination.
- The primary action belongs in the page header, never in the toolbar.
- Empty and error states live inside the table region so the page chrome does
  not jump when data arrives.

## Table shell responsibilities

- Mantine `Table` inside a `Card` + `ScrollArea` (`type="scroll"`), sticky
  header, column borders, hover highlight.
- Sorting is **local** (`useState<SortingState>`, client-side over the current
  page). Server ordering comes from the toolbar sort param. Do not silently mix
  the two.
- Sortable headers show a direction icon and a tooltip describing the next
  click; non-sortable columns get no handler.
- `loading` renders a skeleton with the real column count and row height, not a
  spinner.
- Empty data renders one full-width cell: icon, "No results found", a hint, and
  a clear-filters button when the handler exists.
- Footer: "Showing X to Y of N records", rows-per-page `Select`, and
  `Pagination` with edges. Hide the footer when `totalRecords === 0`.
- Optional grid mode renders the same rows through `renderCard` in a
  `SimpleGrid` (`base: 1, sm: 2, lg: 3, xl: 4`).
- `onRowClick` is an enhancement: the identity cell also renders a link to the
  same destination, and interactive cells stop propagation so a button never
  also navigates.

Full shell: `examples/DATA-TABLE.MD`; view wiring with the toolbar and query:
`examples/DATA-TABLE-VIEW.MD`.

## Columns

Order reads like a sentence about the row: identity -> secondary detail ->
money/quantity -> status -> timestamp -> actions.

- Identity: primary text plus a muted secondary line (`Stack gap={2}`), linked
  to the detail page.
- Money: aligned numbers with `toFixed(2)`; a sale price precedes the
  struck-through original.
- Quantities: value plus its unit context ("12 in stock", "3 variants").
- Timestamps: relative time component, never a raw ISO string.
- Status: `Badge`/`StatusBadge` using **variants** (`filled`, `light`, `outline`, `dot`) to distinguish states rather than different colors (no green for success; dimmed for destructive/inactive).
- **Helper text & tooltips:** Add `Tooltip`s on truncated values, icon-only controls, and non-obvious headers/statuses; provide concise helper text under table/page headers when context is needed.
- **Selects with option descriptions:** When a select or filter dropdown has options whose effect is not obvious, include a `description` on each option.
- **Sorting & ordering:** Expose clear sort controls and default to a predictable order (e.g., newest first or explicit `sortOrder`).
- **Interactive cells are expected**: a cell may be a button, switch, or inline status control that acts on that row (toggle status, approve, copy, open) for effortless status changes. It must expose an `aria-label`, show its pending state, and stop propagation.
- The actions column is always last, `id: "actions"`, empty header,
  `enableSorting: false`.

Column factory: `examples/DATA-TABLE-COLUMNS.MD`; button cells:
`examples/DATA-TABLE-INTERACTIVE-CELLS.MD`.

## Row actions (three controls, not just a kebab)

Every row renders **three visible controls**: up to **two** inline quick-action icon buttons plus one **"more" (`⋮`)** icon button.

- Inline: `ActionIcon variant="outline" size="sm"` wrapped in `Tooltip`, with an
  `aria-label` matching the tooltip.
- Overflow / Context: a "more" `ActionIcon` opening a `Menu` (`position="bottom-end"`) on web/desktop (acting as the row's context menu) or a bottom sheet on mobile.
- **Duplicate quick actions:** Mirror every inline quick-action icon inside the overflow menu / bottom sheet so the menu/sheet always holds the complete, ordered list of actions.
- Order: read-only actions (view, open in storefront) first, then mutations,
  then a `MenuDivider` before destructive actions.
- Destructive or hard-to-reverse items confirm in a dialog that names the exact
  consequence and repeats the action label ("Delete product"), never "Are you
  sure?".
- Disable or queue an action while its mutation is pending.
- Never stack three unrelated inline buttons; the third control is the menu.

Layout and menu implementation: `examples/DATA-TABLE-ROW-ACTIONS.MD`.

## Pagination

- Page sizes: 10, 20, 30, 40, 50.
- Changing filters, search, sort, or page size resets `page` to 1.
- Mapping `page` -> `offset` happens inside the query hook, never in the table.

## Defaults

- Long text truncates (`truncate`/`lineClamp`); the table never widens a page.
- Numeric and date columns keep a stable width so rows do not jump between
  pages.
- Mobile: the shell scrolls horizontally, the identity column stays readable,
  and secondary columns are the first candidates to hide (`rules/STYLING.MD`).
