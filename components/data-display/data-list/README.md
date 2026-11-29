---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/data-list
license: MIT
---

# Data list

Chakra UI's `DataList`: a `<dl>`-based list of label/value pairs, styled by the `dataList` slot recipe from the Chakra theme.

Parts: `DataList.Root`, `DataList.Item`, `DataList.ItemLabel`, `DataList.ItemValue`, plus `DataList.PropsProvider`.

Files copied unchanged from upstream: `data-list.ts`, `index.ts`, `namespace.ts`. The upstream directory has no tests or stories, so nothing was left out.

## Dependencies

- `@chakra-ui/react` v3 (the relative `../../styled-system` import lives inside that package)
- `react`

## Usage

```tsx
import { DataList } from "@chakra-ui/react"

export const Example = () => (
  <DataList.Root>
    <DataList.Item>
      <DataList.ItemLabel>Status</DataList.ItemLabel>
      <DataList.ItemValue>Active</DataList.ItemValue>
    </DataList.Item>
    <DataList.Item>
      <DataList.ItemLabel>Plan</DataList.ItemLabel>
      <DataList.ItemValue>Pro</DataList.ItemValue>
    </DataList.Item>
  </DataList.Root>
)
```
