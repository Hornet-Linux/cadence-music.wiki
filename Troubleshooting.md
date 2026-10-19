# Troubleshooting

Problems, roughly in the order you'd meet them. Each one says how to check and what to do. Commands for the server are run over SSH from `~/cadence-music/deploy` unless stated; add `sudo` before `docker` if your user isn't in the `docker` group.

**First, the two most useful commands:**

```bash
docker compose ps            # is it running? "healthy"?
docker compose logs --tail 100 server   # what did it say?
```

And from your own computer, `curl https://your-domain/api/health` should print JSON. If it does, the server and HTTPS are fine and the problem is elsewhere.

## Installing

**The installer says *"run this from an interactive terminal"*.**
It needs to ask questions. Run it from an SSH session, not from a script or a cron job.

**`permission denied while trying to connect to the Docker daemon socket`**
Your user isn't allowed to use Docker. Either put `sudo` before `docker compose …`, or add yourself to the group and log out and in again:

```bash
sudo usermod -aG docker $USER
```

**The setup wizard finished but said *"The server didn't answer yet"*.**
The build may just have been slow. Wait a minute, then `docker compose ps`. If `server` isn't `healthy`, read `docker compose logs server`; a configuration error (for example `PUBLIC_URL is required when OIDC is configured`) is printed there and the container keeps restarting until you fix `.env` and run `docker compose up -d`.

**I lost the setup code.**

```bash
docker compose logs server | grep "setup code"
```

If nothing is printed, restart with `docker compose restart server`; a server with no accounts prints a new code at every start.

**The setup code says invalid.**
Codes are single-use and tied to one server start. Copy it exactly (no spaces); if it still fails, restart the server for a fresh one. Too many wrong tries blocks your IP for 15 minutes.

## HTTPS and reaching the server

**`https://your-domain` doesn't load, or shows a certificate error.**

1. DNS: on your computer, `nslookup your-domain` (or `ping`) must show the server's IP. If not, fix the A record and wait.
2. Firewall: ports 80 and 443 must be open in your provider's firewall **and** on the machine (`sudo ufw status` on Ubuntu; `sudo ufw allow 80,443/tcp` if needed).
3. Nothing else on those ports: `sudo ss -ltnp | grep -E ':80 |:443 '` should list only Caddy (docker-proxy).
4. Read `docker compose logs caddy`. "obtaining certificate" followed by errors usually means 1 or 2.
5. Check the `https` profile is on: `grep COMPOSE_PROFILES .env` should print `COMPOSE_PROFILES='https'` when you want the bundled Caddy.

**It works with `http://127.0.0.1:8787` on the server but not from outside.**
That's expected: the server only listens locally. Your reverse proxy (bundled Caddy or your own) is what's reachable. See the point above or [[Self-Hosting]] → *Using your own reverse proxy*.

**My own nginx/Traefik proxies it, but sign-in or stream links are wrong.**
Make sure `PUBLIC_URL` in `.env` is the exact public address with `https://`, and that the proxy passes `Host` and `X-Forwarded-Proto`. Run `docker compose up -d` after changing `.env`.

## Signing in

**I forgot the admin password.**
Another admin can reset it in the [[Admin Panel]]. If you're the only admin: add `ADMIN_USERNAME='rescue'` and `ADMIN_PASSWORD='a-long-temporary-password'` to `.env`, run `docker compose up -d` (this creates a second admin at start-up), sign in to `/admin` as `rescue`, reset your real account's password, then delete `rescue` and remove the two lines.

**"too_many_attempts" / Try again later.**
Ten failed attempts from your IP in 15 minutes. Wait 15 minutes. If this happens without you trying, someone is guessing; keep your password long and consider invite-only or closed sign-up.

**The "Sign in with …" (SSO) button is missing.**
`OIDC_ISSUER`, `OIDC_CLIENT_ID` and `PUBLIC_URL` must all be set. Check `docker compose logs server | head` for a start-up error, and `curl https://your-domain/api/health` for `"oidc"`.

