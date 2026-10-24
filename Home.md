# Cadence

**Cadence** is a music player you own end to end: apps for your computer, your browser and your phone, backed by a small server you host yourself. Your own music files, Spotify and Apple Music show up in one library and play in one queue, and your likes, playlists and listening history follow you to every device.

It's **plugin-first**: the app is a clean player shell, and nearly everything else (where music comes from, sign-in, service connections) is a plugin, on both the apps and the server.

This wiki is written for people who have never hosted anything before. Every guide spells out what to type, what you should see, and what to do when you don't.

## The pieces

| Piece | What it is | Guide |
| --- | --- | --- |
| **Server** | One Docker container on a cheap Linux VPS or a home server. Accounts, sign-in (password or single sign-on), listening history, likes and playlists, an optional music-file library, and the web pages below. | [[Self-Hosting]] |
| **Web player** | The full app in any browser at `https://your-domain/app`. | [[Web Player]] |
| **Desktop app** | Windows (`Cadence-Setup.exe`) and macOS (`.dmg`). The same app, plus files on your computer and DRM playback for Spotify/Apple Music. | [[Desktop App]] |
| **iOS app** | iPhone and iPad, sideloaded with a free Apple ID. Background playback and lock-screen controls. | [[iOS App]] |
| **Admin panel** | `https://your-domain/admin`: manage people, sign-up and the library. | [[Admin Panel]] |
| **Landing page** | `https://your-domain/`: where people create accounts when you allow it. | [[Accounts and Sign-in]] |

## Start here

1. **[[Getting Started]]** — from zero to listening, step by step.
2. Then connect **[[Spotify]]** and/or **[[Apple Music]]**, and invite people from the **[[Admin Panel]]**.

## All pages

**Start**
- [[Getting Started]] — the walkthrough
- [[Self-Hosting]] — the installer, the wizard question by question, HTTPS, music files, updating, backups
- [[Configuration]] — every setting in `.env`

**Using Cadence**
- [[Web Player]] · [[Desktop App]] · [[iOS App]]
- [[Library and Playback]] — pages, queue, player bar, shortcuts
- [[Liked Songs and Playlists]]
- [[Listening History]]
- [[AI DJ]] — a personal DJ (an alternative to Spotify's DJ X) powered by Ollama running on your server or computer

**People**
- [[Accounts and Sign-in]] — kinds of accounts, sign-up modes, sessions
- [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]] — Authentik, Keycloak and others
- [[Admin Panel]]

**Services**
- [[Spotify]] — creating the free developer app, connecting, what works where
- [[Apple Music]] — the MusicKit key and connecting

**Under the hood**
- [[Architecture]] · [[Plugins]] · [[Server API]] · [[Security]]
- [[iOS App with Xcode]] — building and running the iOS app from source

**Help**
- [[Troubleshooting]] · [[Known Issues]] · [[Development]]

## Links

- **Download:** [Windows](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe) · [Mac, Apple Silicon](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-arm64.dmg) · [Mac, Intel](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-x64.dmg) · [iPhone/iPad (.ipa)](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence.ipa)
- **Install the server:** `curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash`
- **Releases:** https://github.com/Hornet-Linux/cadence-music/releases
- **Issues:** https://github.com/Hornet-Linux/cadence-music/issues
- **Source:** https://github.com/Hornet-Linux/cadence-music
