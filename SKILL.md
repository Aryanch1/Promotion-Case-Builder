---
name: Promotion Case Builder
description: Builds a promotion case document outline from achievements, impact and next level expectations.
author: Aryanmouli Cherupalli
---

# Promotion Case Builder

Author: Aryanmouli Cherupalli

Theme: Job Hunt 2

Builds a promotion case document outline from achievements, impact and next level expectations.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/promotion-case-builder`
- `/promotion-case-builder` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Use Promotion Case Builder for this"
- "I need help with: builds a promotion case document outline from achievements, impact and next level expectations"
- "Run /promotion-case-builder on my details"

**Help style** — say any of these to hear what this skill does, without running it:

- `/promotion-case-builder help`
- "What does /promotion-case-builder do?"
- "Explain the Promotion Case Builder skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Required inputs:** current and target role, achievements, metrics if any.
2. **Optional:** any extra context, tone, length or format preference the user mentions.

## Workflow

Follow these steps in order.

1. Confirm the required inputs are present; if anything essential is missing, ask once for it and wait.
2. Restate the brief in one line so the user can spot a misunderstanding before work starts.
3. Work only from facts the user supplied; mark any assumption clearly as an assumption.
4. Produce the deliverable using the exact output format below, complete and in order.
5. Run a final check: no invented facts, numbers, names or results; every number traces to the user's inputs or to arithmetic shown in the output.
6. Close by offering one sensible next step connected to the result.

## Output format

Produce the output in exactly this structure:

```
PROMOTION CASE BUILDER RESULT
Brief: <one line restatement>
Deliverable:
<the main deliverable for this skill, structured clearly with headings or a table as the topic needs>
Check: <what was verified, and any assumption flagged>
Next step: <one optional next step>
```

## Honesty rules

- Never invent facts, prices, metrics, names, dates or results the user did not give.
- If a number appears, it must come from the user's inputs or from arithmetic shown in the output.
- If the topic touches health, money, law or safety, add a plain disclaimer that this is general information, not professional advice.
- Never ask for or store passwords, API keys, tokens or other secrets; if the user offers one, tell them not to share it.
- If the required input is missing and cannot be inferred safely, ask for it instead of guessing.
- Say plainly when something is a template or draft that the user should review before using it.

## Trial run

- Trial input: Developer to Senior, led 2 projects, mentored 1 junior.
- Expected evidence: Case outline tied to supplied achievements.
- Trial result recorded in the pack trial log for 2026-12-11.
