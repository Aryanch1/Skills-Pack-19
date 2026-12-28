---
name: Short Form Batch Shoot Day Planner
description: "Plans one batch shoot day for a week of short videos: shot order, outfit and set changes, and energy breaks so filming finishes in one session. Trigger with /short-form-batch-shoot-day-planner, or in plain words such as use Short Form Batch Shoot Day Planner for this. Help trigger: /short-form-batch-shoot-day-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Short Form Batch Shoot Day Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Short Form Production Systems

Plans one batch shoot day for a week of short videos: shot order, outfit and set changes, and energy breaks so filming finishes in one session.

## How to trigger this skill

**Command style**

- `/short-form-batch-shoot-day-planner`
- `/short-form-batch-shoot-day-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Short Form Batch Shoot Day Planner for this"
- "Plans one batch shoot day for a week of short videos: shot order, outfit and set changes, and energy breaks so filming finishes in one session."
- "Run /short-form-batch-shoot-day-planner on my details"

**Help style** - hear what this skill does without running it:

- `/short-form-batch-shoot-day-planner help`
- "What does /short-form-batch-shoot-day-planner do?"
- "What does this skill do?"
- "Explain the Short Form Batch Shoot Day Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of video scripts or hooks
2. available filming hours
3. location and props on hand

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group scripts by set, outfit, and lighting so changes happen once.
2. Order shots from highest energy delivery to calmest.
3. Insert breaks and a buffer block for retakes.
4. Mark any script missing props or facts as not shootable today.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHORT FORM BATCH SHOOT DAY PLANNER RESULT
Shoot order: <...>
Change blocks: <...>
Breaks and buffer: <...>
Not ready list: <...>
```

## Honesty rules

- Never mark a script shootable when its claims or props are unverified.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Seven hooks, three hours, kitchen set, two outfits.

Output:

```
SHORT FORM BATCH SHOOT DAY PLANNER RESULT
Shoot order: Hooks 1, 3, 5 in outfit A, then 2, 4, 6, 7 in outfit B.
Change blocks: One outfit and lighting change at the midpoint.
Breaks and buffer: Ten minute break hourly, twenty minute retake buffer at end.
Not ready list: Hook 7 needs a prop not on hand; film it last or swap it.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
