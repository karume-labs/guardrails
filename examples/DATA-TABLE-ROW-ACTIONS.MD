# Data Table Row Actions Example

Every row shows **three controls**: up to two inline icon actions plus one
overflow menu that lists everything. Usage in a column is
`examples/DATA-TABLE-COLUMNS.MD`.

## 1. Inline actions + overflow menu

```tsx
// shared/components/table/TableRowActions.tsx
"use client";

import { ActionIcon, Group, Menu, MenuDropdown, MenuItem, MenuTarget, Tooltip } from "@mantine/core";
import { openConfirmModal } from "@mantine/modals";
import { IconDotsVertical } from "@tabler/icons-react";
import type { ReactNode } from "react";

export interface TableRowAction {
  label: string;
  icon: ReactNode;
  onClick: () => void;
  disabled?: boolean;
}

interface TableRowActionsProps {
  primary?: TableRowAction[];
  children: ReactNode;
}

export const TableRowActions = ({ primary = [], children }: TableRowActionsProps) => (
  <Group gap={2} wrap="nowrap" justify="flex-end">
    {primary.slice(0, 2).map((action) => (
      <Tooltip key={action.label} label={action.label} withArrow>
        <ActionIcon
          variant="outline"
          size="sm"
          aria-label={action.label}
          disabled={action.disabled}
          onClick={(event) => {
            event.stopPropagation();
            action.onClick();
          }}
        >
          {action.icon}
        </ActionIcon>
      </Tooltip>
    ))}
    <RowActionMenu>{children}</RowActionMenu>
  </Group>
);

export const RowActionMenu = ({ children }: { children: ReactNode }) => (
  <Menu shadow="md" width={200} position="bottom-end" withArrow>
    <MenuTarget>
      <ActionIcon
        variant="outline"
        size="sm"
        aria-label="Open row actions"
        onClick={(event) => event.stopPropagation()}
      >
        <IconDotsVertical size={16} />
      </ActionIcon>
    </MenuTarget>
    <MenuDropdown>{children}</MenuDropdown>
  </Menu>
);
```

## 2. Confirming destructive items

```tsx
interface ConfirmMenuItemProps {
  title: string;
  description: ReactNode;
  confirmLabel: string;
  icon?: ReactNode;
  disabled?: boolean;
  onConfirm: () => void;
  children: ReactNode;
}

export const ConfirmMenuItem = ({
  title,
  description,
  confirmLabel,
  icon,
  disabled = false,
  onConfirm,
  children,
}: ConfirmMenuItemProps) => (
  <MenuItem
    leftSection={icon}
    disabled={disabled}
    onClick={() =>
      openConfirmModal({
        title,
        children: description,
        labels: { confirm: confirmLabel, cancel: "Cancel" },
        confirmProps: { color: "red" },
        onConfirm,
        centered: true,
      })
    }
  >
    {children}
  </MenuItem>
);
```

## 3. Composing a row menu

```tsx
<TableRowActions
  primary={[
    { label: "View invoice", icon: <IconEye size={15} />, onClick: () => onView(invoice) },
    { label: "Refund", icon: <IconCash size={15} />, disabled: refund.isPending, onClick: () => onRefund(invoice) },
  ]}
>
  <MenuItem onClick={() => onView(invoice)}>View</MenuItem>
  <MenuItem component="a" href={invoice.pdfUrl} target="_blank">
    Download PDF
  </MenuItem>
  <MenuItem disabled={refund.isPending} onClick={() => onRefund(invoice)}>
    Refund
  </MenuItem>
  <MenuDivider />
  <ConfirmMenuItem
    title="Void invoice"
    confirmLabel="Void invoice"
    description="The invoice is cancelled for the customer and can no longer be paid."
    icon={<IconBan size={14} />}
    onConfirm={() => onVoid(invoice)}
  >
    Void invoice
  </ConfirmMenuItem>
</TableRowActions>
```

## Notes

- `primary.slice(0, 2)` is the hard cap; a third action belongs in the menu.
- Inline buttons and the kebab both stop propagation, so none of the three
  controls triggers row navigation.
- The menu repeats every inline action, adds the secondary ones, then a
  `MenuDivider`, then destructive items.
- `ConfirmMenuItem` receives a full sentence describing the consequence; the
  confirm button repeats the action label rather than saying "OK".
- If more than one feature confirms, move `openConfirmModal` into a shared
  `useConfirmAction` hook and keep `ConfirmMenuItem` as its wrapper.
