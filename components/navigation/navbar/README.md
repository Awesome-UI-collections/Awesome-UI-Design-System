---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/navbar.css
license: MIT
---

# Navbar

A horizontal bar for the top of a page, with start, center and end sections. `navbar.css` is copied unchanged from daisyUI at the pinned commit.

## Dependencies

- Tailwind CSS v4 (the file uses `@apply` and `@layer`)
- daisyUI 5, or your own build that processes this file with Tailwind

## Classes

| Class | Purpose |
| --- | --- |
| `navbar` | Flex container, full width, items centred |
| `navbar-start` | Left section, half width, content aligned to start |
| `navbar-center` | Middle section, does not shrink |
| `navbar-end` | Right section, half width, content aligned to end |

## Usage

```html
<div class="navbar bg-base-100">
  <div class="navbar-start">
    <a class="btn btn-ghost text-xl">Brand</a>
  </div>
  <div class="navbar-center">
    <a class="link">Docs</a>
  </div>
  <div class="navbar-end">
    <button class="btn">Sign in</button>
  </div>
</div>
```
