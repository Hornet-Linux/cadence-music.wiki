# Troubleshooting

**I lost the setup code.**
`cd ~/cadence-music/deploy && docker compose logs server | grep "setup code"`. Restarting a server that still has no accounts prints a new one.

**`permission denied ... docker.sock`**
Your user isn't in the `docker` group. Use `sudo docker compose ...`, or run `sudo usermod -aG docker $USER` and log in again.

**HTTPS doesn't work with the bundled Caddy.**
Check the domain's A record points at the server, ports 80 and 443 are open (in the server firewall and your provider's), and nothing else uses them. Logs: `docker compose logs caddy`.

**Spotify: "INVALID_CLIENT: Invalid redirect URI".**
Add the exact redirect URI to your Spotify app: `http://127.0.0.1:43821/callback` for desktop and `https://your-domain/app/spotify/callback` for web.

**Spotify connects but won't play.**
You need Premium. On desktop, the build must be VMP-signed. The Spotify account must be on the app's User Management list.

**Apple Music says it's unavailable.**
The server has no MusicKit key. See [[Apple Music]].

**The SSO button is missing.**
`OIDC_ISSUER` and `PUBLIC_URL` must be set; check `docker compose logs server` for OIDC errors at start-up.

**I forgot the admin password.**
Another admin can reset it in the [[Admin Panel]].

**Check the server is healthy.**
`curl https://your-domain/api/health`
