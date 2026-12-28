---
name: Flaky Test Quarantine Review Planner
description: "Reviews flaky tests for quarantine: evidence of flakiness, owner, expiry date, and the fix path back into the suite. Trigger with /flaky-test-quarantine-review-planner, or in plain words such as use Flaky Test Quarantine Review Planner for this. Help trigger: /flaky-test-quarantine-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Flaky Test Quarantine Review Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Reviews flaky tests for quarantine: evidence of flakiness, owner, expiry date, and the fix path back into the suite.

## How to trigger this skill

**Command style**

- `/flaky-test-quarantine-review-planner`
- `/flaky-test-quarantine-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Flaky Test Quarantine Review Planner for this"
- "Reviews flaky tests for quarantine: evidence of flakiness, owner, expiry date, and the fix path back into the suite."
- "Run /flaky-test-quarantine-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/flaky-test-quarantine-review-planner help`
- "What does /flaky-test-quarantine-review-planner do?"
- "What does this skill do?"
- "Explain the Flaky Test Quarantine Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. failing test history
2. owners
3. recent changes near the tests

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Prove flakiness with pass and fail on same code.
2. Assign an owner and quarantine expiry per test.
3. Keep quarantined tests running in a visible lane.
4. Require a fix or deletion decision at expiry.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FLAKY TEST QUARANTINE REVIEW PLANNER RESULT
Flakiness evidence: <...>
Owners and expiry: <...>
Quarantine lane: <...>
Expiry decisions: <...>
```

## Honesty rules

- Never quarantine a test that is catching a real intermittent bug without investigating.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Five tests failing intermittently on unchanged code.

Output:

```
FLAKY TEST QUARANTINE REVIEW PLANNER RESULT
Flakiness evidence: Same commit passes and fails; flakiness proven.
Owners and expiry: Each test owned with a two week expiry.
Quarantine lane: Quarantine lane runs nightly, results visible.
Expiry decisions: Fix or delete decision required at expiry.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
