# Catalog Grid Example

The listing region of the products page: category chips, the mobile filter
trigger, the responsive product grid, and its loading/empty states. The layout
around it is `examples/PRODUCTS-PAGE.MD`.

```tsx
// features/catalog/components/CatalogGrid.tsx
"use client";

import {
  ActionIcon,
  Box,
  Button,
  Chip,
  Container,
  Group,
  Indicator,
  SimpleGrid,
  Stack,
  Text,
} from "@mantine/core";
import { IconFilter } from "@tabler/icons-react";
import { ProductCard } from "@/features/products/components/ProductCard";
import { ProductCardSkeleton } from "@/features/products/components/ProductCardSkeleton";
import type { Category, ProductCardData } from "@/features/products/types";
import type { RefObject } from "react";

interface CatalogGridProps {
  categories: Category[];
  categorySlug: string;
  onCategoryChange: (slug: string | null) => void;
  products: ProductCardData[];
  isLoading: boolean;
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  hasActiveFilters: boolean;
  sentinelRef: RefObject<HTMLDivElement | null>;
  onOpenMobileFilters: () => void;
}

export const CatalogGrid = (props: CatalogGridProps) => (
  <Box flex={1} miw={0}>
    <Container size="xl" px="md" py={{ base: "md", md: 60 }}>
      <Group gap="xs" mb="xl" wrap="wrap">
        <Box hiddenFrom="md">
          <Indicator disabled={!props.hasActiveFilters} size={10} offset={2}>
            <ActionIcon
              variant="light"
              size="lg"
              aria-label="Open filters"
              onClick={props.onOpenMobileFilters}
            >
              <IconFilter size={18} stroke={1.5} />
            </ActionIcon>
          </Indicator>
        </Box>
        <Chip
          size="sm"
          checked={!props.categorySlug}
          onChange={() => props.onCategoryChange(null)}
        >
          All
        </Chip>
        {props.categories.map((category) => (
          <Chip
            key={category.id}
            size="sm"
            checked={props.categorySlug === category.slug}
            onChange={() => props.onCategoryChange(category.slug)}
          >
            {category.name}
          </Chip>
        ))}
      </Group>

      <SimpleGrid cols={{ base: 1, sm: 2, lg: 3, xl: 4 }} spacing="md">
        {props.isLoading
          ? [1, 2, 3, 4].map((id) => <ProductCardSkeleton key={id} />)
          : props.products.map((product) => (
              <ProductCard key={product.id} product={product} />
            ))}
      </SimpleGrid>

      {!props.isLoading && props.products.length === 0 ? (
        <Stack align="center" justify="center" gap="md" mih={280}>
          <Text c="dimmed">No products found.</Text>
          <Button variant="outline" onClick={() => props.onCategoryChange(null)}>
            Clear filters
          </Button>
        </Stack>
      ) : null}

      {(props.hasNextPage || props.isFetchingNextPage) && (
        <Box ref={props.sentinelRef} h={1} />
      )}
    </Container>
  </Box>
);
```

## Notes

- `flex={1}` + `miw={0}` lets the grid shrink inside the flex row instead of
  overflowing next to the sidebar.
- The filter trigger lives in the listing toolbar with the chips, not in the
  page header, so it sits where the results are.
- The indicator dot appears only when a filter is active, so the trigger shows
  state without opening the drawer.
- One breakpoint (`md`) hides the trigger and shows the sidebar. Never mix
  `sm`/`lg` breakpoints for the same behavior.
- Skeletons and the empty state use the same container width as the grid, so
  the page height does not jump.
- The sentinel renders only while more pages exist; it is the only
  infinite-scroll affordance.
