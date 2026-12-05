# /peer-review — Independent Peer Review

> **DRAFT.** Keep this workflow small. Improve it from observed failures, not speculative features.

Use `/peer-review` for a meaningful design, plan, document, hypothesis, or implementation judgment that benefits from a second independent reasoning path. It is not the default for routine work.

Implementation details and evidence: `~/gpt-dive/docs/pydantic/peer-review.md`
Rationale and history: [`peer-review-adr.md`](peer-review-adr.md)

## Boundary

```text
/peer-review       focused independent judgment
/design-challenge rarer premium attack on consequential design decisions
/code-review       diff review against Standards + Spec
Council            human-steered shared-context deliberation
```

## Core principle

> **Give enough verified context to judge the right problem; delay unnecessary prior-opinion influence until after the first judgment.**

```text
Ground truth lane
Problem Why → Goal → Reality Constraints → Review Target → Evidence
                                                    │
                                                    ▼
                                         Independent judgment

Influence lane
prior verdict / confidence / consensus / advocacy ──┤ HOLD before first judgment
                                                    └─ reveal later only when useful
```

Independence is **not context starvation**. Packet size is secondary; what matters is whether the context is **ground truth** or **influence**.

## Choose the review shape

```text
What do we want from the peer?
        │
        ├─ Judge our artifact/decision
        │      → Independent Review (default)
        │      → show Review Target; hide unrelated prior verdicts
        │
        ├─ Produce a fresh solution
        │      → Independent Solver
        │      → hide the current proposed solution
        │
        └─ Re-test after an independent answer exists
               → Informed Challenge
               → previous answer/new evidence may be shown
               → only with user-approved additional paid round
```

For an Informed Challenge, focus on what changed, what did not, which evidence caused the update, and the smallest material disagreement or missing fact. Do not create an automatic SOL ↔ Peer debate loop.

## Choose packet contents by role

Select material by **judgment role**, not by file age or topical similarity.

| Role | Packet job | Typical sources |
| --- | --- | --- |
| **Problem Why / Background** | why this problem/invariant exists | ADR, history, failures, experiments |
| **Goal / Contract** | what must be accomplished | user request, spec, acceptance criteria |
| **Reality Constraints** | material facts true now | runtime/API/environment/architecture/provider limits |
| **Review Target** | identify what is judged + scope + judgment question | path, artifact, decision, hypothesis |
| **Uncertainty / Review Questions** | facts/assumptions that could change the decision | conflicts, gaps, disputed constraints |
| **Evidence** | actual source truth the peer must inspect | target source, tests, runtime, ADR/history, docs/catalog |
| **Prior Opinion / Verdict** | influence from another judgment | SOL verdict, vote, confidence, debate transcript |

### Packet decision map

```text
material discovered
      ↓ classify each use by role; one source may serve several roles
Problem Why → Goal → Reality → Review Target → Uncertainty → Evidence
                                  │                         │
                                  │                         └─ actual source truth
                                  └─ identify/frame only       target source lives here when inspection is required
                                         │
                                         └─ do not paste the same artifact twice

summary / host knowledge ──navigation──▶ original evidence
                                   never silently replaces it

historical material ── keep when causal/evidentially useful; age alone is irrelevant
Plan:A ─┐
Code:B ─┼─ conflict ─▶ Uncertainty / Review Questions, unless authority is clear
Docs:C ─┘
```

For the first **Independent Review**, include the first six roles and hold unrelated **Prior Opinion / Verdict** unless inseparable from the target. Include only material context: neither minimum-files nor dump-everything.

Shape changes what the packet reveals:

```text
Independent Review  → Target = current artifact/decision │ Prior verdict = HOLD
Independent Solver  → Target = problem to solve          │ Current solution = OMIT
Informed Challenge  → existing packet + previous answer + new evidence/question
                      only after user approves another paid round
```

## Build one complete packet

Use exactly two workflow files:

```text
peer-review/
├── peer_packet.md   # all accumulated input sent to the peer
└── peer_answer.md   # latest answer only; absent before a call
```

Before the first provider call, the host prepares `peer_packet.md` with all known relevant material.

Recommended shape:

```markdown
# PEER REVIEW — INDEPENDENT REVIEW

## Problem Why / Background
<why the problem exists and the causal history needed to judge it correctly>

## Goal / Contract
<user goal, requirements, must/must-not rules, acceptance criteria>

## Reality Constraints
<current facts, runtime/API/environment/architecture/cost constraints the answer must respect>

## Review Target
<identify the artifact/problem/decision, exact scope, and judgment question; do not duplicate its full source here>

## Uncertainty / Review Questions
<open facts, conflicting evidence, or assumptions where independent judgment has value>

## Evidence

===== BEGIN review-target.md =====
<actual target source, when the peer must inspect it>
===== END review-target.md =====

===== BEGIN supporting-evidence.md =====
<supporting source/tests/runtime/ADR/history needed to judge or verify claims>
===== END supporting-evidence.md =====

## Request
Give an independent judgment. State concrete flaws, assumptions, strongest alternative,
and exact evidence or facts that could materially change the judgment.
```

