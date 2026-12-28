---
name: Second Brain Inbox Zero Triage Planner
description: "Triages a second brain capture inbox to zero: each note becomes a task, a reference, a project seed, or trash, with no limbo pile. Trigger with /second-brain-inbox-zero-triage-planner, or in plain words such as use Second Brain Inbox Zero Triage Planner for this. Help trigger: /second-brain-inbox-zero-triage-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Second Brain Inbox Zero Triage Planner

Author: Aryanmouli Cherupalli

Theme: Personal Productivity and Second Brain Systems

Triages a second brain capture inbox to zero: each note becomes a task, a reference, a project seed, or trash, with no limbo pile.

## How to trigger this skill

**Command style**

- `/second-brain-inbox-zero-triage-planner`
- `/second-brain-inbox-zero-triage-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Second Brain Inbox Zero Triage Planner for this"
- "Triages a second brain capture inbox to zero: each note becomes a task, a reference, a project seed, or trash, with no limbo pile."
- "Run /second-brain-inbox-zero-triage-planner on my details"

**Help style** - hear what this skill does without running it:

- `/second-brain-inbox-zero-triage-planner help`
- "What does /second-brain-inbox-zero-triage-planner do?"
- "What does this skill do?"
- "Explain the Second Brain Inbox Zero Triage Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. captured notes list
2. active projects
3. reference categories

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort captures into task, reference, project seed, or trash.
2. Give every task a next action and date or drop it.
3. File references where future search will find them.
4. Empty the inbox fully; schedule the next triage.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SECOND BRAIN INBOX ZERO TRIAGE PLANNER RESULT
Sorted captures: <...>
Tasks with next actions: <...>
Filed references: <...>
Next triage: <...>
```

## Honesty rules

- Never keep a maybe pile; undecided notes get a decision date or deletion.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Forty captured notes, three active projects.

Output:

```
SECOND BRAIN INBOX ZERO TRIAGE PLANNER RESULT
Sorted captures: Twelve tasks, eighteen references, four seeds, six trash.
Tasks with next actions: Every task has a next action and date.
Filed references: References filed under existing categories.
Next triage: Inbox zero; triage again Friday.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
