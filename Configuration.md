# Configuration

Every setting the server understands, what it does, and how to change it.

## Where settings live

There are two places, and it helps to know which wins:

1. **`deploy/.env`** on the server. A plain text file of `NAME=value` lines, one per setting. The setup wizard writes it; you can also open it in any editor (`nano ~/cadence-music/deploy/.env`). After editing, apply it with:

   ```bash
   cd ~/cadence-music/deploy && docker compose up -d
   ```

   (`restart` is not enough: Docker only re-reads `.env` when it recreates the container, which `up -d` does when something changed.)

2. **The [[Admin Panel]]**, for the few settings that can change while the server runs: the sign-up mode and invite code today. Anything saved there is stored in the database and **wins over** the same setting in `.env`, even after restarts. To go back to `.env`'s value you'd have to set it again in the panel.

Lines in `.env` that start with `#` are comments. Values with spaces or special characters go in single quotes: `OIDC_NAME='My Company'`. The wizard quotes everything it writes.

A few variables are read by **Docker Compose** rather than by the server itself; they're marked *(compose)* below. They decide how the container is run (which folder to mount, which port to publish).

## Server

| Variable | Default | Description |
| --- | --- | --- |
| `PUBLIC_URL` | none | The address people use, including `https://`, e.g. `https://music.example.com`. No trailing slash (one is removed if present). **Required for single sign-on and for sign-in redirects in the web player.** The wizard always sets it. |
| `HOST_PORT` *(compose)* | `8787` | The port on `127.0.0.1` the container is published on. Your reverse proxy connects here. |
| `MUSIC_PATH` *(compose)* | `./music` | Folder on the host that holds your music, mounted read-only at `/music` inside the container. Use an absolute path such as `/srv/music`. |
| `COMPOSE_PROFILES` *(compose)* | none | Set to `https` to start the bundled Caddy (needs `deploy/Caddyfile`). Leave unset when you run your own proxy. |
| `SCAN_INTERVAL_MINUTES` | `60` | How often the music folder is rescanned. `0` means only at start-up and when you click Rescan. |
| `TRUST_PROXY` | `true` | Whether to believe `X-Forwarded-For`/`X-Forwarded-Proto` headers from the reverse proxy, so rate limits see the real visitor's IP. Set to `false` only if the server is reached directly without a proxy. See [[Known Issues]]. |
| `SERVER_SECRET` | generated | At least 32 characters. Signs the short-lived stream URLs. If unset, one is generated on first start and kept in `/data/secret.key`. You normally never set this. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. `debug` is useful while chasing a problem and very chatty. |

Settings that are fixed inside the Docker image and only matter if you run the server some other way:

| Variable | Default (in Docker) | Description |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Interface the server binds inside the container. |
| `PORT` | `8787` | Port inside the container. |
| `DATA_DIR` | `/data` | Database and secret. A Docker volume in the compose file. |
| `MUSIC_DIR` | `/music` | Library root inside the container (where `MUSIC_PATH` is mounted). |
| `WEB_DIR` | `/app/web` | The built web player, served at `/app`. Unset = no web player. |

## Accounts and sign-up

| Variable | Default | Description |
| --- | --- | --- |
| `ADMIN_USERNAME` | none | Together with `ADMIN_PASSWORD`, creates an admin account at start-up if that username doesn't exist yet. An alternative to the setup code, and a handy password login to keep next to single sign-on. The password is **not** changed on later starts if the account already exists, so you can remove the line afterwards. |
| `ADMIN_PASSWORD` | none | At least 10 characters. |
| `SIGNUP_MODE` | `closed` | `closed` (only admins add people), `invite` (needs the invite code) or `open` (anyone). The admin panel's Sign-up tab overrides this. Sign-up is always closed until the first admin exists. |
| `SIGNUP_INVITE_CODE` | none | Required when `SIGNUP_MODE=invite`; 6–64 letters, numbers, `-` or `_`. |
| `APP_DOWNLOAD_URL` | latest Windows installer on GitHub | Where the **Download** button on the landing page (`https://your-domain/`) points. |

## AI DJ (Ollama)

Runs the AI DJ's model on the server. See [[AI DJ]].

