# Twitch Webcam Border Overlay

A browser-source overlay that glows when you speak.

## Setup in OBS

1. Add a **Browser Source**
2. Set URL to your GitHub Pages URL (e.g. `https://yourusername.github.io/twitch-overlay/`)
3. Match the size to your webcam source (e.g. **1280 × 720**)
4. Check **"Control audio via OBS"** (so the overlay can hear your mic without a separate permission dialog)
5. Place the browser source **above** your webcam layer

> **Local testing:** Open `index.html` directly in Chrome/Edge. Click "Click to enable mic detection" if prompted.

## Customisation

All visual settings live in the `:root` CSS block near the top of `index.html`:

| Variable | Default | Description |
|---|---|---|
| `--border-color` | `#a855f7` | Idle border colour |
| `--glow-color` | `#d946ef` | Glow colour when talking |
| `--border-width` | `4px` | Border line thickness |
| `--border-radius` | `18px` | Corner rounding |
| `--glow-blur-active` | `28px` | How big the glow gets |

Audio sensitivity is in the `CONFIG` object in the `<script>` tag:

| Key | Default | Description |
|---|---|---|
| `threshold` | `0.012` | Lower = more sensitive |
| `holdMs` | `180` | How long glow stays after you stop talking (ms) |
| `showMeter` | `false` | Set to `true` to show a level meter for calibration |

## Hosting on GitHub Pages

1. Create a new GitHub repo
2. Push this folder's contents to the `main` branch
3. Go to **Settings → Pages → Source → main / root**
4. Use the generated URL as your OBS Browser Source URL
