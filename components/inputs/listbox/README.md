---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/listbox
license: MIT
---

# Listbox

A list of selectable options with keyboard navigation, built on Ark UI's Listbox. Copied unchanged from Chakra UI v3 at commit `f8fb0c1`.

Files: `listbox.tsx`, `namespace.ts`, `index.ts`. The upstream folder has no tests or stories, so nothing was left out.

## Dependencies

- `react`
- `@ark-ui/react` (`@ark-ui/react/listbox`)
- Chakra UI internals imported from `../../styled-system` and `../icons`. Use it inside a Chakra UI source tree, or install `@chakra-ui/react` and import `Listbox` from there.

## Usage

```tsx
import { Listbox, createListCollection } from "@chakra-ui/react"

const frameworks = createListCollection({
  items: [
    { label: "React.js", value: "react" },
    { label: "Vue.js", value: "vue" },
    { label: "Svelte", value: "svelte" },
  ],
})

export const Demo = () => (
  <Listbox.Root collection={frameworks}>
    <Listbox.Label>Select framework</Listbox.Label>
    <Listbox.Content>
      {frameworks.items.map((framework) => (
        <Listbox.Item item={framework} key={framework.value}>
          <Listbox.ItemText>{framework.label}</Listbox.ItemText>
          <Listbox.ItemIndicator />
        </Listbox.Item>
      ))}
    </Listbox.Content>
  </Listbox.Root>
)
```

Parts: `Root`, `RootProvider`, `Label`, `Input`, `Content`, `Item`, `ItemText`, `ItemIndicator`, `ItemGroup`, `ItemGroupLabel`, `ValueText`, `Empty`.
