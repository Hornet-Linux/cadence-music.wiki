# Server API

All endpoints are JSON under `/api`. Signed-in endpoints take `Authorization: Bearer <token>`. The types live in `packages/shared/api.d.ts`.

## Public

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Version, whether setup is needed, sign-in methods, sign-up mode |
| POST | `/api/setup/admin` | Create the first admin with the setup code |
| POST | `/api/auth/login` | Password sign-in → token |
| POST | `/api/auth/register` | Sign up (when allowed) |
| GET | `/api/auth/oidc/start` | Begin SSO sign-in |
| GET | `/api/auth/oidc/callback` | Provider redirect target |
| POST | `/api/auth/exchange` | Swap a one-time SSO code (+ PKCE) for a token |
| GET | `/api/stream/:id` | Audio stream (needs a signed URL) |

## Signed in

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/me` | Your account |
| POST | `/api/auth/logout` | End this session |
| GET | `/api/tracks` | Server library (search, paging) |
| GET | `/api/tracks/:id` | One track |
| GET | `/api/tracks/:id/stream-url` | Short-lived signed stream URL |
| GET | `/api/library/status` | Scan status |
| POST | `/api/me/history` | Record plays |
| GET | `/api/me/history` | Recent plays |
| GET | `/api/me/top` | Top tracks |
| GET | `/api/integrations` | Spotify app ID (server's or yours) and Apple Music availability |
| PUT | `/api/me/integrations/spotify` | Save or clear your own Spotify app ID |
| GET | `/api/integrations/apple-music/token` | Apple Music developer token |

## Admin only

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/library/scan` | Rescan (`?wait=1` waits for the result) |
| GET | `/api/admin/overview` | Stats and settings |
| GET | `/api/admin/users` | Everyone, with activity |
| POST | `/api/admin/users` | Create an account |
| PATCH | `/api/admin/users/:id` | Change admin rights, password or name |
| POST | `/api/admin/users/:id/sign-out` | End all their sessions |
| DELETE | `/api/admin/users/:id` | Delete an account |
| PUT | `/api/admin/signup` | Set sign-up mode and invite code |

Errors come back as `{ "error": "code" }`, e.g. `invalid_credentials`, `too_many_attempts`, `username_taken`, `last_admin`.
