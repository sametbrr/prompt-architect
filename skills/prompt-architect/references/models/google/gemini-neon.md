---
model: Gemini Neon, Carbon and Orchestrator (planning and deep reasoning)
model_ids: [gemini-4-neon, gemini-4-carbon, gemini-orchestrator]
role: default Gemini profile
last_verified: 2026-12-21
source: Antigravity models page; Gemini 4 Neon and Carbon developer guides
---

# Profile: Gemini Neon ★ default Gemini profile

The default for Antigravity sessions and for unknown Gemini models. The model IDs above follow the pattern `agy models` prints for Hydrogen and Helium and are **unverified**.

| Model | What the docs say |
|---|---|
| Neon | The default model for new conversations. Thinking levels low, medium, high (default) and xhigh |
| Carbon | For work where every intermediate step needs maximum reasoning depth on a single model. Thinking levels low, medium (default) and high |
| Orchestrator | A larger planner model plans and reviews; a faster executor does searches, edits, builds and tests |

---

## Injection checklist

| Section | Action |
|---|---|
| Goal | One or two sentences, with the outcome first |
| Context | Before the instructions when it is long |
| Constraints | **Required.** Include the explicit negatives |
| Done when | **Required** |
| Verification | **Required** when code changes: a runnable check as the last line |
| Example | Add one when the output has a custom format |
| Output | Ask for detail or structure when needed; the default is brief |
| Plan-only line | Add for a plan or review, and recommend `/plan` |
| Reasoning-echo directive | Omit |

## Guidance

- **Length targets.** The Neon guide says the model does not follow length targets. Ask for a structure (sections, a table, a maximum number of items) instead of a word count.
- **Thinking controls.** On Neon, `thinking_budget` and `thinking_level="MINIMAL"` return a 400. On Carbon, `thinking_budget` is deprecated and in-range `temperature` and `top_p` are silently ignored. Don't put either in a prompt's API notes.
- **Carbon.** Choose it only when the reasoning depth matters at every step. For routine edits say in Assumptions that Helium or Hydrogen costs less.
- **Orchestrator.** The executor does the edits. Write the prompt for the planner: outcome, constraints and how the result is checked. Leave the step list out.

## Gate implications

| Gate | Behaviour on this profile |
|---|---|
| 2 XML isolation | N/A (markdown or XML, one format) |
| 9 No over-verification | N/A (verification is wanted) |
| 10 No reasoning echo | Warning |
| 11 Scope boundary | **Required** |
| 12 Completion criteria | **Required** |
