---
name: Multi Day Agent Resume Brief Planner
description: "Writes the resume brief that lets an agent restart a multi day task cold: state, decisions, blockers, and next exact step. Trigger with /multi-day-agent-resume-brief-planner, or in plain words such as use Multi Day Agent Resume Brief Planner for this. Help trigger: /multi-day-agent-resume-brief-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Multi Day Agent Resume Brief Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Writes the resume brief that lets an agent restart a multi day task cold: state, decisions, blockers, and next exact step.

## How to trigger this skill

**Command style**

- `/multi-day-agent-resume-brief-planner`
- `/multi-day-agent-resume-brief-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Multi Day Agent Resume Brief Planner for this"
- "Writes the resume brief that lets an agent restart a multi day task cold: state, decisions, blockers, and next exact step."
- "Run /multi-day-agent-resume-brief-planner on my details"

**Help style** - hear what this skill does without running it:

- `/multi-day-agent-resume-brief-planner help`
- "What does /multi-day-agent-resume-brief-planner do?"
- "What does this skill do?"
- "Explain the Multi Day Agent Resume Brief Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. task goal
2. progress so far
3. open blockers

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the goal and definition of done in two lines.
2. List decisions already made so they are not relitigated.
3. List blockers with owners and dates.
4. End with the single next exact step.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MULTI DAY AGENT RESUME BRIEF PLANNER RESULT
Goal and done: <...>
Decisions locked: <...>
Blockers: <...>
Next exact step: <...>
```

## Honesty rules

- Never write a resume brief from memory alone when records exist; check them.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Migration task, half done, waiting on access approval.

Output:

```
MULTI DAY AGENT RESUME BRIEF PLANNER RESULT
Goal and done: Goal and done criteria stated plainly.
Decisions locked: Three architecture decisions locked and listed.
Blockers: Access approval blocker with owner named.
Next exact step: Next step: verify access, then run step four.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
