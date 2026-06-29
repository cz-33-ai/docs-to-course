# docs-to-course

**An agent-agnostic skill that turns product documentation into a beautiful, interactive learning course.**

Point it at a docs site, a docs repo, or a folder of Markdown, and it produces a self-contained single-page HTML course — scroll-based modules, animated workflow diagrams, scenario quizzes, command↔plain-English blocks, glossary tooltips, and per-module learning objectives and recaps. No build step, no dependencies (only Google Fonts), works offline.

🔗 **Live demo:** a full course generated from the OpenAI Codex docs → [codex-onboarding-course](https://<your-username>.github.io/codex-onboarding-course/)

---

## Why this exists

Reference documentation is a **map** — organized for lookup, exhaustive, alphabetical. Great when you already know what you're searching for. New users don't. They need a **route**: do this, see it work, understand why, then the next thing.

`docs-to-course` does that transformation — **reference tree → learning path**. It reads the whole reference, then re-sequences it into a progressive, task-driven course aimed at people who want to *use* the tool, not study how it was built.

## How it works

A documented, phase-based process (see [`SKILL.md`](./SKILL.md)):

1. **Ingest** — repo-first (clone the docs source when one exists; crawl only as fallback), or read a local folder / single page / PDF.
2. **Analyze** — extract the product's purpose, the core mental model, the primary user journeys, and the glossary.
3. **Design the curriculum** — map the nav tree into 4–8 modules along a fixed arc: *first win → mental model → core workflows → choosing surfaces → customization → going further → troubleshooting*.
4. **Build** — assemble per-module HTML against a prebuilt design system and interaction engine.

The pedagogy and house rules live in [`references/`](./references): `ingest.md`, `curriculum-design.md`, `content-philosophy.md`, `design-system.md`, `interactive-elements.md`, `gotchas.md`, plus the prebuilt `styles.css`, `main.js`, and templates.

## Agent-agnostic by design

A skill here is just a **portable spec**: structured Markdown instructions plus CSS/JS/HTML assets and an explicit, deterministic process. Nothing in it is bound to a specific model or runtime.

- **Portable parts (100% of it):** `SKILL.md` + `references/` — readable and executable by any agent runtime that supports a "skills"/instructions convention.
- **What a runtime provides:** file read/write, a shell (for the optional repo clone and the one-line `build.sh` assembly), and web fetch for the crawl path.

> Status: the included demo course was produced by running this spec end-to-end on one runtime. The spec itself carries no runtime-specific dependencies; porting to another skills-capable agent is a matter of placing the folder where that agent discovers skills.

## Repository layout

```
docs-to-course/
├── SKILL.md                     # the skill: audience, process, build steps
└── references/
    ├── ingest.md                # repo-first ingestion + crawl fallback
    ├── curriculum-design.md     # reference → route module menu
    ├── content-philosophy.md    # density, metaphors, quizzes, tooltips
    ├── design-system.md         # design tokens + module skeleton
    ├── interactive-elements.md  # HTML patterns for every element
    ├── gotchas.md               # pre-ship checklist
    ├── module-brief-template.md # parallel-build brief template
    ├── styles.css  main.js      # prebuilt design system + interaction engine
    └── _base.html  _footer.html  build.sh
```

## License & acknowledgements

MIT — see [LICENSE](./LICENSE). All code, content, and design in this repository are original.

Concept inspired by the idea of turning a codebase into an interactive course; this project reframes that idea for **product documentation** and an **end-user-learning** audience, with an independent design system and interaction engine.
