---
last_verified: 2026-12-21
source: Antigravity docs (rules, skills, models, CLI modes and effort, plan, walkthrough, learn/prompting, learn/context-and-tokens, cli/best-practices, commands/goal, subagents, statusline, hooks); Gemini prompting strategies (covers the Gemini 3 and 4 series); Gemini 4 Carbon and Neon developer guides; local `agy models` and `agy --help` (agy 1.6.1)
---

# Gemini / Antigravity canon (model-independent)

Load this with [`../_matrix.md`](../_matrix.md) and exactly one Gemini profile. It covers what holds for the Gemini models that Antigravity runs. Facts read from the local CLI are marked *(cli)*. The docs were read through a page summariser, so wording is paraphrased; anything the sources don't cover is marked **unverified**.

---

## 1. Where the prompt lands

A task prompt in Antigravity goes to an agent that plans, edits, runs commands and reports. The docs' own advice for task prompts:

- State the goal, the constraints and the definition of done up front.
- State negative constraints explicitly.
- End the prompt with a runnable check.
- Show one concrete example when the output has a custom format.
- Use `/plan` when a written plan should be reviewed before any edit.

After a task the agent writes a walkthrough artifact that lists the verification commands it ran and their output. Asking for a check in the prompt gives that walkthrough something real to report.

## 2. Instruction layering (AGENTS.md, GEMINI.md, rules)

- Workspace files, searched from the workspace folder up to the repository root: `AGENTS.md` or `GEMINI.md`, `.agents/AGENTS.md` or `.agents/GEMINI.md`, and `.agents/rules/*.md` (legacy `.agent/rules/*.md`).
- Rules in subfolders below the workspace folder are not loaded, even when the agent edits files there.
- Global files: `~/.gemini/AGENTS.md` or `GEMINI.md`, `~/.gemini/config/AGENTS.md` or `GEMINI.md`, and `~/.gemini/config/rules/*.md`.
- Rules are cumulative. Every file found is combined into the prompt, and no precedence is documented. Avoid rules that contradict each other across files.
- Limits: a single rule file is truncated past 24,000 bytes. Global and `always_on` rules share a 20,000-token budget; past it the largest files are reduced to pointers.
- Files in `rules/` need YAML frontmatter with `trigger: always_on | model_decision | glob | manual`. `AGENTS.md` and `GEMINI.md` need none.
- When the user asks for standing instructions for Antigravity, produce an `AGENTS.md` section (it is also read by Codex and Grok Build) and say so. Use a `rules/` file with a `glob` trigger for path-specific rules.

## 3. Prompt shape

The Gemini prompting guide accepts XML-style tags or markdown headings and asks for one format used consistently inside a prompt. This skill uses the markdown template ([`assets/templates/refined-prompt-markdown.tmpl`](../../../assets/templates/refined-prompt-markdown.tmpl)) for Gemini targets and XML only when the output is parsed downstream or the content has many distinct parts.

- **Long context.** Supply the context first and put the specific instruction or question at the very end. Critical constraints, persona and output format belong in the system instruction or at the start.
- **Verbosity.** These models answer directly and briefly by default. Ask for detail explicitly when the deliverable needs it.
- **Examples.** The guide recommends few-shot examples as a default and warns that too many cause overfitting. One to three is the working range.
- **Tone.** Avoid unnecessary or overly persuasive language. Plain statements work.
- **Sampling.** Newer Gemini models deprecate `temperature`, `top_p` and `top_k`; leave them out of API requests.
- **Verification loop.** The CLI best-practices page asks for a local check (tests, build, format) named in the prompt, as in "Implement feature X in main.py. Run npm test afterward to verify the build."
- **Files.** Reference files by `@path`. The path is passed, not the contents, so it costs little context.
- **Large work.** The docs split it into explore, then plan (an Implementation Plan artifact), then execute. Write one prompt per phase instead of one prompt for all three.

## 4. Effort

In Antigravity the effort is part of the model choice. `agy models` lists each model once per level, for example `gemini-helium-high` *(cli)*, and `agy --effort` accepts `none | low | medium | high | xhigh | max` *(cli)*.

| Level | Documented use |
|---|---|
| `low` | Quick lookups, syntax checks, straightforward edits |
| `medium` | Everyday software engineering. The app default |
| `high` | Complex architecture, subtle bugs, multi-file refactors |
| `xhigh` / `max` | Only on models that publish that variant. Neon, Helium and Hydrogen offer `xhigh` ("Extra" in the app) |

`none` is accepted by the CLI and not described in the docs (**unverified**).

## 5. Modes

`agy --mode` accepts `accept-edits`, `auto` and `plan` *(cli)*. Plan mode uses read-only search and file tools and produces an Implementation Plan artifact with task breakdowns and verification checkpoints. A plan requested with `/plan` always waits for approval. For a plan-only deliverable, say so in the prompt and recommend plan mode.

**Goal mode.** `/goal <objective>` keeps the agent working until it declares the goal complete or the user stops it; there is no iteration cap and one goal is active per conversation. The docs ask for explicit, verifiable completion criteria that name the evidence (the tests of a package pass, `npm run build` exits zero, a benchmark threshold) and a scope limited to named packages or files. For large changes they recommend `/plan` first, then `/goal`. Which models support it is not stated (**unverified**). A prompt written for `/goal` therefore needs the Done when section more than any other.

**Subagents.** A subagent gets a role and an initial prompt and does not inherit the parent's conversation, so a delegated prompt must carry its own context, scope and return format. It sends one result message back to the parent. Custom subagents are markdown files with frontmatter in `.agents/agents/` or `~/.gemini/config/agents/`; the planner delegates by their `description`. The docs give no template for the delegated prompt.

## 6. Differences from Claude and Codex prompting

| Topic | Gemini in Antigravity |
|---|---|
| Structure | XML or markdown, one format per prompt |
| Instruction position | After long context, at the end |
| Verification line | **Add**: end with a runnable check |
| Done criteria | **Add**: definition of done up front |
| Examples | Recommended by default, few |
| Persistent rules | `AGENTS.md` / `GEMINI.md` and `rules/*.md`, cumulative |
| Reasoning echo | Not covered by the docs. Omit it; the validator warns |

## 7. Detection limits

Antigravity does not expose the session model to ordinary child processes. The docs give it only to status line scripts and hooks. `detect_model.py` therefore cannot see an Antigravity session: name the target, or set `PROMPT_ARCHITECT_HOST=antigravity` and optionally `PROMPT_ARCHITECT_MODEL`. Antigravity also offers Claude models; a Claude target there uses the Claude profile.
