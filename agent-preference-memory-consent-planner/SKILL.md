---
name: Agent Preference Memory Consent Planner
description: "Designs consent rules for what an agent may remember about user preferences, with opt out and review controls. Trigger with /agent-preference-memory-consent-planner, or in plain words such as use Agent Preference Memory Consent Planner for this. Help trigger: /agent-preference-memory-consent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Preference Memory Consent Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Designs consent rules for what an agent may remember about user preferences, with opt out and review controls.

## How to trigger this skill

**Command style**

- `/agent-preference-memory-consent-planner`
- `/agent-preference-memory-consent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Preference Memory Consent Planner for this"
- "Designs consent rules for what an agent may remember about user preferences, with opt out and review controls."
- "Run /agent-preference-memory-consent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-preference-memory-consent-planner help`
- "What does /agent-preference-memory-consent-planner do?"
- "What does this skill do?"
- "Explain the Agent Preference Memory Consent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. preference types the agent wants to store
2. user controls available
3. sensitive categories to exclude

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort preferences into always ask, remember silently, never store.
2. Design a review screen listing stored preferences.
3. Add one tap forget for each category.
4. Exclude health, finance, and identity inferences by default.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT PREFERENCE MEMORY CONSENT PLANNER RESULT
Consent tiers: <...>
Review screen: <...>
Forget controls: <...>
Exclusions: <...>
```

## Honesty rules

- Never store sensitive inferences about a person without explicit consent.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tone, format, schedule, health related preferences.

Output:

```
AGENT PREFERENCE MEMORY CONSENT PLANNER RESULT
Consent tiers: Tone and format silent; schedule ask first.
Review screen: Review screen lists every stored preference.
Forget controls: Forget button per category.
Exclusions: Health inferences never stored.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
