---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/icon
license: MIT
---

# Icon

Renders an `svg` element styled by Chakra's `icon` recipe. Use it to wrap icons from any library with `asChild`, or build your own icon components with `createIcon`.

Files copied unchanged from Chakra UI at the pinned commit: `icon.tsx`, `create-icon.tsx` and `index.ts`. Nothing was left out (the upstream folder has no tests or stories).

## Dependencies

- `react`
- Chakra UI internals imported by relative path: `../../styled-system` and `../../utils`. Outside the Chakra source tree, install `@chakra-ui/react` and fix those imports, or import from `@chakra-ui/react` directly.

## Exports

- `Icon`: takes all `HTMLChakraProps<"svg">` and the `icon` recipe props. Sets `focusable={false}` and `aria-hidden="true"`.
- `IconPropsProvider`: provides default `IconProps` to icons below it.
- `createIcon(options)`: options are `viewBox` (default `"0 0 24 24"`), `path`, `d`, `displayName` and `defaultProps`.

## Usage

```tsx
import { Icon, createIcon } from "@chakra-ui/react"
import { HiHeart } from "react-icons/hi"

export const Demo = () => (
  <Icon size="lg" color="pink.700">
    <HiHeart />
  </Icon>
)

export const HeartIcon = createIcon({
  displayName: "HeartIcon",
  path: (
    <path
      fill="currentColor"
      d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
    />
  ),
})
```
