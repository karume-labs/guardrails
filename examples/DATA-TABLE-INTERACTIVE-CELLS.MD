# Data Table Interactive Cells Example

Some columns are controls, not text: a status toggle, an approve action, a copy
button, a link. They stay inside the column factory, receive their handler as a
prop, and must stop propagation so the row click does not fire.

## 1. Status toggle cell

```tsx
// shared/components/table/StatusToggleButton.tsx
"use client";

import { Button, Tooltip } from "@mantine/core";

interface StatusToggleButtonProps {
  active: boolean;
  pending?: boolean;
  onToggle: () => void;
}

/**
 * A cell that performs an action. Stopping propagation is mandatory: the row
 * is clickable, and the toggle must not also navigate.
 */
export const StatusToggleButton = ({
  active,
  pending = false,
  onToggle,
}: StatusToggleButtonProps) => (
  <Tooltip label={active ? "Deactivate" : "Activate"} withArrow>
    <Button
      size="compact-sm"
      variant="outline"
      color={active ? "teal" : "gray"}
      loading={pending}
      onClick={(event) => {
        event.stopPropagation();
        onToggle();
      }}
    >
      {active ? "Active" : "Inactive"}
    </Button>
  </Tooltip>
);
```

## 2. Wiring the cell in a column

```tsx
{
  accessorKey: "isActive",
  header: "Status",
  cell: ({ row }) => (
    <StatusToggleButton
      active={row.original.isActive}
      pending={togglingId === row.original.id}
      onToggle={() => onToggleActive(row.original)}
    />
  ),
}
```

## 3. Other interactive cells

```tsx
import { Anchor, Button, CopyButton } from "@mantine/core";

// A badge that opens the related record.
{
  id: "category",
  header: "Category",
  cell: ({ row }) => (
    <Anchor
      href={`/admin/categories/${row.original.categorySlug}`}
      onClick={(event) => event.stopPropagation()}
    >
      {row.original.categoryName}
    </Anchor>
  ),
}

// A copy control for short ids.
{
  id: "reference",
  header: "Reference",
  cell: ({ row }) => (
    <CopyButton value={row.original.reference}>
      {({ copied, copy }) => (
        <Button
          size="compact-xs"
          variant="subtle"
          onClick={(event) => {
            event.stopPropagation();
            copy();
          }}
        >
          {copied ? "Copied" : row.original.reference}
        </Button>
      )}
    </CopyButton>
  ),
}
```

## Rules

- Stop propagation in every interactive cell, including anchors and menus.
- Expose the action through a tooltip **and** `aria-label`; icon-only cells are
  unreadable to screen readers without one.
- Show pending state (`loading`, `disabled`) so a fast double-click cannot fire
  the mutation twice.
- Keep the cell's handler in the view and pass it into the factory; never call
  a query or mutation hook from a column definition.
- Prefer a button cell when the action is the main reason to read the column;
  otherwise keep the cell as text and put the action in the row menu.
