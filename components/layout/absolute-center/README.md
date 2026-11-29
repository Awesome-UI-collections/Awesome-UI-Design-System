---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/absolute-center
license: MIT
---

# Absolute center

Chakra UI's `AbsoluteCenter`: a `div` that centers itself inside its parent with `position: absolute`. The `axis` prop picks `"horizontal"`, `"vertical"` or `"both"` (default `"both"`), and it handles right-to-left layouts.

Copied unchanged from upstream at the pinned commit. The upstream folder has no tests or stories, so nothing was left out.

## Dependencies

- `react`
- Chakra UI's styled system: `absolute-center.tsx` imports `chakra` and `HTMLChakraProps` from `../../styled-system`, a path inside `@chakra-ui/react`. In an app, import `AbsoluteCenter` from `@chakra-ui/react` instead.

## Usage

The parent needs `position="relative"`.

```tsx
import { AbsoluteCenter, Box } from '@chakra-ui/react';

function Demo() {
  return (
    <Box position="relative" h="100px">
      <AbsoluteCenter axis="both">Centered</AbsoluteCenter>
    </Box>
  );
}
```
