# cc-docx (data only)

The Word round-trip tool lives in the public `cc-academia` plugin: its `docx`
skill holds the operations and `skills/docx/reference/contract.md` the command
contract. Never depend on the plugin's location on one developer's machine.

This directory holds **task data** — client templates, filled forms, real
contact details — which never leaves it and is never committed (`workspace/`
is gitignored).

- Active tasks: `workspace/ongoing/<yyMMdd>-<kebab-slug>/`; finished tasks move
  intact to `workspace/archived/<yyMMdd>/<same-slug>/`.
- Each task keeps templates in `src/`, the authoritative Markdown and
  `project.toml` at its root, and rendered DOCX/PDF in its own `out/`. There is
  no repository-level `out/`.
- Renders default to review mode (tracked changes); a clean copy only when the
  user asks for one.

## Change the tool at its source

The workflow for this project ships as a plugin. Fix it in the plugin's own
source checkout, never in the copy the host installed under `~/.claude/plugins/`
or `~/.codex/` — that is a cache and the edit will be overwritten. If the source
checkout cannot be discovered, ask the user for the path rather than guessing or
editing the cache. Never commit an absolute path to it. See
`../.claude/rules/TOOL-SOURCE.md`.
