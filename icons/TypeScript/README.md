# TypeScript Icon

Glow-on-hover icon for **TypeScript**, built with pure HTML and CSS.

## Files

| File | Purpose |
| ---- | ------- |
| `index.html` | Standalone demo page containing the icon markup |
| `style.css`  | Layout, glow effect and brand colors |

## Details

| Property | Value |
| -------- | ----- |
| Icon source | Devicon 2.16.0 |
| Icon class | `devicon-typescript-plain` |
| Glow color | `#3178C6` |
| Hover icon color | `#3a8de0` |
| Category | Programming Languages |

## Usage

1. Open `index.html` in any modern browser (an internet connection is needed to load the icon font).
2. To reuse the icon in your own project, copy the `<ul>` block from `index.html` and the contents of `style.css`.
3. Keep the icon-font `<link>` tag(s) from the `<head>` of `index.html`.

## Customization

All values live at the top of `style.css`:

```css
:root {
    --glow:  #3178C6;   /* glow / halo color */
    --color: #3a8de0;   /* icon color on hover */
}
```

- **Size:** change `font-size`, `height` and `width` on `ul li`.
- **Shape:** change `border-radius` from `50%` to e.g. `16px` for a rounded square (apply it to `ul li` and `ul li:before`).
- **Speed:** adjust the `transition` duration (default `0.5s`).

## Credits

The TypeScript logo is a trademark of its respective owner and is used here for identification purposes only.
