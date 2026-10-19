# Accounts and Sign-in

Who can use your server, how they get an account, and how signing in works.

## Two kinds of account

- **Password accounts** live on your server: a username and a password you (or the person) chose.
- **Single sign-on (SSO) accounts** are created automatically the first time someone signs in through your identity provider (Authentik, Keycloak, …). They have no Cadence password. See [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]].

Both kinds are the same once signed in. The admin panel shows an **SSO** badge on the second kind. An account can be both (an SSO user whose password an admin set).

## Admins and members

- **Members** can listen, like, make playlists and see their own history.
- **Admins** can also open the [[Admin Panel]] (`/admin`), rescan the library, and manage people and sign-up. The first account on a server is an admin. There's always at least one admin: the last one can't be demoted or deleted.

## Getting an account

| Way | Who does it | When it's used |
| --- | --- | --- |
| **Setup code** | The owner, once | The very first account on a new server. Becomes an admin. See [[Getting Started]]. |
| **`ADMIN_USERNAME` / `ADMIN_PASSWORD`** in `.env` | The owner | An alternative first admin, or a "break-glass" password login next to SSO. See [[Configuration]]. |
| **Admin panel → People → Add someone** | An admin | The normal way to add friends and family. The admin picks the username and a starting password and tells the person. |
| **Sign-up** | The person themselves | Only when the admin has opened sign-up (see below). From the landing page at `https://your-domain/` or inside any app (**New here? Create an account**). |
| **Single sign-on** | Automatic | The first sign-in through your provider creates the account. |

## Sign-up modes

Set on the **Sign-up** tab of the admin panel (or `SIGNUP_MODE` in `.env`; the panel wins):

- **Closed** (default): nobody can sign up. Admins add people.
- **Invite-only**: anyone with the **invite code** can sign up. Share the link shown on the Sign-up tab plus the code. Good for a server on the internet.
- **Open**: anyone who finds the page can sign up. Only sensible for a server that isn't reachable from the internet.

Rules that always apply: sign-up is closed until the first admin exists, and one IP address can create at most **5 accounts per hour**.

### The landing page

`https://your-domain/` is a small public page: when sign-up is open it has a **Create your account** form (name, username, password, and the invite code if needed); when it's closed it says so, with a **Download for Windows** button (the link is `APP_DOWNLOAD_URL`, the latest release by default). After signing up it shows the server address to type into the apps.

## Usernames and passwords

- **Usernames:** 1–48 characters from letters, numbers, `.`, `-`, `_` and `@`. Case doesn't matter (`Anna` and `anna` are the same account). An email address is a valid username.
- **Display name:** optional, up to 80 characters; shown instead of the username in the apps and the admin panel.
- **Passwords:** at least 10 characters, no other rules. Stored only as a scrypt hash; nobody, including admins, can read a password back.

**Changing a password:** there's no self-service password change yet; an admin resets it from the People tab (**Reset password**), which also signs that person out everywhere. **Forgot the admin password** and you're the only admin? See [[Troubleshooting]].

## Signing in

In every app the sign-in lives on the **Connect your server** step of the wizard and under **Settings → Server**. The server tells the app which methods exist:

- a **Sign in with <provider>** button when SSO is set up;
- **Username / Password** fields when at least one password account exists;
- **New here? Create an account** when sign-up is open.

A brand-new server shows the setup-code form instead.

## Sessions

- Signing in gives the app a random **session token**. The server stores only a hash of it, so a stolen database can't be used to impersonate anyone.
- A session lasts as long as it's used; it expires after **90 days without use**.
- Where the token is kept: encrypted with the OS keychain in the desktop app; in the browser's storage for the web player and the iOS app.
- **Sign out** (bottom of Settings) ends that device's session only. An admin can end **all** of a person's sessions with **Sign out** on the People tab, and resetting a password does that automatically.
- The admin panel's *active sessions* number counts sessions used in the last 7 days.

## Protection against guessing

- After **10 failed password sign-ins** from one IP address within 15 minutes, further attempts from that address are refused (`too_many_attempts`) until the window passes. The same counter covers wrong setup codes and wrong invite codes.
- Sign-up is limited to 5 accounts per hour per IP.
- These limits rely on knowing the visitor's real IP. Behind the bundled Caddy that's automatic; behind nginx or Traefik, read [[Known Issues]].
