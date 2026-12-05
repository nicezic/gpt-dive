
# Peer Review ADR

## Purpose

This document preserves **why** `/peer-review` uses evidence-rich independent judgment rather than either extreme:

1. starving the reviewer of causal context in the name of independence; or
2. giving the reviewer the entire prior AI discussion before it has formed its own judgment.

It is not the runtime procedure. Runtime guidance lives in [`peer-review.md`](peer-review.md). This ADR exists so future SOL/AI sessions can inspect the reasoning, external evidence, trade-offs, and change triggers before simplifying or redesigning the skill.

Because `/peer-review` is still **DRAFT**, these decisions are provisional. Real usage evidence outranks this document when repeated behavior shows a better rule.

## Core decision

> **Maximize ground truth; minimize prior-opinion exposure before independent judgment.**

The review packet is divided into:

```text
Ground Truth / Problem Why
        +
Review Target
        ↓
Independent Review
        ↓
optional: reveal Prior Opinion / Position Why
        ↓
localized challenge around the real crux
```

The key distinction is not "large context vs small context." It is **evidence context vs influence context**.

A large packet can remain relatively independent when it consists of source, tests, runtime facts, user constraints, and causal background. A small packet can anchor heavily when it begins with another model's verdict and rationale.

## Why this changed

The earlier draft defaulted to **shared-context peer review**: give the peer SOL's current position and the Why that produced it. That rule came from a real Council lesson: incomplete causal context can make a strong reviewer reason correctly about the wrong problem.

That lesson remains valid, but it bundled two different kinds of context:

```text
Problem Why
= why the problem exists and what reality constrains it

Position Why
= why SOL / another reviewer prefers one answer
```

The revised design preserves Problem Why aggressively while delaying avoidable prior-opinion framing. This tries to keep both benefits:

- enough context to review the **right problem**;
- enough judgment separation to produce a genuinely useful **second opinion**.

## Council is intentionally different

Do not copy this boundary blindly into Council.

Council is a human-steered shared deliberation room. Its value includes participants seeing arguments, challenging them, changing position, and preserving disagreement over time. There, **Judgment Independence** is more important than information isolation.

`/peer-review` has a different job: obtain a focused independent judgment path before optional discussion. Its first-turn opinion boundary therefore earns more protection.

```text
Council       -> shared-context deliberation
/peer-review  -> evidence-rich independent review
Fresh solver  -> evidence-rich solve with current solution hidden
```

## Research basis

These references are evidence for design choices, not universal laws. Several are recent arXiv preprints and task-specific; they should inform the workflow without being treated as settled scientific consensus.

### 1. OpenAI SWE-Bench Pro audit — independent judgment before supporting analysis

Source: OpenAI, **Separating signal from noise in coding evaluations**, 2026-07-08.

<https://openai.com/index/separating-signal-from-noise-coding-evaluations/>

In OpenAI's human annotation campaign, experienced software engineers first formed an independent judgment from the visible problem statement, tests, and ground-truth reference solution. Only afterward did they use the pipeline analysis or transcript as supporting context.

**Supports:**
- phase ordering: original evidence + review target before prior analysis;
- "independent" does not mean evidence-starved;
- a reviewer may see the actual solution/artifact while still being shielded from another evaluator's verdict.

**Does not imply:**
- every peer review needs two paid model calls;
- all prior context is harmful;
- a proposal itself must be hidden during ordinary review.

This is the strongest practical precedent for the default `Ground Truth + Review Target`, `Prior Opinion later` distinction.

### 2. Diverse Evidence, Better Forecasts — identical evidence can create correlated errors

Source: Li et al., **Diverse Evidence, Better Forecasts: Multi-Agent Deliberation Under Information Asymmetry**, arXiv:2607.01661, 2026-07-02.

<https://arxiv.org/abs/2607.01661>

The paper reports that when agents receive identical evidence, deliberation can collapse toward herding; partitioning evidence into shared public and disjoint private subsets reduced inter-agent error correlation and improved forecasting performance in their benchmark.

**Supports:**
- multiple agents are not automatically independent merely because they are separate model calls;
- diversity of evidence/observation can matter as much as number of agents;
- research Councils may benefit from complementary evidence lanes before deliberation.

**Does not imply:**
- hide material facts from a reviewer arbitrarily;
- evidence partition is always appropriate for code/design review;
- the default peer review should intentionally give each reviewer incomplete ground truth.

For `/peer-review`, the useful lesson is to avoid mistaking duplicated context for independent evidence, not to starve the reviewer.

### 3. The Consistency Illusion — answer consensus is not reasoning alignment

