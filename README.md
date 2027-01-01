# Antigravity Cyberpunk 2077 Capri Theme

A dark **Cyberpunk 2077** HUD UI theme plugin for Google Antigravity featuring Blackwall crimson data-stream backdrops, crimson-burgundy glass surfaces, thick neon borders with Electric Blue accents, matched syntax highlighting, and **Capri** roaming across Home and Chat as a looping animated WebP pet.

## Preview

### Home Screen
![Home HUD Preview](assets/home-hud.webp)

### Chat Screen
![Chat HUD Preview](assets/chat-bg.webp)

## Features

- **Dark Cyberpunk 2077 Palette (`Cyberpunk 2077`)**
  - Deep Blackwall obsidian canvas (`#060408`) with crimson-burgundy glass sidebar (`#13060B`) and cards (`#1E0911`)
  - High-visibility neon crimson borders & top glow paired with vivid Electric Blue (`#29D8FF`) primary controls, links, and inline code
  - Full WCAG AA-verified contrast across UI tokens and Prism syntax highlighting
- **Animated Pure-UI HUD & Capri Wallpapers**
  - **Home (`assets/home-hud.webp`)**: Photographic Blackwall crimson light curtains + chromatic pixel-sort glitch tears, composited Cyberpunk HUD chrome (45° diagonal hatch modules, Protocol waveform, micro barcodes, telemetry ticks, RGB chromatic edge split, CRT scanlines), and Capri sitting, leaping, spinning, splitting, and teleporting across the upper HUD rails.
  - **Chat (`assets/chat-bg.webp`)**: Top/bottom Blackwall framing with a calm pitch-obsidian center reading corridor and Capri running, leaping, sitting right above the composer, and peeking from the top curtain.
  - **Reading Column Overlay (`assets/chat-column.svg`)**: Transparent animated SVG framing the reading column with glowing crimson rails, Electric Blue RGB ghost split, diagonal hatch strips, and telemetry pips (respects `prefers-reduced-motion: reduce`).

## Installation

### Linux / macOS
```bash
git clone https://github.com/fireball427/antigravity-cyberpunk-2077-capri-theme.git ~/.gemini/config/plugins/cyberpunk-2077-theme
```

### Windows (PowerShell)
```powershell
git clone https://github.com/fireball427/antigravity-cyberpunk-2077-capri-theme.git "$env:USERPROFILE\.gemini\config\plugins\cyberpunk-2077-theme"
```

### Applying the Theme
1. Restart or refresh Antigravity if it is already open.
2. Open **Settings > Appearance > Preset** (or the plugin's page under **Plugins / Customizations**) and select **Cyberpunk 2077**.
3. **Tip:** If **Strong contrast** is enabled under **Settings > Appearance**, Antigravity adds a 55% dark veil over chat wallpapers — disabling it lets Capri and the Blackwall curtains show at full brightness.

## Updating

```bash
git -C ~/.gemini/config/plugins/cyberpunk-2077-theme pull
```

## Credits & License

- **Capri animations & shader**: Derived from [mochiiwuff/capri-desktop](https://github.com/mochiiwuff/capri-desktop) (`sprite.js` WebGL shader and `acting.js` cel exposure sheets), licensed under the **PolyForm Noncommercial License 1.0.0** — free for personal and noncommercial use, modification, and sharing. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for full terms and required notices.
- **Character artwork**: Capri is a character from *Cyberpunk: Edgerunners 2* and belongs to her respective rights holders (CD PROJEKT RED / Studio Trigger). This is a noncommercial fan-made theme.
