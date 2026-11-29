---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/AngleSlider
license: MIT
---

# AngleSlider

Mantine's AngleSlider picks an angle (0–360) by dragging a thumb around a circle. It supports a value label, marks, snapping to marks, and controlled or uncontrolled use.

Copied unchanged: `AngleSlider.tsx`, `AngleSlider.module.css`, `index.ts`. Left out: `AngleSlider.story.tsx` and `AngleSlider.test.tsx`.

## Dependencies

- `@mantine/core` (the file imports Mantine's `core` internals by relative path, so use it inside the Mantine source tree or import the published component)
- `@mantine/hooks` (`useRadialMove`, `useUncontrolled`, `useMergedRef`, `normalizeRadialValue`)
- `react`

## Usage

```tsx
import { useState } from 'react';
import { AngleSlider } from '@mantine/core';

export function Demo() {
  const [value, setValue] = useState(180);
  return (
    <AngleSlider
      value={value}
      onChange={setValue}
      step={5}
      marks={[{ value: 0 }, { value: 90 }, { value: 180 }, { value: 270 }]}
      formatLabel={(v) => `${v}°`}
    />
  );
}
```

Props from the source include `value`, `defaultValue`, `onChange`, `onChangeEnd`, `onScrubStart`, `onScrubEnd`, `step` (default 1), `withLabel` (default true), `marks`, `restrictToMarks`, `size`, `thumbSize`, `formatLabel`, `disabled`, `name` and `hiddenInputProps`.
