---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/FocusTrap
license: MIT
---

# Focus trap

Mantine's `FocusTrap`: keeps keyboard focus inside its child element while active, as used by modals and drawers. `FocusTrap.InitialFocus` renders a visually hidden element that receives focus first.

Files are copied unchanged from upstream. Left out: `FocusTrap.story.tsx`.

## Dependencies

- `react`
- `@mantine/hooks` (`useFocusTrap`, `useMergedRef`)
- Mantine core internals imported by relative path (`../../core`, `../VisuallyHidden`). Use it through `@mantine/core` or fix those paths.

## Usage

```tsx
import { FocusTrap } from '@mantine/core';

function Demo({ opened }: { opened: boolean }) {
  return (
    <FocusTrap active={opened}>
      <div>
        <FocusTrap.InitialFocus />
        <input />
        <button>Save</button>
      </div>
    </FocusTrap>
  );
}
```

Props: `children` (one element that accepts a ref), `active` (default `true`), `refProp` (default `'ref'`), `innerRef`.
