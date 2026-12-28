---
name: Agent Memory Staleness Sweep Planner
description: "Sweeps an agent memory store for stale facts: old dates, superseded preferences, and expired commitments, with a review list. Trigger with /agent-memory-staleness-sweep-planner, or in plain words such as use Agent Memory Staleness Sweep Planner for this. Help trigger: /agent-memory-staleness-sweep-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Memory Staleness Sweep Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Sweeps an agent memory store for stale facts: old dates, superseded preferences, and expired commitments, with a review list.

## How to trigger this skill

**Command style**

- `/agent-memory-staleness-sweep-planner`
- `/agent-memory-staleness-sweep-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Staleness Sweep Planner for this"
- "Sweeps an agent memory store for stale facts: old dates, superseded preferences, and expired commitments, with a review list."
- "Run /agent-memory-staleness-sweep-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-staleness-sweep-planner help`
- "What does /agent-memory-staleness-sweep-planner do?"
- "What does this skill do?"
- "Explain the Agent Memory Staleness Sweep Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. memory entries or summary
2. current date
3. what changed recently

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Flag entries with dates that have passed.
2. Flag preferences contradicted by newer entries.
3. Group flags into delete, update, or confirm.
4. Never auto delete; produce a human review list.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY STALENESS SWEEP PLANNER RESULT
Stale entries: <...>
Contradictions: <...>
Review groups: <...>
Next sweep date: <...>
```

## Honesty rules

- Never delete memory silently; every removal needs human confirmation.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Memory notes include an old address, a past deadline, a changed preference.

Output:

```
AGENT MEMORY STALENESS SWEEP PLANNER RESULT
Stale entries: Past deadline flagged stale.
Contradictions: Old address contradicted by newer entry.
Review groups: One delete, one update, one confirm.
Next sweep date: Sweep again in thirty days.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
