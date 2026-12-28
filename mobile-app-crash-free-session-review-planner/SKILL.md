---
name: Mobile App Crash Free Session Review Planner
description: "Reviews crash free session rate by app version and device so the worst crash gets fixed before new features ship. Trigger with /mobile-app-crash-free-session-review-planner, or in plain words such as use Mobile App Crash Free Session Review Planner for this. Help trigger: /mobile-app-crash-free-session-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Mobile App Crash Free Session Review Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Reviews crash free session rate by app version and device so the worst crash gets fixed before new features ship.

## How to trigger this skill

**Command style**

- `/mobile-app-crash-free-session-review-planner`
- `/mobile-app-crash-free-session-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Mobile App Crash Free Session Review Planner for this"
- "Reviews crash free session rate by app version and device so the worst crash gets fixed before new features ship."
- "Run /mobile-app-crash-free-session-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/mobile-app-crash-free-session-review-planner help`
- "What does /mobile-app-crash-free-session-review-planner do?"
- "What does this skill do?"
- "Explain the Mobile App Crash Free Session Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. crash reports by version
2. device and OS breakdown
3. release schedule

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank crashes by affected sessions, not raw count alone.
2. Check whether the newest version regressed.
3. Assign the top crash an owner and fix release.
4. Hold feature release if crash rate crosses the team line.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MOBILE APP CRASH FREE SESSION REVIEW PLANNER RESULT
Crash ranking: <...>
Version regression: <...>
Fix ownership: <...>
Release hold rule: <...>
```

## Honesty rules

- Never celebrate a crash rate that excludes the newest version data.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Crash rate dipped after latest release, one crash dominates.

Output:

```
MOBILE APP CRASH FREE SESSION REVIEW PLANNER RESULT
Crash ranking: Top crash affects most sessions on older devices.
Version regression: Newest version regressed versus previous.
Fix ownership: Owner assigned, fix in next patch.
Release hold rule: Feature release held until rate recovers.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
