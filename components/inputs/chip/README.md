---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/Chip
license: MIT
---

# Chip

A compact checkbox or radio styled as a pill. `Chip.Group` manages the value of several chips, as single choice or, with `multiple`, as a list.

Copied unchanged from `@mantine/core` at commit `49e2bcb`: `Chip.tsx`, `Chip.module.css`, `index.ts` and `ChipGroup/ChipGroup.tsx`. Left out: `Chip.story.tsx`, `Chip.test.tsx` and `ChipGroup/ChipGroup.test.tsx`.

## Dependencies

- `react`
- `@mantine/hooks` (`useId`, `useUncontrolled`)
- Mantine core internals, imported by relative path: `../../core` and `../Checkbox` (`CheckIcon`). Outside the Mantine source tree, install `@mantine/core` and import `Chip` from it, or fix those paths.

## Usage

```tsx
import { Chip } from '@mantine/core';

function Demo() {
  return (
    <>
      <Chip defaultChecked color="blue" variant="light">
        Awesome chip
      </Chip>

      <Chip.Group multiple defaultValue={['react']} onChange={(value) => console.log(value)}>
        <Chip value="react">React</Chip>
        <Chip value="vue">Vue</Chip>
      </Chip.Group>
    </>
  );
}
```

Main props: `checked`, `defaultChecked`, `onChange`, `type` (`'checkbox' | 'radio'`), `variant` (`'outline' | 'filled' | 'light'`), `color`, `size`, `radius`, `icon`, `autoContrast`. `Chip.Group` takes `multiple`, `value`, `defaultValue` and `onChange`.
