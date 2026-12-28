---
name: Creator Checkout Abandonment Reason Log Planner
description: "Logs reasons buyers abandon a creator checkout, from exit surveys and support mail, into fixable categories. Trigger with /creator-checkout-abandonment-reason-log-planner, or in plain words such as use Creator Checkout Abandonment Reason Log Planner for this. Help trigger: /creator-checkout-abandonment-reason-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Checkout Abandonment Reason Log Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Affiliate Systems

Logs reasons buyers abandon a creator checkout, from exit surveys and support mail, into fixable categories.

## How to trigger this skill

**Command style**

- `/creator-checkout-abandonment-reason-log-planner`
- `/creator-checkout-abandonment-reason-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Checkout Abandonment Reason Log Planner for this"
- "Logs reasons buyers abandon a creator checkout, from exit surveys and support mail, into fixable categories."
- "Run /creator-checkout-abandonment-reason-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-checkout-abandonment-reason-log-planner help`
- "What does /creator-checkout-abandonment-reason-log-planner do?"
- "What does this skill do?"
- "Explain the Creator Checkout Abandonment Reason Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. abandonment data or survey replies
2. support messages about checkout
3. checkout steps

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Categorize reasons: price shock, payment options, trust, friction.
2. Count each category over a fixed period.
3. Fix the top category before touching others.
4. Remeasure after the fix for the same period length.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR CHECKOUT ABANDONMENT REASON LOG PLANNER RESULT
Reason categories: <...>
Counts: <...>
First fix: <...>
Remeasure plan: <...>
```

## Honesty rules

- Never guess abandonment reasons when buyer words are available.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Survey replies mention surprise fees and missing payment option.

Output:

```
CREATOR CHECKOUT ABANDONMENT REASON LOG PLANNER RESULT
Reason categories: Fees and payment options dominate categories.
Counts: Fees counted most over thirty days.
First fix: Show full price earlier on the product page.
Remeasure plan: Remeasure over the next thirty days.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
