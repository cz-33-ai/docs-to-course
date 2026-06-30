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

Reference documentation is optimized for lookup: complete, precise, and organized around concepts or APIs. That works well once developers already know what they are looking for. New developers usually do not. They need a guided path: get a first win, understand the mental model, try the core workflows, then learn how to customize and troubleshoot.

`docs-to-course` turns reference documentation into that learning path. It reads the docs as source material, re-sequences them into a progressive course, and adds interactive teaching elements such as workflow diagrams, scenario quizzes, command-to-plain-English blocks, glossary hints, learning objectives, and recaps.

The goal is not to replace official documentation. The goal is to create an onboarding layer on top of it — especially useful for developer education, localization, workshops, and product launches where users need to become productive quickly.

## Case study: Chinese Codex onboarding

The first case study uses the OpenAI Codex documentation as source material and generates a Mandarin-language onboarding course for developers who are new to Codex.

The course is designed around practical developer questions:

- What is Codex good at?
- Should I start from the App, CLI, IDE extension, or Web?
- How do sandboxing and approvals affect what Codex can do?
- How should I write a first task?
- How do AGENTS.md, config files, rules, and hooks shape Codex behavior?

This is an independent, unofficial educational demo. It is not affiliated with or endorsed by OpenAI.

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
