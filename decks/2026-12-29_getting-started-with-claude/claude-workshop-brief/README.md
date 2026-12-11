# Practice project: write a brief communication with Claude Code

For the workshop **Claude for Biomedical Research**, School of Medical Sciences, USM, 29 December 2026.

You will write a brief communication on **the trend of stroke incidence and burden in Malaysia,
based on GBD 2023 estimates**, in four steps, using the Code tab in Claude Desktop.

## Before you start

1. Download `claude-workshop-brief.zip` from the Materials section of the workshop website and unzip it somewhere easy to find.
2. Open Claude Desktop, choose the **Code** tab, set the environment to **Local**, and select this folder.
   Keep it outside any other project folder, so Claude reads only this folder's instructions.
3. Set the permission mode to **Manual**.

## The four steps

Type each command in the prompt box, check the file it writes in `output/`, then go on.

1. `/step1-facts`: scope the paper and build a fact sheet of GBD numbers.
2. `/step2-references`: find and verify a few references with the PubMed connector.
3. `/step3-draft`: draft the brief communication and a trend figure.
4. `/step4-review`: in a new session, check every number and reference and run two reviewer subagents.

If you fall behind, copy the matching file from `checkpoints/` into `output/` and carry on.

## What is in this folder

| Path | What it is |
|---|---|
| `AGENTS.md` | The project rules, style sheet and brief format, for any AI tool |
| `CLAUDE.md` | What Claude Code reads every session: imports `AGENTS.md` and adds notes on the commands |
| `WORKFLOW.md` | The plan: what each of the four steps means and does |
| `EVALUATION.md` | What a good output looks like at each step; step 4 grades against it |
| `.claude/skills/` | The four steps, as slash commands |
| `.claude/agents/` | Two reviewer subagents used in step 4 |
| `data/` | GBD 2023 estimates for stroke in Malaysia (published, aggregated data) |
| `model-paper/` | The paper this workflow is based on, and its methodology file (File S2) |
| `checkpoints/` | Ready-made outputs for each step |
| `output/` | Where your outputs go |

The workflow is adapted from Green, Sampson and Finlay, *Br J Dermatol* 2026;195:910-919
(doi:10.1093/bjd/ljag260). Claude can make mistakes: check every number and reference yourself.
