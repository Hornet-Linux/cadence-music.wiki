# Listening History

Cadence remembers what you play so **Home** can show *Listening right now* and *Most played*. When you're signed in to a server, that history is shared across all your devices.

## What's recorded

Every song you play, from any source (your server, Spotify, Apple Music, local files), with the time it started. A play is counted once you've listened for **30 seconds** (or half of the song, for very short ones), so songs you skip straight away don't count. Playing the same song again with repeat or the Previous button counts again. Each entry keeps the song's title, artist, album, artwork link and which source it came from, so it can be shown again later even if the source isn't connected right now.

## Where it's kept

- **On the device:** the last 2,000 plays, in the app's local storage. **Settings → About → Listening history → Clear** wipes this device's copy (and only this device's).
- **On the server, when you're signed in:** plays are uploaded in small batches to your account. If the server can't be reached, they wait and are sent later. Your other devices pull them in, so *Most played* on Home is the same everywhere (it's computed by the server over all your devices).

Nothing is sent anywhere when you're not signed in to a server. There's no third-party tracking.

## Privacy

- Only you and the server's admins have access: admins see a **play count** per person in the [[Admin Panel]], not the songs.
- Deleting an account in the admin panel deletes its history.
- The history is only used for Home; there's no scrobbling to Last.fm or similar built in. A plugin could add that (the plugin API has an `onNowPlaying` hook), see [[Plugins]].

## For developers

The server side is the `core.history` plugin: `POST /api/me/history` accepts up to 200 plays per batch (plays from the future are rejected; late uploads from offline devices are fine), `GET /api/me/history` returns recent plays (up to 500) and `GET /api/me/top` the top tracks over an optional number of days. See [[Server API]].

In the app, `features/history/historyStore.ts` records plays and keeps the list of plays still to upload; the server plugin's `historySync.ts` uploads them and merges remote plays back in. The separate built-in `core.now-playing-log` plugin just writes the current track to the developer console; it exists as a tiny example of a plugin that watches playback.
