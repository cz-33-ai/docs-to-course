# Gotchas — pre-ship checklist

> **When to read this:** Phase 3 (writing modules) and Phase 4 (review). Check every item before calling a course done.

- **Don't regenerate `styles.css` / `main.js`.** Copy them verbatim from `references/`. Module files are pure `<section>` content.
- **Commands and config must be exact.** Learners copy them. Never invent flags, keys, or values; if unsure, link the source page instead of guessing.
- **No invented steps.** Every "try it" checklist step must be grounded in the docs. If the docs don't describe it, omit it or point to the page.
- **Tooltip everything unfamiliar.** Each tool-specific term or acronym gets a `.term` with `data-definition` on first use per module. Under-tooltipping is the most common failure.
- **Walls of text.** Max 2–3 sentences per block; every screen at least half visual. Convert lists → cards, sequences → step cards, explanations → translation blocks.
- **No recycled metaphors.** A fresh metaphor per concept; never default to "restaurant".
- **`data-steps` JSON is single-quote delimited.** Apostrophes inside flow-animation labels break `JSON.parse`. Avoid them or use `&apos;`.
- **Objectives ↔ recap ↔ quiz must align.** Every objective has a matching recap takeaway and is what the quiz tests.
- **Build one module at a time** (or parallel with briefs). Writing all at once makes later modules thin.
- **Each module needs ≥1 interactive element** (quiz / chat / flow / try-it), not just text and translation blocks.
- **Final check:** run `build.sh`, confirm no leftover `COURSE_TITLE`/`ACCENT_`/`NAV_DOTS` placeholders, nav dots match module count, and all `data-steps` parse.
