# cc-slides — slide-deck task data

The template-faithful deck tooling ships in the public **cc-academia** plugin
(`academia-slides`, skill `slides`). This workspace does not assume where the plugin
is installed.

What remains here is data and records:

| Path | What it is |
|------|------------|
| `workspace/ongoing/<yyMMdd>-<slug>/` | active tasks: `deck.toml`, `project.toml`, `src/` (template copies), `figures/`, `out/` (built decks, previews) |
| `workspace/archived/<yyMMdd>/<slug>/` | finished tasks, moved intact |

`workspace` links to the synced data root and is never committed.

## Using it

| Host | Invocation |
|------|------------|
| Claude Code | Install `cc-academia`, then use the `slides` skill (`/cc-academia:slides`) |
| Codex | Install `cc-academia`, then invoke the `slides` skill |

The commands run as `uv run --project "<plugin-root>" academia-slides <command>`
(`inspect`, `build`, `lint`, `preview`, `pdf`, `extract`, `reword`) and need the plugin's `slides`
extra (preview and PDF also need PowerPoint and Ghostscript); the skill gives the exact steps. The skill locates the data root (`academia doctor` prints it) by
walking up from wherever you are; `ACADEMIA_DATA_ROOT` overrides that if you
keep the data elsewhere, and tasks are then under
`$ACADEMIA_DATA_ROOT/cc-slides/workspace/`.
