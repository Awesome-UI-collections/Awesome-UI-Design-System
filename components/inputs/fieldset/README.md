---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/fieldset.css
license: MIT
---

# Fieldset

Groups related form controls under a title. Copied unchanged from daisyUI at commit `42c7679`.

## Dependencies

- Tailwind CSS v4 with daisyUI 5. The file uses `@apply` and daisyUI theme colours (`text-base-content`), so it must go through the Tailwind/daisyUI build.

## Usage

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Page title</legend>
  <input type="text" class="input" placeholder="My awesome page" />
  <p class="label">You can edit page title later on from settings</p>
</fieldset>
```

Classes: `fieldset`, `fieldset-legend`, and `fieldset-label`, which upstream marks deprecated in favour of `label`.
