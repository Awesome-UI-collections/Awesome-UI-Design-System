---
source_name: Mantine
source: https://github.com/mantinedev/mantine/tree/49e2bcbfe10f2b231370cd7761d7e777dcca5f16/packages/@mantine/core/src/components/JsonInput
license: MIT
---

# JsonInput

A textarea for editing JSON. It checks the value on blur, shows an error when the JSON is invalid, and can reformat valid JSON on blur.

Files copied unchanged from Mantine at the pinned commit: `JsonInput.tsx`, `index.ts` and `validate-json/validate-json.ts`. File names keep upstream casing so the relative imports still resolve.

Left out: `JsonInput.story.tsx`, `JsonInput.test.tsx` and `validate-json/validate-json.test.ts`.

## Dependencies

- `react`
- `@mantine/hooks` (`useUncontrolled`)
- Mantine core internals imported by relative path: `../../core`, `../Input`, `../InputBase`, `../Textarea`. Outside the Mantine source tree, install `@mantine/core` and fix those imports, or import `JsonInput` from `@mantine/core` directly.

## Props

Accepts all `Textarea` props except `onChange`, plus:

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `string` | | Controlled value |
| `defaultValue` | `string` | | Uncontrolled default value |
| `onChange` | `(value: string) => void` | | Called when value changes |
| `formatOnBlur` | `boolean` | `false` | Format the value on blur |
| `validationError` | `React.ReactNode` | | Error shown when the value is invalid JSON |
| `serialize` | `typeof JSON.stringify` | `JSON.stringify` | Serializes the value when formatting |
| `deserialize` | `typeof JSON.parse` | `JSON.parse` | Parses the value for formatting and validation |
| `indentSpaces` | `number` | `2` | Spaces used for indentation when formatting |

## Usage

```tsx
import { JsonInput } from '@mantine/core';

function Demo() {
  return (
    <JsonInput
      label="Your package.json"
      placeholder="Textarea will autosize to fit the content"
      validationError="Invalid JSON"
      formatOnBlur
      autosize
      minRows={4}
    />
  );
}
```
