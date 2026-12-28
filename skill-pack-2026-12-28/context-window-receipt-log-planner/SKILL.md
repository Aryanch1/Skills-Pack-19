---
name: Context Window Receipt Log Planner
description: "Logs what actually entered an agent context window for a task so later debugging can see what the agent knew and when. Trigger with /context-window-receipt-log-planner, or in plain words such as use Context Window Receipt Log Planner for this. Help trigger: /context-window-receipt-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Context Window Receipt Log Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Logs what actually entered an agent context window for a task so later debugging can see what the agent knew and when.

## How to trigger this skill

**Command style**

- `/context-window-receipt-log-planner`
- `/context-window-receipt-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Window Receipt Log Planner for this"
- "Logs what actually entered an agent context window for a task so later debugging can see what the agent knew and when."
- "Run /context-window-receipt-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/context-window-receipt-log-planner help`
- "What does /context-window-receipt-log-planner do?"
- "What does this skill do?"
- "Explain the Context Window Receipt Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task description
2. sources loaded
3. instructions given

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record each source with size and load order.
2. Note what was truncated or left out.
3. Record instruction versions used.
4. Attach the receipt to the task result for audit.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT WINDOW RECEIPT LOG PLANNER RESULT
Loaded sources: <...>
Truncations: <...>
Instruction versions: <...>
Audit note: <...>
```

## Honesty rules

- Never log secrets or private data into a context receipt; redact and note redaction.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Research task, five sources, one long document truncated.

Output:

```
CONTEXT WINDOW RECEIPT LOG PLANNER RESULT
Loaded sources: Five sources logged in load order with sizes.
Truncations: Long document truncated at sixty percent, noted.
Instruction versions: Instruction version recorded.
Audit note: Receipt attached; no secrets present.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
