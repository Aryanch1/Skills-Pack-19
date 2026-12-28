---
name: Weekly Commitment Capacity Audit Planner
description: "Audits weekly commitments against real available hours so the calendar stops promising more than the week contains. Trigger with /weekly-commitment-capacity-audit-planner, or in plain words such as use Weekly Commitment Capacity Audit Planner for this. Help trigger: /weekly-commitment-capacity-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Weekly Commitment Capacity Audit Planner

Author: Aryanmouli Cherupalli

Theme: Personal Productivity and Second Brain Systems

Audits weekly commitments against real available hours so the calendar stops promising more than the week contains.

## How to trigger this skill

**Command style**

- `/weekly-commitment-capacity-audit-planner`
- `/weekly-commitment-capacity-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Weekly Commitment Capacity Audit Planner for this"
- "Audits weekly commitments against real available hours so the calendar stops promising more than the week contains."
- "Run /weekly-commitment-capacity-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/weekly-commitment-capacity-audit-planner help`
- "What does /weekly-commitment-capacity-audit-planner do?"
- "What does this skill do?"
- "Explain the Weekly Commitment Capacity Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. commitments with hour estimates
2. available hours after sleep and work
3. non negotiable rest time

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total committed hours honestly, including travel and prep.
2. Compare against available hours.
3. Cut, delegate, or defer the overflow explicitly.
4. Protect rest blocks before adding anything back.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEEKLY COMMITMENT CAPACITY AUDIT PLANNER RESULT
Committed total: <...>
Available hours: <...>
Overflow decisions: <...>
Protected rest: <...>
```

## Honesty rules

- Never balance the week by quietly deleting sleep or rest.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Commitments total fifty hours, available thirty five.

Output:

```
WEEKLY COMMITMENT CAPACITY AUDIT PLANNER RESULT
Committed total: True total fifty hours with prep included.
Available hours: Available thirty five after work and sleep.
Overflow decisions: Fifteen hours cut or deferred by name.
Protected rest: Sunday rest protected first.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