Source: Wang & Yang, **The Consistency Illusion: How Multi-Agent Debate Hides Reasoning Misalignment**, arXiv:2606.08457, 2026-06-07.

<https://arxiv.org/abs/2606.08457>

The study finds cases where debate reduced visible contradiction while reasoning became less semantically aligned. Its proposed Grounded Debate Protocol asks agents to commit to named facts and explicit stances on claims.

**Supports:**
- consensus is not a completion criterion;
- Preserve Why remains valuable;
- material claims should stay connected to facts/evidence rather than becoming "everyone agreed" lore.

**Does not imply:**
- reasoning similarity itself is always desirable;
- the medical QA results transfer quantitatively to software architecture review.

### 4. Localized Multi-Agent Debate — debate the divergence, not the whole transcript

Source: Gao et al., **Where Reasoning Diverges: Localized Multi-Agent Debate**, arXiv:2608.01463, 2026-08-02.

<https://arxiv.org/abs/2608.01463>

LMAD locates the earliest conflict between reasoning traces and restricts debate to the corresponding local segments rather than repeatedly exchanging complete traces. Across the reported benchmarks/backbones, it outperformed conventional debate baselines.

**Supports:**
- after independent judgments, locate the smallest consequential disagreement;
- second-turn review should target the **crux**, not replay the whole Council history;
- avoid transcript flooding merely because more context is available.

**Does not imply:**
- Council should literally implement LMAD's typed-node algorithm;
- every architectural disagreement has a single linear "earliest conflict."

### 5. Emergence of Biased Consensus — interaction can amplify collective bias

Source: Okawa, **Emergence of Biased Consensus in Multi-Agent LLM Debates**, arXiv:2608.02827, 2026-08-03.

<https://arxiv.org/abs/2608.02827>

The paper models and experimentally observes collective biased norms emerging through multi-agent interaction, and reports that agent heterogeneity can suppress that emergence under its tested conditions.

**Supports:**
- shared discussion can create correlated social pressure rather than independent evidence;
- model/agent heterogeneity is useful when a genuinely different judgment path matters;
- do not treat agreement after interaction as equivalent to independent confirmation.

**Does not imply:**
- heterogeneous models are automatically more correct;
- Council's shared room is a bad architecture for collaborative refinement.

### 6. When Truth Is Distributed — false evidence can propagate after its source disappears

Source: Yan et al., **When Truth Is Distributed: Misinformation Derails Collective Fact Recovery in LLM-Based Multi-Agent Systems**, arXiv:2608.03421, 2026-08-04.

<https://arxiv.org/abs/2608.03421>

In controlled multi-agent fact-recovery tasks, false testimony from a key evidence holder was adopted by other agents and could persist after the original deceptive agent left the interaction.

**Supports:**
- preserve evidence provenance, not just downstream agreement;
- verify material project claims against original source/runtime evidence before adoption;
- repeated retelling by agents must not turn an unsupported claim into local "truth."

**Does not imply:**
- ordinary peer reviewers should be treated as adversarial deceivers;
- all shared facts require elaborate provenance machinery.

## Design consequences

### A. Default packet = Ground Truth + Review Target

The reviewer should receive enough to understand the actual causal problem and inspect the thing being judged.

This includes relevant source/tests/runtime evidence even when the packet becomes large.

It normally excludes prior reviewer votes, "we already think X is correct" framing, or a Council transcript whose main value is persuasion rather than ground truth.

### B. Review Target is not Prior Opinion

A plan, design, diff, or proposal can itself embody a position. If that artifact is what the user wants reviewed, hiding it defeats the task.

The opinion boundary applies primarily to **meta-judgment around the target**, not the target itself.

### C. Independent Solver is a separate lens

If the goal is to generate an alternative solution without anchoring, then hide the current solution and provide the problem/evidence only.

This is stronger isolation than normal peer review and should be chosen deliberately.

### D. Preserve Why, but distinguish its source

Problem Why should be preserved in the first packet.

Position Why is valuable historical context, but external advocacy can wait until after an independent judgment unless it is intrinsic to the review target.

### E. Consensus is evidence only when its independence is understood

Two agents agreeing after sharing the same framing is not equivalent to two independent measurements.

Record why they agree, what evidence each used, and whether one simply adopted the other's premise.

### F. Optional second turn should be localized

If a second peer turn is purchased, reveal the prior reasoning needed to test the actual disagreement and ask:

- What changed?
- What did not change?
- Which evidence caused the update?
- What is the strongest remaining disagreement?
- What single fact/assumption would resolve it?

Do not resend an entire transcript by default.

## Economics interaction

