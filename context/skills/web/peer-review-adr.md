# Peer Review ADR

## Purpose

Preserves **why** `/peer-review` uses evidence-rich independent judgment instead of either extreme: starving the reviewer of causal context, or handing it the whole prior AI discussion before it forms its own view. It is not the runtime procedure — that is [`peer-review.md`](peer-review.md) — and it is provisional; repeated real usage outranks this document.

## Core decision

> Maximize ground truth; minimize prior-opinion exposure before independent judgment.

The distinction is not large packet versus small packet, but **evidence context versus influence context**. A large packet stays independent when it is source, tests, runtime facts, user constraints and causal background; a small packet anchors when it opens with another model's verdict.

```text
Ground Truth / Problem Why + Review Target -> Independent Review
                                           -> optional: Prior Opinion / Position Why
                                           -> localized challenge around the real crux
```

Problem Why is kept aggressively; Position Why is delayed, because earlier shared-context review bundled the two. That earlier rule came from a real failure: a strong reviewer with too little causal context reasons correctly about the wrong problem.

## Council is different

Council is human-steered shared deliberation, where participants see arguments, change position and preserve disagreement; judgment independence matters more there than information isolation. `/peer-review` instead needs a clean first judgment, so its opinion boundary earns more protection.

## Design consequences

- Default packet = ground truth + review target.
- Review Target is the artifact, never another agent's verdict about it.
- Independent Solver is a separate lens, with the current solution hidden.
- Preserve Why, but name its source.
- Consensus counts as evidence only when its independence is understood.
- A second turn is optional and localized to the crux.

## Rejected extremes

Context starvation (the reviewer reasons about the wrong problem); full prior-discussion dump by default (anchoring, herding, repetition of unsupported claims); forced disagreement (independence is not contrarianism); forced consensus (erases useful minority reasoning); always running two phases (premium turns are expensive and one independent round is often enough).

## Change triggers

Revisit when repeated real runs show: reviewers misjudging because withheld prior reasoning held necessary problem facts; reviewers simply reconstructing the expected answer from the target; a two-phase protocol consistently catching errors worth the cost; provider cache/turn economics changing materially; or a new reviewer model with markedly different anchoring behaviour.

Before changing the skill, ask: is this removing Problem Why, or only prior-opinion influence? Is the proposal the target, or a verdict about it? What independent signal does another model call add? Is agreement independent or shared framing? Can the disagreement be localized to one fact? Does the added complexity earn its cost in observed runs?

## References

- Runtime workflow: [`peer-review.md`](peer-review.md)
- GPT Dive implementation, provider and cache evidence: `~/gpt-dive/docs/pydantic/peer-review.md`
- Council architecture and history: `~/gpt-dive/docs/conduit/CONTEXT.md`, `~/gpt-dive/docs/conduit/room/history.md`