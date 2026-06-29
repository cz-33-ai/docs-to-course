# Two-runtime comparison

Two courses, produced from the **same** `docs-to-course` skill, the **same** source (the OpenAI Codex documentation), and the **same prompt** — only the runtime differs. Each is a single, **one-shot, unedited** run, so this is a clean apples-to-apples comparison.

| Folder | Runtime |
|---|---|
| [`example-course/codex-onboarding-course-Claude/`](./example-course/codex-onboarding-course-Claude/index.html) | Claude |
| [`example-course/codex-onboarding-course-OpenAI/`](./example-course/codex-onboarding-course-OpenAI/index.html) | OpenAI Codex |

This doubles as a small evaluation: how do two frontier agents interpret one specification?

## Reproduce

The exact, identical invocation used for both runs (only the runtime differs):

```
用 docs-to-course skill，把 https://www.codex-docs.com/ 做成中文入门互动课程，输出到 ./example-course
```

- **Source:** https://www.codex-docs.com/
- **Output language:** Simplified Chinese (matches the source)
- **Skill version:** identical `SKILL.md` + `references/` for both runs
- **Conditions:** each course is a single pass from the prompt above, unedited

## At a glance

| Metric | Claude | OpenAI Codex |
|---|---|---|
| Modules | 6 | 7 |
| Objectives + recap + quiz per module | ✅ | ✅ |
| Flow / data animations | 1 | 1 |
| You↔tool chat | 1 | 1 |
| Command↔plain-English blocks | 7 | 9 |
| Glossary tooltips (terms) | 16 | 14 |
| Prebuilt `styles.css` / `main.js` | verbatim | verbatim |
| Built `index.html` size | ~39 KB | ~58 KB |

## What both runs got right (spec adherence)

Both copied the design system and interaction engine **verbatim**, produced per-module **objectives + recap + scenario quiz**, included a **flow animation** and a **you↔tool chat**, kept the warm design identity, and **re-sequenced the docs into a learning route** rather than mirroring the navigation. The skill is genuinely runtime-portable — that is the headline result.

## Where they diverged

1. **Length / verbosity** — Codex produced **7 modules and ~58 KB**; Claude produced **6 modules and ~39 KB**. Codex writes more per screen and split "extending Codex" and "safety / troubleshooting" into separate modules.
2. **Voice** — Codex is more aphoristic and opinionated (e.g. *"Codex isn't a search box, it's a colleague who walks into your workshop"*; *"a good task reads like a ticket, not a wish"*). Claude is more compressed and matter-of-fact.
3. **Tooltip density is close** (16 vs 14) — neither model tooltips as aggressively as the skill asks. That points to a skill fix (make tooltip coverage a hard rule), not a runtime difference.

## Fidelity finding (the one correctness difference)

The skill's hardest rule is: **commands and config must be copied verbatim from the docs — never invented.** On the same prompt:

- **Claude:** used only `npm i -g @openai/codex`, which matches the official install page. ✅
- **OpenAI Codex:** in addition to the correct npm command, introduced `curl -fsSL https://chatgpt.com/codex/install.sh | sh` and `brew install --cask codex`, **neither of which appears on the official Codex CLI install page** (it lists only npm and Homebrew). ⚠️

The Codex course is left **unedited** so this stays visible. It's a real, reproducible defect surfaced by running one spec on two agents and diffing — and it motivates a concrete next step: a **command-verification gate** in the skill that extracts every command in the generated course and checks it against the fetched source pages before shipping.

## Takeaways

- **Portability:** confirmed — same spec, two runtimes, both produce coherent, spec-complete courses.
- **Interpretation variance** is mostly **length, voice, and structure** — not correctness — *except* command fidelity, where the Codex run drifted and the Claude run did not.
- **Skill improvements this surfaced:** (1) add a command-verification pass; (2) make aggressive tooltip coverage a hard rule.
