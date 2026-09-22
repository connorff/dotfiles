# dotfiles

Personal helpers and (eventually) config files. Scripts live in `bin/` and are run through [mise](https://mise.jdx.dev) so the pinned tools in `mise.toml` are on PATH no matter who calls them.

## Setup

```sh
brew install mise
git clone <this repo> ~/dotfiles
mise trust ~/dotfiles/mise.toml
mise run install
```

## Layout

- `bin/` — scripts, run via `mise x -C ~/dotfiles -- <name>`
- `alfred/workflows/<name>/` — Alfred workflows as plain folders (`info.plist` + assets), symlinked into Alfred by `mise run install`
- `alfred/snippets/<collection>/` — Alfred snippet collections, one JSON file per snippet
- `mise-tasks/` — repo tasks as standalone scripts, listed by `mise tasks`

## Scripts

### `claude-fork-tab`

Duplicates the Claude Code session in the focused Ghostty tab into a new tab in the same directory. The copy runs as its own session, named after the original with a `(fork)` suffix. Requires Ghostty 1.3+.

Terminal:

```sh
mise x -C ~/dotfiles -- claude-fork-tab
```

Alfred: press ⌘⇧F while a Ghostty tab running Claude Code is focused.

## Snippets

Snippets expand as you type in any app. Auto-expansion must be turned on once in Alfred Preferences under Features, Snippets.

| Keyword | Expands to   |
| ------- | ------------ |
| `;teq`  | `==========` |
