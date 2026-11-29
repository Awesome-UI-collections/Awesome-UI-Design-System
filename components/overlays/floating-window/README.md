---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/FloatingWindow
license: MIT
---

# Floating window

Mantine's `FloatingWindow`: a draggable window rendered in a portal, with an optional `FloatingWindow.ResizeHandle` for resizing.

Files are copied unchanged from upstream. Left out: `FloatingWindow.story.tsx` and `FloatingWindow.test.tsx`.

## Dependencies

- `react`
- `@mantine/hooks` (`useFloatingWindow`, `useMergedRef`)
- Mantine core internals imported by relative path (`../../core`, `../Paper`, `../Portal`). Use it through `@mantine/core` or fix those paths.

## Usage

```tsx
import { FloatingWindow } from '@mantine/core';

function Demo() {
  return (
    <FloatingWindow withinPortal zIndex={400} onSizeChange={(size) => console.log(size)}>
      Drag me
      <FloatingWindow.ResizeHandle />
    </FloatingWindow>
  );
}
```

Props defined here: `setPositionRef`, `withinPortal` (default `true`), `portalProps`, `zIndex` (default 400), `dimensions`, `onSizeChange`, `onResizeStart`, `onResizeEnd`, plus the options of `useFloatingWindow` from `@mantine/hooks` and Paper props.
