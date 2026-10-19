# Self-Hosting

Everything about running the Cadence server: what the installer does, every question the setup wizard asks, HTTPS, music files, updating, backups, and how to do it all by hand.

If you only want the quick route, [[Getting Started]] has it. This page is the long version.

## How the server is put together

- The server is **one Docker container**. Docker packages a program with everything it needs so it runs the same on any Linux machine. You don't install Node.js or anything else yourself.
- Inside it is a Node.js program using an **embedded SQLite database**, a single file on disk. There is no separate database server to install or manage.
- The container listens only on `127.0.0.1` (the machine itself). It becomes reachable from the internet through a **reverse proxy**, a web server that handles HTTPS and forwards requests to Cadence. Cadence ships with one (Caddy) and can start it for you.
- The files live in `~/cadence-music` on the server. The important folder is `~/cadence-music/deploy`:

| File | What it is |
| --- | --- |
| `install.sh` | The one-line installer. |
| `setup.sh` | The interactive setup wizard. Writes `.env`. |
| `.env` | Your settings (domain, ports, keys…). Created by the wizard. See [[Configuration]]. |
| `docker-compose.yml` | Tells Docker how to run the `server` container and, optionally, the `caddy` container. |
| `Caddyfile` | Written by the wizard when Cadence runs its own HTTPS server. |
| `Caddyfile.example` | A sample for people who run their own Caddy. |

## Requirements

- A Linux machine (the installer refuses to run elsewhere; on Windows or macOS you only install the apps). Ubuntu and Debian are the tested choices, and Fedora/RHEL-style systems with `dnf` also work for the tool install step.
- Either log in as `root` or as a user who can run `sudo`.
- A domain pointing at the machine (DNS A record) and ports 80 and 443 open, if you want HTTPS, which you do for anything outside your home network.
- About 1 GB of RAM. Building the image the first time is the heaviest moment.

## The one-line installer (`deploy/install.sh`)

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash
```

Step by step, this is what happens:

1. **Checks** it's running on Linux and from an interactive terminal (it needs to ask you questions).
2. **Uses `sudo`** for anything privileged if you're not root.
3. **Installs `git` and `curl`** if they're missing, with `apt-get` (Ubuntu/Debian) or `dnf` (Fedora/RHEL). On other systems it asks you to install them yourself.
4. **Installs Docker** if `docker` or the `docker compose` plugin is missing. It asks first ("Install Docker now using Docker's official script (get.docker.com)?") and then runs Docker's official installer.
5. **Downloads Cadence** with `git clone` into `~/cadence-music`. To put it somewhere else, set `CADENCE_DIR` first: `CADENCE_DIR=/opt/cadence bash -c "$(curl -fsSL …)"`. If that folder already exists it runs `git pull` to update instead.
6. **Runs the setup wizard** if there is no `deploy/.env` yet. If there is one, you're updating: it rebuilds and restarts the server with the newly downloaded version and skips the questions.

Prefer to read before you run? Download the script first, look at it, then run it:

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh -o install.sh
less install.sh
bash install.sh
```

## The setup wizard (`deploy/setup.sh`), question by question

Run it any time with `~/cadence-music/deploy/setup.sh`. Press Enter to accept a `[default]`. Answers can't contain single quotes.

**"A .env already exists. Replace it (a backup is kept)?"** — Only asked when you re-run it. **y** copies the old file to `.env.backup-<date>` and asks everything again; **n** exits without changing anything.

### Address

**Domain** — the name people will type, e.g. `music.example.com`. The wizard strips `https://` and trailing slashes if you paste them. Everything else (links in the app, sign-in redirects) is built from this.

### HTTPS

**"Do you already run a web server (Caddy, nginx, Traefik) on this machine?"**

- **n** (the default on a fresh machine): Cadence starts its **own Caddy** next to the server. Caddy requests a free certificate from Let's Encrypt automatically and renews it forever. This needs ports 80 and 443 free and DNS pointing at the machine.
- **y**: Cadence won't touch ports 80/443. At the end, the wizard prints a configuration block for you to add to your own proxy (see *Using your own reverse proxy* below). The wizard suggests **y** if it sees something already listening on port 80 or 443.

**Local port for the reverse proxy to reach `[8787]`** — the port on `127.0.0.1` the container is published on. Only matters if something else already uses 8787, in which case the wizard warns you.

### Music files (optional)

**"Do you keep music files on this server?"**

- **n**: no music folder. Streaming services still work. (An empty `deploy/music` folder is created so Docker has something to mount.)
- **y**: **Music folder** `[/srv/music]` — an absolute path (starts with `/`). If it doesn't exist the wizard offers to create it. The folder is mounted **read-only** into the container, so Cadence can never change or delete your files.

