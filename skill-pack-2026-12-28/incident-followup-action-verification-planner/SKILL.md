---
name: Incident Followup Action Verification Planner
description: "Verifies incident follow up actions actually happened: evidence per action, overdue list, and closure sign off. Trigger with /incident-followup-action-verification-planner, or in plain words such as use Incident Followup Action Verification Planner for this. Help trigger: /incident-followup-action-verification-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Incident Followup Action Verification Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Verifies incident follow up actions actually happened: evidence per action, overdue list, and closure sign off.

## How to trigger this skill

**Command style**

- `/incident-followup-action-verification-planner`
- `/incident-followup-action-verification-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Incident Followup Action Verification Planner for this"
- "Verifies incident follow up actions actually happened: evidence per action, overdue list, and closure sign off."
- "Run /incident-followup-action-verification-planner on my details"

**Help style** - hear what this skill does without running it:

- `/incident-followup-action-verification-planner help`
- "What does /incident-followup-action-verification-planner do?"
- "What does this skill do?"
- "Explain the Incident Followup Action Verification Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. incident action list with owners and dates
2. evidence links
3. closure criteria

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check evidence for each action, not just status labels.
2. List overdue actions with owner and new date.
3. Test fixes where a test is possible.
4. Sign off closure only when all actions verify.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INCIDENT FOLLOWUP ACTION VERIFICATION PLANNER RESULT
Verified actions: <...>
Overdue list: <...>
Fix tests: <...>
Closure sign off: <...>
```

## Honesty rules

- Never close an incident on promised actions without evidence.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Six follow up actions, four marked done.

Output:

```
INCIDENT FOLLOWUP ACTION VERIFICATION PLANNER RESULT
Verified actions: Three verified with evidence, one done without proof.
Overdue list: Two overdue with owners and new dates.
Fix tests: Alert fix tested with a simulated failure.
Closure sign off: Closure withheld until remaining actions verify.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
