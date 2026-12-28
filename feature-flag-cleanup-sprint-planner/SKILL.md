---
name: Feature Flag Cleanup Sprint Planner
description: "Plans a feature flag cleanup sprint: stale flags, owner checks, and safe removal order without breaking running experiments. Trigger with /feature-flag-cleanup-sprint-planner, or in plain words such as use Feature Flag Cleanup Sprint Planner for this. Help trigger: /feature-flag-cleanup-sprint-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Feature Flag Cleanup Sprint Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Plans a feature flag cleanup sprint: stale flags, owner checks, and safe removal order without breaking running experiments.

## How to trigger this skill

**Command style**

- `/feature-flag-cleanup-sprint-planner`
- `/feature-flag-cleanup-sprint-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Feature Flag Cleanup Sprint Planner for this"
- "Plans a feature flag cleanup sprint: stale flags, owner checks, and safe removal order without breaking running experiments."
- "Run /feature-flag-cleanup-sprint-planner on my details"

**Help style** - hear what this skill does without running it:

- `/feature-flag-cleanup-sprint-planner help`
- "What does /feature-flag-cleanup-sprint-planner do?"
- "What does this skill do?"
- "Explain the Feature Flag Cleanup Sprint Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. flag list with ages
2. owners and experiment status
3. recent flag usage

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Flag flags untouched beyond the team threshold.
2. Confirm with owners which are safe to remove.
3. Remove code paths in small reviewed batches.
4. Keep flags tied to live experiments untouched.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FEATURE FLAG CLEANUP SPRINT PLANNER RESULT
Stale flags: <...>
Owner confirmations: <...>
Removal batches: <...>
Protected flags: <...>
```

## Honesty rules

- Never remove a flag still controlling a live experiment or kill switch.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Forty flags, twelve untouched for six months.

Output:

```
FEATURE FLAG CLEANUP SPRINT PLANNER RESULT
Stale flags: Twelve stale flags identified.
Owner confirmations: Owners confirm nine removable, three kept.
Removal batches: Three batches of three removals planned.
Protected flags: Kill switch flags protected and listed.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
