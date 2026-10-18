# Configuration

The server reads environment variables from `deploy/.env`. The setup wizard writes this file; you can edit it and apply changes with `docker compose up -d`.

Some settings can also be changed while the server runs, in the [[Admin Panel]]. A setting saved there **wins over** `.env`.

## Server

| Variable | Default | Description |
| --- | --- | --- |
| `PUBLIC_URL` | none | Public base URL, e.g. `https://music.example.com`. Required for OIDC and web sign-in. |
| `HOST_PORT` | `8787` | (compose) Port published on `127.0.0.1`. |
| `MUSIC_PATH` | `./music` | (compose) Host folder mounted read-only as `/music`. |
| `COMPOSE_PROFILES` | none | `https` turns on the bundled Caddy. |
| `PORT` | `8787` | Port inside the container. |
| `DATA_DIR` | `/data` | Database and secret. |
| `MUSIC_DIR` | `/music` | Library root. |
| `WEB_DIR` | `/app/web` | Built web player, served at `/app`. |
| `SCAN_INTERVAL_MINUTES` | `60` | Periodic rescan; `0` turns it off. |
| `TRUST_PROXY` | `true` | Trust `X-Forwarded-*` headers (see [[Known Issues]]). |
| `SERVER_SECRET` | generated | Signs stream URLs; generated into `DATA_DIR` if not set. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |

## Accounts

| Variable | Default | Description |
| --- | --- | --- |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | none | Create an admin at start-up instead of using the setup code. |
| `SIGNUP_MODE` | `closed` | `closed`, `invite` or `open`. The admin panel can override it. |
| `SIGNUP_INVITE_CODE` | none | Required when `SIGNUP_MODE=invite`. |
| `APP_DOWNLOAD_URL` | latest GitHub release | Download link on the landing page. |

## Single sign-on

| Variable | Default | Description |
| --- | --- | --- |
| `OIDC_ISSUER` | none | Provider issuer URL. Setting it turns OIDC on. |
| `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | none | Client credentials (the secret is optional for public clients). |
| `OIDC_NAME` | `Single sign-on` | Button label, e.g. `Authentik`. |
| `OIDC_SCOPES` | `openid profile email` | Requested scopes. |
| `OIDC_ALLOWED_GROUPS` | none | Only these groups may sign in. |
| `OIDC_ADMIN_GROUPS` | none | Members of these groups become admins. |

## Streaming services

| Variable | Default | Description |
| --- | --- | --- |
| `SPOTIFY_CLIENT_ID` | none | Spotify app ID shared with every signed-in app. |
| `APPLE_MUSIC_TEAM_ID`, `APPLE_MUSIC_KEY_ID` | none | Apple Developer IDs. |
| `APPLE_MUSIC_PRIVATE_KEY` / `APPLE_MUSIC_PRIVATE_KEY_FILE` | none | MusicKit `.p8` key, inline (with `\n`) or as a file path. |
