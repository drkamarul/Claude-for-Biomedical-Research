# Plan: Getting Started with Claude for Research

As of 10 December 2026. Status: plan only; nothing is built until KIM says go.

## Summary

A 60-minute talk (9.15 to 10.15 am, Tuesday 29 December 2026) that ends with every participant
comfortable in the **Code tab of Claude Desktop**, the tab the whole workshop uses. It is a live demo
that participants follow along on their own laptops. Spine: Claude = model + agent harness + your context.

## Running order

| Time | Min | Block | Participants |
|---|---|---|---|
| 9.15 to 9.23 am | 8 | A. How Claude works and where you work | Watch |
| 9.23 to 9.45 am | 22 | B. Your first project in the Code tab | Follow along |
| 9.45 to 9.50 am | 5 | C. Claude Science | Follow along (optional) |
| 9.50 to 10.15 am | 25 | D. Best practices and responsible use | Watch KIM's live prompts |

## A. How Claude works and where you work (7 slides)

1. Title; "by 10.15 am you will have a research project running in the Code tab".
2. Agent harness: the model reasons; the harness supplies tools, context and permissions. Loop: gather
   context, take action, verify results; you can interrupt. Source: How Claude Code works.
3. Models: Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5 and when to pick each; model picker and effort.
   Source: Models overview. Check what Pro shows.
4. Context: what fills the window (instructions, `CLAUDE.md`, memory, files, tool output, chat);
   compaction; the Context card and `/context`.
5. Web vs Desktop: only Desktop reaches a local folder. Source: Claude Desktop docs.
6. Chat vs Cowork vs Code: turn-by-turn, hand-off, working in a folder. Show separate tabs and the
   merged "one Claude" view; why today uses Code. Sources: Academy; "Claude Cowork and chat are one Claude".
7. Projects two ways: a local folder in the Code tab (today) vs the new cloud Projects (beta) with
   parallel threads, shared files, repositories and memory (KIM demo only). Source: What are projects.

## B. Your first project in the Code tab (22 min, 9 steps)

Data: `claude-workshop-data/` (`diabetes_cohort.csv`, 200 synthetic adults, 12 variables, 3 planted
problems; `data_dictionary.md`; `README.md`). Each step is one slide with a paste-ready prompt and a
"You should now see" screenshot.

1. Open the folder (2 min): Code tab, environment **Local**, select the folder; check model and **Manual** mode.
2. First look (2 min): "Read the files in this folder and describe the dataset in five bullet points."
3. Project instructions (3 min): Environment card, **Instructions**, **Draft for me** (or paste the
   workshop `CLAUDE.md`); edit one line.
4. Memory (1 min): "Remember that I prefer R with tidyverse and gtsummary."; show it under **Memory**.
5. Check the data (3 min): "Check the data against the dictionary and list every problem, with row numbers."
6. Plan, then write (4 min): "Draft an analysis plan for a Table 1 and a logistic regression of
   complication, then write analysis.R. Do not run it." Review the diff; then switch to **Auto**.
7. Artifact (3 min): "Make a one-page HTML summary of the dataset with a table of the variables."
   Open it in the Browser pane. One line: Claude Docs, Slides and Design are chat features.
8. Connector (2 min): **+**, Connectors, add PubMed; "Find 3 recent papers on diabetes complications
   in Malaysia and give PMIDs." Skip if Wi-Fi is slow.
9. New thread and usage (2 min): **+ New** in the same folder; "What do you know about this project?";
   show context percentage and the usage ring.

KIM then runs `analysis.R` on his laptop; `demo/` holds a backup Table 1 and figure.

## C. Claude Science (5 min, 2 slides)

1. What it is: research tools added to Claude, with Claude Science: Life sciences plugins. Beta;
   research only, not for clinical or diagnostic use. Source: Claude Science in Claude.
2. Turn it on at claude.ai/science and ask one question in chat (the one exception to Code tab only;
   it doesn't yet work inside the new Projects). Re-test in the Code tab in the final week.

## D. Best practices and responsible use (25 min, about 10 slides)

1. Prompting (3 slides, KIM's live good vs bad prompts): be clear and direct; give the reason; 3 to 5
   examples; XML tags to separate instructions and data; long documents first and ask for quotes; ask
   Claude to read files before making claims; direct verbs. Source: Prompting best practices.
2. Context management (2 slides): context is a finite attention budget; smallest set of high-signal
   tokens; lasting rules in `CLAUDE.md`; one task per session; `/compact` with a focus or a new session;
   keep data files small. Source: Effective context engineering for AI agents.
3. Evals (3 slides, explain only): tasks with success criteria, run more than once, graded by code, a
   model with a rubric, or a human; start with 20 to 50 tasks from real failures; read transcripts.
   Source: Demystifying evals for AI agents. Examples:
   - Data analysis: Table 1 matches KIM's R output; all 3 planted problems found; n correct at each
     step; odds ratio stable across 3 runs.
   - References: every PMID or DOI resolves through PubMed; quoted sentence appears in the paper; zero
     invented references across 10 prompts; human spot-check of 5 claims.
4. Responsible use (1 slide): no identifiable patient data (PDPA 2010, JEPeM-USM); Manual mode for
   anything new; verify citations and numbers; disclose AI use.
5. References and links (1 slide).

## Build steps

1. Re-check every source; confirm Pro model list, Code tab UI names, Claude Science in the Code tab,
   auto mode on Pro.
2. Set up Quarto with the theme and logo; render a two-slide test.
3. Build `claude-workshop-data/` and `demo/` with a seeded R script (unless already built).
4. Write `getting-started.qmd` block by block with speaker notes, timings and screenshot placeholders;
   write `shot-list.md`.
5. Render HTML and PDF; check overflow, contrast, links and privacy.
6. Open one pull request; copy outputs to project files.
7. Revise after KIM's comments and screenshots.

Timeline: first draft within one working day of go; final by 22 December 2026; fact check 26 December 2026.

## Risks

| Risk | Fallback |
|---|---|
| UI names or features change before 29 December | Fact check on 26 December; screenshots that week |
| A USM laptop can't install Claude Desktop | Overview checklist asks to install early; watch the projector |
| Auto mode not offered | Stay in Manual or Accept edits |
| Claude Science beta unavailable | Step is optional; watch KIM |
| Slow Wi-Fi | Skip step 8; `demo/` backup; PDF of the deck |
| 22 minutes is tight | Steps 4, 7 and 8 can be dropped live |

## Sources (opened 10 December 2026)

- How Claude Code works: https://code.claude.com/docs/en/how-claude-code-works
- Claude Desktop (Code tab): https://code.claude.com/docs/en/desktop
- Choose a permission mode: https://code.claude.com/docs/en/permission-modes
- Models overview: https://platform.claude.com/docs/en/models/overview
- How you'll work with Claude on your desktop: https://academy.claude.com/courses/claude-101/claude-desktop-app-chat-cowork-code
- Claude Cowork and chat are one Claude: https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude
- What are projects: https://support.claude.com/en/articles/9517075-what-are-projects
- Plugin feature support across platforms: https://claude.com/docs/plugins/platform-support
- Claude Science in Claude: https://claude.com/docs/claude-science-in-claude/overview
- Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Effective context engineering for AI agents: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- Demystifying evals for AI agents: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
