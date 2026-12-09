# skills: a library of agent skills written as Markdown. Docs map: [docs/README.md](docs/README.md)

## Rules
- `skills/` and `CLAUDE-SKILLS1/` are the product: don't add docs front matter to files inside them or move them.
- New skills follow `skills/write-a-skill/SKILL.md` (front matter `name` + `description`); see [docs/runbooks/add-a-skill.md](docs/runbooks/add-a-skill.md).

## Verify
- no verify command (no build, tests or CI). Run the docs check only.

## Gotchas
- `extract/` is a gitlink with no `.gitmodules`: it is empty on clone and can't be updated as a submodule.
- `skills/managed_context` and `skills/test_suite_analysis` hold only `metadata.json`, no `SKILL.md`.
