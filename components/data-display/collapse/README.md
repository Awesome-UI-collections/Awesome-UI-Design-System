---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/collapse.css
license: MIT
---

# Collapse

daisyUI's collapse component shows and hides content. `collapse.css` is copied unchanged from upstream.

Classes: `collapse`, `collapse-title`, `collapse-content`, the icon modifiers `collapse-arrow` and `collapse-plus`, and `collapse-open` / `collapse-close` to force a state.

## Dependencies

- Tailwind CSS 4 with the daisyUI 5 plugin. The file uses Tailwind's `@apply` and daisyUI theme variables, so it is not plain CSS.

## Usage

```html
<div tabindex="0" class="collapse collapse-arrow bg-base-100 border border-base-300">
  <div class="collapse-title font-semibold">How do I create an account?</div>
  <div class="collapse-content text-sm">Click the "Sign Up" button and follow the steps.</div>
</div>

<!-- open/close with a checkbox -->
<div class="collapse collapse-plus bg-base-100 border border-base-300">
  <input type="checkbox" />
  <div class="collapse-title font-semibold">Title</div>
  <div class="collapse-content text-sm">Content</div>
</div>
```
