# Architecture

```
apps/desktop/     Electron app (Windows .exe) and the web player build
apps/server/      Self-hosted server (Docker): accounts, OIDC, library, streaming, web pages
packages/shared/  Type-only HTTP API contract shared by both
deploy/           install.sh, setup.sh, docker-compose, Caddy
docs/             Reference docs
```

## Desktop app and web player (`apps/desktop`)

| Concern | Choice |
| --- | --- |
| Shell | castlabs Electron (Widevine DRM), frameless window |
| UI | React 18 + TypeScript, hand-written CSS |
| State | Zustand stores (player, plugin host, navigation, one per plugin) |
| Build | Vite (+ `--mode web` for the web player); electron-builder for the installer |
| Tests | Vitest, plus Playwright tests that launch the real app |

- **Main process** (`electron/`): owns the window and the browser sign-ins (server OIDC and Spotify, both loopback + PKCE), installs the Widevine module, and stores secrets with Electron `safeStorage` (OS keychain).
- **Preload:** exposes a small bridge, `window.host`. Node integration is off and context isolation is on.
- **Renderer** (`src/`): the interface and the plugin host.
- **Web build:** `src/platform/webHost.ts` provides the same `window.host` bridge using browser redirects and storage.

## Server (`apps/server`)

| Concern | Choice |
| --- | --- |
| Runtime | Node 22, TypeScript |
| HTTP | Fastify 4 |
| Storage | SQLite through Node's built-in `node:sqlite`, with numbered migrations |
| Tags | `music-metadata` |
| Tests | `node:test` |
| Deploy | Multi-stage Docker image, non-root, health-checked |

Database tables: `users`, `sessions`, `tracks`, `plays` and `settings`.

The server also serves:

- `/`: landing and sign-up page
- `/app`: the web player
- `/admin`: the admin panel

## CI and releases

GitHub Actions (`.github/workflows/ci.yml`) runs on every push:

- Desktop: lint, typecheck, tests on Ubuntu and Windows, build, a real-app launch test, and the Windows installer.
- Server: lint, typecheck and tests.
- Docker: builds the image, runs a smoke test, a browser test of the web player (sign up, sign in, play a track), shellcheck, and scripted runs of `setup.sh`.

A macOS job builds Apple Silicon and Intel disk images, checks their signatures and confirms Widevine loads.

Pushing a tag like `v0.1.2` publishes a GitHub Release with `Cadence-Setup.exe` and both Mac `.dmg` files.
