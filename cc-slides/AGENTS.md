# cc-slides (data only)

The deck tool lives in the public `cc-academia` plugin: its `slides` skill holds
the operations and `skills/slides/reference/contract.md` the command contract
and the PowerPoint renderer notes. Never depend on the plugin's location on one
developer's machine.

This directory holds **task data** — client templates, unpublished figures —
which never leaves it and is never committed (`workspace/` is gitignored).

- Active tasks: `workspace/ongoing/<yyMMdd>-<slug>/` with `deck.toml`,
  `project.toml`, `src/`, `figures/` and `out/`; finished tasks move intact to
  `workspace/archived/<yyMMdd>/<same-slug>/`.
- Every build is linted and previewed, and the contact sheet is looked at,
  before it is reported.

## Change the tool at its source

The workflow for this project ships as a plugin. Fix it in the plugin's own
source checkout, never in the copy the host installed under `~/.claude/plugins/`
or `~/.codex/` — that is a cache and the edit will be overwritten. If the source
checkout cannot be discovered, ask the user for the path rather than guessing or
editing the cache. Never commit an absolute path to it. See
`../.claude/rules/TOOL-SOURCE.md`.
