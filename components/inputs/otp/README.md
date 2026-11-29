---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/otp.css
license: MIT
---

# OTP

A one-time-code field: a single text input drawn over a row of boxes, one box per digit (up to 8). `otp.css` is copied unchanged from daisyUI at the pinned commit.

## Dependencies

- Tailwind CSS v4 (the file uses `@apply` and `@layer`)
- daisyUI 5 theme variables (`--color-base-100`, `--color-base-content`, `--radius-field`, `--size-field`, `--border`, `--depth`)

## Classes

| Class | Purpose |
| --- | --- |
| `otp` | Container; holds one `input` and one `span` per box |
| `otp-joined` | Boxes touch with no gap and shared borders |
| `otp-xs` `otp-sm` `otp-md` `otp-lg` `otp-xl` | Sizes |
| `otp-neutral` `otp-primary` `otp-secondary` `otp-accent` `otp-info` `otp-success` `otp-warning` `otp-error` | Colours |

## Usage

The markup follows the selectors in the stylesheet: an `input` as a direct child, then one empty `span` per box. The input's `:valid` state hides the caret and box focus ring, so give it a constraint such as `required` and `pattern`.

```html
<label class="otp otp-primary">
  <input type="text" inputmode="numeric" autocomplete="one-time-code"
         maxlength="6" pattern="[0-9]{6}" required aria-label="One-time code" />
  <span></span><span></span><span></span><span></span><span></span><span></span>
</label>
```