Current Kunavo Opus 5 evidence shows that useful repeated-prefix cache reuse is real, but it is an **optimization rather than an architectural pillar**. A 2026-08-17 real review run reported `WRITE 3,053 / READ 6,106` cache tokens across three provider requests. Extra model/tool turns still consume premium output/reasoning/tool tokens even when some input is cached.

This economic fact does **not** justify front-loading every prior opinion. The workflow optimizes separately for:

```text
within one review turn:
  enough factual evidence for decision completeness

across review turns:
  use stable-prefix reuse when practical, but avoid extra calls unless they improve the decision

judgment independence:
  avoid unnecessary prior-opinion framing before the first judgment
```

Do not distort packet structure merely to chase cache TTL. Provider/cache measurements can change without changing the independence principle.

Provider measurements and implementation details remain in `~/gpt-dive/docs/pydantic/peer-review.md` and current provider Wiki pages.

## Rejected extremes

### Context starvation

Rejected because a strong reviewer can reason correctly about the wrong problem when causal context, actual constraints, or original evidence are missing.

### Full prior-discussion dump by default

Rejected because it needlessly increases anchoring/herding risk, makes independent confirmation harder to interpret, and can propagate unsupported claims through repetition.

### Force disagreement

Rejected because independence is not contrarianism. A reviewer is allowed to agree when its own reasoning and evidence support the same answer.

### Force consensus

Rejected because agreement is not a reliability guarantee and can erase useful minority reasoning.

### Always run two phases

Rejected because premium provider turns are currently expensive and a good independent first review is often enough. Phase B is optional and decision-driven.

## Change triggers

Revisit this ADR when repeated real `/peer-review` runs show one of these:

- reviewers frequently misjudge because withheld prior reasoning contained necessary problem facts;
- reviewers simply reconstruct SOL's answer from the target and the opinion boundary adds no useful independence;
- a two-phase protocol consistently catches important errors worth the extra provider cost;
- provider cache/turn economics change materially;
- a new reviewer model is empirically resistant/sensitive to anchoring in a way that changes the best packet shape;
- research or local experiments show evidence partitioning / structured disagreement provides reliable gains for the user's actual tasks.

Prefer local measured behavior over copying a research protocol designed for a different benchmark.

## Review questions for future AI

Before changing the skill, ask:

1. Are you removing **Problem Why**, or only reducing prior-opinion influence?
2. Is the proposed solution the Review Target, or merely another agent's verdict about the target?
3. What independent signal does another model call actually add?
4. Are multiple agents agreeing because of independent evidence or shared framing?
5. Can the disagreement be localized to one fact/assumption instead of replaying the whole debate?
6. Does the additional complexity earn its cost in observed `/peer-review` runs?

## Local experience and supporting evidence

This section is part of the decision record, not disposable test history. The current workflow looks simple partly because earlier failures identified complexity and model turns that could be removed. Preserve the causal lesson of these incidents when simplifying the skill.

- Runtime skill: [`peer-review.md`](peer-review.md)
- GPT Dive implementation + current provider evidence: `~/gpt-dive/docs/pydantic/peer-review.md`
- Council current architecture: `~/gpt-dive/docs/council/README.md`
- Council causal history: `~/gpt-dive/docs/council/history.md`

### 2026-08-17 — Causal context is not optional

Earlier Council work established a recurring failure mode: a strong model can reason correctly about the **wrong problem** when it sees the artifact but not the causal history, real constraints, runtime facts, or why those constraints exist.

This is why `/peer-review` never equates independence with context starvation. The later **Problem Why vs Position Why** distinction came from preserving this lesson while avoiding unnecessary exposure to another agent's verdict.

### 2026-08-17 — Successful retrieval did not guarantee grounded judgment

A Sonnet 5 experiment supplied eight Pydantic/Orchestra/provider documents. The model efficiently grouped the known evidence in one Code Mode turn:

```text
provider requests   2
outer run_code       1
nested read_file     8
```

The retrieval worked, but the review still produced unsupported project claims.

**Lesson:** successful file/tool access is not proof of grounded reasoning. Material claims still need original evidence, and the response to a grounding failure should not be a giant behavioral prompt. Improve packet quality, provenance, and verification first.

### 2026-08-17 — Evidence read by the host was not necessarily evidence received by the reviewer

The first large Opus 5 packet test read 24 selected documents, but the `asyncio.gather(...)` result was assigned without leaving `docs` as the final Code Mode expression. Harness therefore returned `{}` even though the files had actually been read.

The reviewer then filled the missing evidence with unsupported implementation claims.

This exposed an important boundary:

```text
host accessed evidence
!=
reviewer received evidence
```

After the missing final expression was fixed, the same review shape loaded 24 selected Wiki/GPT Dive documents (about 150 KB on disk) in one evidence round:

