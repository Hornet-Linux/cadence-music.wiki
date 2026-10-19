# Cadence

**Cadence** is a music player you own end to end: a desktop app and a web player, backed by a server you host yourself. Your own music files, Spotify and Apple Music show up in one library and play in one queue.

It's **plugin-first**: the app is a clean player shell, and nearly everything else (where music comes from, sign-in, service connections) is a plugin.

## The pieces

| Piece | What it is |
| --- | --- |
| **Server** | One Docker container on your VPS or home server. Accounts, sign-in (password or SSO), listening history, an optional music-file library, and the web pages below. |
| **Web player** | The full app in a browser at `https://your-domain/app`, like open.spotify.com. |
| **Desktop app** | Windows (`Cadence-Setup.exe`) and macOS (`.dmg`). The same app, plus DRM playback for Spotify/Apple Music and local files on your computer. |
| **Admin panel** | `https://your-domain/admin`: manage people, sign-up and the library. |
| **Landing / sign-up page** | `https://your-domain/`: lets people create accounts when you allow it. |

## Start here

- New? → [[Getting Started]]
- Running the server → [[Self-Hosting]] · [[Configuration]]
- Using it → [[Web Player]] · [[Desktop App]] · [[iOS App with Xcode]] · [[Library and Playback]] · [[Listening History]]
- People and access → [[Accounts and Sign-in]] · [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]] · [[Admin Panel]]
- Streaming services → [[Spotify]] · [[Apple Music]]
- Under the hood → [[Architecture]] · [[Plugins]] · [[Server API]] · [[Security]]
- Problems → [[Troubleshooting]] · [[Known Issues]]
- Contributing → [[Development]]

## Links

- **Download:** [Windows](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe) · [Mac, Apple Silicon](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-arm64.dmg) · [Mac, Intel](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-x64.dmg)
- **Releases:** https://github.com/Hornet-Linux/cadence-music/releases
- **Issues:** https://github.com/Hornet-Linux/cadence-music/issues
