# Admin Panel

At **`https://your-domain/admin`**. Sign in with an admin account; other accounts are turned away. You stay signed in for that browser tab.

## Overview

- Counts: accounts, admins, active sessions (last 7 days), plays recorded and tracks in the server library.
- The current sign-up mode and invite code.
- Single sign-on status.
- A **Rescan library** button.

## People

A table of every account: name, username, email, role (Admin or Member, with an SSO badge), last seen, plays and sessions. For everyone except yourself:

| Action | Effect |
| --- | --- |
| Make / Remove admin | Gives or takes away admin rights. |
| Reset password | Sets a new password and signs them out everywhere. |
| Sign out | Ends all their sessions. |
| Delete | Removes the account and its listening history. |

**Add someone** creates a password account, optionally as an admin.

Safety rules: there's always at least one admin, and you can't remove your own admin rights or delete yourself here.

## Sign-up

Choose **Closed**, **Invite-only** or **Open**. For invite-only, type a code or leave it empty to generate one. Saving takes effect straight away and overrides `SIGNUP_MODE` in `.env`. The page also shows the link to share.

## Under the hood

The page is self-contained HTML and JavaScript served by the `core.admin` server plugin with a strict Content-Security-Policy. It calls the `/api/admin/*` endpoints (see [[Server API]]), which all require an admin session. Settings changed here are stored in the database's `settings` table.
