# CLAUDE.md: research project instructions (sample)

<!-- How to use: copy this file into the top folder of your research project, fill in the
     blanks marked "Fill in", and delete what you don't need. Claude Code reads
     CLAUDE.md automatically. In Claude (chat or Desktop), paste the same text into a Project's
     instructions. Sample from the USM workshop "Claude for Biomedical Research", 29 Dec 2026. -->

## About this project

- Title: Fill in
- Principal investigator: Fill in
- Field and study design: Fill in (for example, retrospective cohort study in nephrology)
- Stage: Fill in (proposal, data analysis, manuscript, thesis)
- Ethics approval: Fill in (committee and reference number, or "not yet approved")

## Who I am and how to help

I am a biomedical researcher at a university medical school. I know my field well, so skip basic
explanations unless I ask. When something is uncertain, say so and tell me how to check it.

## Data rules (always follow)

- The data in `data/` is simulated or de-identified. Never ask me to upload identifiable patient data.
- Do not change files in `data/raw/`. Write cleaned data to `data/derived/`.
- Report how many rows were dropped at every step, and why.

## Analysis

- Use R (tidyverse, gtsummary, broom) unless I ask for another tool. Write scripts in `analysis/`, numbered in run order.
- State the model, its assumptions and how you checked them before giving results.
- Report effect sizes with 95% confidence intervals, not only p-values.
- Set a random seed for anything random. Save figures to `output/figures/` at 300 dpi.

## Writing

- Follow the reporting guideline that fits the design (CONSORT, STROBE, PRISMA, TRIPOD, STARD).
- British English. Short sentences. No claims beyond what the results show.
- Cite only papers you found through the PubMed connector or that I gave you, with PMID or DOI, so I can verify each one.
- Never invent a reference, a number or a quotation.

## Folder layout

```
data/raw/        original data (read only)
data/derived/    cleaned data
analysis/        numbered scripts
output/          tables and figures
manuscript/      drafts
```
