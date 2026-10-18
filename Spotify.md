# Spotify

Your Spotify liked songs in Cadence, playing inside the app. **Playback needs Spotify Premium.**

Cadence uses Spotify's official Web API and Web Playback SDK through a Spotify developer app that you create (free). Each person signs in to Spotify themselves.

## Create the Spotify app

1. Go to the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and click **Create app**.
2. Add both Redirect URIs:
   - `http://127.0.0.1:43821/callback` (Windows app)
   - `https://your-domain/app/spotify/callback` (web player)
3. Select **Web API** and **Web Playback SDK**.
4. Under **User Management**, add the email of every Spotify account that will use it. Apps Spotify hasn't reviewed are limited to a short allowlist, which is fine for a household.
5. Copy the **Client ID**.

## Give Cadence the Client ID

Pick one:

- **For everyone on the server:** `SPOTIFY_CLIENT_ID=...` in `deploy/.env` (or in `setup.sh`).
- **Just for you:** paste it in **Settings → Spotify** in any app and connect. It's saved to your Cadence account, so your other devices fill it in automatically.

If both are set, the server's ID is used.

## Connect

**Settings → Spotify → Connect Spotify**, then approve in the browser. Your liked songs appear in the library.

## Notes

- Spotify sign-in tokens stay on each device; only the Client ID syncs.
- Desktop: port 43821 must be free during sign-in. Spotify's long-lived token never leaves the app's main process; the interface only gets short-lived ones.
- Desktop playback needs a VMP-signed build (see [[Desktop App]]).
- Spotify playback doesn't work in mobile browsers on iPhone.
