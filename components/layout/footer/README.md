---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/footer.css
license: MIT
---

# Footer

daisyUI's footer: a grid layout for site footer links, logo and copyright text.

Classes: `footer`, `footer-title`, `footer-center`, `footer-horizontal`, `footer-vertical`.

## Dependencies

- Tailwind CSS v4 with daisyUI v5. `footer.css` is daisyUI source and uses Tailwind `@apply` / variant syntax, so it is built by the daisyUI plugin rather than loaded as plain CSS.

## Usage

```html
<footer class="footer sm:footer-horizontal bg-neutral text-neutral-content p-10">
  <nav>
    <h6 class="footer-title">Services</h6>
    <a class="link link-hover">Branding</a>
    <a class="link link-hover">Design</a>
  </nav>
  <nav>
    <h6 class="footer-title">Company</h6>
    <a class="link link-hover">About us</a>
    <a class="link link-hover">Contact</a>
  </nav>
</footer>
```
