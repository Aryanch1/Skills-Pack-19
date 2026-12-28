---
name: Creator Storefront Search Synonym Planner
description: "Adds search synonyms and plain words to a creator storefront so buyers find products by the words they actually type. Trigger with /creator-storefront-search-synonym-planner, or in plain words such as use Creator Storefront Search Synonym Planner for this. Help trigger: /creator-storefront-search-synonym-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Storefront Search Synonym Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Affiliate Systems

Adds search synonyms and plain words to a creator storefront so buyers find products by the words they actually type.

## How to trigger this skill

**Command style**

- `/creator-storefront-search-synonym-planner`
- `/creator-storefront-search-synonym-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Storefront Search Synonym Planner for this"
- "Adds search synonyms and plain words to a creator storefront so buyers find products by the words they actually type."
- "Run /creator-storefront-search-synonym-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-storefront-search-synonym-planner help`
- "What does /creator-storefront-search-synonym-planner do?"
- "What does this skill do?"
- "Explain the Creator Storefront Search Synonym Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product list with current titles
2. buyer words from comments and search logs
3. common misspellings

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract buyer vocabulary from comments and failed searches.
2. Map each product to synonyms and use case words.
3. Add misspellings buyers genuinely make.
4. Test ten buyer style searches after updating.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR STOREFRONT SEARCH SYNONYM PLANNER RESULT
Buyer vocabulary: <...>
Synonym map: <...>
Misspellings: <...>
Search test: <...>
```

## Honesty rules

- Never stuff keywords that describe products the store does not sell.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Planner templates store, buyers search journal and organizer.

Output:

```
CREATOR STOREFRONT SEARCH SYNONYM PLANNER RESULT
Buyer vocabulary: Journal, organizer, and tracker are top buyer words.
Synonym map: Each template mapped to three synonyms.
Misspellings: Two common misspellings added.
Search test: Ten test searches all find a relevant product.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
