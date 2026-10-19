# Desktop App

The Cadence app for **Windows** and **macOS**. It plays files from your computer, your server's library, Spotify and Apple Music, all in one place, and it works without a server at all.

## Installing on Windows

1. Download **[Cadence-Setup.exe](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe)**.
2. Run it. Windows SmartScreen may show *"Windows protected your PC"* because the installer isn't signed with a paid certificate. Click **More info**, then **Run anyway**.
3. The installer asks where to put the app (the default under your user profile is fine) and adds **Cadence** to the Start menu and the desktop.
4. Open **Cadence** from the Start menu.

Installing a newer version over an old one updates it; your settings and sign-ins stay.

To uninstall: **Settings → Apps → Installed apps → Cadence → Uninstall**, like any program.

## Installing on macOS

1. Download the disk image for your Mac. Not sure which? Apple menu → **About This Mac**: *Chip: Apple M1/M2/M3/M4…* means Apple Silicon; *Processor: Intel…* means Intel.
   - **Apple Silicon:** [Cadence-mac-arm64.dmg](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-arm64.dmg)
   - **Intel:** [Cadence-mac-x64.dmg](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-x64.dmg)
2. Open the `.dmg` and drag **Cadence** into the **Applications** folder.
3. **The first launch needs one extra step.** The app isn't notarized by Apple (that needs a paid developer account), so macOS blocks a normal double-click with *"Cadence can't be opened"* or *"is damaged"*. Do either:
   - In Applications, **right-click (or Control-click) Cadence → Open**, then click **Open** in the dialog; or
   - Try to open it normally, then go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the message about Cadence.

   After the first time it opens normally.
4. Eject the disk image.

On a Mac the window has the usual red/yellow/green buttons. Everything else is the same as on Windows.

## The first-run wizard

It opens the first time you start the app. Every step is optional: **Skip setup** at the bottom left leaves the wizard, and **Settings → About → Run setup** brings it back any time.

1. **Welcome.** Click **Get started**.
2. **Connect your server.** Type your server's address, e.g. `music.example.com` (with or without `https://`), and click **Connect**. A dot next to the field turns green with *Connected to cadence-server 0.2.0* when the server answers. Then sign in: with your **username and password**, with the **Sign in with …** button if your server has single sign-on, with **New here? Create an account** if sign-up is open, or with the **setup code** if the server is brand new. **No server?** Click **Next** to skip; Spotify, Apple Music and local files work without one.
3. **Connect Spotify.** If your server provides a Spotify app ID, the field is already filled; click **Connect Spotify** and approve in your browser. Otherwise follow the short on-screen steps to create a free Spotify developer app and paste its Client ID. Details: [[Spotify]].
4. **Connect Apple Music.** Only possible when your server has an Apple Music key. Click **Connect Apple Music** and sign in with your Apple ID in the window that opens. Details: [[Apple Music]].
5. **You're all set.** Click **Start listening**.

## Finding your way around

- **Left rail (top to bottom):** Home, Search, Library, Liked Songs; then a page per source: Server, Spotify, Apple Music, Local Files; and Settings (gear) at the bottom. Hover an icon for its name.
- **Top bar:** back and forward arrows (also `Alt+←` / `Alt+→` and the extra buttons on a mouse), and on Windows the minimise/maximise/close buttons.
- **Bottom bar:** what's playing (with a heart to like it), shuffle, previous, play/pause, next, repeat, the seek bar, the queue button and the volume.

The pages themselves are described in [[Library and Playback]] and [[Liked Songs and Playlists]].

## Local Files

Click **Local Files** in the rail, then **Add files** and pick any number of audio files from your computer (MP3, FLAC, M4A, OGG, WAV, …). They appear in that page, in **Library** under *Local files*, and in **Search**, and play through the same player as everything else, so you can mix them into a queue with Spotify or server tracks.

Local files are kept for the current run of the app: after you quit and reopen, add them again. Nothing is uploaded anywhere; they never leave your computer.

## Settings

Open with the gear at the bottom of the rail, or close with **Esc**. The search box at the top finds any setting by name. The sections:

**Preferences**

- **Playback:** what double-clicking a song does (*Play now* or *Add to queue*); whether the app *resumes your last queue* on start-up or starts empty; *Pause on device change* (pauses when you unplug headphones or the audio output switches).
- **Appearance:** the **accent colour** (*From artwork* follows the playing track's cover; or Violet, Rose, Ember, Lime, Ocean); **Ambient background** (tints the window with colours from the artwork); **Reduce motion** (turns off animations).

**Services** (one panel per plugin that has settings)

- **Server:** address, connection status, sign-in/out, **Rescan library** for admins, and a warning if the server uses plain `http`.
- **Spotify:** Client ID, connect/disconnect, reload liked songs; shows whether the account is Premium.
- **Apple Music:** connect/disconnect, reload library.

**Application**

- **Plugins:** every plugin with its version, description, the capabilities it was granted, and a switch to turn it off or on. See [[Plugins]].
- **About:** the version, **Run setup** (the wizard again), **Clear** the listening history stored on this computer (doesn't touch the server), and the list of keyboard shortcuts.

At the bottom of the settings sidebar is your account (name and `@username`) with a **Sign out** button, or *Not signed in* if you haven't connected a server.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Space` | Play / pause (when you're not typing in a text field) |
| `Ctrl + →` / `Ctrl + ←` (`⌘` on Mac) | Next / previous track |
| `Ctrl + ↑` / `Ctrl + ↓` | Volume up / down |
| `Alt + ←` / `Alt + →` | Back / forward between pages |
| `Enter` on a highlighted song | Play it |
| `Esc` | Close Settings or a menu |
| Scroll wheel over the volume slider | Nudge the volume |

The app also reports what's playing to the operating system's media controls, so keyboard media keys and the Windows/macOS now-playing overlays work.

## How it works (for the curious)

- Built with **castlabs Electron**, a build of Electron that includes Widevine DRM so Spotify and Apple Music can play inside the app.
- Your sign-in tokens are encrypted at rest with the operating system's keychain (Windows DPAPI / macOS Keychain). Spotify's long-lived token lives in the app's main process only; the interface gets short-lived ones.
- Spotify sign-in opens your default browser and listens on `http://127.0.0.1:43821/callback` for the answer, so that port must be free during sign-in. Server single sign-on works the same way on a random port.
- **DRM signing:** Spotify and Apple Music only allow playback in builds that are Widevine **VMP-signed**. The official release builds are signed when the maintainers' castlabs EVS credentials are present in CI. A build you make yourself without them installs and runs, but the streaming services may refuse to play.

More detail in [[Architecture]].
