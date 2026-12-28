---
name: Dependency License Change Watch Planner
description: "Watches dependency license changes across versions so a routine upgrade does not quietly change legal obligations. Trigger with /dependency-license-change-watch-planner, or in plain words such as use Dependency License Change Watch Planner for this. Help trigger: /dependency-license-change-watch-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Dependency License Change Watch Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Watches dependency license changes across versions so a routine upgrade does not quietly change legal obligations.

## How to trigger this skill

**Command style**

- `/dependency-license-change-watch-planner`
- `/dependency-license-change-watch-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Dependency License Change Watch Planner for this"
- "Watches dependency license changes across versions so a routine upgrade does not quietly change legal obligations."
- "Run /dependency-license-change-watch-planner on my details"

**Help style** - hear what this skill does without running it:

- `/dependency-license-change-watch-planner help`
- "What does /dependency-license-change-watch-planner do?"
- "What does this skill do?"
- "Explain the Dependency License Change Watch Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. dependency list with versions
2. current licenses
3. upgrade candidates

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record license per dependency at current version.
2. Check license at target version before upgrading.
3. Flag copyleft or source available changes for review.
4. Keep a license change log per release.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DEPENDENCY LICENSE CHANGE WATCH PLANNER RESULT
Current licenses: <...>
Target checks: <...>
Flagged changes: <...>
Change log: <...>
```

## Honesty rules

- Never approve an upgrade whose license changed without flagging it plainly. This is general information, not legal advice.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Thirty dependencies, five upgrades planned.

Output:

```
DEPENDENCY LICENSE CHANGE WATCH PLANNER RESULT
Current licenses: Licenses recorded for all thirty.
Target checks: Five targets checked before upgrade.
Flagged changes: One license change flagged for review.
Change log: Log updated for this release.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
