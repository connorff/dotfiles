# dotfiles

Personal helpers and (eventually) config files. Scripts live in `bin/` and are run through [mise](https://mise.jdx.dev) so the pinned tools in `mise.toml` are on PATH no matter who calls them.

## Setup

```sh
brew install mise
git clone <this repo> ~/dotfiles
mise trust ~/dotfiles/mise.toml
mise run install      # symlinks alfred/* into Alfred's workflows dir
```

## Layout

- `bin/` — scripts, run via `mise x -C ~/dotfiles -- <name>`
- `alfred/<name>/` — Alfred workflows as plain folders (`info.plist` + assets), symlinked into Alfred by `mise run install` so edits apply live
- `mise-tasks/` — repo tasks as standalone scripts, listed by `mise tasks`

## Scripts

### `claude-fork-tab`

Opens a new Ghostty tab in the focused tab's working directory running `claude --continue --fork-session`, duplicating the current Claude Code session under a new session ID.

```sh
mise x -C ~/dotfiles -- claude-fork-tab
```

Dependencies are declared inline in the script and fetched by `uv` on first run. Requires Ghostty 1.3+ (for AppleScript support).

**Alfred:** `alfred/claude-fork-tab` binds ⌘⇧F to the command above. To change the hotkey, edit it in Alfred's UI; the change lands in the repo via the symlink.
