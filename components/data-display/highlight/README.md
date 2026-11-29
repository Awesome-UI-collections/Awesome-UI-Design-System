---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/Highlight
license: MIT
---

# Highlight

Mantine's `Highlight` renders a string with chosen substrings wrapped in `Mark`. It accepts all `Text` props.

Copied unchanged: `Highlight.tsx`, `index.ts`, `highlighter/highlighter.ts`. Left out: `Highlight.story.tsx`, `Highlight.test.tsx` and `highlighter/highlighter.test.ts`.

## Dependencies

- `@mantine/core` (imports `../../core`, `../Mark` and `../Text` from inside the package)
- `react`

## Props

- `highlight` (required): a string, an array of strings, or an array of `{ text, color }` terms
- `children` (required): the string to search
- `color`: default highlight background
- `highlightStyles`: styles object or `(theme) => styles` for highlighted parts
- `wholeWord`: match whole words only (default `false`)
- `caseInsensitive`: default `true`
- `accentInsensitive`: default `true`

## Usage

```tsx
import { Highlight } from '@mantine/core';

function Demo() {
  return (
    <Highlight highlight={['this', 'that']} color="yellow">
      Highlight this and also that
    </Highlight>
  );
}
```
