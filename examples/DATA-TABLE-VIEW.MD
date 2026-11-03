# Data Table View Example

The view is the only stateful layer: it owns URL state, the query, the toolbar,
and the table. Columns come from a factory; the shell and toolbar are
presentational.

```tsx
// features/admin/components/OrdersView.tsx
"use client";

import { TextInput } from "@mantine/core";
import { IconSearch } from "@tabler/icons-react";
import { useRouter } from "next/navigation";
import { buildOrderColumns } from "@/features/admin/components/OrdersColumns";
import { useRefundOrder } from "@/features/admin/services/mutations";
import { useAdminOrders } from "@/features/admin/services/queries";
import { ORDER_STATUS_OPTIONS } from "@/features/admin/constants";
import { AdminPageLayout } from "@/shared/components/AdminPageLayout";
import { DataTable } from "@/shared/components/table/DataTable";
import { DataToolbar } from "@/shared/components/table/DataToolbar";
import {
  DataToolbarDateRange,
  DataToolbarSelect,
} from "@/shared/components/table/DataToolbarFields";
import {
  useDataTableFilter,
  useDataTablePagination,
} from "@/shared/hooks/use-data-table-pagination";

export const OrdersView = () => {
  const router = useRouter();
  const refund = useRefundOrder();
  const statusOptions = ORDER_STATUS_OPTIONS;
  const table = useDataTablePagination({ defaultPageSize: 20 });
  const [status, setStatus] = useDataTableFilter("status");

  const { data, isLoading } = useAdminOrders({
    page: table.page,
    pageSize: table.pageSize,
    search: table.debouncedSearch,
    dateFrom: table.dateFrom,
    dateTo: table.dateTo,
    status,
    sort: table.sort,
  });

  const columns = buildOrderColumns({
    onView: (order) => router.push(`/admin/orders/${order.id}`),
    onRefund: (order) => refund.mutate(order.id),
  });

  const filtersActive = Boolean(
    table.search || table.dateFrom || table.dateTo || status,
  );
  const activeFilterCount =
    (table.search ? 1 : 0) +
    (table.dateFrom || table.dateTo ? 1 : 0) +
    (status ? 1 : 0);

  const clearFilters = () => {
    table.clearFilters();
    setStatus(null);
  };

  return (
    <AdminPageLayout title="Orders" description="Track and manage orders.">
      <DataToolbar
        onClear={clearFilters}
        filtersActive={filtersActive}
        activeFilterCount={activeFilterCount}
        sort={table.sort}
        onSortChange={table.setSort}
        search={
          <TextInput
            placeholder="Search by customer, reference, or payment id..."
            leftSection={<IconSearch size={16} />}
            value={table.search}
            onChange={(event) => table.setSearch(event.currentTarget.value)}
          />
        }
      >
        <DataToolbarDateRange
          from={table.dateFrom}
          to={table.dateTo}
          onChange={(from, to) => {
            table.setDateFrom(from);
            table.setDateTo(to);
          }}
          placeholder="Filter by order date"
        />
        <DataToolbarSelect
          placeholder="All statuses"
          data={statusOptions}
          value={status === "" ? null : status}
          onChange={setStatus}
        />
      </DataToolbar>

      <DataTable
        columns={columns}
        data={data?.items ?? []}
        totalRecords={data?.total ?? 0}
        page={table.page}
        pageSize={table.pageSize}
        onPageChange={table.setPage}
        onPageSizeChange={table.setPageSize}
        onClearFilters={clearFilters}
        onRowClick={(order) => router.push(`/admin/orders/${order.id}`)}
        loading={isLoading}
      />
    </AdminPageLayout>
  );
};
```

## Notes

- `filtersActive` and `activeFilterCount` are derived in the view; the toolbar
  never guesses.
- `clearFilters` resets the shared table state **and** every feature filter in
  one handler, and the same handler is passed to the table's empty state.
- The query receives `debouncedSearch`; the input receives `search`.
- Columns are rebuilt from the factory with the view's handlers on every render;
  memoize the factory result only if profiling shows it matters.
- The view passes `onRowClick`; the identity cell still links to the same
  record for keyboard and middle-click users.
