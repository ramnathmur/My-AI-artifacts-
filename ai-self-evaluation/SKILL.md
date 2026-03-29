---
name: ai-self-evaluation
description: >
  Select, adapt, and stage the best self-evaluation prompt for a finished AI
  response. Use when the user wants the model to critique, stress-test, and
  improve its own answer after completing a task. Does NOT run the evaluation
  silently, skip user approval, or ignore the original task context.
version: 0.5.0
author: Ramna adaptation of a user-defined workflow
license: MIT
tags: [metacognition, evaluation, prompts, critique]
status: production
created: 2026-03-29
updated: 2026-03-29
---

# AI Self Evaluation

Choose the most fitting self-evaluation prompt for a completed response, adapt it to the task, and present it to the user for approval before any critique loop runs. The goal is to make the model audit its own answer with the right lens, not to apply one generic review every time.

## Workflow

### Step 1 — Reconstruct the task
Read the original user request and the response that was just completed. Identify:

- the task type
- the main output format
- the risk level
- the parts most likely to fail

If the original prompt is missing, infer the closest task type from the response and state that assumption.

### Step 2 — Choose the best lens
Read `references/prompt-selection-map.md` before choosing a prompt.

Prefer the most specific library prompt that fits the task:

- factual or citation-heavy work -> verification prompts
- reasoning, advice, policy, or strategy -> assumption and adversarial prompts
- code or product work -> code and production audits
- writing and structure -> weakness, completeness, tone, and architecture prompts
- creative work -> coherence and narrative prompts

If more than one prompt fits, choose one primary prompt and at most one secondary lens. Keep the selection narrow so the user can approve a concrete plan.
If the response is a prompt, skill draft, or workflow design, treat it as meta-work first and use a writing or structure lens before a domain-specific one.
If the response is both analytical and persuasive, prefer the dominant risk: factual risk gets verification, judgment risk gets adversarial review, and unclear structure gets completeness or architecture review.

Quick tie-breaker:

- "Can this be wrong?" -> verification
- "Can this be unfair or too one-sided?" -> adversarial or bias review
- "Is it hard to follow or incomplete?" -> weakness, completeness, or architecture review
- "Is it code or something that will run?" -> code or production review
- "Is it a prompt, skill, or workflow?" -> meta-work and structure review first

Task matrix:

| Task type | First choice | Secondary lens |
| --- | --- | --- |
| Factual or research | Verification prompt | Honesty or uncertainty check |
| Advice, strategy, policy | Devil's Advocate or Steelman | Bias or stakeholder review |
| Writing or documentation | Weakness Hunt or Completeness | Tone or architecture review |
| Code or product | Code Review or Production Readiness | Contradiction or Hallucination Hunt |
| Prompt, skill, or workflow | Weakness Hunt or Information Architecture | Completeness or Honesty Check |

### Step 3 — Synthesize only when needed
If the library does not contain a prompt that fits well, generate a new prompt that preserves the user's desired loop:

1. identify weaknesses
2. challenge with a skeptical expert perspective
3. audit assumptions and logical consistency
4. check completeness and missing angles
5. improve clarity and teaching quality
6. strengthen practical usefulness
7. add deeper or non-obvious insight

Keep the custom prompt aligned to the task's domain. For example, code tasks should still check correctness, edge cases, performance, and security; research tasks should still check factual grounding and uncertainty.

### Step 4 — Present the proposal
Use `templates/approval-prompt.md` and include:

- the selected library prompt name, or `generated prompt`
- the prompt text itself
- a short reason it fits the task
- any secondary lens being carried along
- a concrete example if the user would benefit from seeing one

End by asking for approval. Do not run the self-evaluation loop until the user explicitly approves or asks for a revision.

### Step 5 — Run the self-evaluation loop after approval
When approved, apply the prompt to the completed response and report the result in this order:

1. top weaknesses and gaps
2. skeptical expert critique
3. assumption and logic audit
4. completeness and missing angles
5. clarity, structure, and teaching quality improvements
6. practical usefulness and real-world applicability
7. deeper or non-obvious insights

If the task calls for a revision, produce an improved answer after the critique. If the user only wants the evaluation, stop after the report and do not rewrite the original answer.

## Quick Reference

| Need | Read |
| --- | --- |
| Prompt selection rules | `references/prompt-selection-map.md` |
| Output format for approval | `templates/approval-prompt.md` |
| Test prompts | `evals/evals.json` |
| Grading checklist | `evals/grade_rubric.md` |

## Limitations

- Does NOT replace factual verification with self-critique alone
- Does NOT choose a prompt without considering the original task type
- Does NOT run the critique loop before the user approves it
- Does NOT force the same evaluation lens on every task
