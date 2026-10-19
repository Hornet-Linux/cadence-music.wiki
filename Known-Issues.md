# Known Issues

Bugs and gaps that are known and tracked on GitHub, with what they mean for you and how to work around them until they're fixed. The full, current list is at https://github.com/Hornet-Linux/cadence-music/issues.

## Security-related

### #3 — Sign-in rate limits can be bypassed behind some proxies

**[Issue #3](https://github.com/Hornet-Linux/cadence-music/issues/3).** The server limits failed sign-ins, setup-code and sign-up attempts per IP address. Behind a reverse proxy it learns the address from the `X-Forwarded-For` header (`TRUST_PROXY=true`), and today it trusts *every* hop in that header. If the proxy *appends* to the header instead of replacing it, a client can put a different fake address in each request and never hit the limit, which allows unlimited password guessing.

- **Not affected:** the bundled Caddy and a default Caddy setup (they overwrite the header from untrusted clients).
- **Affected:** nginx with the common `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` (appends), and Traefik configured to trust forwarded headers from clients.
- **Workaround:** have the proxy set the header from the real connection only, e.g. nginx `proxy_set_header X-Forwarded-For $remote_addr;`; in Traefik don't enable `forwardedHeaders.insecure` and don't list untrusted IPs in `trustedIPs`. And keep strong passwords.
- The fix will make the server trust only one proxy hop by default.

### #5 — Signing out of the web player leaves Spotify connected

**[Issue #5](https://github.com/Hornet-Linux/cadence-music/issues/5).** In the browser, **Sign out** ends your Cadence session but the Spotify connection stays in that browser's storage, so the next person on the same computer could play through your Spotify.

- **Workaround:** on a shared computer, click **Disconnect** under **Settings → Spotify** before signing out, or use a private window.
- Not an issue in the desktop app (per-user, encrypted storage).

### #6 — The web player has no Content-Security-Policy

**[Issue #6](https://github.com/Hornet-Linux/cadence-music/issues/6).** The landing page and admin panel send a strict CSP; the web player at `/app` doesn't yet. It still sends `X-Frame-Options: DENY` and `Referrer-Policy: no-referrer`. A CSP would add defence in depth against injected scripts; there's no known way to inject one today.

## Other bugs

### #4 — `setup.sh` can fail to start the server when you aren't in the `docker` group

**[Issue #4](https://github.com/Hornet-Linux/cadence-music/issues/4).** The wizard tries `sudo docker` when plain `docker` doesn't work, but on some systems the start step still fails with a permissions error.

- **Workaround:** after the wizard writes `.env`, run `sudo docker compose up -d --build` yourself from `deploy/`, then `sudo docker compose logs server | grep "setup code"`. Or add your user to the `docker` group (`sudo usermod -aG docker $USER`, then log in again) before running the installer.

### #7 — Expired sessions are never cleaned up

**[Issue #7](https://github.com/Hornet-Linux/cadence-music/issues/7).** Sessions stop working after 90 days of inactivity, but their rows stay in the database, so the **sessions** count per person in the admin panel grows over time. The *active sessions* number on Overview (last 7 days) is accurate.

- **Workaround:** none needed; it's cosmetic. An admin's **Sign out** on a person clears their rows.

## Limitations (by design, for now)

Not bugs, but things people ask about:

- **Spotify can't play on iPhone/iPad** (web player or iOS app): Spotify's Web Playback SDK doesn't support iOS web views. Library browsing works.
- **Only Spotify liked songs** (first 2,000) are imported; Spotify playlists and albums aren't, yet.
- **Apple Music needs a paid Apple Developer membership** for the server's key. That's Apple's rule.
- **Local files aren't remembered** between desktop app launches; add them again.
- **No album art for server files** yet (artwork extraction is on the roadmap); artwork from Spotify and Apple Music shows.
- **No drag-and-drop reordering** in playlists.
- **Single sign-on can only be configured in `.env`**, not from the admin panel.
- **No self-service password change**; an admin resets it.
- **The Mac app isn't notarized** and the Windows installer isn't code-signed, hence the first-launch warnings.

## Reporting a new one

Open an issue with steps to reproduce, the server version from `/api/health`, which app (desktop/web/iOS) and relevant log lines. For security problems, see [[Security]] → *Reporting a vulnerability*.
