# Server API

The HTTP API the apps use. You can use it too, for scripts or your own client. All endpoints are JSON under `/api`. The TypeScript types for every request and response are in `packages/shared/api.d.ts`.

## Basics

- **Base URL:** `https://your-domain/api/...`.
- **Authentication:** endpoints marked *signed in* or *admin* need the header `Authorization: Bearer <token>`, where the token comes from a sign-in endpoint. No cookies are used.
- **Errors** come back with an HTTP status and a body like `{ "error": "invalid_credentials" }`, sometimes with a `message`.
- **CORS** allows any origin (safe because of bearer tokens), so browser scripts work.
- **Body limit:** 1 MB.

### Quick example

```bash
# Sign in and keep the token
TOKEN=$(curl -s https://music.example.com/api/auth/login \
  -H 'content-type: application/json' \
  -d '{"username":"anna","password":"correct horse battery"}' | jq -r .token)

# Who am I?
curl -s https://music.example.com/api/me -H "Authorization: Bearer $TOKEN"

# Search the server library
curl -s "https://music.example.com/api/tracks?q=beatles&limit=20" -H "Authorization: Bearer $TOKEN"
```

## Public (no sign-in)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | `{ ok, name, version, setupRequired, auth: { password, oidc: { name } \| null, signup } }`. Use it to check the server is up and what sign-in methods exist. |
| POST | `/api/setup/admin` | `{ setupCode, username, password }` → creates the first admin and returns `{ token, user }`. Only while `setupRequired` is true. |
| POST | `/api/auth/login` | `{ username, password }` → `{ token, user }`. |
| POST | `/api/auth/register` | `{ username, password, displayName?, inviteCode? }` → `{ token, user }`. Only when sign-up is open or invite-only. |
| GET | `/api/auth/oidc/start?redirect_uri&state&code_challenge` | Begins single sign-on; redirects to the provider. `redirect_uri` must be a loopback address or `PUBLIC_URL/app/auth/callback`. |
| GET | `/api/auth/oidc/callback` | Where the provider sends the browser back. Redirects to your `redirect_uri` with a one-time `code`. |
| POST | `/api/auth/exchange` | `{ code, code_verifier }` → `{ token, user }`. Swaps the one-time code for a session. |
| GET | `/api/stream/:id?exp&sig` | The audio bytes of a server track. Needs the signed query from `stream-url`; supports `Range` requests. |

## Signed in

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/me` | Your account: `{ id, username, displayName, email, isAdmin }`. |
| POST | `/api/auth/logout` | Ends this session. |
| GET | `/api/tracks?q&limit&offset` | Server library. `q` matches title, artist or album; `limit` up to 5000 (default 500). Returns `{ items, total }`. |
| GET | `/api/tracks/:id` | One track. |
| GET | `/api/tracks/:id/stream-url` | `{ path, expiresAt }`: a signed path (relative to the server, e.g. `api/stream/<id>?exp=…&sig=…`) valid for 6 hours. |
| GET | `/api/library/status` | `{ scanning, lastScanAt, trackCount }`. |
| GET | `/api/integrations` | `{ spotify: { clientId, source: "server" \| "account" } \| null, appleMusic: { available } }`. |
| PUT | `/api/me/integrations/spotify` | `{ clientId }` saves your own Spotify app ID for your other devices; `{ clientId: null }` clears it. |
| GET | `/api/integrations/apple-music/token` | `{ token, expiresAt }`: an Apple Music developer token (404 if the server has no key). |

### History

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/me/history` | `{ plays: [{ track, playedAt }] }`, 1–200 per call. Returns `{ stored, rejected }`. Duplicates (same track and time) are ignored. |
| GET | `/api/me/history?limit&before` | Recent plays, newest first; `limit` up to 500; `before` is a millisecond timestamp for paging. |
| GET | `/api/me/top?limit&days` | Most played tracks: `{ items: [{ track, plays, lastPlayedAt }] }`; `limit` up to 100; `days` restricts the period. |

