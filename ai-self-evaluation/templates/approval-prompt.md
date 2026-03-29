# Proposed Self-Evaluation Prompt

[Library prompt name or "generated prompt"]

```text
[Prompt text]
```

## Why this fits

- Original task type: [factual / reasoning / code / writing / creative / mixed]
- Main risk: [what is most likely to go wrong]
- Why this prompt is the best fit: [1-2 sentences]
- Secondary lens, if any: [name or "none"]

## Approval needed

Reply `approve` to run this prompt, or `revise` if you want a different lens.

## Example

**Selected prompt:** `The Assumption Audit`

```text
List every assumption baked into your previous response. Flag which ones are weak or unverified.
Now rewrite with those assumptions either defended or removed.
```

**Why it fits:** This answer depends on judgment and tradeoffs, so the main risk is hidden assumptions rather than missing facts.

**Selected prompt:** `The Weakness Hunt`

```text
List the 3 biggest weaknesses in the response you just gave me. Be specific and brutal.
Then rewrite it fixing those weaknesses.
```

**Why it fits:** The response is a writing or workflow artifact, so the main goal is to surface structural gaps before polishing the language.

**Selected prompt:** `The Chain of Verification (CoVe) - Full Process`

```text
Follow this process exactly:
1) Draft an initial response to this prompt.
2) Plan 5–8 verification questions that would fact-check each claim in your draft.
3) Answer each verification question independently, without looking at your draft.
4) Produce a final response that is consistent with your verification answers.
5) If any claim cannot be verified, remove it or mark it uncertain.

Return as JSON: {"draft": "...", "verification_questions": [...], "verification_answers": [...], "final": "...", "uncertainties": [...]}
```

**Why it fits:** The answer contains claims that need a stricter verification pass, so the loop should be explicit and evidence-aware before revision.
