# Architecture

How Cadence is put together, for people who want to understand or change the code. User guides are elsewhere in this wiki; this page is the map.

## The repository

```
apps/desktop/     The app: Electron shell + React interface. Also builds the web player.
apps/server/      The self-hosted server (Node.js + Fastify + SQLite), packaged as a Docker image.
apps/ios/         The iOS shell (SwiftUI + WKWebView) that hosts the server's web player.
packages/shared/  TypeScript types for the HTTP API, shared by the app and the server.
deploy/           install.sh, setup.sh, docker-compose.yml, Caddyfile.example, .env.example
docs/             Reference docs kept with the code (architecture, plugins, self-hosting, iOS).
.github/workflows CI (ci.yml) and the iOS build (ios.yml).
```

One interface, three ways to run it:

| | Runs where | How it gets there |
| --- | --- | --- |
| **Desktop app** | Windows, macOS | `electron-builder` packages `apps/desktop` into `Cadence-Setup.exe` / `.dmg` |
| **Web player** | Any browser, at `https://your-domain/app` | The server's Docker image runs `npm run build:web` and serves the result |
| **iOS app** | iPhone, iPad | A native shell that loads `https://your-domain/app` in a web view |

## The app (`apps/desktop`)

| Concern | Choice |
| --- | --- |
| Shell | **castlabs Electron** (Electron with Widevine DRM), frameless window with a custom title bar on Windows |
| Interface | **React 18** + TypeScript, hand-written CSS (no component library) |
| State | **Zustand** stores: `player`, `nav`, `ui`, `pluginHost`, `history`, `collection`, `prefs`, and one per plugin |
| Build | **Vite** (`--mode web` for the web player); `electron-builder` for installers |
| Tests | **Vitest** (jsdom) for units; a Playwright script (`e2e/smoke.mjs`) that launches the built app |

**Processes.** Electron apps have a *main process* (Node.js, talks to the OS) and a *renderer* (the web page). In Cadence:

- **Main** (`electron/`): creates the window; runs the browser-based sign-ins (server OIDC in `oidc.ts`, Spotify in `spotify.ts`, both using a temporary loopback listener from `loopback.ts` plus PKCE); installs the Widevine module; stores secrets with Electron's `safeStorage` (`secrets.ts`), which encrypts with the OS keychain. Spotify's refresh token never leaves this process.
- **Preload** (`electron/preload.ts`): exposes a small, typed bridge as `window.host` (`window`, `secrets`, `auth`, `spotify`, `platform`). `nodeIntegration` is off and `contextIsolation` is on.
- **Renderer** (`src/`): everything you see, plus the plugin host.
- **Web build:** `src/platform/webHost.ts` implements the same `window.host` with browser redirects and `localStorage`, so the renderer doesn't know whether it's in Electron or a browser.

**Folders in `src/`:**

| Folder | Holds |
| --- | --- |
| `app/` | `App.tsx` (layout and routing), `navStore` (page history, back/forward), `uiStore`, `theme.ts` (accent colour from artwork) |
| `player/` | `playerStore.ts` (queue, shuffle, repeat, seek, volume, the shared `<audio>` element) and `integrations.ts` (Media Session, keyboard shortcuts) |
| `plugins/` | `types.ts` (the plugin API), `host.ts` (loads plugins, enforces capabilities, collects contributions), `builtins/` (server, Spotify, Apple Music, local files) |
| `features/` | Pages and stores: `home`, `search`, `library`, `collection` (likes and playlists), `history`, `settings`, `preferences`, `onboarding` (the wizard) |
| `ui/` | Reusable pieces: `Sidebar`, `TitleBar`, `PlayerBar`, `QueueDrawer`, `CoverArt`, `media.tsx` (track rows, cards, shelves), `CollectionButtons`, icons |
| `shared/` | The `Track` type and helpers |

**Playback.** `playerStore` owns the queue. To play a track it asks each enabled **audio source** plugin to `resolve` it. A source answers with either a **URL** (server and local files), which the shared `<audio>` element plays, or an **`ExternalPlayback` handle** that drives a service's own player (Spotify's Web Playback SDK, Apple's MusicKit). Exactly one is active at a time; a load counter stops a slow resolve from overriding a newer choice, so a queue can mix sources freely.

**Library.** `Home`, `Search` and `Library` render a section per **library source** registered by plugins. Each source is a React hook returning its tracks, so a new source plugin appears everywhere without touching those pages.

**Likes, playlists, history.** Kept on the device in `localStorage` through `collectionStore` and `historyStore`. The server plugin attaches a *remote* to them when signed in (`collectionSync.ts`, `historySync.ts`): it uploads what was made offline, then mirrors the server's copy.

**Navigation.** `navStore` keeps a back/forward stack of routes (`home`, `search`, `library`, `liked`, `playlist`, `plugin`). Pages are keyed by route so each navigation replays the enter animation; **Reduce motion** turns that off.

## The server (`apps/server`)

| Concern | Choice |
| --- | --- |
| Runtime | **Node 22**, TypeScript compiled with `tsc` |
| HTTP | **Fastify 4** |
| Storage | **SQLite** through Node's built-in `node:sqlite`, WAL mode, numbered migrations in `db.ts` |
| Tags | `music-metadata` |
| Tests | `node:test` against the compiled output, including a full OIDC sign-in against a fake provider and real byte-range streaming |
| Packaging | Multi-stage Docker image (`apps/server/Dockerfile`), runs as the unprivileged `node` user, with a `HEALTHCHECK` on `/api/health` |

