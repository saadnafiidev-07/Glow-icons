# Bootstrap Icon

Glow-on-hover icon for **Bootstrap**, built with pure HTML and CSS.

## Files

| File | Purpose |
| ---- | ------- |
| `index.html` | Standalone demo page containing the icon markup |
| `style.css`  | Layout, glow effect and brand colors |

## Details

| Property | Value |
| -------- | ----- |
| Icon source | Font Awesome 6.5.1 (Free) |
| Icon class | `fab fa-bootstrap` |
| Glow color | `#7952B3` |
| Hover icon color | `#9461e0` |
| Category | Web & Frameworks |

## Usage

1. Open `index.html` in any modern browser (an internet connection is needed to load the icon font).
2. To reuse the icon in your own project, copy the `<ul>` block from `index.html` and the contents of `style.css`.
3. Keep the icon-font `<link>` tag(s) from the `<head>` of `index.html`.

## Customization

All values live at the top of `style.css`:

```css
:root {
    --glow:  #7952B3;   /* glow / halo color */
    --color: #9461e0;   /* icon color on hover */
}
```

- **Size:** change `font-size`, `height` and `width` on `ul li`.
- **Shape:** change `border-radius` from `50%` to e.g. `16px` for a rounded square (apply it to `ul li` and `ul li:before`).
- **Speed:** adjust the `transition` duration (default `0.5s`).

## Credits

The Bootstrap logo is a trademark of its respective owner and is used here for identification purposes only.
