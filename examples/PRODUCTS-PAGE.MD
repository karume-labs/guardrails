# Products Page Example

Two-region catalog: the filter panel sits beside the listing on desktop, and the
same panel opens in a drawer on mobile. The listing region is
`examples/CATALOG-GRID.MD`; the panel itself is `examples/CATALOG-FILTERS.MD`.

## 1. Route (server component)

```tsx
// app/(storefront)/products/page.tsx
import { CatalogView } from "@/features/catalog/components/CatalogView";

const ProductsPage = () => <CatalogView />;

export default ProductsPage;
```

## 2. Layout: panel + listing + mobile drawer

```tsx
// features/catalog/components/CatalogView.tsx
"use client";

import { Drawer, Flex } from "@mantine/core";
import { useDisclosure } from "@mantine/hooks";
import { CatalogFilters } from "@/features/catalog/components/CatalogFilters";
import { CatalogGrid } from "@/features/catalog/components/CatalogGrid";
import { CatalogSidebar } from "@/features/catalog/components/CatalogSidebar";
import { useCatalogFilters } from "@/features/catalog/hooks/use-catalog-filters";

export const CatalogView = () => {
  const [filtersOpened, { open, close }] = useDisclosure(false);
  const catalog = useCatalogFilters();

  return (
    <Flex mih="100vh">
      <CatalogSidebar {...catalog.filterProps} />

      <CatalogGrid
        categories={catalog.categories}
        categorySlug={catalog.filterProps.categorySlug}
        onCategoryChange={catalog.filterProps.onCategoryChange}
        products={catalog.products}
        isLoading={catalog.isLoading}
        hasNextPage={catalog.hasNextPage}
        isFetchingNextPage={catalog.isFetchingNextPage}
        hasActiveFilters={catalog.hasActiveFilters}
        sentinelRef={catalog.sentinelRef}
        onOpenMobileFilters={open}
      />

      <Drawer
        opened={filtersOpened}
        onClose={close}
        position="left"
        size="320px"
        title="Filters"
      >
        <CatalogFilters {...catalog.filterProps} onClose={close} />
      </Drawer>
    </Flex>
  );
};
```

## 3. Desktop filter region (sticky, hidden on mobile)

```tsx
// features/catalog/components/CatalogSidebar.tsx
import { Box, ScrollArea } from "@mantine/core";
import { CatalogFilters } from "@/features/catalog/components/CatalogFilters";
import type { CatalogFiltersProps } from "@/features/catalog/components/CatalogFilters";
import { HEADER_HEIGHT } from "@/features/shared/constants";

export const CatalogSidebar = (props: CatalogFiltersProps) => (
  <Box
    w={264}
    pos="sticky"
    top={HEADER_HEIGHT}
    mah={`calc(100vh - ${HEADER_HEIGHT}px)`}
    flex="0 0 auto"
    visibleFrom="md"
  >
    <ScrollArea
      h={`calc(100vh - ${HEADER_HEIGHT}px)`}
      type="scroll"
      offsetScrollbars
    >
      <Box px="md" py="md">
        <CatalogFilters {...props} />
      </Box>
    </ScrollArea>
  </Box>
);
```

## Notes

- One breakpoint drives both behaviors: sidebar `visibleFrom="md"`, mobile
  trigger `hiddenFrom="md"`.
- Both regions render `CatalogFilters`; only the drawer passes `onClose`.
- The sidebar owns its own scroll, so long filter lists never scroll the grid.
- `HEADER_HEIGHT` is a shared layout constant, not a locally guessed `top`.
