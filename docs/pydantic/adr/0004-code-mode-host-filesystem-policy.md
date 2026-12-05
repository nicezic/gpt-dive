---
title: ADR 0004 — Code Mode Host Filesystem Policy
created: 2026-08-14
updated: 2026-08-16
type: decision
status: accepted
---

# ADR 0004 — Code Mode Host Filesystem Policy

## Decision

Code Mode uses a broad local filesystem boundary with explicit secret exclusions:

```text
READ  -> host filesystem `/`, except credential/secret paths
WRITE -> host filesystem `/`, except credential/secret paths and normal OS permission failures
```

Relative paths resolve from `CWD`. The same policy applies to both Harness `FileSystem` capabilities (`read_only_patterns=[]` so `.git` writes remain allowed) and Monty direct `Path` primitives via `HostFileSystemOS`. Credential/secret paths (`.env`, private keys, SSH/GPG/keyrings, cloud credentials) are denied everywhere, while `write_file`/`edit_file` keep `expected_hash` conflict checks and `run_command` keeps `guard-bin` and secret-env stripping.

## Why

GPT Dive runs on the user's own WSL2 host. Curated read roots and `/tmp`-only write exceptions caused repeated false denials during normal cross-project and `/tmp` work, despite `run_command` already having OS-level reach. Denying secret paths while keeping OS permissions and optimistic hash checks targets actual credential leakage and stale-write risks.

## Rejected alternatives

- **Curated trusted read roots / home-only writes:** caused false denials on cross-repo reads and `/tmp`, adding maintenance without matching shell reach.
- **Unrestricted secret reads:** high-impact credential leakage risk.

## Related current-state docs

- `../code-mode.md` — current implementation and capability behavior.
