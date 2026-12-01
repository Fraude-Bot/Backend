# Fraudebot backend (agent instructions)

Laravel API for Fraudebot: public search over scam reports (cards, CLABE, bank accounts, crypto). Search is free; reports and profiles are core product flows.

## Where rules and workflows live

- **Rules:** `.cursor/rules/*.mdc` (architecture, API, reports, payments, Git). Read the files that apply to the paths you touch.
- **Commit / push:** `.cursor/rules/pushing-changes-to-github.mdc` when the user asks to commit or push.
- **Slash commands (Cursor and Grok CLI):** `/commit` → `.cursor/agents/commit.md`; `/publish` → `.cursor/agents/create-pr.md`.
- **Skills:** `.cursor/skills/` (`create-worktree`, `start-container`, `stop-container`, `access-to-redis`, `public-search`).
- **Subagent types (Grok CLI):** same definitions under `.grok/agents/` (symlinks to `.cursor/agents/`).

Run PHP tests and analysis inside the worktree Docker container (`fraudebot-backend-<branch-slug>`), not `docker compose exec` on the main stack.