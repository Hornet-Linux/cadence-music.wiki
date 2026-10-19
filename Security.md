# Security

What Cadence does to keep your server and accounts safe, what you should do, and how to report a problem.

## What you should do (checklist)

- [ ] Put the server behind **HTTPS**. The bundled Caddy does it automatically; otherwise use your own proxy. Never expose port 8787 directly to the internet (the compose file binds it to `127.0.0.1`, so you'd have to go out of your way).
- [ ] **Claim the server right after installing** by entering the setup code. Until then anyone who finds the code in your logs could become admin (they'd need access to your machine, but still).
- [ ] Keep **sign-up closed or invite-only** on a server reachable from the internet.
- [ ] Use a **long password** for the admin account (10 characters is the minimum; use more) and keep `deploy/.env` private; it may hold your OIDC secret and Apple key. The wizard creates it readable only by your user.
- [ ] **Update** regularly (re-run the install command). Watch the [[Known Issues]] page and the GitHub issues with the *security* label.
- [ ] **Back up** the `music-data` volume (see [[Self-Hosting]]); a backup is also how you recover from a mistake.
- [ ] If you use nginx or Traefik, make sure they set `X-Forwarded-For` themselves rather than passing through what the client sent (see [[Known Issues]] #3).

## What the server does

- **Passwords** are hashed with **scrypt** (a memory-hard algorithm) and never stored or logged in clear text.
- **Sessions** are random 32-byte tokens; the database keeps only their **SHA-256 hash**. Stealing the database doesn't give anyone a usable token. Idle sessions expire after 90 days.
- **The first admin** can only be created with the one-time **setup code** printed to the server's log (or by `ADMIN_USERNAME`/`ADMIN_PASSWORD` in `.env`). Guesses are rate-limited.
- **Rate limits** per IP address: 10 failed sign-ins (or setup/invite code attempts) per 15 minutes; 5 sign-ups per hour. Behind a proxy, the real IP comes from `X-Forwarded-For` when `TRUST_PROXY` is on (the default).
- **Single sign-on** uses authorization code + **PKCE**; the client secret stays on the server; ID-token claims (issuer, audience, authorized party, expiry, nonce) are validated; the desktop hand-off code is bound to the app's own PKCE challenge, single-use and expires in 2 minutes; redirects only go to loopback addresses or the server's own web player.
- **Streams** use short-lived (6 hour) HMAC-signed URLs, so the audio element never carries your session token, and the signing secret is generated with 256 bits of randomness.
- **Paths:** stream requests are resolved inside the music folder only; a track row pointing outside it is refused.
- **Uploads from clients** (history, likes, playlists) are validated: text lengths capped, artwork links must be `https://`, timestamps can't be in the future.
- **Headers:** every response has `X-Content-Type-Options: nosniff`. The landing page and the admin panel send a strict **nonce-based Content-Security-Policy** and `X-Frame-Options: DENY`. The web player sends `X-Frame-Options: DENY` and `Referrer-Policy: no-referrer` (its CSP is still to do; see [[Known Issues]] #6).
- **CORS** allows any origin because the API uses bearer tokens, never cookies, so a malicious site can't ride on your session.
- **The Apple Music key** never leaves the server; apps get short-lived developer tokens.
- **The Docker image** runs as an unprivileged user, mounts music read-only, and has a health check. The server listens on localhost only.

## What the apps do

- **Desktop:** your Cadence session token and Spotify tokens are encrypted at rest with the OS keychain (Windows DPAPI / macOS Keychain) through Electron's `safeStorage`. Spotify's refresh token stays in the main process; the interface only sees short-lived access tokens. `nodeIntegration` is off and `contextIsolation` is on, so the web content can't reach Node.js.
- **Web player:** tokens live in the browser's storage for your server's origin, like any web app. On a shared computer, **sign out and disconnect Spotify** when you're done ([[Known Issues]] #5).
- **iOS:** the web view keeps its own cookie/storage jar inside the app's sandbox. The app allows plain-http servers for home networks; use https for anything else.

## Reporting a vulnerability

Please **don't** post exploit details in a public issue. Open a [GitHub issue](https://github.com/Hornet-Linux/cadence-music/issues) that says you've found a security problem and how to reach you, or contact the maintainers directly, and they'll get back to you. Known, tracked problems are listed on [[Known Issues]].
