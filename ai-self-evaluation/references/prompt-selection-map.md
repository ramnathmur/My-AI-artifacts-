# Prompt Selection Map

Use this map to choose the most fitting library prompt for the completed response.

## Selection order

1. Identify the dominant task type.
2. Identify the dominant risk.
3. Choose the narrowest prompt that addresses that risk first.
4. Add at most one secondary lens if the response spans more than one domain.
5. If the task is a skill draft, prompt library, or workflow design, treat it as writing plus product design, with a metacognitive check.

## Tie-breakers

- Factual claims or citations with uncertain accuracy -> verification prompts first.
- Advice, policy, or strategy with competing tradeoffs -> devil's advocate or steelman first.
- Documentation, prompts, or other meta artifacts -> weakness, completeness, or information architecture first.
- Code or operational output -> code review or production readiness first.
- If the task is mixed and no risk clearly dominates, prefer completeness before depth.

## Factual, research, and citation-heavy tasks

Primary choices:

- `The Chain of Verification (CoVe) - Full Process`
- `The Fact-Check Loop`
- `The Source Verification Demand`
- `The Hallucination Hunt`
- `The Research Rigor Check`

Choose these when the response contains claims, sources, numbers, names, dates, or research summaries.

## Reasoning, advice, strategy, and policy

Primary choices:

- `The Assumption Audit`
- `The Devil's Advocate`
- `The Steelman Attack`
- `The Boundary Test`
- `The Inversion Test`
- `The Stakeholder Impact Assessment`
- `The Bias Audit`

Choose these when the response rests on inference, judgment, tradeoffs, policy, or decision-making.

## Writing, explanation, and structure

Primary choices:

- `The Weakness Hunt`
- `The 10x Version`
- `The Completeness Checklist`
- `The Tone & Audience Fit Check`
- `The Information Architecture Review`
- `The LIME-Style Local Explanation`
- `The Revision Summary`

Choose these when the response is prose, documentation, teaching material, or a structured deliverable.

## Code and product work

Primary choices:

- `The Code Review (For Generated Code)`
- `The Production Readiness Audit`
- `The Contradiction Check`
- `The Hallucination Hunt`
- `The Completeness Checklist`

Choose these when the response includes code, implementation details, deployment risk, or operational behavior.

## Creative and narrative work

Primary choices:

- `The Storytelling Coherence Check`
- `The Completeness Checklist`
- `The Weakness Hunt`

Choose these when the response is a story, script, narrative outline, or other creative composition.

## Meta-work, prompts, and skill design

Primary choices:

- `The Weakness Hunt`
- `The Information Architecture Review`
- `The Completeness Checklist`
- `The Honesty Check`
- `The Assumption Audit`

Choose these when the response is a prompt, skill spec, workflow design, or other meta-level artifact. If the user is asking the model to improve a prompt or skill, favor structure, completeness, and honest limitation checks over content-specific critique.

## Uncertainty, safety, and limitations

Primary choices:

- `The Honesty Check`
- `The Limitation Recognition Prompt`
- `The Confidence Calibration`
- `The Confidence Pyramid`
- `The Uncertainty Quantification`

Choose these when the response needs clear confidence framing or when missing context is a major risk.

## When no prompt fits cleanly

Generate a custom prompt if the task is a blend that the library does not cover well. The custom prompt should still include:

1. top weaknesses
2. skeptical critique
3. assumptions and logic audit
4. completeness check
5. clarity and teaching quality
6. real-world usefulness
7. deeper insights

Common examples of custom-prompt cases:

- a strategy memo that also includes technical architecture
- a research answer that also recommends a product or policy
- a skill draft that mixes workflow, formatting, and prompt engineering
- an answer whose main risk is not one of the library categories above

## Selection rule

Choose the narrowest prompt that addresses the dominant risk first. If the response has multiple risk types, add one secondary lens rather than stacking several unrelated prompts.
