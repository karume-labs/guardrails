# Catalog Filters Example

One filter panel used twice: inside the desktop sidebar and inside the mobile
drawer. It receives values and handlers only - options, bounds, and fetching come
from `examples/CATALOG-FILTER-STATE.MD`.

```tsx
// features/catalog/components/CatalogFilters.tsx
"use client";

import { Button, Divider, Group, Select, Stack, Switch, TextInput } from "@mantine/core";
import { IconSearch } from "@tabler/icons-react";
import { CatalogPriceFilter } from "@/features/catalog/components/CatalogPriceFilter";
import type { PriceChip } from "@/features/catalog/utils/price-filter";

export interface FilterOption {
  value: string;
  label: string;
}

export interface CatalogFiltersProps {
  search: string;
  onSearchChange: (value: string) => void;
  categories: FilterOption[];
  categorySlug: string;
  onCategoryChange: (value: string | null) => void;
  subcategories: FilterOption[];
  subcategorySlug: string;
  onSubcategoryChange: (value: string | null) => void;
  sortOptions: FilterOption[];
  sort: string;
  onSortChange: (value: string | null) => void;
  inStock: boolean;
  onInStockChange: (value: boolean) => void;
  bounds: { min: number; max: number };
  priceMin: number;
  priceMax: number;
  onPriceChange: (min: number, max: number) => void;
  priceChips: PriceChip[];
  hasActiveFilters: boolean;
  onClearFilters: () => void;
  onClose?: () => void;
}

export const CatalogFilters = (props: CatalogFiltersProps) => (
  <Stack gap="md" h="100%">
    <TextInput
      placeholder="Search products..."
      leftSection={<IconSearch size={16} stroke={1.5} />}
      value={props.search}
      onChange={(event) => props.onSearchChange(event.currentTarget.value)}
    />

    <Select
      label="Category"
      placeholder="All categories"
      value={props.categorySlug}
      data={props.categories}
      onChange={(value) => {
        props.onCategoryChange(value);
        props.onSubcategoryChange(null);
      }}
    />

    <Select
      label="Subcategory"
      placeholder="All subcategories"
      value={props.subcategorySlug}
      data={props.subcategories}
      onChange={props.onSubcategoryChange}
    />

    <Select
      label="Sort"
      data={props.sortOptions}
      value={props.sort}
      onChange={props.onSortChange}
    />

    <Switch
      label="Hide out of stock"
      description="Products with no available stock are removed from results."
      checked={props.inStock}
      onChange={(event) => props.onInStockChange(event.currentTarget.checked)}
    />

    <CatalogPriceFilter
      bounds={props.bounds}
      min={props.priceMin}
      max={props.priceMax}
      chips={props.priceChips}
      onChange={props.onPriceChange}
    />

    <Divider />

    <Group gap="sm">
      <Button
        variant="outline"
        disabled={!props.hasActiveFilters}
        onClick={() => {
          props.onClearFilters();
          props.onClose?.();
        }}
      >
        Clear filters
      </Button>
      <Button flex={1} hiddenFrom="md" onClick={props.onClose}>
        Apply filters
      </Button>
    </Group>
  </Stack>
);
```

## Notes

- `Apply filters` is `hiddenFrom="md"`: it exists only in the drawer, because
  desktop filters apply immediately.
- The panel is stateless; every control writes through a prop handler so the
  sidebar and the drawer can never disagree.
- The slider, both number inputs, and the preset chips call the same
  `onPriceChange`, so every price affordance serializes to one param.
- Category changes reset subcategory in the same handler.
- Keep the panel free of queries: data comes from `filterProps`.
