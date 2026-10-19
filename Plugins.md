# Plugins

Almost everything in Cadence is a plugin, in both the app and the server. This page explains the idea for users first, then the API for people who want to write one.

## For users: what plugins are and the Plugins page

A plugin is a piece of the app that adds something: a music source (your server, Spotify, Apple Music, local files), a page in the left rail, a settings panel, a step in the setup wizard, or a background behaviour (like logging what plays). The core app is only the player, the pages and the plugin host.

Each plugin **declares up front what it needs** ("capabilities"): read what's playing, control playback, provide audio, provide a library, add a sidebar page, add a Home widget, add settings, keep private storage, make network requests. The app grants only what was declared, and shows the list so you can see what a plugin can touch.

**Settings → Plugins** lists every plugin with its version, description, its capabilities as small tags, a **Built-in** badge for the ones that ship with the app, and a switch:

- Built-in plugins (`Self-hosted Server`, `Spotify`, `Apple Music`, `Local Files`, `Now Playing Log`) are on by default. Turning one off removes its pages, settings and sources; your sign-ins are kept for when you turn it back on.
- Sample plugins (today: `Tracking App Bridge`, a stub) start **off** and show how enabling something that asks for permissions looks.

Third-party plugins you install from a file aren't available yet (see *Planned* at the end).

## For developers: app plugins

A plugin is an object with a **manifest** and an `activate(ctx)` function. The types are in `apps/desktop/src/plugins/types.ts`.

```tsx
import type { Plugin } from "@/plugins/types";

export const myPlugin: Plugin = {
  manifest: {
    id: "me.my-plugin",            // reverse-DNS, unique
    name: "My Plugin",
    version: "1.0.0",
    description: "What it does, shown on the Plugins page.",
    author: "Me",
    capabilities: ["ui.sidebar", "network.outbound"],
    apiRange: "^1.0.0",            // plugin API version it targets
  },
  activate(ctx) {
    ctx.registerSidebarItem({
      id: "mine",
      label: "Mine",
      render: () => <div className="view"><h1>Hello</h1></div>,
    });
  },
  deactivate() {
    // optional cleanup
  },
};
```

Add it to `builtinPlugins` or `samplePlugins` in `apps/desktop/src/plugins/builtins/index.tsx` and it appears on the Plugins page.

### Capabilities

| Capability | Lets the plugin |
| --- | --- |
| `player.read` | see what's playing and the position (`ctx.onNowPlaying`) |
| `player.control` | play, pause and skip |
| `source.audio` | turn a track into something playable (`registerAudioSource`) |
| `source.library` | add a library section (`registerLibrarySource`) |
| `provider.lyrics` | supply lyrics (reserved) |
| `provider.metadata` | supply artwork and metadata (reserved) |
| `ui.sidebar` | add a navigation entry and page (`registerSidebarItem`) |
| `ui.home.widget` | add a widget to Home (`registerHomeWidget`) |
| `ui.settings` | add a settings panel and setup-wizard steps (`registerSettingsPanel`, `registerSetupStep`) |
| `storage` | a small private key-value store (`ctx.storage`) |
| `network.outbound` | make HTTP requests (`ctx.fetch`) |

Calling a context method whose capability you didn't declare **throws**, so the manifest is always the truth about what a plugin can do. `ctx.can("storage")` tells you whether you have one.

### What a plugin can contribute

- **Sidebar page:** `ctx.registerSidebarItem({ id, label, icon?, render })`. The page renders inside the main area; use the `view` / `view-header` / `track-list` classes to match the rest of the app.
- **Home widget:** `ctx.registerHomeWidget({ id, title, render, weight? })`, shown in a card at the bottom of Home; higher weight first.
- **Settings panel:** `ctx.registerSettingsPanel({ id, title, description?, icon?, keywords?, render })`, listed under *Services*; `keywords` make it findable in the settings search.
- **Setup step:** `ctx.registerSetupStep({ id, title, description?, weight?, render })`, a page in the first-run wizard; higher weight comes first (server is 100, Spotify 50, Apple Music 40). Every step can be skipped. Needs `ui.settings`.
- **Audio source:** `ctx.registerAudioSource({ id, label, resolve })`. `resolve(track)` returns a media **URL** for the shared `<audio>` element, an **`ExternalPlayback`** handle (`play`, `pause`, `seek`, `setVolume`, `stop`, `subscribe`) for a service with its own player, or `null` if this source can't play the track. Convention: prefix your track IDs (`spotify:track:…`, `server:…`) and check the prefix in `resolve`.
- **Library source:** `ctx.registerLibrarySource({ id, label, useTracks, connect? })`. `useTracks` is a React hook returning the current tracks; Library, Home and Search each render a section per source.
- **Now-playing watcher:** `ctx.onNowPlaying(track => …)` for scrobblers, presence, logs. Returns an unsubscribe function.
- **Storage:** `ctx.storage.get/set/remove`, private to the plugin.
- **Logging:** `ctx.log(...)` prefixes messages with the plugin ID.

### Lifecycle

Enabling or disabling any plugin **rebuilds** every contribution from the set of plugins that are enabled at that moment. Operations are queued, so plugins enabling together at start-up never overwrite each other. `activate` can therefore run more than once; make it safe to repeat (guard one-time subscriptions with a flag, as the built-ins do). `deactivate` is optional.

### The built-in plugins as examples

| ID | File | Shows how to |
| --- | --- | --- |
| `core.server` | `builtins/server/` | Settings panel + setup step + sidebar page + library source + audio source returning URLs; syncing history and collection with a server |
| `core.spotify` | `builtins/spotify/` | OAuth through the host bridge; an audio source returning an `ExternalPlayback` (Web Playback SDK) |
| `core.apple-music` | `builtins/appleMusic/` | A source that depends on another plugin's state (the server's token) |
| `core.local-files` | `builtins/localFiles.tsx` | The smallest real source: file picker → object URLs |
| `core.now-playing-log` | `builtins/index.tsx` | `player.read` only |
| `obsoletelabs.tracking-bridge` | `builtins/index.tsx` | A disabled-by-default sample with `storage` |

## For developers: server plugins

The server uses the same idea (`apps/server/src/plugins/types.ts`). A server plugin gets the Fastify instance and a context with the database (`db`), `config`, the server `secret`, a `log`, the `requireUser` / `requireAdmin` pre-handlers and the runtime `settings`:

```ts
import type { ServerPlugin } from "../plugins/types.js";

export const helloPlugin: ServerPlugin = {
  id: "me.hello",
  name: "Hello",
  version: "1.0.0",
  register(app, ctx) {
    app.get("/api/hello", { preHandler: ctx.requireUser }, async (req) => ({
      hello: req.user!.username,
    }));
    app.post("/api/hello/admin-only", { preHandler: ctx.requireAdmin }, async () => ({ ok: true }));
  },
};
```

Add it to `builtinPlugins` in `apps/server/src/app.ts`. Conventions: keep routes under `/api/<area>`; return `{ error: "snake_case_code" }` with a suitable status on failure; add a migration to `db.ts` (append, never edit a shipped one) if you need tables; write tests with `node:test` next to the plugin (see `collection/collection.test.ts` for a pattern that builds the app with an in-memory database).

The built-in server plugins (`core.library`, `core.integrations`, `core.history`, `core.collection`, `core.admin`) use exactly this contract, so anything they do, a third-party plugin could.

## Planned

Third-party plugins installed from **signed packages** (manifest + UI + backend), with a permission review on install and publisher signatures, on both the app and the server. The in-process contract above is the stable core those packages will target, so plugins written against it now will carry over.
