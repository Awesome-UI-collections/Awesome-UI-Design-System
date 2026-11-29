---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/countdown.css
license: MIT
---

# Countdown

daisyUI's countdown animates a number between 0 and 999 with CSS only. Each child of `.countdown` reads its number from the `--value` custom property. `--digits` sets the minimum number of digits shown. `countdown.css` is copied unchanged from upstream.

## Dependencies

- Tailwind CSS 4 with the daisyUI 5 plugin. The file uses Tailwind's `@apply`, so it is not plain CSS.
- Changing the number needs JavaScript that updates `--value` (and the text, for screen readers).

## Usage

```html
<span class="countdown">
  <span style="--value:59;" aria-live="polite" aria-label="59">59</span>
</span>

<!-- always show two digits -->
<span class="countdown font-mono text-2xl">
  <span style="--value:7; --digits:2;" aria-live="polite" aria-label="7">7</span>
</span>
```
