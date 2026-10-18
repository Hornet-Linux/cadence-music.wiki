# Desktop App

A Windows app built with Electron. It also builds for Linux and macOS.

## Install

Download **[Cadence-Setup.exe](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe)** and run it. It installs for your user and adds Start menu and desktop shortcuts named **Cadence**. Installing a newer version over an old one updates it.

## First-run wizard

It opens automatically, or from **Settings → About → Run setup again**. Each page comes from a plugin, and you can skip any of them:

1. **Server:** enter your domain and click **Connect**. Then sign in, create an account, or enter the setup code on a new server.
2. **Spotify:** paste the Client ID (already filled in if your server or your account has one) and connect.
3. **Apple Music:** connect, if your server has an Apple key.

## Features

- Plays **local files** on your PC, even without a server.
- Your **server library**, **Spotify** liked songs and **Apple Music** library side by side, in one queue.
- DRM playback for Spotify and Apple Music through castlabs Electron (Widevine).
- Sign-in tokens encrypted with the OS keychain (Windows DPAPI).
- Searchable settings with a panel for each plugin, and a **Plugins** page to turn them on and off.
- Frameless window with its own title bar.

## Spotify sign-in

Uses `http://127.0.0.1:43821/callback`, which must be registered in your Spotify app. Port 43821 must be free while you sign in. See [[Spotify]].

## DRM signing

Spotify and Apple Music only allow playback in Widevine **VMP-signed** builds. The release build signs itself when the `EVS_ACCOUNT_NAME` and `EVS_PASSWD` repository secrets (a castlabs EVS account) are set. Unsigned builds still install, but streaming playback may be refused.
