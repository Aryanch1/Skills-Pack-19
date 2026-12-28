---
name: Opening Frame Text Legibility Planner
description: "Checks the opening frame text of a short video for legibility at phone size, safe margins, and contrast before posting. Trigger with /opening-frame-text-legibility-planner, or in plain words such as use Opening Frame Text Legibility Planner for this. Help trigger: /opening-frame-text-legibility-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Opening Frame Text Legibility Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Short Form Production Systems

Checks the opening frame text of a short video for legibility at phone size, safe margins, and contrast before posting.

## How to trigger this skill

**Command style**

- `/opening-frame-text-legibility-planner`
- `/opening-frame-text-legibility-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Opening Frame Text Legibility Planner for this"
- "Checks the opening frame text of a short video for legibility at phone size, safe margins, and contrast before posting."
- "Run /opening-frame-text-legibility-planner on my details"

**Help style** - hear what this skill does without running it:

- `/opening-frame-text-legibility-planner help`
- "What does /opening-frame-text-legibility-planner do?"
- "What does this skill do?"
- "Explain the Opening Frame Text Legibility Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. opening frame description or screenshot notes
2. on screen text
3. target platform

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count words and estimate reading time in the first two seconds.
2. Check text placement against platform interface zones.
3. Check contrast against the brightest and darkest background areas.
4. Rewrite or split text that fails any check.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
OPENING FRAME TEXT LEGIBILITY PLANNER RESULT
Word count verdict: <...>
Safe zone check: <...>
Contrast check: <...>
Fix: <...>
```

## Honesty rules

- Never approve text that covers faces, products, or platform buttons.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Text: Five mistakes killing your savings. Platform: vertical short.

Output:

```
OPENING FRAME TEXT LEGIBILITY PLANNER RESULT
Word count verdict: Five words, readable in under two seconds.
Safe zone check: Keep text in upper third, clear of bottom caption zone.
Contrast check: White text needs dark outline over bright background.
Fix: Add outline and move text above the subject head.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
