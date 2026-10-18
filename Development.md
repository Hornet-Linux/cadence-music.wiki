# Development

Requires **Node.js 22+**. Each app installs on its own.

## Desktop and web player

```bash
cd apps/desktop
npm install
npm run dev        # desktop app with hot reload
npm run dev:web    # web player in a browser
npm test           # unit tests (Vitest)
npm run lint
npm run build      # desktop build
npm run build:web  # web player build
npm run electron:build:win   # Windows installer (electron-builder)
npm run electron:build:mac   # macOS disk images (run on a Mac)
```

## Server

```bash
cd apps/server
npm install
npm run build && npm start   # compile and run on :8787
npm test
npm run lint
npm run typecheck
```

## Releasing

1. Bump the version in `apps/desktop/package.json`, `apps/server/package.json` and `apps/server/src/version.ts`.
2. Push to `main` and wait for CI to pass.
3. Tag and push: `git tag v0.1.2 && git push origin v0.1.2`. CI publishes the GitHub Release with `Cadence-Setup.exe` and the two Mac `.dmg` files.

## Docs

Reference docs live in the repo's `docs/` folder (architecture, plugins, self-hosting). This wiki is the user-facing guide.
