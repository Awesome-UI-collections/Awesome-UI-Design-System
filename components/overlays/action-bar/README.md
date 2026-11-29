---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/ActionBar
license: MIT
---

# Action bar

Mantine's `ActionBar`: a floating bar, rendered in a portal near the bottom of the viewport, that shows actions while it is `opened`. It has `ActionBar.Divider` and `ActionBar.CloseButton` sub-components.

Copied unchanged from upstream at the pinned commit. Left out: `ActionBar.story.tsx` and `ActionBar.test.tsx`.

## Dependencies

- `react`
- `@mantine/core` internals: the files import from relative paths inside `@mantine/core` (`../../core` and sibling components), so they build only inside the Mantine source tree. In an app, import `ActionBar` from `@mantine/core` instead.

## Usage

```tsx
import { useState } from 'react';
import { ActionBar, Button } from '@mantine/core';

function Demo() {
  const [opened, setOpened] = useState(true);
  return (
    <ActionBar opened={opened} onClose={() => setOpened(false)}>
      <Button>Archive</Button>
      <ActionBar.Divider />
      <ActionBar.CloseButton />
    </ActionBar>
  );
}
```

Props from the upstream `ActionBarProps` include `opened`, `onClose`, `transitionProps`, `shadow`, `radius`, `closeOnEscape`, `keepMounted` and `children`.
