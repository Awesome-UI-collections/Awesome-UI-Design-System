---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/ActionIcon
license: MIT
---

# Action icon

Mantine's `ActionIcon`: an icon-only button with Mantine's colours, sizes, variants and a loading state. `ActionIcon.Group` joins several icons into one group, and `ActionIcon.GroupSection` adds a non-button section to a group.

Copied unchanged from upstream at the pinned commit, including the `ActionIconGroup/` and `ActionIconGroupSection/` sub-folders. Left out: `ActionIcon.story.tsx`, `ActionIcon.test.tsx`, `ActionIconGroup/ActionIconGroup.test.tsx` and `ActionIconGroupSection/ActionIconGroupSection.test.tsx`.

## Dependencies

- `react`
- `@mantine/core` internals: the files import from relative paths inside `@mantine/core` (`../../core`, `Loader`, `UnstyledButton` and others), so they build only inside the Mantine source tree. In an app, import `ActionIcon` from `@mantine/core` instead.

## Usage

Pass an `aria-label`, since the button has no text.

```tsx
import { ActionIcon } from '@mantine/core';

function Demo() {
  return (
    <ActionIcon.Group>
      <ActionIcon variant="filled" color="blue" size="lg" aria-label="Settings">
        ⚙
      </ActionIcon>
      <ActionIcon variant="default" size="lg" loading aria-label="Refresh">
        ↻
      </ActionIcon>
    </ActionIcon.Group>
  );
}
```

Props from the upstream `ActionIconProps` include `loading`, `loaderProps`, `size`, `color`, `radius`, `gradient`, `disabled`, `autoContrast` and `children`, plus `variant`.