### Likes and playlists

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/me/likes` | `{ items: [{ track, likedAt }] }`, newest first. |
| POST | `/api/me/likes` | `{ track, likedAt? }` likes a track (re-liking updates its stored metadata). 409 `too_many_likes` above 20,000. |
| DELETE | `/api/me/likes?trackId=` | Unlikes. The ID goes in the query because track IDs contain `:` and `/`. |
| GET | `/api/me/playlists` | `{ items: [playlist] }`, most recently changed first. |
| POST | `/api/me/playlists` | `{ name, tracks? }` → the new playlist (201). 409 `too_many_playlists` above 500. |
| PATCH | `/api/me/playlists/:id` | `{ name?, tracks? }` replaces the name and/or the whole track list. Returns the playlist. |
| DELETE | `/api/me/playlists/:id` | Deletes it. |

A **track** in history, likes and playlists is `{ id, title, artists: [{ id, name }], album?, artwork?, durationSec?, source? }`. `artwork` must be an `https://` URL. Text fields are capped at 500 characters; a playlist name at 100; a playlist at 5,000 tracks.

### AI DJ

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/llm/presets` | One-click provider starting points, including Ollama. |
| GET | `/api/llm/providers` | AI providers you can use (the server's, plus your own computers'). Keys are never returned. |
| POST | `/api/llm/status` | `{ provider? }` → whether the provider is reachable and which models it has (for Ollama, `/api/tags`). 30 per 10 minutes. |
| POST | `/api/dj/picks` | `{ profile: { topArtists, genres, topTracks, recentTracks }, mood?, switchUp?, avoid?, count?, provider? }` → `{ picks }`. The server builds the prompt and calls the provider (Ollama's `/api/chat` with a JSON schema). 20 per 10 minutes, one at a time. `409 no_provider` if none is set up. |
| POST | `/api/llm/chat` | Free-form chat for plugins. Off unless the server owner enables it (`403 chat_disabled`). |

## Admin only

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/library/scan?wait=1` | Rescans the music folder. Without `wait=1` it returns 202 immediately; with it, the scan result `{ total, added, updated, removed }`. |
| GET | `/api/admin/overview` | Version, counts (users, admins, tracks, plays, active sessions), sign-up setting, OIDC status, public URL. |
| GET | `/api/admin/users` | Everyone, with role, sign-in kind, last seen, session and play counts. |
| POST | `/api/admin/users` | `{ username, password, displayName?, isAdmin? }` → `{ id }` (201). |
| PATCH | `/api/admin/users/:id` | `{ isAdmin?, password?, displayName? }`. Setting a password ends that person's sessions. |
| POST | `/api/admin/users/:id/sign-out` | Ends all their sessions → `{ signedOut }`. |
| DELETE | `/api/admin/users/:id` | Deletes the account and everything it owns. |
| GET / POST | `/api/admin/llm/providers` | List or add AI providers, e.g. `{ name, kind: "ollama", baseUrl: "http://ollama:11434", model }`. |
| POST | `/api/admin/llm/test` | Tries provider settings before you save them. |
| PUT | `/api/admin/signup` | `{ mode: "closed" \| "open" \| "invite", inviteCode? }`. An empty invite code generates one. |

## Error codes you may see

| Code | Status | Meaning |
| --- | --- | --- |
| `unauthorized` | 401 | Missing or expired token. |
| `forbidden` | 403 | Signed in but not an admin. |
| `invalid_credentials` | 401 | Wrong username or password. |
| `too_many_attempts` | 429 | Rate-limited (sign-in failures, setup code, sign-up). Try later. |
| `signup_closed`, `invalid_invite_code` | 403 | Sign-up isn't allowed, or the code is wrong. |
| `invalid_username`, `weak_password`, `username_taken` | 400 / 409 | Username rules, password under 10 characters, name in use. |
| `already_set_up`, `invalid_setup_code` | 409 / 403 | The setup code endpoint after setup, or a wrong code. |
| `last_admin`, `cannot_demote_self`, `cannot_delete_self` | 409 | Admin safety rules. |
| `not_found` | 404 | No such track, user or playlist. |
| `invalid_signature` | 403 | Stream URL tampered with or expired. |
| `oidc_not_configured`, `invalid_redirect_uri`, `oidc_unavailable` | 404 / 400 / 502 | Single sign-on problems. |
| `apple_music_not_configured` | 404 | No MusicKit key on the server. |

## Versioning

There's no version prefix in the paths. New fields and endpoints are added without breaking old ones, and apps are written to cope with older servers (for example, the likes sync stays local against a server that doesn't have `/api/me/likes`). Check `version` from `/api/health` if you need to know.
