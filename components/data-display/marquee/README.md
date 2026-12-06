---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/Marquee
license: MIT
---

# Marquee

Scrolls its children in a continuous loop, horizontally or vertically. Copied unchanged from Mantine at commit `49e2bcb`.

Files: `Marquee.tsx`, `Marquee.module.css`, `index.ts`. Left out: `Marquee.story.tsx`, `Marquee.test.tsx`.

## Dependencies

- `react`
- Mantine core internals imported from `../../core`. Use it inside a Mantine source tree, or install `@mantine/core` and import `Marquee` from there.

## Usage

```tsx
import { Marquee } from '@mantine/core';

function Demo() {
  return (
    <Marquee pauseOnHover gap="lg">
      <span>First</span>
      <span>Second</span>
      <span>Third</span>
    </Marquee>
  );
}
```

Props: `reverse`, `pauseOnHover`, `orientation` (`'horizontal' | 'vertical'`), `repeat` (default 4), `duration` in ms (default 100000), `gap` (default `'md'`), `fadeEdges` (default true), `fadeEdgeColor`, `fadeEdgeSize` (default `'5%'`).
