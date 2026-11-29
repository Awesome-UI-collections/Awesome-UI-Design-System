---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/for
license: MIT
---

# For

Chakra UI's `For` renders a list by calling `children` for each item in `each`, and shows `fallback` when the array is empty.

Files copied unchanged: `for.tsx`, `index.ts`. The folder has no tests or stories upstream.

## Dependencies

- `@chakra-ui/react` (imports the `Dict` type from `../../utils`)
- `react`

## Props

- `each`: the array to iterate over
- `fallback`: content to render when the array is empty
- `children`: `(item, index) => ReactNode`

## Usage

```tsx
import { For } from "@chakra-ui/react"

export const Demo = () => (
  <For each={["One", "Two", "Three"]} fallback={<p>No items</p>}>
    {(item, index) => <p key={index}>{item}</p>}
  </For>
)
```
