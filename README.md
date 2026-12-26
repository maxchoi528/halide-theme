<div align="center">

# Halide

**An analog film and floating island theme for Obsidian.**  
Softly detached rounded panes, luminous Nordic daylight, coastal slate-teal dark surfaces, and airy humanist typography.

[![Version](https://img.shields.io/badge/version-1.1.0-1d697a?style=flat-square)](https://github.com/maxchoi528/halide-theme/releases/tag/1.1.0)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.5%2B-17232b?style=flat-square)](https://obsidian.md/)
[![Modes](https://img.shields.io/badge/modes-Light%20%26%20Dark-2c7056?style=flat-square)](#presets)
[![Style Settings](https://img.shields.io/badge/Style%20Settings-11%20controls-2f5c94?style=flat-square)](#customization)
[![License](https://img.shields.io/badge/license-MIT-3d4b58?style=flat-square)](LICENSE)

[Preview](#preview) | [Presets](#presets) | [Installation](#installation) | [Customization](#customization) | [Plugins](#plugin-compatibility) | [Accessibility](#accessibility)

<br>

![Halide Light and Dark Workspace](screenshot.png)

</div>

---

## Highlights

- **Floating Detached Island Panes** — Sidebar and editor float as softly rounded `14px` cards over a tinted workspace frame (toggleable back to flush anytime).
- **Coastal Slate-Teal Dark Mode** — Calm filmic night tones instead of harsh black or muddy brown, paired with frosted-glass overlays (`backdrop-filter: blur(18px)`).
- **5 Analog Film Stocks** — `Coastal`, `Portra`, `Cinestill`, `Ektar`, and `Nordic` — crafted for daily journaling, students, and visual PKM vaults.
- **Calm Rounded Geometry & Pure CSS** — Rounded-square sidebar rows and task checkboxes (`6px`/`9px`, reserving pills for `#tags`), clean underlined wrapping links, **52/52** Obsidian core tokens, `25.4 KB`, `0` `!important`, `0` external URLs, and full CJK fallbacks in CSS.

---

## Preview

![Halide Components Showcase](docs/components-showcase.png)

---

## Presets

![Halide 5 Analog Film Stock Presets](docs/presets-gallery.png)

| Preset | Light Surface | Dark Surface | Accent | Body Contrast (L / D) |
| --- | --- | --- | --- | ---: |
| **Coastal** *(default)* | Nordic Daylight | Slate Teal | Sea Glass | `15.73x` / `14.68x` |
| **Portra** | Soft Cream | Warm Umber | Apricot Clay | `16.22x` / `14.61x` |
| **Cinestill** | Cool Mist | Dusk Navy | Tungsten Coral | `16.34x` / `14.65x` |
| **Ektar** | Bright Silver | Deep Pine | Jade Glass | `15.98x` / `14.28x` |
| **Nordic** | Fog White | Deep Fjord | Fjord Blue | `16.47x` / `14.75x` |

---

## Installation

1. Open **Settings → Appearance → Themes → Manage** in Obsidian.
2. Search for **Halide**, click **Install and use**.
3. *(Optional)* Install [**Style Settings**](obsidian://show-plugin?id=obsidian-style-settings) to swap film stocks, toggle floating islands, or customize island corner radius and line height.

<details>
<summary><strong>Manual Installation</strong></summary>

Download `theme.css` and `manifest.json` from the [latest release](https://github.com/maxchoi528/halide-theme/releases/latest) and copy them into `<your-vault>/.obsidian/themes/Halide/`.

</details>

---

## Customization

11 curated Style Settings controls across 3 groups: **Film Stock Preset**, **Floating Island Layout & Atmosphere**, and **Soft Components**.

Helper `cssclasses`: `cards`, `list-cards` (elevated rounded cards).

Checkboxes: `[ ]` `[x]` `[!]` `[?]` `[/]` `[-]` `[*]`.

---

## Plugin Compatibility

Style Settings, Dataview, Obsidian Bases, Kanban, Calendar, Canvas, Graph.

---

## Accessibility

- High readability across all 10 film stock × mode combinations (`14.28x`–`16.47x` body contrast, `5.25x`–`8.89x` accents).
- Clear `:focus-visible` outlines, `42px` `.is-mobile` touch targets, `prefers-reduced-motion`, and clean print styles.

---

## Contributing & License

- See [CONTRIBUTING.md](CONTRIBUTING.md) or open an issue on GitHub.
- Licensed under [MIT](LICENSE).
- Optional support: [Buy Max a coffee on Ko-fi](https://ko-fi.com/hearthcraft).
