---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/box
license: MIT
---

# Box

Box is the most basic Chakra UI component. It is `chakra("div")`: a `div` that accepts Chakra style props, and the base that other Chakra components build on.

The upstream folder holds only `index.ts`, copied here unchanged.

## Dependencies

- `@chakra-ui/react` (the file imports `chakra` and `HTMLChakraProps` from Chakra's `styled-system`)
- `react`

## Usage

```tsx
import { Box } from "@chakra-ui/react"

export const Example = () => (
  <Box bg="tomato" w="100%" p="4" color="white">
    This is the Box
  </Box>
)
```
