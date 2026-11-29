---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/Mark
license: MIT
---

# Mark

Highlights part of a text with a `<mark>` element. Copied unchanged from Mantine at commit `49e2bcb`.

Files: `Mark.tsx`, `Mark.module.css`, `get-mark-color.ts`, `index.ts`. Left out: `Mark.story.tsx`, `Mark.test.tsx`, `get-mark-color.test.ts`.

## Dependencies

- `react`
- Mantine core internals imported from `../../core` (`Box`, `factory`, `useProps`, `useStyles`, `createVarsResolver`). Use it inside a Mantine source tree, or install `@mantine/core` and import `Mark` from there.

## Usage

```tsx
import { Mark, Text } from '@mantine/core';

function Demo() {
  return (
    <Text>
      Highlight <Mark>this chunk</Mark> of the text
    </Text>
  );
}
```

`color` takes a key of `theme.colors` or any CSS color. Default: `yellow`.
