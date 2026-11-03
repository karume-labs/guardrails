# Data Table Columns Example

A per-feature column factory. Cells are presentational, take handlers as props,
and may be interactive controls. The toggle cell is
`examples/DATA-TABLE-INTERACTIVE-CELLS.MD`; row actions are
`examples/DATA-TABLE-ROW-ACTIONS.MD`.

```tsx
// features/admin/components/ProductsColumns.tsx
"use client";

import { Anchor, MenuDivider, MenuItem, Stack, Text } from "@mantine/core";
import { IconEdit, IconExternalLink, IconEye, IconTrash } from "@tabler/icons-react";
import type { ColumnDef } from "@tanstack/react-table";
import type { AdminProduct } from "@/features/admin/types";
import { StatusToggleButton } from "@/shared/components/table/StatusToggleButton";
import {
  ConfirmMenuItem,
  TableRowActions,
} from "@/shared/components/table/TableRowActions";
import { RelativeTime } from "@/shared/components/ui/RelativeTime";

interface ProductColumnsOptions {
  isToggling: boolean;
  onView: (product: AdminProduct) => void;
  onEdit: (product: AdminProduct) => void;
  onDelete: (product: AdminProduct) => void;
  onToggleActive: (product: AdminProduct) => void;
}

export const buildProductColumns = ({
  isToggling,
  onView,
  onEdit,
  onDelete,
  onToggleActive,
}: ProductColumnsOptions): ColumnDef<AdminProduct, unknown>[] => [
  {
    id: "product",
    accessorKey: "name",
    header: "Product",
    cell: ({ row }) => (
      <Stack gap={2}>
        <Anchor href={`/admin/products/${row.original.slug}`} fw={600}>
          {row.original.name}
        </Anchor>
        <Text size="xs" c="dimmed">{row.original.sku}</Text>
      </Stack>
    ),
  },
  {
    id: "price",
    header: "Price",
    cell: ({ row }) => (
      <Text fw={600} ta="right">${row.original.price.toFixed(2)}</Text>
    ),
  },
  {
    id: "stock",
    header: "Stock",
    cell: ({ row }) => (
      <Stack gap={2}>
        <Text size="sm" fw={600}>{row.original.stock} in stock</Text>
        <Text size="xs" c="dimmed">{row.original.variantCount} variants</Text>
      </Stack>
    ),
  },
  {
    accessorKey: "isActive",
    header: "Status",
    cell: ({ row }) => (
      <StatusToggleButton
        active={row.original.isActive}
        pending={isToggling}
        onToggle={() => onToggleActive(row.original)}
      />
    ),
  },
  {
    accessorKey: "updatedAt",
    header: "Updated",
    cell: ({ row }) => <RelativeTime value={row.original.updatedAt} />,
  },
  {
    id: "actions",
    header: "",
    enableSorting: false,
    cell: ({ row }) => {
      const product = row.original;
      return (
        <TableRowActions
          primary={[
            {
              label: "View product",
              icon: <IconEye size={15} />,
              onClick: () => onView(product),
            },
            {
              label: "Edit product",
              icon: <IconEdit size={15} />,
              onClick: () => onEdit(product),
            },
          ]}
        >
          <MenuItem leftSection={<IconEye size={14} />} onClick={() => onView(product)}>
            View
          </MenuItem>
          <MenuItem
            component="a"
            href={`/products/${product.slug}`}
            target="_blank"
            rel="noopener noreferrer"
            leftSection={<IconExternalLink size={14} />}
          >
            Open storefront
          </MenuItem>
          <MenuItem leftSection={<IconEdit size={14} />} onClick={() => onEdit(product)}>
            Edit
          </MenuItem>
          <MenuDivider />
          <ConfirmMenuItem
            title="Delete product"
            confirmLabel="Delete product"
            description={`${product.name} and all of its variants will be removed permanently.`}
            icon={<IconTrash size={14} />}
            onConfirm={() => onDelete(product)}
          >
            Delete
          </ConfirmMenuItem>
        </TableRowActions>
      );
    },
  },
];
```

## Notes

- Column order reads like a sentence: identity, money, stock, status, updated,
  actions last.
- The identity cell is an `Anchor`, so keyboard users and middle-click work even
  though the row is also clickable.
- `isToggling` is per row in practice (`togglingSlug === product.slug`); one
  global flag would spin every toggle.
- Menu order mirrors the inline actions, then adds secondary ones, then a
  `MenuDivider` before the destructive item.
- The actions column has an empty header and never sorts.
