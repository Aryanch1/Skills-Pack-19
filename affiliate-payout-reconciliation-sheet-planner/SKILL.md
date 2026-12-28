---
name: Affiliate Payout Reconciliation Sheet Planner
description: "Reconciles affiliate payouts against tracked sales so missing commissions are found and claimed with evidence. Trigger with /affiliate-payout-reconciliation-sheet-planner, or in plain words such as use Affiliate Payout Reconciliation Sheet Planner for this. Help trigger: /affiliate-payout-reconciliation-sheet-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Affiliate Payout Reconciliation Sheet Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Affiliate Systems

Reconciles affiliate payouts against tracked sales so missing commissions are found and claimed with evidence.

## How to trigger this skill

**Command style**

- `/affiliate-payout-reconciliation-sheet-planner`
- `/affiliate-payout-reconciliation-sheet-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Affiliate Payout Reconciliation Sheet Planner for this"
- "Reconciles affiliate payouts against tracked sales so missing commissions are found and claimed with evidence."
- "Run /affiliate-payout-reconciliation-sheet-planner on my details"

**Help style** - hear what this skill does without running it:

- `/affiliate-payout-reconciliation-sheet-planner help`
- "What does /affiliate-payout-reconciliation-sheet-planner do?"
- "What does this skill do?"
- "Explain the Affiliate Payout Reconciliation Sheet Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. affiliate dashboard sales
2. payout statements
3. commission rates per program

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Match sales to payouts program by program.
2. Compute expected versus received per program.
3. List gaps with order references as evidence.
4. Draft the claim message per program.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AFFILIATE PAYOUT RECONCILIATION SHEET PLANNER RESULT
Matched totals: <...>
Expected versus received: <...>
Gap evidence: <...>
Claim drafts: <...>
```

## Honesty rules

- Never claim a missing commission without order level evidence.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three programs, one payout short against dashboard sales.

Output:

```
AFFILIATE PAYOUT RECONCILIATION SHEET PLANNER RESULT
Matched totals: Two programs match exactly.
Expected versus received: Third program short by a clear amount.
Gap evidence: Five orders listed with references.
Claim drafts: Claim drafted with evidence attached.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
