---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/hovergallery.css
license: MIT
---

# Hover Gallery

A container of images where the first image is shown and hovering over the container reveals the other images, one per horizontal slice. Up to 10 children are supported.

`hovergallery.css` is copied unchanged from daisyUI at the pinned commit.

## Dependencies

- Tailwind CSS v4 with the daisyUI v5 plugin. The stylesheet uses `@layer daisyui.*` and `@apply`, so it must be processed by Tailwind rather than loaded as plain CSS.

## Usage

```html
<figure class="hover-gallery max-w-60">
  <img src="1.webp" alt="" />
  <img src="2.webp" alt="" />
  <img src="3.webp" alt="" />
  <img src="4.webp" alt="" />
</figure>
```
