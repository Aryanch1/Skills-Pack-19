---
name: Bundle Component Value Stack Audit Planner
description: "Audits a product bundle value stack so claimed total value is real, current, and not padded with never sold items. Trigger with /bundle-component-value-stack-audit-planner, or in plain words such as use Bundle Component Value Stack Audit Planner for this. Help trigger: /bundle-component-value-stack-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Bundle Component Value Stack Audit Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Affiliate Systems

Audits a product bundle value stack so claimed total value is real, current, and not padded with never sold items.

## How to trigger this skill

**Command style**

- `/bundle-component-value-stack-audit-planner`
- `/bundle-component-value-stack-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Bundle Component Value Stack Audit Planner for this"
- "Audits a product bundle value stack so claimed total value is real, current, and not padded with never sold items."
- "Run /bundle-component-value-stack-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/bundle-component-value-stack-audit-planner help`
- "What does /bundle-component-value-stack-audit-planner do?"
- "What does this skill do?"
- "Explain the Bundle Component Value Stack Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. bundle components
2. standalone prices and sales history
3. claimed total value

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Verify each component sells standalone at the claimed price.
2. Remove or reprice never sold components in the stack.
3. Recalculate honest total value.
4. Rewrite the stack copy with the audited numbers.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BUNDLE COMPONENT VALUE STACK AUDIT PLANNER RESULT
Component check: <...>
Padded items: <...>
Honest total: <...>
Rewritten stack: <...>
```

## Honesty rules

- Never claim a total value built on prices nobody ever paid.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Five component bundle, two components never sold standalone.

Output:

```
BUNDLE COMPONENT VALUE STACK AUDIT PLANNER RESULT
Component check: Three components verified at claimed prices.
Padded items: Two never sold items removed from value math.
Honest total: Honest total recalculated lower.
Rewritten stack: Stack copy rewritten with verified figures.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
