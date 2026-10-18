# Web Player

The full Cadence app in your browser at **`https://your-domain/app`**. It has the same interface as the desktop app and is built from the same code.

## Signing in

The first visit opens the setup wizard. Sign in with your password, use **Sign in with ...** if [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]] is set up, create an account if sign-up is open, or enter the setup code on a brand-new server. The browser remembers your session.

## What works

- Browse and search your [[Library and Playback|Library-and-Playback]]: server music, Spotify and Apple Music.
- Play music files from your server, with seeking.
- Spotify playback through Spotify's Web Playback SDK (Premium; desktop browsers).
- Apple Music through MusicKit JS (needs the server's Apple key).
- [[Listening History]] synced with your account.
- Queue, shuffle, repeat and volume.

## Differences from the desktop app

| | Web | Desktop |
| --- | --- | --- |
| Local files on your computer | No | Yes |
| Server address | Fixed (the site you're on) | Any server |
| Where sign-in tokens are kept | Browser storage | OS keychain (encrypted) |
| Window controls | The browser's | Custom title bar |

## Spotify in the browser

Add `https://your-domain/app/spotify/callback` as a Redirect URI in your Spotify developer app, next to the desktop one. See [[Spotify]].

## Phones

The web player works in mobile browsers, but Spotify's in-browser player isn't supported on iPhone. On iOS, use **Share → Add to Home Screen** for an app-like icon.

## How it's served

The server's Docker image builds the web player (`npm run build:web` in `apps/desktop`) into `/app/web` and serves it at `/app`, sending `index.html` for any app route. In the browser, `src/platform/webHost.ts` stands in for the desktop's `window.host` bridge. Sign-in uses full-page redirects back to `/app/auth/callback` and `/app/spotify/callback`.