**Known evidence belongs in `peer_packet.md`, not in a sequence of peer tool reads.** Local host reads are cheap; provider turns are expensive. The peer's scoped FileSystem + CodeMode remain an escape hatch only when a material evidence gap genuinely blocks judgment.

When extracting source evidence, prefer an exact symbol/range or the complete small file. Do not build decision-critical evidence from loose keyword-neighborhood snippets when current and legacy implementations can coexist in the same file.

### Paid-call packet gate

A paid reviewer call must use the packet that was actually persisted, not an in-memory packet assumed to have been written.

Before every paid call:

```text
build packet
    ↓
write peer_packet.md
    ↓
read peer_packet.md back
    ↓
verify required target/evidence/question markers
    ↓
verify known-stale/legacy evidence is absent when relevant
    ↓
record packet hash or equivalent exact identity
    ↓
ONLY THEN peer_review(...)
```

If read-back or verification fails, **STOP before the provider call**. Do not retry with an unverified packet.

Cache is only an economics optimization. It does not change this two-file workflow and is never a reason to add fallback/recovery machinery. For follow-up rounds, keep the unchanged packet prefix byte-stable where practical and append only the new answer/evidence/question. Treat cache usage as observed only when the provider/runtime reports cache usage fields; missing cache fields mean **not observable**, not proof of either a hit or a miss.

## Run the review

### Choose the reviewer route

**The user chooses the provider and model. SOL never substitutes either.**

```text
user choice
   ↓
read current live peer_review capability contract
   ↓
resolve requested alias/provider/model without substitution
   ↓
provider-specific model verification
   ├─ Anthropic-compatible exact route → authenticated /v1/models soft-check
   └─ OpenAI Codex subscription        → registry + official Codex provider contract
   ↓
show provider + exact model ID
   ↓
explicit user approval
   ↓
peer_review(alias="<registry-alias | provider:model | provider-default>", ...)
```

Peer aliases live in `~/gpt-dive/docs/pydantic/providers.md`, but the **current Code Mode `CAPABILITIES["peer_review"]` signature is authoritative for invocation syntax**.

Model verification is provider-specific:

- Anthropic-compatible exact-model routes may be soft-checked against their authenticated `/v1/models` catalog.
- OpenAI Codex subscription routes do not use that HTTP catalog flow; resolve through the current registry mapping and Pydantic AI's official Codex provider contract.
- Never invent an alias. If the user's spelling is not registered, resolve the intended registered alias/exact route explicitly and show it before the paid call.

Current Anthropic-compatible catalog checks:

Use only a provider registered in the current `~/gpt-dive/src/gpt_dive/model_registry.py`. If its authenticated `/v1/models` catalog is supported, query that provider's verified endpoint through `creds run ai` without exposing secrets. Do not copy historical provider URLs or credentials. When catalog support cannot be verified, state that limit and obtain the user's decision before a paid call.

Anthropic-compatible catalog decision:

```text
200 + requested ID present ─────────▶ approval
request fails / requested ID absent ─▶ STOP + report
```

For subscription-backed Codex, use the current registry/provider contract instead of fabricating an HTTP catalog probe.

Never substitute another provider/model. Do not retry through a fallback route.

### Canonical invocation — Task-aware background only

The paid reviewer runs inside outer GPT Dive `code_mode(label="...", delivery="task")`. The outer launch returns Task awareness immediately so Web SOL can continue independent foreground work instead of waiting for the reviewer.

The paid `peer_review(...)` call happens only after provider/model preflight, explicit user approval, and persisted-packet verification.

**Re-read the live `CAPABILITIES["peer_review"]` contract immediately before the paid call.** The current runtime contract is:

```python
peer_review(*, alias: str, prompt: str, cwd: str | None = None)
```

where `alias` accepts a registered alias, an exact `provider:model` route, or a provider name for that provider's default model.

Use the persisted packet directly inside the same Code Mode execution. Pass its previously verified SHA-256 hex digest as the **outer `code_mode(payload=...)`**, not the packet text. Re-check the actual file and required markers **before** the paid call; stop if the packet is incomplete or `read_file` was truncated:

```python
packet = await read_file(path="peer_packet.md")
check = await run_command(command="sha256sum peer_packet.md")
if check["exit_code"] != 0 or check["stdout"].split()[0] != PAYLOAD.strip():
    raise ValueError("Peer packet changed or hash check failed; no paid call")
if "\n... (read_file output capped at 256 KiB. Use offset=" in packet or packet.startswith("... (line "):
    raise ValueError("Truncated peer packet; no paid call")
for marker in ("## Goal / Contract", "## Review Target", "## Evidence", "## Request"):
    if marker not in packet:
        raise ValueError("Incomplete peer packet; no paid call")
result = await peer_review(
    alias="<approved registry alias or provider:model>",
    prompt=packet,
    cwd=CWD,
)
result
```

Do not use stale `provider=` / `model=` kwargs unless the **live capability declaration** explicitly exposes them. Do not use `pathlib`, `open()`, or other CPython filesystem APIs inside Monty.

### Paid-call self-check

