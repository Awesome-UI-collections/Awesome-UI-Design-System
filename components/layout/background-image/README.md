---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/BackgroundImage
license: MIT
---

# BackgroundImage

Mantine's `BackgroundImage`: a polymorphic box that shows `src` as a cover background image, with an optional border radius.

Copied unchanged: `BackgroundImage.tsx`, `BackgroundImage.module.css`, `index.ts`. Left out: `BackgroundImage.story.tsx` and `BackgroundImage.test.tsx`.

## Dependencies

- React
- `@mantine/core` internals imported from `../../core` (`Box`, `polymorphicFactory`, `useProps`, `useStyles`, `createVarsResolver`, `getRadius`). The import path only resolves inside the Mantine source tree; in your own app, import from `@mantine/core`.
- CSS modules support for `BackgroundImage.module.css`

## Props

- `src` (required): image URL
- `radius`: key of `theme.radius` or any CSS value; numbers are converted to rem. Default `0`
- Polymorphic `component` prop and the usual Mantine Box and Styles API props (`classNames`, `styles`, `unstyled`, `vars`)

## Usage

```tsx
import { BackgroundImage, Center, Text, Box } from '@mantine/core';

function Demo() {
  return (
    <Box maw={300} mx="auto">
      <BackgroundImage src="https://example.com/image.jpg" radius="sm">
        <Center p="md">
          <Text c="white">BackgroundImage component can be used with any element</Text>
        </Center>
      </BackgroundImage>
    </Box>
  );
}
```
