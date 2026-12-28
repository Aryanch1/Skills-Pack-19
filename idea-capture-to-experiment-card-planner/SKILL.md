---
name: Idea Capture To Experiment Card Planner
description: "Turns a captured idea into a small experiment card: hypothesis, cheapest test, success signal, and decision date. Trigger with /idea-capture-to-experiment-card-planner, or in plain words such as use Idea Capture To Experiment Card Planner for this. Help trigger: /idea-capture-to-experiment-card-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Idea Capture To Experiment Card Planner

Author: Aryanmouli Cherupalli

Theme: Personal Productivity and Second Brain Systems

Turns a captured idea into a small experiment card: hypothesis, cheapest test, success signal, and decision date.

## How to trigger this skill

**Command style**

- `/idea-capture-to-experiment-card-planner`
- `/idea-capture-to-experiment-card-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Idea Capture To Experiment Card Planner for this"
- "Turns a captured idea into a small experiment card: hypothesis, cheapest test, success signal, and decision date."
- "Run /idea-capture-to-experiment-card-planner on my details"

**Help style** - hear what this skill does without running it:

- `/idea-capture-to-experiment-card-planner help`
- "What does /idea-capture-to-experiment-card-planner do?"
- "What does this skill do?"
- "Explain the Idea Capture To Experiment Card Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. idea description
2. resources available
3. what success would look like

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the hypothesis in one testable sentence.
2. Design the cheapest test that could prove it wrong.
3. Define the success signal before starting.
4. Set a decision date to continue, change, or drop.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
IDEA CAPTURE TO EXPERIMENT CARD PLANNER RESULT
Hypothesis: <...>
Cheapest test: <...>
Success signal: <...>
Decision date: <...>
```

## Honesty rules

- Never run an experiment with no pre agreed signal for success.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Idea: weekend newsletter for neighbors.

Output:

```
IDEA CAPTURE TO EXPERIMENT CARD PLANNER RESULT
Hypothesis: Hypothesis: fifty neighbors will subscribe in a month.
Cheapest test: Test: one sample issue and a signup sheet.
Success signal: Signal: thirty signups by decision date.
Decision date: Decide in four weeks, no drift.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
