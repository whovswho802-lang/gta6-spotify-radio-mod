# GTA VI Spotify Radio Mod

A VIper mod for GTA VI that links your Spotify account to the in-game car radio. Listen to your Spotify playlists while driving in Vice City.

## How it works

This mod ships as two pieces that communicate via files:

1. **`viper_spotify_radio.dll`** — runs inside GTA VI. Watches your vehicle and radio wheel, auto-plays/pauses Spotify, displays "Now Playing" notifications, and provides an in-game menu (F3), hotkeys, and console commands.

2. **`viper-spotify-bridge.exe`** — companion process that handles Spotify OAuth 2.0 (PKCE, no client secret needed) and talks to the Spotify Web API to control your Spotify Desktop/Web/Mobile player.

By default (Radio OFF = Spotify mode), tuning the in-game radio wheel to OFF starts Spotify so GTA's radio never talks over your music. Switching to a GTA station or stepping out pauses Spotify automatically.

> **Note:** Spotify Web API requires **Spotify Premium** for remote playback control (play/pause/skip/volume/playlists).

## Requirements
- GTA VI (Xbox Series build 1.0.2.1) on PC
- [VIper](https://gitlab.com/viper-mods-group/viper) v0.2.12+
- Spotify Premium account
- Rust toolchain (for building)

## Setup

### 1. Create a Spotify App (one-time)
1. Open [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) → Create app
2. Set Redirect URI to: `http://127.0.0.1:8888/callback`
3. Check **Web API** under "Which API/SDKs"
4. Copy the **Client ID**

### 2. Build
```sh
# Build the in-game mod DLL
cd spotify-radio && cargo build --release
# -> target/x86_64-pc-windows-msvc/release/viper_spotify_radio.dll

# Build the companion bridge
cd spotify-radio-bridge
cargo build --release --target x86_64-pc-windows-gnu
# -> target/x86_64-pc-windows-gnu/release/viper-spotify-bridge.exe
```

### 3. Install & Run
1. Copy `viper_spotify_radio.dll` (and optionally `viper-spotify-radio.toml`) into `<game folder>\mods\`
2. Copy `viper-spotify-bridge.exe` into `<game folder>\`
3. Open Spotify on your PC/phone/web and start any track once
4. Run the bridge with your Client ID:
   ```
   viper-spotify-bridge.exe --client-id YOUR_CLIENT_ID
   ```
5. Your browser opens to authorize. After that, tokens are saved — just double-click the bridge next time.
6. Run `viper.exe` to play the game

## Controls
| Action | Default Key |
|---|---|
| Open Spotify Radio Menu | `F3` |
| Play / Pause | `Ctrl+Shift+Space` |
| Next Track | `Ctrl+Right` |
| Previous Track | `Ctrl+Left` |
| Volume Up (+10%) | `Ctrl+Up` |
| Volume Down (-10%) | `Ctrl+Down` |

All keys can be rebound in `mods\viper-spotify-radio.toml`.

## Console Commands
With viper_console installed:
- `spotify_status`, `spotify_play`, `spotify_pause`, `spotify_toggle`
- `spotify_next`, `spotify_prev`, `spotify_vol <0-100>`, `spotify_mode <off|station|vehicle|always|manual>`, `spotify_playlist <number>`

## Credits
- **VIper modding framework** by [viper-community](https://gitlab.com/viper-mods-group/viper) (GPL-3.0) — the mod loader, Rust SDK, and patcher
- **VIctory** (Xbox emulator) by [Marvisak](https://github.com/Marvisak/VIctory) and [trustno1-coder](https://github.com/trustno1-coder/VIctory-NVIDIA)
- **Spotify Web API** by Spotify
- **GTA VI** by Rockstar Games / Take-Two Interactive


## Support

If you enjoy this mod, consider supporting the development:

[![Donate](https://img.shields.io/badge/Donate-Streamlabs-blue?style=for-the-badge&logo=streamlabs)](https://streamlabs.com/drtai007/tip)

**Tip link:** https://streamlabs.com/drtai007/tip

## License
GPL-3.0-or-later (same as VIper)

## Note
This is a copy of the example mod from the VIper repository, shared here for convenience. The original is at [gitlab.com/viper-mods-group/viper](https://gitlab.com/viper-mods-group/viper).
