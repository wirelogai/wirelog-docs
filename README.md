# wirelog-docs

Documentation site for [WireLog](https://wirelog.ai) — headless analytics for agents and LLMs.

> **Release copy:** This repository is copied from [`docs-site`](https://github.com/wirelogai/wirelog/tree/main/docs-site) in the WireLog repository. Please open issues and pull requests there.

Built with [Astro Starlight](https://starlight.astro.build/). Deployed to `docs.wirelog.ai`.

## Features

- **Zero JavaScript output** — server-rendered HTML, ideal for AI crawlers
- **`/llms.txt` markdown directory** — table of contents linking every docs page `.md` URL, plus intro-page content
- **Per-page markdown routes** — every docs page is available as `/<slug>.md` (for example `/tracking/script-tag.md`)
- **Markdown actions in page header** — copy page markdown, open markdown view, and copy markdown link
- **Full query language reference** — sources, stages, fields, annotated examples
- **Agent integration docs** — Claude Code skills, agent analytics patterns

## Development

```bash
pnpm install
pnpm dev      # Start dev server
pnpm build    # Build static site
pnpm preview  # Preview built site
```

## Structure

```
src/content/docs/
├── index.mdx              # Landing page
├── quickstart.mdx         # 5-minute setup
├── tracking/              # HTTP API, JS SDK, Python/Node clients
├── query-language/        # DSL overview, sources, stages, fields, examples
├── identity/              # Identity stitching, /identify API
├── agents/                # Skills, agent patterns
├── guides/                # SaaS metrics, migration from competitors
└── reference/             # API, CLI, and dashboards reference
```

## Deployment

Build produces static files in `dist/`. Deploy to any static host (Cloudflare Pages, Vercel, Netlify).
