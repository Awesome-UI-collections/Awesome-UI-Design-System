---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/FileButton
license: MIT
---

# File Button

Opens the browser's file picker from any button. It renders a hidden `<input type="file">` and passes an `onClick` handler to a render-prop child.

`FileButton.tsx` and `index.ts` are copied unchanged from Mantine at the pinned commit. `FileButton.test.tsx` was left out.

## Dependencies

- `react`
- `@mantine/hooks` (`assignRef`, `useMergedRef`)
- Mantine core internals imported from `../../core` (`Factory`, `genericFactory`, `useProps`). Outside the Mantine repo, use `FileButton` from `@mantine/core` or fix that import path.

## Usage

```tsx
import { useRef, useState } from 'react';
import { Button } from '@mantine/core';
import { FileButton } from './index';

function Demo() {
  const [file, setFile] = useState<File | null>(null);
  const resetRef = useRef<() => void>(null);

  return (
    <>
      <FileButton onChange={setFile} accept="image/png,image/jpeg" resetRef={resetRef}>
        {(props) => <Button {...props}>Upload image</Button>}
      </FileButton>
      <Button disabled={!file} onClick={() => { setFile(null); resetRef.current?.(); }}>
        Reset
      </Button>
    </>
  );
}
```

Props: `onChange`, `children`, `multiple`, `accept`, `name`, `form`, `resetRef`, `disabled`, `capture`, `inputProps`.
