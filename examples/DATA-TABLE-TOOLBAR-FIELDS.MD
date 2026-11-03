# Data Table Toolbar Fields Example

The field components the toolbar grid accepts. Each is a flat named export with
the same `description` helper row, so fields stay aligned whether or not they
carry help text. The shell is `examples/DATA-TABLE-TOOLBAR.MD`; wiring is
`examples/DATA-TABLE-VIEW.MD`.

```tsx
// shared/components/table/DataToolbarFields.tsx
"use client";

import { MultiSelect, Select, Stack, Text } from "@mantine/core";
import { DatePickerInput } from "@mantine/dates";
import { IconCalendar } from "@tabler/icons-react";
import type { ReactNode } from "react";

export interface DataToolbarOption {
  value: string;
  label: string;
}

interface FilterFieldProps {
  description?: string;
  children: ReactNode;
}

const FilterField = ({ description, children }: FilterFieldProps) => (
  <Stack gap={6}>
    {children}
    {description ? (
      <Text size="xs" c="dimmed">
        {description}
      </Text>
    ) : null}
  </Stack>
);

const toParam = (date: Date | null) =>
  date ? date.toISOString().slice(0, 10) : null;

const fromParam = (value: string | null) => (value ? new Date(value) : null);

interface DataToolbarDateRangeProps {
  from: string | null;
  to: string | null;
  onChange: (from: string | null, to: string | null) => void;
  placeholder?: string;
  description?: string;
}

export const DataToolbarDateRange = ({
  from,
  to,
  onChange,
  placeholder = "Filter by date range",
  description,
}: DataToolbarDateRangeProps) => (
  <FilterField description={description}>
    <DatePickerInput
      type="range"
      placeholder={placeholder}
      leftSection={<IconCalendar size={16} />}
      value={[fromParam(from), fromParam(to)]}
      onChange={([start, end]) => onChange(toParam(start), toParam(end))}
      clearable
      w="100%"
    />
  </FilterField>
);

interface DataToolbarSelectProps {
  placeholder: string;
  data: DataToolbarOption[];
  value: string | null;
  onChange: (value: string | null) => void;
  description?: string;
}

export const DataToolbarSelect = ({
  placeholder,
  data,
  value,
  onChange,
  description,
}: DataToolbarSelectProps) => (
  <FilterField description={description}>
    <Select
      placeholder={placeholder}
      data={data}
      value={value}
      onChange={onChange}
      searchable
      clearable
      w="100%"
    />
  </FilterField>
);

interface DataToolbarMultiSelectProps {
  placeholder: string;
  data: DataToolbarOption[];
  value: string[];
  onChange: (value: string[]) => void;
  searchable?: boolean;
  description?: string;
}

export const DataToolbarMultiSelect = ({
  placeholder,
  data,
  value,
  onChange,
  searchable = false,
  description,
}: DataToolbarMultiSelectProps) => (
  <FilterField description={description}>
    <MultiSelect
      placeholder={placeholder}
      data={data}
      value={value}
      onChange={onChange}
      searchable={searchable}
      clearable
      w="100%"
    />
  </FilterField>
);
```

## Notes

- `DatePickerInput` requires `@mantine/dates`; keep every conversion in
  `toParam`/`fromParam` so the URL format never drifts.
- All fields are `w="100%"` so the two-column grid stays even.
- A `description` explains non-obvious filters ("Only contacts who signed up
  with this coupon"); obvious filters omit it.
- Search is not a field here: it is the toolbar's full-width `search` slot.
- These components are controlled only; debounce and page resets belong to the
  state hook.
