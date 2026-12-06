---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/bleed
license: MIT
---

# Bleed

Chakra UI's `Bleed`: a `div` with negative margins, so its content extends past the padding of its parent. Values can be spacing tokens or CSS units.

Copied unchanged from upstream at the pinned commit. The upstream folder has no tests or stories, so nothing was left out.

## Dependencies

- `react`
- Chakra UI internals: `bleed.tsx` imports from `../../styled-system` and `../../utils`, paths inside `@chakra-ui/react`. In an app, import `Bleed` from `@chakra-ui/react` instead.

## Usage

```tsx
import { Bleed, Box } from '@chakra-ui/react';

function Demo() {
  return (
    <Box padding="8">
      <Bleed inline="8">Full-width content</Bleed>
    </Box>
  );
}
```

Props: `inline`, `block`, `inlineStart`, `inlineEnd`, `blockStart`, `blockEnd`, plus the usual Chakra `div` props.
