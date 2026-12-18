<div align="center">

# Fastfetch Configurations

<sub>Modular System Info Presets &middot; Kitty Graphics Logos &middot; Tmux ASCII Fallback</sub>

<br />

[![Fastfetch](https://img.shields.io/badge/Fastfetch-JSONC-a1d39a?style=for-the-badge&labelColor=10140f)](https://github.com/fastfetch-cli/fastfetch)
[![Terminal](https://img.shields.io/badge/Protocol-Kitty%20Direct-a6d395?style=for-the-badge&logo=kitty&logoColor=a6d395&labelColor=10140f)](https://github.com/Bimbok/kitty)
[![OS](https://img.shields.io/badge/OS-Arch%20Linux-a0cfd4?style=for-the-badge&logo=archlinux&logoColor=a0cfd4&labelColor=10140f)](https://archlinux.org)
[![Hyprland](https://img.shields.io/badge/Setup-Hyprland-294f1f?style=for-the-badge&logo=hyprland&logoColor=a1d39a&labelColor=10140f)](https://github.com/Bimbok/hypr)

<p>
  <a href="#previews">Previews</a> &middot;
  <a href="#presets">Presets</a> &middot;
  <a href="#startup">Startup</a> &middot;
  <a href="#setup">Setup</a> &middot;
  <a href="#ecosystem">Ecosystem</a>
</p>

---

## Previews

<table>
  <tr>
    <td align="center" width="50%">
      <img src="sample/compact-aoi.png" alt="Compact Aoi Layout" /><br />
      <sub><b>Compact Minimal Preset</b> &mdash; <code>config-aoi.jsonc</code> in floating kitty</sub>
    </td>
    <td align="center" width="50%">
      <img src="sample/detailed-mitsuri.png" alt="Detailed Mitsuri Layout" /><br />
      <sub><b>Full System Preset</b> &mdash; <code>config.jsonc</code> with grouped tree &amp; bars</sub>
    </td>
  </tr>
</table>

---

## Presets

| Config | Layout Style | Logo Source | Notes |
| :--- | :--- | :--- | :--- |
| `config.jsonc` | Detailed Tree + Bars | `mitsuri.png` (`kitty-direct`) | Grouped OS, DE/WM, and Hardware sections with CPU temp, Zram, OpenGL, and Vulkan |
| `config-aoi.jsonc` | Compact Minimal | `aoi.png` (`kitty-direct`) | Short lowercase keys (`os`, `ker`, `pkgs`, `sh`, `wm`, `up`, `cpu`, `ram`, `disk`) + color icons |
| `config-pinky.jsonc` | Compact Minimal | `pinky.png` (`kitty-direct`) | Compact layout tuned for `pinky.png` (`23x12`) |
| `config-rio.jsonc` | Compact Minimal | `rio.png` (`kitty-direct`) | Compact layout tuned for `rio.png` (`25x12`) |
| `config-hakuri.jsonc` | Compact Minimal | `hakuri.png` (`kitty-direct`) | Compact layout tuned for `hakuri.png` (`20x10`) |
| `config-mio.jsonc` | Compact Minimal | `mio.png` (`kitty-direct`) | Compact layout tuned for `mio.png` (`28x10`) |
| `config-marin.jsonc` | Compact Minimal | `marin.png` (`kitty-direct`) | Compact layout tuned for `marin.png` (`20x11`) |
| `config-rem.jsonc` | Compact Minimal | `demon-rem.png` (`kitty-direct`) | Compact layout tuned for `demon-rem.png` (`19x10`) |
| `config-emilia.jsonc` | Compact Icon Keys | `emilia.png` (`kitty-direct`) | Nerd Font icon keys with custom hex colors |
| `config-tmux.jsonc` | Tmux ASCII | `ascii.txt` (`file`) | Lightweight ASCII fallback when inside a Tmux session |

<br />

<details>
<summary><strong>Inspect bundled logo assets</strong></summary>

<br />

<table>
  <tr>
    <td align="center" width="25%"><img src="mitsuri.png" alt="mitsuri.png" width="160" /><br /><sub><code>mitsuri.png</code></sub></td>
    <td align="center" width="25%"><img src="aoi.png" alt="aoi.png" width="160" /><br /><sub><code>aoi.png</code></sub></td>
    <td align="center" width="25%"><img src="pinky.png" alt="pinky.png" width="160" /><br /><sub><code>pinky.png</code></sub></td>
    <td align="center" width="25%"><img src="rio.png" alt="rio.png" width="160" /><br /><sub><code>rio.png</code></sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="hakuri.png" alt="hakuri.png" width="160" /><br /><sub><code>hakuri.png</code></sub></td>
    <td align="center" width="25%"><img src="mio.png" alt="mio.png" width="160" /><br /><sub><code>mio.png</code></sub></td>
    <td align="center" width="25%"><img src="marin.png" alt="marin.png" width="160" /><br /><sub><code>marin.png</code></sub></td>
    <td align="center" width="25%"><img src="demon-rem.png" alt="demon-rem.png" width="160" /><br /><sub><code>demon-rem.png</code></sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="emilia.png" alt="emilia.png" width="160" /><br /><sub><code>emilia.png</code></sub></td>
    <td align="center" width="33%"><img src="anya.png" alt="anya.png" width="160" /><br /><sub><code>anya.png</code></sub></td>
    <td align="center" width="33%"><img src="frieren.png" alt="frieren.png" width="160" /><br /><sub><code>frieren.png</code></sub></td>
  </tr>
</table>

</details>

---

## Startup

Automatically choose the ASCII preset inside `tmux` and an image preset in `kitty` or `ghostty`:

</div>

```fish
# ~/.config/fish/config.fish
if set -q TMUX
    fastfetch --config ~/.config/fastfetch/config-tmux.jsonc
else
    fastfetch --config ~/.config/fastfetch/config-aoi.jsonc
end
```

```bash
# ~/.bashrc or ~/.zshrc
if [[ -n "$TMUX" ]]; then
    fastfetch --config ~/.config/fastfetch/config-tmux.jsonc
else
    fastfetch --config ~/.config/fastfetch/config-aoi.jsonc
fi
```

<div align="center">

---

## Setup

Clone the repository to `~/.config/fastfetch`, ensure a Nerd Font and a `kitty-direct`-capable terminal are installed, and run any preset directly:

</div>

```sh
git clone git@github.com:Bimbok/fastfetch.git ~/.config/fastfetch
fastfetch
```

```sh
fastfetch --config ~/.config/fastfetch/config-aoi.jsonc
fastfetch --config ~/.config/fastfetch/config-tmux.jsonc
```

<div align="center">

---

## Ecosystem

| Project | Role | Repository |
| :--- | :--- | :--- |
| **matugen** | Wallpaper-driven Material You theming engine | [Bimbok/matugen](https://github.com/Bimbok/matugen) |
| **hypr** | Native Hyprland Lua configuration | [Bimbok/hypr](https://github.com/Bimbok/hypr) |
| **Tide-island-extended** | Dynamic Island shell, bar, and lockscreen for Wayland | [Bimbok/Tide-island-extended](https://github.com/Bimbok/Tide-island-extended) |
| **fyzenor** | C++17 terminal file manager with Kitty Graphics previews | [Bimbok/fyzenor](https://github.com/Bimbok/fyzenor) |
| **kitty** | Kitty terminal configuration and session layouts | [Bimbok/kitty](https://github.com/Bimbok/kitty) |
| **fish** | Cached Fish shell running fastfetch greetings | [Bimbok/fish](https://github.com/Bimbok/fish) |
| **nvim** | LazyVim-based Neovim configuration | [Bimbok/nvim](https://github.com/Bimbok/nvim) |
| **tmux** | Tmux configuration triggering the ASCII fallback preset | [Bimbok/tmux](https://github.com/Bimbok/tmux) |
| **yazi** | Yazi terminal file manager configuration | [Bimbok/yazi](https://github.com/Bimbok/yazi) |
| **mpv** | Wayland mpv configuration with Tethys OSC | [Bimbok/mpv](https://github.com/Bimbok/mpv) |

---

## License

<sub>Personal configuration; reuse and modify freely.</sub>

</div>