```text
provider requests      2
input tokens       55,013
output tokens       4,034
additional retrieval       0
```

The review then referenced the actual implementation/provider/Council evidence without another retrieval turn. This incident originally justified explicit evidence-return checks; the later `peer_packet.md` transport removes the failure class entirely by sending the complete packet in the first provider request.

### 2026-08-17 — First Opus 5 self-review acceptance

The revised DRAFT was reviewed by Opus 5 using the skill's own Independent Review shape. The Review Target was `peer-review.md` + `peer-review-adr.md`; Council core documents were supplied as supporting local evidence, while selected external research was summarized by SOL with references to reduce premium-model input cost.

Observed usage:

```text
provider requests   2
input tokens        24,779
output tokens        3,244
cache read tokens      149
cache write tokens   3,956
```

Opus judged the DRAFT ready for real trial use and recommended **no immediate policy expansion**. The only material watch item was raw Council-history inclusion: Council transcripts mix Problem Why with Position Why, so repeatedly observed anchoring would justify extracting problem facts into the packet instead of loading the raw transcript. This remains **Observe**, not a new rule.

### 2026-08-17 — Cache behavior proved provider-specific

AIAPIFLOW repeated-prefix probes recreated a useful prefix instead of turning it into a useful cache read. A Kunavo control test produced the expected `WRITE -> READ -> READ` behavior, showing that cache behavior was provider-specific rather than a universal Pydantic/Anthropic assumption.

A later AI News Radar peer-review round used Kunavo Opus 5 with token-saving instructions and a stable-prefix cache breakpoint:

```text
provider requests   3
input tokens        39,892
output tokens        7,643
cache write tokens   3,053
cache read tokens    6,106
wall time            ~128 s
finish               end_turn
truncated            false
```

This is direct local evidence that cached multi-turn peer review can work on the current route. It does **not** justify making cache TTL a central workflow concern. Cache is measurable provider economics; decision quality and user-controlled spend remain primary.

### 2026-08-17 — Paid provider failure must stop before retry

An earlier premium call failed and was followed by an unverified retry with a larger output budget. The retry consumed paid tokens and still produced a roughly 7k-token truncated response.

**Lesson:** provider failure is a STOP condition. Verify the route and failure first, show the user the verified state, and require explicit approval before another paid request. Do not turn provider uncertainty into paid probing.

### 2026-08-21 — Peer-owned output persistence failed in a live Haiku test

The first live Kunavo Haiku (`claude-haiku-4-5`) test asked the reviewer to write `peer_answer.md` with its own tool and then return `completed`.

Observed:

```text
provider requests   3
input tokens        9,197
output tokens         732
model final          completed
peer_answer.md       missing
```

The model reported completion even though the required artifact did not exist.

**Lesson:** review judgment and workflow persistence are separate responsibilities. The peer should return review text; the host should persist it locally.

After moving persistence to the host, the same route became both simpler and cheaper:

```text
Round 1
provider requests   1
input tokens        2,584
output tokens         177
result               correctly rejected price + qty when price * qty was required

Round 2 after answer -> packet rollover
provider requests   1
input tokens        2,845
output tokens         191
result               correctly updated judgment after requirement changed to price + qty
```

This directly produced the normal `peer_packet.md -> peer final text -> host-local peer_answer.md` path.

### 2026-08-21 — Inspection output was not safe packet transport

During a blank-session simplification pass, the canonical sample was changed from a raw local `cat` to GPT Dive `read_file()`. A lifecycle test showed that `read_file()` returns inspection-oriented text containing a file header, hash, and line numbers. Reusing that text as packet content caused those wrappers to accumulate inside `peer_packet.md`.

**Lesson:** a tool that is good for AI inspection is not necessarily a lossless transport. Use exact raw file contents for the peer packet; keep `read_file()` for inspection.

This is why the current sample deliberately uses a raw local read even though `read_file()` exists.

### 2026-08-21 — Reviewer output budget moved to model metadata

Peer review previously exposed caller-selected output-token budgets. Investigation showed two independent limiting layers:

```text
Pydantic UsageLimits(output_tokens_limit=...)
Anthropic-compatible provider request max_tokens
```

Removing only the Pydantic usage budget was insufficient because the Anthropic adapter also defaults the provider request to `max_tokens=4096` when no explicit value is supplied. The peer route therefore stopped accepting an arbitrary caller output limit. The selected model's output capability is now model metadata and feeds both layers.

**Lesson:** model capability belongs with the model, not in individual peer-review call sites. If a selected peer model lacks verified output-limit metadata, fail instead of inventing a fallback value.
