---
name: Memory Source Trust Tier Planner
description: "Tiers agent memory sources by trust: user stated, tool verified, inferred, or third party, so answers weight facts correctly. Trigger with /memory-source-trust-tier-planner, or in plain words such as use Memory Source Trust Tier Planner for this. Help trigger: /memory-source-trust-tier-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Memory Source Trust Tier Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Tiers agent memory sources by trust: user stated, tool verified, inferred, or third party, so answers weight facts correctly.

## How to trigger this skill

**Command style**

- `/memory-source-trust-tier-planner`
- `/memory-source-trust-tier-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Memory Source Trust Tier Planner for this"
- "Tiers agent memory sources by trust: user stated, tool verified, inferred, or third party, so answers weight facts correctly."
- "Run /memory-source-trust-tier-planner on my details"

**Help style** - hear what this skill does without running it:

- `/memory-source-trust-tier-planner help`
- "What does /memory-source-trust-tier-planner do?"
- "What does this skill do?"
- "Explain the Memory Source Trust Tier Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. memory sources in use
2. how each was obtained
3. error history

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Assign each source a trust tier with a reason.
2. Set rules for when inferred facts must be confirmed.
3. Downgrade sources with repeated errors.
4. Show the tier when a fact drives a decision.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MEMORY SOURCE TRUST TIER PLANNER RESULT
Trust tiers: <...>
Confirmation rules: <...>
Downgrades: <...>
Display rule: <...>
```

## Honesty rules

- Never present an inferred memory as a user stated fact.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: User preferences, web results, agent inferences, imported notes.

Output:

```
MEMORY SOURCE TRUST TIER PLANNER RESULT
Trust tiers: User stated highest, tool verified next, inferred lowest.
Confirmation rules: Inferred facts confirmed before consequential actions.
Downgrades: Imported notes downgraded after two errors.
Display rule: Tier shown beside decision driving facts.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
