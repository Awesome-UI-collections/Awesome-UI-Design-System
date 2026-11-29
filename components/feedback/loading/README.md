---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/loading.css
license: MIT
---

# Loading

daisyUI's loading indicator: an animated inline element for showing that something is in progress.

`loading.css` is copied unchanged from upstream.

## Dependencies

- Tailwind CSS v4 (the file uses `@apply` and `@layer daisyui.*`), normally through the `daisyui` plugin.

## Usage

```html
<span class="loading loading-spinner loading-md"></span>
<span class="loading loading-dots loading-lg"></span>
```

Classes defined in the file:

- Base: `loading`
- Styles: `loading-spinner`, `loading-dots`, `loading-ring`, `loading-ball`, `loading-bars`, `loading-infinity`
- Sizes: `loading-xs`, `loading-sm`, `loading-md`, `loading-lg`, `loading-xl`