The files must be readable by the container's user (uid 1000, named `node`). Files that are world-readable, which is the normal default, are fine. If a scan finds nothing, check with `ls -l /srv/music`; every file should show `r` in the last group of permissions (e.g. `-rw-r--r--`).

### Accounts

**"Create a local admin account from this file instead?"** `[n]` — The recommended answer is **n**: the server then prints a one-time **setup code** at start-up and you create the admin in the app. Answer **y** if you'd rather set an **Admin username** `[admin]` and a password (typed twice, at least 10 characters, hidden while typing) right here; they're saved in `.env` and the account is created at the first start. This also works as a "break-glass" password account alongside single sign-on.

**"Let people create their own accounts (a sign-up page at https://…)?"** `[n]`

- **n**: sign-up stays **closed**; admins add people in the [[Admin Panel]].
- **y** → **"Require an invite code?"** `[y]`: **y** = **invite-only**; the wizard suggests a random code, or type your own (6–64 letters, numbers, `-`, `_`). **n** = **open**, anyone who finds the page can sign up.

You can change all of this later in the admin panel without re-running the wizard.

### Single sign-on (optional)

**"Sign in with an OIDC provider such as Authentik?"** `[n]` — If **y**, the wizard shows the redirect URI to register with your provider (`https://music.example.com/api/auth/oidc/callback`) and asks for the **Issuer URL**, **Client ID**, **Client secret** (empty for a public client), the **Sign-in button label** `[Authentik]`, and optionally the groups allowed to sign in and the groups that get admin rights. Full walkthrough: [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]].

### Spotify (optional)

**"Share a Spotify app ID with everyone who uses this server?"** `[n]` — If **y**, paste the 32-character **Spotify Client ID** of your developer app. Everyone who signs in to your server then gets Spotify pre-filled. How to get one: [[Spotify]].

### Apple Music (optional)

**"Set up Apple Music now?"** `[n]` — If **y**, enter your **Apple Team ID** (10 characters), **MusicKit Key ID** (10 characters) and the **path to the `AuthKey_XXXXXXXXXX.p8` file** you downloaded from Apple (copy it to the server first, e.g. with `scp`). The wizard checks the file looks like a key and stores its contents in `.env`. See [[Apple Music]].

### Writing the file

The wizard writes `deploy/.env` with permissions `600` (only your user can read it, which matters because it may hold secrets). If Cadence runs its own HTTPS, it also writes `deploy/Caddyfile` and reminds you to point DNS at the machine and open ports 80 and 443. Otherwise it prints the block for your own proxy.

### Starting

**"Build and start the server now?"** `[y]` — runs `docker compose up -d --build`, which builds the image (a few minutes the first time), starts the container(s), then waits up to 60 seconds for `http://127.0.0.1:8787/api/health` to answer. When it does, it prints the **setup code** from the logs and the addresses of the web player and admin panel.

If you answered **n**, start it yourself later:

```bash
cd ~/cadence-music/deploy
docker compose up -d --build
docker compose logs server | grep "setup code"
```

## HTTPS options in detail

### Bundled Caddy (the default)

The wizard sets `COMPOSE_PROFILES=https` in `.env`, which turns on the `caddy` service in `docker-compose.yml`. Caddy listens on ports 80 and 443 (TCP and UDP), proxies to the server container, and keeps its certificates in the `caddy-data` Docker volume. You never renew anything.

The generated `deploy/Caddyfile` is:

```
music.example.com {
	encode zstd gzip
	reverse_proxy server:8787
}
```

Check it's working with `docker compose logs caddy`. The first start shows it obtaining a certificate; errors here almost always mean DNS doesn't point at the machine yet or port 80/443 is blocked.

### Using your own reverse proxy

Answer **y** to the web-server question. The server is then only on `127.0.0.1:8787`, and your proxy forwards `https://music.example.com` to it.

**Caddy** (add to your Caddyfile and reload):

```
music.example.com {
	encode zstd gzip
	reverse_proxy 127.0.0.1:8787
}
```

If your Caddy runs in Docker on a Docker network rather than `network_mode: host`, put both containers on the same network and use `reverse_proxy server:8787` instead.

**nginx** (a minimal server block; use certbot or your usual method for the certificate):

```nginx
server {
    listen 443 ssl http2;
    server_name music.example.com;
    # ssl_certificate ...; ssl_certificate_key ...;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
    }
}
```

**Traefik:** route the host `music.example.com` to `http://127.0.0.1:8787` (or to the `server` container on a shared network).

Note for nginx/Traefik users: see [[Known Issues]] about `X-Forwarded-For` and rate limiting. Make sure your proxy *overwrites* that header rather than appending to whatever the client sent.

## Music files

