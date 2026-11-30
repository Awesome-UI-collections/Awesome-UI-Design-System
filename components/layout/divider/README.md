---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/divider.css
license: MIT
---

# Divider

daisyUI's divider: a line that separates content vertically or horizontally, with optional text in the middle. `divider.css` is copied unchanged from upstream.

## Dependencies

- Tailwind CSS v4 (the file uses `@apply` and `@layer`)
- daisyUI 5 theme variables (`--color-base-content`, `bg-primary`, etc.)

## Classes

- `divider`: base component
- `divider-horizontal`, `divider-vertical`: direction
- `divider-neutral`, `divider-primary`, `divider-secondary`, `divider-accent`, `divider-success`, `divider-warning`, `divider-info`, `divider-error`: colour
- `divider-start`, `divider-end`: push the text to the start or end

## Usage

```html
<div class="flex w-full flex-col">
  <div class="card bg-base-300 rounded-box grid h-20 place-items-center">content</div>
  <div class="divider">OR</div>
  <div class="card bg-base-300 rounded-box grid h-20 place-items-center">content</div>
</div>

<div class="flex w-full">
  <div class="card bg-base-300 rounded-box grid h-20 grow place-items-center">content</div>
  <div class="divider divider-horizontal">OR</div>
  <div class="card bg-base-300 rounded-box grid h-20 grow place-items-center">content</div>
</div>

<div class="divider divider-primary divider-start">Start</div>
```