**Start-up** (`index.ts`): load `config.ts` from environment variables (fails fast with a clear message on bad config), open or create `/data/music.db` and run migrations, load or create the secret, build the Fastify app (`app.ts`), listen.

**`app.ts`** registers, in order: CORS and security headers; the `requireUser` / `requireAdmin` pre-handlers (bearer-token sessions); the auth routes (`auth/routes.ts`: health, setup code, password sign-in, sign-up, OIDC start/callback/exchange, logout, `/api/me`); the web player (`web/webApp.ts`); then each **server plugin**:

| Plugin | File | Provides |
| --- | --- | --- |
| `core.library` | `library/plugin.ts` + `scanner.ts` + `streamSigning.ts` | Scanning `MUSIC_DIR`, `/api/tracks`, signed stream URLs, `/api/stream/:id` with byte ranges |
| `core.integrations` | `integrations/plugin.ts` + `appleMusicToken.ts` | Spotify client ID sharing, Apple Music developer tokens |
| `core.history` | `history/plugin.ts` | Listening history and top tracks |
| `core.collection` | `collection/plugin.ts` | Liked songs and playlists |
| `core.admin` | `admin/plugin.ts` + `adminPage.ts` | The `/admin` page and `/api/admin/*` |

The landing/sign-up page is `web/signupPage.ts`; runtime settings (sign-up mode, per-user Spotify ID) are in `settings.ts`, backed by the `settings` table.

**Database tables:** `users`, `sessions`, `tracks`, `plays`, `settings`, `likes`, `playlists`. Deleting a user cascades to their sessions, plays, likes and playlists.

**Auth.** Sessions are random bearer tokens; only SHA-256 hashes are stored; idle sessions expire after 90 days. Passwords use scrypt. OIDC is authorization code + PKCE; see [[Single Sign-On (OIDC)|Single-Sign-On-OIDC]] for the desktop loopback hand-off. Rate limits are per IP (`TRUST_PROXY` decides whether `X-Forwarded-For` is believed).

**Pages the server serves:** `/` (landing and sign-up), `/app` (web player), `/admin` (admin panel), `/api/*` (JSON).

## The iOS app (`apps/ios`)

A deliberately tiny SwiftUI app, generated from `project.yml` with XcodeGen:

- `CadenceApp.swift`: sets the audio session to *playback* so sound continues in the background, and shows `ConnectView` until a server address is saved (`@AppStorage("serverURL")`), then `PlayerView`.
- `ConnectView.swift`: asks for the address, checks that `/app/` answers 200, saves it.
- `PlayerView.swift`: a `WKWebView` on the server's `/app/`, with a persistent website data store (keeps the sign-in), inline media playback, popup handling for Apple's sign-in sheet, JavaScript alert/confirm support, and a `cadence` message handler that the page's **Change server** button posts to.
- `Info.plist`: background audio mode, arbitrary/local network loads allowed (home servers without HTTPS).

Lock-screen and Control Center controls come from the web player's Media Session metadata, not from native code.

## Streaming services

Both connect only through official APIs:

- **Spotify:** a per-installation developer app (client ID, no secret). Authorization code + PKCE from the app; playback via the Web Playback SDK, which needs Premium and (on desktop) a VMP-signed build.
- **Apple Music:** a MusicKit key on the server mints developer tokens; the app uses MusicKit JS with the person's own Apple ID.

## CI and releases

`.github/workflows/ci.yml` runs on every push and pull request:

- **Desktop:** lint and typecheck; Vitest with coverage on Ubuntu and Windows; a production build that must leave the tree clean; a launch smoke test (Linux with a virtual display and screenshots, Windows with Widevine); on `main` and tags, the Windows installer (VMP-signed when the `EVS_ACCOUNT_NAME`/`EVS_PASSWD` secrets exist) and the macOS disk images for Apple Silicon and Intel (checked for signatures and that Widevine loads).
- **Server:** lint, typecheck and tests; tests must leave the tree clean.
- **Docker:** builds the image; smoke-tests the running container (health, sign-in, scan, ranged stream); runs an end-to-end browser test of the web player (sign up, sign in, play); `shellcheck` on the scripts; the setup wizard with scripted answers (with and without music); and `docker compose config` with the example env.
- **Release:** on a `v*` tag, creates a GitHub Release with `Cadence-Setup.exe` and both `.dmg` files and generated notes.

`.github/workflows/ios.yml` runs when `apps/ios` changes: generates the Xcode project, builds an **unsigned** `Cadence.ipa` on a macOS runner, uploads it as the `ios-ipa` artifact, and on a `v*` tag attaches it to the release.

## Security in one paragraph

Server listens on localhost only and is exposed through TLS; bearer tokens, never cookies, so permissive CORS is safe; scrypt passwords; hashed session tokens; PKCE everywhere; secrets encrypted at rest on the desktop; signed, expiring stream URLs; strict CSP on the server-rendered pages. Details and open items: [[Security]], [[Known Issues]].
