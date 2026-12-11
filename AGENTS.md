# AGENTS.md

Instructions for AI agents (Claude Code, Codex, Cursor and others) working in this repository.

## What this repository is

Materials and website for **Claude for Biomedical Research: From Data to Digital Solutions**, a one-day
hands-on workshop on 29 December 2026 at the School of Medical Sciences (PPSP), Universiti Sains Malaysia.
Owner: Prof Dr Kamarul Imran Musa (GitHub `drkamarul`). Audience: academic and clinical researchers.

## Layout

| Path | What it holds |
|---|---|
| `website/` | The public website. Plain HTML, CSS and a little JavaScript; no build step. Netlify publishes this folder. |
| `website/index.html` | The whole site. Programme, speakers and materials are arrays near the bottom (`P`, `S`, `M`). |
| `website/assets/img/` | Speaker photos, logos, poster and programme images. |
| `website/materials/<session>/` | Slides, datasets and code for each session, linked from the `M` array. |
| `templates/` | Sample `CLAUDE.md` and `AGENTS.md` for participants. Copied into the site at deploy time. |
| `decks/` | Slide deck sources (Quarto revealjs), one folder per talk named `YYYY-MM-DD_short-topic`. |
| `netlify.toml` | Netlify build settings. |

## Rules

- **This repository is public.** Never commit participant names or contact details, registration lists,
  unpublished results, credentials, or any patient data, even de-identified. Workshop datasets must be simulated,
  or published aggregated estimates cited to their source (such as GBD).
- Keep the site dependency-free: no frameworks, bundlers or npm packages. It must work when `website/index.html`
  is opened directly from disk.
- Write in plain British-leaning English, the way the poster does (programme, organised, centre).
  Times are written `8.30 am`, dates `29 December 2026`.
- Facts about Claude (plans, prices, features, connectors) must come from Anthropic or Claude sources
  (anthropic.com, claude.com, support.claude.com, docs.claude.com, academy.claude.com). Check them again before
  changing them, because they change often. Do not invent features.
- Colours: night navy `#0f0b24`, USM purple `#45286B`, orange `#E87722`. Fonts: Figtree (headings), Source Sans 3 (text).
- Images: keep each under 400 KB. Speaker photos are 4:5 JPEGs.
- To add session materials: put files in `website/materials/<session-slug>/`, then add
  `{l:"Slides",u:"materials/<session-slug>/file.pdf"}` to that session's `files` array in `M`.

## Checks before you commit

1. Open `website/index.html` in a browser at 1280px and 390px wide; nothing should scroll sideways.
2. Every link works (`npx linkinator website` if Node is available).
3. No private data is staged (`git diff --cached`).

## Deploying

Pushing to `main` deploys to Netlify automatically. Pull requests get a Netlify deploy preview.
