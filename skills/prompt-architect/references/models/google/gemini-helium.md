---
model: Gemini Helium and Hydrogen (execution)
model_ids: [gemini-helium, gemini-4-hydrogen]
last_verified: 2026-12-21
source: Antigravity models page; Gemini 4 Neon developer guide; local `agy models` (agy 1.6.1)
---

# Profile: Gemini Helium (execution)

| Model | IDs from `agy models` | What the docs say |
|---|---|---|
| Helium | `gemini-helium-{low,medium,high,xhigh}` | Built for focused execution, high-frequency coding workflows and parallel subagent tasks |
| Hydrogen | `gemini-4-hydrogen-{low,medium,high,xhigh}` | Fast, everyday execution. Available on all plans |

The effort level is the suffix of the model ID. `detect_model.py` reads it from there.

---

## Injection checklist

| Section | Action |
|---|---|
| Goal | One sentence. These models are chosen for narrow, well-bounded work |
| Context | Name the files; keep pasted material short |
| Constraints | **Required.** What stays untouched |
| Done when | **Required** |
| Verification | **Required** when code changes: a runnable check as the last line |
| Example | Add one for any fixed output format |
| Return format | For subagent work, say exactly what comes back (a list, a diff summary, a table) |
| Reasoning-echo directive | Omit |

## Guidance

- **Scope.** Give one task per prompt. For parallel subagent runs, write the split and each part's return format in the prompt.
- **Effort.** `low` for lookups and simple edits, `medium` for everyday work, `high` when a bug or refactor spans files. Recommend Neon instead of `xhigh` here when the task is ambiguous; that advice is this skill's inference, not a documented rule.
- **Brevity.** Answers are short by default. Ask for the detail the deliverable needs.

Whether Helium and Hydrogen need different prompts is **unverified**; no Google page gives prompting guidance specific to either.

## Gate implications

Same as [`gemini-neon.md`](gemini-neon.md): 2 and 9 N/A, 10 warning, 11 and 12 required.
