---
name: Context Retrieval Miss Diagnosis Planner
description: "Diagnoses why an agent failed to retrieve a known fact: indexing, wording, ranking, or permission causes, with fixes. Trigger with /context-retrieval-miss-diagnosis-planner, or in plain words such as use Context Retrieval Miss Diagnosis Planner for this. Help trigger: /context-retrieval-miss-diagnosis-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Context Retrieval Miss Diagnosis Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Diagnoses why an agent failed to retrieve a known fact: indexing, wording, ranking, or permission causes, with fixes.

## How to trigger this skill

**Command style**

- `/context-retrieval-miss-diagnosis-planner`
- `/context-retrieval-miss-diagnosis-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Context Retrieval Miss Diagnosis Planner for this"
- "Diagnoses why an agent failed to retrieve a known fact: indexing, wording, ranking, or permission causes, with fixes."
- "Run /context-retrieval-miss-diagnosis-planner on my details"

**Help style** - hear what this skill does without running it:

- `/context-retrieval-miss-diagnosis-planner help`
- "What does /context-retrieval-miss-diagnosis-planner do?"
- "What does this skill do?"
- "Explain the Context Retrieval Miss Diagnosis Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the missed fact
2. the query that failed
3. how memory is indexed

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Confirm the fact exists and is permitted to retrieve.
2. Test alternate wordings of the query.
3. Check ranking against competing entries.
4. Assign the cause and a specific fix.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CONTEXT RETRIEVAL MISS DIAGNOSIS PLANNER RESULT
Existence check: <...>
Wording test: <...>
Ranking check: <...>
Cause and fix: <...>
```

## Honesty rules

- Never blame the model before checking whether the fact was retrievable at all.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent missed a stored deadline when asked about schedule.

Output:

```
CONTEXT RETRIEVAL MISS DIAGNOSIS PLANNER RESULT
Existence check: Deadline exists and is retrievable.
Wording test: Query used schedule; entry used due date.
Ranking check: Newer entries outranked it.
Cause and fix: Cause: wording plus ranking; add synonyms and pin deadlines.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
