# @glance-apps/mcp-bridge

stdio to Streamable HTTP bridge for the GLANCE apps' MCP servers: [dayGLANCE](https://www.glance-apps.com), [lastGLANCE](https://www.glance-apps.com/lastglance) and [thingGLANCE](https://www.glance-apps.com/apps/thingglance). This README is the canonical setup guide for connecting AI clients to them; each app's site page explains what the capability is, this page covers how to install and configure it.

Claude Desktop and most editor integrations launch MCP servers over stdio. Each GLANCE app serves MCP over local HTTP on its own computer. This bridge is the pipe between the two: stdio on one side, HTTP on the other. It is stateless and contains no tools, no business logic, and no data handling. Everything lives in the app it connects to.

## Which app?

The bridge connects to one app, chosen with `--app`. Each app has its own setup button, its own `.mcpb` extension and its own settings, so you only ever see the app you connect.

| App | `--app` | Default address | Setup guide |
|---|---|---|---|
| dayGLANCE | `dayglance` (the default, so existing setups need nothing) | `127.0.0.1:7893/mcp` | [dayGLANCE](#before-any-path-enable-the-server), below |
| lastGLANCE | `lastglance` | `127.0.0.1:7900/mcp` | [lastGLANCE](#lastglance) |
| thingGLANCE | `thingglance` | `127.0.0.1:7910/mcp` | [thingGLANCE](#thingglance) |

The apps can run side by side: they use different ports, discovery files and environment variables.

## Before any path: enable the server

In dayGLANCE, open **Settings**, then **Local Integrations**, and enable the **MCP server**. Reads, writes, and device calendar access are separate opt-ins on the same screen. Nothing below works until the server is enabled, and dayGLANCE must be running for any client to connect: on macOS the window can be closed because the app stays alive in the background, but a quit app means no listener. 

**An assistant listing dayGLANCE tools is not evidence that writes are enabled.** The write tools are always advertised; the consent tier is enforced per call. If writes are off, the tools appear in the client's tool list and the first write returns `read_only_mode`. Check Local Integrations, not the assistant.

> **Mac App Store build?** You will need to paste the access token manually. MAS builds write no discovery file, so the bridge cannot find dayGLANCE on its own. See [Mac App Store builds](#mac-app-store-builds-the-token-is-manual-on-purpose).

## Pick your install path

| Path | Applies to |
|---|---|
| [Setup button](#setup-button-in-dayglance) | Direct-download dayGLANCE on macOS and Windows, with Claude Desktop |
| [`.mcpb` bundle](#mcpb-bundle) | Any dayGLANCE build, with Claude Desktop |
| [`npx` manual entry](#manual-entry-with-npx) | Anyone the other paths do not fit, and the only Claude Desktop path on Linux |
| [Other MCP clients](#other-mcp-clients) | ChatGPT and anything else that launches stdio servers from its own settings |
| [Claude Code](#claude-code-no-bridge-needed) | No bridge at all; direct HTTP |

### Setup button in dayGLANCE

Direct-download builds of dayGLANCE on macOS and Windows ship this bridge inside the app and offer a one-click **Set up Claude Desktop** button in Settings, then Local Integrations. It writes the Claude Desktop config entry pointing at the bundled bridge. No download, no Node install, nothing else to do; restart Claude Desktop and the dayGLANCE tools appear.

Mac App Store builds do not have this button (the sandbox does not permit writing another app's configuration), so MAS users take the `.mcpb` path below.

### `.mcpb` bundle

Download `dayglance-mcp-bridge.mcpb` from [Releases](https://github.com/glance-apps/mcp-bridge/releases) and drag it onto Claude Desktop's Extensions page. Works with every dayGLANCE build on macOS and Windows.

To find the Extensions page, open Claude Desktop's **Settings**, then **Desktop app**, and click **Manage** next to **Extensions** (older versions of Claude Desktop have it directly under **Settings**, **Extensions**). If dragging does not work, click **Advanced settings** on that page and use **Install Extension…** in the Extension Developer section to pick the file.

Do not use Claude's **Upload a plugin** or **Add custom connector** screens: the first accepts only plugins and skills, not `.mcpb` files, and the second takes only remote `https://` servers, while the app's server is local.

The bundle is unsigned. `mcpb verify` reports "ERROR: Extension is not signed" because of an upstream bug in the mcpb CLI's signing (it corrupts the archive for strict zip readers, so signing is disabled until the fix ships). Claude Desktop installs unsigned bundles; some enterprise policies block them, in which case use the `npx` path below.

Token field: leave it empty for direct-download builds of dayGLANCE (see automatic discovery below). Mac App Store builds require it; see the MAS section.

### Manual entry with `npx`

For anyone the other two paths do not fit, and the only path on Linux. Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dayglance": {
      "command": "npx",
      "args": ["-y", "@glance-apps/mcp-bridge"]
    }
  }
}
```

Requires Node 20 or later on your PATH. Mac App Store installs of dayGLANCE additionally need the token, either as an argument (`"args": ["-y", "@glance-apps/mcp-bridge", "--token", "YOUR_TOKEN"]`) or via a `DAYGLANCE_MCP_TOKEN` environment variable in an `"env"` block.

### Other MCP clients

ChatGPT and other clients that launch MCP servers over stdio use this bridge the same way Claude Desktop does, but register it through their own MCP settings rather than `claude_desktop_config.json`. Wherever that client asks for a server command, give it:

- **Command:** `npx`
- **Arguments:** `-y @glance-apps/mcp-bridge`

Requires Node 20 or later on your PATH. Mac App Store installs of dayGLANCE additionally need the token, either appended to the arguments (`-y @glance-apps/mcp-bridge --token YOUR_TOKEN`) or set as a `DAYGLANCE_MCP_TOKEN` environment variable for the server.

Everything in "How the bridge finds dayGLANCE" and "Troubleshooting" applies unchanged: the bridge does not know or care which client launched it.

### Claude Code (no bridge needed)

Claude Code speaks Streamable HTTP directly, so it connects straight to dayGLANCE:

```
claude mcp add --transport http dayglance http://127.0.0.1:7893/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

Or as a static entry in `.mcp.json` (this is Claude Code's config, not `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "dayglance": {
      "type": "http",
      "url": "http://127.0.0.1:7893/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

The token is shown in dayGLANCE Settings, then Local Integrations.

## How the bridge finds dayGLANCE

Configuration sources in priority order; later sources fill only what earlier ones left unset.

1. `--port` and `--token` arguments
2. `DAYGLANCE_MCP_TOKEN` and `DAYGLANCE_MCP_PORT` environment variables
3. The discovery file dayGLANCE's direct-download builds write when the MCP server is enabled:
   - Windows: `%APPDATA%\dayGLANCE\mcp.json`
   - Linux: `$XDG_CONFIG_HOME/dayglance/mcp.json`, falling back to `~/.config/dayglance/mcp.json`
   - macOS (direct download): `~/Library/Application Support/dayGLANCE/mcp.json`

Values that are unexpanded `${user_config.*}` templates are treated as unset. Claude Desktop passes the manifest's env templates through literally when the corresponding field is left blank, and a literal template must not shadow the discovery file.

### Mac App Store builds: the token is manual, on purpose

MAS builds write no discovery file, and the bridge never reads inside a macOS app sandbox container. On macOS 15 and later, that read would trigger a system consent prompt attributed to "node" that names neither Claude nor dayGLANCE, which is worse than asking you to paste a token once. So on MAS the token must be provided explicitly: copy it from dayGLANCE Settings, then Local Integrations, into the `.mcpb` extension's Token field or your config entry. Everything else works identically.

## Troubleshooting

Every bridge error names its likely cause; these are the failures that actually occur.

**dayGLANCE is not running.** The listener lives inside the app. Errors say dayGLANCE is "not running or the MCP server is not enabled". Launch dayGLANCE. On macOS, a closed window is fine (the app stays alive in the menu bar); a quit app is not.

**The MCP server is not enabled.** Same error as above with the app visibly running. Settings, then Local Integrations, enable the MCP server. It is off by default on every install.

**Wrong tier for the operation.** Reads work but writes return a `read_only_mode` error, or device calendar events are missing from schedules. Reads, writes, and device calendar access are three separate opt-ins in Local Integrations; enable the tier the operation needs.

**Writes stopped working entirely.** Writes are rate-limited to 30 per minute, and an agent that keeps pushing past the limit trips an escalation: three violations within five minutes disables writes altogether, and Local Integrations shows "writes auto-disabled". Restart dayGLANCE to re-enable them. Reads keep working throughout, so a client that can still read the schedule but silently fails every change is the signature of this rather than of a lost connection.

**A write was refused with `routine_conflict`.** The requested time overlaps a routine block. Routines are read-only over MCP, so dayGLANCE cannot move one out of the way, and it will not silently shift your task to the next free slot either: a success reporting a time you did not ask for is worse than a refusal. Pick a time that does not overlap. `dayglance_get_day` lists routine blocks for the date, so the free parts of the day are visible before you write. A related error, `routine_readonly`, means the opposite mistake: the target of the write *is* a routine block rather than a task. Routines are created and edited in dayGLANCE's routines dashboard, and nothing about them can be changed over MCP, including marking one complete.

**Port collision.** Another process holds 7893 and dayGLANCE settings show a port error, or the bridge reports the server unreachable while dayGLANCE is running. Change the port in Local Integrations. Direct-download builds propagate it through the discovery file automatically; `.mcpb` users update the extension's Port field, manual entries pass `--port`, and Claude Code entries update the URL.

**Stale token after rotation.** Errors say dayGLANCE "rejected the token", likely rotated. Direct-download builds rewrite the discovery file on rotation, so a bridge restart (restart Claude Desktop) picks up the new token. Anywhere the token was pasted manually (MAS Token field, `--token`, Claude Code header), re-copy it from Local Integrations.

**Wrong transport type in the client config.** Claude Desktop launches stdio commands; it cannot call an HTTP endpoint from its config file, so a Desktop entry must be a `command` (this bridge), never a URL. The reverse also fails: pointing Claude Code's HTTP transport at the bridge binary, or configuring the dayGLANCE endpoint as stdio. Desktop gets the bridge; Claude Code gets the HTTP endpoint directly.

**Both the `.mcpb` and the setup button registered at once.** Two dayglance servers appear, tools show up twice, and one of them may hold a stale config. Keep one: either uninstall the extension on Claude Desktop's [Extensions page](#mcpb-bundle), or remove the `dayglance` entry the setup button wrote from `claude_desktop_config.json`.

**dayGLANCE is running but calls fail with `renderer_unavailable`.** The listener is up but the app's window process is not answering, typically right after a crash or during startup. Wait for the app to finish loading, or relaunch dayGLANCE. The error is deliberate: a dead renderer must never masquerade as an empty schedule.

## lastGLANCE

Everything above applies to lastGLANCE too, with lastGLANCE's own names. The differences:

**Enable the server.** In lastGLANCE, open **Settings**, then **Integrations**, and turn on **AI assistants (MCP)**: Chores, or Chores and People. Changes are a separate **Allow changes** switch on the same screen. lastGLANCE must be running.

**Setup button.** Direct-download builds of lastGLANCE on macOS and Windows ship this bridge and offer **Set up Claude Desktop** on the same screen. It writes a `lastglance` entry, never touching a `dayglance` one.

**`.mcpb` bundle.** Download `lastglance-mcp-bridge.mcpb` from [Releases](https://github.com/glance-apps/mcp-bridge/releases) and drag it onto Claude Desktop's Extensions page ([where to find it](#mcpb-bundle)). Mac App Store installs paste the token into its Token field when Claude Desktop asks for the extension's settings.

**Manual entry with `npx`:**

```json
{
  "mcpServers": {
    "lastglance": {
      "command": "npx",
      "args": ["-y", "@glance-apps/mcp-bridge", "--app", "lastglance"]
    }
  }
}
```

The package also installs a `lastglance-mcp-bridge` command that needs no `--app`. Other stdio clients take the same command and arguments.

**Claude Code** connects directly; Settings shows the line to copy, with your token:

```
claude mcp add --transport http lastglance http://127.0.0.1:7900/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

**How the bridge finds lastGLANCE.** `--port` and `--token`, then `LASTGLANCE_MCP_TOKEN` and `LASTGLANCE_MCP_PORT`, then the discovery file direct-download builds write while the server is on:

- Windows: `%APPDATA%\lastGLANCE\mcp.json`
- Linux: `$XDG_CONFIG_HOME/lastGLANCE/mcp.json`, falling back to `~/.config/lastGLANCE/mcp.json`
- macOS (direct download): `~/Library/Application Support/lastGLANCE/mcp.json`

Mac App Store builds write no discovery file, for the same reason as dayGLANCE's.

**Troubleshooting** is as above, with lastGLANCE's names: errors name lastGLANCE, writes refused with `read_only_mode` mean **Allow changes** is off, and People tools are missing unless the tier is **Chores and People**. Writes are limited to 30 a minute, and repeated overruns pause them until lastGLANCE restarts. Every change an assistant makes can be undone from lastGLANCE's Settings or its tray menu, which also turns the server off.

The tools: the [lastGLANCE tool reference](https://github.com/krelltunez/lastGLANCE/blob/main/docs/mcp-tools-reference.md).

## thingGLANCE

Everything above applies to thingGLANCE too, with thingGLANCE's own names. The differences:

**Enable the server.** In thingGLANCE, open **Settings**, then **Integrations**, and turn on **AI assistants (MCP)** under "On this computer". Changes are a separate **Allow changes** switch on the same screen. thingGLANCE must be running.

**Setup button.** Direct-download builds of thingGLANCE on macOS and Windows ship this bridge and offer **Set up Claude Desktop** on the same screen. It writes a `thingglance` entry, never touching another app's.

**`.mcpb` bundle.** Download `thingglance-mcp-bridge.mcpb` from [Releases](https://github.com/glance-apps/mcp-bridge/releases) and drag it onto Claude Desktop's Extensions page ([where to find it](#mcpb-bundle)). Mac App Store installs paste the token into its Token field when Claude Desktop asks for the extension's settings.

**Manual entry with `npx`:**

```json
{
  "mcpServers": {
    "thingglance": {
      "command": "npx",
      "args": ["-y", "@glance-apps/mcp-bridge", "--app", "thingglance"]
    }
  }
}
```

The package also installs a `thingglance-mcp-bridge` command that needs no `--app`. Other stdio clients take the same command and arguments.

**Claude Code** connects directly; Settings shows the line to copy, with your token:

```
claude mcp add --transport http thingglance http://127.0.0.1:7910/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

**How the bridge finds thingGLANCE.** `--port` and `--token`, then `THINGGLANCE_MCP_TOKEN` and `THINGGLANCE_MCP_PORT`, then the discovery file direct-download builds write while the server is on:

- Windows: `%APPDATA%\thingGLANCE\mcp.json`
- Linux: `$XDG_CONFIG_HOME/thingGLANCE/mcp.json`, falling back to `~/.config/thingGLANCE/mcp.json`
- macOS (direct download): `~/Library/Application Support/thingGLANCE/mcp.json`

Mac App Store builds write no discovery file, for the same reason as dayGLANCE's.

**Troubleshooting** is as above, with thingGLANCE's names: errors name thingGLANCE, and writes refused with `read_only_mode` mean **Allow changes** is off. Writes are limited to 30 a minute, and repeated overruns pause them until thingGLANCE restarts. Every change an assistant makes can be undone from thingGLANCE's Settings, and nothing can be deleted.

The tools: the [thingGLANCE tool reference](https://github.com/krelltunez/thingGLANCE/blob/main/docs/mcp.md#tools).

## What the tools do

This page covers getting connected. For the tools themselves, their arguments, what they return, and every error code they can raise, see the [dayGLANCE tool reference](https://github.com/krelltunez/dayGLANCE/blob/main/docs/mcp-tools-reference.md), the [lastGLANCE tool reference](https://github.com/krelltunez/lastGLANCE/blob/main/docs/mcp-tools-reference.md) and the [thingGLANCE tool reference](https://github.com/krelltunez/thingGLANCE/blob/main/docs/mcp.md#tools).

## License

MIT
