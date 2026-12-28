---
name: Agent Forgetting Candidate Review Planner
description: "Reviews what an agent should deliberately forget: outdated, sensitive, or low value memories, with reasons and safeguards. Trigger with /agent-forgetting-candidate-review-planner, or in plain words such as use Agent Forgetting Candidate Review Planner for this. Help trigger: /agent-forgetting-candidate-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Forgetting Candidate Review Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Reviews what an agent should deliberately forget: outdated, sensitive, or low value memories, with reasons and safeguards.

## How to trigger this skill

**Command style**

- `/agent-forgetting-candidate-review-planner`
- `/agent-forgetting-candidate-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Forgetting Candidate Review Planner for this"
- "Reviews what an agent should deliberately forget: outdated, sensitive, or low value memories, with reasons and safeguards."
- "Run /agent-forgetting-candidate-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-forgetting-candidate-review-planner help`
- "What does /agent-forgetting-candidate-review-planner do?"
- "What does this skill do?"
- "Explain the Agent Forgetting Candidate Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. memory categories stored
2. retention needs
3. sensitivity concerns

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score entries by value, age, and sensitivity.
2. List forgetting candidates with a reason each.
3. Keep anything legally or operationally required.
4. Require confirmation before any deletion.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT FORGETTING CANDIDATE REVIEW PLANNER RESULT
Candidate list: <...>
Reasons: <...>
Keep list: <...>
Confirmation step: <...>
```

## Honesty rules

- Never forget records the user may need for disputes, taxes, or safety.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Old chat summaries, payment notes, current project facts.

Output:

```
AGENT FORGETTING CANDIDATE REVIEW PLANNER RESULT
Candidate list: Old summaries are candidates; payment notes kept.
Reasons: Low value and high sensitivity drive candidates.
Keep list: Project facts and payment records stay.
Confirmation step: User confirms each deletion batch.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
