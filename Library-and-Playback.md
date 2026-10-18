# Library and Playback

## One library, many sources

Library, Home and Search have no data of their own. They show a section for every **library source** a plugin adds:

| Source | Plugin | What appears |
| --- | --- | --- |
| Your server | `core.server` | Music files in the server's `MUSIC_DIR` |
| Spotify | `core.spotify` | Your liked songs (up to 2,000) |
| Apple Music | `core.apple-music` | Your Apple Music library |
| This computer | `core.local-files` | Folders you add (desktop only) |

A new source plugin shows up everywhere automatically.

## The player

`player/playerStore.ts` owns the queue, shuffle, repeat, seek and volume. When a track starts, each enabled **audio source** plugin is asked to resolve it. A source returns either:

- **a URL**, played by the shared `<audio>` element (server files, local files), or
- **an external playback handle**, which drives the service's own player (Spotify Web Playback SDK, Apple MusicKit).

Only one backend plays at a time. A load counter stops a slow source from overriding a newer choice, so a Spotify track, then a server file, then an Apple Music track can all sit in one queue.

## Server music files

- The server scans `MUSIC_DIR` at start-up, every `SCAN_INTERVAL_MINUTES`, and on demand (**Rescan** in the app or the [[Admin Panel]]). Only changed files are re-read.
- Formats: MP3, FLAC, M4A/AAC, Ogg/Opus, WAV and WebM.
- Audio elements can't send sign-in headers, so the app asks for a short-lived **signed stream URL**. Streams support byte ranges, so seeking is instant.
