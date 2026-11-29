---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/circle
license: MIT
---

# Circle

Chakra UI's `Circle`: a `Square` with `borderRadius="9999px"`, for centring an icon or avatar inside a round box of a given size.

Copied unchanged: `index.tsx` (the upstream folder has no other files, so nothing was left out).

## Dependencies

- React (`forwardRef`)
- Chakra UI's `Square` component, imported from `../square`. The path only resolves inside the Chakra UI source tree; in your own app, import from `@chakra-ui/react`.

## Props

`CircleProps` is `SquareProps`: `size` plus the usual Chakra style props.

## Usage

```tsx
import { Circle } from "@chakra-ui/react"

const Demo = () => (
  <Circle size="10" bg="blue.700" color="white">
    A
  </Circle>
)
```
