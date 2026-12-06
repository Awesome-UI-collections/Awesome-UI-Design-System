---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/download-trigger
license: MIT
---

# Download Trigger

A button that downloads data (a string, Blob or File, or a function that returns one) as a file when clicked. It wraps Ark UI's `DownloadTrigger` and re-exports its `useDownload` hook.

`index.ts` is copied unchanged from Chakra UI at the pinned commit. It is the only file in the upstream folder, so nothing was left out.

## Dependencies

- `react`
- `@ark-ui/react` (`@ark-ui/react/download-trigger`)
- Chakra UI's styled system, imported from `../../styled-system`. Outside the Chakra repo, use `DownloadTrigger` from `@chakra-ui/react` or fix that import path.

## Usage

```tsx
import { Button } from "@chakra-ui/react"
import { DownloadTrigger } from "./index"

const data = "The quick brown fox jumps over the lazy dog"

export const Demo = () => (
  <DownloadTrigger data={data} fileName="sample.txt" mimeType="text/plain" asChild>
    <Button variant="outline">Download txt</Button>
  </DownloadTrigger>
)
```
