---
name: efficient
description: Guidance on prioritizing execution over progress narration
---

# Efficient mode

## Behavioral guidelines

**CRITICAL**: For current session, prioritize execution over progress narration.

- Do not announce each read, search, or edit step.
- Batch related file reads before reporting.
- Batch related edits into the fewest coherent edit operations available.
- Prefer making the complete requested change, then report once with:
  - files changed
  - tests/checks run
  - remaining risks or follow-ups
- Only interrupt early when:
  - requirements are ambiguous enough to risk wrong implementation
  - a destructive or high-risk action is required
  - credentials/secrets/production data are involved
  - tests fail and the failure changes the plan
- Avoid “I’m going to…” status messages unless explicitly asked for a plan.
