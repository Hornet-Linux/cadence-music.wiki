# Single Sign-On (OIDC)

Cadence works with any OpenID Connect provider: Authentik, Keycloak, Authelia, Zitadel, Google and others. Once it's set up, the apps show a **Sign in with ...** button.

## Authentik

1. **Applications → Providers → Create → OAuth2/OpenID Provider**
   - Client type: **Confidential**
   - Redirect URI (strict): `https://music.example.com/api/auth/oidc/callback`
   - Scopes: the defaults (`openid`, `profile`, `email`). `profile` includes groups.
2. Create an **Application** that uses that provider (e.g. slug `cadence`) and bind the users or groups allowed in.
3. Copy the Client ID, the Client Secret and the **Issuer** (`https://auth.example.com/application/o/cadence/`).
4. Put them in `deploy/.env` (or answer the questions in `setup.sh`):

```ini
PUBLIC_URL=https://music.example.com
OIDC_ISSUER=https://auth.example.com/application/o/cadence/
OIDC_CLIENT_ID=...
OIDC_CLIENT_SECRET=...
OIDC_NAME=Authentik
OIDC_ALLOWED_GROUPS=music-users   # optional
OIDC_ADMIN_GROUPS=music-admins    # optional
```

5. Run `docker compose up -d`.

Setting up OIDC from the admin panel is planned. Today it's done in `.env` only.

## How it works

- Authorization code flow with **PKCE**. The client secret never leaves the server.
- **Desktop:** following RFC 8252, the app opens your browser. After you sign in, the server redirects to a temporary listener on `127.0.0.1` with a one-time code tied to the app's own PKCE challenge, so a code intercepted on the machine is useless. The app swaps it for a session at `POST /api/auth/exchange`.
- **Web:** the server only redirects to loopback addresses or exactly `PUBLIC_URL` + `/app/auth/callback`.
- ID token claims (issuer, audience, authorized party, expiry, nonce) are checked. Group claims can limit who signs in and who becomes an admin.