| Variable | Default | Description |
| --- | --- | --- |
| `COMPOSE_PROFILES` *(compose)* | none | Add `ollama` (CPU) or `ollama-gpu` (NVIDIA GPU) to start the bundled Ollama container, e.g. `https,ollama`. |
| `OLLAMA_URL` | none | The Ollama the server calls, e.g. `http://ollama:11434`. Must be a plain `http(s)` address. When set, the server registers it as the "Ollama (this server)" provider and downloads the model. |
| `OLLAMA_MODEL` | `llama3.2:3b` | The model to use and download. Letters, numbers and `. : / _ -` only. |
| `LLM_CHAT_ENABLED` | off | `1` lets signed-in people send free-form prompts to the server's AI provider (needed by the AI plugins); `0` forces it off. Overrides the admin setting. |

## Single sign-on (OIDC)

Setting `OIDC_ISSUER` and `OIDC_CLIENT_ID` turns single sign-on on; `PUBLIC_URL` must be set too, or the server refuses to start with a clear error. Walkthrough: [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]].

| Variable | Default | Description |
| --- | --- | --- |
| `OIDC_ISSUER` | none | The provider's issuer URL, e.g. `https://auth.example.com/application/o/cadence/`. The server fetches `<issuer>/.well-known/openid-configuration` from it. |
| `OIDC_CLIENT_ID` | none | From the provider. |
| `OIDC_CLIENT_SECRET` | none | From the provider. Leave empty for a "public" client. |
| `OIDC_NAME` | `Single sign-on` | Text on the button: **Sign in with Authentik**. |
| `OIDC_SCOPES` | `openid profile email` | Scopes requested. Keep the default unless your provider needs an extra one for groups. |
| `OIDC_ALLOWED_GROUPS` | none | Comma-separated. If set, only people in at least one of these groups may sign in. |
| `OIDC_ADMIN_GROUPS` | none | Comma-separated. People in any of these groups become admins; people in none of them have admin removed at their next sign-in. |

## Streaming services

| Variable | Default | Description |
| --- | --- | --- |
| `SPOTIFY_CLIENT_ID` | none | The 32-character Client ID of your Spotify developer app. Offered to every app that signs in, so nobody has to paste it. Not a secret. See [[Spotify]]. |
| `APPLE_MUSIC_TEAM_ID` | none | Your Apple Developer Team ID (10 characters). |
| `APPLE_MUSIC_KEY_ID` | none | The MusicKit key's ID (10 characters). |
| `APPLE_MUSIC_PRIVATE_KEY` | none | The contents of the `.p8` file on one line, with `\n` where the line breaks were. The wizard converts the file for you. |
| `APPLE_MUSIC_PRIVATE_KEY_FILE` | none | Alternative to the above: a path **inside the container** to the `.p8` file. You'd add a volume mount for it in `docker-compose.yml`. |

All three Apple settings must be set together, or the server refuses to start. See [[Apple Music]].

## Example `.env` files

A streaming-only server with the bundled HTTPS and invite-only sign-up (what the wizard writes):

```ini
# Generated by setup.sh on 2026-10-19T12:00:00Z. Re-run setup.sh to change it.
MUSIC_PATH='./music'
HOST_PORT='8787'
PUBLIC_URL='https://music.example.com'
COMPOSE_PROFILES='https'
SCAN_INTERVAL_MINUTES='60'
LOG_LEVEL='info'
SIGNUP_MODE='invite'
SIGNUP_INVITE_CODE='k2m9x4p1q7'
SPOTIFY_CLIENT_ID='0123456789abcdef0123456789abcdef'
```

A server with music files, behind your own nginx, with Authentik single sign-on and a break-glass admin:

```ini
MUSIC_PATH='/srv/music'
HOST_PORT='8787'
PUBLIC_URL='https://music.example.com'
SCAN_INTERVAL_MINUTES='30'
LOG_LEVEL='info'
SIGNUP_MODE='closed'
ADMIN_USERNAME='admin'
ADMIN_PASSWORD='a-long-password-nobody-guesses'
OIDC_ISSUER='https://auth.example.com/application/o/cadence/'
OIDC_CLIENT_ID='…'
OIDC_CLIENT_SECRET='…'
OIDC_NAME='Authentik'
OIDC_ALLOWED_GROUPS='music-users'
OIDC_ADMIN_GROUPS='music-admins'
```

## Checking what's in effect

- `curl https://music.example.com/api/health` shows the version, whether setup is still required, which sign-in methods exist (`password`, `oidc` with its name) and the current sign-up mode.
- The admin panel's **Overview** tab shows the sign-up mode, the invite code, single sign-on status and `PUBLIC_URL`.
- `docker compose logs server | head -50` shows start-up messages, including any configuration error (the server exits immediately with a message such as `PUBLIC_URL is required when OIDC is configured`).
