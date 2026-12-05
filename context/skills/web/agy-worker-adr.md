# ADR — Keep AGY inside Code Mode

## Decision

AGY stays a Code Mode capability.

```text
Web SOL
  → code_mode
      → agy_worker(...)
          → official agy CLI
```

Long or independent work uses the same outer Execution with `delivery="task"`:

```text
code_mode(delivery="task")
  → agy_worker(...)
  → ExecutionManager
  → TrackedTasks
  → task(get / cancel / dismiss)
```

Do not add a top-level AGY tool or AGY-specific lifecycle API while this path is sufficient.

## Why

### One runtime is enough

GPT Dive already owns:

- durable `execution_id`;
- background Task publication;
- passive `tracked_tasks`;
- result retention;
- cancellation;
- dismissal.

Adding `agy_start`, `agy_status`, `agy_get`, or `agy_cancel` would create a second vocabulary for lifecycle that Runtime already solves.

### Code Mode gives useful composition

AGY is often only one step in local work:

```python
context = await read_file(...)
review = await agy_worker(...)
check = await run_command(...)
```

Keeping it inside Code Mode lets Web SOL compose local evidence and the worker result without another public MCP surface.

### Fresh context is a feature

AGY does not inherit the Web conversation. Give it the smallest sufficient task and current authorities. Do not copy the whole conversation or broad history.

### Read-only is the useful default

`agy_worker` runs in plan mode and is used for research, review, and repository investigation. Web SOL keeps edit authority and final acceptance.

## Invariants

- Default model: Gemini 4 Hydrogen; it is the only model this account can reach, so `model=` selection is moot until a paid tier or another provider is added.
- Exact model availability and CLI flags come from the live AGY contract, not cached Wiki prose.
- Long work uses outer `delivery="task"`; it does not get a second AGY job ID.
- `tracked_tasks` is the normal passive completion-awareness surface.
- A terminal Task is read once with `task(get)` and removed with `task(dismiss)`.
- Reuse the first `conversation_id` throughout the same delegated task/session; do not rotate it for context management.
- AGY output is evidence, not final authority.
- No polling loop is required for normal supervision.

## Deferred

### Top-level `agy_worker`

Not needed yet. It becomes worthwhile only if `code_mode → agy_worker` itself proves to be repeated friction or another MCP client needs AGY directly.

### Progress projection

AGY `stream-json` exposes incremental `step_update` events. Projecting one useful latest step into TrackedTasks could improve the worker HUD, but only after real use proves state + elapsed is insufficient.

### Edit-capable AGY execution

The old `/agy-worker-recv` flow is retained only as legacy/manual guidance. It is not part of the normal Web SOL path.

## Revisit when

Change this decision only when real usage shows one of these:

- the Code Mode wrapper is meaningful ceremony rather than useful composition;
- another host needs AGY as a direct top-level tool;
- TrackedTasks cannot provide enough supervision;
- AGY exposes a better native durable/task primitive;
- read-only delegation no longer covers the common worker job.

Until then, improve the existing path instead of adding another one.

## References

Evidence and useful links live in [`../../reference/google/agy-sources.md`](../../reference/google/agy-sources.md).
