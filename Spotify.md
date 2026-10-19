# Spotify

See your Spotify liked songs inside Cadence and play them there, mixed with everything else. Cadence uses Spotify's **official** Web API and Web Playback SDK, so it's the real Spotify stream and your account stays in good standing.

**Playback needs Spotify Premium.** Free accounts can connect and see their liked songs, but Spotify doesn't allow Free playback in third-party apps.

## Why you need a "developer app" (and why it's free)

Spotify requires every program that talks to it to be registered as a *Spotify app* with a **Client ID**. Creating one takes five minutes on Spotify's developer website and costs nothing. Apps that Spotify hasn't reviewed are limited to a small list of allowed Spotify accounts (which you manage), which is plenty for a household.

You only do this **once per server**: put the Client ID in the server and everyone who signs in gets it automatically. Each person still signs in to Spotify with their own account; the Client ID identifies the Cadence installation, not a user. It's not a secret.

## Step 1: Create the Spotify app

1. Go to the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and log in with your normal Spotify account. The first time, accept the developer terms.
2. Click **Create app** and fill in:
   - **App name:** `Cadence` (anything you like)
   - **App description:** `Personal music player`
   - **Redirect URIs** — add **both**, one at a time, clicking **Add** after each:
     - `http://127.0.0.1:43821/callback` (for the desktop app)
     - `https://music.example.com/app/spotify/callback` (for the web player; use your own domain)
   - **Which API/SDKs are you planning to use?** tick **Web API** and **Web Playback SDK**.
3. Accept the terms and click **Save**.
4. On the app's page, click **Settings**. Copy the **Client ID** (32 letters and numbers). You don't need the client secret; Cadence never uses it.
5. Still in Settings, open **User Management** and add the **name and email of every Spotify account** that will use Cadence, yours included. This is the allow-list; a Spotify account that isn't on it gets an error at sign-in. Up to 25 people.

## Step 2: Give Cadence the Client ID

Pick one:

- **For everyone on your server (recommended):** on the server, re-run `~/cadence-music/deploy/setup.sh` and answer **y** to *Share a Spotify app ID with everyone who uses this server?*, or add `SPOTIFY_CLIENT_ID='…'` to `deploy/.env` and run `docker compose up -d`. From then on, the Spotify field in every app is pre-filled for anyone signed in to your server.
- **Just for you:** paste the Client ID into **Settings → Spotify** in any app. It's saved to your Cadence account, so your other devices fill it in too.

If both exist, the server's wins.

## Step 3: Connect

In any app: **Settings → Spotify** (or the *Connect Spotify* step of the setup wizard).

1. Make sure the **Spotify Client ID** field is filled.
2. Click **Connect Spotify**.
   - **Desktop app:** your browser opens at Spotify. The button shows *Waiting for browser…*. Approve the permissions; the browser then says you can close the tab.
   - **Web player / iOS app:** the page goes to Spotify and comes back.
3. Settings now shows your Spotify name, **Premium** or **Free account**, and *N liked songs* as they load. Your liked songs appear on the **Spotify** page in the left rail and in **Library** and **Search**.

**Reload** fetches your liked songs again (after liking things in Spotify). **Disconnect** signs out of Spotify on this device.

## What you get

- Your **liked songs** (the first 2,000; Spotify playlists and albums aren't imported yet).
- Full-length playback inside Cadence with Premium, through Spotify's own player. Spotify shows Cadence as a device in Spotify Connect while it plays.
- Likes, playlists and history in Cadence work with Spotify songs like any other.

Permissions Cadence asks Spotify for: streaming, reading your profile and email (to show your name and Premium status), reading your library and playlists, and reading/controlling playback state (needed by the Web Playback SDK).

## Where it works

| | Spotify library | Spotify playback |
| --- | --- | --- |
| Desktop app (Windows, macOS) | Yes | Yes, Premium, VMP-signed build (the official downloads) |
| Web player on a computer | Yes | Yes, Premium |
| Web player on iPhone/iPad, iOS app | Yes | **No**: Spotify's Web Playback SDK doesn't support iOS web views |
| Android browser | Yes | Usually no, same reason |

## Troubleshooting

- **"INVALID_CLIENT: Invalid redirect URI"** at Spotify: the redirect URI isn't in your Spotify app, or has a typo. It must be exactly `http://127.0.0.1:43821/callback` (desktop) or `https://your-domain/app/spotify/callback` (web). Check both are listed and saved.
- **"That doesn't look like a Spotify client ID":** the ID is 32 hexadecimal characters; you may have pasted the secret or a space.
- **Sign-in page says the user is not registered / 403 after approving:** the Spotify account isn't on the app's **User Management** list.
- **Connects but songs won't play**, with *Can't play this right now* in the player bar: the account isn't Premium, or (desktop) the build isn't VMP-signed (use the official installer), or (iOS/mobile) playback isn't supported there.
- **Desktop: the browser opened but nothing happens:** something else is using port 43821, or a firewall blocked the local callback. Close the other program, try again.
- **Spotify stays connected after signing out of Cadence (web player):** known; click **Disconnect** first on shared computers. See [[Known Issues]].

## Privacy

- Your Spotify tokens stay on the device you signed in on (encrypted in the desktop app, in browser storage on the web). Only the Client ID is synced through your Cadence server.
- The desktop app keeps Spotify's long-lived refresh token in its main process and gives the interface only short-lived access tokens.