Immediately before every paid Code Mode launch, verify once:

```text
1. live CAPABILITIES["peer_review"] signature re-read
2. review cwd/path correct
3. persisted packet hash + required markers still match
4. approved route string exact; no alias/model substitution
5. no existing running peer-review Execution for the same round
6. old peer_answer.md state matches the round workflow
7. delivery="task"; exactly one peer_review(...) call in the program
```

If an earlier launch returned an `execution_id`, inspect that same Execution before any retry. A Task being `accepted` or `running` does **not** by itself prove a provider request occurred. Preserve the exact failure boundary; a Monty parse/type-check failure before `peer_review(...)` is not a paid model call.

Launch that program with Task delivery, for example:

```text
code_mode(
  label="Peer review: <short target>",
  delivery="task",
  cwd=<review-dir>,
  payload=<previously verified peer_packet.md SHA-256 hex digest>,
  ...
)
    → inside the Execution: raw-read verified peer_packet.md, re-check identity, call peer_review once
    → Task awareness returned immediately
    → continue independent foreground work
```

Exact Execution lifetime and child budget belong to GPT Dive Runtime; do not cache policy ceilings in this skill.

When the Task is useful to inspect, call the **separate top-level MCP `task` tool**, not a Monty capability. Its input has a required `request` object (use the actual returned `execution_id`):

```json
{"request":{"action":"get","execution_id":"<returned execution_id>"}}
{"request":{"action":"cancel","execution_id":"<returned execution_id>"}}
{"request":{"action":"dismiss","execution_id":"<returned execution_id>"}}
```

`get` reads without removing awareness; `cancel` requests actual cancellation; `dismiss` removes terminal Task awareness only after the result has been handled.

After `task(get)`, inspect the returned `peer_review` result shape before indexing fields. Persist the reviewer text to `peer_answer.md` with `write_file` only after the current result contract is known. When usage is returned, report cache-read/cache-write tokens if present; if those fields are absent, say cache usage was not observable rather than inferring a hit or miss.

Do not add a peer-review-specific tracker, polling loop, runner, or result-retention policy. Failure, cancellation, loss, collection, acknowledgement, and normal Execution retention are Runtime Task semantics.

Normal successful path:

```text
verified persisted peer_packet.md
        ↓
same Code Mode Execution raw-reads packet + re-checks identity
        ↓
1 peer_review(alias=approved-route, prompt=complete packet)
        ↓
peer returns final review text
        ↓
host-local write peer_answer.md
```

Do not ask the peer to persist `peer_answer.md` through a model tool call on the normal path.
Live testing showed that doing so added provider turns and could return `completed` without producing the file.

## Resend / Informed Challenge

```text
user approves another paid round
        ↓
peer_answer.md ──roll into──▶ peer_packet.md
new evidence/question ──────▶ peer_packet.md
        ↓
read back + verify persisted packet
        ↓
remove old peer_answer.md
        ↓
same canonical invocation → latest peer_answer.md
```

Packet rollover is host-local and free; only the next `peer_review(...)` call is a new paid round. Do not use `pathlib`, `open()`, or `unlink()` inside Monty for this file workflow.

Use the normal local file path instead:

```text
1. read current peer_packet.md and peer_answer.md with the current file capability
2. combine: prior packet + previous answer + new evidence/question
3. write the rolled content back to peer_packet.md with write_file
4. read peer_packet.md back and verify:
   - previous answer is present
   - new evidence/question is present
   - unchanged prefix is still unchanged when cache reuse matters
5. record the verified packet identity/hash
6. only after verification, remove old `peer_answer.md` using an available host capability (for the current surface, a minimal `run_command(command="rm -f peer_answer.md")` is acceptable)
7. in the paid Code Mode Execution, raw-read the verified persisted packet and re-check its recorded identity
8. run the same canonical `peer_review(alias=..., prompt=packet, cwd=CWD)` invocation again
```

Never delete the old answer before the rolled packet has been read back and verified. If rollover verification fails, keep the old answer and stop before the paid call.

The rolled packet is the durable conversation state; do not invent a separate hidden conversation store.

```text
state invariant
├─ peer_packet.md = all accumulated input
└─ peer_answer.md = latest answer only
```

Do not add round files, history directories, recovery state, reconstructed conversations, or another store.

## Consume the answer

```text
peer answer
   │
   ├─ evidence gap
   │     → name exact missing fact / ambiguity / source needed
   │     → separate provisional judgment from unknowns
   │     → no automatic exploratory premium calls
   │
   └─ findings
         → verify material claims against original evidence
         → separate confirmed flaws from speculation/invented facts
         → compare with Problem Why + Goal + Reality Constraints
         → preserve consequential disagreement or decision-changing evidence
         → user decides whether another paid round is worthwhile
```

Agreement is not success by itself; disagreement is not success by itself. A precise missing-information request can also be a successful review.

## References

- Rationale / historical decision record: [`peer-review-adr.md`](peer-review-adr.md)
- GPT Dive implementation / provider evidence: `~/gpt-dive/docs/pydantic/peer-review.md`
- Council background: `~/wiki/research/orchestration/design-council.md`
