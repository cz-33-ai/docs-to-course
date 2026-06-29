# Codex 上手实战课 · Codex Onboarding Course

An interactive, single-page course that teaches developers how to **use OpenAI Codex** — generated from the Codex documentation by the [`docs-to-course`](https://github.com/<your-username>/docs-to-course) skill, then hand-polished.

🔗 **Live:** https://<your-username>.github.io/codex-onboarding-course/
🌐 **Language:** 简体中文 (matches the source docs)

---

## What it covers

Six modules, sequenced as a learning *route* rather than a copy of the docs' table of contents:

1. 认识 Codex & 跑通第一个任务 — what Codex is + your first win
2. Codex 怎么思考 — sandbox, approvals, models, context
3. 日常高频工作流 — explain code, fix bugs, review, delegate to cloud
4. App / IDE / CLI / 云端 怎么选 — choosing the right surface
5. 让 Codex 更懂你的项目 — `config.toml` and `AGENTS.md`
6. 进阶能力与安全边界 — MCP, subagents, rules, troubleshooting

Each module opens with **learning objectives** and closes with a **recap** and a **scenario quiz**. Throughout: animated workflow diagrams, a you↔Codex chat, command↔plain-English blocks, and glossary tooltips on every term. All commands and config are copied verbatim from the official docs.

## Run locally

It's a static site — just open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Rebuild from source

The course is assembled from per-module HTML in `modules/` plus shared `styles.css` / `main.js`:

```bash
bash build.sh   # concatenates _base.html + modules/*.html + _footer.html → index.html
```

## License

MIT — see [LICENSE](./LICENSE). All code, content, and design are original. "OpenAI" and "Codex" are trademarks of OpenAI; this is an independent, unofficial educational project and is not affiliated with or endorsed by OpenAI.
