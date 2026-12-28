---
name: Agent Episodic Semantic Memory Sorter Planner
description: "Sorts agent memories into episodic events and semantic facts so each type gets the right retention and recall treatment. Trigger with /agent-episodic-semantic-memory-sorter-planner, or in plain words such as use Agent Episodic Semantic Memory Sorter Planner for this. Help trigger: /agent-episodic-semantic-memory-sorter-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Episodic Semantic Memory Sorter Planner

Author: Aryanmouli Cherupalli

Theme: Agent Memory and Context Tooling

Sorts agent memories into episodic events and semantic facts so each type gets the right retention and recall treatment.

## How to trigger this skill

**Command style**

- `/agent-episodic-semantic-memory-sorter-planner`
- `/agent-episodic-semantic-memory-sorter-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Episodic Semantic Memory Sorter Planner for this"
- "Sorts agent memories into episodic events and semantic facts so each type gets the right retention and recall treatment."
- "Run /agent-episodic-semantic-memory-sorter-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-episodic-semantic-memory-sorter-planner help`
- "What does /agent-episodic-semantic-memory-sorter-planner do?"
- "What does this skill do?"
- "Explain the Agent Episodic Semantic Memory Sorter Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sample memory entries
2. retention goals
3. recall use cases

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify each entry as event, fact, or preference.
2. Set retention per class: events summarized, facts verified.
3. Route preferences to consent controls.
4. Flag entries that mix classes for splitting.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT EPISODIC SEMANTIC MEMORY SORTER PLANNER RESULT
Classification: <...>
Retention per class: <...>
Preference routing: <...>
Mixed entries: <...>
```

## Honesty rules

- Never treat a one time event as a permanent fact about a person.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Entries: met on Tuesday, likes concise reports, lives in Austin.

Output:

```
AGENT EPISODIC SEMANTIC MEMORY SORTER PLANNER RESULT
Classification: Meeting is episodic; city is semantic; concise is preference.
Retention per class: Events summarized monthly; facts verified on use.
Preference routing: Preference routed to consent review.
Mixed entries: No mixed entries in this sample.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
