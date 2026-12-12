# ClearVision Frosted

A Discord theme for Vencord and BetterDiscord. It is [ClearVision v7](https://github.com/ClearVision/ClearVision-v7) with a set of overrides for a frosted-glass look.

## Install

Vencord:

1. Download `ClearVision-Frosted.theme.css`.
2. Put it in `%APPDATA%\Vencord\themes\` (Vesktop: `%APPDATA%\vesktop\themes\`).
3. Settings > Vencord > Themes, enable it.

Or, without downloading, add this link under Themes > Online Themes:

```
https://raw.githubusercontent.com/JP-mercier/clearvision-frosted/main/ClearVision-Frosted.theme.css
```

BetterDiscord: put the file in `%APPDATA%\BetterDiscord\themes\` and enable it under Settings > Themes.

Only enable one ClearVision-based theme at a time.

## What it changes

On top of ClearVision v7:

- Accent color (buttons, pills, badges, selected items) is a translucent gray, `rgba(200, 200, 200, 0.2)`.
- Places where ClearVision draws the accent color as text or icons use a solid light gray instead, so that text stays readable.
- Read channels are dimmed, unread channels are white.
- A voice channel with people in it gets a dark box behind it, so names stay readable on the background image.
- The "NEW" pill at the top or bottom of the server list and the "NEW UNREADS" / "NEW MENTIONS" bar in the channel list get a near-solid dark background.
- Links are a lighter blue (`#4da6ff`), the speaking ring is green.
- Thin translucent scrollbars and a light blur behind scroll areas.

## Configuration

Edit the variables in the `:root` block at the top of the file:

| Variable | Default | What it does |
|---|---|---|
| `--background-image` | an imgur link | Background image. Replace it with your own image URL. |
| `--background-filter` | `blur(3px) brightness(0.9)` | Blur and darkening on the background. |
| `--main-color` | `rgba(200, 200, 200, 0.2)` | Accent background. Keep it translucent: ClearVision uses it as a background in many places. |
| `--accent-text` | `#d4d4d8` | Solid color used where the accent is text or icons. |
| `--channel-unread` / `--channel-normal` | `#ffffff` / `rgba(255, 255, 255, 0.55)` | Unread and read channel names. |
| `--background-shading-percent` | `90%` | How dark the panels are over the background. |

Per Discord theme (Light, Ash, Dark, Onyx), the panel shading and text colors are in the blocks at the end of the file.

## Limitations

- The base theme is loaded from `clearvision.github.io` at startup. If that site is down, only the overrides apply.
- The background and the home icon are external links (imgur and gibbu's FrostedGlass repo). If either goes away, replace the URL.
- Some overrides target Discord's hashed class names (for example `.header_6zZYhF`). Discord renames these between builds, and those rules stop applying until the selectors are updated. The voice channel box and the unread pills use partial class matches and should survive renames.
- Client mods are against Discord's Terms of Service. Use at your own risk.

## License

MIT for the overrides in this repo, see `LICENSE`.

ClearVision v7 is by the ClearVision Team under the Apache-2.0 license. It is not included here: the theme loads it from the ClearVision site. The background image and the home icon belong to their respective owners and are not included either.