**SSO sign-in fails with *access_denied*.**
Your provider refused (the user isn't bound to the application), or `OIDC_ALLOWED_GROUPS` is set and the person isn't in any of those groups.

**SSO sign-in ends on *"This sign-in link has expired"*.**
Took longer than 10 minutes, or the browser lost the state (private window closed, cookies blocked). Start again from the app.

**Desktop app: the browser opened for sign-in but the app says nothing.**
The app listens on a local port for the browser's answer. A firewall or security product blocking local connections prevents it; allow Cadence, then retry. Also check the browser actually completed the sign-in and showed the "you can close this" page.

**The app says *This server uses plain http*.**
You typed `http://…`. It still works, but passwords and music travel unencrypted. Use `https://` for anything beyond your home network.

## Music files

**The library is empty / Rescan finds 0 tracks.**

1. Is the folder mounted? `grep MUSIC_PATH .env` and `ls -la <that path>` on the server.
2. Permissions: files must be readable by uid 1000: `ls -l` should show `r` for "others" (e.g. `-rw-r--r--`). Fix with `sudo chmod -R o+rX /srv/music`.
3. Formats: only MP3, FLAC, M4A/AAC, Ogg/Opus, WAV and WebM; dot-folders are skipped.
4. Did you change `MUSIC_PATH` after starting? Run `docker compose up -d` so the container is recreated with the new mount.
5. Watch a scan: `docker compose logs -f server` while clicking **Rescan library** in the admin panel.

**Tags are wrong (title shows the file name, no album art).**
Cadence reads the files' own tags; fix them with a tagger (MusicBrainz Picard, Mp3tag) and rescan. Embedded album art isn't extracted yet (planned).

**Playback stops or stutters only for server files.**
Check the server's upload bandwidth and the proxy: with nginx, `proxy_buffering off` helps streaming. `curl -I -H "Range: bytes=0-100" "<a stream url>"` should answer `206 Partial Content`.

## Spotify

**"INVALID_CLIENT: Invalid redirect URI".**
Add the exact redirect URI to your Spotify app's settings: `http://127.0.0.1:43821/callback` for the desktop app and `https://your-domain/app/spotify/callback` for the web player. Save, then retry.

**Spotify connects but songs won't play (*Can't play this right now*).**
Premium is required. On the desktop, use the official installer (VMP-signed). On iPhone/iPad and in mobile browsers Spotify playback isn't possible. The Spotify account must also be on the app's **User Management** list.

**Only part of my liked songs show up.**
The first 2,000 are imported. Click **Reload** under Settings → Spotify after liking new songs.

More in [[Spotify]].

## Apple Music

**Apple Music says it's unavailable.**
The server has no MusicKit key, or it's wrong. See [[Apple Music]]; `docker compose logs server` shows a start-up error for a bad key.

**Songs won't play.**
The Apple ID needs an active Apple Music subscription.

## The apps

**Windows: "Windows protected your PC".**
The installer isn't signed with a paid certificate. Click **More info → Run anyway**.

**macOS: "Cadence can't be opened" / "is damaged".**
Right-click the app → **Open** → **Open**, or **System Settings → Privacy & Security → Open Anyway**. See [[Desktop App]].

**iPhone: the app won't open any more.**
Free Apple ID signatures last 7 days; re-sign it with Sideloadly/AltStore. See [[iOS App]].

**The desktop app shows an old version of the interface after a server update.**
The desktop app has its own copy of the interface; install the new desktop release. The web player and iOS app pick up the server's version on the next reload.

**Likes or playlists made on one device don't show on another.**
Both devices must be signed in to the same server account, and the server must be 0.2.0 or newer (`/api/health` shows the version). Changes made offline upload on the next connection; restart the app to force a sync.

**Something looks broken in the web player.**
Hard-refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`). If it persists, open the browser's developer console (F12) and include the red errors when you report it.

## Still stuck?

Open an issue at https://github.com/Hornet-Linux/cadence-music/issues with: what you did, what you expected, what happened, the server version (`/api/health`), and the relevant lines from `docker compose logs server`. Remove anything secret (tokens, the setup code if unused, your `.env`).
