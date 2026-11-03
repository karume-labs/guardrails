# Catalog Filter State Example

The catalog's URL state in one hook: params, derived options, price bounds and
chips, the infinite product query, and the props object the panel consumes.

```tsx
// features/catalog/hooks/use-catalog-filters.ts
"use client";

import { useDebouncedValue } from "@mantine/hooks";
import { parseAsBoolean, parseAsString, parseAsStringLiteral, useQueryState } from "nuqs";
import { useMemo } from "react";
import type { CatalogFiltersProps, FilterOption } from "@/features/catalog/components/CatalogFilters";
import { buildPriceChips, parsePrice } from "@/features/catalog/utils/price-filter";
import {
  useCategories, usePriceBounds, useProducts,
} from "@/features/catalog/services/queries";
import { DEBOUNCE_MS } from "@/features/shared/constants";
import { useInfiniteScroll } from "@/shared/hooks/use-infinite-scroll";

export const SORT_OPTIONS = [
  { value: "recommended", label: "Recommended" },
  { value: "newest", label: "Newest" },
  { value: "price_asc", label: "Price: low to high" },
  { value: "price_desc", label: "Price: high to low" },
  { value: "name_asc", label: "Name: A to Z" },
] as const;

const SORT_VALUES = SORT_OPTIONS.map((option) => option.value);
const FALLBACK_BOUNDS = { min: 0, max: 1000 };

export const useCatalogFilters = () => {
  const [search, setSearch] = useQueryState("search", parseAsString.withDefault(""));
  const [categorySlug, setCategorySlug] = useQueryState("category", parseAsString.withDefault(""));
  const [subcategorySlug, setSubcategorySlug] = useQueryState("subcategory", parseAsString.withDefault(""));
  const [sort, setSort] = useQueryState(
    "sort",
    parseAsStringLiteral(SORT_VALUES).withDefault("recommended"),
  );
  const [price, setPrice] = useQueryState("price", parseAsString.withDefault(""));
  const [inStock, setInStock] = useQueryState("inStock", parseAsBoolean.withDefault(false));

  const [debouncedSearch] = useDebouncedValue(search, DEBOUNCE_MS);
  const { data: categories = [] } = useCategories();
  const { data: bounds = FALLBACK_BOUNDS } = usePriceBounds();

  const subcategories = useMemo(() => {
    const selected = categories.find((category) => category.slug === categorySlug);
    if (!selected) return categories.flatMap((category) => category.subcategories);
    return selected.subcategories;
  }, [categories, categorySlug]);

  const productQuery = useProducts({
    search: debouncedSearch,
    category: categorySlug,
    subcategory: subcategorySlug,
    priceRange: price,
    sort,
    inStock,
  });

  const products = useMemo(
    () => productQuery.data?.pages.flatMap((page) => page.items) ?? [],
    [productQuery.data],
  );

  const sentinelRef = useInfiniteScroll({
    loadMore: productQuery.fetchNextPage,
    hasMore: Boolean(productQuery.hasNextPage),
    isLoading: productQuery.isFetchingNextPage,
  });

  const { min: priceMin, max: priceMax } = parsePrice(price, bounds);

  const applySort = (value: string | null) => {
    const next = SORT_VALUES.find((option) => option === value);
    setSort(next ?? null);
  };

  const applyPrice = (min: number, max: number) => {
    const clampedMin = Math.max(bounds.min, Math.min(min, bounds.max));
    const clampedMax = Math.max(clampedMin, Math.min(max, bounds.max));
    const isFullRange = clampedMin <= bounds.min && clampedMax >= bounds.max;
    setPrice(isFullRange ? null : `${clampedMin}-${clampedMax}`);
  };

  const clearFilters = () => {
    setSearch(null);
    setCategorySlug(null);
    setSubcategorySlug(null);
    setSort(null);
    setPrice(null);
    setInStock(null);
  };

  const filterProps: CatalogFiltersProps = {
    search,
    onSearchChange: setSearch,
    categories: categories.map<FilterOption>((category) => ({
      value: category.slug,
      label: category.name,
    })),
    categorySlug,
    onCategoryChange: setCategorySlug,
    subcategories: subcategories.map<FilterOption>((subcategory) => ({
      value: subcategory.slug,
      label: subcategory.name,
    })),
    subcategorySlug,
    onSubcategoryChange: setSubcategorySlug,
    sortOptions: SORT_OPTIONS.map((option) => ({ ...option })),
    sort,
    onSortChange: applySort,
    inStock,
    onInStockChange: (value) => setInStock(value ? true : null),
    bounds,
    priceMin,
    priceMax,
    onPriceChange: applyPrice,
    priceChips: buildPriceChips(bounds),
    hasActiveFilters: Boolean(
      search || categorySlug || subcategorySlug || price || inStock || sort !== "recommended",
    ),
    onClearFilters: clearFilters,
  };

  return {
    filterProps,
    categories,
    products,
    isLoading: productQuery.isLoading,
    isFetchingNextPage: productQuery.isFetchingNextPage,
    hasNextPage: Boolean(productQuery.hasNextPage),
    hasActiveFilters: filterProps.hasActiveFilters,
    sentinelRef,
  };
};
```

## Notes

- Every param has a typed parser; `parseAsStringLiteral` keeps `sort` a union
  instead of casting a string.
- The URL holds slugs, not ids; the service resolves them, so shared links keep
  working after re-seeding.
- `filterProps` is built once and spread into both the sidebar and the drawer.
- Changing a param changes the infinite query key, which resets the paged feed -
  there is no separate `page` param on a storefront listing.
