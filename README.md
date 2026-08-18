```
 ██╗    ██╗ ███████╗ ███████╗  ██████╗ ██╗     ██████╗
 ██║    ██║ ██╔════╝ ╚══███╔╝ ██╔════╝ ██║     ██╔══██╗
 ██║ █╗ ██║ █████╗     ███╔╝  ██║      ██║     ██║  ██║
 ██║███╗██║ ██╔══╝    ███╔╝   ██║      ██║     ██║  ██║
 ╚███╔███╔╝ ███████╗ ███████╗ ╚██████╗ ███████╗██████╔╝
  ╚══╝╚══╝ ╚══════╝ ╚══════╝  ╚═════╝ ╚══════╝╚═════╝
```

[![Release](https://img.shields.io/github/v/release/afewyards/wezcld)](https://github.com/afewyards/wezcld/releases/latest)

**WezTerm it2 shim for Claude Code agent teams**

![wezcld demo](docs/demo.gif)

## Why

Claude Code uses iTerm2 split panes to manage agent teams. wezcld intercepts `it2` CLI commands and translates them to WezTerm CLI calls, letting you use native WezTerm splits instead of iTerm2.

## Install

```sh
curl -fsSL https://github.com/afewyards/wezcld/releases/latest/download/install.sh | sh
```

## Usage

Launch Claude Code with WezTerm integration:

```sh
wezcld
```

When running outside WezTerm, `wezcld` automatically falls back to plain `claude`.

## How it works

**Architecture:**

- **`wezcld` launcher**: Sets `TERM_PROGRAM=iTerm.app` and puts the shim's `bin/` directory first in `PATH`, then launches Claude with `--teammate-mode tmux`
- **`bin/it2` shim**: Intercepts `it2` CLI commands and translates them to real `wezterm cli` calls
- **Grid layout**: Agent panes are arranged in a 3-column grid, with the leader pane kept at the bottom
- **Pane tinting**: Each agent pane is painted with the colour Claude assigned that teammate, since WezTerm draws no per-pane border

## Supported commands

| Command | WezTerm action |
|---------|----------------|
| `--version` / `app version` | Returns `it2 0.2.3` |
| `session split [-v]` | `wezterm cli split-pane` (grid layout) |
| `session run -s <id> <cmd>` | `wezterm cli send-text --pane-id <id>` |
| `session close -s <id>` | `wezterm cli kill-pane --pane-id <id>` |
| `session list` | Minimal session table |
| All other commands | Silent success (exit 0) |

## Pane tinting

WezTerm has no per-pane border colour and no per-pane label, so telling six agent
panes apart is otherwise down to reading their contents. Claude Code puts each
teammate's colour on the command line it asks the shim to run
(`--agent-color blue`), and `it2` paints that colour onto the pane: `OSC 11` for
the background, `OSC 12` for the cursor. The escapes are written to the pane's
tty rather than prepended to the command, so the agent shell's history stays
clean.

The background and the agent name are also published as WezTerm user vars
(`wezcld_tint`, `wezcld_color`, `wezcld_agent`), which a `wezterm.lua` can read
with `pane:get_user_vars()` — useful for restoring the tint after a temporary
highlight, or for listing who is in which pane in the window title.

| Variable | Effect |
|----------|--------|
| `WEZCLD_TINT=off` | Disable tinting entirely (also `0`, `false`, `no`) |
| `WEZCLD_TINTS="blue=#0f1e33,green=#14240f"` | Override individual backgrounds; colours left out keep their defaults |

Backgrounds default to very dark shades on purpose — agent panes are usually
viewed under a translucent, blurred window, where a mid-tone reads as mud. The
cursor colours are full strength, since a cursor is only a few cells.

The pane you type in is never tinted, and an unrecognised colour name is a no-op
rather than a broken escape sequence.

## Requirements

- **wezterm CLI** (included with WezTerm)
- **POSIX-compatible shell** (bash, zsh, dash, ash)
- **Claude Code** (the CLI tool from Anthropic)

## Uninstall

```sh
curl -fsSL https://github.com/afewyards/wezcld/releases/latest/download/install.sh | sh -s -- --uninstall
```

## Development

**Running tests:**

```sh
./tests/integration-test.sh
```

