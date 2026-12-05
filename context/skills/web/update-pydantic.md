---
name: update-pydantic
description: Audit and deliberately update GPT Dive's Pydantic AI Core + Harness + Monty while leaving the intentionally stale ~/ref reference repositories untouched.
disable-model-invocation: true
---

# Update GPT Dive Pydantic Stack

Use this skill only for `~/gpt-dive`. Keep it lightweight: **Skill = head, script = hand**. Do not invent fallback paths or turn this into a generic dependency updater.

## 1. Audit before mutation

Report these three states together:

- **Runtime**: installed `pydantic-ai-slim`, `pydantic-ai-harness`, and `pydantic-monty` versions in `~/gpt-dive`.
- **Reference**: tags/commits currently checked out at `~/ref/pydantic-ai` (Core + Harness) and `~/ref/pydantic-ai-monty`.
- **Upstream**: latest official stable releases from the Pydantic GitHub upstreams/current release source.

Treat `~/ref` lag as **INFO**. It is intentionally allowed to stay stale because GBrain re-embedding costs tokens. Never fetch, checkout, sync, re-index, or re-embed `~/ref` as part of this workflow.

## 2. Choose exact targets

Review relevant official Core/Harness/Monty release changes since the installed versions.
Choose exact official stable Core + Harness + Monty versions from the verified evidence. Show the three target versions before mutation.

The reference snapshot does not constrain the target. Do not downgrade merely to match `~/ref`.

## 3. Apply through the deterministic script

Run from `~/gpt-dive`:

```bash
scripts/update-pydantic.sh <core-version> <harness-version> <monty-version>
```

The script owns dependency mutation, lock/sync, resolved-version verification, the complete pytest suite, Ruff lint/format checks, and Pyright. It must not discover target versions, update `~/ref`, use GBrain maintenance, choose alternatives, roll back, or recover.

## 4. Failure handling

Any unexpected state or command failure means **STOP**. Preserve the failing command/output and invoke `/grill-me` with the user to decide what to do next.

Do not silently try another package version, alternate install path, rollback, or recovery command.

After the user resolves the failure, ask whether it exposed a reusable maintenance lesson. If yes, make the smallest useful improvement to this skill and/or `scripts/update-pydantic.sh`; if no, keep the fix local to that incident.

## 5. Completion

On success, report compactly:

- before → after Runtime versions;
- Reference versions as `INFO (intentionally pinned/stale)`;
- verified Upstream stable versions;
- script validation result.

Do not create a recurring scheduler or automatic update task from this skill.
