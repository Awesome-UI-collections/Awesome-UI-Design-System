---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/dock.css
license: MIT
---

# Dock

daisyUI's dock (bottom navigation): a bar of icon buttons fixed to the bottom of the screen. `dock.css` is copied unchanged from upstream.

## Dependencies

- Tailwind CSS v4 (the file uses `@apply` and `@layer`)
- daisyUI 5 theme variables

## Classes

- `dock`: the bar; each direct child is an item
- `dock-label`: text label inside an item
- `dock-active`: marks the active item (`aria-current` also works)
- `dock-xs`, `dock-sm`, `dock-md`, `dock-lg`, `dock-xl`: sizes
- Items with `disabled` or `aria-disabled="true"` are shown as disabled

## Usage

```html
<div class="dock">
  <button>
    <svg class="size-[1.2em]"><!-- icon --></svg>
    <span class="dock-label">Home</span>
  </button>
  <button class="dock-active">
    <svg class="size-[1.2em]"><!-- icon --></svg>
    <span class="dock-label">Inbox</span>
  </button>
  <button>
    <svg class="size-[1.2em]"><!-- icon --></svg>
    <span class="dock-label">Settings</span>
  </button>
</div>
```
