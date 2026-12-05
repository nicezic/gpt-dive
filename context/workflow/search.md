# Local search — code and repositories

Re-read this file when starting a task. Search results are candidates; a conclusion is final only against real source, callers and tests. Full procedure: `~/.agents/skills/repo-search/SKILL.md`.

## Where repositories live

| Path | Kind |
|---|---|
| `~/gpt-dive`, `~/monsoon`, ... | internal projects: current local source wins |
| `~/ref/<repo>` | upstream reference, read and compare |
| `~/labs/<repo>` | experiments and PoCs |

A missing repository is not a reason to clone or index it automatically. When sustained source analysis is needed, fetch it into `~/ref` within the approved scope.

## Search by goal

Use a capability directly, or a CLI through `run_command`. Check the current generated declarations and `--help` for arguments.

| Goal | Start with |
|---|---|
| file name, exact phrase, regex | `find_files` / `search_files` / `rg` |
| find source by concept | `probe search` (AST blocks, no pre-built index) |
| callers, impact, structure | `codegraph explore` / `callers` / `impact` |
| confirm real behaviour | source, tests, an actual run |

## Short workflow

`locate file or symbol → read only the needed block → trace callers and blast radius → cross-check against current source and tests`.

- `probe search "<query>" [path]`: semantic starting points (`~/ref/probe`).
- `codegraph init -y <repo>`, `sync`, `explore`, `callers`, `impact`: indexing and impact analysis (`~/ref/codegraph`). Anything that changes state, such as building an index, needs approval.
- Never dump a whole file, a large `rg` result or a whole graph — return narrow slices.
- Check project files and change state before exploring; verify every important conclusion against the current source.

Tool arguments follow the live declarations, not memory.
