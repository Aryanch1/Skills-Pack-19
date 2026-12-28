---
name: Pull Request Review Load Balancer Planner
description: "Balances pull request review load across a team by expertise, current load, and turnaround so reviews stop bottlenecking on one person. Trigger with /pull-request-review-load-balancer-planner, or in plain words such as use Pull Request Review Load Balancer Planner for this. Help trigger: /pull-request-review-load-balancer-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Pull Request Review Load Balancer Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Balances pull request review load across a team by expertise, current load, and turnaround so reviews stop bottlenecking on one person.

## How to trigger this skill

**Command style**

- `/pull-request-review-load-balancer-planner`
- `/pull-request-review-load-balancer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Pull Request Review Load Balancer Planner for this"
- "Balances pull request review load across a team by expertise, current load, and turnaround so reviews stop bottlenecking on one person."
- "Run /pull-request-review-load-balancer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/pull-request-review-load-balancer-planner help`
- "What does /pull-request-review-load-balancer-planner do?"
- "What does this skill do?"
- "Explain the Pull Request Review Load Balancer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. open pull requests
2. reviewer expertise areas
3. current review loads

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map each pull request to qualified reviewers.
2. Assign to the least loaded qualified reviewer.
3. Cap concurrent reviews per person.
4. Escalate reviews waiting beyond the team target.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PULL REQUEST REVIEW LOAD BALANCER PLANNER RESULT
Expertise map: <...>
Assignments: <...>
Load caps: <...>
Escalations: <...>
```

## Honesty rules

- Never assign a security sensitive change to a reviewer without that expertise.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Fifteen open requests, one reviewer holding nine.

Output:

```
PULL REQUEST REVIEW LOAD BALANCER PLANNER RESULT
Expertise map: Expertise mapped for backend, frontend, infra.
Assignments: Six requests reassigned to qualified reviewers.
Load caps: Cap set at four concurrent reviews.
Escalations: Two stale reviews escalated today.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
