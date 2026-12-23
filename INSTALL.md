# Install Hydrate

Hydrate is a local-first platform layer for coding agents: shared
memory, adversarial multi-agent orchestration, token reduction, and
cross-agent coordination (Peernet). It runs as a local daemon, a set
of runtime hook shims, and an MCP server. The install script wires
all of them. This guide covers the supported platforms, the MCP
snippets for clients that connect that way, and the troubleshooting
paths if something is off.

The canonical install page is
[gethydrate.dev/install](https://gethydrate.dev/install). The
snippets here match that page; if they ever drift, the website
wins.

The fastest path for any user is the **First-steps builder** at
[gethydrate.dev/install/first-steps](https://gethydrate.dev/install/first-steps).
Pick your settings in the form and it emits a single shell script
that activates your licence, initialises your project, optionally
imports a hydration pack, optionally bootstraps a team-canon git
repo, then runs `hydrate doctor` at the end.

## macOS

### The install script (recommended)

```sh
curl -fsSL gethydrate.dev/install | sh
hydrate setup           # interactive first-run wizard, including autostart
hydrate doctor          # health check
```

The script:

1. Detects `darwin/arm64` vs `darwin/amd64`.
2. Downloads the latest tarball from
   [Releases](https://github.com/getHydrate/hydrate-public/releases)
   and checks it against the release's `SHA256SUMS`.
3. Installs the binaries to `~/.local/bin/`:
   - `hydrate`: management CLI
   - `hydrate-server`: local daemon (HTTP API + SSE dashboard)
   - `hydrate-mcp`: MCP server for Claude Desktop, Cursor, Cline, Zed, and Codex
   - `claude-context`: Claude Code `UserPromptSubmit` hook
   - `claude-capture`: Claude Code `Stop` hook
   - `claude-precompact`, `claude-session-start`, `claude-tool-{pre,post}`: additional hook shims
   - `codex-context`, `codex-capture`, `codex-session-start`: Codex equivalents
   - `vibe-*`: Mistral Vibe shims
4. Installs the local semantic embedder and its runtime library.
5. Wires the hooks for every coding agent it finds (idempotent).
6. Starts `hydrate-server` and writes its port and API key to
   `~/.hydrate/server.{port,key}`.

`hydrate setup` then sets the server to start at login, with a
`PATH` that can reach `claude` and `codex`. To upgrade later, run the
script again and then `hydrate server restart`.

`doctor` checks PATH, hook registration, daemon liveness, key file
permissions, MCP wiring, and runtime settings. Anything red has a
one-line fix beside it.

### Homebrew

```sh
brew install getHydrate/hydrate/hydrate
hydrate setup
hydrate doctor
```

Homebrew still works, but it is no longer the recommended path. If you
start the server with `brew services`, it runs with a bare system
`PATH` and cannot find `claude` or `codex` to extract and summarise
memory. Use `hydrate server install` (or the autostart step of
`hydrate setup`) instead: it installs Hydrate's own service, which can.

### Switching from Homebrew

Your memory, licence and settings live in `~/.hydrate/`, which
Homebrew never touches, so nothing is lost.

```sh
# 1. Stop and remove the Homebrew copy.
brew services stop hydrate
launchctl bootout gui/$(id -u)/sh.brew.hydrate 2>/dev/null
rm -f ~/Library/LaunchAgents/sh.brew.hydrate.plist ~/Library/LaunchAgents/homebrew.mxcl.hydrate.plist
brew uninstall hydrate
brew untap gethydrate/hydrate

# 2. Install with the script. It moves your hooks to ~/.local/bin.
curl -fsSL gethydrate.dev/install | sh

# 3. In a new terminal: turn on autostart, then check everything.
hydrate setup
hydrate doctor
```

If `brew services stop` says the formula has no service, carry on:
the `launchctl` and `rm` lines remove Homebrew's service either way.
If `which hydrate` does not print `~/.local/bin/hydrate`, add
`export PATH="$HOME/.local/bin:$PATH"` to your shell profile and open
a new terminal.

### First Claude Code session in a project

The first time you open Claude Code inside a project that already
has a `CLAUDE.md`, Hydrate runs `hydrate dehydrate --mode=full`
once in the background to extract structured facts from the file
into the local store. The subprocess is detached, so session start
is never blocked, and it writes its log to
`~/.hydrate/logs/auto-prime.log`. A marker at
`~/.hydrate/auto-primed/<project-slug>` ensures it only runs once
per project; delete the marker to retry.

`CLAUDE.md` itself is **not modified** by the auto-prime. If you
also want to shrink the on-disk file, that's an opt-in CLI step:

```sh
hydrate dehydrate --apply --mode=summary   # readable summary + operational sections
hydrate dehydrate --apply --mode=stub      # 5-line pointer + operational sections
hydrate dehydrate --revert                 # restore CLAUDE.md.pre-hydrate.bak
```

See [`USAGE.md`](USAGE.md#claudemd-ingestion--hydrate-dehydrate)
for the full mode table and safety notes.


## Linux

### The install script (recommended)

```sh
curl -fsSL gethydrate.dev/install | sh
hydrate setup
hydrate doctor
```

Detects `linux/arm64` vs `linux/amd64` and puts the binaries in
`~/.local/bin/`. Make sure `~/.local/bin` is on your `PATH`.
`hydrate setup` installs a `systemd --user` service for the server.

### Homebrew on Linux

```sh
brew install getHydrate/hydrate/hydrate
hydrate setup
hydrate doctor
```

As on macOS, let `hydrate setup` (or `hydrate server install`) run the
server rather than `brew services`.

If your distro doesn't have `curl`, fetch the tarball manually
from [Releases](https://github.com/getHydrate/hydrate-public/releases/latest),
extract it, and copy `bin/*` into `~/.local/bin/`.

## Windows

The supported path is the signed **`Hydrate.msi`**, published on every release
at [Releases](https://github.com/getHydrate/hydrate-public/releases/latest).
Download and run it, then in PowerShell:

```powershell
hydrate setup     # interactive first-run wizard
hydrate doctor
```

For a manual install instead, each release also publishes platform tarballs:

- `hydrate-v0.11.0-windows-amd64.tar.gz` (Intel / AMD)
- `hydrate-v0.11.0-windows-arm64.tar.gz` (Arm)

Extract with `tar -xzf` (built into Windows 10 and later) into a directory on
`%PATH%` (for example `%LOCALAPPDATA%\Hydrate\bin\`), then run the same
`hydrate setup` and `hydrate doctor`.

WSL users can take the Linux install-script path instead, which is recommended if you want tmux-based
orchestrations.

## MCP server setup

Hydrate ships a Model Context Protocol server (`hydrate-mcp`) so
the same facts surface in any MCP-capable client. Pick your tool:

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`
(macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "hydrate": {
      "command": "hydrate-mcp"
    }
  }
}
```

### Cursor

Settings → MCP → Add server:

- **Name:** `hydrate`
- **Command:** `hydrate-mcp`

### Cline

`~/.cline/config.json`:

```json
{
  "mcpServers": {
    "hydrate": {
      "command": "hydrate-mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "hydrate": {
      "command": "hydrate-mcp"
    }
  }
}
```

### Zed

`~/.config/zed/settings.json`:

```json
{
  "context_servers": {
    "hydrate": {
      "command": {
        "path": "hydrate-mcp"
      }
    }
  }
}
```

`hydrate install-hooks` adds the Claude Desktop entry automatically
on macOS. For the other clients, paste the snippet above.

## Verification

```sh
hydrate doctor
```

Healthy output ends with:

```
17/17 checks passed. Hydrate is ready.
```

Anything else: each failing check prints a one-line `fix:` hint.
The most common ones:

| Symptom | Fix |
|---|---|
| `daemon not running` | `hydrate server start` |
| `hydrate not on PATH` | add `~/.local/bin` to your shell rc |
| `api.key permissions` | `chmod 600 ~/.hydrate/server.key` |
| `hooks not registered` | re-run `hydrate install-hooks` |
| `MCP not wired` | re-run `hydrate install-hooks --mcp` |

If `doctor` reports something that isn't on this list, run
`hydrate doctor --report`. It copies a pre-filled GitHub issue
URL to your clipboard with the full diagnostic output. Paste that
into a new issue and we'll triage.

## Uninstall

If you used the install script:

```sh
rm ~/.local/bin/{hydrate,hydrate-server,hydrate-mcp,claude-context,claude-capture}
rm -rf ~/.hydrate/
```

Then edit `~/.claude/settings.json` and remove the
`claude-context` / `claude-capture` hook entries.

A first-class `hydrate uninstall --purge` subcommand is on the
roadmap.

## Where things live

| Path | Purpose |
|---|---|
| `~/.local/bin/hydrate*` | binaries (macOS / Linux) |
| `%LOCALAPPDATA%\Hydrate\bin\` | binaries (Windows) |
| `~/.hydrate/` | DB, server port file, API key |
| `~/.claude/settings.json` | Claude Code hook registration |
| `~/.hydrate/hook-selfcheck.log` | hook-pre-flight failure log |
| `~/.hydrate/auto-primed/<slug>` | first-run dehydrate marker (one per project) |
| `~/.hydrate/logs/auto-prime.log` | first-run dehydrate subprocess log |
| `<project>/HYDRATE.md` | dehydrate ledger (created by `hydrate dehydrate --apply`) |
| `<project>/CLAUDE.md.pre-hydrate.bak` | safety copy written before any CLAUDE.md rewrite |
| `<project>/HYDRATE-wiki/` | autonomous project wiki (v0.6.0+; regenerated by `hydrate wiki curate`) |
| `~/.hydrate/auto-wiki/<slug>.last` | 6-hour cadence marker for the wiki worker |
| `~/.hydrate/auto-wiki/<slug>.lock` | single-instance lock (worker exit clears) |
| `~/.hydrate/auto-wiki/<slug>.dir` | dashboard discovery pointer (absolute wiki dir) |
| `~/.hydrate/logs/auto-wiki.log` | wiki worker subprocess log |

(Note: v0.6.0+ embeds a pure-Go tree-sitter runtime, so there is no
`~/.hydrate/treesitter/` directory and no separate installer. The
grammars ship in the `hydrate` binary, which is ~50 MB as a result.)

The DB is a single SQLite file at `~/.hydrate/hydrate.db`; back
it up the same way you'd back up any other file.
