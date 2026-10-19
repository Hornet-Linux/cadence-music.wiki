# Development

How to get the code running on your own computer, test it, and ship a release. See [[Architecture]] for how the pieces fit, and [[Plugins]] for the plugin API.

## Prerequisites

- **Node.js 22 or newer** (the server uses Node's built-in SQLite; `node --version` to check). Install from nodejs.org or with a version manager (`nvm`, `fnm`).
- **Git**.
- For the Windows installer: Windows. For the Mac disk images: a Mac. For the iOS app: a Mac with Xcode 16 and XcodeGen ([[iOS App with Xcode]]).
- Docker, only to build the server image the way production does.

Each app installs its own dependencies; there's no root `npm install`.

```bash
git clone https://github.com/Hornet-Linux/cadence-music.git
cd cadence-music
```

## The app (`apps/desktop`)

```bash
cd apps/desktop
npm install                  # also downloads castlabs Electron (a GitHub release)
npm run dev                  # the desktop app with hot reload
```

Other scripts:

| Script | What it does |
| --- | --- |
| `npm run dev:web` | The **web player** in your browser (Vite dev server, `--mode web`). Point it at a server in Settings → Server. |
| `npm test` | Unit tests with Vitest (jsdom). `npm run test:watch` to keep them running, `npm run test:coverage` for a coverage report. |
| `npm run lint` | ESLint. |
| `npm run typecheck` | `tsc --noEmit`. |
| `npm run build` | Production build of the desktop renderer + main process into `dist/` and `dist-electron/`. |
| `npm run build:web` | Production build of the web player into `dist-web/` (what the Docker image serves). |
| `npm run e2e` | Launches the **built** app with Playwright and checks it starts (`e2e/smoke.mjs`). Run `npm run build` first. |
| `npm run electron:build:win` | Windows installer (`release/Cadence-Setup.exe`). |
| `npm run electron:build:mac` | macOS disk images for arm64 and x64 (`release/Cadence-mac-*.dmg`); run on a Mac. |

Tips:

- The renderer imports with the `@/` alias for `src/`.
- Styles are plain CSS in `src/app/globals.css`; the app uses CSS variables for the accent and ambient colours.
- To try the app against a local server, run the server (below) and enter `http://localhost:8787` in Settings → Server. The app warns about plain http; that's fine locally.
- Streaming playback (Spotify/Apple Music) in a local build may be refused by the services because the build isn't VMP-signed; everything else works.

## The server (`apps/server`)

```bash
cd apps/server
npm install
npm run build                # compiles TypeScript to dist/
MUSIC_DIR=~/Music ADMIN_USERNAME=admin ADMIN_PASSWORD=adminadmin1 npm start
```

The server listens on `http://localhost:8787`. With `ADMIN_USERNAME`/`ADMIN_PASSWORD` set you can sign in straight away; without them it prints a setup code. Data goes to `./data` (override with `DATA_DIR`). To serve the web player too, build it (`npm run build:web` in `apps/desktop`) and set `WEB_DIR=../desktop/dist-web`.

| Script | What it does |
| --- | --- |
| `npm test` | Compiles, then runs the `node:test` suite (fast; uses in-memory databases, a fake OIDC provider and real byte-range streaming). |
| `npm run lint` | ESLint. |
| `npm run typecheck` | `tsc --noEmit`. |
| `npm run build` | Compile to `dist/`. |
| `npm start` | Run `dist/index.js`. |

All configuration is environment variables; see [[Configuration]]. Tests live next to the code as `*.test.ts`.

### Building the Docker image locally

From the repository root:

```bash
docker build -f apps/server/Dockerfile -t cadence-server .
docker run --rm -p 8787:8787 -e ADMIN_USERNAME=admin -e ADMIN_PASSWORD=adminadmin1 cadence-server
```

Or use the compose file in `deploy/` as in production ([[Self-Hosting]]).

## The iOS app (`apps/ios`)

See [[iOS App with Xcode]]. In short: `xcodegen generate`, open `Cadence.xcodeproj`, turn signing on, run on a device or simulator. CI builds an unsigned IPA with `.github/workflows/ios.yml`.

## Shared types (`packages/shared`)

`api.d.ts` holds the request/response types for every endpoint; both apps import it as `@uma/shared`. Change it when you add or change an endpoint so the app and server stay in step.

## Code style

- TypeScript everywhere; ESLint configs are in each app. CI fails on lint or type errors.
- Comments explain *why*, briefly. Names are plain English.
- The server never throws raw errors at clients: return `{ error: "snake_case" }` with a status.
- Keep user-facing text in the same friendly tone as the rest (no jargon in the UI).

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request; see [[Architecture]] → *CI and releases* for the job list. The Windows installer and macOS images are only built on pushes to `main` and tags. Artifacts (installer, disk images, web player build, screenshots) are attached to each run under *Actions*.

## Releasing

1. Bump the version in three places to the same number: `apps/desktop/package.json`, `apps/server/package.json` and `apps/server/src/version.ts`.
2. Open a pull request, let CI pass, merge to `main`.
3. Tag and push the tag:

   ```bash
   git tag v0.2.1 && git push origin v0.2.1
   ```

4. CI creates the GitHub Release **Cadence v0.2.1** with `Cadence-Setup.exe`, `Cadence-mac-arm64.dmg`, `Cadence-mac-x64.dmg` and generated release notes; the iOS workflow then attaches `Cadence.ipa`.
5. Servers update with the install command; the README's and wiki's `releases/latest/download/...` links point at the new files automatically.

## Documentation

- This wiki is the user-facing guide. It's a Git repository too: `git clone https://github.com/Hornet-Linux/cadence-music.wiki.git`, edit the Markdown, push.
- `docs/` in the main repository keeps the reference docs next to the code (`ARCHITECTURE.md`, `PLUGINS.md`, `SELF_HOSTING.md`, `IOS.md`). When you change behaviour, update both.
