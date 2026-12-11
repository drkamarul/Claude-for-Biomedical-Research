---
name: step1-facts
description: Step 1 of the brief communication workflow. Scope the paper and build a fact sheet in which every GBD number has its source and uncertainty interval.
disable-model-invocation: true
---

# Step 1: Scope and facts

Based on Phases 1 to 2.5 of the model paper's protocol (scoping, session configuration and the
Domain Knowledge Map). The aim is to fix *what* we will write and *which numbers* we may use before
any writing starts.

## Do this

1. Read `AGENTS.md`, step 1 of `WORKFLOW.md` and `EVALUATION.md`, then read every file in `data/`,
   including `data/README.md`.
2. Write `output/01_facts.md` with these sections:
   - **Scope.** The research question in one sentence, the target format (brief communication) and
     three key messages you expect the paper to make, based only on the data.
   - **Fact sheet.** One table per measure (incidence, prevalence, deaths, DALYs, YLLs, YLDs). Each
     row gives the year, the value, the 95% UI, whether it is a count or an age-standardised rate,
     and the source file and row it came from.
   - **Published changes, 1990 to 2023.** Copy each row of
     `data/gbd2023_stroke_malaysia_change_1990_2023.csv`, and add a column that says rising,
     falling, or direction uncertain (if the UI includes zero).
   - **Working-age burden.** The DALYs at ages 15 to 49 and 50 to 69 in 2023.
   - **Gaps.** Anything the brief will need that the data does not give (for example, cost of care,
     which we do not cover).
3. Do not calculate any new number. If you need one that is not in `data/`, list it under Gaps.
4. Check the file against the step 1 criteria in `EVALUATION.md` and fix anything that fails.
5. End with a 3-line summary of the file, then stop and wait for me to check it.
