---
type: runbook
title: Install a skill (draft)
updated: 2026-12-09
---

# Install a skill (draft)

Source: `skills/README.md`. Review before relying on it.

1. Pick a skill folder under `skills/` (the README groups them: Planning & Design, Development, Tooling & Setup,
   Writing & Knowledge).
2. Install it with the command the README gives for that skill:
   `npx skills@latest add <source>/<skill-name>`, where `<source>` is the one shown in `skills/README.md`.
   Not every skill in the README has an install line (for example `unslop`).
3. Check: the skill's folder, with its `SKILL.md`, now exists in the agent's skills location.
4. Some skills ask a question on first use or bundle scripts (for example `git-guardrails-claude-code` copies
   `scripts/block-dangerous-git.sh` into project or user settings). Follow that skill's `SKILL.md`.

Rollback: delete the installed skill folder.
