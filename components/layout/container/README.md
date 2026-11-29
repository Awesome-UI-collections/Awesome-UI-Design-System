---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/container
license: MIT
---

# Container

Chakra UI's `Container`: a `div` that constrains content width and adds horizontal padding, styled by the `container` recipe from the Chakra theme.

Files copied unchanged from upstream: `container.tsx`, `index.ts`. The upstream directory has no tests or stories, so nothing was left out.

## Dependencies

- `@chakra-ui/react` v3 (the relative `../../styled-system` import lives inside that package)
- `react`

## Usage

```tsx
import { Container } from "@chakra-ui/react"

export const Example = () => (
  <Container maxW="2xl">
    Page content
  </Container>
)
```

`ContainerPropsProvider` sets default props for every `Container` below it.
