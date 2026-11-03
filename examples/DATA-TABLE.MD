# Data Table Example

The shared, presentational admin table shell: TanStack Table inside a Mantine
card, with local sorting, loading, empty state, and the pagination footer.
Grid mode is optional - see the notes.

```tsx
// shared/components/table/DataTable.tsx
"use client";

import {
  Button, Card, Group, Pagination, ScrollArea, Select, Stack, Table,
  TableTbody, TableTd, TableTh, TableThead, TableTr, Text, ThemeIcon,
} from "@mantine/core";
import { IconArrowDown, IconArrowUp, IconTableOff } from "@tabler/icons-react";
import { type ColumnDef, flexRender, getCoreRowModel, getSortedRowModel, type SortingState, useReactTable } from "@tanstack/react-table";
import { DataTableSkeleton } from "@/shared/components/table/DataTableSkeleton";
import { useState } from "react";

interface DataTableProps<TData> {
  columns: ColumnDef<TData, unknown>[];
  data: TData[];
  totalRecords: number;
  page: number;
  pageSize: number;
  onPageChange: (page: number) => void;
  onPageSizeChange?: (pageSize: number) => void;
  onRowClick?: (row: TData) => void;
  onClearFilters?: () => void;
  loading?: boolean;
}

const PAGE_SIZE_OPTIONS = [10, 20, 30, 40, 50];

export const DataTable = <TData,>({
  columns, data, totalRecords, page, pageSize, onPageChange,
  onPageSizeChange, onRowClick, onClearFilters, loading,
}: DataTableProps<TData>) => {
  const [sorting, setSorting] = useState<SortingState>([]);
  const table = useReactTable({
    data, columns, state: { sorting }, onSortingChange: setSorting,
    getCoreRowModel: getCoreRowModel(), getSortedRowModel: getSortedRowModel() });

  if (loading) {
    return (
      <DataTableSkeleton
        columnCount={columns.length}
        showPageSizeSelect={Boolean(onPageSizeChange)}
      />
    );
  }

  const totalPages = Math.max(1, Math.ceil(totalRecords / pageSize));
  const startRecord = totalRecords > 0 ? (page - 1) * pageSize + 1 : 0;
  const endRecord = Math.min(page * pageSize, totalRecords);

  return (
    <Stack gap="md">
      <Card withBorder radius="sm" p={0}>
        <ScrollArea type="scroll" offsetScrollbars>
          <Table highlightOnHover stickyHeader withTableBorder withColumnBorders>
            <TableThead>
              {table.getHeaderGroups().map((headerGroup) => (
                <TableTr key={headerGroup.id}>
                  {headerGroup.headers.map((header) => {
                    const canSort = header.column.getCanSort();
                    const direction = header.column.getIsSorted();
                    return (
                      <TableTh key={header.id} onClick={canSort ? header.column.getToggleSortingHandler() : undefined}>
                        <Group gap={4} wrap="nowrap">
                          {header.isPlaceholder
                            ? null
                            : flexRender(header.column.columnDef.header, header.getContext())}
                          {canSort && direction === "asc" ? <IconArrowUp size={12} stroke={2} /> : null}
                          {canSort && direction === "desc" ? <IconArrowDown size={12} stroke={2} /> : null}
                        </Group>
                      </TableTh>
                    );
                  })}
                </TableTr>
              ))}
            </TableThead>
            <TableTbody>
              {table.getRowModel().rows.length === 0 ? (
                <TableTr>
                  <TableTd colSpan={columns.length}>
                    <Stack align="center" justify="center" gap="md" py="xl">
                      <ThemeIcon size={60} radius="md" variant="light"><IconTableOff size={32} stroke={1.5} /></ThemeIcon>
                      <Text size="lg" fw={500}>No results found</Text>
                      <Text size="sm" c="dimmed">Try adjusting your filters</Text>
                      {onClearFilters ? (
                        <Button variant="outline" onClick={onClearFilters}>Clear filters</Button>
                      ) : null}
                    </Stack>
                  </TableTd>
                </TableTr>
              ) : (
                table.getRowModel().rows.map((row) => (
                  <TableTr key={row.id}>
                    {row.getVisibleCells().map((cell) => (
                      <TableTd
                        key={cell.id}
                        onClick={onRowClick && cell.column.id !== "actions" ? () => onRowClick(row.original) : undefined}
                      >
                        {flexRender(cell.column.columnDef.cell, cell.getContext())}
                      </TableTd>
                    ))}
                  </TableTr>
                ))
              )}
            </TableTbody>
          </Table>
        </ScrollArea>
      </Card>

      {totalRecords > 0 ? (
        <Group justify="space-between">
          <Text size="sm" c="dimmed">Showing {startRecord} to {endRecord} of {totalRecords} records</Text>
          <Group gap="xl">
            {onPageSizeChange ? (
              <Group gap="xs">
                <Text size="sm" fw={500}>Rows per page</Text>
                <Select
                  value={String(pageSize)}
                  onChange={(value) => {
                    if (value) onPageSizeChange(Number(value));
                  }}
                  data={PAGE_SIZE_OPTIONS.map(String)} w={80} size="sm"
                />
              </Group>
            ) : null}
            <Pagination value={page} onChange={onPageChange} total={totalPages} withEdges />
          </Group>
        </Group>
      ) : null}
    </Stack>
  );
};
```

## Notes

- `DataTableSkeleton` mirrors the shell (column count, footer blocks), so the
  page does not shift when data arrives.
- The shell never fetches, orders server-side, or mutates. It renders what the
  view hands it.
- Row click skips the actions column; interactive cells stop propagation in
  their own handlers (`examples/DATA-TABLE-INTERACTIVE-CELLS.MD`).
- Grid mode is the same rows through a `renderCard` prop inside a
  `SimpleGrid cols={{ base: 1, sm: 2, lg: 3, xl: 4 }}` - no second data source.
