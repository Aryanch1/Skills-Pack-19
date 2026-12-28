---
name: AI Actor Wardrobe Continuity Log Planner
description: "Keeps a wardrobe and appearance continuity log for AI generated actors across scenes so outfits, hair, and props stay consistent. Trigger with /ai-actor-wardrobe-continuity-log-planner, or in plain words such as use AI Actor Wardrobe Continuity Log Planner for this. Help trigger: /ai-actor-wardrobe-continuity-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# AI Actor Wardrobe Continuity Log Planner

Author: Aryanmouli Cherupalli

Theme: AI Video and Short Form Production Systems

Keeps a wardrobe and appearance continuity log for AI generated actors across scenes so outfits, hair, and props stay consistent.

## How to trigger this skill

**Command style**

- `/ai-actor-wardrobe-continuity-log-planner`
- `/ai-actor-wardrobe-continuity-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Actor Wardrobe Continuity Log Planner for this"
- "Keeps a wardrobe and appearance continuity log for AI generated actors across scenes so outfits, hair, and props stay consistent."
- "Run /ai-actor-wardrobe-continuity-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-actor-wardrobe-continuity-log-planner help`
- "What does /ai-actor-wardrobe-continuity-log-planner do?"
- "What does this skill do?"
- "Explain the AI Actor Wardrobe Continuity Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. character description
2. scene list
3. wardrobe per scene

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Record fixed traits that must never change.
2. Record per scene outfit, hair, and props.
3. Flag scenes where a trait drifts from the fixed list.
4. Write a correction prompt note for each drift.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI ACTOR WARDROBE CONTINUITY LOG PLANNER RESULT
Fixed traits: <...>
Scene log: <...>
Drift flags: <...>
Correction notes: <...>
```

## Honesty rules

- Never change a character identity trait to fix a scene; fix the scene instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Lead actor, red jacket scenes 1 to 3, blue jacket scene 4, same hairstyle.

Output:

```
AI ACTOR WARDROBE CONTINUITY LOG PLANNER RESULT
Fixed traits: Face, hairstyle, and age fixed across all scenes.
Scene log: Scenes 1 to 3 red jacket, scene 4 blue jacket noted as story change.
Drift flags: No drift if jacket change is intentional.
Correction notes: Add prompt note: same hairstyle, only jacket color changes.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
