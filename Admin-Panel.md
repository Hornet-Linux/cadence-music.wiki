# Admin Panel

The admin panel is a web page at **`https://your-domain/admin`** for managing your server: who has an account, whether people can sign up, and a few status numbers. Only admins can use it.

## Signing in

Open the address and sign in with an admin **username and password**. (The panel uses password sign-in only; if your only admin signs in through single sign-on, give them a password with another admin's **Reset password**, or keep a password admin, see [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]].) Members who try get *forbidden*.

You stay signed in for that browser tab. **Sign out** is at the bottom of the left menu, and **Open web player ↗** takes you to `/app`.

## Overview tab

- **Version** of the server (handy when updating).
- Counts: **accounts**, how many are **admins**, **active sessions** (used in the last 7 days), **plays** recorded, and **tracks** in the server's music library.
- The current **sign-up** mode and invite code.
- **Single sign-on**: the provider name and issuer, or *off*.
- The **public URL** the server believes it has.
- **Rescan library**: starts a scan of the music folder and waits for it, then shows *Scan done: N tracks (M new)*. Use it after copying files to the server.

## People tab

A table of every account:

| Column | Shows |
| --- | --- |
| Person | Display name, `@username`, email if known |
| Role | **Admin** or **Member**, plus an **SSO** badge for accounts that sign in through your provider |
| Last seen | When they last used an app, and their play and session counts |
| Actions | The buttons below (your own row just says **You**) |

Actions for each person:

| Button | What it does |
| --- | --- |
| **Make admin** / **Remove admin** | Gives or takes away admin rights. |
| **Reset password** | Asks for a new password (at least 10 characters), sets it, and **signs them out on every device**. Tell them the new password. |
| **Sign out** | Ends all their sessions. They sign in again next time they open an app. |
| **Delete** | Removes the account **and its listening history, likes and playlists**. Asks for confirmation. Can't be undone. |

Safety rules the server enforces: you can't remove your own admin rights or delete yourself from here, and the last admin can't be demoted or deleted.

**Add someone** (the form under the table): username, optional display name, a starting password of at least 10 characters, and an **Admin** checkbox. This creates a password account; send the person the server address and their credentials, and suggest they ask you for a reset if they want a different password.

## Sign-up tab

Choose **Closed**, **Invite-only** or **Open** (what each means: [[Accounts and Sign-in]]). For invite-only, type a code (6–64 letters, numbers, `-`, `_`) or leave the field empty and a random one is generated. Click **Save**.

The change takes effect immediately and **overrides** `SIGNUP_MODE` from `.env` from now on. The tab also shows the link to share (`https://your-domain/`), where people create their account.

## Tips

- The panel doesn't show *what* people listened to, only how many plays they have.
- To add a music folder, change the domain or set up Spotify/Apple Music/SSO, use the setup wizard or `.env` on the server ([[Configuration]]); the panel only covers the settings above.
- Keep the panel's address to yourself; it's harmless for others to see (they can't sign in), but there's no reason to advertise it.

## Under the hood

The page is self-contained HTML and JavaScript served by the `core.admin` server plugin, with a strict nonce-based Content-Security-Policy and `X-Frame-Options: DENY`. It talks to the `/api/admin/*` endpoints (see [[Server API]]), which all require an admin session; the sign-in form uses the normal `POST /api/auth/login`. Settings changed here go into the database's `settings` table, which is why they win over `.env`.
