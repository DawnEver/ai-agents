# cc-docx — Word task data

The Word <-> Markdown tooling ships in the public **cc-academia** plugin
(`academia-docx`, skill `docx`). This workspace does not assume where the plugin
is installed.

What remains here is data and records:

| Path | What it is |
|------|------------|
| `workspace/ongoing/<yyMMdd>-<slug>/` | active tasks: templates in `src/`, authoritative Markdown and `project.toml` at the root, rendered DOCX/PDF in `out/` |
| `workspace/archived/<yyMMdd>/<slug>/` | finished tasks, moved intact |
| `.claude/memory/` | engineering notes from building the tool |

`workspace` links to the synced data root and is never committed.

## Using it

| Host | Invocation |
|------|------------|
| Claude Code | Install `cc-academia`, then use the `docx` skill (`/cc-academia:docx`) |
| Codex | Install `cc-academia`, then invoke the `docx` skill |

The commands run as `uv run --project "<plugin-root>" academia-docx <command>`
(`extract`, `render`, `build`, `compare`, `pdf`) and need the plugin's `docx`
extra; the skill gives the exact steps. The skill locates the data root (`academia doctor` prints it) by
walking up from wherever you are; `ACADEMIA_DATA_ROOT` overrides that if you
keep the data elsewhere, and tasks are then under
`$ACADEMIA_DATA_ROOT/cc-docx/workspace/`.
