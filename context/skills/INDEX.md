# Skills — selection map

## Skill selection

Find the skill for the job, then **read its current source** before following it; a `/skill` the user names is re-read too. Every skill below lives at `~/.agents/skills/<name>/SKILL.md` unless a path is written.

**Every web search** also runs `webs` through `run_command` next to the built-in search: `creds run prism -- webs research "<question>"`. Use it as well to read a URL in full, to crawl a site, or when the built-in fetch is blocked or returns only a summary. Procedure: `/web-scout`.

Code search itself belongs to `workflow/search.md`; re-read it before exploring. Detail: `/repo-search`.

## Design and implementation

| Skill | Use |
|---|---|
| `/ask-matt` | router: which skill or flow fits this situation |
| `/grill-me`, `/grilling`, `/grill-with-docs` | relentless interview to sharpen a plan; the last also writes ADRs and glossary |
| `/wayfinder` | map a chunk of work too large for one session as decision tickets |
| `/to-spec`, `/to-tickets` | turn the conversation into a spec, then into tracer-bullet tickets |
| `/implement`, `/implement-spec` | implement a spec or ticket set in code |
| `/codebase-design`, `/improve-codebase-architecture` | deeper modules and interfaces; scan a repo for deepening opportunities |
| `/domain-modeling` | glossary and ADR work |
| `/prototype` | throwaway prototype for a design question |
| `/tdd` | test-first features and bug fixes |
| `/diagnosing-bugs` | hard bugs and performance regressions |
| `/research` | research a question against primary sources, captured as a file |

## Review and finish

| Skill | Use |
|---|---|
| `/code-review` | standards and spec review since a fixed point, in parallel sub-agents |
| `/ponytail`, `/ponytail-review`, `/ponytail-audit` | smallest complete change; review a change; audit a whole repo |
| `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help` | list `shortcut:` debt; show measured savings; quick reference |
| `/peer-review` | independent multi-model peer review → `skills/web/peer-review.md`, rationale in `skills/web/peer-review-adr.md` |
| `/handoff`, `/handoff-report`, `/retro` | handoff document; review report for another agent; session retrospective |
| `/pr` | write a PR body |
| `/triage`, `/to-questionnaire` | move issues and external PRs through triage; turn an unanswerable decision into a questionnaire |

## Docs, teaching, learning

| Skill | Use |
|---|---|
| `/docs` | authoring and revising Markdown, diagram-first with high context retention |
| `/writing-for-agents` | skills, `AGENTS.md` and agent-facing instructions |
| `/explanatory-learning`, `/teach` | keep real work moving while teaching; teach a concept in this workspace |
| `/eli5`, `/wait-what` | dead-simple explainer; re-pitch a message that did not land |
| `/archify` | validated architecture/flow/sequence/ERD diagrams and one-page explainers |
| `/bailian-docs-llm-wiki` | Alibaba Bailian model lists, parameters, pricing, SDK and API docs |

## Web, browser, workers, operations

| Skill | Use |
|---|---|
| `/web-scout` | web research and full-page reading through the `webs` CLI |
| `/ego-browser-wsl` | browser work from WSL: open, operate, fill forms, screenshot, extract, test; login or not |
| `/win11` | WSL2 ↔ Windows 11 boundary: .exe, PowerShell, paths, values, clipboard, GUI |
| `/herdr` | control Herdr panes, tabs and workspaces — only when the user names Herdr |
| `/youtube-transcript` | turn a YouTube URL into local transcript context |
| `/system-maintenance` | protect 24/7 market-data collection through reboots; PRE/POST and gap checks |
| `/agy-worker` | delegate read-only research to Google Antigravity → `skills/web/agy-worker.md`; rationale `skills/web/agy-worker-adr.md`; legacy manual receiver `skills/web/agy-worker-recv.md` |
| `/update-pydantic`, `/update-gbrain` | upgrade the GPT Dive Pydantic stack; upgrade the GBrain runtime → `skills/web/update-pydantic.md`, `skills/web/update-gbrain.md` |

## Setup

| Skill | Use |
|---|---|
| `/setup-matt-pocock-skills` | configure a repo's issue tracker, triage labels and domain docs once |
| `/wizard` | interactive bash wizard for steps only the human can perform |
