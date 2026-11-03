# Products Page Rule

The products page (catalog) is a **two-region layout**: a listing region and a
filter panel beside it. Both regions read the same URL state, and the filter
panel is one component reused inside the mobile drawer - never a second
implementation.

## Composition

- `app/(storefront)/products/page.tsx` stays a Server Component and renders one
  client catalog view (`features/catalog/components/CatalogView.tsx`).
- The catalog view composes `CatalogSidebar` (filter region), `CatalogGrid`
  (listing region), and a `Drawer` that renders the same `CatalogFilters`.
- Feature code: `features/catalog/components/`, `hooks/`, `services/`, `keys/`.
- Layout: `examples/PRODUCTS-PAGE.MD`; listing region:
  `examples/CATALOG-GRID.MD`; filter panel: `examples/CATALOG-FILTERS.MD`,
  `examples/CATALOG-PRICE-FILTER.MD`; state: `examples/CATALOG-FILTER-STATE.MD`.

## Two regions side by side

- Desktop is a `Flex` row: fixed-width filter region first, listing region
  second with `flex={1}` and `miw={0}` (prevents grid overflow).
- Filter region: ~260-280px wide, `pos="sticky"` directly below the site
  header, its own scroll (`mah="calc(100vh - <header>)"`), hidden below `md`
  with `visibleFrom="md"`.
- Share the header offset through one layout constant/token; never hardcode a
  different `top` per component.
- The listing region owns the heading, result count, category chips, mobile
  filter trigger, and the product grid - not the filter panel.
- Filter panel order: search -> category -> subcategory -> sort -> availability
  -> price -> footer actions.

## Filter panel contract

- Accept values + `onXChange` props; no data fetching inside the panel. The
  hook resolves options, bounds, and query results.
- Changing category resets subcategory.
- Price is a `RangeSlider` plus min/max `NumberInput`s plus preset `Chip`s,
  all writing the same param (e.g. `price=25-80`).
- Footer: `Clear filters` (disabled when nothing is active) and
  `Apply filters`, which is drawer-only via `hiddenFrom`.
- Debounce search before it becomes a query-key input.

## Mobile

- Below `md` the panel is not rendered inline. A filter `ActionIcon` at the
  start of the listing toolbar opens a `Drawer` (`position="left"`, ~320px).
- Wrap the trigger in an `Indicator` dot while any filter is active.
- The drawer renders the exact same `CatalogFilters`; only `onClose` is passed
  additionally so apply/clear can close it.
- Grid: one column at `base`, two from `sm`; filters never stack above the
  grid on mobile.
- The drawer scrolls independently; closing it must not reset filters or the
  scroll position of the results.

## Listing states

- Grid: `SimpleGrid cols={{ base: 1, sm: 2, lg: 3, xl: 4 }}` or
  `repeat(auto-fill, minmax(280px, 1fr))`.
- Loading: card skeletons in the same grid with the same dimensions.
- Empty: illustration + "No products found" + a clear-filters action.
- Infinite scroll: sentinel rendered only while `hasNextPage`; next-page
  skeletons under the current results. Never combine infinite scroll with
  numbered pagination on the same listing.

## State

- Search, every filter, and sort live in nuqs params
  (`rules/STATE-MANAGEMENT.MD`).
- Any filter change resets pagination: drop the `page` param, or let the
  infinite query's key reset the feed.
- Filters are query-key inputs; pass resolved ids/values to the query hook.
- Local state is limited to drawer open/closed and transient input text.
