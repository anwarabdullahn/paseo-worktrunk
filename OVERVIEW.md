# Worktrunk worktrees for Paseo

Paseo normally creates worktrees with plain `git worktree add`, so a repository's Worktrunk hooks in `.config/wt.toml` never run. This plugin hands worktree creation, removal and restore to Worktrunk (`wt`) instead, so `pre-switch`, `pre-start`, `post-start` and `pre-remove` hooks run exactly as they do with `wt switch`.

It only takes over repositories that have `.config/wt.toml` at the repository root. Other repositories keep Paseo's built-in Git worktrees.

Worktrees land where Worktrunk's `worktree-path` template puts them, not under `~/.paseo/worktrees`. Hooks are approved automatically (`--yes`) for trusted checkouts and skipped (`--no-hooks`) for untrusted ones such as fork pull requests. Removal keeps the branch so Paseo can restore an archived workspace. The plugin also sets `wt list` activity markers while an agent works or waits.

Requires Worktrunk 0.82 or later on the daemon `PATH`, or `WORKTRUNK_BIN` set in the daemon environment. Based on the Apache-2.0 `plugin-examples/worktrunk` example in the Paseo repository.
