---
name: Release Candidate Go No Go Evidence Planner
description: "Builds the go or no go evidence pack for a release candidate: tests, known issues, rollback readiness, and owner sign offs. Trigger with /release-candidate-go-no-go-evidence-planner, or in plain words such as use Release Candidate Go No Go Evidence Planner for this. Help trigger: /release-candidate-go-no-go-evidence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Release Candidate Go No Go Evidence Planner

Author: Aryanmouli Cherupalli

Theme: Developer Shipping and Quality Systems

Builds the go or no go evidence pack for a release candidate: tests, known issues, rollback readiness, and owner sign offs.

## How to trigger this skill

**Command style**

- `/release-candidate-go-no-go-evidence-planner`
- `/release-candidate-go-no-go-evidence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Release Candidate Go No Go Evidence Planner for this"
- "Builds the go or no go evidence pack for a release candidate: tests, known issues, rollback readiness, and owner sign offs."
- "Run /release-candidate-go-no-go-evidence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/release-candidate-go-no-go-evidence-planner help`
- "What does /release-candidate-go-no-go-evidence-planner do?"
- "What does this skill do?"
- "Explain the Release Candidate Go No Go Evidence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. release candidate build
2. test results
3. known issues list

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Collect test evidence for the exact candidate build.
2. List known issues with severity and workaround.
3. Confirm rollback steps and owner on standby.
4. Record each sign off by name and area.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RELEASE CANDIDATE GO NO GO EVIDENCE PLANNER RESULT
Test evidence: <...>
Known issues: <...>
Rollback readiness: <...>
Sign offs: <...>
```

## Honesty rules

- Never sign go on test results from a different build than the candidate.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Candidate build 214, tests passed, two known minor issues.

Output:

```
RELEASE CANDIDATE GO NO GO EVIDENCE PLANNER RESULT
Test evidence: Evidence tied to build 214 specifically.
Known issues: Two minor issues with workarounds documented.
Rollback readiness: Rollback rehearsed, owner on standby.
Sign offs: Product, engineering, support sign offs recorded.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
