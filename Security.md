# Security

- **Passwords** are hashed with scrypt. **Session tokens** are random; only their SHA-256 hashes are stored.
- **First admin** needs the one-time setup code from the server log, so nobody can claim a new server before its owner.
- **SSO** uses PKCE; the client secret stays on the server; desktop sign-in codes are tied to the app's own PKCE challenge.
- **Desktop secrets** (Cadence and Spotify tokens) are encrypted with the OS keychain. Spotify's long-lived token never reaches the interface.
- **Streams** use short-lived HMAC-signed URLs.
- **The Apple Music key** never leaves the server.
- **Network:** the server listens on `127.0.0.1` only; put it behind HTTPS (bundled Caddy or your own proxy). The API uses tokens, never cookies.
- **Pages:** the landing and admin pages send a strict nonce-based Content-Security-Policy and refuse to be framed.
- **Rate limits:** failed sign-ins and setup-code attempts per IP; 5 sign-ups per hour per IP.

Open security issues are listed on [[Known Issues]]. To report a vulnerability, open an issue (without exploit details) or contact the maintainers.
