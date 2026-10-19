# Liked Songs and Playlists

Like any song from any source, and collect songs into playlists. When you're signed in to a server, both follow you to every device.

## Liking a song

- Hover (or tap) a song in any list and click the **♥**. Click again to unlike.
- The **♥** in the player bar likes the song that's playing.
- Everything you've liked is under **Liked Songs** in the left rail (the heart icon) and as the first tile under **Library → Playlists**. The page shows the count and total time, with **Play** and **Shuffle** buttons. Newest likes are first.

Liking is Cadence's own list; it doesn't change what's liked on Spotify or Apple Music.

## Playlists

**Create one**

- In **Library**, click **New playlist**, type a name (up to 100 characters), press Enter. The new playlist opens.
- Or from any song: click its **⋯** button → **New playlist** → type a name → Enter. The playlist is created with that song in it.

**Add songs:** hover a song → **⋯** → pick the playlist. The menu lists every playlist you have.

**Open a playlist:** click its tile in **Library** (the tile shows a 2×2 mosaic of the first four artworks).

**On a playlist's page**

| To… | Do |
| --- | --- |
| Play it | **Play** (from the top) or **Shuffle** |
| Rename it | Click the title, type, press Enter (Esc cancels) |
| Remove a song | Hover the song → **×** |
| Delete the playlist | The trash icon → **Delete playlist** (there's a confirmation) |

A song can be in a playlist more than once. Reordering by drag-and-drop isn't available yet; remove and re-add to change the order.

## Limits

| | |
| --- | --- |
| Liked songs | 20,000 per account |
| Playlists | 500 per account |
| Songs per playlist | 5,000 |
| Playlist name | 100 characters |

## How syncing works

- Likes and playlists are stored **on the device** you're using (the app's local storage) so they work instantly and offline.
- When you're **signed in to a server**, every change is also sent to the server, and the server's copy is pulled back on each start, so your other devices see it. The server stores each song's title, artist, album, artwork link and source along with the like, which is how a Spotify song liked on your laptop can show up on your phone.
- Likes and playlists you made **before signing in** (or while the server was unreachable) are uploaded the next time the app connects.
- **Signing out** removes the server's likes and playlists from that device (they're still on the server and your other devices). Anything that was never uploaded stays.
- Servers older than 0.2.0 don't have this feature; the app then keeps everything local and tries again after the server is updated.

Deleting an account in the [[Admin Panel]] deletes its likes and playlists along with it.

For the API behind this, see [[Server API]] → *Likes and playlists*.
