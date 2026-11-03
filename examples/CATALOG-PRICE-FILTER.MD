# Catalog Price Filter Example

The price block of the catalog filter panel: a range slider, two number inputs,
and preset chips, all writing the same `price` param. Helpers are shared with
`examples/CATALOG-FILTER-STATE.MD`.

## 1. Helpers

```ts
// features/catalog/utils/price-filter.ts
export interface PriceChip {
  label: string;
  min: number;
  max: number;
}

export interface PriceBounds {
  min: number;
  max: number;
}

export const parsePrice = (value: string, bounds: PriceBounds): PriceBounds => {
  if (!value) return bounds;
  const [min, max] = value.split("-").map(Number);
  return {
    min: Number.isFinite(min) ? min : bounds.min,
    max: Number.isFinite(max) ? max : bounds.max,
  };
};

export const buildPriceChips = (bounds: PriceBounds): PriceChip[] => {
  const span = bounds.max - bounds.min;
  if (span <= 0) return [];
  const step = Math.ceil(span / 4 / 10) * 10;
  return [0, 1, 2, 3].map((index) => {
    const min = bounds.min + step * index;
    const max = index === 3 ? bounds.max : bounds.min + step * (index + 1);
    return { min, max, label: `$${Math.round(min)} - $${Math.round(max)}` };
  });
};
```

## 2. Component

```tsx
// features/catalog/components/CatalogPriceFilter.tsx
"use client";

import {
  Chip, Group, NumberInput, RangeSlider, Stack, Text,
} from "@mantine/core";
import type { PriceBounds, PriceChip } from "@/features/catalog/utils/price-filter";

interface CatalogPriceFilterProps {
  bounds: PriceBounds;
  min: number;
  max: number;
  chips: PriceChip[];
  onChange: (min: number, max: number) => void;
}

export const CatalogPriceFilter = ({
  bounds,
  min,
  max,
  chips,
  onChange,
}: CatalogPriceFilterProps) => (
  <Stack gap="xs">
    <Text size="xs" fw={700} tt="uppercase" lts="0.08em">
      Price
    </Text>
    <RangeSlider
      min={bounds.min}
      max={bounds.max}
      value={[min, max]}
      onChangeEnd={([nextMin, nextMax]) => onChange(nextMin, nextMax)}
    />
    <Group grow>
      <NumberInput
        aria-label="Minimum price"
        value={min}
        min={bounds.min}
        max={max}
        hideControls
        onChange={(value) => onChange(Number(value), max)}
      />
      <NumberInput
        aria-label="Maximum price"
        value={max}
        min={min}
        max={bounds.max}
        hideControls
        onChange={(value) => onChange(min, Number(value))}
      />
    </Group>
    <Group gap="xs">
      {chips.map((chip) => (
        <Chip
          key={chip.label}
          size="xs"
          checked={min === chip.min && max === chip.max}
          onChange={() =>
            onChange(
              min === chip.min ? bounds.min : chip.min,
              max === chip.max ? bounds.max : chip.max,
            )
          }
        >
          {chip.label}
        </Chip>
      ))}
    </Group>
  </Stack>
);
```

## Notes

- One param holds the range (`price=25-80`); a full-range selection removes it.
- Chips are derived from the catalog bounds, never hardcoded, so a price change
  in the data updates the presets.
- The state hook clamps both bounds and discards invalid values before writing.
- Number inputs are controlled by the param, so typing, dragging, and clicking a
  chip can never disagree.
- The chips are presets, not filters of their own: no extra param, no extra
  request shape.
