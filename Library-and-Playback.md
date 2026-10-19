# Library and Playback

How the pages are laid out, where your music shows up, and how playing, queuing, shuffling and repeating work. The same in the web player, the desktop app and the iOS app.

## One library, many sources

**Home**, **Search** and **Library** have no music of their own. They show a section for every **source** a plugin provides:

| Section name | Where it comes from | What's in it |
| --- | --- | --- |
| Your server | the Server plugin | Music files in the server's music folder |
| Spotify | the Spotify plugin | Your Spotify liked songs (the first 2,000) |
| Apple Music | the Apple Music plugin | Your Apple Music library |
| Local files | the Local Files plugin (desktop only) | Files you added from this computer |

Sources you haven't connected simply don't appear. Each source also has its own page in the left rail (**Server**, **Spotify**, **Apple Music**, **Local Files**) listing just that source.

## The pages

### Home

- A greeting, then **Jump back in**: a big banner for the last song you played, with a **Play** button that plays your recent songs. On a fresh install it's a **Welcome** card with a **Set up sources** button instead.
- **Listening right now:** your most recent plays as cards.
- **Most played:** your top songs, with #1–#3 badges. When you're signed in to a server this comes from the server (all your devices together); otherwise from this device's history.
- **From Your server / From Spotify / …:** a shelf of up to 16 cards per source.
- Any widgets plugins add.

Cards play on click (click again to pause). Use the ‹ › arrows at the right of a shelf to scroll it.

### Search

Type in the box; results update as you type, grouped by source, up to 100 per source. It matches the **title, artist or album** of songs that are already in your library (it's a local search, not a search of Spotify's or Apple's catalogue).

### Library

- At the top, **Playlists**: a **Liked Songs** tile, a tile per playlist, and **New playlist**. See [[Liked Songs and Playlists]].
- Then one section per source with a count, a **Play all** (▶) button and a **Shuffle** button in its header. Long lists show the first 200 songs with a **Show all** button.

### Liked Songs

All your liked songs, newest first, with **Play** and **Shuffle**.

## Song rows

Every list uses the same row: number (or an animated bar when it's playing), artwork, title and artist, album, and the duration. Hover a row (on touch screens, tap it) to reveal:

| Control | Does |
| --- | --- |
| ▶ (replaces the number) | Play this song; the rest of the list becomes the queue |
| ♥ | Add to / remove from Liked Songs |
| ⋯ | Add to a playlist (or a new one) |
| **+** | Add to the end of the queue |
| × (in a playlist) | Remove from this playlist |

**Double-click** a row to play it, or to add it to the queue if you changed **Settings → Playback → Double-click on a song**. With the keyboard, Tab to a row and press **Enter**.

## The player bar

From left to right:

1. **Now playing:** artwork, title, artist and a heart to like the song. If a song can't be played (for example a Spotify track while Spotify isn't connected, or on a Free account), the artist line turns into *Can't play this right now — check the source in Settings*.
2. **Shuffle** (lights up when on), **Previous**, **Play/Pause**, **Next**, **Repeat** (click to cycle: off → all → one; a small "1" shows repeat-one).
3. **Seek bar:** drag or click anywhere; the time on the left follows your drag. With the bar focused, ← and → jump 5% at a time.
4. **Queue** button (opens the queue panel) and **Volume**: click the speaker to mute, drag the slider, or scroll your wheel over it.

**Previous** restarts the current song if it's more than 3 seconds in, like most players, and goes back to the previous song otherwise.

## The queue

Playing a song from a list makes that list the queue, starting at that song. **+** on a row (or double-click, depending on your setting) appends to the queue instead. Open the queue with the button in the player bar:

- **Now playing** at the top.
- **Next up** with a count. Click any song to jump to it; × removes it from the queue.

With **shuffle** on, the queue plays in random order. Repeat **all** starts the queue over at the end; repeat **one** keeps replaying the current song.

With **Settings → Playback → On start-up: Resume last queue** (the default), the app restores your queue and position next time you open it.

## Mixing sources

Spotify, Apple Music, your server's files and local files can sit in one queue in any order. Each song is played by the source it came from: files stream through the app's own audio engine, Spotify through Spotify's player, Apple Music through Apple's. The hand-over between them is automatic; only one plays at a time.

Limits come from the services, not Cadence:

- **Spotify** playback needs **Premium**; Free accounts see their liked songs but can't play them. On iPhone/iPad, Spotify doesn't play at all (see [[Spotify]]).
- **Apple Music** playback needs an active subscription.

## Server music files

- Streams support seeking anywhere instantly: the server answers byte-range requests, so the player fetches only the part of the file it needs.
- Each stream URL is signed and valid for 6 hours; the app fetches fresh ones as needed. The URL carries no account token, which is why it can be handed to the audio engine safely.
- **Rescan:** after adding files on the server, click **Rescan library** under **Settings → Server** (admins only) or in the [[Admin Panel]]. The server also scans at start-up and every hour by default. See [[Self-Hosting]] → *Music files* for formats and tagging.

## Appearance

Under **Settings → Appearance** you can pick an accent colour or let it follow the artwork, turn the artwork-coloured **ambient background** off, and **reduce motion** (no page transitions or animations).
