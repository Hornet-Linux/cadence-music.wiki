# Listening History

When you're signed in to a server, the `core.server` plugin records what you play, from any source, to your account. Every device shares the same history.

- Plays are sent in batches to `POST /api/me/history`. If the server can't be reached, they're kept and sent later.
- `GET /api/me/history` returns recent plays, and `GET /api/me/top` returns your top tracks over a period.
- Deleting an account in the [[Admin Panel]] deletes its history.

The separate `core.now-playing-log` plugin keeps a small log on the device. It's an example of a plugin that watches what's playing (see [[Plugins]]).
