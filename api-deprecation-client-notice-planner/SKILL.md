---
name: API Deprecation Client Notice Planner
description: "Plans API deprecation notices: affected clients, timeline, migration guide, and reminders before the shutdown date. Trigger with /api-deprecation-client-notice-planner, or in plain words such as use API Deprecation Client Notice Planner for this. Help trigger: /api-deprecation-client-notice-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# API Deprecation Client Notice Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Plans API deprecation notices: affected clients, timeline, migration guide, and reminders before the shutdown date.

## How to trigger this skill

**Command style**

- `/api-deprecation-client-notice-planner`
- `/api-deprecation-client-notice-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use API Deprecation Client Notice Planner for this"
- "Plans API deprecation notices: affected clients, timeline, migration guide, and reminders before the shutdown date."
- "Run /api-deprecation-client-notice-planner on my details"

**Help style** - hear what this skill does without running it:

- `/api-deprecation-client-notice-planner help`
- "What does /api-deprecation-client-notice-planner do?"
- "What does this skill do?"
- "Explain the API Deprecation Client Notice Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. API version to deprecate
2. client usage data
3. replacement version readiness

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Identify clients still calling the old version.
2. Set notice, reminder, and shutdown dates.
3. Write migration guide with before and after examples.
4. Track client migration weekly until zero.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
API DEPRECATION CLIENT NOTICE PLANNER RESULT
Affected clients: <...>
Timeline: <...>
Migration guide: <...>
Migration tracking: <...>
```

## Honesty rules

- Never shut down an API version clients still depend on without notice and a path.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: V1 API, eight active clients, V2 ready.

Output:

```
API DEPRECATION CLIENT NOTICE PLANNER RESULT
Affected clients: Eight clients still on V1, named by usage.
Timeline: Ninety day notice with two reminders.
Migration guide: Guide covers auth and endpoint changes.
Migration tracking: Weekly migration count until zero.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
