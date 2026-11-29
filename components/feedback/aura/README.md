---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/aura.css
license: MIT
---

# Aura

daisyUI's `aura`: an animated, blurred conic-gradient glow around an element such as a button, card or input. The radius follows the child (`.card`, `.alert`, `.btn`, `.input`, `.checkbox` and others), and the animation slows down under `prefers-reduced-motion`.

Copied unchanged from upstream at the pinned commit.

Classes in `aura.css`: `aura`; styles `aura-rainbow`, `aura-holo`, `aura-dual`, `aura-glow`, `aura-gold`, `aura-silver`; sizes `aura-xs`, `aura-sm`, `aura-md`, `aura-lg`, `aura-xl`.

## Dependencies

- Tailwind CSS v4 with daisyUI: the file uses `@apply` and daisyUI's `@layer daisyui.*` layers, so it is a daisyUI source file, not plain CSS.
- daisyUI theme variables (`--radius-box`, `--radius-field`, `--radius-selector`). The `--aura-angle` custom property and the `aura` keyframes it animates are used here; `--aura-angle` is not registered in this file and comes from daisyUI's build.

## Usage

```html
<div class="aura text-primary">
  <button class="btn">Button</button>
</div>

<div class="aura aura-rainbow aura-lg">
  <div class="card bg-base-100 p-4">Card</div>
</div>
```