- Put files anywhere under the folder you chose (`MUSIC_PATH` in `.env`, `/srv/music` by default). Subfolders are fine and are scanned recursively. Folders and files whose names start with a dot are ignored.
- Supported formats: **MP3, FLAC, M4A/AAC, Ogg Vorbis, Opus, WAV and WebM**. Anything else is skipped.
- Title, artist, album, album artist, track number and duration are read from the files' tags (ID3, Vorbis comments, MP4 atoms…). Untagged files show their file name as the title.
- The library is scanned when the server starts, every `SCAN_INTERVAL_MINUTES` (60 by default; `0` turns the timer off) and when you click **Rescan library** in the [[Admin Panel]] or in an app's **Settings → Server**. Only files whose size or modification time changed are re-read, so rescans of a big library are quick.
- Copying files to the server: from your computer, `scp -r ~/Music/Album root@YOUR.SERVER.IP:/srv/music/`, or `rsync -av --progress ~/Music/ root@YOUR.SERVER.IP:/srv/music/`. Then rescan.
- To add a music folder to a server that was set up without one: re-run `setup.sh`, answer **y** to the music question, let it rebuild. Your accounts and history are untouched (they live in a Docker volume, not in `.env`).

## Updating

Run the same install command again; when it finds an existing `.env` it pulls the latest code and rebuilds:

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash
```

Or by hand:

```bash
cd ~/cadence-music && git pull && cd deploy && docker compose up -d --build
```

The server is briefly unavailable while the new container starts (seconds). Database migrations run automatically; you never run them yourself. Apps keep working with older servers where possible (for example, the liked-songs sync quietly stays local if the server is too old to have it), so update the server first, then the apps.

To see which version is running: `curl https://music.example.com/api/health` prints JSON with a `version` field, and the admin panel shows it on **Overview**.

## Data and backups

Everything the server creates lives in the Docker volume **`music-data`**, mounted at `/data` inside the container:

- `music.db` (plus `-wal`/`-shm` files while running): the SQLite database with accounts, sessions, tracks index, plays, likes, playlists and settings.
- `secret.key`: the key that signs stream URLs. If it changes, old stream links stop working, which is harmless.

Your music files are **not** in the volume; they're mounted read-only from `MUSIC_PATH`, so back those up however you already do.

A simple backup of the volume to a tar file:

```bash
docker run --rm -v cadence_music-data:/data -v "$PWD":/backup alpine tar czf /backup/cadence-data.tgz -C /data .
```

And to restore it onto a fresh install (with the server stopped: `docker compose down`):

```bash
docker run --rm -v cadence_music-data:/data -v "$PWD":/backup alpine sh -c "rm -rf /data/* && tar xzf /backup/cadence-data.tgz -C /data"
```

(`cadence_music-data` is the volume's full name: the compose project `cadence` plus `music-data`. `docker volume ls` shows it.) Also keep a copy of `deploy/.env`; it has your settings and any keys.

## The first-run setup code

When the server starts with **no accounts at all**, it generates a random code and logs:

```
First-run setup code: <code> — enter it in the app to create the admin account
```

Whoever enters it first (in the web player, desktop app or iOS app, on the **Connect your server** step) becomes the admin. The code is then thrown away. Restarting a server that still has no accounts generates a new code. Wrong guesses are rate-limited per IP address. Find it again any time with:

```bash
cd ~/cadence-music/deploy && docker compose logs server | grep "setup code"
```

## Useful commands

All from `~/cadence-music/deploy` (add `sudo` in front of `docker` if your user isn't in the `docker` group):

| Command | What it does |
| --- | --- |
| `docker compose ps` | Shows whether `server` (and `caddy`) are running and healthy. |
| `docker compose logs -f server` | Follows the server log (Ctrl+C to stop). |
| `docker compose logs caddy` | HTTPS/certificate log. |
| `docker compose restart server` | Restarts the server with the same settings. |
| `docker compose up -d` | Applies `.env` changes by recreating the container (a plain restart doesn't re-read `.env`). |
| `docker compose up -d --build` | Rebuilds after a `git pull`. |
| `docker compose down` | Stops and removes the containers. Data in the volumes stays. |
| `./setup.sh` | Re-runs the wizard (backs up `.env` first). |

## Doing it entirely by hand

If you'd rather not run any script:

```bash
git clone https://github.com/Hornet-Linux/cadence-music.git
cd cadence-music/deploy
cp .env.example .env
nano .env            # set PUBLIC_URL, MUSIC_PATH, and anything else from the Configuration page
# For bundled HTTPS, also add COMPOSE_PROFILES=https to .env and write a Caddyfile like the one above.
docker compose up -d --build
docker compose logs server | grep "setup code"
```

Then put a reverse proxy in front as described above, and open `https://your-domain/app`.

## Running it without Docker (for development only)

See [[Development]]. The production path is Docker; running `node` directly is for working on the code.
