# Council Evolution

> Causal history of Conduit Room (originally Council). Preserves why the protocol exists.

## 1. Origin — Manual USER / SOL / OPUS Council

Before the product existed, the user manually relayed arguments between Web SOL and an independent OPUS reviewer, adding real-world constraints and choosing who spoke next. Both AIs could see each other's reasoning and still disagree materially, showing that the valuable property was **independent judgment under human steering**—the pain was copy/paste relay.

## 2. Missing Why Changes Reviews

An early design review challenged `code_mode` background execution because the packet described the candidate architecture without the causal constraints (Web SOL economics, missing native MCP Tasks in ChatGPT Web, existing runtime infrastructure, observed transport timeouts). Once those constraints were supplied, the reviewer updated its verdict.

> **A decision without its Why is incomplete context.**

## 3. Automate Transport, Not Judgment

```text
USER = moderator / domain owner
SOL  = primary engineer (ChatGPT Web)
OPUS = independent peer (local Pydantic AI)
```

Automate message relay without turning SOL and OPUS into an autonomous loop; the user decides turn order, constraints, and when evidence suffices.

## 4. Asymmetric Web SOL Bridge

Because real SOL lives in ChatGPT Web, the bridge is input-only on the browser side:

```text
Input : local Room -> Playwright/CDP -> existing ChatGPT Web SOL
Output: Web SOL -> MCP code_mode -> council_emit -> Git commit
```

Playwright never scrapes assistant output or clicks Copy; a persistent CDP connection avoids repeated browser approval prompts.

## 5. Judgment Independence over Private Lanes

An intermediate private-lane design hid SOL and OPUS from each other, adding routing and selective-visibility complexity. Switching to **one chronological transcript** separated **Context Independence** (hiding prior discussion) from **Judgment Independence** (seeing shared reasoning without deferring to it).

## 6. Preserve Reasoning Lineage

Room records constraints, disagreements, rejected alternatives, and evidence shifts rather than summarizing transcripts away, avoiding premature compression that strips causal context.

## 7. Git-Backed Room and Cursors

```text
room/
├── init.md
├── chat.md                  # append-only (# USER / # SOL / # OPUS blocks)
└── .git/refs/council/context/{sol,opus}
```

One speaking event is one Git commit. Explicit cursor refs record synchronization points separately from the last visible speaker block so failed deliveries do not advance context.

## 8. Logical Context vs Physical Transport

Logical context is `init.md` plus full chronological `chat.md`. Physically, Git identifies the unread suffix (`chat.md` pure append text, not `git diff` patch syntax), and cursors advance only after a participant response commits.
