# docs-to-course

> Turn product documentation into an interactive learning course — not another wall of reference pages.

`docs-to-course` is an agent-agnostic skill that transforms product docs, docs repos, or Markdown folders into a self-contained single-page HTML course. It re-sequences reference material into a practical learning path with scroll-based modules, workflow diagrams, scenario quizzes, command ↔ plain-English explanations, glossary tooltips, learning objectives, and per-module recaps.

The first case study is **Chinese Codex 101**: a Mandarin onboarding course for OpenAI Codex users, generated from the same source documentation by two different AI runtimes — Claude and OpenAI Codex — using the same skill and the same one-shot prompt.

![Docs-to-course preview](./assets/docs-to-course-demo.gif)

## See it

Two courses were generated from the same Codex documentation source and the same prompt. Only the runtime differs.

| Runtime | Course | Live demo |
|---|---|---|
| Claude | `example-course/codex-onboarding-course-Claude/` | [Open Claude course](https://cz-33-ai.github.io/docs-to-course/example-course/codex-onboarding-course-Claude/) |
| OpenAI Codex | `example-course/codex-onboarding-course-OpenAI/` | [Open OpenAI Codex course](https://cz-33-ai.github.io/docs-to-course/example-course/codex-onboarding-course-OpenAI/) |

For the evaluation details and exact reproduction prompt, see [`COMPARISON.md`](./COMPARISON.md).

## Why this matters for developer experience

Reference documentation is optimized for lookup. That is useful when developers already know what they are searching for. New users usually do not.

They need a route:

1. Get a first win.
2. Understand the mental model.
3. Learn the daily workflows.
4. Choose the right surface or command.
5. Customize safely.
6. Troubleshoot with evidence.

`docs-to-course` performs that transformation: **reference tree → learning path**. It is designed for developer onboarding, product education, and localized technical learning, especially when a product has strong documentation but a steep first-use curve.

## For OpenAI Codex onboarding

The Codex course is an independent, unofficial educational demo. It is designed for Mandarin-speaking developers who want to understand:

- what Codex is useful for;
- how to choose between App, CLI, IDE extension, and Web / Cloud;
- how sandboxing, approvals, models, and reasoning effort affect the workflow;
- how to use `AGENTS.md`, `config.toml`, rules, hooks, skills, MCP, and SDKs;
- how to review diffs, inspect logs, and avoid unsafe full-access defaults.

The goal is not to replace official documentation. The goal is to show how agent-assisted developer education can make official docs easier to learn from, localize, and reuse.

## How it works

A documented, phase-based process (see [`SKILL.md`](./SKILL.md)):

1. **Ingest** — repo-first (clone the docs source when one exists; crawl only as a fallback), or read a local folder / single page / PDF.
2. **Analyze** — extract the product's purpose, core mental model, primary user journeys, and glossary.
3. **Design the curriculum** — map the nav tree into 4–8 modules along a fixed arc: *first win → mental model → core workflows → choosing surfaces → customization → going further → troubleshooting*.
4. **Build** — assemble per-module HTML against a prebuilt design system and interaction engine.

Pedagogy and house rules live in [`references/`](./references): `ingest.md`, `curriculum-design.md`, `content-philosophy.md`, `design-system.md`, `interactive-elements.md`, `gotchas.md`, plus the prebuilt `styles.css`, `main.js`, and templates.

## Agent-agnostic by design — and verified

A skill here is a **portable spec**: structured Markdown instructions plus CSS/JS/HTML assets and an explicit, deterministic process. Nothing is bound to a specific model or runtime.

This repo ships the **proof**: the identical spec was run on **two different agents** (Claude and OpenAI Codex). Both copied the assets verbatim, followed the module structure, and produced a coherent course. The differences are documented in [`COMPARISON.md`](./COMPARISON.md). Both generated courses are left **raw and unedited** on purpose, so the evaluation is honest.

## Repository layout

```
docs-to-course/
├── SKILL.md                       # the skill: audience, process, build steps
├── references/                    # ingestion, curriculum, content rules, design system, engine
├── COMPARISON.md                  # two-runtime evaluation + reproduce prompt
└── example-course/
    ├── codex-onboarding-course-Claude/  # Claude, one-shot
    └── codex-onboarding-course-OpenAI/      # OpenAI Codex, one-shot
```

## Acknowledgements

This project was inspired by [Zara Zhang](https://github.com/zarazhangrui)'s
[**codebase-to-course**](https://github.com/zarazhangrui/codebase-to-course), which turns a
*codebase* into an interactive course. `docs-to-course` reframes that idea for **product
documentation** and an **end-user-learning** audience, with an independently written design
system, interaction engine, and content pipeline.

## License

MIT — see [LICENSE](./LICENSE). All code, content, and design in this repository are original.
"OpenAI" and "Codex" are trademarks of OpenAI; the example courses are independent, unofficial
educational material and are not affiliated with or endorsed by OpenAI.
