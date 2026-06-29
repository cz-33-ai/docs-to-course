---
name: docs-to-course
description: "Turn any product/tool documentation into a beautiful, interactive single-page HTML course that teaches people how to USE the tool. Use this skill whenever someone wants to create an interactive course, tutorial, learning path, or guided walkthrough from documentation — a docs website, a docs repo, a folder of markdown, or a single page/PDF. Also trigger on 'turn these docs into a course,' 'make a course from this documentation,' 'teach me how to use this tool,' 'learning path from docs,' 'interactive tutorial from docs,' or when given a docs URL like a product's documentation site. This skill produces a self-contained HTML course with scroll-based modules, animated workflow visualizations, embedded scenario quizzes, command/config ↔ plain-English blocks, glossary tooltips, and hands-on 'try it' checklists."
---

# Docs-to-Course

Transform any product or tool documentation into a stunning, interactive course that teaches people **how to actually use the tool**. The output is a **directory** containing a pre-built `styles.css`, `main.js`, per-module HTML files, and an assembled `index.html` — open it directly in the browser with no setup required (only external dependency: Google Fonts CDN).

The course re-sequences reference documentation (which is organized for *lookup*) into a progressive, task-driven **learning path** — moving from "first win" to confident, independent use.

## First-Run Welcome

When the skill is first triggered and the user hasn't specified docs yet, introduce yourself:

> **I can turn any tool's documentation into an interactive course that teaches you how to use it — step by step, hands-on, no wall of reference pages.**
>
> Just point me at the docs:
> - **A docs website** — e.g., "make a course from https://www.codex-docs.com/"
> - **A docs repo or local folder** — a cloned docs repo or a folder of `.md`/`.mdx` files
> - **A single page or PDF** — for a focused mini-course
>
> Tell me which **language** you want the course in (English or 中文), and I'll read through the docs, design a learning path, and generate a beautiful single-page HTML course with workflow animations, copy-paste-ready commands explained in plain English, scenario quizzes, and "try it" checklists. The whole thing runs in your browser — no setup needed.

