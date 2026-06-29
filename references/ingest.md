# Ingesting Documentation

> **When to read this:** Phase 0, before any analysis. Your goal is to end up with clean, local markdown (or text) for the doc pages the course will need — and a map of how the docs are organized.

The golden rule: **prefer a source repo over scraping.** Repo markdown is clean, complete, and free of nav chrome, ads, and JS-rendering problems. Scrape only when no repo exists.

---

## Decision flow

```
Input given
│
├─ Local folder / cloned repo?  ───────────────►  Path B (Local)
│
├─ Docs website URL?
│     │
│     ├─ Has a discoverable source repo?  ─────►  clone it ──► Path B (Local)
│     └─ No repo found?  ──────────────────────►  Path C (Crawl)
│
└─ Single page or PDF?  ───────────────────────►  Path D (Single)
```

---

## Path A: Find the repo behind a docs site (do this FIRST for any URL)

Before crawling, spend a moment looking for the source repo — it usually exists for technical docs.

Where to look:
- An **"Edit this page" / "Edit on GitHub"** link on doc pages (most Docusaurus, MkDocs, VitePress, Mintlify, GitBook sites have one). Fetch one content page and search the HTML for `github.com`, `edit`, `gitlab`.
- A repo link in the **footer**, **header**, or **README**.
- The site generator's conventions: Docusaurus → `/docs` folder in repo; MkDocs → `docs/` + `mkdocs.yml`; VitePress → `docs/`; Mintlify → `mint.json` + `.mdx`.
- Try an obvious guess: many docs live at `github.com/<org>/<product>` or `github.com/<org>/docs`.

If you find a repo:
```bash
git clone --depth 1 <repo-url> /tmp/<name>
```
Then locate the docs directory inside it (often `docs/`, `content/`, `src/content/`, or the repo root) and proceed as **Path B**.

If you genuinely can't find a repo, fall back to **Path C (Crawl)**.

---

## Path B: Local folder / cloned repo

1. **Map the structure.** Build the doc tree from the filesystem AND the nav config — the nav config encodes intended reading order, which the raw file tree doesn't:
   - Docusaurus: `sidebars.js` / `sidebars.ts`
   - MkDocs: `nav:` in `mkdocs.yml`
   - VitePress: `themeConfig.sidebar` in `.vitepress/config.*`
   - Mintlify: `navigation` in `mint.json` / `docs.json`
   - GitBook: `SUMMARY.md`
   - Frontmatter: `sidebar_position`, `order`, `nav` keys
   ```bash
   find /tmp/<name> -name '*.md' -o -name '*.mdx' | head -100
   cat /tmp/<name>/sidebars.* /tmp/<name>/mkdocs.yml 2>/dev/null
   ```
2. **Read the load-bearing pages**: overview/index, quickstart/getting-started, concepts, and the glossary if present. Skim the rest to understand coverage.
3. **Handle MDX components** (`.mdx`): strip or mentally ignore custom JSX components (`<Tabs>`, `<Card>`, `<Note>`) — extract the prose and code inside them. Resolve `import`/partial includes if a snippet you need lives in a shared file.
4. You now have clean markdown — go to Phase 1 (Analysis).

---

## Path C: Crawl a live docs site (only when no repo exists)

1. **Discover all pages** cheaply:
   - Try `sitemap.xml` first: fetch `<site>/sitemap.xml` (and `sitemap_index.xml`). It lists every URL.
   - Otherwise, fetch the homepage and extract the **nav/sidebar links** — these give both the URLs and the intended structure. (The codex-docs.com nav, for example, is fully server-rendered and lists every page.)
2. **Map nav → don't fetch everything yet.** Doc sites can be hundreds of pages. Do the curriculum design (Phase 2) against the *nav structure* first, then fetch only the pages the chosen modules actually need. Fetching 15 relevant pages beats dumping 300.
3. **Fetch the needed pages** with `web_fetch`. Cache each to `/tmp/<name>/<slug>.md`.
4. **JS-rendered fallback:** if a fetched page comes back as an empty shell, a loading spinner, or just nav with no body, the site is client-rendered. Switch to the Chrome MCP (`navigate` then `get_page_text`) for those pages. Do NOT try to bypass with curl/wget.
5. **Clean the content:** strip repeated nav, header, footer, breadcrumb, and "on this page" chrome from each fetched page so only the article body remains.

---

## Path D: Single page or PDF

- **Single URL:** fetch it (Chrome MCP if JS-rendered). One rich page → a focused 3–4 module mini-course.
- **PDF:** use the `pdf` skill / extract text. Use the PDF's headings as the structure source.
- Keep scope tight — a mini-course teaches one workflow well rather than thinly covering everything.

---

## What to hand off to Phase 1

After ingest you should have:
- A local set of clean markdown/text for the relevant pages (in `/tmp/<name>/`).
- A **doc map**: the nav tree with each entry tagged by likely role — `overview`, `quickstart`, `concept`, `surface` (App/CLI/IDE/etc.), `how-to/workflow`, `config`, `reference`, `troubleshooting`, `glossary`.
- The product's name, one-line purpose, and primary language (drives the course title and default course language).

This map is what Phase 2 turns into a learning path.
