# Getting Started

Three steps: run the server, claim it, listen.

## What you need

- A Linux machine with a public IP (any small VPS is plenty).
- A domain or subdomain with a DNS **A record** pointing at that IP, e.g. `music.example.com`.
- Ports **80** and **443** open.

You **don't** need music files. Spotify and Apple Music work without any.

## 1. Run the server

SSH in and run:

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash
```

This installs Docker if needed (it asks first), downloads Cadence to `~/cadence-music` and starts the setup wizard. Press Enter to accept the defaults. At the end it prints a **one-time setup code**.

More detail: [[Self-Hosting]].

## 2. Claim your server

Open `https://your-domain/app`, enter the setup code, and pick your admin username and password. The code works once, so nobody who finds your server first can take it over.

## 3. Listen

- **In a browser:** `https://your-domain/app`. See [[Web Player]].
- **On Windows:** install [Cadence-Setup.exe](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe).
- **On a Mac:** download the [Apple Silicon](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-arm64.dmg) or [Intel](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-x64.dmg) disk image. The first launch needs right-click → Open.

The app's first-run wizard connects to your server. See [[Desktop App]].

Then connect [[Spotify]] and/or [[Apple Music]], and invite people from the [[Admin Panel]].
