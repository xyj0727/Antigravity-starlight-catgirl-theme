# Starlight Catgirl Theme for Antigravity

Deep amethyst starlight Christmas **Dark & Light** UI theme plugin for [Antigravity](https://antigravity.google), featuring native 2K (`2560 × 1440`) unsharpened watercolor wallpapers and a `256 × 256` Retina animated Santa catgirl companion with a 4-color Gemini sparkle.

![Starlight Catgirl Theme Preview](docs/preview.png)

## Features / 主题特色

- **Paired Dark & Light Modes / 深浅双模式配对**
  - Deep amethyst midnight-indigo Dark mode (`#0d0b18`) and moonlit-ivory Light mode (`#f7f4fc`), sharing one preset label (`Starlight Catgirl`).
  - Full custom Prism syntax highlighting palette tuned for **WCAG AA/AAA contrast** (Dark: body `16.39:1`, accents/comments `>= 5.23:1`; Light: body `15.64:1`, accents/comments `>= 4.51:1`).
- **Native 2K (`2560 × 1440`) Unsharpened Christmas Watercolor Wallpapers / 原生 2K 无锐化圣诞水彩壁纸**
  - Clean reading centers framed by soft painterly amethyst/indigo floral vines, frosted evergreen pine sprigs, ruby holly berries, warm golden fairy lights, baubles, and snowflakes.
  - Pure scenic character-free Home wallpapers for both Dark and Light modes.
- **Animated Santa Catgirl Companion / 动态圣诞帽 Q 版猫猫伙伴**
  - 8 crisp `256 × 256` Retina sprites (`> 2.1×` density at `120 × 120` display size) embedded in responsive, non-distorting animated SVGs (`~221 KiB` each):
    - Winking greeting (`wink`), true opposite-leg alternating 4-frame run cycle (`run1`–`run4`), cheer jump (`jump`), and clean logo-free laptop typing loop (`laptop1`–`laptop2`).
  - Lowered & widened frosted starlight ledge (`y = 258`, `x = 42..822`) aligned flush with the normal chat composer top border, with the laptop sitting spot shifted right (`x = 540`) to clear the centered scroll-to-bottom button.
  - Accompanied by a floating 4-color **Gemini sparkle** icon with `>= 88px` clearance so it never overlaps the character.
  - Full support for `prefers-reduced-motion: reduce`.

## Installation / 安装方法

### Windows (PowerShell)

```powershell
git clone https://github.com/xyj0727/starlight-catgirl-theme.git "$env:USERPROFILE\.gemini\config\plugins\starlight-catgirl-theme"
```

### macOS / Linux

```bash
git clone https://github.com/xyj0727/starlight-catgirl-theme.git ~/.gemini/config/plugins/starlight-catgirl-theme
```

## Activation / 启用方式

1. Open **Settings > Appearance > Preset** (or the plugin card in **Customizations / Plugins**) and select **Starlight Catgirl**.
2. **Tip / 提示**: Disable **Strong contrast** (高对比度) under **Settings > Appearance** so the chat wallpapers and animated catgirl render at full vibrant opacity without the built-in 55% veil.
3. Switch back to `Default` anytime under **Settings > Appearance > Preset**.

## Repository Structure / 目录结构

```text
starlight-catgirl-theme/
├── plugin.json
├── themes/
│   ├── starlight-catgirl-dark.json
│   └── starlight-catgirl-light.json
├── assets/
│   ├── logo.png
│   ├── chat-dark.webp
│   ├── chat-light.webp
│   ├── home-dark.webp
│   ├── home-light.webp
│   ├── chat-column-dark.svg
│   └── chat-column-light.svg
├── docs/
│   └── preview.png
├── LICENSE
└── README.md
```

## License / 开源协议

Licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** (`LicenseRef-MITNC-1.0`) — MIT-style permissive terms for everyone except Anthropic, PBC and its affiliates. See [LICENSE](LICENSE) for full terms.
