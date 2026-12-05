---
name: agy-worker
description: Delegate substantial independent read-only research, review, or repository investigation from Web SOL to Google Antigravity through GPT Dive's agy_worker capability.
---

# AGY Worker

Use AGY when a fresh independent context is materially useful. Web SOL remains the supervisor and final decision owner.

## Route

```text
Web SOL
  │
  └─ code_mode
       └─ agy_worker(...)
            └─ official agy CLI
                 └─ Gemini 4 Hydrogen (the only model this account can reach)
```

`agy_worker` is a read-only Antigravity worker running in plan mode. It is not an implementation executor and does not inherit the Web conversation.

## Dispatch

Before delegating, follow the user-authorization rule in `~/wiki/workflow/code-mode-reminder.md`.

Give the worker the smallest sufficient task context:

- goal and expected output;
- working directory;
- important current facts that are expensive to rediscover;
- exact files/constraints only when they materially help.

Prefer current repo and `~/wiki` authorities over remembered conversation summaries. Do not dump broad history or the whole conversation into the prompt.

Normal call:

```python
result = await agy_worker(
    task=PAYLOAD,
    cwd=CWD,
)
result
```

Do not specify `model=` unless a particular verified model is required. The current GPT Dive default is Gemini 4 Hydrogen, and it is the only model this account can reach (the Gemini AI Pro plan is not a paid tier, so Carbon and Neon stay closed), so `model=` has no useful alternative today. Exact live parameters and model availability still come from the generated capability contract and `agy models`.

## Inline vs Task-aware

```text
quick / bounded
  → code_mode(delivery="auto")
      → await agy_worker(...)

independent / long / continue other work now
  → code_mode(label="AGY: <short task>", delivery="task")
      → await agy_worker(...)
```

Durability belongs to the outer Code Mode Execution. Do not create AGY-specific start/status/result/cancel APIs.

For a published run:

```text
ordinary later Dive call
  → tracked_tasks shows passive state/elapsed

terminal task
  → task(get, execution_id) once
  → inspect result
  → task(dismiss, execution_id)

explicit cancellation
  → task(cancel, execution_id)
```

Do not poll a running worker. `tracked_tasks` is the normal completion-awareness surface.

## Continuation

For the same task, keep using the first returned `conversation_id` to the end; AGY manages its own session/context, and current use keeps ctx roughly in the 10–20% range.

```python
result = await agy_worker(
    task="Follow up on the same review: ...",
    cwd=CWD,
    conversation_id=conversation_id,
)
result
```

An unrelated new task starts a new AGY conversation.

## Result handling

AGY provides an independent result, not final truth.

```text
AGY result
  → Web SOL checks decision-relevant claims/evidence
  → re-run critical verification when needed
  → accept / reject / follow up
```

Keep raw worker detail out of the main context unless it is needed for the decision.

## Boundaries

- `agy_worker` is read-only. Web SOL or another explicitly authorized execution route owns edits.
- Do not revive the old `/tmp/agy-worker/...` status/final/log protocol for normal read-only delegation.
- Do not use `task(list)` as a polling loop.
- Do not invent a child timeout; GPT Dive Runtime owns the worker budget.
- Do not add a top-level AGY tool merely to remove the one-line Code Mode wrapper unless repeated real usage proves that ceremony is the problem.

## Related

- CLI/runtime reference: `~/wiki/reference/google/agy.md`
- Design history: `~/wiki/skills/web/agy-worker-adr.md`
- Legacy/manual edit-capable receiver: `~/wiki/skills/web/agy-worker-recv.md`
