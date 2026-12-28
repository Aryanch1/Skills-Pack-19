---
name: Conversation Summary Drift Check Planner
description: "Checks a conversation summary against the original thread for drift: dropped constraints, softened decisions, invented details. Trigger with /conversation-summary-drift-check-planner, or in plain words such as use Conversation Summary Drift Check Planner for this. Help trigger: /conversation-summary-drift-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Conversation Summary Drift Check Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Checks a conversation summary against the original thread for drift: dropped constraints, softened decisions, invented details.

## How to trigger this skill

**Command style**

- `/conversation-summary-drift-check-planner`
- `/conversation-summary-drift-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Conversation Summary Drift Check Planner for this"
- "Checks a conversation summary against the original thread for drift: dropped constraints, softened decisions, invented details."
- "Run /conversation-summary-drift-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/conversation-summary-drift-check-planner help`
- "What does /conversation-summary-drift-check-planner do?"
- "What does this skill do?"
- "Explain the Conversation Summary Drift Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. original conversation or key excerpts
2. the summary
3. decisions that must survive

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract hard constraints and decisions from the original.
2. Compare each against the summary line by line.
3. Flag softened, dropped, or invented items.
4. Rewrite only the flagged lines.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONVERSATION SUMMARY DRIFT CHECK PLANNER RESULT
Constraint list: <...>
Drift flags: <...>
Invented items: <...>
Corrected lines: <...>
```

## Honesty rules

- Never approve a summary that drops a deadline, budget, or refusal.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Thread set a budget cap and deadline; summary mentions neither.

Output:

```
CONVERSATION SUMMARY DRIFT CHECK PLANNER RESULT
Constraint list: Budget cap and deadline extracted as hard constraints.
Drift flags: Both dropped in summary; flagged as critical drift.
Invented items: No invented items found.
Corrected lines: Two lines rewritten restoring cap and deadline.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