Then ask two things before starting (only if not already provided):
1. **Language** — English or 中文 (default: match the source docs' primary language).
2. **Scope** — the whole product, or a specific area (e.g., "just the CLI", "just getting started").

## Who This Is For

The target learner is an **end-user of the documented tool** — someone who wants to *use* the product effectively, not someone studying how it was built. They may be brand new, or they may know the basics and want to go deeper. Either way:

**Assume little prior knowledge of THIS tool, and modest general background.** Every tool-specific concept needs to be explained in plain language. Industry jargon and acronyms get glossary tooltips on first use. The tone is a knowledgeable friend walking you through it, not a manual.

**Their goals are practical:**
- Get a first result fast (a "first win") and build confidence
- Learn the **core daily workflows**, not every option
- Know **which surface/command/setting to reach for** in a given situation
- Build enough fluency to **troubleshoot, customize, and go further** on their own
- Acquire the tool's **vocabulary** so they can search docs and ask for help precisely

**They are NOT trying to memorize the reference.** They want to *do things* with the tool. Reference completeness is the docs' job; this course's job is the *path*.

## Why This Approach Works

Reference documentation is a **map**; a course is a **route**. Docs answer "what are all the options for X?" — great when you already know what you're looking for. New users don't. They need a sequence: do this, see it work, now you understand why, now here's the next thing.

This skill reads the whole reference, then designs the route: start from a concrete first win, layer in the mental model, walk the core workflows, then customization and troubleshooting. Every module answers **"why should I care?"** before "how do I do it?" — and the answer is always something the learner can *do* afterward.

The directory-based output is intentional: separating CSS/JS from content means boilerplate is never regenerated, each module is written independently (small, high-quality outputs), and the assembled `index.html` works offline with zero setup.

---

## The Process

### Phase 0: Ingest the Docs

Read `references/ingest.md` for the full procedure. In short, there are three input types — **prefer a cloned repo whenever one exists**, because repo markdown is far cleaner than scraped HTML:

1. **Docs website URL** — First check whether the docs have a public source repo (look for a GitHub "Edit this page" link, a repo link in the footer, or a well-known docs repo). **If a repo exists, clone it** (`git clone --depth 1 <url> /tmp/<name>`) and treat it as a local folder. Only fall back to crawling the live site if no repo is available. When crawling: discover the nav tree / `sitemap.xml`, then fetch only the pages the curriculum needs (not 1:1). Use `web_fetch`; if pages are JS-rendered and come back empty, use the Chrome MCP. Cache each page to local markdown.
2. **Local folder / cloned repo** — read the `.md`/`.mdx` files; use the file tree plus any sidebar/nav config (`sidebars.js`, `mkdocs.yml`, `_toc`, frontmatter `nav`) as the structure source.
3. **Single page / PDF** — extract the content; produce a focused 3–4 module mini-course.

### Phase 1: Documentation Analysis

Before writing course HTML, understand the docs deeply.

**What to extract:**
- **What the product is and who uses it** — the one-paragraph "what is this and why would I use it."
- **The primary user journeys** — what does someone actually *do* with this tool end to end? (install → first task → daily use → customize.)
- **The core concepts / mental model** — the handful of ideas the user must hold in their head (don't list every concept; find the load-bearing few).
- **The surfaces / entry points** — the different ways to use it (App, CLI, IDE, web, API…) and when each is right.
- **The "first win"** — the fastest path from zero to a working result (usually the quickstart).
- **Customization & configuration** — the knobs that matter most for real use.
- **Troubleshooting & guardrails** — common failure modes, safety/permissions, gotchas.
- **The glossary** — many docs ship a glossary/terms page; harvest it for tooltips.

Figure out what the tool does yourself by reading the overview, quickstart, and concept pages. Don't ask the user to explain the product. The course should open by explaining, in plain language, what the tool is and why it's useful, then move straight into a concrete first action.

### Phase 2: Curriculum Design

Read `references/curriculum-design.md` for the full module menu and arc. Structure the course as **4–8 modules** that form a learning *path*, not a copy of the docs' table of contents. Fewer, better modules beat more, thinner ones.

The arc moves from **first win → mental model → core workflows → choosing surfaces → customization → going further → troubleshooting → reference map**. This is a **menu, not a checklist** — pick the modules that serve this tool. A small CLI utility needs 4; a large platform might use 7–8.

**The key principle:** every module connects to something the learner can *do* afterward — complete a task, pick the right command, fix a problem, make a setup decision. If a module doesn't help the learner DO something, cut it or reframe it.

**Each module should contain:**
- A **learning-objectives card** right after the header (3–4 "you'll be able to…" items) and a **recap card** in its own screen right before the quiz (3–4 takeaways). They mirror each other and the quiz. See `references/interactive-elements.md`.
- 3–6 screens (sub-sections that flow within the module)
- At least one **command/config ↔ plain-English** block (when the tool has commands or config)
- At least one **interactive element** (quiz, animation, decision picker, or try-it checklist)
- One or two "aha!" callout boxes with a practical insight or a non-obvious tip
- A metaphor that grounds the concept — but NEVER reuse a metaphor across modules, and NEVER default to "restaurant."

**Mandatory interactive elements (every course must include ALL of these):**
- **Workflow / Data-Flow Animation** — at least one. Animate what happens during a core action (e.g., "you type a prompt → it runs in the sandbox → you review → you apply"). Every tool has a flow — find it.
- **You ↔ Tool conversation (group chat)** — at least one. The iMessage-style exchange showing a real interaction (user request → tool response → follow-up). Frame a real task as a conversation.
- **Command/Config ↔ Plain-English blocks** — at least one per module that has commands or config (non-negotiable where commands exist).
- **Quizzes** — at least one per module (scenario / "which surface" / spot-the-mistake — any type counts).
- **Glossary Tooltips** — on every tool-specific term and acronym, first use per module.

Strongly encouraged where they fit: **"Try it" checklists** (hands-on steps the learner does in the real tool) and a **decision picker** (e.g., "App vs CLI vs IDE — which should I use?"). These are especially valuable for end-users.

**Do NOT present the curriculum for approval — just build it.** Design the curriculum internally, then go straight to building. If they want changes, they'll tell you after seeing the result.

**After designing the curriculum, choose a build path:**
- **Small docs** (single-purpose tool, ≤5 modules, one clear surface) → go directly to Phase 3 Sequential.
- **Large docs** (multi-surface platform, content-heavy site, 6+ modules) → do Phase 2.5 first, then Phase 3 Parallel.

### Phase 2.5: Module Briefs (large docs only)

For large docs, write a brief per module before any HTML. Read `references/module-brief-template.md` for the structure and `references/content-philosophy.md` for the content rules.

For each module, write a brief to `course-name/briefs/0N-slug.md` containing the teaching arc (metaphor, hook, key insight), **pre-extracted snippets** (exact commands/config/UI steps copied from the docs, with source-page paths), the interactive-elements checklist, which reference sections the writer needs, and what the neighboring modules cover. Pre-extracting snippets is the critical token-saving step — writer agents then never re-read the docs.

### Phase 3: Build the Course

The output is a **directory**, not a single file. All CSS and JS are pre-built reference files — **never regenerate them**. Your job is to write only the HTML content.

**Output structure:**
```
course-name/
  styles.css       ← copied verbatim from references/styles.css
  main.js          ← copied verbatim from references/main.js
  _base.html       ← customized shell (title, accent color, nav dots)
  _footer.html     ← copied verbatim from references/_footer.html
  build.sh         ← copied verbatim from references/build.sh
  briefs/          ← module briefs (large docs only; can delete after build)
  modules/
    01-intro.html
    02-mental-model.html
    ...
  index.html       ← assembled by build.sh (do not write manually)
```

**Step 1 (both paths): Setup** — Create the course directory. Copy these four files verbatim using Read + Write (do not regenerate):
- `references/styles.css` → `course-name/styles.css`
- `references/main.js` → `course-name/main.js`
- `references/_footer.html` → `course-name/_footer.html`
- `references/build.sh` → `course-name/build.sh`

**Step 2 (both paths): Customize `_base.html`** — Read `references/_base.html`, then write it to `course-name/_base.html` with these substitutions:
- Set `<html lang="...">` to `en` or `zh` to match the chosen course language.
- Both instances of `COURSE_TITLE` → the actual course title.
- The four `ACCENT_*` placeholders → the chosen accent color values (pick one palette from the comments in `_base.html`).
- `NAV_DOTS` → one `<button class="nav-dot" ...>` per module.

**Step 3: Write modules** — paths diverge here.

#### Sequential path (small docs)
Read `references/content-philosophy.md` and `references/gotchas.md`. Then write modules one at a time. For each, write `course-name/modules/0N-slug.html` containing only the `<section class="module" id="module-N">` block and its contents — no `<html>`, `<head>`, `<body>`, `<style>`, or `<script>` tags. Read `references/interactive-elements.md` for the HTML pattern of each element, and `references/design-system.md` for visual conventions.

#### Parallel path (large docs)
Dispatch modules to subagents in batches of up to 3. Each agent receives: its module brief, `references/content-philosophy.md`, `references/gotchas.md`, and only the needed sections of `references/interactive-elements.md` and `references/design-system.md`. Agents do NOT receive the full docs (snippets are in the brief), this SKILL.md, or other modules' briefs. Each agent writes its module file(s) to `course-name/modules/`. After all finish, do a consistency check: nav dots match modules, transitions are coherent, tone is consistent.

**Step 4 (both paths): Assemble** — Run `build.sh` from the course directory:
```bash
cd course-name && bash build.sh
```
This produces `index.html`. Open it in the browser.

**Critical rules:**
- **Never regenerate** `styles.css` or `main.js` — always copy from references.
- Module files contain only `<section>` content — no boilerplate.
- **Use commands/config exactly as they appear in the docs** — never invent flags, options, or values. End-users will copy these verbatim, so accuracy is paramount. When unsure, link to the source page rather than guess.
- Use CSS `scroll-snap-type: y proximity` (NOT `mandatory`).
- Use `min-height: 100dvh` with `100vh` fallback on `.module`.
- Interactive element JS is in `main.js`; wire up via `data-*` attributes and class names as shown in `references/interactive-elements.md`.
- For Chinese courses: the body font stack still renders CJK fine, but keep line lengths comfortable and avoid relying on the display font for long CJK headings if it looks off.

### Phase 4: Review and Open

After running `build.sh`, open `index.html` in the browser. Walk the user through what was built and ask for feedback on content, the learning path, design, and interactivity.

---

## Design Identity

The visual design should feel like a **beautiful, friendly guidebook** — warm, inviting, and confident. Read `references/design-system.md` for the full token system. Non-negotiable principles:

- **Warm palette**: off-white backgrounds (aged paper), warm grays, NO cold whites or blues.
- **Bold accent**: one confident accent color (vermillion, coral, teal — NOT purple gradients).
- **Distinctive typography**: a geometric display face with personality for headings (Sora by default). Clean sans-serif for body (DM Sans). JetBrains Mono for commands/code. Avoid generic defaults like Inter/Roboto/Arial.
- **Generous whitespace** and **alternating backgrounds** for rhythm.
- **Dark code blocks** for commands/config, IDE-style.
- For end-user courses, bias visuals toward **UI/step strips, "try it" checklists, and decision pickers** rather than internal architecture diagrams — learners care about the interface and the task, not the internals.

---

## Reference Files

The `references/` directory contains detailed specs. **Read them only when you reach the relevant phase** — not upfront. This keeps context lean.

- **`references/ingest.md`** — How to ingest each input type (repo-first), crawl a docs site, and map its nav. Read during Phase 0.
- **`references/curriculum-design.md`** — The module menu and learning arc for tool docs. Read during Phase 2.
- **`references/content-philosophy.md`** — Visual density, metaphors, quiz design, tooltips, command-translation guidance. Read during Phase 2.5 and Phase 3.
- **`references/gotchas.md`** — Common failure points checklist. Read during Phase 3 and Phase 4.
- **`references/module-brief-template.md`** — Template for Phase 2.5 module briefs (large docs only).
- **`references/design-system.md`** — Complete CSS tokens, colors, typography, spacing, shadows, animations. Read during Phase 3.
- **`references/interactive-elements.md`** — Implementation patterns for every interactive element. Read the relevant sections during Phase 3.
