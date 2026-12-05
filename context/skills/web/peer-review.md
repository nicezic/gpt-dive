---
name: peer-review
description: Independent multi-model peer review through GPT Dive's peer_review capability, for a judgment that benefits from a second reasoning path.
disable-model-invocation: true
---

# /peer-review — Independent Peer Review

Use `peer_review` for a meaningful design, plan, document, hypothesis or implementation judgment. It is not the default for routine work.

Implementation contract, provider/cache evidence and failure semantics: `~/gpt-dive/docs/pydantic/peer-review.md`.
Why the workflow looks like this: [`peer-review-adr.md`](peer-review-adr.md).

## Boundary

```text
/peer-review       focused independent judgment
/code-review       diff review against Standards + Spec
Council            human-steered shared-context deliberation
```

## Core principle

> Give enough verified context to judge the right problem; hold prior opinions until after the first judgment.

Two kinds of context, deliberately treated differently:

```text
Ground truth lane  Problem Why -> Goal -> Reality Constraints -> Review Target -> Evidence
                                                                        v
                                                          independent judgment
Influence lane     prior verdict / confidence / consensus / advocacy -- HOLD before it
```

Independence is **not context starvation**. A large packet of source, tests, runtime facts and constraints stays independent; a small packet that opens with another model's verdict anchors heavily. Separate **Problem Why** (why the problem exists, what reality constrains it) from **Position Why** (why someone prefers an answer) — keep the first, delay the second.

## Shapes

```text
Judge our artifact/decision  -> Independent Review (default): show Review Target, hold prior verdicts
Produce a fresh solution     -> Independent Solver: hide the current proposed solution
Re-test after an answer      -> Informed Challenge: previous answer + new evidence, only with user-approved extra paid round
```

Do not build an automatic SOL <-> peer debate loop, and do not force disagreement or consensus: a precise missing-information request is also a successful review.

## Packet

| Role | Job |
| --- | --- |
| Problem Why | why the problem/invariant exists (ADR, history, failures) |
| Goal / Contract | goal, must/must-not, acceptance criteria |
| Reality Constraints | facts true now: runtime, API, environment, cost |
| Review Target | what is judged, its scope and the judgment question |
| Uncertainty / Questions | open facts, conflicts, disputed assumptions |
| Evidence | actual source truth: target source, tests, runtime, docs |
| Prior Opinion | another judgment's verdict — include only when inseparable from the target |

Classify by judgment role, not by file age or topical similarity; one source may serve several roles, but do not paste the same artifact twice. Summaries are navigation, never a silent replacement for the original evidence. Known evidence belongs in the packet, because host reads are cheap and provider turns are expensive; the reviewer's scoped file tools stay an escape hatch for a real evidence gap. Build evidence from an exact symbol/range or a whole small file — never from loose keyword snippets where current and legacy code coexist.

## Paid-call gate

```text
build packet -> write peer_packet.md -> read it back -> check target/evidence/question markers
             -> record its exact identity (e.g. sha256) -> only then peer_review(...)
```

If read-back or verification fails, **STOP before the provider call**; never retry with an unverified or incomplete packet. A provider failure is a stop condition too: show the verified state and get fresh approval instead of probing another model or budget. Never substitute a provider or model; no fallback route, no synchronous fallback.

## Reviewer route

The user chooses the provider and model. Resolve that choice without substitution, verify the exact model id through the current `~/gpt-dive/src/gpt_dive/model_registry.py` and the provider contract, show provider + exact model id, and take explicit approval before the paid call. The live `CAPABILITIES["peer_review"]` declaration is authoritative for invocation syntax:

```python
peer_review(*, alias: str, prompt: str, cwd: str | None = None)
```

`alias` is a registry alias, an exact `provider:model`, or a provider name for its default model. Never invent an alias.

## Canonical call

The paid route runs only inside an outer Task-delivered Code Mode call, so the reply does not wait for the reviewer:

```python
packet = await read_file(path="peer_packet.md")
if not packet.strip():
    raise ValueError("empty peer packet; no paid call")
for marker in ("## Goal / Contract", "## Review Target", "## Evidence", "## Request"):
    if marker not in packet:
        raise ValueError("incomplete peer packet; no paid call")
result = await peer_review(alias="provider:model", prompt=packet, cwd=CWD)
result
```

Before the call: re-read the live capability declaration, correct review directory, approved route string, exactly one `peer_review(...)` per program, and no earlier running review for the same round. If an earlier launch returned an `execution_id`, inspect that same Execution before any retry — a `running` Task does not prove a provider request happened, and a Monty error before `peer_review(...)` is not a paid call. Persist the answer to `peer_answer.md` host-side with `write_file` after inspecting the returned result shape; asking the peer to write it costs turns and has produced `completed` without the file.

Read the Task through the top-level MCP `task` tool (`get` reads without removing awareness, `cancel` cancels, `dismiss` removes terminal awareness after handling). No peer-review-specific tracker, polling loop or retention policy is added — that is Runtime Task semantics.

## Another round

Only with user approval: roll `peer_answer.md` into `peer_packet.md`, add the new evidence/question, read the packet back, verify the unchanged prefix where cache reuse matters, then remove the old answer and call again. Packet rollover is host-local and free; `peer_packet.md` is the durable conversation state, so do not add round files, history directories or a hidden conversation store.

## Consume the answer

```text
evidence gap -> name the exact missing fact; separate provisional judgment from unknowns
findings     -> verify material claims against original evidence; separate confirmed flaws from
                speculation; compare with Problem Why + Goal + Reality Constraints
             -> user decides whether another paid round is worth it
```

Agreement alone is not success and disagreement alone is not failure.

## References

- Rationale / provisional decisions: [`peer-review-adr.md`](peer-review-adr.md)
- GPT Dive implementation, provider and cache evidence: `~/gpt-dive/docs/pydantic/peer-review.md`