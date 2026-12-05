---
name: agy-worker-recv
description: Legacy/manual receiver for an explicitly dispatched edit-capable Antigravity CLI handoff. Not the normal GPT Dive agy_worker route.
---

# AGY Worker Receive — Legacy / Manual

This skill preserves the older edit-capable `/agy-worker-recv <context-entry>` protocol. It is **not** used by the current Web SOL → GPT Dive `agy_worker(...)` workflow. Do not assume the slash command is installed merely because this source file exists.

Current normal route:

```text
Web SOL
  → code_mode
      → agy_worker(...)
          → read-only plan-mode AGY
```

Use this receiver only when the user deliberately chooses a raw/edit-capable Antigravity CLI workflow and the launcher has already provided a bounded context-entry contract.

## Contract

```text
/agy-worker-recv <context-entry>
  → read the supplied contract
  → stay inside its scope
  → load only routed authorities
  → execute permitted work
  → verify stated acceptance checks
  → report blockers instead of broadening scope
```

A resumed conversation may supplement context but never replaces the supplied contract. Resume only the same job with the exact conversation ID.

If the contract defines runtime artifacts such as `status.md` or `final.md`, maintain them as requested. They are properties of this legacy/manual receiver workflow, not requirements of normal GPT Dive `agy_worker` delegation.

Explicit dispatch authorizes work only inside the supplied semantic scope. Permission flags control CLI tool permission; they do not authorize scope expansion or destructive recovery.

Web SOL remains responsible for final review and acceptance.
