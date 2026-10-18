# Self-Hosting

The server is a single Docker container with an embedded SQLite database. There's nothing else to run.

## One-command install

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash
```

`deploy/install.sh`:

1. Checks it's on Linux and installs `git`/`curl` if they're missing.
2. Offers to install Docker (using Docker's official get.docker.com script).
3. Clones the repo to `~/cadence-music` (change with `CADENCE_DIR`), or updates an existing copy.
4. Runs the setup wizard. If the server is already set up, it rebuilds with the latest version instead.

## The setup wizard (`deploy/setup.sh`)

It asks, in order:

| Question | Notes |
| --- | --- |
| Domain | e.g. `music.example.com` |
| Do you already run a web server? | **No**: Cadence runs its own Caddy and gets HTTPS automatically. **Yes**: it prints a block for your Caddy, nginx or Traefik. Defaults to "yes" if ports 80/443 are already in use. |
| Local port | Where the server listens on `127.0.0.1` (default 8787). |
| Music files on this server? | Optional folder to scan and stream. |
| Local admin from the file? | Usually no; use the setup code instead. |
| Sign-up | Closed, invite code, or open. You can change it later in the [[Admin Panel]]. |
| OIDC | Your SSO provider. See [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]]. |
| Spotify app ID | Optional, shared with everyone. See [[Spotify]]. |
| Apple Music key | Optional. See [[Apple Music]]. |
| Start now? | Builds, starts, waits until the server answers, and prints the setup code. |

It writes `deploy/.env` (readable only by you). Re-running it backs up the old `.env` first.

## HTTPS options

- **Bundled Caddy:** the wizard writes `deploy/Caddyfile` and sets `COMPOSE_PROFILES=https` in `.env`, which starts the `caddy` service from `docker-compose.yml` on ports 80/443. Certificates are automatic once DNS points at the machine.
- **Your own proxy:** proxy `https://your-domain` to `127.0.0.1:<port>`. Caddy example:

```
music.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8787
}
```

## Doing it by hand

```bash
git clone https://github.com/Hornet-Linux/cadence-music.git
cd cadence-music/deploy
./setup.sh              # or write .env yourself, see Configuration
docker compose up -d --build
docker compose logs server | grep "setup code"
```

## Updating

Run the install command again, or:

```bash
cd ~/cadence-music && git pull && cd deploy && docker compose up -d --build
```

Database migrations run automatically on start.

## Data and backups

- Everything lives in the `music-data` Docker volume (`/data` in the container): the SQLite database and the server secret. Back up that volume.
- Music files are mounted read-only from `MUSIC_PATH`.

## The first-run setup code

A server with no accounts prints a one-time code to its log when it starts. Entering it in the web player or the desktop app creates the first admin. Lost it? Run `docker compose logs server | grep "setup code"`. Restarting a server that still has no accounts prints a new one.
