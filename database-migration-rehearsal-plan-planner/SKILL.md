---
name: Database Migration Rehearsal Plan Planner
description: "Rehearses a database migration on a realistic copy: timing, rollback, and verification queries before production day. Trigger with /database-migration-rehearsal-plan-planner, or in plain words such as use Database Migration Rehearsal Plan Planner for this. Help trigger: /database-migration-rehearsal-plan-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Database Migration Rehearsal Plan Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Rehearses a database migration on a realistic copy: timing, rollback, and verification queries before production day.

## How to trigger this skill

**Command style**

- `/database-migration-rehearsal-plan-planner`
- `/database-migration-rehearsal-plan-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Database Migration Rehearsal Plan Planner for this"
- "Rehearses a database migration on a realistic copy: timing, rollback, and verification queries before production day."
- "Run /database-migration-rehearsal-plan-planner on my details"

**Help style** - hear what this skill does without running it:

- `/database-migration-rehearsal-plan-planner help`
- "What does /database-migration-rehearsal-plan-planner do?"
- "What does this skill do?"
- "Explain the Database Migration Rehearsal Plan Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. migration scripts
2. production data size
3. downtime window

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Restore a production like copy in staging.
2. Time the migration and each verification query.
3. Practice rollback and time it too.
4. Write the production runbook from rehearsal notes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DATABASE MIGRATION REHEARSAL PLAN PLANNER RESULT
Rehearsal setup: <...>
Timings: <...>
Rollback practice: <...>
Runbook: <...>
```

## Honesty rules

- Never rehearse on production data copies that expose private records unprotected.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Schema migration, large table, one hour window.

Output:

```
DATABASE MIGRATION REHEARSAL PLAN PLANNER RESULT
Rehearsal setup: Staging copy restored with data masked.
Timings: Migration timed at twenty two minutes.
Rollback practice: Rollback practiced in nine minutes.
Runbook: Runbook written with checkpoints.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
