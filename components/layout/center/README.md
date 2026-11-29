---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/center
license: MIT
---

# Center

Chakra UI's Center centers its child horizontally and vertically with `display: flex`. The `inline` variant switches it to `inline-flex`.

Copied unchanged: `center.tsx` and `index.ts` (the whole upstream folder).

## Dependencies

- `@chakra-ui/react` (imports `chakra` and `HTMLChakraProps` from Chakra's `styled-system`)
- `react`

## Usage

```tsx
import { Center } from "@chakra-ui/react"

export const Example = () => (
  <Center bg="tomato" h="100px" color="white">
    This is the Center
  </Center>
)

// inline-flex
export const InlineExample = () => <Center inline>Inline center</Center>
```
