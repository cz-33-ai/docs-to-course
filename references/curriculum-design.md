# Curriculum Design for Tool Docs

> **When to read this:** Phase 2, after analyzing the docs. Your job is to turn a reference *tree* into a learning *route* for an end-user.

## The core move: reference → route

Documentation is organized for lookup (by feature, by surface, alphabetically). A course is organized for *learning* — a sequence where each step earns the next. Do not mirror the docs' table of contents. Re-sequence it.

The spine of every tool course:

> **First win → mental model → core workflows → choosing surfaces → make it yours → going further → when things break → reference map.**

That's the *full* menu. Most courses use **4–8** of these. Pick what this tool actually needs.

## The module menu

This is a **menu, not a checklist.** Each row is a candidate module; choose and merge to fit the tool.

| # | Module | What it does | Why an end-user cares |
|---|--------|--------------|------------------------|
| 1 | **What it is & your first win** | One-paragraph "what is this," then the fastest path to a working result (the quickstart). | Confidence. They see it work before learning theory. Always include this. |
| 2 | **The mental model** | The 3–5 load-bearing concepts you must hold in your head to use the tool well. | Lets them predict behavior instead of memorizing steps. |
| 3 | **Core workflows** | The 80% daily tasks, walked step by step (with try-it checklists). | This is the actual job. The thing they came to learn. |
| 4 | **Choosing your surface** | When to use which entry point (App vs CLI vs IDE vs web vs API). | Many tools have several surfaces; picking right saves frustration. Skip if the tool has only one surface. |
| 5 | **Make it yours** | The configuration/customization that matters for real use (config files, settings, rules, permissions). | Moves them from "default user" to "set up for my work." |
| 6 | **Going further** | Power features: automation, integrations, extensions/plugins, scripting/SDK. | The "I didn't know it could do that" upgrade. |
| 7 | **When things break** | Common failure modes, error messages, safety/permission boundaries, how to recover. | Self-sufficiency — the difference between abandoning and persevering. |
| 8 | **Reference map & next steps** | A guided tour of the docs: glossary, where each thing lives, what to read next. | Turns the course into an on-ramp to the full docs. |

### How to choose
- **Small / single-surface tool (CLI utility, library, one app):** Modules 1, 2, 3, and one of {5, 7}. ~4 modules.
- **Mid-size product:** 1, 2, 3, 5, 7 (+ 4 if multi-surface). ~5–6 modules.
- **Large platform (e.g. an agent with App + CLI + IDE + web + config + automation, like Codex):** 1, 2, 3, 4, 5, 6, 7, and maybe 8. ~7–8 modules — use the parallel build path.

Fewer, deeper modules beat more, thinner ones. If two menu items are thin for this tool, merge them (e.g. "Make it yours" + "Going further").

## The arc within the course

1. **Start where the learner already is.** They want a result. Module 1 delivers one fast.
2. **Then explain why it worked.** The mental model lands better *after* the first win, not before.
3. **Zoom from "do the common thing" → "do it your way" → "do the advanced thing."**
4. **End with safety nets and a map** so they can keep going without you.

## The arc within each module

Every module follows: **objectives ("here's what you'll be able to do") → why care → the concept (with a metaphor) → see it / do it → recap (the takeaways) → check yourself (quiz).** The objectives card sets expectations up front; the recap closes the loop before the quiz tests it.
- **Why care** (1–2 sentences): the practical payoff.
- **Concept + metaphor**: one fresh metaphor, then ground it in the actual tool.
- **See it / do it**: a workflow animation, a command↔English block, a you↔tool conversation, and/or a "try it" checklist.
- **Check yourself**: a scenario quiz at the end.

## Module contents checklist

Each module:
- A **learning-objectives card** right after the header (3–4 "you'll be able to…" capabilities) — see `interactive-elements.md`.
- A **recap card** in its own screen right before the quiz (3–4 key takeaways). Objectives and recap must mirror each other: every objective has a matching takeaway, and both line up with the quiz.
- 3–6 screens, one idea per screen.
- ≥1 **command/config ↔ plain-English** block (where the tool has commands/config).
- ≥1 **interactive element** (quiz / animation / decision picker / try-it checklist).
- 1–2 **"aha!" callouts** (a practical tip or non-obvious behavior).
- A **fresh metaphor** — never reused, never "restaurant."

Across the whole course, ALL of these must appear at least once:
- A **workflow / data-flow animation**.
- A **you ↔ tool conversation** (group-chat element).
- **Glossary tooltips** on tool-specific terms and acronyms (first use per module).
- **Scenario quizzes** (one per module).

Strongly encouraged for end-user courses:
- **"Try it" checklists** — concrete steps the learner performs in the real tool, with expected results. This is how end-users actually learn.
- **Decision picker** — "Which surface/command/setting for situation X?" Great for Module 4.

## Worked example: codex-docs.com (Codex — a coding agent)

The docs have surfaces (App, IDE, CLI, Web), concepts (agent, sandbox, memory/context, models, subagents, workflows), config (config file, AGENTS.md, permissions, hooks, MCP, plugins), automation (SDK, MCP server, GitHub Action), and a glossary. That's a large platform → ~7 modules:

1. **Meet Codex & your first task** — what Codex is; install + run one real task (quickstart).
2. **How Codex thinks** — mental model: agent, sandbox, context/memory, models. Why it asks for approval.
3. **Everyday workflows** — write code, understand a codebase, review, debug, automate a chore. Try-it checklists.
4. **App, CLI, or IDE?** — the surfaces and when to use each. Decision picker.
5. **Make Codex yours** — config file, AGENTS.md, permissions, rules.
6. **Going further** — MCP, hooks, subagents, plugins, automation (SDK / GitHub Action).
7. **Staying safe & unstuck** — sandboxing/permissions, cyber-safety, troubleshooting, recovery.

(Module 8 "reference map" optional — fold the glossary into tooltips throughout instead.)

Notice this is NOT the docs' nav order ("App → IDE → CLI → Web → config → admin…"). It's resequenced into a route: do something first, understand it, then widen.
