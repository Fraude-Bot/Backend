# `.cursor` layout (Cursor IDE + Grok CLI)

Grok CLI reads this tree when `[compat.cursor]` is enabled (default). Skills and slash commands under `commands/` work as `/commit`, `/publish`, and the skill names.

| Path | Cursor | Grok CLI |
|------|--------|----------|
| `rules/*.mdc` | Project rules | Loaded via Cursor rules compat (`.mdc` supported) |
| `skills/` | Skills | Same paths, `/` commands when `user-invocable` |
| `commands/` | Slash commands | Same |
| `agents/` | Subagents | Use **`.grok/agents/`** symlinks (Grok does not load `.cursor/agents/` natively) |
| `hooks.json` | Lifecycle hooks | **Grok:** `PostToolUse`, `Stop`, `PreToolUse` matcher groups in this file (no `cursor_hook_entries` needed). **Cursor:** `afterFileEdit`, `stop`, `beforeShellExecution` |

Repo root **`AGENTS.md`** gives Grok a short entry point to these paths.

Optional: set `GROK_CURSOR_HOOK_ENTRIES=1` or `[features] cursor_hook_entries = true` in `~/.grok/config.toml` if you want Grok to run Cursor-style hook entries without the matcher groups (redundant with the groups above).

Trust this repo for project hooks: `grok --trust` or `/hooks-trust` once per machine.