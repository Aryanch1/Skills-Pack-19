---
name: Agent Memory Update Receipt Planner
description: "Produces a receipt whenever agent memory changes: what changed, old value, new value, source, and how to undo. Trigger with /agent-memory-update-receipt-planner, or in plain words such as use Agent Memory Update Receipt Planner for this. Help trigger: /agent-memory-update-receipt-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Memory Update Receipt Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Produces a receipt whenever agent memory changes: what changed, old value, new value, source, and how to undo.

## How to trigger this skill

**Command style**

- `/agent-memory-update-receipt-planner`
- `/agent-memory-update-receipt-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Update Receipt Planner for this"
- "Produces a receipt whenever agent memory changes: what changed, old value, new value, source, and how to undo."
- "Run /agent-memory-update-receipt-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-update-receipt-planner help`
- "What does /agent-memory-update-receipt-planner do?"
- "What does this skill do?"
- "Explain the Agent Memory Update Receipt Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. memory change made
2. source of the change
3. previous value

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record old and new values side by side.
2. Name the source and confidence of the new value.
3. Provide an undo instruction.
4. Batch small changes into a daily receipt.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY UPDATE RECEIPT PLANNER RESULT
Change record: <...>
Source and confidence: <...>
Undo step: <...>
Batching rule: <...>
```

## Honesty rules

- Never overwrite a user stated fact with an inference without a receipt and flag.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Address updated from a form the user submitted.

Output:

```
AGENT MEMORY UPDATE RECEIPT PLANNER RESULT
Change record: Old and new address shown side by side.
Source and confidence: Source: user submitted form, high confidence.
Undo step: Undo restores previous address in one step.
Batching rule: Receipt sent immediately for identity facts.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
