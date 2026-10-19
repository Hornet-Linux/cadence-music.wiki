# iOS App

Cadence on iPhone and iPad. The app is a small native shell around your server's web player: you enter your server's address once, sign in, and it keeps playing when you lock the phone, with controls on the lock screen and in Control Center.

It isn't on the App Store. You install it yourself ("sideload") with a free Apple ID, no $99/year developer account needed. This page is the install guide for people who just want to use it. To build it from source and run it from Xcode, see [[iOS App with Xcode]].

## What you need

- An iPhone or iPad on **iOS 16 or later**.
- A Windows PC or a Mac with a USB cable to the phone, for the install (and for re-signing every 7 days; see below).
- An **Apple ID** (the one you use for the App Store is fine).
- A running Cadence server; the app has nothing to play without one. See [[Getting Started]].

## 1. Download the app

Get **Cadence.ipa** from the [latest release](https://github.com/Hornet-Linux/cadence-music/releases/latest) on GitHub (direct link: [Cadence.ipa](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence.ipa)). An `.ipa` is an iOS app package, like an `.exe` installer on Windows.

## 2. Install it with Sideloadly (Windows or Mac)

[Sideloadly](https://sideloadly.io) is a free tool that signs an app with your Apple ID and installs it.

1. Install Sideloadly. On Windows it also needs **iTunes** (the version from Apple's website, not the Microsoft Store one) or Apple's device drivers; Sideloadly's installer tells you.
2. Plug your iPhone into the computer and unlock it. If the phone asks **Trust This Computer?**, tap **Trust** and enter your passcode.
3. Open Sideloadly. Your phone's name should appear in the device dropdown.
4. Drag **Cadence.ipa** into Sideloadly (or click the IPA icon and pick it).
5. Enter your **Apple ID** email, click **Start**, and enter your Apple ID password when asked. Sideloadly sends it to Apple to create a free signing certificate; you may be asked for a two-factor code.
6. Wait for *Done*. Cadence appears on your home screen.

**Alternative: AltStore.** Install [AltServer](https://altstore.io) on your computer and AltStore on the phone following their guide, then on the phone open AltStore → **My Apps** → **+** and pick `Cadence.ipa` (AirDrop or save it to Files first). AltStore's advantage: it re-signs apps automatically while AltServer runs on your computer on the same Wi-Fi.

## 3. Trust the app on the phone

The first time you open it, iOS says *Untrusted Developer*.

1. Go to **Settings → General → VPN & Device Management**.
2. Under *Developer App*, tap your Apple ID, then **Trust "…"**, then **Trust** again.
3. On iOS 16 and later, also turn on **Settings → Privacy & Security → Developer Mode**. The phone restarts; after it comes back, confirm **Turn On**. (If the Developer Mode switch isn't visible, open Cadence once first, or connect the phone to Sideloadly again.)

## 4. Connect to your server

Open Cadence. It shows a single field: **Enter the address of your Cadence server.** Type it, e.g. `music.example.com`, and tap **Connect**. The app checks that `https://music.example.com/app` answers and then shows the web player. Sign in like you would in a browser (see [[Web Player]]).

- You can type `http://…` for a server on your home network without HTTPS; the app allows plain http and local addresses. Anything over the internet should be https.
- To switch to another server later: in the app, open **Settings → Server** and tap **Change server**. (Or reinstall; the address is the only thing the shell itself stores.)

Your sign-in is kept between launches, and your likes, playlists and history are the same as on your other devices because they come from the server.

## Free Apple ID limits

- Apps signed with a free Apple ID **stop opening after 7 days**. To keep going, re-sign before then: with Sideloadly, plug in and install the same `Cadence.ipa` again (your sign-in and server address are kept); with AltStore it happens automatically over Wi-Fi while AltServer runs. A paid Apple Developer account extends this to a year.
- At most **3 sideloaded apps** on a device at once, and **10 app IDs per 7 days**.

## What works and what doesn't

| | |
| --- | --- |
| Your server's files, with seeking | Yes |
| Background playback, lock screen, Control Center, headphone buttons | Yes |
| Password and single sign-on | Yes |
| Liked songs, playlists, history | Yes, synced through your server |
| Apple Music | Yes, if your server has a MusicKit key ([[Apple Music]]); Apple's sign-in opens in a sheet |
| Spotify | **No playback.** Spotify's Web Playback SDK isn't supported in iOS web views. Your Spotify library still shows up. |
| Files on the phone | No |

## Updating

The app shows your server's web player, so **updating the server** is what gets you new features and fixes; the shell itself rarely changes. When a release notes say the iOS shell changed, install the new `Cadence.ipa` the same way as the first time.

## Troubleshooting

- **"Reached the server, but it has no web player at /app."** The address points at something that isn't a Cadence server, or your server's web player isn't installed. Check `https://your-domain/app` in a browser.
- **"Couldn't reach the server."** Typo in the address, no internet, or the server is down. Try the address in Safari.
- **The app won't open after a week.** The free signature expired; re-sign it (above).
- **No sound when the screen locks.** Make sure you installed the app from this project's `.ipa` (background audio is part of it) and that playback had already started before locking.
- **Sideloadly says the Apple ID can't be used / too many apps.** You've hit the 3-app or 10-ID limit. Remove another sideloaded app or wait a week.
