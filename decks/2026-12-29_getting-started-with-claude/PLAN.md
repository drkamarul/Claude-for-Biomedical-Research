# Plan: Getting Started with Claude for Research

As of 11 December 2026. Markdown copy of the plan doc (https://claude.ai/artifact/6W2TykruRRr7wWpw2LAK2D).
Status: workflow built; deck first draft built 11 December 2026 (`getting-started.qmd`, PDF in `_output/`). Screenshots are placeholders until KIM takes them (`shot-list.md`).

## Summary

A 60-minute talk (9.15 to 10.15 am, Tuesday 29 December 2026) that ends with every participant
comfortable in the **Code tab of Claude Desktop**, the tab the whole workshop uses. It is a live demo
that participants follow along on their own laptops. Spine: Claude = model + agent harness + your context.

Participants follow a 4-step workflow, adapted from a model paper, to write a brief communication:
**"The trend of stroke incidence and burden in Malaysia, based on GBD 2023 estimates."**

## Running order

| Time | Min | Block | Participants |
|---|---|---|---|
| 9.15 to 9.22 am | 7 | A. How Claude works and where you work | Watch |
| 9.22 to 9.40 am | 18 | B. Your first project (steps 1 to 7) | Follow along |
| 9.40 to 9.55 am | 15 | C. Plugins: connectors and skills (steps 8 to 12) | Follow along |
| 9.55 to 10.15 am | 20 | D. Best practices and responsible use (step 13, then slides) | Watch; follow step 13 if ready |

## Settled decisions (KIM, 10 and 11 December 2026)

1. The whole hour is a demo that participants follow along; no separate hands-on.
2. Code tab only, here and for the rest of the day. Goal: comfort in the Code tab.
3. Participants start by creating a new Project (beta) in Claude Desktop and adding the practice folder
   under Project settings → Environment → Your computer (KIM, 11 Dec). `CLAUDE.md` in the folder is the
   instructions, `MEMORY.md` is the memory, each conversation is a thread. Fallback without Projects:
   Code tab → Local → select the folder.
4. Start in Manual, switch to Auto at step 11. Mention Accept edits and Plan. Bypass stays off.
5. Chat vs Cowork vs Code is one slide with both the separate tabs and the merged "one Claude" view.
6. Plugins get their own 15-minute block. Participants install the PubMed connector and the grill-me
   skill (by asking Claude to install it from Matt Pocock's GitHub, KIM 11 Dec).
7. Claude Science is a 2-minute KIM demo inside block C.
8. Best practices and responsible use: 20 minutes. Evals are explained with examples, no exercise.
9. Life Sciences is folded into the plugins and Claude Science slides. No Pro-benefits slide; one
   responsible-use slide.
10. The T2D dataset is dropped. The follow-along is the 4-step brief communication workflow, adapted from
    Green, Sampson and Finlay, *Br J Dermatol* 2026;195:910-919 (doi:10.1093/bjd/ljag260) and its File S2.
11. No cost data. Impact on the community and the economy is shown through DALYs, YLLs, YLDs and
    DALYs at ages 15 to 49 and 50 to 69.
12. One download, `claude-workshop-brief.zip`: `AGENTS.md`, `CLAUDE.md` (imports `AGENTS.md`), `WORKFLOW.md`,
    `EVALUATION.md`, four slash-command skills, two reviewer
    subagents, a pre-saved GBD 2023 extract, checkpoints, the model paper and File S2. KIM shows the
    IHME GBD connector once. No R, no `analysis.R`, no `demo/`.
13. Generic brief format (title, about 150-word abstract, about 1,000 words, 1 table, 1 figure, no more
    than 10 references) unless a journal is named. Eval examples come from steps 2 and 4.
14. No Webex link in the deck.

## The workflow

| Workflow step | Command | Model paper phases (File S2) | What it guards against |
|---|---|---|---|
| 1. Scope and facts | `/step1-facts` | 1 to 2.5: scoping, Domain Knowledge Map | Numbers with no source |
| 2. Evidence and references | `/step2-references` | 3 to 3.5: research, pre-draft reference registry | Invented or wrong references |
| 3. Draft | `/step3-draft` | 4 to 5: style sheet, hedging rules | Overstated claims |
| 4. Verify and review | `/step4-review` | 6 to 12: verification gate, review agents, correction log, second session | Errors that survive drafting |

Source: `claude-workshop-brief/` in this deck folder; download: `website/materials/getting-started/claude-workshop-brief.zip`
(rebuilt whenever the folder changes). KIM demos from an extracted copy outside the repository, exactly as
participants do, so the deck's own `CLAUDE.md` never loads. Anyone who falls behind copies the matching file
from `checkpoints/` into `output/`.

## A. How Claude works and where you work (7 min, 7 slides)

1. Title; "by 10.15 am you will have a research project running in the Code tab".
2. Agent harness: the model reasons; the harness supplies tools, context and permissions. Loop: gather
   context, take action, verify results; you can interrupt. Source: How Claude Code works.
3. Models: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 and when to pick each; model picker and effort.
   Source: Models overview. Check what Pro shows.
4. Context: what fills the window; compaction; `/context`.
5. Web vs Desktop: only Desktop reaches a local folder. Source: Claude Desktop docs.
6. Chat vs Cowork vs Code. Sources: Academy; "Claude Cowork and chat are one Claude".
7. A project in Claude Desktop: name, instructions, memory, a folder on your computer, threads. Source: What are projects.

## Follow-along (steps 1 to 13)

**Block B (18 min)**

1. **Create a new project (2 min).** Sidebar → **Projects** → **New project** → name it
   "Stroke Brief Communication" → **Create project**.
2. **Add your folder (2 min).** Project settings → **Environment** → **Your computer: On** → **Add** →
   **Add folder** → `Documents\claude-workshop-brief` (shows as Default).
3. **Check the folder (1 min).** Model picker, mode **Manual**. "What folder are we working in? List its files."
4. **First look (2 min).** "Read CLAUDE.md and README.md and tell me in five bullets what this project
   does and what the four steps are." Approve each read; the answer may come in a thread.
5. **Instructions and memory (2 min).** `CLAUDE.md` is the instructions. "Remember that I write for
   Malaysian public health journals." Show it in Project settings → **Memory**.
6. **Workflow step 1 (6 min).** `/step1-facts`. Open `output/01_facts.md`; check one number against
   `data/gbd2023_stroke_malaysia_trend.csv`.
7. **Context and usage (3 min).** `/context` and the usage ring. KIM shows the IHME GBD connector once.

**Block C (15 min)**

8. **Connector: PubMed (2 min).** **+** → **Connectors** → **Browse connectors** → PubMed → Connect.
9. **Workflow step 2 (4 min).** `/step2-references`. Open one DOI from `output/02_references.md`.
10. **Skill: grill-me (4 min).** Ask Claude: "Install the grill-me skill from
    https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me and any skill it calls."
    (grill-me only calls the `grilling` skill, so Claude must fetch both.) Then "/grill-me Before I draft,
    question me on the key message and the readers of this brief." Answer one round.
11. **Workflow step 3 (3 min).** Switch to **Auto**, then `/step3-draft`. Open `output/03_figure.svg`.
12. **Claude Science (2 min, KIM only)**, while the drafts write.

**Block D (first 5 min)**

13. **Workflow step 4 (KIM).** **+ New** thread, then `/step4-review`: number check, reference check,
    two reviewer subagents, correction log. This is the live eval example. Participants follow if
    ready, or open `checkpoints/04_review.md`.

## C. Plugin slides (6 slides)

What a plugin is; connectors vs skills; PubMed (step 8); grill-me installed by asking Claude (step 10);
workflow steps 2 and 3 (steps 9 and 11); Claude Science is a plugin too (beta, research only).

## D. Best practices and responsible use (20 min, about 8 slides after step 13)

- **Prompting (3 slides):** clear and direct; give the reason; examples; XML tags; long documents first;
  read files before claims; direct verbs ("Write output/03_draft.md"). Source: Prompting best practices.
- **Context management (2 slides):** smallest set of high-signal tokens; lasting rules in `CLAUDE.md`;
  one task per session; `/compact` or + New. Source: Effective context engineering.
- **Evals (2 slides, explain only):** tasks with known success criteria, run more than once and graded by
  code, a model with a rubric, or a human. Source: Demystifying evals for AI agents. Examples:
  - Data analysis (step 4's number check): does every number match the GBD extract with its UI? Did the
    AI calculate a number it was told not to? Zero mismatches across 3 runs?
  - Checking references (steps 2 and 4): does every PMID or DOI resolve in PubMed? Does the cited paper
    support the sentence? Zero invented references across 10 prompts? A human opens 5 DOIs.
- **Responsible use (1 slide):** no identifiable patient data (PDPA 2010, JEPeM-USM); Manual mode for
  anything new; verify every number and citation; disclose AI use (the draft's AI-use statement).
- **References (1 slide).**

## Build steps

1. Re-check facts: Pro models, Code tab UI names, Auto mode on Pro, + menu labels, Projects (beta) on Pro,
   Claude Science.
2. Set up Quarto with `usm-academic.scss` and the logo.
3. Workflow folder: built and tested 11 December 2026. Re-run the four steps in the Code tab in the
   final week and refresh the checkpoints if the output changes.
4. Write the deck block by block, with speaker notes, timings and screenshot placeholders.
5. Check: render HTML and PDF; 1280 px; links; no private data.
6. Deliver in one pull request; revise after KIM's comments.

Timeline: first draft within one working day of go; final by 22 December 2026; fact check 26 December 2026.

## Risks

| Risk | Fallback |
|---|---|
| UI names or features change before 29 December | Final fact check on 26 December; screenshots that week |
| A USM laptop can't install Claude Desktop | Install early (Overview checklist); watch the projector |
| Auto mode isn't offered on an account | Stay in Manual or Accept edits |
| Slow Wi-Fi with 25 people | Copy `checkpoints/02_references.md` instead of step 9; PDF of the deck |
| 33 minutes is tight for 12 steps, and drafts take a few minutes | Checkpoints for every step; Claude Science runs while drafts write; steps 3 and 5 can be cut or shortened |
| Claude installs grill-me without the `grilling` skill it calls | Prompt says "and any skill it calls"; if not, ask "also install grilling from the same repo" |
| A participant has no Projects (beta) yet | Code tab → Local → select the folder; the later steps are the same |
| A draft has a wrong number or reference | The teaching point: step 4 catches it |
| GBD numbers quoted outside the workshop as new results | README says it is practice; figures are published GBD 2023 estimates with their source |

## Sources

Opened 10 and 11 December 2026: How Claude Code works; Claude Desktop (Code tab); Choose a permission
mode; Models overview; Academy: Chat, Cowork and Code; Claude Cowork and chat are one Claude; What are
projects; Plugin feature support across platforms; Claude Science in Claude; Prompting best practices;
Effective context engineering for AI agents; Demystifying evals for AI agents; Skills in Claude Code;
mattpocock/skills; Green et al. 2026 (doi:10.1093/bjd/ljag260); IHME GBD 2023 results. Links are in the plan doc.
