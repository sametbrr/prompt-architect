---
model: Grok 4.x in Grok Build
model_ids: [grok-4.7, grok-4.6, grok-4.5, grok-4.3, grok-build]
role: default Grok profile
last_verified: 2026-12-21
source: xAI docs at docs.grok.com (models, Grok 4.7 page, reasoning guide, Grok Build model pages)
---

# Profile: Grok ★ default Grok profile

One profile covers the current Grok models; the docs give no per-model prompting differences. Unknown `grok-*` IDs land here with a note.

| Model | What the docs say | Context | Default effort |
|---|---|---|---|
| `grok-4.7` | Frontier model for coding, agentic tasks and knowledge work. Checks its own results more carefully than Grok 4.6 | 500k (256k default window in Grok Build) | `high` |
| `grok-4.6` | No stated purpose | 500k | `high` |
| `grok-4.5` | No stated purpose. A Grok Build guide names it as the starting model for new sessions | 500k | `high` |
| `grok-4.3` | No stated purpose. The only model that accepts effort `none` | 1M | `low` |

`grok-build` appears in the settings reference as an example default model ID; which model it selects is **unverified**. Fast variants exist in Grok Build and not in the public API. The `grok-4.20-*` IDs (reasoning, non-reasoning, multi-agent) have no profile; on the multi-agent one, effort sets the agent count and not the depth.

---

## Injection checklist

| Section | Action |
|---|---|
| Goal | One or two sentences |
| Context | `@path` for known files. Leave files out when unsure |
| Constraints | **Required.** The docs name constraints as part of every task prompt |
| Done when | Recommended |
| Verification | Recommended when code changes: name the command |
| Output | State the format directly |
| Plan-only line | Add for a plan or review, and recommend Plan mode |
| Reasoning-echo directive | Omit |

## Guidance

- **Effort.** `grok-4.7`, `4.6` and `4.5` start at `high`. Recommend `medium` or `low` for narrow edits and `xhigh` (4.6 and later) for hard, multi-file work.
- **Self-checking.** Grok 4.7 is described as checking its own results more carefully. Name one real check and leave out general "review your work" lines.
- **Rule files.** Grok Build also loads `CLAUDE.md` and `.claude/rules/`. A prompt written for a repository that has Claude-specific rules will run under them here too; mention that in Assumptions when it matters.

## Gate implications

| Gate | Behaviour on this profile |
|---|---|
| 2 XML isolation | N/A |
| 9 No over-verification | N/A |
| 10 No reasoning echo | Warning |
| 11 Scope boundary | **Required** |
| 12 Completion criteria | N/A (recommended, not enforced) |
