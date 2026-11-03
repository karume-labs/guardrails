# Data Table Toolbar Rule

The toolbar is the single place where list filters, ordering, and view mode are
controlled. It drives URL state through handlers and never fetches.

## Anatomy (top to bottom)

1. Header row:
   - `Filters` label and a `Refine results` hint on the left.
   - A `Badge` with `N active` only while filters are active.
   - Right side: sort toggle, view-mode toggle, and `Clear all`.
2. `Divider`.
3. Full-width search slot.
4. Field grid: `SimpleGrid cols={{ base: 1, lg: 2 }}` - one column on mobile,
   two from `lg`.
5. The view renders the table below the toolbar.

## Fields

- `DataToolbarDateRange` - range `DatePickerInput`, clearable, emits
  `(from, to)` as `YYYY-MM-DD` or `null` (`@mantine/dates`).
- `DataToolbarSelect` - searchable, clearable single select, `w="100%"`.
- `DataToolbarMultiSelect` - searchable, clearable multi select; same contract
  with `string[]` values.
- Search is a `TextInput` with a search icon, passed through the toolbar's
  `search` slot so it spans both columns without inline styles.
- Every field is a flat named export (`DataToolbarSelect`, not
  `DataToolbar.Select`) per `rules/MANTINE.MD`.
- An optional `description` renders as `xs` dimmed helper text **below** the
  control, so described and undescribed fields keep their inputs aligned.
- Placeholders name the filter fully: "All order statuses", not "Status".

Implementation: `examples/DATA-TABLE-TOOLBAR.MD`; field components:
`examples/DATA-TABLE-TOOLBAR-FIELDS.MD`; wiring: `examples/DATA-TABLE-VIEW.MD`.

## Behavior

- Search debounces (300-500ms) before it reaches the query key; the input stays
  responsive.
- Sort toggle is newest/oldest and maps to a server `sort` param. It is not
  column sorting (see `rules/DATA-TABLES.MD`).
- View toggle is table/grid and renders only when the table supports
  `renderCard`.
- `Clear all` renders only when `filtersActive`; it clears every filter param
  **and** resets `page`.
- `activeFilterCount` counts filter groups, not values: one per search, one per
  date range, one per select or multi-select, one per feature filter.
- Changing any field resets `page` to 1 and leaves the other params untouched.
- If a view has no filters, omit the toolbar entirely instead of rendering an
  empty card.

## State

- Page, page size, search, date range, and sort come from one shared hook
  (`examples/DATA-TABLE-STATE.MD`).
- Feature filters (status, category, on-sale, source) use that hook's filter
  helpers so URL shape and page-reset behavior stay identical everywhere.
- Multi-value filters serialize comma-separated (`status=paid,refunded`) and
  parse back to arrays; empty arrays remove the param.
- Never keep filter state in `useState` when it should be shareable; local state
  is only for input text that has not been committed yet.

## Responsive and accessibility

- Controls stretch to `w="100%"`; the field grid collapses to one column below
  `lg`.
- The header controls wrap instead of overflowing on narrow screens.
- Toggle `ActionIcon`s need `title`, `aria-label`, and a `Tooltip`; every
  control keeps a visible label or a descriptive placeholder.
