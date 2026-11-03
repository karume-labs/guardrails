# Data Table Toolbar Example

The filter toolbar above an admin table. It owns ordering, view mode, and the
clear action, and lays fields out in a responsive grid. Field components live in
`examples/DATA-TABLE-TOOLBAR-FIELDS.MD`.

```tsx
// shared/components/table/DataToolbar.tsx
"use client";

import {
  ActionIcon, Badge, Button, Card, Divider, Group, Paper, SimpleGrid, Stack,
  Text, Tooltip,
} from "@mantine/core";
import {
  IconArrowDown, IconArrowUp, IconLayoutGrid, IconList, IconX,
} from "@tabler/icons-react";
import type { SortOrder } from "@/shared/hooks/use-data-table-pagination";
import type { ReactNode } from "react";

interface DataToolbarProps {
  search?: ReactNode;
  children: ReactNode;
  onClear?: () => void;
  filtersActive?: boolean;
  activeFilterCount?: number;
  sort?: SortOrder;
  onSortChange?: (sort: SortOrder) => void;
  viewMode?: "table" | "grid";
  onViewModeChange?: (mode: "table" | "grid") => void;
}

export const DataToolbar = ({
  search,
  children,
  onClear,
  filtersActive = false,
  activeFilterCount = 0,
  sort,
  onSortChange,
  viewMode,
  onViewModeChange,
}: DataToolbarProps) => (
  <Card withBorder shadow="sm" p="lg">
    <Stack gap="lg">
      <Group justify="space-between">
        <Stack gap={2}>
          <Group gap="xs">
            <Text fw={500}>Filters</Text>
            {filtersActive && activeFilterCount > 0 ? (
              <Badge size="xs" variant="light">
                {activeFilterCount} active
              </Badge>
            ) : null}
          </Group>
          <Text size="sm" c="dimmed">
            Refine results
          </Text>
        </Stack>

        <Group>
          {onSortChange ? (
            <Paper component={Group} gap="xs" p={4} radius="sm" withBorder>
              <Tooltip label="Newest first">
                <ActionIcon
                  variant={sort === "newest" ? "light" : "subtle"}
                  aria-label="Sort newest first"
                  onClick={() => onSortChange("newest")}
                >
                  <IconArrowDown size={16} />
                </ActionIcon>
              </Tooltip>
              <Tooltip label="Oldest first">
                <ActionIcon
                  variant={sort === "oldest" ? "light" : "subtle"}
                  aria-label="Sort oldest first"
                  onClick={() => onSortChange("oldest")}
                >
                  <IconArrowUp size={16} />
                </ActionIcon>
              </Tooltip>
            </Paper>
          ) : null}

          {onViewModeChange ? (
            <Paper component={Group} gap="xs" p={4} radius="sm" withBorder>
              <ActionIcon
                variant={viewMode === "table" ? "light" : "subtle"}
                aria-label="Table view"
                onClick={() => onViewModeChange("table")}
              >
                <IconList size={16} />
              </ActionIcon>
              <ActionIcon
                variant={viewMode === "grid" ? "light" : "subtle"}
                aria-label="Grid view"
                onClick={() => onViewModeChange("grid")}
              >
                <IconLayoutGrid size={16} />
              </ActionIcon>
            </Paper>
          ) : null}

          {onClear && filtersActive ? (
            <Button
              variant="light"
              leftSection={<IconX size={14} />}
              onClick={onClear}
            >
              Clear all
            </Button>
          ) : null}
        </Group>
      </Group>

      <Divider />

      {search}

      <SimpleGrid cols={{ base: 1, lg: 2 }} spacing="md">
        {children}
      </SimpleGrid>
    </Stack>
  </Card>
);
```

## Notes

- `search` is a slot above the grid, so the search input spans both columns
  without inline `gridColumn` styles.
- Sort and view toggles are `Paper` groups: one `light` (selected) and the rest
  `subtle`.
- The `N active` badge and `Clear all` both depend on `filtersActive`; neither
  renders just because the toolbar rendered.
- The toolbar is presentational: it receives handlers, it never reads URL state
  itself.
- Omit the whole toolbar in a view that has no filters.
