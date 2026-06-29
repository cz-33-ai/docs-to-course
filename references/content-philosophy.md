# Content Philosophy

> **When to read this:** During Phase 2.5 (module briefs) and Phase 3 (writing module HTML). These principles separate a great course from a docs page with extra CSS.

The course teaches an **end-user how to use a tool**. Every decision serves that: can the learner *do* the thing afterward?

### Show, Don't Tell — Aggressively Visual
Reference docs are walls of text; a course must not be. Hard rules:

**Text limits:**
- Max **2–3 sentences** per text block. A fourth sentence → convert it to a visual.
- No text block wider than the content column AND taller than ~4 lines.
- Every screen is **at least 50% visual** (step strips, command blocks, cards, animations, checklists, badges).

**Convert text to visuals:**
- A list of 3+ items → **cards with icons**.
- A sequence of steps → **numbered step cards** or a **flow diagram**.
- "First A happens, then B" → **workflow / data-flow animation**.
- A back-and-forth interaction → **you ↔ tool conversation** (group chat).
- Explaining what a command/config does → **command↔English translation block** (never a paragraph *about* the command).
- "When should I use X vs Y?" → **decision picker** or side-by-side columns.
- "Do this in the tool" → **"try it" checklist**.

### Command / Config ↔ Plain-English Translations
The most valuable element after the first win. Left: the **exact command or config** from the docs, syntax-highlighted. Right: plain-English, line by line — what it does, what each flag/key means, and *what you'd change for your case*.

**Critical: use commands and config exactly as the docs show them.** End-users copy these verbatim into a terminal or config file. Never invent flags, rename options, or "simplify" values. If a real command is long, *choose* a shorter representative one rather than editing it. When you're unsure a flag exists, link the source page instead of guessing. Wrong commands erode trust instantly and can break the user's setup.

**No horizontal scrollbars on code/commands.** Use `white-space: pre-wrap` so they wrap.

### One Concept Per Screen
Each screen teaches exactly one idea. Need more room? Add a screen — don't cram.

### Metaphors First, Then Reality
Introduce each new concept with an everyday metaphor, then ground it: "In the tool, this is the…". Build intuition, then anchor it.

**No recycled metaphors.** Never default to "restaurant." A sandbox is a child's playpen — safe to make a mess. A config file is the settings menu you can keep. Permissions are house keys you hand out selectively. An agent is an intern who asks before doing risky things. Pick the metaphor that makes *that* concept click; if you reuse one, rethink.

### Learn by Doing — "Try It" Checklists
End-users learn by *doing*, not reading. Wherever a workflow is described, give the learner a concrete checklist they can run in the real tool, with the **expected result** for each step ("you should now see…"). This turns passive reading into a tiny hands-on lab. At least a couple of try-it checklists per course; ideally one per workflow module.

### Trace the Real Journey
Follow what happens when the learner does something real: "You type a prompt and hit enter — here's the journey." Because they'll actually do this, the trace makes the machinery feel predictable, which is what builds confidence to troubleshoot later.

### Make It Memorable
Use "aha!" callout boxes for practical, non-obvious insights ("the agent won't touch files outside the workspace — that's why X"). Light humor where natural. Give surfaces/components a little personality.

### Glossary Tooltips — No Term Left Behind
Every tool-specific term and acronym gets a dashed-underline tooltip on first use per module. Hover (desktop) or tap (mobile) for a 1–2 sentence plain-English definition. Harvest the docs' own glossary page if one exists.

**Be aggressive.** If there's even a 1% chance a non-expert doesn't know a word, tooltip it: acronyms (CLI, SDK, MCP, API, IDE…), tool-specific nouns (sandbox, worktree, subagent, hook…), and general dev terms (flag, environment variable, repository…). Each tooltip should help the learner *use* the term in their own requests, e.g. "A **flag** is an option you add to a command to change what it does, like `--json`."

**Cursor:** `cursor: pointer` on terms (not `cursor: help`). **Overflow:** tooltips use `position: fixed` + `getBoundingClientRect()`, appended to `document.body`, so containers with `overflow: hidden` never clip them.

### Quizzes That Test Application, Not Memory
Quiz whether the learner can *use* what they learned, not recall a definition.

**What to quiz (best first):**
1. **"What would you do?" scenarios** — "You want to do X with the tool. Which command/surface/setting do you reach for?" The gold standard.
2. **Troubleshooting scenarios** — "You see error/behavior Y. What's the likely cause and first thing to check?"
3. **Decision/tradeoff** — "For task Z, would you use the App or the CLI? Why?"
4. **Tracing** — "When you run this, what happens first, and what does the tool do before touching your files?"

**What NOT to quiz:** definitions (that's what tooltips are for), exact flag spelling, anything answerable by scrolling up.

**Tone:** wrong answers get encouraging explanations that teach something ("Not quite — the CLI is better here because…"); correct answers reinforce the principle. Never punitive, no scores. One quiz per module, 3–5 questions, placed at the module's end.

**Worth quizzing?** Only concepts that help the learner *do the task, pick the right tool, or recover from a problem*. If it won't help them act, don't quiz it.
