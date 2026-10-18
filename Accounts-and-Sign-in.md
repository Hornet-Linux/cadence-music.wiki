# Accounts and Sign-in

## Ways to get an account

| Way | When |
| --- | --- |
| **Setup code** | The very first account on a new server. It becomes an admin. |
| **`ADMIN_USERNAME` / `ADMIN_PASSWORD`** | Alternative way to create the first admin, from `.env`. |
| **Sign-up** | When sign-up is `open` or `invite`: on the landing page at `/` or in the app. |
| **An admin creates it** | People tab in the [[Admin Panel]]. |
| **Single sign-on** | The first OIDC sign-in creates the account. See [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]]. |

## Sign-up modes

- **Closed** (default): only admins add people.
- **Invite-only**: people need the invite code.
- **Open**: anyone with the link.

Sign-up stays closed until the server's owner has claimed it, and is limited to 5 accounts per hour from one IP. Change the mode any time in the [[Admin Panel]]; that overrides `SIGNUP_MODE`.

## Rules

- Usernames: letters, numbers, `.`, `-`, `_` and `@`, up to 48 characters. Case doesn't matter.
- Passwords: at least 10 characters, stored hashed with scrypt.

## Sessions

- Signing in returns a random token. The server only stores its SHA-256 hash.
- Sessions end after 90 days without use.
- The desktop app encrypts the token with the OS keychain; the web player keeps it in browser storage.
- Admins can sign a person out everywhere. A password reset does this automatically.
- Repeated failed password sign-ins from one IP are slowed down (rate-limited).
