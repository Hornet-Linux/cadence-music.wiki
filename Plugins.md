# Plugins

Almost everything in Cadence is a plugin, in both the apps and the server.

## App plugins

A plugin is an object with a **manifest** and an `activate(ctx)` function (`apps/desktop/src/plugins/types.ts`):

```ts
const myPlugin: Plugin = {
  manifest: {
    id: "me.my-plugin",          // reverse-DNS, unique
    name: "My Plugin",
    version: "1.0.0",
    capabilities: ["ui.sidebar", "network.outbound"],
    apiRange: "^1.0.0",
  },
  activate(ctx) {
    ctx.registerSidebarItem({ id: "mine", label: "Mine", render: () => <MyPage /> });
  },
};
```

The manifest declares up front the **capabilities** the plugin needs. The app shows them to the user and only grants what was declared: calling a context method you didn't ask for throws an error.

### Capabilities

| Capability | Lets the plugin |
| --- | --- |
| `player.read` | see what's playing and the position |
| `player.control` | play, pause and skip |
| `source.audio` | turn a track into something playable |
| `source.library` | add a library from a service |
| `provider.lyrics` | supply lyrics |
| `provider.metadata` | supply artwork and metadata |
| `ui.sidebar` | add a navigation entry and page |
| `ui.home.widget` | add a widget to Home |
| `ui.settings` | add a settings panel and setup-wizard steps |
| `storage` | keep a small private key-value store |
| `network.outbound` | make outbound HTTP requests |

### What plugins can add

- **Sidebar pages:** `ctx.registerSidebarItem(...)`
- **Home widgets:** `ctx.registerHomeWidget(...)`
- **Settings panels:** `ctx.registerSettingsPanel(...)`, with an icon, description and search keywords
- **Setup-wizard steps:** `ctx.registerSetupStep(...)`; higher `weight` comes first
- **Audio sources:** `ctx.registerAudioSource({ resolve })`, returning a URL or an external playback handle
- **Library sources:** `ctx.registerLibrarySource({ id, label, useTracks })`
- **Now-playing watchers:** `ctx.onNowPlaying(cb)` for scrobblers, presence and similar

Turning a plugin on or off rebuilds everything plugins have added. Changes are queued, so plugins that turn on together never overwrite each other. `activate` can run more than once and should be safe to repeat.

### Built-in plugins

| ID | What it does |
| --- | --- |
| `core.server` | Your server: sign-in, library, listening history |
| `core.spotify` | Spotify sign-in, liked songs and playback |
| `core.apple-music` | Apple Music via MusicKit |
| `core.local-files` | Music folders on this computer (desktop) |
| `core.now-playing-log` | A small on-device log of plays |

Sample plugins start **turned off** and show how the permission prompt works, for example `obsoletelabs.tracking-bridge`.

## Server plugins

The server has the same idea (`apps/server/src/plugins/types.ts`). A server plugin gets the Fastify app and a context with the database, config, server secret, a logger, the `requireUser` / `requireAdmin` checks, and runtime `settings`:

```ts
export const myPlugin: ServerPlugin = {
  id: "me.hello",
  name: "Hello",
  version: "1.0.0",
  register(app, ctx) {
    app.get("/api/hello", { preHandler: ctx.requireUser }, async (req) => ({
      hello: req.user!.username,
    }));
  },
};
```

Built-in server plugins: `core.library`, `core.integrations`, `core.history` and `core.admin`. Keep routes under `/api/<area>`.

## Planned

Third-party plugins installed from signed packages, with a permission review on install.
