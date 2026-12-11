# AGENTS.md: Getting Started with Claude for Research (deck)

Instructions for any AI agent building or editing this deck. The repository rules in `/AGENTS.md`
also apply; where the two differ, this file wins for this folder only.

## What this deck is

- Talk: **Getting Started with Claude for Research**, Prof Dr Kamarul Imran Musa (KIM).
- Slot: 9.15 to 10.15 am, Tuesday 29 December 2026, Bilik Persidangan PPSP, USM.
- Audience: academic and clinical researchers who already use Claude, on Claude Pro, Windows or macOS.
- Goal: by 10.15 am every participant is comfortable working in the **Code tab of Claude Desktop**.
  The whole workshop uses the Code tab only. Do not teach the Chat or Cowork tabs as a way to work;
  mention them only to compare.
- Format: a live demo that participants follow along on their laptops. There is no separate hands-on block.
- Spine: **Claude = model + agent harness + your context.**

## Running order (60 minutes, about 30 slides)

| Time | Block | Slides |
|---|---|---|
| 9.15 to 9.22 am | A. How Claude works and where you work | Title, agent harness, models, context, web vs Desktop, Chat vs Cowork vs Code, projects two ways |
| 9.22 to 9.40 am | B. Your first project | Follow-along steps 1 to 7 (create a Project, add the folder), including workflow step 1 (see `PLAN.md`) |
| 9.40 to 9.55 am | C. Plugins: connectors and skills | PubMed connector, grill-me skill, workflow steps 2 and 3, 2-minute Claude Science demo by KIM |
| 9.55 to 10.15 am | D. Best practices and responsible use | Workflow step 4 shown live as the eval example, then prompting, context management, evals, responsible use, references |

Keep these timings. If content does not fit, cut slides, not minutes.

## Settled content decisions (do not change without KIM)

- A "project" in the Code tab is a local folder: instructions are `CLAUDE.md`, memory is auto memory
  (both on the session's Environment card), the environment is Local, and each session is a thread.
  The new cloud Projects (beta) get one slide only, shown by KIM.
- Permission mode: start in **Manual**, switch to **Auto** at follow-along step 9, just before `/step3-draft`.
  Mention Accept edits and Plan.
  Bypass permissions stays off.
- Chat vs Cowork vs Code is one slide that shows both the separate tabs and the merged "one Claude" view.
- Claude Science is the one exception to "Code tab only": KIM shows it in a 2-minute demo inside block C.
- Evals are explained with examples (data analysis, checking references). There is no eval exercise.
- Claude for Life Sciences is folded into the plugins and Claude Science slides. No Pro-benefits slide.
  Keep one responsible-use slide.
- Follow-along material: the 4-step brief communication workflow in
  `claude-workshop-brief/` in this folder. Participants download it as
  `website/materials/getting-started/claude-workshop-brief.zip`; rebuild the zip whenever the folder changes.
  KIM demos from an extracted copy of the zip outside this folder, so this folder's `CLAUDE.md` does not load.
  Topic: the trend of stroke incidence and burden in Malaysia, based on GBD 2023 estimates. Adapted from
  Green, Sampson and Finlay, *Br J Dermatol* 2026 (doi:10.1093/bjd/ljag260) and its File S2. No cost data;
  impact on the community and the economy is shown through DALYs. Participants install no R or Python.
- Eval examples come from workflow steps 2 (reference check) and 4 (number check, reviewer subagents).
- No Webex link anywhere in the deck.

## Facts about Claude

- Every fact about Claude (models, plans, UI names, features) must come from anthropic.com, claude.com,
  support.claude.com, code.claude.com, platform.claude.com, docs.claude.com or academy.claude.com.
- Open the page before you use it, and put a short source line on the slide (`Source: page title`).
  List every page on the references slide.
- Re-check the facts before every build. They change often. Never invent a feature, menu or setting.
  If a page no longer says what the plan assumes, stop and report it instead of guessing.
- Use the exact UI names the docs use, in bold: **Code**, **Local**, **Manual**, **Auto**,
  **Environment**, **Instructions**, **Memory**, **Draft for me**, **+ New**.

## Slides

- Quarto revealjs. Use `usm-academic.scss` unchanged and the USM/APEX logo (title slide, and small on every slide).
- Colours and fonts come from the theme: night navy `#0f0b24`, USM purple `#45286B`, orange `#E87722`,
  Figtree for headings, Source Sans 3 for text.
- One idea per slide, at most 6 bullets, no paragraph longer than 2 lines.
- Every follow-along slide has: the step number and minutes, one paste-ready prompt in a code block,
  and a "You should now see" screenshot placeholder (`images/shots/NN-name.png`) listed in `shot-list.md`.
- Speaker notes on every slide with the target minute mark (for example `[9.31 am]`).
- Plain British-leaning English. Times `9.15 am`, dates `29 December 2026`.
- Images under 400 KB each.

## Privacy

This repository is public. Never add participant names, registration lists, real patient data
(even de-identified), unpublished results or credentials. Data must be simulated or published aggregated
estimates with their source, such as GBD.

## Checks before you commit

1. `quarto render getting-started.qmd` succeeds for HTML and PDF.
2. Look at every slide at 1280 px: nothing overflows, the logo does not cover text, contrast is readable.
3. Every link works.
4. Slide timings in the notes add up to 60 minutes.
5. `git diff --cached` shows no private data.
