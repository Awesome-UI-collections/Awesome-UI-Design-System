---
source_name: daisyUI
source: https://github.com/saadeghi/daisyui/blob/42c76795161d81b723988e5b7848c07697abbce0/packages/daisyui/src/components/menu.css
license: MIT
---

# Menu

daisyUI's menu: a vertical or horizontal list of links, with titles, nested submenus and collapsible dropdowns. `menu.css` is copied unchanged.

## Dependencies

- Tailwind CSS v4 and the daisyUI plugin. The file uses `@apply` and daisyUI theme variables, so it is built by daisyUI rather than used as plain CSS.

## Classes

`menu`, `menu-title`, `menu-dropdown`, `menu-dropdown-toggle`, `menu-dropdown-show`, `menu-active`, `menu-focus`, `menu-disabled`, `menu-horizontal`, `menu-vertical`, and sizes `menu-xs`, `menu-sm`, `menu-md`, `menu-lg`, `menu-xl`.

## Usage

```html
<ul class="menu bg-base-200 rounded-box w-56">
  <li class="menu-title">Title</li>
  <li><a class="menu-active">Item 1</a></li>
  <li>
    <details open>
      <summary>Parent</summary>
      <ul>
        <li><a>Submenu 1</a></li>
        <li><a>Submenu 2</a></li>
      </ul>
    </details>
  </li>
  <li class="menu-disabled"><a>Disabled</a></li>
</ul>
```

Add `menu-horizontal` to lay the items out in a row.
