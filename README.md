<p align="center">
  <img src="./assets/logo.png" alt="YAFM logo" width="256" />
</p>

<h1 align="center">YAFM</h1>

<p align="center">
  Yet Another Fisch Macro
</p>

<p align="center">
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#getting-started">Getting Started</a>
  &nbsp;·&nbsp;
  <a href="#hotkeys">Hotkeys</a>
  &nbsp;·&nbsp;
  <a href="#rod-presets">Rod Presets</a>
  &nbsp;·&nbsp;
  <a href="#contributing">Contributing</a>
  &nbsp;·&nbsp;
  <a href="#license">License</a>
  &nbsp;·&nbsp;
  <a href="https://discord.com/invite/VXXGbUHzKC">Discord</a>
</p>

<p align="center">
  YAFM is a <b>vision-only</b> desktop macro for the Roblox game <b>Fisch</b> (screen reading and standard mouse/keyboard input only, no memory reading or injection).
</p>

## Features

- Vision-only automation for casting, shaking, and reeling with adaptive minigame steering.
- Built-in rod presets, skin support, and shareable community preset packs.
- **Utilities:** Auto Totem, Auto Keeperbound, and Discord Webhooks.
- Live status overlay (**Detailed** and **Simple**), activity log, and `F8` color snapshots.
- Multiple profiles, customizable hotkeys, and built-in update checks.

## Getting Started

1. Download the latest Windows release from [GitHub Releases](https://github.com/janleigh/yafm/releases).
2. Open Roblox and join **Fisch**.
3. Run `yafm.exe`, select your rod preset under **Minigame**, and press `F1` to start.

Configs, profiles, logs (`yafm.log`), and preset packs are stored in `%LOCALAPPDATA%\yafm\`.

## Hotkeys

| Hotkey | Action |
| --- | --- |
| `F1` | Start / stop the macro |
| `F3` | Reload / reset the macro |
| `F4` | Exit YAFM |
| `F8` | Capture a bar snapshot for color picking |

The start/stop, reload, and exit hotkeys can be customized in the app.

## Rod Presets

Community rod and skin preset packs are TOML files that define color targets, tolerances, base rod behavior, and optional capture areas. See [presets/example.toml](presets/example.toml) for a working template.

### Using a preset pack

Open **Minigame -> Preset Packs** in YAFM:

- **Fetch URL**: paste a raw `.toml` URL (for example, `https://raw.githubusercontent.com/janleigh/yafm/master/presets/example.toml`) and click **Fetch Pack**.
- **Import File**: select a local `.toml` file to copy into `%LOCALAPPDATA%\yafm\presets\`.
- **Export Current**: save your current colors and custom capture areas to a local `.toml` pack.

After loading a pack, choose the preset from the **Preset Packs** dropdown to apply it.

### Pack format

- `[pack]`: requires `format_version = 1` and a non-empty `name`.
- `[presets.<id>]`: `<id>` may only use ASCII letters, digits, `_`, or `-`. Requires a non-empty `label`.
- `base_rod`: built-in rod profile to inherit (defaults to `"Default"`).
- Color arrays (`fish_colors`, `bar_left_colors`, `bar_right_colors`, `arrow_colors`, and optional `indicator_colors`) use `0xRRGGBB` hex integers paired with their corresponding tolerance (`0` to `255`).
- Optional fields: `play_minigame`, `indicator_colors`, `indicator_tolerance`, `[presets.<id>.bar_area]`, and `[presets.<id>.progress_area]` (normalized `0.0` to `1.0` coordinates with `left`, `top`, `right`, `bottom`).

### Sharing a preset

Copy [presets/example.toml](presets/example.toml), tune the colors and tolerances for your rod or skin, test it in-game, and open a pull request or issue to share it with the community.

## Contributing

- **Bugs and feature requests**: [Open an issue](https://github.com/janleigh/yafm/issues)
- **Community rod presets**: Copy [presets/example.toml](presets/example.toml), test your colors in-game, and open a pull request to add your pack under `presets/`.
- **Discord server**: [Join the community](https://discord.com/invite/VXXGbUHzKC)

## License

Licensed under the [YAFM Proprietary License](LICENSE.md).
