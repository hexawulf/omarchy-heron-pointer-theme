<div align="center">

# Heron Pointer — 鐵指望鷺

Heron Pointer is a light theme for [Omarchy](https://omarchy.org/) Linux 4.6. It takes its red accent from a rusty robot hand and its window color from a pale watercolor sky. It includes a standalone [Ghostty](https://ghostty.org/) theme, a pixel-art [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout, and a short zoom intro.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/heron-pointer)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-A6261E?style=flat-square&labelColor=1E2A36)](https://omarchy.org/)
[![Light Mode](https://img.shields.io/badge/Mode-Light-345E94?style=flat-square&labelColor=1E2A36)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-1B4B15?style=flat-square&labelColor=1E2A36)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-025A5D?style=flat-square&labelColor=1E2A36)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Extra-5E327D?style=flat-square&labelColor=1E2A36)](#fastfetch-layout)
[![Zoom Intro](https://img.shields.io/badge/Intro-60%20fps%20Zoom-8F4318?style=flat-square&labelColor=1E2A36)](#zoom-intro)
[![MIT License](https://img.shields.io/badge/License-MIT-5A5E62?style=flat-square&labelColor=1E2A36)](LICENSE)

</div>

![Heron Pointer live desktop with Fastfetch, Neovim, and btop](screenshots/desktop-hero.png)

## The pointing hand

A giant red hand rises from the corner of a pale morning sky. Its paint is chipped, and rust shows at every edge. A small Taiwan flag is still visible on the forearm.

Nobody knows what the hand wanted to show. One finger points to the left, toward an open part of the sky. The machine stopped before anyone looked. Moss grew on its plates, and a morning glory climbed the wrist.

Then a Malayan night heron landed on the finger. People in Taipei know this bird from the city parks, where it can stand still for a long time. The heron looked along the finger and saw the sky. It comes back every morning now. It stands in the same place and looks in the same direction. The hand has not moved since, because at last somebody is looking.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### Zoom intro

This theme pairs `backgrounds/01-heron-pointer.jpeg` (3840x2160) with `backgrounds/intros/01-heron-pointer.mp4` (2560x1440, 60 fps, 5 seconds, bt709, no audio). The clip starts at 1.12x zoom on the heron and the pointing finger, then eases out to 1.00x with a cubic curve. The last frame matches the still wallpaper so the handover has no jump.

![Heron Pointer zoom intro preview](screenshots/zoom-preview.webp)

### Palette card

![Heron Pointer palette card](screenshots/palette.png)

## Color palette

The canvas (`#E4E7E3`, `OKLCH L=0.925`) stays low in glare and matches the pale watercolor sky. Most of the wallpaper sits close to this tone, so light windows rest calmly on the left sky.

The window color, red accent, selection wash, orange, and brown stay close to the artwork. The window color comes from the lower sky. Red and the primary accent come from the shaded armor plates. Selection comes from the blue sky wash, and orange and brown come from the heron plumage and rust.

The palette darkens four semantic colors from the picture so text stays readable. Green comes from the vine leaves, and magenta comes from the violet flowers. Yellow comes from the heron eye, and blue comes from the flag and sky. Cyan comes from manual tuning rather than sampling, because the picture has no strong teal.

Body text reaches 11.70:1 on the canvas, which passes WCAG 2.1 AAA without harsh shimmer. Selected text reaches 10.00:1 on its sky-blue selection wash (1.28:1 against the canvas). All six normal ANSI colors pass AA at 5.30:1 or higher, with a 51.7 degree minimum OKLCH hue gap. Bright ANSI colors reach 3.74:1 or higher.

In full-strength Machado 2009 deuteranopia simulation, all six normal ANSI colors stay at least 6.48 apart (OKLab distance x 100). Bright ANSI colors stay at least 7.48 apart, and every normal ANSI color stays at least 6.13 from muted ink. On the top bar (`#D7DCD9`), foreground text reaches 10.51:1, the red accent reaches 5.19:1, and muted icons reach 4.71:1.

### Surfaces, ink, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#E4E7E3` | `oklch(0.925 0.0062 137.8)` | 1.00:1 | 1.11:1 | Pale lower morning sky |
| `lighter_background` | Cards and tooltips | `#EFF1ED` | `oklch(0.956 0.0057 128.5)` | 1.10:1 | 1.22:1 | Bright cloud highlight |
| `dark_background` | Top bar and Chromium frame | `#D7DCD9` | `oklch(0.890 0.0067 160.1)` | 1.11:1 | 1.00:1 | Mid left watercolor sky |
| `darker_background` | Tracks and recessed wells | `#C8CFCC` | `oklch(0.848 0.0087 168.7)` | 1.27:1 | 1.14:1 | Upper sky paper wash |
| `selection` | Selected text and menu rows | `#BCD0DC` | `oklch(0.846 0.0274 234.0)` | 1.28:1 | 1.15:1 | Blue sky wash on upper right |
| `selection_foreground` | Text on a selection | `#172330` | `oklch(0.251 0.0300 251.0)` | 12.76:1 | 11.47:1 | Deep ink outline |
| `foreground` | Body text | `#1E2A36` | `oklch(0.279 0.0278 248.9)` | 11.70:1 | 10.51:1 | Dark slate ink and heron crown |
| `bright_foreground` | Strong text | `#192430` | `oklch(0.256 0.0276 251.1)` | 12.60:1 | 11.32:1 | Bold ink outline |
| `light_foreground` | Secondary text | `#3E4C58` | `oklch(0.409 0.0270 244.4)` | 7.08:1 | 6.36:1 | Heron crown midtone |
| `muted` | Comments and dim labels | `#5A5E62` | `oklch(0.480 0.0082 248.0)` | 5.24:1 | 4.71:1 | Mechanical joint steel |
| `accent` | Primary accent, focus, and cursor | `#A6261E` | `oklch(0.477 0.1656 28.7)` | 5.77:1 | 5.19:1 | Shaded red robot armor |
| active border, start | Focused window | `#A6261E` | `oklch(0.477 0.1656 28.7)` | 5.77:1 | 5.19:1 | Shaded red robot armor |
| active border, end | Focused window | `#345E94` | `oklch(0.478 0.0996 255.5)` | 5.30:1 | 4.77:1 | Flag and sky blue |
| inactive border | Other windows | `#9DB0BA` | `oklch(0.749 0.0230 227.3)` | 1.67:1 | 1.50:1 | Cool cloud shadow |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#26323E` | `oklch(0.313 0.0270 248.3)` | 10.42:1 | 9.36:1 | Dark crown and ink outline |
| `1` | Red | `#A6261E` | `oklch(0.477 0.1656 28.7)` | 5.77:1 | 5.19:1 | Shaded red armor (primary accent) |
| `2` | Green | `#1B4B15` | `oklch(0.367 0.0985 141.5)` | 8.16:1 | 7.33:1 | Vine leaves, darkened for contrast |
| `3` | Yellow | `#654703` | `oklch(0.420 0.0854 80.4)` | 6.86:1 | 6.16:1 | Heron eye ochre, darkened for contrast |
| `4` | Blue | `#345E94` | `oklch(0.478 0.0996 255.5)` | 5.30:1 | 4.77:1 | Flag and sky blue, darkened for contrast |
| `5` | Magenta | `#5E327D` | `oklch(0.409 0.1264 308.9)` | 7.56:1 | 6.79:1 | Violet morning glory, darkened for contrast |
| `6` | Cyan | `#025A5D` | `oklch(0.425 0.0716 198.8)` | 6.42:1 | 5.77:1 | Tuned teal (not sampled from artwork) |
| `7` | White | `#CBD7D9` | `oklch(0.870 0.0135 203.8)` | 1.19:1 | 1.07:1 | Upper morning sky |
| `8` | Bright black | `#5A5E62` | `oklch(0.480 0.0082 248.0)` | 5.24:1 | 4.71:1 | Mechanical joint steel |
| `9` | Bright red | `#CB4738` | `oklch(0.579 0.1703 29.6)` | 3.74:1 | 3.36:1 | Sunlit red armor plate |
| `10` | Bright green | `#335F29` | `oklch(0.440 0.0964 140.0)` | 5.99:1 | 5.38:1 | Moss on robot knuckles |
| `11` | Bright yellow | `#7F6126` | `oklch(0.511 0.0852 81.5)` | 4.63:1 | 4.16:1 | Warm ochre feather highlight |
| `12` | Bright blue | `#4D75AE` | `oklch(0.558 0.1000 257.3)` | 3.77:1 | 3.38:1 | Bright sky and flag blue |
| `13` | Bright magenta | `#693F8D` | `oklch(0.454 0.1282 306.9)` | 6.25:1 | 5.61:1 | Lit morning glory petal |
| `14` | Bright cyan | `#387D80` | `oklch(0.547 0.0693 199.2)` | 3.82:1 | 3.43:1 | Tuned light teal |
| `15` | Bright white | `#EFF1ED` | `oklch(0.956 0.0057 128.5)` | 1.10:1 | 1.22:1 | Cloud highlight |
| `orange` | Orange | `#8F4318` | `oklch(0.474 0.1164 46.5)` | 5.64:1 | 5.07:1 | Heron chestnut plumage and rust |
| `brown` | Brown | `#6E4630` | `oklch(0.435 0.0648 49.2)` | 6.52:1 | 5.86:1 | Folded wing shadow and weathered iron |

## What this theme includes

A Marketplace install copies only the core files: `colors.toml`, `light.mode`, `backgrounds/`, `backgrounds/intros/`, `preview.png`, `README.md`, and `LICENSE`. Heron Pointer works completely from those core files. Omarchy generates every app config from `colors.toml`, and this repository contains no executable root configs and no scripts.

A direct Git install or clone also includes the color-only configs (`shell.toml`, `btop.theme`, `chromium.theme`) and the data-only `extras/` folder. All helper scripts and theme-set hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). Those scripts download any missing extra files from GitHub when you install from the Marketplace.

| Path | Content |
|---|---|
| `colors.toml` | Core light palette for Omarchy 4.6 |
| `light.mode` | Empty marker file for Omarchy light mode |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock colors |
| `btop.theme` | Matching red, blue, teal, green, and ochre gradients for btop |
| `chromium.theme` | Browser frame color (`215,220,217`) matching `dark_background` |
| `backgrounds/01-heron-pointer.jpeg` | Morning sky and pointing robot hand wallpaper, 3840x2160 |
| `backgrounds/intros/01-heron-pointer.mp4` | Settle-mode zoom intro, 2560x1440, 60 fps, 5 seconds, bt709, no audio |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/heron-pointer` | Standalone Ghostty 16-color theme with 1:1 parity to `colors.toml` |
| `extras/fastfetch/` | Full and compact 36x32 pixel-art Fastfetch layouts (data files only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, zoom WebP preview, and palette card |

## Install

### Omarchy Linux 4.6

Install with the full Git URL from the [Omarchy Theme Marketplace](https://themes.omarchy.org/) or from a terminal:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-heron-pointer-theme
```

You can also open **Install > Style > Theme** in the Omarchy menu and paste the same URL. Omarchy applies the theme right away. To activate it later, run `omarchy theme set heron-pointer`.

### Extras

Clone the helper scripts repository first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Each install script supports `--dry-run` so you can check its actions before it edits any file.

#### Ghostty theme

Install the standalone Ghostty theme and theme-set hook:

```bash
./ghostty-theme.sh install heron-pointer --dry-run
./ghostty-theme.sh install heron-pointer
```

To use the Ghostty theme without Omarchy, clone this repository and copy `extras/ghostty/heron-pointer` to `~/.config/ghostty/themes/heron-pointer`:

```bash
git clone https://github.com/hexawulf/omarchy-heron-pointer-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-heron-pointer-theme/extras/ghostty/heron-pointer ~/.config/ghostty/themes/heron-pointer
```

Then add `theme = heron-pointer` to `~/.config/ghostty/config`.

#### Fastfetch layout

The custom Fastfetch layout draws the Malayan night heron perched on the pointing red robot finger in 36x32 pixel art. It needs a Nerd Font and a true-color terminal.

```bash
./fastfetch-theme.sh install heron-pointer --dry-run
./fastfetch-theme.sh install heron-pointer
```

For smaller terminals (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install heron-pointer --compact
```

The script saves your existing layout as `default.jsonc` and restores it when you switch to another theme.

#### Zoom intro

Omarchy plays `backgrounds/intros/01-heron-pointer.mp4` on login and theme switches. You do not need an install step. To render another size, such as 4K, run:

```bash
./render-intro.sh heron-pointer --res 3840x2160
```

To disable all Omarchy intros, run `omarchy theme bg intro disable`.

#### Remove the extras

```bash
./ghostty-theme.sh uninstall heron-pointer
./fastfetch-theme.sh uninstall heron-pointer
```

## Credits and license

Artwork: `Heron Pointer / 鐵指望鷺` (`backgrounds/01-heron-pointer.jpeg`).

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org), [Ghostty](https://ghostty.org), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).
