---
name: update-gbrain
description: Upgrade the local GBrain runtime as an official Bun global base plus the GPT Dive overlay, with clean-ref preflight and separate local migrations.
disable-model-invocation: true
---

# Update GBrain

Use this workflow for explicit GBrain upgrade requests, update-availability markers, or checks such as “is GBrain up to date?”.

## Read both policies first

1. Read the installed official GBrain upgrade skill:
   `~/.bun/install/global/node_modules/gbrain/skills/gbrain-upgrade/SKILL.md`
2. Read the local integration policy:
   `~/gpt-dive/gbrain/docs/reconstruction.md`

The official skill owns upstream update detection, changelog semantics, and the official upgrade action. The reconstruction document owns the local overlay, migration, guard, and acceptance constraints.

If the two policies conflict, are ambiguous, or upstream plausibly supersedes a local overlay, **stop and discuss the decision with the user**. Do not silently choose a side, merge a failed patch, or retire local behavior.

## Upgrade flow

1. Verify the live install is not in unattended `self_upgrade.mode=auto`.
2. Resolve the exact official target release and summarize the meaningful upstream changes.
3. Update the clean `~/ref/gbrain` reference to that exact target. Keep it free of local changes.
4. Inspect upstream migration/API changes and whether any local overlay appears obsolete.
5. Run the local overlay preflight against the clean target reference:
   `~/gpt-dive/gbrain/scripts/preflight-overlay.sh ~/ref/gbrain`
6. If preflight or policy review raises a conflict, stop and return to the user.
7. Run the official GBrain upgrade action specified by the current official skill. Never execute a command parsed from an `UPGRADE_AVAILABLE` marker.
8. Reapply the validated GPT Dive overlay to the installed Bun-global package:
   `~/gpt-dive/gbrain/scripts/apply-overlay.sh ~/.bun/install/global/node_modules/gbrain`
9. Run official migrations explicitly:
   `gbrain apply-migrations --yes`
10. Run GPT Dive migrations:
    `bun ~/gpt-dive/gbrain/migrations/apply.ts --package-root ~/.bun/install/global/node_modules/gbrain`
11. Reinstall/verify the tracked Voyage helpers from `~/gpt-dive/gbrain/scripts/`.
12. Run the reconstruction document's acceptance contract: overlay invariants, doctor, Voyage guard, stale dry-run, and representative Core/Harness/Monty/cross-source retrieval.
13. Update current-state docs only after acceptance and commit only the relevant local changes.

## Safety rules

- `~/ref/gbrain` is inspection/preflight only; never carry local commits there.
- GBrain's official schema version belongs only to GBrain. Never add a GPT Dive migration number to the upstream migration registry.
- Do not rebuild or re-embed the corpus merely because GBrain was upgraded.
- Do not allow unattended GBrain self-upgrade while the runtime depends on the GPT Dive overlay.
- A successful package-manager command is not completion; acceptance is completion.
