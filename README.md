# barad-herdr

Official [Herdr](https://herdr.dev) plugin for [Barad](https://barad.io) — persistent cloud Linux VMs (4 vCPU, 8 GiB RAM, 160 GiB disk, <5s wake, $0/hr while sleeping) running unmodified Claude Code, Codex, Antigravity, Grok, GitHub Copilot, OpenCode, and Muse Code. New accounts include $10 in early-adopter credits at [barad.io](https://barad.io).

## What it does

- **Projects as workspaces, sessions as tabs** — opening a Barad session groups it under its Barad project workspace and focuses the existing tab without duplicates.
- **Floating popup palette** — fuzzy-filter active sessions, spin up new cloud VMs in 2 steps (`Project → Harness`), or run contextual actions on the active session (VM Shell split, Harness Sign-in, Rename, Move project, Share transcript link, Archive).
- **Live sidebar status & restart restore** — `barad` natively reports `working`, `idle`, and `blocked` (auth required) states and a restart resume command (`barad --single <id>`) to Herdr via `herdr pane report-agent`, so tabs restore cleanly across Herdr restarts.
- **Click Barad links to jump straight in** — Ctrl+clicking any `https://app.barad.io/sessions/...` link in any Herdr pane focuses or opens that session in Herdr.
- **Zero extra runtime dependencies** — uses the `barad` binary directly (no Node, Python, or Lua required).

## Prerequisites

1. **Herdr** `>= 0.9.2` ([herdr.dev](https://herdr.dev))
2. **`barad` CLI** `>= 0.8.39`:
   ```sh
   brew install barad-io/tap/barad
   # or: curl -fsSL https://barad.io/install.sh | sh
   barad login
   ```

## Install

```sh
herdr plugin install barad-io/barad-herdr
```

## Recommended keybindings

Add to your Herdr `config.toml`:

```toml
[[keys.command]]
key = "prefix+b"
type = "plugin_action"
command = "barad.cloud.palette"
description = "Barad sessions & actions"

[[keys.command]]
key = "prefix+B"
type = "plugin_action"
command = "barad.cloud.new"
description = "New Barad session"

[[keys.command]]
key = "prefix+s"
type = "plugin_action"
command = "barad.cloud.shell"
description = "Barad VM shell split"
```

## Actions & popups

| ID | Description |
|---|---|
| `barad.cloud.palette` | Floating session picker + New Session + contextual session actions |
| `barad.cloud.new` | Direct 2-step New Session popup (`Project → Harness`) |
| `barad.cloud.shell` | Split a VM shell (`barad shell <id>`) beside the active Barad pane |
| `barad.cloud.login` | Split a harness sign-in pane (`barad login-agent <id>`) for the active session |
| `barad.cloud.open-link` | Open or focus a Barad session from an `app.barad.io/sessions/…` URL (wired to Ctrl+click) |

## License

MIT
