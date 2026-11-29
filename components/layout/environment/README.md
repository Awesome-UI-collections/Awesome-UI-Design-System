---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/environment
license: MIT
---

# Environment

Chakra UI's `EnvironmentProvider` and `useEnvironmentContext`. They tell Chakra components which root node, document and window to use, for example inside an iframe or a shadow root. The upstream file re-exports them from Ark UI.

The upstream folder holds only `index.ts`, copied unchanged. Nothing was left out.

## Dependencies

- `react`
- `@ark-ui/react` (`@ark-ui/react/environment`)

## Usage

```tsx
import { EnvironmentProvider, useEnvironmentContext } from '@chakra-ui/react';

function Demo({ shadowRoot }: { shadowRoot: ShadowRoot }) {
  return (
    <EnvironmentProvider value={() => shadowRoot}>
      <App />
    </EnvironmentProvider>
  );
}

function Child() {
  const { getRootNode } = useEnvironmentContext();
  // ...
}
```

Exported types: `EnvironmentContext`, `EnvironmentProviderProps`, `RootNode`.
