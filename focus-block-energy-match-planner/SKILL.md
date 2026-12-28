---
name: Focus Block Energy Match Planner
description: "Matches focus blocks to energy patterns: deep work in peak hours, admin in troughs, with a weekly template that respects real life. Trigger with /focus-block-energy-match-planner, or in plain words such as use Focus Block Energy Match Planner for this. Help trigger: /focus-block-energy-match-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Focus Block Energy Match Planner

Author: Aryanmouli Cherupalli

Theme: Personal Productivity and Second Brain Systems

Matches focus blocks to energy patterns: deep work in peak hours, admin in troughs, with a weekly template that respects real life.

## How to trigger this skill

**Command style**

- `/focus-block-energy-match-planner`
- `/focus-block-energy-match-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Focus Block Energy Match Planner for this"
- "Matches focus blocks to energy patterns: deep work in peak hours, admin in troughs, with a weekly template that respects real life."
- "Run /focus-block-energy-match-planner on my details"

**Help style** - hear what this skill does without running it:

- `/focus-block-energy-match-planner help`
- "What does /focus-block-energy-match-planner do?"
- "What does this skill do?"
- "Explain the Focus Block Energy Match Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. typical energy by time of day
2. task types this week
3. fixed commitments

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map peak, medium, and low energy windows.
2. Assign deep work only to peak windows.
3. Batch admin into low energy troughs.
4. Protect one peak block from meetings.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FOCUS BLOCK ENERGY MATCH PLANNER RESULT
Energy map: <...>
Deep work placement: <...>
Admin batches: <...>
Protected block: <...>
```

## Honesty rules

- Never schedule deep work in a known daily trough and blame willpower.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Peak mornings, trough after lunch, admin heavy week.

Output:

```
FOCUS BLOCK ENERGY MATCH PLANNER RESULT
Energy map: Peak nine to eleven, trough one to three.
Deep work placement: Deep work placed mornings only.
Admin batches: Admin batched into afternoons.
Protected block: Tuesday peak block meeting free.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
