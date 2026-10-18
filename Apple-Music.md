# Apple Music

Your Apple Music library in Cadence, playing inside the app. Listeners need an **Apple Music subscription**.

## Requirement: a MusicKit key

Every third-party Apple Music app needs a MusicKit key, and only **Apple Developer Program** members ($99/year) can create one. Without it, the Apple Music plugin stays unavailable.

## Set it up

1. At [developer.apple.com → Keys](https://developer.apple.com/account/resources/authkeys/list), create a key with **Media Services (MusicKit)**. Download the `.p8` file and note the **Key ID** and your **Team ID**.
2. Put them in `deploy/.env` (or answer the questions in `setup.sh`):

```ini
APPLE_MUSIC_TEAM_ID=ABCDE12345
APPLE_MUSIC_KEY_ID=XYZ9876543
APPLE_MUSIC_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----
```

3. Run `docker compose up -d`.
4. In the app: **Settings → Apple Music → Connect**, then sign in with your Apple ID.

## How it works

The key never leaves the server. Signed-in apps fetch short-lived **developer tokens** from `GET /api/integrations/apple-music/token`; the server caches and renews them. The app then uses MusicKit with your own Apple ID.
