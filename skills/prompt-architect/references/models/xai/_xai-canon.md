---
last_verified: 2026-12-21
source: xAI docs at docs.grok.com (models, reasoning, text best practices, Grok Build project rules, skills, hooks, modes, plan mode, permissions, settings reference; Agents Window rules, context, cloud-agent best practices, Grok 4.5 and 4.6 model pages, Agent SDK subagents); xai-org/grok-build user guide (sessions, custom models)
---

# Grok / Grok Build canon (model-independent)

Load this with [`../_matrix.md`](../_matrix.md) and [`grok.md`](grok.md). Grok Build was not installed where this was written, so every fact comes from the docs, read through a page summariser. Wording is paraphrased; anything the docs don't cover is marked **unverified**.

---

## 1. Where the prompt lands

Grok Build is xAI's coding agent (`grok` on the command line). The docs describe a task prompt as the goal plus any constraints, grounded in real files and patterns.

- Use `@` mentions when the relevant files are known. When they are not, leave them out; the agent finds files through its own search.
- State the task, the constraints and the output format directly.
- A prompt tuned for another model needs its own tuning pass for Grok before the results are compared.

## 2. Instruction layering

- Grok Build reads `AGENTS.md`, `Agents.md`, `AGENT.md`, `CLAUDE.md`, `Claude.md`, `CLAUDE.local.md` and every `*.md` in `.grok/rules/`. It also reads `.claude/rules/` and `.cursor/rules/`. There is no `GROK.md`.
- Load order: the global `~/.grok/` first, then from the repository root down to the working directory. Deeper files win on conflicts.
- Files are loaded in full with no size cap, so long rule files cost context on every turn.
- `--rules <text>` appends to the system prompt for one run. `grok inspect` lists what was discovered.
- The desktop Agents Window has its own rule system: `.cursor/rules/<name>.mdc` with four types (always, by description, by glob, manual), plus `AGENTS.md` at the project root and `CLAUDE.md`, which is always applied. Team rules win over project rules, which win over user rules. The docs ask for rules under 500 lines each and for file references by `@path`.
- When the user asks for standing instructions for Grok Build, produce an `AGENTS.md` section and say so. `AGENTS.md` is the one file both the terminal and the desktop app read.

## 3. Prompt shape

The docs don't prefer XML tags or markdown headings (**unverified** either way). This skill uses the markdown template for Grok targets: Goal, Context, Constraints, Done when, Output. Only native function calling is documented; don't write XML tool-call formats into a prompt.

The cloud-agent guide says to treat the agent as a capable developer with little context: say how to run, test and debug the services involved, or point to the `AGENTS.md` section that does.

For API prompts the best-practices page adds caching rules: put static content first (system prompt, examples, reference documents), only append to the conversation, and pass reasoning items back exactly as received.

## 4. Reasoning effort

`reasoning_effort` (`reasoning.effort` on the Responses API), `--effort` and `/effort` in the CLI.

| Model | Values | Default |
|---|---|---|
| `grok-4.7`, `grok-4.6` | `low`, `medium`, `high`, `xhigh` | `high` |
| `grok-4.5` | `low`, `medium`, `high` (`xhigh` is treated as `high`) | `high` |
| `grok-4.3` | `none`, `low`, `medium` | `low` |

On Plus and legacy Start plans the effort is fixed at `medium` outside fast mode, so an effort recommendation has no effect there.

`none` returns a 400 on every model except `grok-4.3`. The values the CLI `--effort` flag accepts are not listed in the CLI docs (**unverified**).

Sampling: `presence_penalty` and `frequency_penalty` are not supported, and `stop` is not supported on reasoning models. Chat Completions returns a 400 for them. Temperature is allowed; the docs advise staying near the defaults.

## 5. Modes

Agent, Plan, Ask, Auto and Always-approve. Plan mode allows only markdown edits until the plan is approved, and it gates the edit tools, not the shell. The docs recommend Plan for ambiguous architecture, unclear requirements and high-impact restructures, and skipping it for one-path changes, obvious fixes, renames and pure research. The agent may enter plan mode on its own when a task looks ambiguous. For a plan-only deliverable, say so in the prompt.

**Subagents.** The parent picks a subagent from its `description`, which the docs say to write like a skill description, and delegates through the `task` tool. The docs give no template for the delegated prompt (**unverified**), so write it self-contained: context, scope and return format.

## 6. Differences from Claude and Codex prompting

| Topic | Grok Build |
|---|---|
| Structure | Not specified; markdown sections used here |
| Verification line | Not covered by the docs. Naming a check is this skill's default for agent prompts (**unverified** for Grok) |
| Done criteria | Not covered by the docs. Recommended, not enforced |
| Persistent rules | `AGENTS.md`, `CLAUDE.md`, `.grok/rules/*.md`; deeper files win |
| Skills | `SKILL.md` in `.grok/skills/`, `~/.grok/skills/`, `~/.agents/skills/` and Claude Code skill folders. `model` and `effort` frontmatter keys are accepted and not applied |
| Reasoning echo | Not covered by the docs. Omit it; the validator warns |

## 7. Detection limits

The docs name no environment variable that ordinary shell commands inherit. Hook processes receive `GROK_SESSION_ID`. With it, `detect_model.py` reads `current_model_id` from `<GROK_HOME or ~/.grok>/sessions/<encoded-cwd>/<session-id>/summary.json`. The effort is not stored there. Outside a hook, name the target or set `PROMPT_ARCHITECT_HOST=grok`.
