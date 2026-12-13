# Glow Icons Collection

50 brand icons with a glowing hover effect, built with **pure HTML and CSS**.
Every icon lives in its own folder, so you can copy a single folder into any project.

## Preview

<p align="center">
  <img src="preview.png" alt="Glow Icons Collection - hover preview of GitHub, Python, Java, Git, Instagram, TikTok, JavaScript, CSS3 and WhatsApp icons" width="480">
</p>

Open the root `index.html` in a browser to browse the whole collection. You can search by name
and filter by category. Hover an icon on its own page to see the glow animation in the
colors of the original logo.

## Project structure

```text
glow-icons/
├── index.html            # Gallery of all icons (search + category filters)
├── style.css             # Gallery styles
├── fonts/                # Self-hosted Bricolage Grotesque and Instrument Sans (SIL OFL)
├── README.md             # This file
├── downloads/
│   ├── all-icons.zip     # All 50 icon folders in one ZIP
│   ├── GitHub.zip        # One ZIP per icon folder
│   └── ...
└── icons/
    ├── GitHub/
    │   ├── index.html    # Standalone icon page
    │   ├── style.css     # Glow effect + brand colors
    │   └── README.md     # Icon documentation
    ├── Python/
    │   └── ...
    └── ...               # One folder per icon (50 in total)
```

## Categories

- **Social Media & Platforms** (20)
- **Programming Languages** (12)
- **Web & Frameworks** (10)
- **Tools & Databases** (8)

## Quick start

1. Download or clone the project.
2. Open `index.html` in your browser. No build step or server is required.
3. Click an icon to open its page, or copy its folder into your own project.

> An internet connection is required: the brand icons (Font Awesome and Devicon) are loaded from a CDN. The gallery fonts are self-hosted.

## Downloading icons

- **One icon:** in the gallery, click the download button in the corner of a card. You get a ZIP of that icon's folder (`index.html`, `style.css`, `README.md`).
- **All icons:** click **Download all 50 icons (ZIP)** at the top of the gallery.
- The ZIP files are ready-made in `downloads/`, so downloading works offline, on GitHub Pages and without any server or script.

> If you add or edit an icon, rebuild its ZIP (zip the icon folder into `downloads/<Name>.zip`) so the download stays in sync.

## Using one icon in your project

1. Copy the icon folder (for example `icons/Python/`).
2. Keep the icon-font `<link>` tag(s) from its `index.html`.
3. Paste the `<ul>` block into your page and include the folder's `style.css`.

To change colors, edit the `--glow` and `--color` variables at the top of the icon's `style.css`.

## Icon list

| Icon           | Folder                 | Category                 |
| -------------- | ---------------------- | ------------------------ |
| GitHub         | `icons/GitHub/`        | Social Media & Platforms |
| LinkedIn       | `icons/LinkedIn/`      | Social Media & Platforms |
| Facebook       | `icons/Facebook/`      | Social Media & Platforms |
| Instagram      | `icons/Instagram/`     | Social Media & Platforms |
| Discord        | `icons/Discord/`       | Social Media & Platforms |
| X / Twitter    | `icons/X-Twitter/`     | Social Media & Platforms |
| TikTok         | `icons/TikTok/`        | Social Media & Platforms |
| YouTube        | `icons/YouTube/`       | Social Media & Platforms |
| Pinterest      | `icons/Pinterest/`     | Social Media & Platforms |
| Reddit         | `icons/Reddit/`        | Social Media & Platforms |
| Telegram       | `icons/Telegram/`      | Social Media & Platforms |
| WhatsApp       | `icons/WhatsApp/`      | Social Media & Platforms |
| Snapchat       | `icons/Snapchat/`      | Social Media & Platforms |
| Twitch         | `icons/Twitch/`        | Social Media & Platforms |
| Spotify        | `icons/Spotify/`       | Social Media & Platforms |
| Slack          | `icons/Slack/`         | Social Media & Platforms |
| Medium         | `icons/Medium/`        | Social Media & Platforms |
| Dribbble       | `icons/Dribbble/`      | Social Media & Platforms |
| Behance        | `icons/Behance/`       | Social Media & Platforms |
| Stack Overflow | `icons/StackOverflow/` | Social Media & Platforms |
| Python         | `icons/Python/`        | Programming Languages    |
| JavaScript     | `icons/JavaScript/`    | Programming Languages    |
| TypeScript     | `icons/TypeScript/`    | Programming Languages    |
| C              | `icons/C/`             | Programming Languages    |
| C++            | `icons/CPlusPlus/`     | Programming Languages    |
| C#             | `icons/CSharp/`        | Programming Languages    |
| Java           | `icons/Java/`          | Programming Languages    |
| PHP            | `icons/PHP/`           | Programming Languages    |
| Go             | `icons/Go/`            | Programming Languages    |
| Rust           | `icons/Rust/`          | Programming Languages    |
| Kotlin         | `icons/Kotlin/`        | Programming Languages    |
| Swift          | `icons/Swift/`         | Programming Languages    |
| HTML5          | `icons/HTML5/`         | Web & Frameworks         |
| CSS3           | `icons/CSS3/`          | Web & Frameworks         |
| Sass           | `icons/Sass/`          | Web & Frameworks         |
| React          | `icons/React/`         | Web & Frameworks         |
| Vue.js         | `icons/VueJS/`         | Web & Frameworks         |
| Angular        | `icons/Angular/`       | Web & Frameworks         |
| Laravel        | `icons/Laravel/`       | Web & Frameworks         |
| Node.js        | `icons/NodeJS/`        | Web & Frameworks         |
| Bootstrap      | `icons/Bootstrap/`     | Web & Frameworks         |
| WordPress      | `icons/WordPress/`     | Web & Frameworks         |
| MySQL          | `icons/MySQL/`         | Tools & Databases        |
| Git            | `icons/Git/`           | Tools & Databases        |
| GitLab         | `icons/GitLab/`        | Tools & Databases        |
| Docker         | `icons/Docker/`        | Tools & Databases        |
| npm            | `icons/NPM/`           | Tools & Databases        |
| VS Code        | `icons/VSCode/`        | Tools & Databases        |
| Figma          | `icons/Figma/`         | Tools & Databases        |
| Android        | `icons/Android/`       | Tools & Databases        |

## Technologies

- HTML5 and CSS3 (custom properties, flexbox, grid, transitions)
- A few lines of vanilla JavaScript for the gallery filter only
- Icon fonts: [Font Awesome 6.5.1 Free](https://fontawesome.com) and [Devicon 2.16.0](https://devicon.dev)

## Browser support

Any current version of Chrome, Edge, Firefox or Safari.

## License and credits

- Font Awesome Free: icons under CC BY 4.0, fonts under SIL OFL 1.1, code under MIT.
- Devicon: MIT License.
- All logos and brand names are trademarks of their respective owners and are used
  for identification purposes only. This project is not affiliated with or endorsed by them.
