---
name: agy-worker
description: Delegate substantial independent read-only research, review, or repository investigation from ChatGPT Web to Google Antigravity through GPT Dive's agy_worker capability.
disable-model-invocation: true
---

# AGY Worker

Use AGY when a fresh independent context is materially useful. Web SOL stays the supervisor and final decision owner.

## Route

```text
Web SOL
  └─ code_mode
       └─ agy_worker(...)
            └─ official agy CLI
                 └─ Gemini 4 Hydrogen (the only model this account can reach)
```

`agy_worker` is read-only and runs in plan mode. It does not inherit the Web conversation.

## Dispatch

Paid delegation and the model choice need their own explicit user approval (`workflow/code-mode-reminder.md`). Give the worker the smallest sufficient context: goal and expected output, working directory, current facts that are expensive to rediscover, and exact files/constraints only when they help. Never dump the conversation or broad history; prefer current repo sources over remembered summaries.

```python
result = await agy_worker(task=PAYLOAD, cwd=CWD)
result
```

Do not pass `model=` while Gemini 4 Hydrogen is the only reachable model. Live parameters come from the generated capability contract and `agy models`. GPT Dive Runtime owns the child budget (360 s), so do not invent a timeout.

## Inline vs Task

Durability belongs to the outer Code Mode Execution: use `delivery="auto"` for bounded work, `delivery="task"` when the worker should run alongside other work. Do not create AGY-specific start/status/result/cancel APIs — a published run is read once with `task(get, execution_id)`, cancelled with `task(cancel, ...)`, and closed with `task(dismiss, ...)`. `tracked_tasks` is the normal completion surface; never poll.

```python
result = await agy_worker(
    task="Follow up on the same review: ...",
    cwd=CWD,
    conversation_id=conversation_id,
)
```

Keep the first `conversation_id` to the end of one delegated task; an unrelated task starts a new one.

## Result handling

AGY output is independent evidence, not final truth: check decision-relevant claims, re-run critical verification, then accept, reject or follow up. Keep raw detail out of the main context unless the decision needs it.

## Related

- CLI/runtime reference: `~/wiki/reference/google/agy.md`
- Capability contract and Runtime budgets: `~/gpt-dive/docs/pydantic/code-mode.md`