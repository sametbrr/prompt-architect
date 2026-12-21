---
model: GPT Astra tier (frontier)
model_ids: [gpt-6.3-astra, gpt-6.2-astra, gpt-6-astra]
last_verified: 2026-12-21
source: codex debug models catalog (codex-cli 0.179.0); OpenAI docs at learn.chatgpt.com (models, long-running work, what's new: GPT-6.3 Astra) and the latest-model guide
---

# Profile: GPT Astra (frontier)

The docs say to choose GPT-6.3 Astra for demanding work across code, apps or research when it appears in the model picker. It can work on a single request for hours, checking its own progress, follows project conventions and tests the changes it makes.

| Model | Catalog description | Default effort | Levels | Context |
|---|---|---|---|---|
| `gpt-6.3-astra` ★ | Our most capable and intuitive model | `low` | low…max, **ultra**, **persistent** | 272k (max 872k) |
| `gpt-6.2-astra` | Previous generation model for complex coding and professional work | `low` | low…max, **ultra** | 272k (max 872k) |
| `gpt-6-astra` | Previous generation model for complex coding and professional work | `low` | low…max, **ultra** | 272k (max 872k) |

gpt-6.2-astra shares its base instructions with gpt-6.2-sol, and gpt-6-astra with gpt-6.1-terra *(catalog)*. gpt-6.3-astra has its own. The prompting difference between the tiers is about the kind of task, not syntax.

---

## Injection checklist

| Section | Action |
|---|---|
| Goal | State the outcome and why it matters. Astra gets ambiguous, ambitious work, so give intent rather than a step list |
| Context | Point to sources and constraints; let it plan |
| Constraints | **Required**: what stays untouched, what needs approval |
| Done when | **Required** (both modes) |
| Verification | **Required** when code or data changes. For unattended runs, define how the result is verified |
| Step list | Keep it short or leave it out. The docs say to start with the result and describe a process only when the process itself matters |
| Plan-only line | **Required** for a plan or review. gpt-6.3-astra and gpt-6.2-astra are told to carry out a plan instead of ending the turn with one *(catalog)* |
| Style instructions | Leave out broad formatting, coding-style and frontend rules on gpt-6.3-astra. Keep only the conventions and output formats the work depends on |

## Guidance

- **Effort.** Defaults to `low` *(catalog)*; the docs suggest it for a quick first pass on gpt-6.3-astra. For the hard, open-ended work Astra is chosen for, recommend `high` or above, and `ultra` when the task splits into parallel parts. Say how the parts divide.
- **Persistent mode.** Only gpt-6.3-astra lists it. For work meant to run for hours, write the goal so the agent can verify its own progress: outcome, constraints, definition of done, check. Note in Assumptions that it can use far more tokens.
- **Boilerplate.** Don't ask for a fixed "summary and next steps" ending on gpt-6.3-astra; the latest-model guide says to remove it.
- **Substitutions.** If the exact result may not be achievable, ask it to check with the user before delivering a different one.
- **When not to use it.** Routine edits and scans cost less on Sol or Terra. If the user's task is narrow, say in Assumptions that a cheaper tier would do.

## Gate implications

Same as [`gpt-sol.md`](gpt-sol.md): 2 and 9 N/A, 10 warning, 11 and 12 required.
