---
name: Reading Queue To Action Note Planner
description: "Turns a reading queue into action notes: each saved article gets a why, a takeaway, and one applied action or removal. Trigger with /reading-queue-to-action-note-planner, or in plain words such as use Reading Queue To Action Note Planner for this. Help trigger: /reading-queue-to-action-note-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Reading Queue To Action Note Planner

Author: Aryanmouli Cherupalli

Theme: Personal Productivity and Second Brain Systems

Turns a reading queue into action notes: each saved article gets a why, a takeaway, and one applied action or removal.

## How to trigger this skill

**Command style**

- `/reading-queue-to-action-note-planner`
- `/reading-queue-to-action-note-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Reading Queue To Action Note Planner for this"
- "Turns a reading queue into action notes: each saved article gets a why, a takeaway, and one applied action or removal."
- "Run /reading-queue-to-action-note-planner on my details"

**Help style** - hear what this skill does without running it:

- `/reading-queue-to-action-note-planner help`
- "What does /reading-queue-to-action-note-planner do?"
- "What does this skill do?"
- "Explain the Reading Queue To Action Note Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. saved articles list
2. current goals
3. time for reading this week

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Attach a why to each saved item or remove it.
2. Read in goal relevance order, not save order.
3. Write one takeaway and one action per finished piece.
4. Delete items saved over ninety days unread.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
READING QUEUE TO ACTION NOTE PLANNER RESULT
Queue with whys: <...>
Reading order: <...>
Takeaways and actions: <...>
Deletions: <...>
```

## Honesty rules

- Never count saving an article as learning from it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Thirty saved articles, goal is better writing.

Output:

```
READING QUEUE TO ACTION NOTE PLANNER RESULT
Queue with whys: Twenty keep a clear why, ten removed.
Reading order: Writing pieces first this week.
Takeaways and actions: Each finished piece yields one applied action.
Deletions: Ninety day unread items deleted.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
