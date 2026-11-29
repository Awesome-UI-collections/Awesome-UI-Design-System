---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/range.css
license: MIT
---

# Range

A styled `<input type="range">` slider. Copied unchanged from daisyUI 5 at commit `42c7679`.

## Dependencies

- Tailwind CSS 4 with the daisyUI plugin. `range.css` uses Tailwind's `@apply` and daisyUI theme variables, so it is a source file, not a standalone stylesheet.

## Usage

```html
<input type="range" min="0" max="100" value="40" class="range" />
<input type="range" min="0" max="100" value="40" class="range range-primary range-sm" />
```

Colours: `range-neutral`, `range-primary`, `range-secondary`, `range-accent`, `range-info`, `range-success`, `range-warning`, `range-error`. Sizes: `range-xs`, `range-sm`, `range-md`, `range-lg`, `range-xl`.
