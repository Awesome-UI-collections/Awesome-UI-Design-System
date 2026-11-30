---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/floating-panel
license: MIT
---

# Floating Panel

A draggable, resizable panel that floats above the page, from Chakra UI v3. It wraps the Ark UI `FloatingPanel` parts with Chakra's slot recipe styling.

Files copied unchanged: `floating-panel.tsx`, `index.ts`, `namespace.ts`. Upstream has no tests or stories in this folder, so nothing was left out.

## Dependencies

- `@chakra-ui/react` (the files import `../../styled-system` and `../for` from inside the Chakra package)
- `@ark-ui/react`
- `react`

## Usage

```tsx
import { FloatingPanel, Portal } from "@chakra-ui/react"

export const Demo = () => (
  <FloatingPanel.Root>
    <FloatingPanel.Trigger>Open panel</FloatingPanel.Trigger>
    <Portal>
      <FloatingPanel.Positioner>
        <FloatingPanel.Content>
          <FloatingPanel.DragTrigger>
            <FloatingPanel.Header>
              <FloatingPanel.Title>Panel</FloatingPanel.Title>
              <FloatingPanel.Control>
                <FloatingPanel.CloseTrigger>Close</FloatingPanel.CloseTrigger>
              </FloatingPanel.Control>
            </FloatingPanel.Header>
          </FloatingPanel.DragTrigger>
          <FloatingPanel.Body>Content</FloatingPanel.Body>
          <FloatingPanel.ResizeTriggers />
        </FloatingPanel.Content>
      </FloatingPanel.Positioner>
    </Portal>
  </FloatingPanel.Root>
)
```

`FloatingPanel.ResizeTriggers` renders one `ResizeTrigger` per axis; pass `axes` to limit which edges and corners can resize.
