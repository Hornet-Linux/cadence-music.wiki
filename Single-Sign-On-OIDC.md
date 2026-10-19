# Single Sign-On (OIDC)

Let people sign in to Cadence with the account they already have on your identity provider, so there's one login for everything you host. Cadence speaks **OpenID Connect (OIDC)**, which Authentik, Keycloak, Authelia, Zitadel, Pocket ID, Google, Microsoft Entra and most others support.

Once it's set up, every app shows a **Sign in with <name>** button. The first sign-in creates the person's Cadence account automatically.

## Before you start

You need:

- A running Cadence server with `PUBLIC_URL` set (the wizard sets it). Single sign-on **requires HTTPS**; providers refuse plain http redirect URIs.
- Admin access to your identity provider.
- The **redirect URI** Cadence uses, which you'll register with the provider:

  ```
  https://music.example.com/api/auth/oidc/callback
  ```

  (replace the domain with yours; it must match `PUBLIC_URL` exactly).

## Step 1: Create the application in your provider

### Authentik

1. In the Authentik admin interface go to **Applications → Providers** and click **Create**. Choose **OAuth2/OpenID Provider** and click **Next**.
2. Fill in:
   - **Name:** `Cadence`
   - **Authorization flow:** your usual one (e.g. *default-provider-authorization-implicit-consent*)
   - **Client type:** **Confidential**
   - **Redirect URIs/Origins:** `https://music.example.com/api/auth/oidc/callback`, matching mode **Strict**
   - **Scopes:** leave the defaults (`openid`, `profile`, `email`). Authentik's `profile` scope includes the user's groups, which is what the group settings below use.
   - **Subject mode:** the default (*Based on the User's hashed ID*) is fine.
3. Click **Finish**. Open the provider you just made and copy three things: the **Client ID**, the **Client Secret**, and the **OpenID Configuration Issuer** URL, which looks like `https://auth.example.com/application/o/cadence/`.
4. Go to **Applications → Applications → Create**: **Name** `Cadence`, **Slug** `cadence`, **Provider** the one above, **Launch URL** `https://music.example.com/app` (optional, puts a tile on the user dashboard). Click **Create**.
5. Still on the application, open **Policy / Group / User Bindings** and bind the groups or users who may use Cadence. People without a binding get *access denied* at the provider.

### Keycloak

1. In your realm, **Clients → Create client**: type *OpenID Connect*, **Client ID** `cadence`, click **Next**.
2. Turn on **Client authentication** (that makes it confidential), keep *Standard flow* checked, click **Next**, then **Save**.
3. **Settings → Valid redirect URIs:** `https://music.example.com/api/auth/oidc/callback`. Save.
4. **Credentials** tab: copy the **Client secret**.
5. The issuer is `https://keycloak.example.com/realms/<realm>`.
6. For groups, add a *Group Membership* mapper to the client (Client scopes → `cadence-dedicated` → Add mapper) with token claim name `groups`, and tick *Add to ID token* and *Add to userinfo*.

### Any other provider

Register a confidential OIDC client with the redirect URI above and the scopes `openid profile email`. Note the issuer URL (the one whose `/.well-known/openid-configuration` document exists), the client ID and the secret. If you want to use groups, make sure the provider sends a `groups` claim in the ID token or the userinfo response.

## Step 2: Tell Cadence about it

Either re-run the wizard (`~/cadence-music/deploy/setup.sh`) and answer **y** to *Sign in with an OIDC provider?*, or add these lines to `deploy/.env`:

```ini
PUBLIC_URL='https://music.example.com'
OIDC_ISSUER='https://auth.example.com/application/o/cadence/'
OIDC_CLIENT_ID='paste-the-client-id'
OIDC_CLIENT_SECRET='paste-the-client-secret'
OIDC_NAME='Authentik'
# Optional:
# OIDC_ALLOWED_GROUPS='music-users'
# OIDC_ADMIN_GROUPS='music-admins'
```

Then apply:

```bash
cd ~/cadence-music/deploy && docker compose up -d
```

Check `docker compose logs server | tail -20`: a configuration mistake (missing `PUBLIC_URL`, issuer without client ID, …) stops the server with a message saying what's wrong. `curl https://music.example.com/api/health` should now show `"oidc": {"name": "Authentik"}`.

## Step 3: Sign in

Open the web player or the desktop app, go to **Settings → Server**, and click **Sign in with Authentik**.

- **Web player:** the page goes to your provider, you sign in, and it returns to `/app` signed in.
- **Desktop app:** your default browser opens at the provider. After signing in, the browser shows a short "you can close this tab" page and the app is signed in. The button reads *Waiting for browser…* while this happens.
- **iOS app:** like the web player, inside the app.

## Groups: who may sign in, who's an admin

Both settings are comma-separated group names, as your provider spells them.

- **`OIDC_ALLOWED_GROUPS`** — when set, a person must be in at least one of these groups or sign-in fails with *Access denied*. When unset, anyone your provider lets through gets an account.
- **`OIDC_ADMIN_GROUPS`** — when set, members of these groups are admins and everyone else signing in through SSO is a member; this is re-evaluated at every sign-in, so removing someone from the group removes their admin rights the next time they sign in. When unset, SSO never changes admin rights and you manage them in the admin panel.

Cadence reads groups from the `groups` claim of the ID token, and if it isn't there, from the provider's userinfo endpoint.

## Keeping a password login

It's wise to keep one password admin account (created with the setup code or `ADMIN_USERNAME`/`ADMIN_PASSWORD`) so you can still get in if the identity provider is down. Both methods show on the sign-in screen when both exist.

## Changing it later

Edit `.env` and run `docker compose up -d`. Changing the issuer or client ID creates a new identity for everyone (accounts are matched on issuer + subject), so people would get fresh accounts; changing only the secret, name or groups is harmless. Setting this up from the admin panel is planned but not available yet.

## How it works (security notes)

- Authorization code flow with **PKCE**. The client secret is only ever used by the server.
- **Desktop app:** following the native-app pattern (RFC 8252), the app opens the system browser, and the server only agrees to redirect back to a loopback address (`127.0.0.1`). It hands the app a one-time code bound to the app's own PKCE challenge, which the app exchanges at `POST /api/auth/exchange` for a session. A code intercepted on the machine is useless without the app's verifier, and expires after 2 minutes.
- **Web player:** the only non-loopback redirect the server accepts is exactly `PUBLIC_URL + /app/auth/callback`.
- The ID token's issuer, audience, authorized party, expiry and nonce are validated. The token arrives directly from the provider's token endpoint over TLS.
- Sign-in attempts that don't complete expire after 10 minutes.
