# WORKFLOW.md: how we write the brief communication

The plan for this practice project. It shortens the 12-phase protocol of our model paper
(Green, Sampson and Finlay, *Br J Dermatol* 2026, File S2) to four steps that fit in about 30 minutes.
Each step writes one file to `output/`, and a human checks it before the next step starts.

## The four steps at a glance

| Step | Command | Model paper phases (File S2) | What it guards against | Time |
|---|---|---|---|---|
| 1. Scope and facts | `/step1-facts` | 1 to 2.5: scoping interview, session configuration, Domain Knowledge Map | Numbers with no source | 5 min |
| 2. Evidence and references | `/step2-references` | 3 to 3.5: deep research, pre-draft reference registry | Invented or wrong references | 5 min |
| 3. Draft | `/step3-draft` | 4 to 5: style sheet, drafting with hedging rules | Overstated claims, inconsistent terms | 5 min |
| 4. Verify and review | `/step4-review` | 6 to 12: verification gate, review agents, integrity check, correction log, second session, final human check | Errors that survive drafting | 5 min |

## Step 1: Scope and facts

**What it means.** Decide what the paper will say, and which numbers it may use, before any writing.
The model paper called this the Domain Knowledge Map: every fact tied to its source.

**What it does.** Reads `data/` and writes `output/01_facts.md`: the research question, three key
messages, a fact table for each measure with 95% uncertainty intervals (UIs), GBD's published changes
from 1990 to 2023 with their direction, the working-age burden, and the gaps (such as costs).

**You check.** Pick one number and find it in the CSV yourself.

## Step 2: Evidence and references

**What it means.** Build the reference list before drafting, and check each reference exists. The
model paper's authors still found wrong references at the end, so we check early and again in step 4.

**What it does.** Uses the PubMed connector to find no more than 8 papers, looks up each PMID, and
writes `output/02_references.md` with each one marked VERIFIED, NOT FOUND or RETRACTED.

**You check.** Open at least one DOI and confirm it is the paper the table says it is.

## Step 3: Draft

**What it means.** Write only from the checked facts and references, following the style sheet and the
hedging rules in `AGENTS.md`.

**What it does.** Writes `output/03_draft.md` (title, abstract of about 150 words, about 1,000 words,
Table 1, AI-use statement, references) and `output/03_figure.svg` (age-standardised trends with UI
bands). Each number carries a hidden tag naming its fact row, so step 4 can check it.

**You check.** Read the abstract. Open the figure in the Browser pane.

## Step 4: Verify and review

**What it means.** Grade the draft against `EVALUATION.md` in a fresh session, as the model paper did
with a second, separate session and independent review agents. The human makes the final decision.

**What it does.** Checks every number and every citation, runs the `clinical-reviewer` and
`methods-reviewer` subagents, grades each step against `EVALUATION.md`, and writes
`output/04_review.md` with a correction log. It does not edit the draft.

**You check.** Read the correction log and say which corrections to apply.

## If you fall behind

Copy the matching file from `checkpoints/` into `output/` and carry on with the next step.

## Use it again on your own topic

Replace the files in `data/` with published estimates for another disease or country, change the
topic lines in `AGENTS.md`, and change the search topics in `.claude/skills/step2-references/SKILL.md`.
