---
source_name: Chakra UI
source: https://github.com/chakra-ui/chakra-ui/tree/f8fb0c1110d6919b7261afab877bd9adccf8276a/packages/react/src/components/code-block
license: MIT
---

# Code Block

A composable block for showing source code with a header, title, copy button, collapsible long code and pluggable syntax highlighting (Shiki or highlight.js adapters, or plain text).

Copied unchanged from `@chakra-ui/react` at commit `f8fb0c1`: all nine source files in the directory (`code-block.tsx`, `code-block-context.ts`, `code-block-adapter-context.ts`, `code-block-adapter-provider.tsx`, `adapters.ts`, `use-code-highlight.ts`, `types.ts`, `namespace.ts`, `index.ts`). The directory has no tests or stories, so nothing was left out.

## Dependencies

- `react`
- `@ark-ui/react` (`ark` factory, `useClipboard`)
- Chakra UI internals imported by relative path (`../../styled-system`, `../../utils`, `../icons`). Outside the Chakra source tree, install `@chakra-ui/react` and import `CodeBlock` from it, or fix those paths.
- Optional: `shiki` or `highlight.js` for `createShikiAdapter` / `createHighlightJsAdapter`.

## Usage

```tsx
import { CodeBlock } from "@chakra-ui/react"

const code = `const greeting = "Hello"`

export const Demo = () => (
  <CodeBlock.Root code={code} language="tsx">
    <CodeBlock.Header>
      <CodeBlock.Title>greeting.ts</CodeBlock.Title>
      <CodeBlock.CopyTrigger>
        <CodeBlock.CopyIndicator />
      </CodeBlock.CopyTrigger>
    </CodeBlock.Header>
    <CodeBlock.Content>
      <CodeBlock.Code>
        <CodeBlock.CodeText />
      </CodeBlock.Code>
    </CodeBlock.Content>
  </CodeBlock.Root>
)
```

To enable highlighting, wrap the tree in `CodeBlock.AdapterProvider` and pass an adapter defined in `adapters.ts` (`createShikiAdapter`, `createHighlightJsAdapter` or `plainTextAdapter`) as its `value` prop. Other parts: `Footer`, `Control`, `Overlay`, `CollapseTrigger`, `CollapseIndicator`, `CollapseText`, `Context`. Root props include `code`, `language`, `meta` and `maxLines`.
