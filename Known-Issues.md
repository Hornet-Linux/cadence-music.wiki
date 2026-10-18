# Known Issues

Bugs that are known and tracked on GitHub:

| Issue | Summary |
| --- | --- |
| [#3](https://github.com/Hornet-Linux/cadence-music/issues/3) | Sign-in rate limits can be bypassed with a faked IP behind some proxies (nginx/Traefik). Not affected: the bundled Caddy. |
| [#4](https://github.com/Hornet-Linux/cadence-music/issues/4) | `setup.sh` can fail to start the server when your user isn't in the `docker` group. Workaround: `sudo docker compose up -d --build`. |
| [#5](https://github.com/Hornet-Linux/cadence-music/issues/5) | Web player: signing out of Cadence leaves Spotify connected in that browser. Workaround: disconnect Spotify in Settings before signing out on shared computers. |
| [#6](https://github.com/Hornet-Linux/cadence-music/issues/6) | The web player page has no Content-Security-Policy yet. |
| [#7](https://github.com/Hornet-Linux/cadence-music/issues/7) | Expired sessions are never cleaned up, so admin session counts grow. |

See all open issues: https://github.com/Hornet-Linux/cadence-music/issues
