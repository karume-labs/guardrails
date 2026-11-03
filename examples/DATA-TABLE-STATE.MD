# Data Table State Example

One hook owns list state for an admin table: page, page size, search, date
range, and sort in nuqs params, plus the debounced search the query layer reads.
Feature filters reuse the same helpers so every table resets page the same way.

```ts
// shared/hooks/use-data-table-pagination.ts
"use client";

import { useDebouncedValue } from "@mantine/hooks";
import {
  parseAsInteger, parseAsString, parseAsStringLiteral, useQueryState,
} from "nuqs";

export const SORT_ORDERS = ["newest", "oldest"] as const;

export type SortOrder = (typeof SORT_ORDERS)[number];

interface UseDataTablePaginationOptions {
  defaultPageSize?: number;
  defaultSort?: SortOrder;
  debounceMs?: number;
}

const useResetPage = () => {
  const [, setPage] = useQueryState("page", parseAsInteger.withDefault(1));
  return () => setPage(1);
};

export const useDataTableFilter = (key: string) => {
  const resetPage = useResetPage();
  const [value, setValue] = useQueryState(key, parseAsString.withDefault(""));
  const setFilter = (next: string | null) => {
    setValue(next);
    resetPage();
  };
  return [value, setFilter] as const;
};

export const useDataTableMultiFilter = (key: string) => {
  const resetPage = useResetPage();
  const [value, setValue] = useQueryState(key, parseAsString.withDefault(""));
  const values = value ? value.split(",").filter(Boolean) : [];
  const setFilter = (next: string[]) => {
    setValue(next.length > 0 ? next.join(",") : null);
    resetPage();
  };
  return [values, setFilter] as const;
};

export const useDataTablePagination = ({
  defaultPageSize = 10,
  defaultSort = "newest",
  debounceMs = 400,
}: UseDataTablePaginationOptions = {}) => {
  const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1));
  const [pageSize, setPageSizeValue] = useQueryState(
    "pageSize",
    parseAsInteger.withDefault(defaultPageSize),
  );
  const [search, setSearchValue] = useQueryState("search", parseAsString.withDefault(""));
  const [dateFrom, setDateFromValue] = useQueryState("dateFrom", parseAsString.withDefault(""));
  const [dateTo, setDateToValue] = useQueryState("dateTo", parseAsString.withDefault(""));
  const [sort, setSortValue] = useQueryState(
    "sort",
    parseAsStringLiteral(SORT_ORDERS).withDefault(defaultSort),
  );
  const [debouncedSearch] = useDebouncedValue(search, debounceMs);
  const resetPage = () => setPage(1);

  const setSearch = (value: string) => {
    setSearchValue(value);
    resetPage();
  };
  const setDateFrom = (value: string | null) => {
    setDateFromValue(value);
    resetPage();
  };
  const setDateTo = (value: string | null) => {
    setDateToValue(value);
    resetPage();
  };
  const setSort = (value: SortOrder) => {
    setSortValue(value);
    resetPage();
  };
  const setPageSize = (value: number) => {
    setPageSizeValue(value);
    resetPage();
  };
  const clearFilters = () => {
    setSearchValue(null);
    setDateFromValue(null);
    setDateToValue(null);
    setSortValue(null);
    setPage(null);
  };

  return {
    page,
    pageSize,
    search,
    debouncedSearch,
    dateFrom: dateFrom === "" ? null : dateFrom,
    dateTo: dateTo === "" ? null : dateTo,
    sort,
    setPage,
    setPageSize,
    setSearch,
    setDateFrom,
    setDateTo,
    setSort,
    clearFilters,
  };
};
```

## Feature filters + query wiring

```ts
const [statuses, setStatuses] = useDataTableMultiFilter("status");
const [categoryId, setCategoryId] = useDataTableFilter("categoryId");
const table = useDataTablePagination({ defaultPageSize: 20 });

const { data, isLoading } = useAdminOrders({
  page: table.page,
  pageSize: table.pageSize,
  search: table.debouncedSearch,
  dateFrom: table.dateFrom ?? undefined,
  dateTo: table.dateTo ?? undefined,
  statuses: statuses.join(","),
  sort: table.sort,
});
```

## Notes

- `parseAsStringLiteral` keeps `sort` a typed union; never cast the parsed
  string.
- Filter changes reset the page, so no view has to remember to do it.
- Multi-value filters are comma-separated in the URL and arrays in the
  component; an empty selection removes the param.
- The query key takes the **debounced** search, never the keystroke value.
- `clearFilters` leaves feature filters alone; the view's `handleClearFilters`
  calls it and then resets its own.
- Mapping `page` to `offset`/`cursor` happens in the query hook, not here.
