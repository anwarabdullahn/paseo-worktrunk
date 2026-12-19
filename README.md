# paseo-worktrunk

A [Paseo](https://paseo.sh) plugin that hands worktree creation, removal and restore to [Worktrunk](https://worktrunk.dev) (`wt`), so the hooks in a repository's `.config/wt.toml` run for worktrees you create from Paseo.

Without it, Paseo creates worktrees with plain `git worktree add`, and Worktrunk hooks such as copying `.env` files or linking `node_modules` never run.

## How it works

| Paseo action | Worktrunk command |
| --- | --- |
| New worktree (branch off, checkout branch, checkout PR) | `wt switch --no-cd --format=json [--create <branch> --base <ref>]` |
| Archive workspace | `wt remove --foreground --no-delete-branch <path>` |
| Restore archived workspace | `wt switch --path <recorded-path> <branch>` |

- **Opt-in per repository.** The plugin only takes over repositories that have `.config/wt.toml` at the repository root. Every other repository keeps Paseo's built-in Git worktrees.
- **Hooks.** Hooks are approved automatically (`--yes`) for trusted checkouts and skipped (`--no-hooks`) for untrusted ones, such as fork pull requests.
- **Placement.** Worktrees go where Worktrunk's `worktree-path` template puts them (by default `../<repo>.<branch>`), not under `~/.paseo/worktrees`.
- **Branches.** Removal keeps the branch so Paseo can restore an archived workspace. Paseo does not auto-rename the branch after the first agent message for worktrees this plugin creates, so name the branch when you create the workspace.
- **Activity markers.** `wt list` shows 🤖 while an agent works and 💬 while it waits for you.

## Requirements

- Paseo 0.22.0 or later
- Worktrunk 0.82.0 or later, on the Paseo daemon's `PATH` (or set `WORKTRUNK_BIN` in the daemon environment)
- Git 2.43.0 or later

## Install

From GitHub:

```bash
paseo plugin install git:anwarabdullahn/paseo-worktrunk
```

From a local checkout:

```bash
paseo plugin install /absolute/path/to/paseo-worktrunk
```

Check that it is running:

```bash
paseo plugin ls
paseo plugin logs paseo-worktrunk
```

## Example `.config/wt.toml`

```toml
[pre-start]
copy-env = "cp {{ repo_path }}/.env {{ worktree_path }}/"

[post-start]
link-node-modules = "ln -sf {{ repo_path }}/node_modules {{ worktree_path }}/node_modules"

[pre-remove]
unlink-node-modules = "rm -f {{ worktree_path }}/node_modules"
```

Files a hook copies into a worktree must be ignored by Git (in `.gitignore` or `.git/info/exclude`), or `wt remove` refuses to remove the worktree because it sees uncommitted changes.

## Development

```bash
npm install
npm run typecheck
```

## License

Apache License 2.0. This plugin is derived from the Worktrunk example in the Paseo repository. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
