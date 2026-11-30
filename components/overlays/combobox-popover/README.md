---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/ComboboxPopover
license: MIT
---

# Combobox popover

Mantine's `ComboboxPopover`: a dropdown list of options (optionally searchable, single or multiple selection) attached to any target element through `ComboboxPopover.Target`.

Files copied unchanged from upstream: `ComboboxPopover.tsx`, `ComboboxPopover.types.ts`, `ComboboxPopoverTarget.tsx`, `index.ts`. Left out: `ComboboxPopover.story.tsx` (Storybook story) and `ComboboxPopover.test.tsx` (tests).

## Dependencies

- `@mantine/core` and `@mantine/hooks` (the relative imports such as `../../core` and `../Combobox` live inside `@mantine/core`)
- `react`, `react-dom`

## Usage

```tsx
import { useState } from 'react';
import { Button, ComboboxPopover } from '@mantine/core';

export function Demo() {
  const [value, setValue] = useState<string | null>(null);

  return (
    <ComboboxPopover
      data={['React', 'Angular', 'Vue', 'Svelte']}
      value={value}
      onChange={setValue}
      searchable
      nothingFoundMessage="Nothing found"
    >
      <ComboboxPopover.Target>
        <Button>{value ?? 'Pick a framework'}</Button>
      </ComboboxPopover.Target>
    </ComboboxPopover>
  );
}
```

Set `multiple` to select several values; `value` and `onChange` then use an array.
