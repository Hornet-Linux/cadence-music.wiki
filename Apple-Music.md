# Apple Music

Your Apple Music library inside Cadence, playing through Apple's official MusicKit. Listeners need an **Apple Music subscription** to play songs.

## The catch: a MusicKit key

Apple requires every third-party Apple Music app to present a **MusicKit private key**, and only members of the **Apple Developer Program** ($99/year) can create one. There is no free tier for this. Without a key the Apple Music plugin shows *Your server doesn't have Apple Music set up yet* and stays disabled.

The key goes on your **server**, once. The server uses it to mint short-lived "developer tokens" for the apps, so the key itself never leaves the server and your friends don't need their own developer accounts; they just need a subscription.

## Step 1: Create the key (server owner, once)

1. Sign in at [developer.apple.com/account](https://developer.apple.com/account) with your Apple Developer Program account.
2. Note your **Team ID**: it's on the **Membership details** page (10 letters/numbers, e.g. `ABCDE12345`).
3. Go to **Certificates, Identifiers & Profiles → Keys** and click **+** (Create a key).
4. **Key Name:** `Cadence MusicKit`. Tick **Media Services (MusicKit)**. Click **Configure** next to it if Apple asks you to pick a *Media ID*; create one if you don't have one (any identifier, e.g. `media.net.example.cadence`).
5. Click **Continue**, then **Register**.
6. Click **Download**. You get a file named `AuthKey_XXXXXXXXXX.p8`, where `XXXXXXXXXX` is the **Key ID** (also shown on the page). **Apple only lets you download it once**; keep it safe.

## Step 2: Put it on the server

Copy the `.p8` file to the server, for example from your computer:

```bash
scp ~/Downloads/AuthKey_XXXXXXXXXX.p8 root@YOUR.SERVER.IP:/root/
```

Then either:

- **Re-run the wizard:** `~/cadence-music/deploy/setup.sh`, answer **y** to *Set up Apple Music now?*, and enter the Team ID, the Key ID and the path to the `.p8` file (`/root/AuthKey_XXXXXXXXXX.p8`). The wizard checks the file and stores its contents in `.env`. Let it rebuild/start the server at the end.
- **Or edit `deploy/.env` by hand** and add (the key on a single line, with `\n` where the file has line breaks):

  ```ini
  APPLE_MUSIC_TEAM_ID='ABCDE12345'
  APPLE_MUSIC_KEY_ID='XXXXXXXXXX'
  APPLE_MUSIC_PRIVATE_KEY='-----BEGIN PRIVATE KEY-----\nMIGTAgEAMBMGByqGSM49...\n-----END PRIVATE KEY-----'
  ```

  then `cd ~/cadence-music/deploy && docker compose up -d`.

  Alternatively mount the file into the container and set `APPLE_MUSIC_PRIVATE_KEY_FILE=/run/secrets/AuthKey.p8` instead of the inline key (see [[Configuration]]).

All three values must be present together, and the server checks the key is usable **at start-up**: if it isn't, the server stops with an error in `docker compose logs server`, so you find out immediately rather than when someone clicks Connect.

You can delete the `.p8` file from the server afterwards; `.env` has a copy.

## Step 3: Connect in the app

Each person, on each device: **Settings → Apple Music** (or the *Connect Apple Music* wizard step). You must be **signed in to your Cadence server** first, because the app gets its token from there.

1. Click **Connect Apple Music**. The button shows *Waiting for Apple…*.
2. Apple's sign-in window opens: enter your Apple ID and password, and the two-factor code if asked. On the iOS app this opens as a sheet; on the desktop app and web player as a popup window.
3. Allow Cadence to access your Apple Music library.
4. Settings shows *N songs in your library*. Your library appears on the **Apple Music** page in the left rail and in **Library** and **Search**.

**Reload** fetches the library again; **Disconnect** signs out of Apple Music on this device.

## What you get

- Your Apple Music **library** (songs you've added). Playlists and the full catalogue aren't browsable yet.
- Playback inside Cadence with a subscription, on every platform including iPhone/iPad.
- Likes, playlists and history in Cadence work with Apple Music songs like any other.

## Troubleshooting

- **"Your server doesn't have Apple Music set up yet":** the server has no key, or it was added but the server wasn't recreated (`docker compose up -d`). `docker compose logs server` shows a start-up error if the key is wrong.
- **"Sign in to your server first":** connect and sign in under **Settings → Server**.
- **Apple's window says the developer token is invalid:** the Team ID, Key ID and key don't belong together, or the key was revoked in the developer portal. Make a new key.
- **Songs won't play:** the Apple ID that signed in has no active Apple Music subscription, or the subscription is for a different Apple ID than the one you used.
- **Popup blocked (web player):** allow popups for your server's address in the browser and click Connect again.

## How it works

The key stays on the server. Signed-in apps call `GET /api/integrations/apple-music/token` and receive a **developer token** (a JWT signed with the key) that the server caches and renews about an hour before it expires. The app loads Apple's MusicKit JS with that token, and the person's own Apple ID sign-in produces a *music user token* that stays on the device. Playback goes through MusicKit's player; the desktop app's Widevine/FairPlay-capable Electron build handles the DRM.
