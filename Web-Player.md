# Web Player

The full Cadence app, in your browser, at **`https://your-domain/app`**. Nothing to install. It's the same interface as the desktop app, built from the same code, and your server serves it.

## Opening it

Type your server's address followed by `/app` into any modern browser: Chrome, Edge, Firefox, Safari, on a computer or a phone. For example `https://music.example.com/app`. (`/app` without the slash redirects to `/app/`; both work.)

Bookmark it. On a phone you can add it to the home screen for an app-like icon:

- **iPhone/iPad (Safari):** tap the Share button → **Add to Home Screen**. (For background playback and lock-screen controls, the [[iOS App]] is better.)
- **Android (Chrome):** menu (⋮) → **Add to Home screen** / **Install app**.

## Signing in

The first visit opens the setup wizard with the **Connect your server** step already pointed at the server you're on. What you see there depends on the server:

| The server… | You see |
| --- | --- |
| is brand new (no accounts yet) | A form for the **setup code**, admin username and password. See [[Getting Started]]. |
| has single sign-on | A **Sign in with …** button (e.g. *Sign in with Authentik*). Clicking it sends you to your provider and back. |
| has password accounts | **Username** and **Password** fields and a **Sign in** button. |
| allows sign-up | A **New here? Create an account** link. With invite-only sign-up it also asks for the invite code. |

The browser remembers your session (90 days of inactivity before it expires), so you won't sign in again on the next visit. **Sign out** is at the bottom of the Settings window, on your account.

The wizard's remaining steps (Spotify, Apple Music) can be skipped and done later from **Settings** (the gear at the bottom of the left rail).

## What you can do

Everything the desktop app does except play files from your own computer:

- Browse **Home**, **Search**, **Library** and **Liked Songs** (the four icons at the top of the left rail), plus one page per source: **Server**, **Spotify**, **Apple Music**. See [[Library and Playback]].
- Play music files from your server, with instant seeking.
- Play **Spotify** (Premium, desktop browsers only; see below) and **Apple Music** (needs the server's key).
- **Like** songs and build **playlists** that follow you to every device. See [[Liked Songs and Playlists]].
- Queue, shuffle, repeat, volume, keyboard shortcuts, and your [[Listening History]].
- Change the look under **Settings → Appearance**.

## Differences from the desktop app

| | Web player | Desktop app |
| --- | --- | --- |
| Files on your own computer | No | Yes (**Local Files** page) |
| Which server | Always the one serving the page | Any server you type in |
| Where your sign-in is kept | The browser's storage for that site | Encrypted with the operating system's keychain |
| Spotify sign-in | Redirects to Spotify and back in the same tab | Opens your browser; the app listens on `127.0.0.1:43821` |
| Window controls | The browser's | Its own title bar (Windows) / native buttons (macOS) |
| Back / forward | The arrows in the app's top bar, `Alt+←/→` | Same |
| Updates | Automatic: whatever your server serves | Install a new version |

## Spotify in the browser

Spotify plays through Spotify's Web Playback SDK, which works in **desktop** Chrome, Edge, Firefox and Safari, and needs Premium. The SDK isn't supported in iPhone/iPad browsers or in the iOS app's web view, so there Spotify songs show up in your library but won't play.

For the sign-in redirect to come back to the web player, your Spotify developer app needs `https://your-domain/app/spotify/callback` as a Redirect URI (next to the desktop app's `http://127.0.0.1:43821/callback`). See [[Spotify]].

Heads-up on shared computers: signing out of Cadence in the browser doesn't currently disconnect Spotify in that browser. Click **Disconnect** under **Settings → Spotify** first. See [[Known Issues]].

## Phones and tablets

The layout adapts to small screens. The web player works in mobile browsers for your server's files and Apple Music; the limitation is Spotify (above). Mobile browsers also pause audio when you leave the page or lock the phone, which is why the [[iOS App]] exists.

## How it's served

The server's Docker image builds the web player (`npm run build:web` in `apps/desktop`) into `/app/web` and serves it at `/app`. Any path under `/app/` that isn't a real file gets `index.html`, so in-app routes and the sign-in callbacks (`/app/auth/callback`, `/app/spotify/callback`) load the app. Static assets are cached for a year (their names change with every build); `index.html` is never cached, so a server update shows up on the next reload.

In the browser, `src/platform/webHost.ts` stands in for the desktop's `window.host` bridge: sign-ins use full-page redirects with PKCE, secrets go to `localStorage`, and window controls do nothing. The iOS app loads this same page in a web view and adds a tiny bridge for its **Change server** button.
