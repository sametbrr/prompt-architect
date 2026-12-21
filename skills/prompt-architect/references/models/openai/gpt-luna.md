---
model: GPT Luna tier (fast)
model_ids: [gpt-6-luna, gpt-5.6-luna, gpt-reserve]
last_verified: 2026-12-21
source: codex debug models catalog (codex-cli 0.179.0); OpenAI docs at learn.chatgpt.com (models, model selection)
---

# Profile: GPT Luna (fast)

The fastest, cheapest tier. The docs call Luna the most efficient model for focused, high-volume tasks, including summarization, extraction and focused coding, and say to use it for small, repeatable tasks.

| Model | Catalog description | Default effort | Levels | Context |
|---|---|---|---|---|
| `gpt-6-luna` | Fast and affordable model for easier tasks | `medium` | low…max (**no ultra**) | 272k (max 872k) |
| `gpt-5.6-luna` | Legacy fast model for simpler tasks | `medium` | low…max (**no ultra**) | 272k (max 872k) |
| `gpt-reserve` | Hidden entry: "Fast and affordable agentic coding model" | `medium` | low…max | 272k. Mapped here because its base instructions are identical to gpt-5.6-luna's *(catalog)* |

---

## Injection checklist

| Section | Action |
|---|---|
| Goal | One narrow, unambiguous objective. Split multi-objective requests and say so |
| Examples | **Add 2–5 input/output examples** for classification, extraction or format work |
| Output | **Exact format** (schema, field list, or example output) |
| Constraints | **Required** |
| Done when | **Required** |
| Verification | On gpt-6-luna, **ask explicitly** if tests or checks are wanted: its harness says "Do not add or run tests unless the user asks you to test or verify" *(catalog)* |

## Guidance

- **Effort.** The catalog default is `medium`; the docs say to start Luna at `high`. Don't recommend `ultra`; Luna supports efforts up to `max` only.
- **Fit check.** If the request is open-ended, ambiguous or needs design judgment, keep the prompt but say in Assumptions that Sol (or Astra) is the better target.
- **Determinism.** Fixed formats and examples matter more here than on the larger tiers. Prefer one fixed output shape over "use your judgment".

## Gate implications

Same as [`gpt-sol.md`](gpt-sol.md): 2 and 9 N/A, 10 warning, 11 and 12 required. Gate 5 (examples) matters most on this tier.
